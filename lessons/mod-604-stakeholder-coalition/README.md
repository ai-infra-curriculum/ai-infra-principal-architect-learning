# mod-604-stakeholder-coalition: Stakeholder Coalition Building

**Level**: principal-architect-learning
**Duration**: 30-50 hours
**Prerequisites**: senior-engineer or senior-architect level

## Overview

A principal architect's proposals almost never fail on the
technical merits. They fail because the wrong people were in
the room, a silent veto was not surfaced in time, or the
coalition that would have carried the work dissolved between
the decision and the funding cycle. "Stakeholder coalition
building" is the unglamorous name for the skill that keeps
technically sound work from dying in the organizational
layer.

This module is about that work. It covers four recurring
decisions that sit on a principal architect's plate at this
altitude:

1. **Who actually decides.** Reading an organization well
   enough to name the decision-maker, the veto holders, the
   champions, the skeptics, and the neutrals — rather than
   the official org-chart version of any of them.
2. **How to pre-sell.** Moving each stakeholder before the
   decision meeting rather than during it: the 1-1
   conversations, the written addresses to objections, the
   visible wins for veto holders.
3. **How to run the decision itself.** Treating the meeting
   as ratification of work that has already happened, not as
   the moment of persuasion.
4. **How to maintain the coalition.** Noticing when a
   coalition is decaying — rotations, fading urgency,
   adjacent decisions made without consulting the initiative
   — and renewing it before it dissolves.

A fifth question — **when the coalition is unwinnable** —
comes up rarely but matters when it does. The module treats
it directly: part of the skill is recognizing a losing
coalition early and either reshaping the proposal, changing
the forum, or stepping back rather than spending political
capital on a doomed push.

Coalition work looks political and is mostly structural: the
move is almost always "find the right stakeholders, give them
real information early, and make the decision easy to say yes
to." The learner outcome for this module is to be the kind of
architect whose proposals land in rooms already pre-sold —
not because the politics are theatrical, but because the
groundwork has been done.

## Who this module is for

- Senior AI Infrastructure Architects whose next proposal
  touches more than one organization — a shared inference
  platform, a cross-business-unit GPU pool, a tenancy change
  that reshapes who pays for what — and who already know the
  technical answer but have watched comparable proposals die
  on the political layer.
- Staff-level architects who already carry the technical side
  of cross-team decisions but need the stakeholder map,
  pre-sell cadence, and decision-forum artifacts to match
  the altitude of the proposal rather than being improvised
  into a slide deck the night before a review.
- Architecture Review Board members, VP-level reviewers, and
  Chiefs of Staff who re-litigate the same coalition-level
  failures every planning cycle because the organization has
  no shared vocabulary for what "pre-sold" and "veto holder"
  actually mean.

If your proposals currently involve one team and one budget
owner, you are probably earlier than this module. Finish
[`mod-601-org-wide-architecture`](../mod-601-org-wide-architecture/)
first — the org-wide reference architecture is what the
coalition work in this module exists to carry across the
line.

## Learning Objectives

By the end of this module you should be able to:

- **Map stakeholders honestly.** Produce a working
  stakeholder map that names decision-makers, veto holders
  (security, legal, procurement, finance), supporters,
  skeptics, and neutrals — including what each of them
  needs from you — and treat the map as live rather than
  one-shot.
- **Pre-sell a proposal.** Run the 1-1 conversations that
  surface objections *before* they appear in the room, and
  translate what you hear into written addresses inside the
  proposal itself.
- **Run a decision meeting.** Structure the meeting so the
  decision-maker arrives knowing what they are being asked,
  knowing the objections have been heard, and knowing the
  room is ready to move — and recognize the failure mode of
  persuading live instead of ratifying.
- **Clear veto gates.** Design each major stakeholder group
  — security, legal, procurement, finance — a visible win
  from the proposal, so their gate becomes a yes instead of
  a stall.
- **Treat disagreement as information.** Elicit skepticism
  deliberately, update the proposal in response, and
  acknowledge the contribution — so skeptics become
  collaborators rather than veto holders.
- **Maintain a coalition over time.** Detect decay
  (rotations, missed syncs, adjacent decisions made without
  the initiative) and run the renewal work — re-briefings,
  champion refresh, re-anchoring the problem — before the
  coalition dissolves.
- **Escalate carefully.** Know when to raise a blocked
  decision up the hierarchy, when to reshape it instead,
  and when to let it go — including the cost of the
  escalation on the next three proposals.
- **Keep politics in service of engineering.** Recognize
  when political work has become its own end and recenter
  on the technical problem it was supposed to unblock.

## What you will produce

By the end of the module you will have drafted the full set
of artifacts a principal architect carries into a
coalition-dependent decision:

