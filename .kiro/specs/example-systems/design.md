# Design — Example Systems

## Overview

Two examples, each a directory with `node.py`, `sim.py`, and `NOTES.md`. Both are
deliberately simplified, both carry a labelled injected bug, and both are covered
by tests that fail if the bug stops being findable.

The design question for both is the same: make the bug realistic enough to be
convincing and small enough to read in two minutes. The answer in both cases is to
pick a bug of omission — a missing `persist`, a missing lease re-check — because
omissions are what engineers actually ship, and because a missing line is easier
to see than a wrong line.

## Election example

### The system

Three nodes, term-based election, four message types:

```python
@dataclass(frozen=True)
class RequestVote:
    term: int
    candidate: str

@dataclass(frozen=True)
class VoteGranted:
    term: int
    voter: str

@dataclass(frozen=True)
class Heartbeat:
    term: int
    leader: str
```

Node behaviour:

- Volatile: `role` (`follower` / `candidate` / `leader`), `votes_received`.
- Durable: `term`, and — in the fixed version — `voted_for`.
- `on_start` reads `term` from the durable store and sets an election timeout with
  a randomised delay from `ctx.random()`.
- On election timeout: increment term, persist it, become candidate, vote for
  self, send `RequestVote` to the other nodes in sorted order.
- On `RequestVote`: grant the vote if the candidate's term is at least our term
  and we have not already voted in that term.
- On `VoteGranted`: count votes; at two of three, become leader and start sending
  heartbeats.
- On `Heartbeat` with a term at least ours: step down to follower.

Roughly 80 lines. Reading it requires no background in consensus protocols, and
`NOTES.md` states explicitly that it is not an implementation of any published
algorithm.

### The bug

```python
def on_message(self, ctx, sender, message):
    if isinstance(message, RequestVote):
        if message.term >= self.term and self.voted_for is None:
            self.voted_for = message.candidate   # DELIBERATE BUG:
            # voted_for is volatile only. The fix is one line:
            #     ctx.persist("voted_for", message.candidate)
            # Without it, a crash after voting loses the vote record, and the
            # node can vote a second time in the same term after restart —
            # which lets two candidates each reach quorum. See NOTES.md.
            ctx.send(sender, VoteGranted(term=message.term, voter=self.node_id))
```

The failure path Whittle must find:

1. `n1` times out, becomes candidate at term 4, requests votes.
2. `n2` grants its vote to `n1`. `n1` now has two votes of three — leader.
3. `n2` crashes. Its `voted_for` was volatile; the durable `term` survives.
4. `n2` restarts, reloads term 4, and has no record of having voted.
5. `n3` times out and requests votes at term 4. `n2` grants — its second vote in
   term 4.
6. `n3` reaches quorum. Two leaders at term 4. `at_most_one_leader` fires.

This requires a crash landing in a specific window relative to a vote, which is
exactly the kind of interleaving that occurs once in thousands of real runs and
reliably within a bounded seed sweep here.

### The invariant

```python
@whittle.invariant
def at_most_one_leader(view):
    leaders = [n for n in view.nodes()
               if view.running(n) and view[n].role == "leader"]
    return len(leaders) <= 1
```

Five lines including the decorator. The `view.running(n)` guard is not
incidental: a crashed node has no live instance, so an invariant that skips the
guard raises `NodeCrashedError` rather than returning false. Having the example
demonstrate the correct form is part of the example's job.

### The fixed variant

`node_fixed.py` differs by exactly one line — the `ctx.persist` call — with a
test asserting 1,000 seeds pass. This is what closes the demonstration: add the
line, rerun, clean.

## Lock example

### The system

One coordinator, two clients, lease-based mutual exclusion.

```python
@dataclass(frozen=True)
class AcquireRequest:
    client: str

@dataclass(frozen=True)
class LeaseGranted:
    client: str
    until: int      # virtual ms

@dataclass(frozen=True)
class Renew:
    client: str
```

- The coordinator grants a lease of 3,000 virtual ms and persists the holder and
  the expiry. On expiry — via `ctx.set_timer` — it clears the holder and may grant
  to a waiting client.
- A client holding the lease renews every 1,000 ms and considers itself the holder
  while `held` is true.

### The bug

```python
def on_timer(self, ctx, name):
    if name == "renew":
        ctx.send("coord", Renew(client=self.node_id))
        ctx.set_timer("renew", 1_000)
        # DELIBERATE BUG: the client keeps `self.held = True` regardless of
        # whether renewals are being acknowledged. A correct client treats
        # a missed renewal window as lease loss:
        #     if ctx.now - self.last_ack > LEASE_MS: self.held = False
        # See NOTES.md.
```

The failure path: a partition separates the holder from the coordinator. Renewals
are dropped. The coordinator's lease timer fires and it grants to the other
client. The partition heals. Both clients report `held is True`. Mutual exclusion
violated.

This exercises a different fault kind — partition rather than crash — and a
different code path — timers rather than message handling — which is the reason
for having a second example at all.

```python
@whittle.invariant
def mutual_exclusion(view):
    holders = [n for n in view.nodes()
               if view.running(n) and getattr(view[n], "held", False)]
    return len(holders) <= 1
```

Optional. The election example carries the demonstration on its own; this one
exists to show the tool is not tuned to a single bug shape.

## The `sim.py` contract

Both examples expose the same four functions, as specified in the CLI design:

```python
def nodes(): ...        # required; identifier -> zero-arg factory
def workload(ctx): ...  # optional
def invariants(): ...   # optional, warned about if absent
def policy(): ...       # optional, defaults to FaultPolicy()
```

The factory form matters: restart constructs a fresh instance, so returning
instances rather than factories would leak volatile state across a crash and hide
the very bug the election example exists to show. The examples therefore also
serve as the reference for getting this right.

## `NOTES.md` structure

Each example's note contains, in order:

1. What the system does, in three sentences.
2. The bug, with the source excerpt.
3. Why it is realistic — the same omission in real systems.
4. How Whittle finds it: the command, the first failing seed, the fault count.
5. The minimised trace, **pasted from actual output**, not written by hand.
6. The fix, as a one-line diff.
7. A plain statement that this is a simplified teaching example with a
   deliberately injected bug.

Point 5 is a hard rule. A hand-written trace in the documentation that does not
match what the tool prints is the fastest possible way to lose a reader's trust,
and it is trivially checkable by anyone who runs the command.

## Testing strategy

Per example:

1. A bounded sweep finds the expected invariant violation.
2. The documented failing seed still fails with the same failure signature —
   this test is what stops a refactor silently changing seed behaviour and
   invalidating the documentation.
3. Shrinking the documented seed yields fewer than ten faults.
4. The election fixed variant survives 1,000 seeds.
5. The trace excerpts in `NOTES.md` are regenerated by a script rather than
   edited, so they cannot drift.

All of these run in CI on every commit.

## Design decisions

- **Simplified, not modelled on a published algorithm.** A partial implementation
  of a named protocol attracts accurate criticism that it is not that protocol,
  and the tool is what is on display.
- **Bugs of omission.** They are what engineers actually ship, and a missing line
  is legible.
- **Volatile against durable state made visible in the source.** The distinction
  is the point of both bugs, so the source must show it rather than hide it behind
  an abstraction.
- **A fixed variant, not just a described fix.** Showing the bug gone after the
  one-line change requires a real file that a user can run, not a claim in prose.
- **Documented failing seeds, asserted in tests.** The documentation cites
  specific seeds, so the specific seeds must be covered by tests.
- **Traces pasted from real output.** Non-negotiable.
