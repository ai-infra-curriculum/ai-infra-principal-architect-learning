# mod-605-tech-debt-modernization: Tech Debt + Modernization Strategy

**Level**: principal-architect-learning
**Duration**: 30-50 hours
**Prerequisites**: senior-engineer or senior-architect level

## Overview

Tech debt is the work a team has to do before it can do the
work it would rather be doing. At engineer altitude, tech
debt is a code-shaped problem: a messy module, a brittle
test, a dependency pinned three majors behind. At principal
altitude it is a portfolio problem: dozens of debts of
different sizes, carrying different costs, on different
clocks, competing for the same modernization budget. The
skill that separates a principal architect from a senior
one is not spotting the debt — the team already knows where
it is — but deciding which debts to retire, which to
refinance, which to carry deliberately, and which to let
the retirement of the surrounding system handle for free.

This module is about that work. It covers four recurring
decisions that sit on a principal architect's plate at this
altitude:

1. **What actually counts as debt.** Separating genuine
   debt (code that imposes ongoing cost) from personal
   preference ("I would have used Rust"), from optionality
   debt (code that is fine but locks out a future option),
   and from outdated foundations (code built on
   dependencies the industry has moved past).
2. **What the debt is costing.** Estimating carrying cost
   honestly — engineer hours worked around it, incidents
   traceable to it, features it blocks, hiring it
   complicates — and translating that into an effective
   interest rate the finance partner and the exec can
   reason about.
