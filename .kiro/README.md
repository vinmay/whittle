# Kiro workspace

This directory holds the Kiro steering documents and specs that drive Whittle's
development. Each feature is specified as requirements, then designed, then broken
into tasks, and the code is written against those tasks.

## Steering

Always-included context that applies to every spec and every task.

| File | Scope |
|---|---|
| `steering/product.md` | What Whittle is, why minimisation matters, non-goals, claims discipline |
| `steering/tech.md` | Python 3.11+, zero dependencies, the six determinism rules, testing bar |
| `steering/structure.md` | Repository layout, dependency direction, naming, feature priority |

The six determinism rules in `steering/tech.md` are the project's load-bearing
constraint. Every spec's acceptance criteria trace back to them.

## Specs

Each spec is a directory containing `requirements.md` (user stories with EARS
acceptance criteria), `design.md` (architecture and design decisions), and
`tasks.md` (an implementation checklist with requirement references).

| # | Spec | What it covers |
|---|---|---|
| 1 | `deterministic-core` | Virtual clock, event queue, run loop, `Node` / `Context` contract |
| 2 | `fault-injection` | Fault policies, fault schedule, record and schedule-driven replay |
| 3 | `invariant-checking` | Predicate registration, evaluation, failure signatures, seed sweeps |
| 4 | `trace-minimisation` | Delta debugging over the fault schedule, trace rendering |
| 5 | `cli-and-pytest-plugin` | `run`, `replay`, `shrink`, `@simulate` |
| 6 | `example-systems` | Election example with a persistence bug, lock example with a lease bug |

Specs are numbered by dependency, and that is the build order. Downstream specs
reference upstream ones; upstream specs never reference downstream ones. The
election example is built alongside `invariant-checking`, because an oracle with
nothing to catch cannot be verified.

## Gates

Four verifiable gates mark the points where the project's central guarantee is
either demonstrated or known to be broken. Each is defined as a task at the end
of the relevant `tasks.md`, and each must pass before the next spec begins.

1. **Determinism** — two nodes exchange messages; one seed produces
   byte-identical trace output across two runs.
2. **Replay under faults** — a seeded run with drops, delays, and a partition
   replays byte-identically from the seed alone, and from its recorded schedule.
3. **Detection** — sweeping seeds 1..1000 over the election example finds the
   split-brain, and the failing seed replays.
4. **Minimisation** — the split-brain shrinks from hundreds of faults to under
   ten, and the minimised schedule still reproduces.

Gate 2 is the load-bearing one. Everything downstream — invariant reporting,
shrinking, the CLI — assumes a run is a pure function of its seed and schedule.
If that is not true, nothing built on top of it is trustworthy.
