---
inclusion: always
---

# Technical Steering — Whittle

## Stack

- Python 3.11+ only.
- **Zero runtime dependencies.** Standard library exclusively.
- Development dependencies limited to `pytest` (and optionally `ruff` and
  `mypy`). Nothing that ships in the installed wheel.
- Packaging via `pyproject.toml` with a `whittle` console-script entry point.
- Licence: MIT or Apache 2.0, decided before the first commit.

## Determinism rules

These rules are the whole project. Violating any one of them breaks it.

1. Every tie in the event queue breaks on a monotonically increasing sequence
   number. Never on object identity, never on hash order.
2. All iteration over collections is sorted. Never iterate a `set`, and never
   rely on dict insertion order across a crash/restart boundary.
3. Exactly one `random.Random` instance, seeded once at run start. Nodes obtain
   randomness only through `ctx.random()`.
4. Nothing in the library or the examples calls `time`, `datetime`,
   `os.urandom`, `uuid.uuid4`, or `id()`.
5. No f-string of a memory address appears anywhere in trace output. Default
   `repr()` of a user object is never rendered into a trace line.
6. Trace output is rendered from primitive, ordered data — no dependence on
   Python's hash randomisation.

Every code review and every task must be checked against these six rules.

## The load-bearing test

A test runs the same seed twice and asserts byte-identical trace output. It runs
on every commit in CI. If it fails, nothing else in the project is trustworthy.
This test is never skipped, never marked flaky, never cut.

## Architectural constraints

- No threads, no `asyncio`, no sockets, no real time, no subprocess in the
  simulation path.
- The runtime accepts either RNG-driven fault decisions **or** an explicit
  `FaultSchedule`. Both paths exist from the first day fault injection lands;
  retrofitting the explicit-schedule path later is painful and is forbidden.
- Total library size target: roughly 1,000 lines. Approximate per-module
  budgets: `clock.py` 40, `events.py` 120, `network.py` 220, `runtime.py` 180,
  `faults.py` 120, `invariants.py` 80, `shrink.py` 120, `trace.py` 100,
  `cli.py` 150, `pytest_plugin.py` 80.
- Public API surface stays small: `Node`, `Context`, `run`, `replay`, `shrink`,
  `Invariant`, `FaultPolicy`, `FaultSchedule`.

## Code style

- Type hints on every public function and method.
- Dataclasses for value types (events, faults, results). Frozen where possible.
- No inheritance hierarchies beyond the single `Node` base contract.
- Errors raise typed exceptions from `whittle.errors`; the CLI catches them and
  prints a one-line message rather than a traceback.
- Comments explain determinism-relevant decisions; everything else is named
  clearly enough not to need one.

## Testing

- `pytest` for everything, including the examples.
- Property-style seed sweeps (`for seed in range(1000)`) rather than mocked
  units where behaviour is emergent.
- Every fault type has a test asserting it actually occurs under some seed, and
  a test asserting it replays identically.
- Reordering is a consequence of delay and must be asserted explicitly, not
  assumed.

## Performance

- 1,000 seeds of an example must complete in well under 30 seconds on a laptop.
- The shrinker's naive removal loop is O(n²) worst case, which is acceptable at
  these sizes. Add binary partitioning only if measurement shows it is needed.
  Do not build the partitioning variant first.
