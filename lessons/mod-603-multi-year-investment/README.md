# mod-603-multi-year-investment: Multi-Year Investment Strategy

**Level**: principal-architect-learning
**Duration**: 30-50 hours
**Prerequisites**: senior-engineer or senior-architect level

## Overview

Multi-year investment is where architecture meets finance. For
any organization doing serious ML, compute is the dominant line
item: GPU and cloud spend become comparable to engineering
headcount spend within two years of any real commitment, and
stay there. Architects who cannot think in terms of multi-year
capital allocation get sidelined from the conversations that
actually decide what the platform looks like in 2029.

This module is about that work. It covers the four decisions
that recur on a principal architect's plate at this altitude:

1. **How to frame a multi-year bet.** Translating a technical
   trajectory into the two-, three-, and five-year horizons
   that finance partners, boards, and vendors actually plan on.
2. **How to cost it honestly.** Total Cost of Ownership that
   includes integration, migration, operations, training,
   opportunity, and exit — not just the sticker price on the
   invoice.
3. **How to construct a business case.** A document a CFO can
   sign, with range estimates, explicit assumptions, sensitivity
   analysis, and re-evaluation triggers.
4. **How to decide build vs. buy vs. partner.** Weighing
   strategic differentiation, pace of change, talent, vendor
   leverage, and exit cost — not just unit economics.

A principal architect's multi-year calls are judged on two
axes at once: technically coherent on the merits, and
financially defensible to the people writing the check. This
module trains both.

## Learning Objectives

By the end of this module you should be able to:

- **Frame work on a multi-year horizon.** Distinguish the
  2-3 year contract horizon (reserved capacity, vendor
  commitments), the 3-5 year capability horizon (platforms,
  custom silicon, foundation models), and the 5-10 year
  infrastructure horizon (data centers, network, hardware
  refresh), and name which decisions belong on which.
- **Construct honest TCO.** Produce a Total Cost of Ownership
  that includes integration, migration, operations, training,
  opportunity, and exit cost — not just the headline invoice
  — and defend each line.
- **Author a business case.** Write the document a CFO or
  review board will actually underwrite: range estimates,
  explicit assumptions, sensitivity analysis, and the
  re-evaluation triggers that say when the plan gets re-opened.
- **Run a reserved-capacity strategy.** Shape the mix of
  reserved, committed, and on-demand spend to the organization's
  workload-certainty profile, rather than letting the mix
  accrete from one-off purchases.
- **Decide build vs. buy vs. partner at altitude.** Pick the
  axis of differentiation, weigh vendor leverage and exit
  cost, and avoid the characteristic failure mode — building
  what should be bought, or buying what should be built.
- **Work with finance as a partner.** Brief the CFO, finance
  lead, or FP&A partner on infrastructure spend trajectories
  before they are surprised; co-develop major commitments
  rather than springing them.
- **Communicate uncertainty without inducing paralysis.** Use
  ranges, named assumptions, and sensitivity analysis so that
  a multi-year commitment made under uncertainty is still
  legible and still decidable.

## Module Structure

- **README** (this file) — scope, learning objectives, and how
  the module fits together.
- **lecture-notes/01-overview.md** — the orientation lecture:
  the one-year-to-multi-year shift, honest TCO, reserved
  capacity as a bet, build/buy/partner, working with finance,
  and the discipline of communicating uncertainty.
- **exercises/** — a five-exercise arc that moves from
  analysis to a defended recommendation. Each exercise feeds
  the next:
  - **01 Case study** — reconstruct a real multi-year
    infrastructure bet (e.g., a reserved-GPU commitment, a
    data-center build-out, a custom-silicon program, a
    foundation-model partnership) and explain what actually
    drove the outcome on both the technical and financial
    sides.
  - **02 Strategy memo** — write a one-page multi-year
    investment recommendation for your current platform, with
    explicit TCO, named assumptions, and re-evaluation
    criteria.
  - **03 Stakeholder mapping** — map the finance, procurement,
    executive, and engineering stakeholders around the bet;
    name who you would need on your side and who is likely
    to push back.
  - **04 Roadmap** — translate the strategy memo and
    stakeholder map into a multi-year investment roadmap:
    year-by-year commitments, decision gates, and the
    triggers that would re-open the plan.
  - **05 Presentation** — deliver the recommendation to a
    simulated CFO, review board, or executive audience and
    defend it under questioning on cost, risk, and exit.
- **quiz.md** — strategic-thinking discussion questions
  (prioritization, failure modes, success metrics, smallest
  first step, stakeholder alignment).
- **resources.md** — frameworks worth knowing (Wardley Maps,
  Three Horizons, Cynefin, DACI/RACI) and cross-references
  to adjacent modules.

The exercises are arranged so that each one's output is the
next one's input: the memo from 02 feeds the stakeholder map
in 03; the map feeds the roadmap in 04; the roadmap feeds
the presentation in 05. Working them in order is deliberate.

## How to approach the module

Treat this as finance work with a technical substrate, not
technical work with a finance overlay. The deliverables look
like strategy artifacts (memos, maps, roadmaps, presentations)
because that is the altitude: the technical judgment is
necessary but not sufficient, and most multi-year bets fail
in the financial or stakeholder layer long before they fail
on the merits.

Three practical suggestions:

- **Pick a real multi-year bet for your organization, not a
  hypothetical one.** The exercises get sharper fast when the
  numbers are real and the stakeholders have names. If there
  is no live multi-year decision on your plate, pick one from
  the near past — a reservation your team signed, a build-vs-
  buy call, a hardware refresh — and work it as if the
  decision were still open.
- **Build the TCO before you build the narrative.** The
  temptation is to write the memo first and plug numbers in
  afterwards. The memo written on top of an honest TCO is a
  different document from the one written on top of a
  rationalized TCO, and finance partners can tell the
  difference immediately.
- **Share the outputs with a finance partner.** The strategy
  memo (exercise 02) and the presentation (exercise 05) are
  much more useful once they land in front of someone who
  owns a budget. A CFO, finance lead, or FP&A partner reading
  for the first time will find the weak assumptions faster
  than any peer reviewer.

## Where to go next

- **Siblings at this level**:
  [`mod-601-org-wide-architecture`](../mod-601-org-wide-architecture/),
  [`mod-602-industry-standards`](../mod-602-industry-standards/),
  [`mod-604-stakeholder-coalition`](../mod-604-stakeholder-coalition/),
  [`mod-605-tech-debt-modernization`](../mod-605-tech-debt-modernization/).
- **Technical depth** (reference implementations, capacity
  planning, FinOps instrumentation): the engineer-level repos
  in the AI Infrastructure Curriculum.
- **Prior strategy patterns** (where this module picks up):
  `ai-infra-senior-architect-learning`, particularly
  `mod-402-executive-leadership`.
