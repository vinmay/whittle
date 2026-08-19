# Design — Deterministic Core

## Overview

The core turns a set of user-written message-passing nodes into a pure function
of a seed. It does this by owning the three things that normally introduce
non-determinism: time, ordering, and randomness. Nodes never touch any of them
directly; they go through `Context`.

Modules in this spec: `clock.py`, `events.py`, `runtime.py`, plus the `Context`
and `Node` types re-exported from `whittle/__init__.py`.

## Architecture

```
run(seed, nodes, workload, invariants, max_steps)
        |
        +-- Random(seed)          one instance, per run
        +-- VirtualClock          integer ms, advanced only by the loop
        +-- EventQueue            heap of (time, seq, event)
        +-- NodeState per node    volatile attrs + durable store
        |
        +-- loop: pop -> advance clock -> dispatch -> record -> check
```

Dispatch is a small dictionary of handlers keyed by event type. Each handler
constructs a fresh `Context` bound to the receiving node and the current step,
calls the user's node method, and returns.

## Components

### `clock.py` — `VirtualClock`

```python
class VirtualClock:
    def __init__(self) -> None:
        self._now: int = 0

    @property
    def now(self) -> int:
        return self._now

    def advance_to(self, t: int) -> None:
        if t < self._now:
            raise NonMonotonicTimeError(self._now, t)
        self._now = t
```

Roughly 40 lines including the docstring. No other public surface. The clock has
no notion of real time and imports nothing.

### `events.py` — event types and the queue

Events are frozen dataclasses. The set is closed; adding a new event type is a
spec change.

```python
@dataclass(frozen=True)
class MessageEvent:
    at: int
    sender: str
    recipient: str
    message: Any

@dataclass(frozen=True)
class TimerEvent:
    at: int
    node: str
    name: str

@dataclass(frozen=True)
class StartEvent:
    at: int
    node: str
```

`CrashEvent` and `RestartEvent` are declared here but are only produced by the
fault-injection spec.

`EventQueue` wraps `heapq` over `(at, seq, event)` tuples:

```python
class EventQueue:
    def __init__(self) -> None:
        self._heap: list[tuple[int, int, Any]] = []
        self._seq: int = 0
        self.history: list[tuple[int, int, Any]] = []

    def push(self, event) -> int:
        seq = self._seq
        self._seq += 1
        heapq.heappush(self._heap, (event.at, seq, event))
        return seq

    def pop(self) -> tuple[int, int, Any]:
        if not self._heap:
            raise EmptyQueueError()
        item = heapq.heappop(self._heap)
        self.history.append(item)
        return item
```

**Determinism note:** the tuple's third element is only ever reached by
`heapq`'s comparison if `(at, seq)` ties, and `seq` is unique by construction, so
events are never compared to each other. This is why the sequence number sits
between the time and the payload, and why it must never be removed.

Timer cancellation uses the tombstone approach rather than heap surgery: a
cancelled timer's name is removed from the node's live-timer map, and when the
timer event is later popped, the runtime checks the map and drops the event if
the name is no longer registered with the matching generation counter. Removing
entries from the middle of a heap would require a rebuild whose ordering is
harder to reason about.

### `runtime.py` — the loop

```python
def run(seed, nodes, workload=None, invariants=(), max_steps=100_000):
    rng = Random(seed)
    clock = VirtualClock()
    queue = EventQueue()
    state = {nid: NodeState(nid) for nid in sorted(nodes)}

    for nid in sorted(nodes):
        queue.push(StartEvent(at=0, node=nid))
    if workload is not None:
        workload(WorkloadContext(clock, queue, rng))

    step = 0
    while step < max_steps:
        try:
            at, seq, event = queue.pop()
        except EmptyQueueError:
            return Success(seed=seed, steps=step)
        clock.advance_to(at)
        dispatch(event, nodes, state, clock, queue, rng)
        step += 1
        # invariant evaluation hooks in here — see the invariant-checking spec
    return StepLimited(seed=seed, steps=step)
```

The three result types — `Success`, `StepLimited`, `Failure` — are frozen
dataclasses in `runtime.py`. `Failure` is populated by the invariant-checking
spec and carries the seed, the violated invariant, the recorded fault schedule,
and the queue history.

