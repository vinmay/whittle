# Design — CLI and pytest Plugin

## Overview

`cli.py` is a thin `argparse` front end over `sweep`, `run`, and `shrink`. It
holds no simulation logic. The pytest plugin is thinner still. The value of this
spec is entirely in the ergonomics: the CLI is the surface a first-time user
actually touches, and the surface any demonstration of the tool goes through.

## The simulation module contract

A system under test is a directory containing `sim.py`:

```python
# examples/election/sim.py
from whittle import FaultPolicy, invariant
from .node import ElectionNode

def nodes():
    return {f"n{i}": (lambda i=i: ElectionNode(f"n{i}")) for i in range(1, 4)}

def workload(ctx):
    ctx.set_timer("n1", "election_timeout", 1_000)

def invariants():
    return [at_most_one_leader]

def policy():
    return FaultPolicy(drop_prob=0.08, crash_prob=0.02)
```

Only `nodes()` is required. Defaults when absent: no workload, no invariants
(with a printed warning, since a run with no oracle cannot find anything), and
the default `FaultPolicy`.

The factory-returning shape of `nodes()` exists because restart must construct a
genuinely fresh instance — see the fault-injection design. The `lambda i=i:`
binding is the usual late-binding trap and appears in the documented example
precisely so users copy the correct form.

Discovery imports the module by file path via `importlib.util.spec_from_file_location`,
inserting the parent directory on `sys.path` so relative imports inside the
example work. No plugin registry, no entry points, no configuration file.

## Commands

### `whittle run`

```
whittle run examples/election --seeds 1000
```

```
whittle 0.1.0  ·  examples/election  ·  3 nodes  ·  1 invariant
sweeping seeds 0..999
  ..... 500 seeds
FAILED  at_most_one_leader  at t=4820ms step=61  seed=8846231

  n1  role=leader   term=4  voted_for=n1
  n2  role=leader   term=4  voted_for=n2
  n3  role=follower term=4  voted_for=n2

312 faults applied.

  replay:  whittle replay examples/election 8846231
  shrink:  whittle shrink examples/election 8846231
```

The header line establishes what is being run. The failure block is the
invariant-checking spec's renderer, reused verbatim. The two suggested commands
are the whole onboarding path: a user who reads only this output still knows what
to do next.

Exit status 1 on failure, 0 on a clean sweep. This makes `whittle run` usable
directly as a CI step without a wrapper.

### `whittle replay`

```
whittle replay examples/election 8846231
```

Prints the full trace, then the failure block. Byte-identical across invocations,
which a user can check directly by piping two runs to files and diffing them to
nothing. This is why Requirement 5.6 forbids colour output: an escape sequence
that varies with terminal detection would break that `diff`, and with it the
guarantee the tool rests on.

`--schedule minimised.faults` switches the network to schedule-driven mode.

### `whittle shrink`

```
whittle shrink examples/election 8846231 --out minimised.faults
```

```
reproducing seed 8846231 ... FAILED at_most_one_leader (312 faults, 61 steps)
shrinking  312 faults ...
  284 faults  (run 31)
  156 faults  (run 88)
    9 faults  (run 402)
    4 faults  (run 511)
done       4 faults in 511 runs  (0.8s)

312 faults -> 4    61 steps -> 9

    t=0     #1    START     n1
    t=0     #2    START     n2
    t=1000  #3    TIMER     n1         election_timeout
    t=1004  #4    MSG       n1 -> n2   RequestVote(term=1)
    t=1004  #5    DROP      n1 -> n3   RequestVote(term=1)      [drop]
    t=1050  #6    CRASH     n2                                  [crash]
    t=2100  #7    RESTART   n2                                  [restart]
    t=3100  #8    TIMER     n2         election_timeout
    t=3104  #9    MSG       n2 -> n1   RequestVote(term=1)

FAILED  at_most_one_leader  at t=3104ms step=9  seed=8846231

  replay:  whittle replay examples/election 8846231 --schedule minimised.faults

wrote minimised.faults
```

The falling fault count and the nine-line trace are the payoff. Everything else in
the project exists to produce this screen.

## Error handling

```python
def main(argv=None) -> int:
    try:
        return _dispatch(parse_args(argv))
    except WhittleError as exc:
        print(f"whittle: {exc}", file=sys.stderr)
        return 2
```

Typed errors print one line and exit 2 — distinguishable from exit 1, which means
"the simulation found a bug", which is not a tool error. Unexpected exceptions are
allowed to propagate with their traceback, because those are Whittle's bugs and
hiding them helps nobody.

Exit statuses: 0 clean, 1 bug found, 2 tool or usage error.

## The pytest plugin

```python
@whittle.simulate(seeds=200, shrink=True)
def test_election_holds():
    return SimSpec(
        nodes=election_nodes(),
        workload=election_workload,
        invariants=[at_most_one_leader],
    )
```

The decorator replaces the function body's return value with a sweep. On failure
it optionally shrinks, then raises `AssertionError` whose message is the failure
summary plus the replay command — so a CI log contains a directly-runnable
reproduction, which is the entire point of the seed-as-bug-report design.

Registration is via the `pytest11` entry point in `pyproject.toml`. Importing
`whittle` outside pytest never touches pytest, so the zero-runtime-dependency
guarantee holds; `pytest_plugin.py` imports pytest lazily inside the plugin hooks.

`shrink=True` defaults to off, because a shrinking run inside a test suite is
slower and a suite should fail fast. The recommendation in the documentation is
to leave it off in CI and turn it on locally when reproducing.

The plugin is optional, because the same thing is three lines of plain pytest.
The documentation shows that form regardless, so the plugin reads as the
convenience it is rather than as the entry point:

```python
def test_election_holds():
    result = whittle.sweep(range(200), election_nodes(), ...)
    assert result.ok, result.summary()
```

## Testing strategy

1. **Command smoke tests.** Each of `run`, `replay`, `shrink` invoked in-process
   against a bundled example; assert exit status and key output lines.
2. **Replay byte-identity test.** Capture two `replay` invocations and assert the
   captured bytes are equal — the CLI-level mirror of the core determinism test.
3. **No control sequences.** Assert output contains no ESC characters.
4. **Exit status matrix.** Clean sweep 0, failure found 1, missing target 2,
   malformed simulation module 2.
5. **Discovery errors.** Missing `sim.py`, missing `nodes()`, and an `import`
   failure inside the target each produce a one-line message and no traceback.
6. **No-invariants warning.** A simulation module without `invariants()` runs and
   prints a warning that nothing can be detected.
7. **Plugin tests.** Using pytest's `pytester` fixture: a passing sweep, a
   failing sweep whose assertion message contains a runnable replay command, and
   `shrink=True` reducing the reported fault count.
8. **Help text.** `--help` on every command exits 0 and mentions every flag.

## Design decisions

- **CLI before plugin.** It is the first-run experience and the surface the tool
  is demonstrated through, and the plugin is a thin wrapper over the same
  functions. Building the wrapper first would mean designing the output format
  for a context where nobody reads it.
- **`argparse`, not a third-party CLI library.** Zero runtime dependencies is a
  headline property and the CLI is small enough that argparse costs nothing.
- **No colour, ever.** Byte-identical piped output is a demonstrated guarantee.
- **Three exit statuses.** "Found a bug" and "tool broke" are different outcomes
  and CI needs to tell them apart.
- **`nodes()` returns factories.** Restart needs fresh instances; the contract
  makes that impossible to get wrong.
- **Suggested next commands in every failure output.** The onboarding path is the
  output itself, not the README.
