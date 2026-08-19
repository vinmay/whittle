# Requirements — Deterministic Core

## Introduction

The deterministic core is the virtual clock, the event queue, the simulation
loop, and the `Node` / `Context` contract that the system under test is written
against. Everything else in Whittle is built on top of it. Its single
non-negotiable property: for a given seed, workload, and node set, the run is a
pure function of the seed and produces byte-identical output on any machine and
any operating system.

This spec covers `clock.py`, `events.py`, `runtime.py`, and the `Context`
object. It does not cover fault injection, invariants, shrinking, or the CLI.

## Glossary

- **Virtual time** — an integer millisecond counter that advances only when the
  event queue pops an event scheduled further out.
- **Event** — a scheduled unit of work: a message delivery, a timer firing, a
  node start, a crash, or a restart.
- **Sequence number** — a monotonically increasing integer assigned to each
  event at enqueue time, used to break ties deterministically.
- **Step** — one iteration of the simulation loop: pop one event, advance the
  clock to its time, dispatch it.
- **Trace** — the ordered, human-readable rendering of every step in a run.

## Requirements

### Requirement 1 — Virtual clock

**User story:** As an engineer testing a system with 30-second election
timeouts, I want time to be virtual, so that a run covering minutes of simulated
time completes in milliseconds of real time.

#### Acceptance criteria

1. WHEN a simulation starts THEN the virtual clock SHALL read 0.
2. WHEN the simulation loop pops an event scheduled at time `t` THEN the clock
   SHALL be set to `t` before the event is dispatched.
3. WHEN an event is popped whose scheduled time is earlier than the current
   clock reading THEN the runtime SHALL raise `NonMonotonicTimeError` rather
   than silently moving time backwards.
4. WHERE no event is being dispatched, the clock SHALL NOT advance for any
   reason, including elapsed real time.
5. THE clock SHALL expose its reading as an integer number of virtual
   milliseconds and SHALL NOT expose a floating-point time value.
6. THE clock SHALL NOT read `time`, `time.monotonic`, `datetime`, or any other
   real-time source.

### Requirement 2 — Deterministic event queue

**User story:** As an engineer replaying a failing run, I want event ordering to
depend only on scheduled time and insertion order, so that two runs of the same
seed dispatch events in exactly the same sequence.

#### Acceptance criteria

1. WHEN an event is enqueued THEN the queue SHALL assign it the next sequence
   number from a monotonically increasing counter starting at 0.
2. WHEN two events are scheduled at the same virtual time THEN the queue SHALL
   pop the one with the lower sequence number first.
3. THE queue SHALL order events by the tuple `(time, sequence)` only, and SHALL
   NOT compare event payloads, object identities, hashes, or class names.
4. WHEN two runs of the same seed enqueue the same events THEN the assigned
   sequence numbers SHALL be identical between the runs.
5. WHEN the queue is empty THEN a pop SHALL raise `EmptyQueueError` and the
   simulation loop SHALL treat an empty queue as a terminating condition rather
   than an error.
6. THE queue SHALL retain a record of every popped event for trace rendering.

### Requirement 3 — Node contract

**User story:** As an engineer writing a system under test, I want a small,
explicit contract, so that my nodes cannot accidentally introduce
non-determinism.

#### Acceptance criteria

1. THE library SHALL define a `Node` base class with `__init__(self, node_id)`,
   `on_start(ctx)`, `on_message(ctx, sender, message)`, and `on_timer(ctx, name)`.
2. WHEN a node is started or restarted THEN the runtime SHALL call `on_start`
   exactly once per start.
3. WHEN a message event is dispatched to a node THEN the runtime SHALL call
   `on_message` with the sending node's identifier and the message payload.
4. WHEN a timer event fires THEN the runtime SHALL call `on_timer` with the
   timer's name.
5. WHERE a node handler is not overridden, THE default implementation SHALL be
   a no-op rather than an error.
6. IF a node handler raises an exception THEN the runtime SHALL halt the run and
   report the exception together with the seed and the step number at which it
   occurred.

### Requirement 4 — Context API

**User story:** As an engineer writing a node, I want a single object through
which all outside interaction flows, so that determinism is enforced by
construction rather than by discipline.

#### Acceptance criteria

