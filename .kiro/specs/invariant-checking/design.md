# Design — Invariant Checking

## Overview

Invariants are plain predicates over a read-only view of node state, evaluated
after every dispatched step. The design's two interesting problems are the
read-only view (cheap, but genuinely read-only) and the failure signature (must
be stable enough for the shrinker and specific enough not to conflate bugs).

Module: `invariants.py`, plus the `Failure` dataclass in `runtime.py` and the
sweep driver.

## Components

### `Invariant`

```python
@dataclass(frozen=True)
class Invariant:
    name: str
    predicate: Callable[["StateView"], bool]
    stride: int = 1     # evaluate every nth step

    def check(self, view: "StateView") -> bool:
        return self.predicate(view)
```

Decorator form:

```python
@whittle.invariant
def at_most_one_leader(view):
    leaders = [n for n in view.nodes() if view[n].role == "leader"]
    return len(leaders) <= 1
```

The decorator takes the name from `__name__` when not given explicitly. Names
are what appear in failure output and in failure signatures, so the decorator
enforces a non-empty name and rejects duplicates via `DuplicateInvariantError`.

### `StateView`

```python
class StateView:
    def __init__(self, nodes, states): ...
    def nodes(self) -> list[str]:      # sorted identifiers
    def __getitem__(self, node_id) -> "NodeProxy":
    def durable(self, node_id) -> Mapping[str, Any]:
    def running(self, node_id) -> bool:
```

`nodes()` returns sorted identifiers, so a predicate that iterates cannot pick up
hash-order non-determinism even by accident.

`NodeProxy` wraps the live node object and forbids attribute assignment,
raising `ReadOnlyViewError`. Reads pass through. This is a guard rail, not a
security boundary — a determined predicate can still reach through a mutable
container the node holds — and the limitation is documented rather than
engineered around.

A crashed node has no live instance. `view[node_id]` for a crashed node raises
`NodeCrashedError`, while `view.durable(node_id)` still works. This is deliberate:
an invariant about durable state must be able to reason about a node that is down,
and an invariant about volatile state must be forced to say what it expects when
the node is down rather than silently reading stale data.

### Evaluation in the loop

```python
step += 1
for inv in invariants:
    if inv.stride != 1 and step % inv.stride:
        continue
    view = StateView(nodes, state)
    try:
        ok = inv.check(view)
    except Exception as exc:
        return Failure.from_invariant_error(seed, inv, exc, step, clock.now,
                                            recorder.schedule, queue.history)
    if not ok:
        return Failure.from_violation(seed, inv, step, clock.now,
                                      recorder.schedule, queue.history)
```

Registration order is preserved and is the evaluation order. The `StateView` is
constructed per invariant rather than hoisted, which is marginally wasteful but
keeps each predicate from being handed a view another predicate may have poked.

Stride exists for expensive predicates — a linearizability-style check over a
long history is not something to run 100,000 times. The default is 1, and the
documentation states plainly that a stride above 1 means the reported step is no
longer the earliest observable violation.

### `Failure`

```python
@dataclass(frozen=True)
class Failure:
    seed: int
    signature: "FailureSignature"
    invariant_name: str
    step: int
    at: int
    schedule: FaultSchedule
    history: tuple
    states: str          # rendered, deterministic

    def summary(self) -> str:
        return (f"FAILED  {self.invariant_name}  "
                f"at t={self.at}ms step={self.step}  seed={self.seed}")
```

`states` is a pre-rendered deterministic string rather than a live reference,
because the node objects keep mutating if the caller resumes anything, and
because a `Failure` needs to survive being compared against another run's.

### `FailureSignature`

```python
@dataclass(frozen=True)
class FailureSignature:
    category: str        # "violation" | "invariant_error" | "handler_error"
    invariant_name: str  # "" for handler errors
    exception_type: str  # "" for violations
    node_id: str         # "" unless handler_error
```

What is deliberately **excluded**: the step number, the virtual time, and the
fault count. A shrunk run fails at an earlier step with fewer faults — if any of
those were in the signature, every successful shrink would look like a different
bug and the shrinker would return the original schedule unchanged.

What is deliberately **included**: the invariant name. Shrinking toward a
different invariant's violation is the classic delta-debugging failure mode, and
it produces a minimised trace that reproduces a bug the engineer was not looking
at.

```python
def failed_same_way(original, candidate) -> bool:
    return (isinstance(original, Failure) and isinstance(candidate, Failure)
            and original.signature == candidate.signature)
```

A `StepLimited` result never matches — a candidate that ran out of steps did not
demonstrate the bug, whatever else it did.

### Sweep driver

```python
def sweep(seeds, node_factories, workload, invariants, policy,
          exhaustive=False, progress=None) -> SweepResult:
```

Ascending seed order, stop at the first failure by default. Exhaustive mode
collects a mapping of failure signature to lowest failing seed, which is how a
user discovers that their system has two distinct bugs rather than one.

Progress reporting is bounded — one line per 100 seeds or per second of wall
time, whichever is less frequent — because a line per seed makes the demo
unreadable and buries the failure line.

The sweep is a plain loop, not a parallel map. Parallelism would introduce
scheduling non-determinism into which failure is reported first, and the runs are
fast enough that it buys nothing: 1,000 seeds of the election example must
complete in under 30 seconds single-threaded.

## Testing strategy

1. **Violation halts immediately.** A deliberately-broken system reports the
   earliest step at which the predicate is false, verified against a hand-checked
   trace.
2. **Raising predicate.** Distinguished from a returned false in both the result
   and the signature.
3. **Read-only enforcement.** Attribute assignment through the view raises.
4. **Crashed-node access.** `view[n]` raises for a crashed node;
   `view.durable(n)` succeeds.
5. **Signature stability.** The same bug found at different steps with different
   fault counts produces equal signatures.
6. **Signature specificity.** Two different invariants breaking produce unequal
   signatures; two different exception types produce unequal signatures.
7. **Sweep determinism.** The same range reports the same first failing seed
   across repeated runs and across platforms.
8. **Sweep performance.** 1,000 seeds of the election example under 30 seconds,
   asserted with a generous margin so the test is not flaky on slow CI.

## Design decisions

- **Check after every step, not on demand.** The earliest observable violation
  is the most debuggable one, and stride gives an escape hatch for expensive
  predicates.
- **Invariant name in the signature.** Prevents shrinking toward a different bug,
  which is the single most damaging way a minimiser can be wrong.
- **Step and time excluded from the signature.** Without this, shrinking cannot
  work at all.
- **Crashed nodes raise on volatile access.** Forces the invariant author to be
  explicit about what they expect when a node is down, which is exactly the
  situation the examples are built around.
- **Single-threaded sweep.** Determinism over throughput; the runs are fast
  enough that there is nothing to trade away.