- A **case study** reconstructing a real coalition outcome
  — a proposal that passed against odds, a proposal that
  failed on the political layer despite technical merit, or
  a decision that was ratified but then quietly reversed by
  adjacent choices — with the stakeholder dynamics (who
  moved whom, which objections surfaced late, where the
  coalition dissolved) made explicit alongside the technical
  question.
- A **strategy memo** proposing one architecturally
  significant decision on your current platform. One page.
  Carries the problem, the recommendation, the two or three
  objections you expect, and the written addresses to each
  — so the document itself is doing the pre-sell work the
  1-1s started.
- A **stakeholder map** of the decision-makers, veto
  holders (security, legal, procurement, finance),
  supporters, skeptics, and neutrals around the memo — with
  what each of them needs from you named explicitly, and
  the plan for each named with it.
- A **roadmap** that sequences the 60–90 day coalition
  work: the 1-1s, the pre-reads, the objection-driven memo
  revisions, the decision forum, and the renewal cadence
  that keeps the coalition intact between ratification and
  delivery.
- A **presentation** that defends the recommendation to a
  simulated decision forum under questioning from
  stakeholders playing veto-holder and skeptic roles — with
  the goal of ratifying work that has already happened in
  1-1s, not persuading the room live.

These five artifacts are what the exercises walk you
through.

## Module Structure

- **README** (this file) — scope, learning objectives, and
  how the module fits together.
- **lecture-notes/01-overview.md** — the orientation
  lecture: why coalitions are a real skill, the stakeholder
  map, how to move it, the decision meeting, disagreement
  as information, coalition decay, and the political
  reality underneath all of it.