1. THE `Context` object SHALL expose `now`, `send(to, msg)`,
   `set_timer(name, delay_ms)`, `cancel_timer(name)`, `random()`,
   `persist(key, value)`, and `load(key)`.
2. WHEN `ctx.now` is read THEN it SHALL return the current virtual clock
   reading as an integer.
3. WHEN `ctx.send(to, msg)` is called THEN the runtime SHALL enqueue a message
   delivery event and SHALL NOT deliver the message synchronously.
4. WHEN `ctx.send` names an unknown node identifier THEN the runtime SHALL raise
   `UnknownNodeError`.
5. WHEN `ctx.set_timer(name, delay_ms)` is called THEN a timer event SHALL be
   enqueued at `now + delay_ms`.
6. WHEN `ctx.set_timer` is called with a name that already has a pending timer
   THEN the pending timer SHALL be replaced, not duplicated.
7. WHEN `ctx.cancel_timer(name)` is called for a name with no pending timer THEN
   the call SHALL be a no-op.
8. WHEN `ctx.set_timer` is called with a negative delay THEN the runtime SHALL
   raise `InvalidDelayError`.
9. WHEN `ctx.random()` is called THEN it SHALL draw from the single run-wide
   seeded generator and SHALL return a float in `[0.0, 1.0)`.
10. WHEN `ctx.persist(key, value)` is called THEN the value SHALL be recorded in
    the node's durable store, which survives crash and restart.
11. WHEN `ctx.load(key)` is called for a key never persisted THEN it SHALL
    return `None`.
12. WHERE a node holds state in instance attributes rather than the durable
    store, THAT state SHALL be treated as volatile and lost on crash.

### Requirement 5 — Simulation loop

**User story:** As an engineer running a simulation, I want a single-threaded
loop with a bounded step count, so that a buggy system under test cannot hang my
test suite.

#### Acceptance criteria

1. WHEN `run(seed, nodes, workload, invariants, max_steps)` is called THEN the
   runtime SHALL call `on_start` for every node in sorted node-identifier order
   before processing any other event.
2. WHILE the queue is non-empty AND the step count is below `max_steps`, THE
   loop SHALL pop one event, advance the clock, and dispatch it.
3. WHEN the queue empties THEN the run SHALL terminate and return a success
   result carrying the seed and the step count.
4. WHEN the step count reaches `max_steps` THEN the run SHALL terminate and
   return a result flagged as step-limited, distinguishable from both success
   and failure.
5. THE default `max_steps` SHALL be 100,000.
6. THE loop SHALL run on a single thread and SHALL NOT create threads,
   processes, asyncio tasks, or sockets.
7. THE loop SHALL iterate node collections in sorted identifier order at every
   point where iteration order could affect enqueue order.

### Requirement 6 — Byte-identical reproducibility

**User story:** As an engineer who received a seed in a bug report, I want the
seed alone to reproduce the run exactly, so that the seed is a complete bug
report.

#### Acceptance criteria

1. WHEN the same seed is run twice with the same nodes and workload THEN the two
   trace outputs SHALL be byte-identical.
2. WHEN the same seed is run on a different operating system or Python 3.11+
   patch release THEN the trace output SHALL be byte-identical.
3. THE runtime SHALL construct exactly one `random.Random` instance per run,
   seeded from the run seed.
4. THE runtime SHALL NOT call `time`, `datetime`, `os.urandom`, `uuid.uuid4`, or
   `id()`, directly or indirectly.
5. THE trace renderer SHALL NOT emit any memory address, default object `repr`,
   or hash-dependent ordering.
6. THE library SHALL ship a test that runs one seed twice and asserts
   byte-identical trace output, and that test SHALL run in continuous
   integration on every commit.

### Requirement 7 — Workload driving

**User story:** As an engineer testing a system, I want to drive client
activity, so that a run does something rather than idling after start-up.

#### Acceptance criteria

1. THE `run` function SHALL accept an optional workload callable invoked with a
   context at the start of the run to seed initial events.
2. WHERE no workload is supplied, THE run SHALL proceed with only the events
   produced by `on_start`.
3. WHEN a workload enqueues events THEN those events SHALL receive sequence
   numbers from the same counter used by node-produced events.
