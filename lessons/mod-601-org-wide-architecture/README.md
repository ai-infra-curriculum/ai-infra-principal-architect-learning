# mod-601-org-wide-architecture: Organization-Wide Architecture

**Level**: principal-architect-learning
**Duration**: 30-50 hours
**Prerequisites**: senior-engineer or senior-architect level

## Overview

Organization-wide architecture is the first capability of the
Principal AI Infrastructure Architect role. It is also the one
most often misunderstood.

A senior architect designs the AI platform their team runs. A
principal architect designs the *conditions* under which every
team across the company can build and run AI systems well. The
output is not a bigger diagram — it is a smaller set of
load-bearing decisions, standards, and reference designs that
let dozens of senior architects reach consistent answers
without consulting you on each one.

This module teaches that altitude shift. By the end, you can
write a reference architecture for an organization's AI
infrastructure, make the strategic bets that go with it, and
defend the result to engineering leadership, finance, and
security — the three audiences whose approval you need and
whose attention you lose first.

## Who this module is for

- Senior AI Infrastructure Architects taking on their first
  org-wide mandate (a company-wide inference platform, a
  unified training stack, a GPU fleet shared across business
  units).
- Staff-level engineers who have been informally doing this
  work and need the vocabulary and artifacts to make it
  legible.
- Architecture Review Board members who need a shared frame
  for what "principal-architect work" is supposed to look like
  when it hits their queue.

If you are still designing one system at a time, that is fine
— this module will feel like it is skipping steps. Finish the
senior-architect curriculum first.

## Learning Objectives

By the end of this module, you can:

- **Describe org-wide architecture at the right altitude.**
  Explain the difference between designing a system, designing
  systems across a product, and designing the conditions for
  many systems — and name which one you are being asked to do
  in any given engagement.
- **Produce a reference architecture for AI infrastructure
  across an organization.** Not a single-system diagram. A
  capability map, a target state, a current state, and the
  gap between them, in a form that survives executive review
  and can be handed to senior architects as input to their
  own work.
- **Author the standards that constrain local decisions
  without freezing them.** Write rules for serving, training,
  storage, networking, observability, and cost that engineers
  across the org can apply locally and that admission control
  can enforce where possible.
- **Run a cross-architecture review.** Sit in a proposal
  review and surface the globally-wrong parts of a locally-
  optimal design without redesigning it in the room.
- **Write a strategy memo a non-technical executive will
  actually read.** One page, with the decision, the
  alternatives, the cost, and what you are giving up. A memo
  that forces a choice rather than describing options.
- **Map the stakeholder coalition** required to land an org-
  wide architectural change — finance, security, platform
  engineering, product, SRE — and sequence the conversations
  in an order that does not collapse on the first objection.

## What you will produce

By the end of the module you will have drafted the full set of
artifacts a principal architect carries into an engagement:

- A **reference architecture** for an AI infrastructure
  platform at a hypothetical organization (multi-business-unit,
  hybrid cloud, mixed training and inference workloads).
- A **strategy memo** proposing one significant architectural
  bet on that platform — for example, consolidating onto one
  inference runtime, or moving training to a managed
  scheduler.
- A **stakeholder map** showing who approves, who is
  consulted, who is informed, and who can kill the proposal.
- A **roadmap** that sequences the bet across four to eight
  quarters, with the dependencies and reversibility of each
  step made explicit.
- A **presentation** that a VP of Engineering, a CFO
  delegate, and a CISO would each take something useful out
  of.

These five artifacts are what the exercises walk you through.

## Module structure

- `README.md` — this file.
- `lecture-notes/01-overview.md` — the altitude shift, the
  three capabilities (strategy, standards, review), the
  artifacts, and the political layer.
- `exercises/exercise-01-case-study.md` — a strategic case
  study on a company-wide AI infrastructure decision.
- `exercises/exercise-02-strategy-memo.md` — draft the memo
  that lands the decision with leadership.
- `exercises/exercise-03-stakeholder-mapping.md` — map and
  sequence the coalition.
- `exercises/exercise-04-roadmap.md` — turn the memo into a
  multi-quarter roadmap with explicit reversibility at each
  step.
- `exercises/exercise-05-presentation.md` — the executive
  presentation.
- `quiz.md` — discussion-style reflection questions on when
  org-wide architecture work is the right investment and how
  to tell when it is failing.
- `resources.md` — the frameworks worth knowing (Wardley
  maps, Three Horizons, Cynefin, DACI/RACI) and the cross-
  references to the senior-architect curriculum.

## How to work through it

This is a 30–50 hour module. The lecture notes are short on
purpose; the hours go into the exercises, which are open-ended
by design.

A good rhythm:

1. Read the lecture note once. Do not take notes yet.
2. Do Exercise 01 (case study) using an organization you
   actually know — your current one if you can, or one you
   have worked at. Imaginary orgs produce imaginary artifacts.
3. Come back to the lecture note. The second read will pick
   up what you missed; the artifacts in the lecture will now
   map to things you have tried to produce.
4. Do Exercises 02–05 as a connected set. The memo, the
   stakeholder map, the roadmap, and the presentation are the
   same decision viewed four ways. If they drift apart, one
   of them is wrong.
5. Finish with the quiz. The discussion questions are the
   calibration pass — if your answers surprise you, re-read
   the relevant lecture section.

## The political layer

Org-wide architecture is a political activity. The decisions
are technical, but they are entangled with who is empowered
to make them, which vendor relationships are load-bearing,
and which VP's organization gets smaller or larger as a
result. Pretending otherwise is the fastest way to get a
titled-but-ignored principal-architect role.

The exercises surface this on purpose. The stakeholder map
is not optional. The memo is written for a specific audience
with specific authority. The roadmap sequences the political
work, not just the engineering work. If the exercises feel
like they are about people rather than systems, that is
correct — the systems are the easy part.

## What this module is not

- It is not a tour of enterprise architecture frameworks.
  TOGAF, Zachman, and the AWS/Google/Azure well-architected
  frameworks are tools; this module expects you can pick up
  a framework and apply it. <!-- needs-research: specific
  up-to-date framework version citations before adding them
  directly to this module -->
- It is not AI infrastructure 101. If you do not know what a
  GPU scheduler is, what a model-serving runtime does, or how
  a feature store fits into training and inference, finish
  the senior-architect modules first.
- It is not a leadership-communication module. Those skills
  show up in the memo and presentation exercises, but
  Executive Communication has its own module in the
  curriculum.

## Signals of mastery

You have mastered org-wide architecture when:

- Senior architects on other teams can describe the target
  architecture without checking with you. The direction is
  legible.
- Architectural proposals from different teams start to
  converge on consistent answers for shared concerns —
  serving, observability, cost allocation — because the
  standards are doing the work.
- Your memos get approved or rejected on their merits, not
  deferred. Deferral is the signal that the memo is not
  forcing a real choice.
- Finance, security, and platform engineering all cite your
  reference architecture in their own documents. That is the
  architecture being adopted.
- You are pulled into proposals early. Being pulled in late
  is a demotion disguised as inclusion.

## Before you move on

Do all five exercises on the same organization and the same
architectural decision. Then open [Module 602: Industry
Standards + Influence](../mod-602-industry-standards/README.md),
which picks up where this one leaves off: once you can shape
architecture inside one organization, the next move is
shaping the standards the industry runs on.
