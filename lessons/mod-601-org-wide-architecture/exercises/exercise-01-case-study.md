# Exercise 01 — Strategic Case Study

**Time:** 4–8 hours over a week.
**Output:** a five-to-eight-page case study document and
a one-page capability map.

## The prompt

Pick one organization you know in enough detail to write
truthfully about — your current employer, a past one, or
one you have worked with closely as a consultant or
partner. Describe how that organization builds and runs AI
systems today at the *principal-architect* altitude.

A system diagram is not a case study. A case study answers:
what capabilities does this organization have, how are
they distributed across teams and vendors, where are the
load-bearing decisions, and what breaks first when demand
grows 10x?

If no real organization is available, use one covered
extensively in public writing — a company with mature
engineering blogs, re:Invent / KubeCon talks, and SEC
filings dense enough that you can reconstruct the stack.
Fictional organizations produce fictional architectures and
you will not learn anything useful from them.

## What to produce

### 1. Capability map (1 page)

List the capabilities the organization has for building and
running AI systems. Group them into roughly these clusters:

- **Data** — collection, labeling, feature storage, access
  control.
- **Training** — scheduling, distributed training, experiment
  tracking, model registry.
- **Inference** — serving runtime, routing, autoscaling,
  caching, batch.
- **Platform** — identity, secrets, networking, cost
  allocation, observability.
- **Governance** — model evaluation, safety review, policy,
  audit.

For each capability, note: who owns it, whether it is
centralized or per-team, whether it is built or bought, and
what it is called internally (the name matters — if there
are three names you have three implementations).

### 2. Current-state narrative (3–5 pages)

Write prose, not bullets. Cover:

- **Origin.** How did this architecture get here? Which
  decisions were deliberate and which were accidents of
  hiring, acquisitions, or vendor pushes?
- **Load-bearing pieces.** Which two or three components,
  if removed, would make the rest of the system unusable
  within a quarter? These are what you are really
  defending when you say "we chose X."
- **Shadow architecture.** Which teams are routing around
  the official architecture, and what does that tell you
  about where the official one is wrong?
- **The three audiences.** How would engineering
  leadership, finance, and security each describe this
  architecture today? Where do their descriptions
  disagree? The disagreements are the lever points.

### 3. Target-state sketch (1 page)

One page, no more. Where does this architecture need to be
in three years for the organization's AI product bets to be
achievable? Not a wish list — a target that implies
specific trade-offs the current architecture does not make.

### 4. Gap and bet (1 page)

Name one architectural bet that would close a meaningful
part of the gap. This is what Exercises 02–05 will develop.
Good candidates: consolidate onto a single inference
runtime, move training onto a managed scheduler, build a
shared feature store, replace a bespoke model registry.

Avoid bets that are really programs ("become AI-native").
Prefer bets that have a single reversible decision at the
center.

## What good looks like

- A senior architect at the organization, reading your
  current-state narrative, would say "yes, that is how it
  works" — including the parts they are embarrassed by.
- The load-bearing pieces are named and explained, not just
  listed.
- The target state forces at least one trade-off the
  current architecture is avoiding.
- The bet in section 4 is specific enough that you could
  write the memo for it in Exercise 02 without any further
  scoping conversation.

## Keep it

Save the capability map and the bet statement — Exercises
02 through 05 all key off them. If you revise the bet
later, update this document first and propagate.
