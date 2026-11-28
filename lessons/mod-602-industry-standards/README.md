# mod-602-industry-standards: Industry Standards + Influence

**Level**: principal-architect-learning
**Duration**: 30-50 hours
**Prerequisites**: senior-engineer or senior-architect level

## Overview

A principal architect sits at the boundary between their company and
the rest of the industry. Part of the job is reading the standards
landscape well enough to pick the right bets *before* the market has
fully decided — and, occasionally, moving the landscape itself.

This module is about that work. It covers four recurring decisions:

1. **When to adopt** an emerging standard (Kubernetes, OpenTelemetry,
   OpenAPI, MLflow, Model Cards).
2. **When to wait** on one that has not converged yet (competing
   schemas, forks of the same specification, candidate drafts).
3. **When to ignore** one that solves a problem the company does not
   have, or solves it worse than the current approach.
4. **When to engage** with the body that produces the standard —
   CNCF, LF AI & Data, MLCommons, the IETF, the W3C — and when
   staying out is the right call.

A fifth question — **when to create** a standard — comes up rarely,
and the module treats it that way. Most attempts fail; the handful
that succeed change the industry.

Standards work looks technical and is mostly political. The learner
outcome for this module is to be the kind of architect whose
standards calls hold up both ways: technically sound on the merits,
and politically survivable in the room.

## Learning Objectives

By the end of this module you should be able to:

- **Read the standards landscape.** Distinguish standards that have
  adopted from standards that only exist, and name the mechanisms —
  reference implementations, a big-enough backer, a real problem,
  network effects — that turn a specification into a default.
- **Author a defensible adopt/wait/ignore recommendation.** Write a
  one-page call that names the cost of inaction, not just the cost
  of adoption; names the condition under which "wait" becomes
  "adopt"; and survives review by a skeptical peer.
- **Decide when to engage a standards body.** Weigh the time cost,
  the political exposure, and the strategic upside of participating
  in CNCF, LF AI & Data, MLCommons, the IETF, or the W3C — and know
  when to stay a user rather than a contributor.
- **Author a standards proposal.** Produce a first draft that a
  sponsoring body could reasonably consider — the shape of a CNCF
  Sandbox submission, an LF AI & Data project proposal, an IETF
  Internet-Draft, or a W3C Community Group charter.
- **Influence a standards body.** Build the coalition, carry the
  political load, and sustain the multi-year engagement needed for
  a proposal to survive review and voting.
- **Read the politics.** Name the vendor, foundation, and
  competing-implementation dynamics that shape how a standard
  actually evolves, and plan around them.

## Module Structure

- **README** (this file) — scope, learning objectives, and how the
  module fits together.
- **lecture-notes/01-overview.md** — the orientation lecture: how
  standards become standards, the adopt/wait/ignore frame, when to
  engage a body, when to create one, and the political layer
  underneath all of it.
- **exercises/** — a five-exercise arc that moves from analysis to
  action. Each exercise feeds the next:
  - **01 Case study** — reconstruct a real standards adoption or
    battle (e.g., Kubernetes vs. Mesos, gRPC vs. Thrift, GraphQL vs.
    REST) and explain what actually drove the outcome.
  - **02 Strategy memo** — write a one-page adopt/wait/ignore
    recommendation for your current platform, with explicit
    cost-of-inaction and re-evaluation criteria.
  - **03 Stakeholder mapping** — map the vendor, foundation,
    customer, and internal stakeholders around a specific standard;
    name who you would need on your side.
  - **04 Roadmap** — translate the strategy memo and stakeholder map
    into a 12-month engagement plan (adoption, participation, or
    proposal).
  - **05 Presentation** — deliver the recommendation to a simulated
    executive or review-board audience and defend it under
    questioning.
- **quiz.md** — strategic-thinking discussion questions
  (prioritization, failure modes, success metrics, smallest first
  step, stakeholder alignment).
- **resources.md** — frameworks worth knowing (Wardley Maps, Three
  Horizons, Cynefin, DACI/RACI) and cross-references to adjacent
  modules.

The exercises are arranged so that each one's output is the next
one's input: the memo from 02 feeds the stakeholder map in 03; the
map feeds the roadmap in 04; the roadmap feeds the presentation in
05. Working them in order is deliberate.

## How to approach the module

Treat this as leadership work with a technical substrate, not
technical work with a political overlay. The deliverables look like
strategy artifacts (memos, maps, roadmaps, presentations) because
that is the altitude: the technical judgment is necessary but not
sufficient, and most standards calls fail in the political layer
long before they fail on the merits.

Two practical suggestions:

- **Pick a real standard for your company, not a hypothetical one.**
  The exercises get sharper fast when the stakes are real. If there
  is no live standards decision on your plate, pick one from the
  near past — something your team adopted, waited on, or declined —
  and work it as if the decision were still open.
- **Share the outputs.** The strategy memo (exercise 02) and the
  presentation (exercise 05) are much more useful once they land in
  front of someone who can push back. Peer review from a senior or
  principal colleague is the simplest way to stress-test them.

## Where to go next

- **Siblings at this level**:
  [`mod-601-org-wide-architecture`](../mod-601-org-wide-architecture/),
  [`mod-603-multi-year-investment`](../mod-603-multi-year-investment/),
  [`mod-604-stakeholder-coalition`](../mod-604-stakeholder-coalition/),
  [`mod-605-tech-debt-modernization`](../mod-605-tech-debt-modernization/).
- **Technical depth** (reference implementations, standard-compliant
  platforms): the engineer-level repos in the AI Infrastructure
  Curriculum.
- **Prior strategy patterns** (where this module picks up):
  `ai-infra-senior-architect-learning`, particularly
  `mod-402-executive-leadership`.