### `Context`

`Context` is constructed per dispatch, not per node, and closes over the clock,
the queue, the RNG, and the receiving node's state. It is deliberately not
reusable across steps, so a node that stashes a context and uses it later gets
a clearly wrong `now` rather than a subtly wrong one; a generation check raises
`StaleContextError` in that case.

```python
class Context:
    def __init__(self, node_id, clock, queue, rng, state, nodes): ...

    @property
    def now(self) -> int: ...
    def send(self, to: str, msg: Any) -> None: ...
    def set_timer(self, name: str, delay_ms: int) -> None: ...
    def cancel_timer(self, name: str) -> None: ...
    def random(self) -> float: ...
    def persist(self, key: str, value: Any) -> None: ...
    def load(self, key: str) -> Any: ...
```

`send` is where the fault-injection spec hooks in. In this spec it enqueues a
`MessageEvent` at `now + base_latency`. The seam is a single call to a network
object supplied by the runtime, so fault policies drop in without touching
`Context`.

### `NodeState`

```python
@dataclass
class NodeState:
    node_id: str
    durable: dict[str, Any] = field(default_factory=dict)
    timers: dict[str, int] = field(default_factory=dict)  # name -> generation
    running: bool = True
```

`durable` is the `persist` / `load` store. It survives crash and restart; the
node object's instance attributes do not. Modelling volatile against persistent
state is what makes the bundled examples realistic — the most common real
distributed bug is state that should have been durable and was not.

## Data flow for one message

1. Node A's handler calls `ctx.send("n2", msg)`.
2. `Context.send` asks the network for a delivery decision (base latency in this
   spec; a fault decision once fault injection lands).
3. A `MessageEvent(at=now+latency, sender="n1", recipient="n2", message=msg)` is
   pushed, receiving sequence number `k`.
4. The loop eventually pops it, advances the clock to `at`, and dispatches.
5. Dispatch checks `state["n2"].running`; if the node is crashed, the event is
   recorded as dropped and no handler runs.
6. A fresh `Context` is built for `n2` and `on_message` is called.

## Error handling

All exceptions derive from `WhittleError` in `errors.py`:

| Exception | Raised when |
|---|---|
| `NonMonotonicTimeError` | An event is popped with `at` earlier than `now` |
| `EmptyQueueError` | Internal signal that the queue drained |
| `UnknownNodeError` | `ctx.send` names a node not in the node set |
| `InvalidDelayError` | `set_timer` receives a negative delay |
| `StaleContextError` | A context is used outside the step that created it |
| `NodeHandlerError` | A user handler raised; wraps the original exception |

`NodeHandlerError` carries the seed, the step, the node identifier, and the
original traceback, so a crash in the system under test is still a reproducible
bug report rather than a bare stack trace.

## Testing strategy

1. **The determinism test.** Run one seed twice, assert byte-identical trace
   output. Runs in CI on every commit. This is the load-bearing test.
2. **Ordering test.** Enqueue several events at the same time from different
   nodes; assert dispatch follows insertion order.
3. **Clock test.** Assert `now` is unchanged across a `sleep` in the harness, and
   that `advance_to` backwards raises.
4. **Timer tests.** Set, replace, cancel, cancel-nonexistent, negative delay.
5. **Persistence test.** Persist a value, crash the node, restart, assert the
   value loads and that a volatile attribute is gone.
6. **Cross-platform check.** The determinism test asserts against a checked-in
   golden trace file for a fixed seed, catching hash-order and platform drift.
7. **Static determinism check.** A test greps the package source for `time.`,
   `datetime`, `os.urandom`, `uuid4`, and `id(` and fails on any hit outside
   comments.

## Design decisions

- **Integer milliseconds, not floats.** Float arithmetic invites
  platform-dependent rounding, and rounding differences would break byte-identical
  replay.
- **Sequence number in the sort key, not a stable-sort assumption.** Explicit
  beats implicit, and `heapq` is not documented as stable.
- **Context per dispatch.** Prevents a node from holding a live handle to the
  runtime across steps.
- **Tombstone timer cancellation.** Avoids mutating the heap and keeps sequence
  numbers meaningful.
- **Closed event type set.** New event types are spec changes because each one
  is a new source of ordering behaviour.