- **exercises/** — a five-exercise arc that moves from
  analysis to a defended recommendation. Each exercise
  feeds the next:
  - **01 Case study** — reconstruct a real coalition
    outcome inside your organization (a proposal that
    passed against odds, or one that failed on the
    political layer despite technical merit) and explain
    what actually drove it.
  - **02 Strategy memo** — write a one-page recommendation
    for a live architecture decision, with the problem,
    the recommendation, the objections you expect, and the
    addresses to them already in the document.
  - **03 Stakeholder mapping** — map the decision-makers,
    veto holders, supporters, skeptics, and neutrals around
    the memo; name who needs what from you, and what you
    plan to do about each.
  - **04 Roadmap** — translate the memo and the stakeholder
    map into a 60–90 day coalition plan: 1-1s, drafts,
    pre-reads, the decision forum, and the renewal cadence
    if it passes.
  - **05 Presentation** — deliver the proposal to a
    simulated decision forum, defend it under questioning
    from stakeholders playing veto-holder and skeptic
    roles, and debrief on what moved and what did not.
- **quiz.md** — strategic-thinking discussion questions
  (prioritization, failure modes, success metrics, smallest
  first step, stakeholder alignment).
- **resources.md** — frameworks worth knowing (Wardley
  Maps, Three Horizons, Cynefin, DACI/RACI) and
  cross-references to adjacent modules.

The exercises are arranged so that each one's output is the
next one's input: the memo from 02 feeds the stakeholder map
in 03; the map feeds the roadmap in 04; the roadmap feeds
the presentation in 05. Working them in order is deliberate.

## How to approach the module

Treat this as leadership work with a technical substrate,
not technical work with a political overlay. The
deliverables look like strategy artifacts (memos, maps,
roadmaps, presentations) because that is the altitude: the
technical judgment is necessary but not sufficient, and
most proposals at this level fail in the stakeholder layer
long before they fail on the merits.

Three practical suggestions:

- **Pick a real coalition problem, not a hypothetical
  one.** The exercises get sharper fast when the
  stakeholders have names and the decision is live. If
  there is no open proposal on your plate, pick one from
  the near past — something that passed, stalled, or died
  — and work it as if the decision were still open.
- **Build the stakeholder map before you draft the memo.**
  The temptation is to write the proposal first and figure
  out who needs to see it afterwards. A memo written on
  top of an honest stakeholder map is a different document
  from one written in a vacuum, and veto holders can tell
  the difference immediately.
- **Run at least one real 1-1 pre-sell.** The single
  highest-leverage move in this module is talking to one
  skeptic before the proposal goes out. One conversation
  will teach you more about the coalition than any amount
  of reading or mapping.

## The coalition layer

The technical layer of a cross-organizational decision —
"is the design right, does it compose with what we run,
does the migration path close" — is the easy part. Senior
architects solve it routinely. What makes this a
principal-level module is the coalition layer sitting on
top of it:

- **Veto holders are not opponents.** Security, legal,
  procurement, and finance each have a gate they are
  accountable for holding closed by default. The job is
  not to defeat the gate; it is to design a proposal that
  gives each gate-holder a visible win — a cleaner audit
  surface, a simpler contract shape, a tighter cost
  envelope — so the gate opens as a yes instead of
  stalling as a maybe.
- **Silent vetoes kill more proposals than loud ones.**
  The objection raised in the room can be addressed in the
  room. The objection raised in a corridor conversation
  after the meeting, or never raised and only expressed
  through a withheld signature, is the one that defers
  the decision indefinitely. Pre-sell work exists to pull
  silent vetoes into surfaceable objections.
- **Pre-selling is not manipulation.** The 1-1
  conversations before a decision meeting are where
  objections get heard honestly and the proposal actually
  gets improved. A decision meeting that is purely
  ratification is the signal that the real work happened
  — not that it was skipped.
- **Coalitions decay on a quarter-to-quarter clock.** The
  stakeholder who approved a proposal in Q1 may have
  rotated out, lost headcount, or been reassigned by Q3.
  Treating the coalition as fixed after the decision
  meeting is how initiatives arrive at delivery with
  nobody left who remembers signing up for them.
- **Adjacent decisions can unwind a ratified one.** A
  reorg, a budget cut, a vendor renegotiation, or a
  neighboring platform's roadmap change can quietly
  invalidate the assumptions a coalition agreed to.
  Watching the adjacent decisions is part of maintaining
  the coalition, not a separate activity.
- **Escalation is expensive.** Raising a blocked decision
  to the next level of management can unblock it once,
  but it costs political capital against the next three
  proposals — the people you escalated past remember.
  Architects who escalate as a first move instead of a
  last one become the architect nobody pre-briefs.
- **The theater-of-politics failure mode.** When the
  coalition work becomes the point — more stakeholders
  added, more pre-reads circulated, more pre-sell
  meetings on the calendar than the decision warrants —
  the engineering it was supposed to unblock stops
  happening. The signal is proposals that never move
  from mapped to ratified; the remedy is to recenter on
  the technical problem and decide something.

The exercises surface each of these on purpose. If your
stakeholder map, roadmap, and presentation are not about
the people and the rhythm of their involvement at least
as much as about the technical proposal, they are
incomplete.

## What this module is not

- It is not a negotiation tutorial. Named
  negotiation frameworks (BATNA, interest-based
  bargaining, the Harvard method) are tools; this module
  expects you can pick one up and apply it. The
  practitioner-level negotiation material lives outside
  the curriculum.
- It is not a people-management module. Line-management
  skills — performance conversations, hiring, promotion
  — are adjacent but distinct. Coalition building is a
  peer-to-peer skill that does not depend on org-chart
  authority over the people in the coalition.
- It is not a leadership-communication module. Those
  skills show up in the memo and presentation exercises,
  but Executive Communication has its own module in the
  senior-architect curriculum
  (`ai-infra-senior-architect-learning/mod-402-executive-leadership`).
- It is not a substitute for HR, legal, or ethics
  review. When a coalition question shades into a
  grievance, a contract dispute, or a compliance
  escalation, those decisions belong with the people
  whose job it is — not with the architect running the
  stakeholder map.

## Signals of mastery

You have mastered this material when:

- Decision meetings on your proposals finish in the time
  they were scheduled for, with the decision made.
  Proposals that get deferred for "more alignment" are
  the signal that the pre-sell work was incomplete, not
  that the room was difficult.
- Veto holders — security, legal, procurement, finance —
  bring their concerns to you before the decision forum,
  not in it. Being told in the room is the signal that
  the 1-1 cadence did not happen or did not land.
- Skeptics on your proposals show up as co-authors on
  the revised memo rather than as dissenters on the
  decision. The written address to their objection is
  specific enough that they recognize themselves in it.
- Your coalitions survive a rotation or a reorg without
  the initiative stalling. The renewal work is on your
  calendar as a cadence, not a reactive scramble after
  someone leaves.
- You are pulled into decisions early — at the
  problem-framing stage, not the proposal-review stage.
  Being told about a cross-team decision after the shape
  is set is a demotion disguised as inclusion.
- Your name shows up on at least one decision that was
  ratified in a room you were not in, because the
  stakeholder map and the pre-reads did the work. That
  is the evidence that the coalition machinery is
  trusted beyond your presence.

## Where to go next

- **Siblings at this level**:
  [`mod-601-org-wide-architecture`](../mod-601-org-wide-architecture/),
  [`mod-602-industry-standards`](../mod-602-industry-standards/),
  [`mod-603-multi-year-investment`](../mod-603-multi-year-investment/),
  [`mod-605-tech-debt-modernization`](../mod-605-tech-debt-modernization/).
- **Technical depth** (reference implementations, platform
  decisions that generate stakeholder work): the
  engineer-level repos in the AI Infrastructure
  Curriculum.
- **Prior leadership patterns** (where this module picks
  up): `ai-infra-senior-architect-learning`, particularly
  `mod-402-executive-leadership`.