3. **How to modernize without the rewrite failure mode.**
   Making the incremental, traffic-routed pattern (the
   strangler-fig approach, in Fowler's phrase) the default,
   and resisting the organizational pull toward the
   big-bang rewrite that delivers value only at the end,
   if at all.
4. **How to not modernize.** Defending the decision to
   carry a specific debt for the next 12-24 months — low
   carrying cost, high retirement cost, planned system
   sunset, immature replacement — rather than treating
   modernization as a moral obligation on every front.

A fifth question — **how to prevent the next generation of
debt** — comes up implicitly whenever a new platform
decision is made. The module treats it as a discipline
rather than a separate topic: the modernization work itself
is where the standards, review gates, and evolutionary
architecture practices that stop the next round of debt get
established.

Tech-debt work looks technical and is largely
organizational: the hardest part is almost always getting
the commitment carved out, protected, and completed —
rather than knowing what to do with the code. The learner
outcome for this module is to be the kind of architect
whose modernization bets actually finish: scoped honestly,
funded explicitly, run as strangler-figs instead of
rewrites, and retired before they become their own
legacy.

## Learning Objectives

By the end of this module you should be able to:

- **Treat debt as a portfolio.** Maintain a living
  inventory of the organization's significant debts with
  estimated carrying cost, estimated retirement cost, and
  the optionality each one is blocking — and use the
  inventory to prioritize, not to lament.
- **Distinguish debt from preference.** Name the four
  categories (genuine debt, personal preference,
  optionality lock-in, outdated foundations) and apply them
  to a concrete list of candidates, so that modernization
  spend goes to debts that actually impose cost rather than
  to debts that merely offend taste.
- **Estimate carrying cost honestly.** Produce a defensible
  per-year carrying cost — engineer hours, incident cost,
  blocked features, hiring friction — and compute an
  effective interest rate (carrying cost / retirement
  cost) that lets the portfolio be ranked.
- **Author a modernization business case.** Write the
  document a CFO, review board, or exec partner will
  underwrite: the debt, its carrying cost, the retirement
  plan, the stop conditions, and the re-evaluation
  triggers.
- **Default to strangler-fig over rewrite.** Design
  modernizations that route traffic incrementally from old
  to new, deliver value continuously, and allow bail-out —
  and recognize when a big-bang rewrite is being proposed
  for organizational rather than technical reasons.
- **Prevent the two failure modes.** Guard against failure
  to commit (the modernization that is everyone's
  responsibility and therefore nobody's) and failure to
  complete (the modernization that leaves both the old and
  new systems in production indefinitely, paying both
  carrying costs plus integration).
- **Defend "do not modernize" calls.** Carry a specific
  debt deliberately when the numbers justify it, and
  communicate that choice to the team that has to live
  with it without implying the original decision was
  wrong.
- **Communicate debt without blame.** Frame modernization
  work as portfolio management rather than as remediation
  of a prior mistake, so that the legacy-system owners
  stay engaged and the exec sponsor stays supportive
  through the multi-quarter timeline.

## Module Structure

- **README** (this file) — scope, learning objectives, and
  how the module fits together.
- **lecture-notes/01-overview.md** — the orientation
  lecture: debt as a portfolio, what counts and what does
  not, calculating carrying cost, strangler-fig vs. the
  big-bang rewrite, the two failure modes, when not to
  modernize, and the communication layer that keeps the
  work alive.
- **exercises/** — a five-exercise arc that moves from
  analysis to a defended recommendation. Each exercise
  feeds the next:
  - **01 Case study** — reconstruct a real modernization
    outcome inside your organization (a strangler-fig that
    finished, a rewrite that stalled, a debt that was
    deliberately carried) and explain what actually drove
    the outcome.
  - **02 Strategy memo** — write a one-page modernization
    recommendation for a specific debt on your current
    platform, with carrying cost, retirement cost, the
    plan, and the stop conditions.
  - **03 Stakeholder mapping** — map the legacy-system
    owner, the new-system owner, the exec sponsor, finance,
    and the affected partner teams around the memo; name
    who needs what from you and where resistance is likely.
  - **04 Roadmap** — translate the memo and the
    stakeholder map into a 6-18 month modernization
    roadmap: milestones, bail-out points, retirement
    criteria for the old system, and the completion
    definition that stops the work from running forever.
  - **05 Presentation** — deliver the recommendation to a
    simulated executive or review-board audience and
    defend it under questioning on cost, risk, timeline,
    and the alternative of not modernizing.
- **quiz.md** — strategic-thinking discussion questions
  (prioritization, failure modes, success metrics,
  smallest first step, stakeholder alignment).
- **resources.md** — frameworks worth knowing (Wardley
  Maps, Three Horizons, Cynefin, DACI/RACI) and
  cross-references to adjacent modules.

The exercises are arranged so that each one's output is
the next one's input: the memo from 02 feeds the
stakeholder map in 03; the map feeds the roadmap in 04;
the roadmap feeds the presentation in 05. Working them in
order is deliberate.

## How to approach the module

Treat this as portfolio work with a technical substrate,
not technical work with a portfolio overlay. The
deliverables look like strategy artifacts (memos, maps,
roadmaps, presentations) because that is the altitude:
the technical judgment about *how* to modernize is
necessary but not sufficient, and most modernization
efforts fail in the commitment and completion layers long
before they fail on the merits of the migration plan.

Three practical suggestions:

- **Pick a real debt on your current platform, not a
  hypothetical one.** The exercises get sharper fast when
  the system has a name and the owner has a face. If the
  obvious candidate is too large to scope in one arc,
  take one layer or one subsystem of it rather than
  switching to a toy problem.
- **Estimate carrying cost before you write the memo.**
  The temptation is to draft the recommendation first and
  reach for numbers afterwards. The memo written on top
  of an honest carrying-cost estimate is a different
  document from one written on top of a rationalized
  one, and finance partners and exec sponsors can tell
  the difference immediately.
- **Share the outputs with the legacy-system owner
  first.** The single highest-leverage conversation in
  this module is the one with the engineer or team lead
  who owns the system you are proposing to retire. Their
  objections are almost always load-bearing, and
  surfacing them before the memo circulates is the
  difference between a modernization that gets funded
  and one that gets quietly blocked.

## Where to go next

- **Siblings at this level**:
  [`mod-601-org-wide-architecture`](../mod-601-org-wide-architecture/),
  [`mod-602-industry-standards`](../mod-602-industry-standards/),
  [`mod-603-multi-year-investment`](../mod-603-multi-year-investment/),
  [`mod-604-stakeholder-coalition`](../mod-604-stakeholder-coalition/).
- **Technical depth** (reference implementations,
  migration patterns, evolutionary architecture
  practices): the engineer-level repos in the AI
  Infrastructure Curriculum.
- **Prior leadership patterns** (where this module picks
  up): `ai-infra-senior-architect-learning`, particularly
  `mod-402-executive-leadership`.
