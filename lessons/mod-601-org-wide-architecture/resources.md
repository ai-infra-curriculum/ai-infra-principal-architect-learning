# Resources — Organization-Wide Architecture

This is a leadership-level module. The reading list is
short on purpose: the frameworks here are load-bearing for
the artifacts in the exercises. Everything else is
optional.

## Frameworks the exercises assume

### Wardley Maps

Situational-awareness maps that plot capabilities against
their position on an evolution axis (genesis → custom
build → product/rental → commodity/utility). Used in
Exercise 01 to tell the difference between a capability
worth building in-house and one that has become
infrastructure.

- Simon Wardley, *Wardley Maps* (published serially on
  Medium under Creative Commons CC BY-SA 4.0).
  <!-- needs-research: canonical landing URL for the collected book; link to that rather than the first chapter. -->
- Simon Wardley, "Anticipation" (OSCON 2015 keynote) —
  original talk introducing the technique.

### Three Horizons of Growth

A portfolio model distinguishing horizon 1 (defend core),
horizon 2 (build emerging), and horizon 3 (seed future).
Used in Exercise 04 to check that the roadmap is not all
horizon 1 — all defend, no seed — which is how org-wide
architecture programs ossify.

- Baghai, Coley, and White, *The Alchemy of Growth*
  (McKinsey, 1999). The original articulation.

### Cynefin

A sense-making framework for deciding whether a problem is
clear, complicated, complex, or chaotic — and therefore
what kind of response is appropriate. Useful in Exercise 02
when the "do nothing" alternative is really "the problem is
complex and we should probe before committing."

- Snowden and Boone, "A Leader's Framework for Decision
  Making," *Harvard Business Review*, November 2007.

### DACI and RACI

Decision-rights models.
- **RACI** (Responsible, Accountable, Consulted, Informed)
  is the common baseline, in project-management literature
  since the 1970s.
- **DACI** (Driver, Approver, Contributors, Informed) is
  the variant most useful for one-off strategic
  decisions; the Driver role maps naturally to the
  principal architect's position in Exercise 03.
  <!-- needs-research: confirm the original Intuit vs. Atlassian provenance of DACI before citing a specific source. -->

## Primary-source reading

Short list. Read one; do not binge.

- Gregor Hohpe, *The Software Architect Elevator*
  (O'Reilly, 2020). The best treatment of operating across
  organizational altitudes.
- Mark Richards and Neal Ford, *Fundamentals of Software
  Architecture* (O'Reilly, 2020). The vocabulary the
  reference architecture in Exercise 01 will use.
- Neal Ford, Rebecca Parsons, Patrick Kua, *Building
  Evolutionary Architectures* (O'Reilly, 2017; 2nd ed.
  2023). The case for architectures designed to change,
  not architectures designed to last.
- Will Larson, *The Engineering Executive's Primer*
  (O'Reilly, 2024). The operator's view of the audience
  you are writing memos for in Exercise 02.

## Standards and reference material

For the standards layer referenced in the lecture notes:

- *The Open Group Architecture Framework (TOGAF) Standard,
  10th Edition* — treat it as a vocabulary and a set of
  deliverable templates, not a method you follow start to
  finish.
- NIST AI Risk Management Framework (NIST AI 100-1) — the
  controls vocabulary the CISO audience in Exercise 05 is
  most likely to reach for.

## Cross-references within this curriculum

- [Module 00 — Your Relationship to the Model](../00-your-relationship-to-the-model/README.md):
  the boundary this role sits at. Re-read before Exercise 01.
- [Module 602 — Industry Standards + Influence](../mod-602-industry-standards/README.md):
  once a reference architecture works inside the
  organization, this is how it travels further.
- [Module 603 — Multi-Year Investment](../mod-603-multi-year-investment/README.md):
  the funding mechanics behind the roadmap in Exercise 04.
- [Module 604 — Stakeholder Coalition](../mod-604-stakeholder-coalition/README.md):
  expanded treatment of the coalition work introduced in
  Exercise 03.
- [Module 605 — Tech Debt Modernization](../mod-605-tech-debt-modernization/README.md):
  the modernization patterns that most org-wide bets
  reduce to in practice.

The paired solutions repo
(`ai-infra-principal-architect-solutions`, module
`mod-601`) has worked examples of the artifacts produced by
each exercise. Use it to calibrate after you have drafted
your own — not before.
