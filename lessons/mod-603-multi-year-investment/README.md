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

## Who this module is for

- Senior AI Infrastructure Architects whose organization is
  about to commit significant capital on a multi-year path —
  a reserved-GPU contract, a data-center build, a custom-
  silicon program, a foundation-model partnership — and wants
  the call documented, costed, and defended before the invoice
  is signed.
- Staff-level architects who already carry the technical side
  of the budget conversation with finance, but need the TCO,
  memo, and roadmap artifacts to match the altitude of the
  decision rather than being improvised into a slide deck the
  night before a review.
- Architecture Review Board members, VP-level reviewers, and
  FinOps leads who re-litigate the same reservation-mix and
  build/buy/partner debates every planning cycle because the
  organization has no shared vocabulary for them.

If you have not yet carried a budget line or signed off on a
commitment with a hard dollar figure, you are probably earlier
than this module. Finish
[`mod-601-org-wide-architecture`](../mod-601-org-wide-architecture/)
first — the reference architecture that these investments pay
for is what the memos in this module commit against.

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

## What you will produce

By the end of the module you will have drafted the full set
of artifacts a principal architect carries into a multi-year
investment decision:

- A **case study** reconstructing a real multi-year
  infrastructure bet — a reserved-GPU commitment, a data-
  center build-out, a custom-silicon program, a foundation-
  model partnership — with the financial dynamics (TCO,
  reservation economics, vendor leverage, exit cost) made
  explicit alongside the technical ones.
- A **strategy memo** proposing one multi-year investment on
  your current platform. One page. Carries a range estimate,
  named assumptions, sensitivity analysis, and the
  re-evaluation triggers that say when the plan gets
  re-opened.
- A **stakeholder map** of the finance, procurement,
  executive, and engineering stakeholders around the bet —
  with the finance partner, the budget owner, and the people
  whose "no" can kill the commitment named explicitly.
- A **roadmap** that sequences year-by-year commitments,
  decision gates, and bail-out points across the 3–5 year
  horizon, with reversibility of each step made explicit.
- A **presentation** that defends the recommendation to a
  simulated CFO, finance committee, or executive audience
  under questioning on cost, risk, timeline, and exit.

These five artifacts are what the exercises walk you through.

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

## The finance layer

The technical layer of a multi-year bet — "is the capability
right, is the scaling trajectory plausible, does this compose
with what we run" — is the easy part. Senior architects solve
it routinely. What makes this a principal-level module is the
finance layer sitting on top of it:

- **Budget cycles.** Major commitments have to land inside
  annual, bi-annual, or multi-year budget windows. A
  technically-ready proposal that misses the cycle gets
  deferred by default — not rejected, just shelved for a year.
  Reading the calendar is part of the job.
- **Capex vs. opex.** The same capability can be structured as
  a capital expenditure (owned hardware, on-prem data center)
  or an operating expenditure (cloud reservations, managed
  services). The two have different tax treatment, different
  reporting lines, and different effects on the company's
  reported margin. Finance partners care about the shape as
  much as the total.
- **Procurement timelines.** Hardware, data-center space, and
  large vendor contracts have procurement lead times measured
  in quarters, not weeks. A reservation signed in Q4 may not
  deliver capacity until Q2 or Q3 of the following year.
  Treating the invoice date as the delivery date produces
  surprise capacity gaps.
- **Vendor leverage.** Cloud, GPU, and model-provider pricing
  is negotiated, not listed. The leverage comes from workload
  portability, credible alternatives, and the timing of the
  renewal conversation. Architects who do not understand the
  renewal economics sign the worst version of every contract.
- **Sticker-to-total gap.** The headline price on a vendor
  invoice or cloud bill is rarely the dominant cost over a
  three-year horizon. Integration, migration, operations,
  training, and exit routinely add 30–100% on top of sticker.
  A TCO that leaves these out is not just incomplete — it is
  the standard way multi-year bets go over budget.
- **The surprise-the-CFO failure mode.** The single most
  career-limiting move at this altitude is a large unplanned
  spend trajectory that lands on a finance partner without
  warning. Co-developing commitments with finance is not
  deference — it is how the architect earns the authority to
  carry the next, larger commitment.

The exercises surface each of these on purpose. If your
stakeholder map, roadmap, and presentation are not about
money and the people who move it at least as much as about
the capability, they are incomplete.

## What this module is not

- It is not a FinOps tutorial. Cost allocation, tagging,
  showback, and the cloud-provider-specific pricing APIs are
  tools; this module expects you can pick up a FinOps
  practice and apply it. The practitioner-level FinOps
  material lives in the engineer-level repos.
- It is not a procurement guide. Contract language, MSAs,
  SOWs, data-processing addenda, and vendor onboarding
  belong with procurement, legal, and the relevant program
  office — not with the architect. The architect's role is
  shaping what gets procured, not writing the contract.
- It is not a leadership-communication module. Those skills
  show up in the memo and presentation exercises, but
  Executive Communication has its own module in the senior-
  architect curriculum
  (`ai-infra-senior-architect-learning/mod-402-executive-leadership`).
- It is not a substitute for a finance partner, a tax
  advisor, or a lawyer. When a commitment involves
  capitalization decisions, cross-border tax exposure,
  foundation membership, or contractual IP terms, those
  decisions belong with the people whose job it is, not with
  the architect running the TCO.

## Signals of mastery

You have mastered this material when:

- Your multi-year memos get approved or rejected on their
  merits, not deferred. Deferral is the signal that the memo
  is not forcing a real choice — the ranges are too wide,
  the assumptions too hedged, or the re-evaluation triggers
  so loose that "let's revisit next quarter" is the easy out.
- The re-evaluation triggers you write actually trigger a
  re-evaluation when the conditions are met. Watching a
  trigger pass silently is the common failure mode — the
  commitment outlives the assumptions it was signed under.
- Your finance partner cites your TCO numbers in their own
  documents. That is the evidence that the numbers are
  defensible and the relationship is working.
- You are pre-briefed into budget and reservation
  conversations rather than invited after the shape of the
  commitment is already set. Being told about a multi-year
  bet after the mix is fixed is a demotion disguised as
  inclusion.
- Your name appears on at least one vendor negotiation or
  reservation decision that shaped the commitment — not just
  signed off on it. That is the evidence that the engagement
  is real.
- "Build the business case" shows up on your plate as a
  default assignment for the next multi-year decision,
  because the organization has learned that the artifact you
  produce is worth the time it takes.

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
