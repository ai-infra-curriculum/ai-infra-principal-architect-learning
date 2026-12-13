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

## Who this module is for

- Senior AI Infrastructure Architects whose platform is
  carrying multiple significant debts — a pinned framework
  version, a hand-rolled orchestration layer the ecosystem
  has moved past, a serving stack that predates the current
  accelerator generation — and who need to defend which
  ones get retired this year and which ones get carried
  deliberately.
- Staff-level architects who already carry the technical
  side of modernization work but need the inventory, memo,
  and roadmap artifacts to match the altitude of the
  decision rather than being improvised into a slide the
  night before a budget review.
- Architecture Review Board members, VP-level reviewers,
  and finance partners who re-litigate the same
  rewrite-vs-refactor debates every planning cycle because
  the organization has no shared vocabulary for carrying
  cost, retirement cost, or the strangler-fig default.

If your organization has never carved out dedicated
modernization capacity — if debt work still happens as
20% time on the side of feature delivery — you are
probably earlier than this module. Finish
[`mod-603-multi-year-investment`](../mod-603-multi-year-investment/)
first: a modernization memo without a credible funding
model is a wish list, and the multi-year investment
module is where the funding model gets built.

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

## What you will produce

By the end of the module you will have drafted the full
set of artifacts a principal architect carries into a
modernization decision:

- A **case study** reconstructing a real modernization
  outcome inside your organization — a strangler-fig that
  finished, a rewrite that stalled into permanent
  two-system cost, or a debt that was deliberately carried
  — with the portfolio dynamics (carrying cost, retirement
  cost, commitment, completion) made explicit alongside
  the technical question.
- A **strategy memo** proposing modernization or
  deliberate carry for one specific debt on your current
  platform. One page. Carries the debt, the estimated
  carrying cost, the estimated retirement cost, the plan,
  the stop conditions, and the re-evaluation triggers.
- A **stakeholder map** of the legacy-system owner, the
  new-system owner, the exec sponsor, finance, and the
  affected partner teams around the memo — with what each
  of them needs from you named explicitly, and the plan
  for each named alongside it.
- A **roadmap** that sequences the 6–18 month
  modernization: milestones, bail-out points, the
  retirement criteria for the old system, and the
  completion definition that stops the work from running
  forever.
- A **presentation** that defends the recommendation to a
  simulated executive or review-board audience under
  questioning on cost, risk, timeline, and the
  alternative of not modernizing.

These five artifacts are what the exercises walk you
through.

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

## The portfolio layer

The technical layer of a modernization — "does the new
system do what the old one did, does the migration path
close, does the traffic route cleanly" — is the easy
part. Senior architects solve it routinely. What makes
this a principal-level module is the portfolio layer
sitting on top of it:

- **Carrying cost is almost always higher than it looks,
  and retirement cost is almost always higher than it
  looks.** The team working around the debt has adapted
  to it and no longer sees the workaround; the team
  proposing to retire it has adapted to the new design
  and no longer sees the migration surface. Both numbers
  need honest estimation from the people on the other
  side of them, not from the champion of the
  modernization.
- **Not all debt has the same clock.** A dependency on an
  EOL runtime has a hard external deadline; a brittle
  internal module has no deadline at all. Treating all
  debt as equally urgent means the loudest debt gets
  paid first, not the most expensive one. Portfolio
  ranking by effective interest rate — carrying cost
  divided by retirement cost — is the correction.
- **Strangler-fig is the default for a reason.** The
  pattern (Fowler, 2004) routes traffic incrementally
  from old to new, delivers value continuously, and
  allows bail-out if the new system does not perform.
  The big-bang rewrite delivers value only at the end
  and locks the organization in; the industry's pattern
  catalog on this is unambiguous. When a rewrite is
  being proposed, the first question is whether the
  organizational reasons for preferring it outweigh the
  technical reasons for not. They usually do not.
- **The two-system steady state is the most expensive
  outcome.** A modernization that launches the new
  system but never retires the old one pays the carrying
  cost of both, plus the integration cost between them,
  indefinitely. Any retirement plan without a dated
  completion criterion is a plan to arrive at this
  steady state.
