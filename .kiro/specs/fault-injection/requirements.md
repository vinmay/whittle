# Requirements — Fault Injection

## Introduction

Fault injection is what makes the simulator find bugs rather than merely run
systems. Every message send is a decision point where the seeded RNG may drop,
delay, or duplicate the message; nodes may crash and restart; the network may
partition. Every applied fault is appended to a `FaultSchedule`.

The schedule is the unit of replay and the unit of shrinking. This means the
runtime must accept an explicit schedule as an alternative to consulting the
RNG — and that path must exist from the day fault injection lands, because
retrofitting it later is painful.

This spec covers `network.py` and `faults.py`.

## Glossary

- **Fault** — a single applied perturbation, recorded with enough detail to
  reapply it exactly.
- **Fault policy** — the configurable probabilities and bounds that the RNG is
  evaluated against.
- **Fault schedule** — the ordered list of faults applied during a run.
- **Decision point** — a place in the run where the runtime consults either the
  RNG or the explicit schedule: a message send, a scheduled crash check, a
  partition-window boundary.
- **Schedule-driven mode** — a run that takes fault decisions from a supplied
  schedule instead of the RNG.

## Requirements

### Requirement 1 — Fault policy configuration

**User story:** As an engineer, I want to configure how hostile the simulated
network is, so that I can tune between finding rare bugs and keeping runs short.

#### Acceptance criteria

1. THE library SHALL provide a `FaultPolicy` value type with fields for drop
   probability, delay probability, delay bounds, duplicate probability,
   partition probability, partition duration bounds, crash probability, restart
   delay bounds, and base latency bounds.
2. WHERE no policy is supplied, THE runtime SHALL use a documented default
   policy with non-zero drop, delay, and crash probabilities.
3. THE library SHALL provide a named `no_faults` policy in which every fault
   probability is zero, for baseline runs.
4. WHEN a policy is constructed with a probability outside `[0.0, 1.0]` or with
   an inverted bound pair THEN construction SHALL raise `InvalidPolicyError`.
5. THE policy SHALL be a frozen value type so that it cannot drift mid-run.

### Requirement 2 — Message faults

**User story:** As an engineer, I want messages to be dropped, delayed,
reordered, and duplicated, so that my system is tested against the network
behaviours that cause real bugs.

#### Acceptance criteria

1. WHEN a node calls `ctx.send` THEN the network SHALL evaluate the fault policy
   against the seeded RNG exactly once for that send.
2. WHEN a drop is decided THEN no delivery event SHALL be enqueued and a `drop`
   fault SHALL be recorded.
3. WHEN a delay is decided THEN the delivery event SHALL be enqueued at `now`
   plus a delay drawn from the policy's delay bounds, and a `delay` fault SHALL
   be recorded with the drawn value.
4. WHEN a duplicate is decided THEN two delivery events SHALL be enqueued with
   independently drawn latencies, and a `duplicate` fault SHALL be recorded.
5. WHERE no fault is decided, THE delivery event SHALL be enqueued at `now` plus
   a base latency drawn from the policy, and no fault SHALL be recorded.
6. THE network SHALL make reordering possible as a consequence of differing
   delays, and the test suite SHALL assert that reordering actually occurs for
   at least one seed rather than assuming it.
7. THE number of RNG draws per send SHALL depend only on the decisions taken and
   SHALL be identical between two runs of the same seed.

### Requirement 3 — Partitions

**User story:** As an engineer testing consensus, I want the network to split
into groups that cannot talk to each other, so that split-brain bugs surface.

#### Acceptance criteria

1. WHEN a partition is decided THEN the node set SHALL be split into two
   disjoint groups whose membership is drawn deterministically from the seeded
   RNG over sorted node identifiers.
2. WHILE a partition is active, EVERY message whose sender and recipient are in
   different groups SHALL be dropped.
3. WHILE a partition is active, messages within the same group SHALL be
   unaffected.
4. WHEN a partition's duration expires THEN the partition SHALL heal and
   subsequent cross-group messages SHALL be delivered normally.
5. WHEN a partition begins THEN a `partition` fault SHALL be recorded carrying
   both group memberships as sorted lists and the healing time.
6. WHERE a partition is active, messages already in flight across the boundary
   SHALL be dropped at delivery time, not at send time.

### Requirement 4 — Crash and restart

**User story:** As an engineer, I want nodes to crash and rejoin, so that bugs
in state durability surface.

