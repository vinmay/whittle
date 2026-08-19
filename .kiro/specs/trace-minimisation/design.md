# Design — Trace Minimisation

## Overview

Two modules with one job between them: reduce a failing run to its essential
faults (`shrink.py`), then render what is left so a human can read it
(`trace.py`).

The design rests on one structural decision made in the fault-injection spec:
the runtime accepts an explicit `FaultSchedule` instead of consulting the RNG.
Without that, shrinking is impossible — which is why it is specified upstream as
a first-class runtime mode rather than retrofitted here as a shrinker concern.

## The shrinker

```python
def shrink(seed, schedule, run_fn, *, max_runs=2_000, budget_s=30.0,
           single_pass=False, progress=None) -> ShrinkResult:
    original = run_fn(seed, schedule)
    if not isinstance(original, Failure):
        raise IrreproducibleFailureError(seed, len(schedule))

    current, runs, start = schedule, 1, monotonic_counter()
    changed = True
    while changed:
        changed = False
        for fault in list(current):
            if runs >= max_runs or elapsed(start) > budget_s:
                return ShrinkResult(current, runs, minimal=False, ...)
            candidate = current.without(fault)
            result = run_fn(seed, candidate)
            runs += 1
            if failed_same_way(original, result):
                current = candidate
                changed = True
        if single_pass:
            break

    final = run_fn(seed, current)
    if not failed_same_way(original, final):
        raise IrreproducibleFailureError(seed, len(current))
    return ShrinkResult(current, runs, minimal=not single_pass, ...)
```

Notes on the shape:

- **`failed_same_way` compares failure signatures**, not "did it fail". Comparing
  only failure is the classic way a minimiser drifts to a different bug and hands
  back a reproduction of something the engineer was not investigating.
- **Iterating `list(current)` snapshots the pass** while `current` is rebuilt
  underneath. Removing a fault can make a previously-necessary fault redundant,
  which is exactly what the fixpoint loop is for.
- **Naive removal is O(n²) worst case.** At 300 faults that is fine. Binary
  partitioning over subsets is not built first; it is a measured optimisation and
  should not be added speculatively.
- **Budget checks sit inside the inner loop**, so a pathological system under
  test cannot stall a shrink indefinitely.

### Why decision-point drift is safe

Removing a drop means a message now gets delivered, so the recipient may send
more messages, which shifts the ordinals of later decision points. Faults keyed
to those shifted points no longer match and are simply not applied. The candidate
therefore behaves differently — and if it does not reproduce the failure, it is
rejected. Drift can only cost the shrinker a removal it might otherwise have
made; it can never produce a false positive, because every accepted candidate has
been run and checked.

The final confirming run exists for the same reason: the returned schedule is
never a schedule that has only been inferred to work.

### `ShrinkResult`

```python
@dataclass(frozen=True)
class ShrinkResult:
    schedule: FaultSchedule
    runs: int
    minimal: bool          # False when stopped on a bound or single-pass
    faults_before: int
    faults_after: int
    steps_before: int
    steps_after: int
```

`minimal=False` is surfaced in the output as "stopped at N candidate runs — not
fully minimised", because claiming minimality that was not reached is the kind of
overclaim that a knowledgeable reader catches immediately.

### Progress output

One line per accepted removal, rate-limited:

```
shrinking  312 faults ...
  284 faults  (run 31)
  156 faults  (run 88)
    9 faults  (run 402)
    4 faults  (run 511)
done       4 faults in 511 runs  (0.8s)
```

The falling number is not decoration. It is the only feedback the user gets while
the shrinker works, and it is what makes a long shrink tolerable rather than a
silent wait.

## The renderer

### Line format

```
    t=0     #1    START     n1
    t=12    #2    MSG       n1 -> n2   RequestVote(term=1)
    t=12    #3    DROP      n2 -> n3   RequestVote(term=1)          [drop]
    t=1200  #4    TIMER     n2         election_timeout
    t=1204  #5    CRASH     n2                                      [crash]
```

Fixed columns: virtual time, step number, event kind, participants, payload,
fault marker. Column widths are computed from the run's own maxima so that the
output is aligned but not padded to a fixed guess.

### Payload rendering

The renderer never calls `repr` on a user object, because the default `repr`
contains a memory address and would break byte-identical output between runs.
Instead:

1. A payload with a `__whittle_repr__` method uses it.
2. A dataclass renders as `Name(field=value, ...)` with fields in declaration
   order.
3. A `NamedTuple` renders the same way.
4. Primitives, strings, and containers of the above render structurally, with
   `dict` keys sorted and `set` contents sorted.
5. Anything else renders as `Name(<opaque>)` — deterministic, and a visible
   nudge to give the payload a stable rendering.

The documented recommendation is that message payloads be dataclasses, which
also happens to make the examples read well.

### Compact mode

Full traces are for machines; minimised traces are for humans. Compact mode
emits only the steps carrying an applied fault plus a configurable window of
surrounding steps, with elided ranges shown as `... 47 steps ...`. After
shrinking, a run is usually short enough that full mode fits on a screen, and
compact mode exists for the pre-shrink case and for very chatty systems.

### Failure block

```
FAILED  at_most_one_leader  at t=4820ms step=61  seed=8846231

  n1  role=leader   term=4  voted_for=n1
  n2  role=leader   term=4  voted_for=n2
  n3  role=follower term=4  voted_for=n2

  replay:  whittle replay 8846231 --schedule minimised.faults
```

Node states are rendered in sorted identifier order with aligned fields. The
replay command is copy-pasteable, which is the point of the seed-as-bug-report
design.

## Testing strategy

1. **Shrinks to a known minimum.** A synthetic system whose failure requires
   exactly three specific faults; assert the shrinker returns exactly those three.
2. **Two-bug test.** A system with two distinct invariant violations; assert the
   minimised schedule still violates the original invariant, not the other one.
   This is the most important test in the spec.
3. **Verified reproduction.** Every returned schedule reproduces; property-style
   over many seeds.
4. **Irreproducible input.** A non-failing schedule raises
   `IrreproducibleFailureError`.
5. **Bounds.** `max_runs` and the wall-clock budget both stop the shrinker and
   set `minimal=False`.
6. **Determinism.** The same seed and schedule produce the identical minimised
   schedule across repeated runs.
7. **Renderer determinism.** Two runs of one seed produce byte-identical
   rendered traces; a golden file guards against drift.
8. **Payload rendering.** Dataclass, `NamedTuple`, dict with unsorted keys, set,
   and an opaque object each render deterministically with no memory address.
9. **Realistic-scale performance.** A ~300-fault schedule from the election example
   shrinks in under 30 seconds.

## Design decisions

- **Shrink the schedule, not the event log.** The log is an effect. Removing log
  entries produces runs that cannot be executed; removing faults produces runs
  that can.
- **Signature comparison, not failure comparison.** Prevents drifting to a
  different bug — the failure mode that would make the whole feature untrustworthy.
- **Naive first, partitioning only if measured.** At a few hundred faults,
  one-at-a-time removal finishes in under a second; subset partitioning would add
  branching logic to the one component whose correctness argument must stay
  simple enough to check by reading it.
- **Final confirming run.** Costs one run, buys the guarantee that the output is
  never merely inferred.
- **Honest `minimal` flag.** A bounded stop is reported as a bounded stop.
- **No default `repr` anywhere.** A single memory address in trace output breaks
  the project's central guarantee.
