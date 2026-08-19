---
inclusion: always
---

# Structure Steering — Whittle

## Repository layout

```
whittle/
  __init__.py        # public API re-exports
  clock.py           # virtual clock
  events.py          # event types + priority queue
  network.py         # message routing + fault policies
  runtime.py         # the simulation loop
  faults.py          # fault schedule: record / replay / subset
  invariants.py      # predicate registration + evaluation
  shrink.py          # delta debugging
  trace.py           # human-readable event log rendering
  errors.py          # typed exceptions
  cli.py             # run / replay / shrink commands
  pytest_plugin.py   # optional @whittle.simulate(seeds=100)
examples/
  election/          # leader election with a persistence bug
  lock/              # distributed lock with a lease bug
tests/
docs/
  design.md
  related-work.md
  limitations.md
.kiro/
  steering/
  specs/
```

## Dependency direction

Strictly one-way, no cycles:

```
clock  <-  events  <-  network  <-  runtime  <-  shrink
                            ^          ^
                        faults      invariants
                                        ^
                                     trace
cli, pytest_plugin  ->  runtime, shrink, trace
```

`clock.py` depends on nothing. `runtime.py` never imports `cli.py`,
`shrink.py`, or `trace.py`. Examples import only the public API from
`whittle/__init__.py`, never a submodule directly.

## Spec organisation

Specs live in `.kiro/specs/<feature>/` with `requirements.md`, `design.md`, and
`tasks.md`. The features, in build order:

1. `deterministic-core` — clock, events, runtime, `Node` / `Context` contract.
2. `fault-injection` — fault policies, fault schedule, record and replay.
3. `invariant-checking` — predicate registration, evaluation, failure reporting.
4. `trace-minimisation` — delta debugging over the fault schedule, trace rendering.
5. `cli-and-pytest-plugin` — `run`, `replay`, `shrink`, `@simulate`.
6. `example-systems` — the election and lock examples with their bugs.

Downstream specs may reference upstream ones. Upstream specs never reference
downstream ones.

## Naming conventions

- Modules: lowercase, single word where possible.
- Event classes: `MessageEvent`, `TimerEvent`, `CrashEvent`, `RestartEvent`.
- Fault kinds: lowercase string literals — `drop`, `delay`, `duplicate`,
  `partition`, `crash`, `restart`, `clock_skew`.
- Node identifiers: short strings (`"n1"`, `"n2"`), sorted wherever iterated.
- Virtual time: integer milliseconds, named `now` or `at`. Never a float.

## Documentation ownership

- `README.md` — one-liner, terminal transcript above the fold, install,
  60-second quickstart, how it works, what Whittle is not, related work, how
  Kiro was used, the examples.
- `docs/design.md` — the architecture, expanded from the spec design documents.
- `docs/limitations.md` — the precise boundary of what Whittle tests.
- `docs/related-work.md` — the existing work in this area, described accurately,
  and where Whittle sits relative to it. This is the only document that discusses
  other tools; positioning claims made anywhere else must be supported here.

The README must contain a section tracing specs through to the code and tests
that implement them.

## Feature priority

Not every module carries equal weight. In descending order of how essential a
feature is to the project being what it claims to be:

**Essential — the project is not itself without these.** The determinism test,
the virtual clock and event queue, schedule-driven replay, the shrinker, the
election example, and the README. Schedule-driven replay and the shrinker are
listed together deliberately: without replay the shrinker cannot exist, and
without the shrinker the tool reports bugs it cannot explain.

**Core.** Invariant checking, the CLI, the trace renderer, the fault kinds
`drop`, `delay`, `duplicate`, `crash`, `restart`, and `partition`.

**Optional, in ascending order of what they add.** `pytest_plugin.py` is sugar
over `whittle.sweep` and the documentation shows the three-line plain-pytest
equivalent. The `clock_skew` fault is a stretch beyond the fault kinds that
produce the bundled bugs. The `lock` example is a second demonstration of a
capability the election example already establishes.

The shrinker has a documented degraded form — single-pass removal without
iterating to a fixpoint — which still returns a verified-reproducing schedule.
It is never removed entirely.
