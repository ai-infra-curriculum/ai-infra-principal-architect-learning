# Exercise 04 — Roadmap

**Time:** 3–5 hours.
**Output:** one roadmap, four to eight quarters, with
dependencies and reversibility annotated.
**Prereq:** Exercises 01–03 complete, same org, same bet.

## The prompt

Turn the strategy memo into a quarter-by-quarter plan a
principal architect can actually hand to senior architects
without a translation layer.

A principal architect's roadmap is not a Gantt chart. It is
a sequence of reversible-until-proven decisions: each
quarter commits to a step, each step opens a decision, each
decision either narrows the architecture or exposes a
stopping point. If every quarter is "continue previous
work," you have written a plan, not a roadmap.

## What to produce

A single roadmap covering four to eight quarters. Each
quarter has three fields.

### Per-quarter structure

1. **The decision being made this quarter.**
   One sentence. What is being chosen that the previous
   quarter deliberately left open. Example: "Choose
   between a single shared serving runtime and a
   per-business-unit runtime, informed by Q1's measured
   latency and cost from the pilot."

2. **The step taken to make that decision legible.**
   The concrete work. A pilot in two business units, a
   benchmark against two candidate runtimes, a migration
   of one reference workload, a draft standard reviewed
   by the architecture review board. Size matters: if a
   step cannot be completed by a four-person team in one
   quarter, it is really two steps.

3. **Reversibility.**
   What it would cost to undo this quarter if the
   following quarter's evidence said "wrong direction."
   State a specific cost — "one quarter of migration
   work" or "we lose the vendor concession" — not "low"
   or "medium." Reversibility declines as the roadmap
   progresses; that is fine, but the point of writing it
   down is to see where and when.

## Dependency annotations

For each quarter, list:

- **Upstream dependencies.** What has to be true for this
  quarter's step to succeed — a hiring plan closed, a
  procurement approved, another team's work landed. If an
  upstream dependency is not under your control, name the
  owner.
- **Downstream unlocks.** What later quarters this step
  enables. The point is not forward planning — it is to
  catch roadmap bits that unlock *nothing* and therefore
  do not need to be in quarter N.

Use dependencies to check the roadmap: if Q4 depends on
work that Q1 did not start, you need to re-sequence or
cut.

## Stopping points

Explicitly mark at least two quarters as *stopping points*:
quarters at the end of which the organization could
reasonably decide to stop, accept the partial outcome, and
keep the gains so far. "No stopping points" is a red flag —
it means the only way to get value from the program is to
finish it, and programs that must finish are the ones that
die when a priority shifts.

## What good looks like

- A senior architect could run their own team's work from
  this roadmap for a quarter without asking you what you
  meant.
- Finance can cost each quarter independently. The team
  size is named.
- The reversibility column has at least one entry that
  says "none — this is a one-way door" and at least two
  entries that say the specific cost of reversing.
- The stopping points are real. A reader can describe
  what gets kept at each.
- At least one dependency is on another VP's organization.
  Org-wide architectures that depend only on your own org
  are either too small or hiding the dependency.

## Common failure modes

- **Monotonic maximalism.** Every quarter adds, no quarter
  consolidates or cuts. Real roadmaps include quarters
  that remove things.
- **Boiling-frog commitments.** Each quarter is
  individually small, but the cumulative decision is
  enormous and was never reviewed. If quarters 5–8 bind
  the organization to a direction no one has approved,
  pull that decision earlier.
- **The miracle quarter.** One quarter contains three
  times the work of the others. It will slip. Split it.
- **No link to the memo.** The roadmap should be
  reconstructible from the memo in Exercise 02. If a
  senior architect reading only the memo would be
  surprised by a quarter, the memo is wrong or the
  roadmap is.

## Keep it

The roadmap is what you walk into the presentation with in
Exercise 05. If you revise the roadmap during Exercise 05
prep, revise the memo in Exercise 02 first.