#### Acceptance criteria

1. WHEN a crash is decided for a node THEN the node's volatile state SHALL be
   discarded, its pending timers SHALL be cancelled, and its `running` flag SHALL
   become false.
2. WHEN a node crashes THEN its durable store written through `ctx.persist`
   SHALL survive unchanged.
3. WHILE a node is crashed, messages addressed to it SHALL be dropped at
   delivery time and recorded as such.
4. WHEN a node crashes THEN a restart event SHALL be enqueued at a delay drawn
   from the policy's restart bounds.
5. WHEN a node restarts THEN a fresh node instance SHALL be constructed, its
   durable store SHALL be reattached, and `on_start` SHALL be called again.
6. WHEN a crash or a restart occurs THEN a `crash` or `restart` fault SHALL be
   recorded with the node identifier and the virtual time.
7. THE runtime SHALL NOT crash a node that is already crashed.

### Requirement 5 — Clock skew (stretch)

**User story:** As an engineer, I want per-node clock offsets, so that
timeout-based logic is tested against disagreeing clocks.

#### Acceptance criteria

1. WHERE clock skew is enabled in the policy, EACH node SHALL be assigned a
   fixed offset drawn deterministically at run start.
2. WHEN a node reads `ctx.now` THEN it SHALL receive the global virtual time
   plus that node's offset.
3. THE event queue SHALL continue to order events by true global virtual time,
   unaffected by any node's offset.
4. THE trace SHALL render true global time, with per-node skew reported
   separately.
5. THIS requirement is optional; no bundled example depends on clock skew to
   surface its bug.

### Requirement 6 — Fault schedule recording

**User story:** As an engineer receiving a failing run, I want the exact list of
applied faults, so that the failure can be replayed and shrunk.

#### Acceptance criteria

1. WHEN any fault is applied THEN it SHALL be appended to the run's
   `FaultSchedule` in application order.
2. EACH recorded fault SHALL carry its kind, its virtual time, its participants,
   and any drawn magnitude, and SHALL carry a stable identifier unique within the
   schedule.
3. THE `FaultSchedule` SHALL support `without(fault)` returning a new schedule
   with that fault removed and all others unchanged.
4. THE `FaultSchedule` SHALL support subsetting to an arbitrary ordered subset
   of its faults.
5. THE `FaultSchedule` SHALL serialise to and deserialise from a deterministic
   text format with sorted keys and no floating-point ambiguity.
6. THE `FaultSchedule` SHALL be immutable; every mutation operation SHALL return
   a new schedule.

### Requirement 7 — Schedule-driven replay

**User story:** As the shrinker, I want to re-run a seed with a modified fault
schedule, so that I can test whether a fault is necessary for the failure.

#### Acceptance criteria

1. THE `run` function SHALL accept an optional explicit `FaultSchedule`.
2. WHERE an explicit schedule is supplied, THE network SHALL take every fault
   decision from the schedule and SHALL NOT consult the RNG for fault decisions.
3. WHEN a decision point is reached that has a matching fault in the supplied
   schedule THEN that fault SHALL be applied exactly as recorded, including its
   drawn magnitude.
4. WHEN a decision point is reached that has no matching fault in the supplied
   schedule THEN no fault SHALL be applied and the message SHALL be delivered
   normally.
5. WHEN a seed is run in RNG-driven mode and then re-run in schedule-driven mode
   with the recorded schedule THEN both runs SHALL produce byte-identical trace
   output.
6. WHERE a supplied schedule contains a fault whose decision point is never
   reached, THE run SHALL ignore it rather than fail.
7. THE matching of a recorded fault to a decision point SHALL depend only on
   deterministic run-position data and SHALL NOT depend on object identity.

### Requirement 8 — Fault injection determinism

**User story:** As an engineer, I want fault injection to preserve the core
determinism guarantee, so that seeds remain complete bug reports.

#### Acceptance criteria

1. WHEN a seeded run with drops, delays, and a partition is executed twice THEN
   both runs SHALL produce byte-identical trace output.
2. THE network SHALL draw from the single run-wide RNG and SHALL NOT create its
   own generator.
3. THE network SHALL iterate node identifiers in sorted order at every point
   where iteration order affects an RNG draw.
4. THE test suite SHALL contain a test per fault kind asserting that the fault
   actually occurs for at least one seed in a bounded sweep.
