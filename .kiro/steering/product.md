---
inclusion: always
---

# Product Steering — Whittle

## One-liner

Deterministic simulation testing for Python message-passing systems, with
automatic trace minimisation.

## The problem

Distributed-systems bugs — split-brain, stale leases, lost acknowledgements,
double-commit — appear only under a specific interleaving of message delay,
reordering, and node restart. Real networks produce those interleavings randomly
and rarely. A CI failure that happens once in 5,000 runs cannot be reproduced,
so it cannot be debugged.

## The approach

Eliminate every source of non-determinism except one seeded RNG, so that the
entire execution becomes a pure function of the seed.

- **Virtual clock** — time is a counter that only advances when the event queue
  says so. A 30-second election timeout costs zero real milliseconds.
- **Simulated network** — messages become future events on a priority queue.
  No sockets anywhere.
- **Single thread** — all nodes run in one loop. No concurrency, therefore no
  interleaving non-determinism.
- **One seeded RNG** — drives every fault decision. Same seed produces a
  byte-identical run.
- **Invariant checkers** — user predicates evaluated after every event; the
  first violation halts the run.
- **The seed is the bug report** — `whittle replay <seed>` reproduces exactly.
- **Trace minimisation** — delta debugging over the injected fault list reduces
  a 300-fault failing run to the handful of faults that actually matter.

## Why trace minimisation

Finding the bug is half the job. Handing the engineer a six-event reproduction
instead of a four-thousand-event log is the other half. Trace minimisation is
the capability the project is built around; a design change that weakens it
changes what Whittle is, and should be treated that way.

## Explicit non-goals

Whittle does not make arbitrary Python deterministic. No thread interception, no
syscall hooks, no asyncio patching, no hypervisor. Systems under test are written
against the `Node` / `Context` contract, and that constraint is a deliberate
design decision rather than an omission: bounding what the simulator must control
is what keeps the implementation small enough to be correct.

Also out of scope: partial writes, disk corruption, byzantine faults, data races
inside a single node, and any bug the user's invariants do not describe.

## Claims discipline

Deterministic simulation testing is an established technique with existing
implementations. Whittle's claim is narrow and specific: a pure-Python,
zero-dependency, pytest-native tool that **minimises the failing trace**.

**Rule: never claim to have originated the technique.** Any statement about what
Whittle is first or only in doing must be verifiable, scoped precisely, and
supported by `docs/related-work.md`. An overstated claim invalidates the accurate
ones around it.

## Audience

Backend and distributed-systems engineers who already write Python services and
already suspect they have interleaving bugs they cannot reproduce.

## Success criteria

1. `pip install whittle` works offline with zero runtime dependencies.
2. A user clones the repo and reproduces the documented output exactly, because
   the run is deterministic.
3. The bundled examples contain realistic, clearly-labelled bugs — not toys.
4. A failing run of hundreds of faults shrinks to fewer than ten, and the
   minimised schedule still reproduces the same invariant violation.
