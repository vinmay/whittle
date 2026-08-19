# Design — Fault Injection

## Overview

`network.py` owns the decision of what happens to a message. `faults.py` owns
the record of what was decided. The split matters: the network is the policy
engine, the schedule is the artefact, and the shrinker only ever manipulates the
artefact.

The central design decision is the **decision point key** — a deterministic
address for each place in the run where a fault could be applied. Recording a
fault against its key, and looking a fault up by key during schedule-driven
replay, is what makes shrinking possible without object identity.

## Decision point keys

A decision point key is a tuple of primitives:

```python
@dataclass(frozen=True, order=True)
class DecisionKey:
    kind: str        # "send" | "crash_check" | "partition_check"
    ordinal: int     # nth decision point of this kind in the run
```

The ordinal is drawn from a per-kind counter that increments at every decision
point, whether or not a fault is applied. Because the core loop is deterministic,
the nth send in a run is always the same send — so the key is stable across runs
of the same seed, and stable across a run in which some other fault was removed,
provided the removal did not change the sequence of sends.

Removing a fault *can* change subsequent sends: if a dropped message is now
delivered, the recipient may send more messages, shifting later ordinals. This is
accepted and handled at the shrinker level: a candidate schedule that no longer
matches is simply a candidate that does not reproduce the failure, and the
shrinker discards it. The alternative — content-addressed keys over message
payloads — was rejected because payloads are user objects and may not be
hashable or stably renderable.

## Components

### `FaultPolicy`

```python
@dataclass(frozen=True)
class FaultPolicy:
    drop_prob: float = 0.05
    delay_prob: float = 0.15
    delay_ms: tuple[int, int] = (50, 2_000)
    duplicate_prob: float = 0.02
    partition_prob: float = 0.01
    partition_ms: tuple[int, int] = (1_000, 10_000)
    crash_prob: float = 0.01
    restart_ms: tuple[int, int] = (500, 5_000)
    base_latency_ms: tuple[int, int] = (1, 50)
    clock_skew_ms: tuple[int, int] = (0, 0)
```

`FaultPolicy.no_faults()` returns an instance with every probability at zero and
a fixed base latency, for baseline runs and for confirming a fixed system stays
fixed. `__post_init__` validates ranges and raises `InvalidPolicyError`.

### Fault records

```python
@dataclass(frozen=True, order=True)
class Fault:
    key: DecisionKey
    kind: str            # drop | delay | duplicate | partition | crash | restart
    at: int              # virtual time
    participants: tuple[str, ...]   # sorted
    magnitude: int = 0   # delay ms, partition duration, restart delay
```

`participants` is a sorted tuple so that rendering and comparison are stable.
`magnitude` is an integer for the same reason `now` is: floats invite platform
rounding differences.

### `FaultSchedule`

```python
class FaultSchedule:
    def __init__(self, faults: Sequence[Fault] = ()) -> None:
        self._faults = tuple(faults)
        self._by_key = {f.key: f for f in self._faults}

    def __iter__(self) -> Iterator[Fault]: ...
    def __len__(self) -> int: ...
    def lookup(self, key: DecisionKey) -> Fault | None: ...
    def without(self, fault: Fault) -> "FaultSchedule": ...
    def subset(self, keep: Iterable[Fault]) -> "FaultSchedule": ...
    def to_text(self) -> str: ...
    @classmethod
    def from_text(cls, text: str) -> "FaultSchedule": ...
```

Immutable throughout. `to_text` emits one fault per line, fields in fixed order,
integers only — no JSON float formatting, no dict ordering questions. The format
is diffable, which matters because comparing a schedule before and after shrinking
is how a user sees which faults were essential.

### `SimNetwork`

The network is the seam `Context.send` was built against in the core spec.

```python
class SimNetwork:
    def __init__(self, rng, policy, recorder, schedule=None): ...

    def on_send(self, at, sender, recipient, message) -> list[MessageEvent]:
        key = self._next_key("send")
        decision = self._decide(key, at, sender, recipient)
        return self._materialise(decision, at, sender, recipient, message)
```

`_decide` is the only place the two modes diverge:

- **RNG-driven** (`schedule is None`): draw against the policy, in a fixed order
  — drop, then duplicate, then delay — so the number and order of draws depends
  only on the decisions taken.