- **Deliberate carry is a decision, not a non-decision.**
  Choosing to live with a specific debt for the next
  12–24 months — because the carrying cost is low, the
  retirement cost is high, the system is sunsetting, or
  the replacement is immature — is a defensible and
  often correct call. It is distinct from the drift
  state where nobody has made the call either way.
- **Framing drives commitment.** A modernization framed
  as "fixing a prior mistake" invites the legacy-system
  owner to defend the original decision and the sponsor
  to wonder why they are paying for cleanup. The same
  modernization framed as "refinancing high-interest
  debt to free capacity for the next bet" invites the
  same stakeholders to be partners. The technical plan
  is the same; the funding and completion profile is
  not.
- **Hiring-shaped debt is the most undercounted kind.**
  A platform built on frameworks the industry has moved
  past adds friction to every hire, every internal
  mobility move, and every external talk the team
  gives. The cost does not appear in incident reviews
  and rarely in sprint retrospectives, which is why it
  gets left out of carrying-cost estimates even though
  it is often the single largest line.

The exercises surface each of these on purpose. If your
stakeholder map, roadmap, and presentation are not about
the portfolio dynamics and the people carrying them at
least as much as about the technical migration, they are
incomplete.

## What this module is not

- It is not a refactoring tutorial. The tactical craft
  of changing code safely — characterization tests,
  seams, small refactorings under a green bar — is
  covered thoroughly in the engineer-level repos and in
  the standard references (Feathers, *Working
  Effectively with Legacy Code*; Fowler, *Refactoring*).
  This module expects you can pick those techniques up
  and apply them.
- It is not a migration-pattern catalog. The specific
  shapes of a strangler-fig cutover — traffic shadowing,
  dual-writes, read-after-write consistency during
  migration, decommissioning rituals — are implementation
  concerns. The architect's job here is choosing when a
  strangler-fig is the right default, not writing the
  routing config.
- It is not a leadership-communication module. Those
  skills show up in the memo and presentation exercises,
  but Executive Communication has its own module in the
  senior-architect curriculum
  (`ai-infra-senior-architect-learning/mod-402-executive-leadership`).
- It is not a substitute for finance, legal, or security
  review. When a modernization touches capitalized
  software, contract exits, or a system under active
  compliance obligation, those decisions belong with the
  people whose job it is — not with the architect running
  the carrying-cost estimate.

## Signals of mastery

You have mastered this material when:

- The modernizations on your portfolio finish. Launched
  and retired, both counted. A launched-but-never-
  retired modernization is a failure disguised as a
  success; a modernization still running past its
  completion date is the signal that the completion
  criterion was a wish, not a definition.
- Your carrying-cost and retirement-cost estimates are
  used by finance partners and sponsors in their own
  documents. That is the evidence the numbers are
  defensible and the relationship is working. Numbers
  nobody cites are numbers nobody trusts.
- The default on new modernization proposals in your
  organization is strangler-fig, not big-bang rewrite,
  and the burden of proof lives with the rewrite rather
  than with the incremental plan. That inversion is a
  leading indicator that the portfolio discipline has
  taken hold.
- You have defended at least one "we are not going to
  modernize this" call — in writing, with the numbers
  — and the team that owns the system still wants to
  work with you afterwards. Carrying debt deliberately
  without poisoning the relationship with the owners is
  harder than it looks.
- The legacy-system owners show up as co-authors on the
  retirement plan rather than as reluctant hand-offs.
  The written address to their objections is specific
  enough that they recognize themselves in it.
- Your roadmaps have dated bail-out points and dated
  completion criteria, and the organization enforces
  both. A modernization that is not allowed to fail is
  a modernization that cannot be run honestly; one that
  is not required to finish is one that will not.
- "Build the modernization memo" shows up on your plate
  as a default assignment for the next big debt
  decision, because the organization has learned that
  the artifact you produce is worth the time it takes.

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
