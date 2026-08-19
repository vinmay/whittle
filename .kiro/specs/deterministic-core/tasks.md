# Implementation Plan

First spec in the build order. Gate — two nodes exchange messages and the same
seed produces byte-identical trace output across two runs.

- [ ] 1. Set up the project skeleton
    - Create `pyproject.toml` with no runtime dependencies, Python 3.11+ floor, and a `whittle` console-script entry point
    - Create the `whittle/` package with empty modules per the structure steering
    - Add `tests/`, `docs/`, `examples/`, licence file, `.gitignore`
    - _Requirements: none directly; enables all_

- [ ] 2. Implement `errors.py`
    - Define `WhittleError` base and the six typed exceptions from the design
    - Give each exception a message that includes the seed and step when available
    - _Requirements: 1.3, 4.4, 4.8, 3.6_

- [ ] 3. Implement `clock.py`
    - `VirtualClock` with integer `now`, starting at 0, and `advance_to`
    - Raise `NonMonotonicTimeError` on backwards movement
    - Write tests: starts at 0, advances only via `advance_to`, rejects backwards, is unaffected by real elapsed time
    - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5, 1.6_

- [ ] 4. Implement event types in `events.py`
    - Frozen dataclasses `MessageEvent`, `TimerEvent`, `StartEvent`, and the declarations for `CrashEvent` and `RestartEvent`
    - Each carries an integer `at`
    - _Requirements: 2.3, 3.3, 3.4_

- [ ] 5. Implement `EventQueue`
    - Heap over `(at, seq, event)` with a monotonic sequence counter from 0
    - `push` returns the assigned sequence number; `pop` raises `EmptyQueueError` when drained and appends to `history`
    - Write tests: same-time events pop in insertion order, sequence numbers match across two identical runs, payloads are never compared
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5, 2.6_

- [ ] 6. Implement `Node` and `NodeState`
    - `Node` base class with no-op default handlers and `__init__(self, node_id)`
    - `NodeState` dataclass with `durable`, `timers`, and `running`
    - _Requirements: 3.1, 3.5, 4.10, 4.12_

- [ ] 7. Implement `Context`
    - `now`, `send`, `set_timer`, `cancel_timer`, `random`, `persist`, `load`
    - Route `send` through a network seam object so fault injection can drop in later without changing `Context`
    - Timer replacement by generation counter; cancellation as a tombstone
    - Validate unknown node identifiers and negative delays
    - Raise `StaleContextError` when a context is used outside its step
    - Write tests for every acceptance criterion in Requirement 4
    - _Requirements: 4.1 – 4.12_

- [ ] 8. Implement the run loop in `runtime.py`
    - Result dataclasses `Success`, `StepLimited`, and the `Failure` shape that the invariant-checking spec will populate
    - Push `StartEvent` for every node in sorted identifier order, then invoke the optional workload
    - Loop: pop, advance clock, dispatch, increment step; terminate on drained queue or `max_steps` (default 100,000)
    - Dispatch table keyed by event type; skip delivery to non-running nodes
    - Wrap user handler exceptions in `NodeHandlerError` with seed and step
    - _Requirements: 5.1 – 5.7, 3.2, 3.3, 3.4, 3.6, 7.1, 7.2, 7.3_

- [ ] 9. Wire the single seeded RNG
    - Construct exactly one `random.Random` per run, seeded from the run seed
    - Expose it to nodes only through `ctx.random()`
    - Write a test asserting two runs of one seed draw the identical value sequence
    - _Requirements: 4.9, 6.3_

- [ ] 10. Add minimal trace emission for the gate
    - Emit one deterministic line per dispatched step: virtual time, step number, event kind, participants, and a stable message rendering
    - Never emit memory addresses or default object `repr`
    - Full rendering lands in the trace-minimisation spec; this is the subset the determinism test needs
    - _Requirements: 6.5_

- [ ] 11. Write the load-bearing determinism test
    - Two nodes exchanging messages over several rounds with timers
    - Run one seed twice in-process, assert byte-identical trace output
    - Assert against a checked-in golden trace file for a fixed seed
    - Wire it into CI so it runs on every commit
    - _Requirements: 6.1, 6.2, 6.6_

- [ ] 12. Add the static determinism check
    - A test that scans the package source for `time.`, `datetime`, `os.urandom`, `uuid4`, and `id(` and fails on any hit outside comments and docstrings
    - _Requirements: 6.4_

- [ ] 13. Verify the determinism gate
    - Two nodes exchange messages; the same seed produces byte-identical trace output across two runs; the golden file matches
    - If this does not hold, the problem is in the design, not the code — a determinism failure here means a source of non-determinism was missed, and finding it is cheaper now than after five more modules depend on it
    - _Requirements: 6.1, 6.6_
