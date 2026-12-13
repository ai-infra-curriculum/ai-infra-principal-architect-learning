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

## Who this module is for

- Senior AI Infrastructure Architects whose company is about to
  bet on — or against — an emerging standard (a serving runtime,
  a model-packaging format, an observability schema, a safety
  evaluation benchmark) and wants the call written down rather
  than absorbed into a roadmap.
- Staff and principal engineers who already represent their
  company in a working group or foundation and need a sharper
  frame for which conversations are worth their time.
- Architecture Review Board members who keep re-litigating the
  same adopt/wait/ignore debates because the company has no
  shared vocabulary for them.

If your platform has not yet made a standards-adjacent decision
that someone outside the company cared about, you are probably
earlier than this module. Finish
[`mod-601-org-wide-architecture`](../mod-601-org-wide-architecture/)
first — the artifacts there are the inputs this module acts on.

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

## What you will produce

By the end of the module you will have drafted the full set of
artifacts a principal architect carries into a standards
engagement:

- A **case study** reconstructing a real standards outcome —
  Kubernetes vs. Mesos, gRPC vs. Thrift, GraphQL vs. REST,
  OpenTelemetry absorbing OpenTracing and OpenCensus — with
  the political and economic dynamics made explicit, not just
  the technical merits.
- A **strategy memo** proposing an adopt, wait, or ignore
  recommendation for one standard currently in front of your
  platform. One page. Names the cost of inaction, the
  re-evaluation criterion, and the person who owns the call.
- A **stakeholder map** of the vendors, foundations, internal
  sponsors, and competing implementations around that standard —
  with the people whose "no" can kill the decision named
  explicitly.
- A **roadmap** that translates the memo and the map into a
  12-month plan: what you adopt, what you contribute, which
  working groups you show up in, and what you commit to writing
  (a blog post, a reference implementation, a conference talk,
  a draft specification).
- A **presentation** that defends the recommendation to a
  simulated review audience — executive sponsors, platform
  engineering leads, and at least one skeptical peer — under
  questioning.

These five artifacts are what the exercises walk you through.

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

A workable rhythm:

1. Read the lecture note once. Do not stop to look up every
   named standards body or history reference — the lecture is an
   orientation, not a survey.
2. Pick your standard before you start Exercise 01. The case
   study is sharper when it is on the same technology family as
   the memo you will write in 02: if you are going to write about
   model-serving runtimes, do the case study on a
   model-serving-runtime battle.
3. Do Exercises 01 and 02 together. The case study gives you a
   reference for what "the dynamics that actually drove the
   outcome" looks like; the memo is where you apply the same
   analysis to a live decision.
4. Do 03, 04, and 05 as a connected set. The stakeholder map,
   the roadmap, and the presentation are three views of the same
   coalition problem. If they disagree, one of them is wrong.
5. Finish with the quiz. The discussion questions are the
   calibration pass — if your answers surprise you, re-read the
   relevant lecture section.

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

## The political layer

The technical layer of a standards call — "is the spec good,
is the implementation stable, does it compose with what we run"
— is the easy part. Senior architects solve it routinely. What
makes this a principal-level module is the political layer
sitting on top of it:

- **Vendor interests.** Every major standard has vendors whose
  revenue depends on which direction it goes. Their public
  positions are rarely their actual positions. Reading the gap
  is part of the job.
- **Foundation politics.** CNCF, LF AI & Data, MLCommons, the
  IETF, and the W3C each have their own governance quirks —
  Technical Oversight Committees, sponsoring companies, voting
  rules, maintainer politics. "Submit a proposal" means
  different things in each.
- **Competing implementations.** When two reference
  implementations exist, the standard often converges on the
  one with the larger ecosystem rather than the better design.
  Planning for the wrong one is expensive.
- **Deprecated ancestors.** A new standard that replaces an
  older one inherits the older one's politics —
  OpenTelemetry absorbing OpenTracing and OpenCensus,
  Kubernetes absorbing the Borg lineage, OpenAPI inheriting
  the Swagger install base.
- **Internal coalitions.** Inside your company, the decision
  has to survive finance, security, platform engineering, and
  often a sponsoring VP whose political capital you are
  spending.

The exercises surface each of these on purpose. If your
stakeholder map, roadmap, and presentation are not about people
at least as much as about the specification, they are
incomplete.

## What this module is not

- It is not a tour of specific standards. Kubernetes,
  OpenTelemetry, OpenAPI, MLflow, and Model Cards are used as
  examples; the module does not teach any of them. If you need
  to learn a specific standard, go to its documentation.
- It is not a governance manual. CNCF, LF AI & Data, MLCommons,
  the IETF, and the W3C each have their own charters and
  processes; the module expects you can read a charter and
  figure out which document to file.
- It is not a leadership-communication module. Those skills
  show up in the memo and presentation exercises, but
  Executive Communication has its own module in the senior-
  architect curriculum
  (`ai-infra-senior-architect-learning/mod-402-executive-leadership`).
- It is not a substitute for a lawyer or a foundation liaison.
  When the engagement involves intellectual property,
  trademark use, or formal foundation membership, those
  decisions belong with legal and the relevant program office,
  not with the architect.

## Signals of mastery

You have mastered this material when:

- Your adopt/wait/ignore memos get approved or rejected on
  their merits, not deferred. Deferral is the signal that the
  memo is not forcing a real choice.
- The "wait" calls have explicit re-evaluation criteria, and
  those criteria actually trigger a re-evaluation when they
  are met. Watching a "wait" silently turn into "ignore
  forever" is the common failure mode.
- You can predict, before a working-group meeting, which
  proposals will survive the room and which will not — and
  your predictions calibrate over time.
- Other senior architects inside the company bring you
  pre-decision, not post-decision. Being told about a
  standards call after it has been made is a demotion
  disguised as inclusion.
- Your name appears on at least one artifact outside the
  company — a working-group minutes entry, a draft-author
  line, a maintainer list, a blog post the ecosystem cites —
  because that is the evidence that the engagement is real.

## Where to go next

- **Siblings at this level**:
  [`mod-601-org-wide-architecture`](../mod-601-org-wide-architecture/)
  (the org-level reference architecture this module acts on),
  [`mod-603-multi-year-investment`](../mod-603-multi-year-investment/)
  (how multi-year standards bets get funded),
  [`mod-604-stakeholder-coalition`](../mod-604-stakeholder-coalition/)
  (the coalition mechanics that make engagement survivable),
  [`mod-605-tech-debt-modernization`](../mod-605-tech-debt-modernization/)
  (what to do when the standard you adopted five years ago is
  now the debt).
- **Technical depth** (reference implementations, standard-compliant
  platforms): the engineer-level repos in the AI Infrastructure
  Curriculum.
- **Prior strategy patterns** (where this module picks up):
  `ai-infra-senior-architect-learning`, particularly
  `mod-402-executive-leadership`.