- **Schedule-driven**: `schedule.lookup(key)`; apply the recorded fault exactly,
  including its magnitude, or deliver normally if there is no entry. The RNG is
  not consulted for fault decisions at all in this mode.

Base latency is drawn from the RNG in both modes when no fault applies, which is
safe because the RNG draw sequence in schedule-driven mode is a deterministic
function of the schedule.

**Partitions** are held as an active-window record:

```python
@dataclass(frozen=True)
class Partition:
    group_a: tuple[str, ...]   # sorted
    group_b: tuple[str, ...]   # sorted
    until: int
```

Cross-group delivery is checked at **delivery** time, not send time, so a message
sent before a partition and delivered during it is dropped — which is the
realistic behaviour and the one that produces stale-lease bugs.

### Crash and restart

Crash decisions are evaluated at a `crash_check` decision point, taken once per
dispatched step rather than per send, so crashes are not correlated with message
volume. On crash:

1. `NodeState.running = False`.
2. Volatile state discarded — the node object is dropped entirely.
3. Pending timers cleared from `NodeState.timers`; their tombstoned events are
   dropped when popped.
4. Durable store retained.
5. A `RestartEvent` enqueued at `now + restart_delay`.
6. A `crash` fault recorded.

On restart, a fresh instance is constructed via the node factory the run was
given, the durable store is reattached, `running` becomes true, and `on_start` is
called. A `restart` fault is recorded.

This is why the run signature takes node **factories** rather than node
instances: a restart needs a genuinely new object, and reusing the instance would
leak volatile state across the crash and hide exactly the class of bug the
examples are built to demonstrate.

### Clock skew (optional)

Offsets are drawn once at run start, in sorted node order, and stored in
`NodeState`. `Context.now` returns `clock.now + offset`. The queue continues to
order by true global time; the trace renders true time with a skew column.

Optional, because neither bundled example needs clock skew to surface its bug.
It is specified here so that adding it later does not require rethinking how
`ctx.now` relates to queue ordering — the distinction between per-node observed
time and true global time is the part that is easy to get wrong.

## Interaction with the core

The only change to the core spec's modules is that `Context.send` delegates to
`SimNetwork.on_send` and enqueues whatever events come back — zero, one, or two.
`runtime.py` gains an optional `schedule` parameter and threads it into the
network. No other core code changes — which is the payoff for specifying the
network seam in `deterministic-core` rather than discovering the need for it here.

## Testing strategy

1. **Per-fault occurrence tests.** For each kind, sweep bounded seeds and assert
   the fault occurs at least once. Guards against a policy that silently never
   fires.
2. **Reordering test.** Assert that for some seed, two messages sent A-then-B are
   delivered B-then-A. Reordering is a consequence of delay and must be observed,
   not assumed.
3. **The replay-under-faults gate test.** A seeded run with drops, delays, and a
   partition replays byte-identically from the seed alone, and byte-identically
   from its recorded schedule.
4. **Round-trip test.** `FaultSchedule.from_text(s.to_text()) == s`.
5. **Subset semantics test.** `without` removes exactly one fault and preserves
   the order of the rest.
6. **Durability test.** Persist, crash, restart, assert the durable value
   survives and the volatile attribute does not.
7. **Partition boundary test.** A message sent before a partition and scheduled
   for delivery during it is dropped; the same message with the partition healed
   earlier is delivered.
8. **Already-crashed test.** A crash decision against a crashed node is a no-op
   and records nothing.

## Risk

This spec carries the project's principal technical risk. Fault injection is
where determinism is most easily lost, because it is the first module that both
consumes randomness and branches on it.

The two failure modes to watch:

1. **Draw-count divergence.** If the number of RNG draws per send depends on
   anything other than the decisions taken — a short-circuit evaluated in a
   different order, a draw inside a branch that is sometimes skipped — then two
   runs of one seed diverge after the first difference, and every later event is
   unrelated. This is why `_decide` draws in a fixed order and why the draw count
   is asserted in tests rather than assumed.
2. **Unsorted iteration feeding a draw.** Partition group selection iterates node
   identifiers. If that iteration is over a `set`, group membership varies with
   hash randomisation between processes, and replay fails across machines while
   passing locally. Sorted iteration everywhere an RNG draw depends on ordering is
   a hard rule, and the gate test asserts it.

Both modes fail loudly against the gate test rather than silently, which is the
reason the gate exists as an explicit task and blocks the downstream spec.
