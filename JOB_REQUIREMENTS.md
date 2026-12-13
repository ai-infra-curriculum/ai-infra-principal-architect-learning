# Job Requirements — Principal AI Infrastructure Architect

**Cycle**: 2026-12
**Role**: Principal AI Infrastructure Architect (level 60)
**Window**: postings observed 2026-09-14 → 2026-12-13 (last 90 days)
**Sample**: 25 in-scope postings (9 carry-forward-open/refreshed from the 2026-10 baseline + 16 net-new; 16 prior-cycle postings closed/aged-out this cycle and retained for context only; 3 prior-cycle postings access-blocked and excluded from frequency counts; 20 excluded as IC-engineer / customer-facing / product-scope / out-of-window despite Principal title)
**Bottom line**: **Fifth consecutive hold-steady cycle.** No requirement crosses the `(freq ≥ 30%) AND (≥ 3 distinct postings) AND (not covered anywhere in curriculum)` gate. Headline events: (1) **MCP (Model Context Protocol) confirms the 15% principal-altitude bullet trigger for a second consecutive cycle** (16% → 20%; climb trajectory now unambiguous at 0% → 16% → 20%). Still below the 30% delta gate. (2) **Agentic AI architecture continued climb** (60% → 68%), approaching but still below the 70% module-opening threshold set in 2026-06. (3) **AI governance framework sustained climb** (80% → 88%) — fully covered by project-03. (4) **NIST AI RMF / ISO/IEC 42001 / OWASP LLM Top 10 / sovereign cloud all downgraded to 0%** as pre-committed in the 2026-10 watchlist: Wells Fargo r-555203 remains non-direct-verifiable across three consecutive cycles and is now moved to context-only. Bull/Atos p34 aged out of window. (5) **MLOps/LLMOps governance climbed sharply** 16% → 36% — crosses the 30% threshold, but ownership stays at level 30 per the ownership rule; principal-altitude framing already lives in project-01 D5. (6) **Vuori adds first-ever explicit EU AI Act standalone citation** (4%). (7) **First in-scope APAC posting in two cycles** (Execo, India).

Sector distribution: financial services 9, healthcare/payer/life-sciences 5, tech vendor/device 3, industrial/manufacturing 2, telco/media 2, travel/retail-tech 2, aerospace/defense 1, insurance 1, tax/compliance SaaS 1, services/BPO 1. Geographic distribution: US ~72%, EMEA ~16%, Canada ~4%, APAC ~4%. See `.aicg/job-requirements.json` for the full normalized dataset, cycle-over-cycle deltas, and posting-level citations.

## How to read this document

- Requirements are grouped by theme and ordered by posting frequency (descending).
- Each requirement names the **lowest-level role** that owns its primary coverage (the ownership rule). Where this role adds architectural or leadership framing on top, the local module is listed too.
- For requirements not covered anywhere in the curriculum, an external resource would be listed instead. None this cycle.
- Frequency is the share of in-scope postings that explicitly cite the requirement in the verbatim posting text.
- Deltas (▲/▼) compare to the 2026-10 baseline. Absence of an arrow means ±2pp or less.

## Group 1 — Architectural strategy & reference architecture

Core executive-architect responsibilities. All cleanly covered.

| Requirement | Freq (Δ) | Primary coverage |
|---|---|---|
| Own enterprise AI reference architecture | 100% ▲ | [project-01-enterprise-platform](projects/project-01-enterprise-platform/README.md); [mod-601-org-wide-architecture](lessons/mod-601-org-wide-architecture/) |
| Multi-year AI/architecture roadmap (3–5 years) | 52% ▲ | [mod-603-multi-year-investment](lessons/mod-603-multi-year-investment/); [project-02-technology-roadmap](projects/project-02-technology-roadmap/README.md) |
| Enterprise architecture frameworks (TOGAF / Zachman / ArchiMate / FEAF / SAFe) | 32% | [mod-601-org-wide-architecture](lessons/mod-601-org-wide-architecture/) |
| Multi-cloud / hybrid cloud reference architecture | 32% | [mod-601-org-wide-architecture](lessons/mod-601-org-wide-architecture/); [project-01-enterprise-platform](projects/project-01-enterprise-platform/README.md) (§4 multi-cloud trade-off) |
| Reusable patterns / platform-as-product operating model | 28% | [project-01-enterprise-platform](projects/project-01-enterprise-platform/README.md) (§7 operating model, D8 RACI) |

**Note on 96% → 100% reference-architecture climb**: Universal in the in-scope sample. Even domain-specific principals (Caterpillar Physical AI, Penn Medicine clinical workflows) author reference architectures within their domain scope. Sample-filter artifact at this point, not a market signal per se. Coverage unchanged.

**Note on multi-year roadmap climb (48% → 52%)**: Continued modest climb. Multi-year framing explicit in GE Vernova ("multi-year AI data architecture roadmap"), GSK ("multi-year enterprise architecture strategy"), AstraZeneca ("strategic investment priorities"), S&P Global ("multi-year technology strategy"), Comcast ("sequenced roadmap"), BNC ("reference architectures… strategy"). Fully covered.

**Evidence highlights (net-new this cycle)**: Nordea Chief Enterprise Architect Advanced AI ("shape enterprise architecture and AI strategies aligned with business priorities… architecture principles and governance standards for responsible AI"), National Bank of Canada Chief AI Architect ("define and drive enterprise AI architecture strategy, reference architectures, guardrails, scalable patterns"), AXA XL Chief Enterprise Architect ("define and govern enterprise-wide architecture vision… end-to-end integrated AI-based architecture"), S&P Global Principal AI Architect ES ("enterprise architecture and multi-year technology strategy"), Comcast FreeWheel Principal Architect Gen & Agentic AI ("architecture strategy and sequenced roadmap connecting business priorities to platform investments"), Caterpillar Principal Architect AI Factory ("define data architecture that enables Physical AI and autonomous systems to learn, reason, and operate at scale"), Vuori Principal AI Architect & Governance ("senior technical authority for AI platform design, enterprise architecture standards, responsible AI").

## Group 2 — Governance, standards & ARB

The principal architect typically chairs (or co-chairs) the architecture review board and owns the standards program. Fully covered.

| Requirement | Freq (Δ) | Primary coverage |
|---|---|---|
| AI governance framework (policies, standards, exception process) | 88% ▲ | [project-03-governance-framework](projects/project-03-governance-framework/README.md) |
| Regulated-industry compliance (HIPAA, GDPR, SOC2, OSFI, FINTRAC, SR 11-7 / SR 26-2, FedRAMP, FISMA, GxP, NIST SP 800-171, CMMC) | 68% ▲ | [project-01-enterprise-platform](projects/project-01-enterprise-platform/README.md) (regulated multinational scenario) |
| Responsible AI / ethical AI / bias-mitigation standards | 52% ▲ | [project-01-enterprise-platform](projects/project-01-enterprise-platform/README.md) (§5 MRM + EU AI Act); [project-03-governance-framework](projects/project-03-governance-framework/README.md) |
| ARB / design-authority governance | 28% ▲ | [mod-601-org-wide-architecture](lessons/mod-601-org-wide-architecture/); [project-03-governance-framework](projects/project-03-governance-framework/README.md) |
| Model risk management (SR 11-7, OSFI E-23, OCC 2011-12, SR 26-2) | 20% ▲ | [project-01-enterprise-platform](projects/project-01-enterprise-platform/README.md) (regulated FS scenario) |
| **EU AI Act (standalone)** | **4%** ▲ | [project-01-enterprise-platform](projects/project-01-enterprise-platform/README.md) (§5 MRM + EU AI Act embedded). <!-- needs-research: First-ever explicit standalone citation this cycle — Vuori "EU AI Act" explicit in requirements. Covered via project-01 §5. If climbs to ≥15% next cycle, consider bullet refinement inside project-01 §5 adding EU AI Act Annex III mapping as a named sub-question. Not module-worthy. --> |
| **NIST AI RMF (explicit)** | **0%** ▼ | Covered generically in [project-03-governance-framework](projects/project-03-governance-framework/README.md). <!-- needs-research: DOWNGRADED TO 0% per 2026-10 watchlist pre-commitment. Wells Fargo r-555203 (sole prior-cycle citation) is now non-direct-verifiable across three consecutive cycles and moved to stale_context_only. Watchlist retained but at lower priority — effectively dormant pending resurgence via a different employer. --> |
| **ISO/IEC 42001 (explicit)** | **0%** ▼ | Covered generically in [project-03-governance-framework](projects/project-03-governance-framework/README.md). Same story — Wells Fargo r-555203 downgrade. |
| **OWASP LLM Top 10 (explicit)** | **0%** ▼ | Owned at `ai-infra-security-learning` (level 35). Same Wells Fargo stale-citation story. |

**AI governance framework climb (80% → 88%)**: Sustained growth; governance is now cited by all but three in-scope postings. Net-new postings continue to describe governance as a first-class responsibility — BNC ("AI governance, ethics, regulatory compliance, risk management"), Nordea ("governance standards for responsible AI"), Vuori (governance in title; "EU AI Act" explicit), S&P Global ("AI governance and responsible AI frameworks"), Comcast ("security, privacy, safety, and governance"), Penn Medicine ("embed adaptive guardrails into enterprise AI architecture standards and governance frameworks"), Caterpillar (implicit via standards), AXA XL ("defining and governing the enterprise-wide architecture vision"). Fully covered by `project-03-governance-framework`. **No content change needed.**

**Regulated-industry compliance (64% → 68%)**: Modest climb. FS skew holds (BMO, Nordea, BNC, AXA XL, S&P Global, Raymond James, LPL Financial) and is joined by life-sciences (AstraZeneca, GSK, Sarepta — GxP), healthcare (Molina, Penn Medicine — HIPAA/PHI), insurance (Sedgwick — state-level, workers' comp), defense (ManTech — FedRAMP/FISMA adjacent), retail (Vuori — EU AI Act context), and industrial safety (Caterpillar implicit). Fully covered by project-01 §5 multi-regime regulated scenario.

**Note on NIST AI RMF / ISO 42001 / OWASP LLM Top 10 downgrade**: Per the 2026-10 cycle's watchlist pre-commitment: *"Verification debt — Wells Fargo r-555203 remains indexed-but-unverified across two cycles now (direct URL 404; prior cycle cross-indexed via search). If it is not direct-verifiable in the 2026-11 cycle, downgrade its citations (NIST AI RMF, ISO 42001, OWASP LLM Top 10) to context-only and recompute watchlist frequencies."* Wells Fargo r-555203 remains non-direct-verifiable in this cycle (third consecutive cycle) and is not re-indexed via search either. **Executed: downgraded to `stale_context_only`.** All three signals drop to 0% explicit this cycle. Watchlist retained at low priority — if any resurfaces via a different employer, re-open. For now, effectively dormant.

**Evidence highlights**: BNC Chief AI Architect ("enterprise patterns for agentic systems including autonomy boundaries and human-in-the-loop controls"; "AI governance, ethics, regulatory compliance, risk management"), Nordea Chief Enterprise Architect Advanced AI ("secure, private, explainable, traceable, resilient, responsible AI architecture"), AXA XL Chief Enterprise Architect ("accountable for defining and governing the enterprise-wide architecture vision"), S&P Global Principal AI Architect ES ("AI governance and responsible AI frameworks in regulated environments"), Vuori Principal AI Architect & Governance ("enterprise AI governance, risk management, security, and compliance frameworks… EU AI Act… model risk management frameworks"), Penn Medicine Senior Principal EA Applied AI Agentic Architecture ("embed adaptive guardrails into enterprise AI architecture standards and governance frameworks"), BMO Principal Architect AI Platform ("responsible AI and governance… OSFI E-23 / OCC regulatory experience").

## Group 3 — Platform capabilities (gen-AI, MLOps, agentic, MCP)

Generative AI, agentic AI, and MLOps at the platform level remain the dominant capabilities cited. **MCP confirms the 15% watchlist bullet trigger for a second consecutive cycle** and continues to climb; **agentic AI continues toward the 70% module-opening threshold** but does not cross it. All cleanly covered at existing levels.

| Requirement | Freq (Δ) | Primary coverage |
|---|---|---|
| Generative AI / LLM platform architecture (gateway, RAG, eval) | 72% ▲ | [project-01-enterprise-platform](projects/project-01-enterprise-platform/README.md) (§4.4 gen-AI gateway design question) |
| Agentic AI architecture (multi-agent, orchestration, A2A, HITL guardrails) | 68% ▲ | [project-01-enterprise-platform](projects/project-01-enterprise-platform/README.md) (§4.4 gen-AI gateway); [project-02-technology-roadmap](projects/project-02-technology-roadmap/README.md) (emerging-tech radar); deeper hands-on coverage at `ai-infra-agentic-systems-architect-learning` (level 48) and `ai-infra-senior-agentic-ai-engineer-learning` (level 40) |
| MLOps / LLMOps governance at platform level | 36% ▲▲ | Owned at `ai-infra-mlops-learning` (level 30); principal architects add governance framing via [project-01-enterprise-platform](projects/project-01-enterprise-platform/README.md) (D5 governance + MRM control catalogue) |
| **Model Context Protocol (MCP) explicit at platform level** | **20% ▲** | Owned deep at `ai-infra-agentic-systems-architect-learning` (level 48). Principal-architect altitude framing: [project-01-enterprise-platform](projects/project-01-enterprise-platform/README.md) (§4 gen-AI gateway — currently references "multi-agent orchestration" generically). <!-- needs-research: MCP continues to climb (0% → 16% → 20% over three cycles). 5 postings this cycle: GE Vernova "MCP Servers and MCP Registries", DIRECTV "Model Context Protocol (MCP), multi-agent systems, and agent-to-agent orchestration frameworks", Raymond James "MCP-based tooling preferred", ManTech "Agentic Community's MCP Gateway Registry" (new), Execo "Model Context Protocol (MCP) servers for internal systems" (new). The 2026-09 watchlist's 15% principal-altitude bullet trigger is now confirmed for a SECOND consecutive cycle. Pre-committed remediation path (bullet refinement inside project-01 §4 routed to subsequent lesson-authoring run) remains the correct action — NOT a module/exercise/project delta item. Deep MCP implementation stays at level 48. If MCP reaches ≥30% next cycle AND principal-altitude postings start naming MCP registry governance, MCP server auth patterns, or MCP policy enforcement at fleet scale that is not yet covered at level 48, propose an exercise inside mod-601-org-wide-architecture on MCP adoption policy. Do NOT open a new module. --> |
| Agent-to-agent (A2A) orchestration (explicit) | 4% ▼ | Owned deep at `ai-infra-agentic-systems-architect-learning` (level 48). Principal-altitude framing in [project-01-enterprise-platform](projects/project-01-enterprise-platform/README.md) §4; same bullet-refinement path as MCP. |

**Note on agentic AI climb (60% → 68%)**: Continued climb — 17 of 25 postings cite agentic AI explicitly. Net-new postings this cycle are now dominantly agentic-forward: Nordea ("agentic AI in regulated environments"), BNC ("agent-based systems… enterprise patterns for agentic systems including autonomy boundaries and human-in-the-loop controls"), S&P Global ("AI agent orchestration, agentic workflows"), Comcast ("Agentic AI" in title; "agent runtimes, memory, tool integration"), NVIDIA Lead PE ("Enterprise Agentic AI Platform" in title), Execo ("multi-agent orchestration, tool calling, autonomous workflows"), ManTech ("autonomous orchestration layers using the Agentic Community's MCP Gateway Registry"), Penn Medicine ("Applied AI Agentic Architecture" in title), American Airlines ("Agentic AI" in title), NVIDIA Agents ("Enterprise AI Agents Architect"). Six of 25 in-scope titles now include "Agentic" explicitly. **Approaching the 70% module-opening threshold set in 2026-06 for opening `mod-606-agentic-platform-architecture`, but not yet crossing.** The 2026-06 watchlist also requires re-validation of a gap at levels 40/48; that condition is NOT re-validated this cycle. **No new module or exercise proposed. Watch 2027-02 for cross-over.**

**Note on MCP climb (16% → 20%)**: *The watchlist bullet trigger is now confirmed for a SECOND consecutive cycle*. Trajectory is unambiguous: 0% (2026-09) → 16% (2026-10) → 20% (2026-12). Five postings cite MCP explicitly this cycle: GE Vernova (MCP Servers + Registries), DIRECTV (MCP + multi-agent + A2A), Raymond James (MCP-based tooling preferred), ManTech (Agentic Community's MCP Gateway Registry — *new citation*), Execo (MCP servers for internal systems — *new citation*). CVS/Aetna (prior-cycle citation) aged out of window. The 2026-10 cycle's pre-committed remediation path (bullet-level content refinement inside `project-01-enterprise-platform` §4 to be executed by a subsequent lesson-authoring run) remains the correct action — **not** a curriculum-plan delta entry. The 30% delta gate for a new module/exercise/project is NOT met (20% < 30%), and MCP implementation depth remains owned at level 48 per the ownership rule. **Do not confuse the 15% watchlist bullet trigger with the 30% delta gate — the delta remains empty.** Note that ManTech's citation (MCP Gateway Registry) and Execo's citation (MCP servers for internal systems) push MCP into principal-altitude *platform-level* adoption framing — exactly the altitude covered by project-01 §4.

**Note on MLOps/LLMOps sharp climb (16% → 36%)**: Crosses the 30% threshold this cycle (+20pp). Explicit in GE Vernova, Raymond James, BMO, BNC, Caterpillar (MLflow/Kubeflow/W&B), Nordea, S&P Global, Comcast (evaluation/observability), NVIDIA Lead PE. Per the ownership rule, real MLOps/LLMOps ownership stays at level 30 (`ai-infra-mlops-learning`). Principal-architect altitude framing (governance + MRM control catalogue) already lives in `project-01-enterprise-platform` D5. **No new principal-level content needed.** If a principal-specific LLMOps capability (e.g., multi-platform LLM gateway orchestration, LLM evaluation catalogue at fleet scale) emerges in ≥30% of postings NOT covered at level 30 or project-01, propose an exercise in 2027-02.

**Note on A2A decline (8% → 4%)**: Carry-forward churn — Scotiabank (prior-cycle explicit) aged out; only DIRECTV remains with standalone A2A terminology. Multi-agent orchestration (implicit A2A) is much more common (bundled with agentic AI count), but A2A as a standalone named concept remains niche. Watch — if A2A climbs AND the signal is specifically about cross-agent handoff protocols (not just multi-agent orchestration), consider bullet refinement inside project-01 §4.

## Group 4 — Stakeholder & executive influence

Covered by the stakeholder coalition module.

| Requirement | Freq (Δ) | Primary coverage |
|---|---|---|
| Executive influence / C-suite advisory | 64% | [mod-604-stakeholder-coalition](lessons/mod-604-stakeholder-coalition/); [project-01-enterprise-platform](projects/project-01-enterprise-platform/README.md) (D9 board pack) |
| Cross-organizational architecture alignment | (implicit in ~100%) | [mod-601-org-wide-architecture](lessons/mod-601-org-wide-architecture/); [mod-604-stakeholder-coalition](lessons/mod-604-stakeholder-coalition/) |

**Evidence highlights (net-new this cycle)**: Nordea Chief Enterprise Architect Advanced AI ("prior C-level or equivalent senior leadership roles"), AXA XL Chief Enterprise Architect ("senior executive leadership team role in the Technology & AI function"), BNC Chief AI Architect ("executive-level leadership and stakeholder influence"), S&P Global Principal AI Architect ES ("strategic leadership through influence rather than authority… stakeholder communication across executives, regulators, and technical teams"), Comcast FreeWheel Principal Architect ("multi-team influence"), Caterpillar ("business strategy alignment"), AstraZeneca Chief Enterprise Architect ("C-suite influence"), Vuori ("communicate with engineering, business, and executive audiences").

**Note on executive influence (flat at 64%)**: Unchanged. Still ≫30% and fully covered. The "Chief Enterprise Architect" / "Chief AI Architect" / "VP Chief Enterprise Architect" title cluster now includes Nordea, BNC, AXA XL, GSK (carry), AstraZeneca (carry) — five chief/VP-level titles in this cycle's sample. `mod-604-stakeholder-coalition`'s executive-influence framing continues to land at this title cluster; no refresh needed.

**Title-cluster observation**: "Governance-in-title" theme repeats — Vuori "Principal AI Architect & Governance" joins Sarepta "Director, AI Architecture & Governance" (prior cycle). Two postings now explicitly tag governance in the title. Still too thin to require content refresh.

## Group 5 — Investment, FinOps & vendor strategy

Covered.

| Requirement | Freq (Δ) | Primary coverage |
|---|---|---|
| Vendor / partner-tool strategy (Bedrock, Azure AI Foundry, Vertex, SageMaker, Anthropic, OpenAI, Google Gemini) | 32% ▲ | [project-02-technology-roadmap](projects/project-02-technology-roadmap/README.md) (technology radar / build-vs-buy) |
| FinOps for AI / cost-aware architecture | 20% ▲ | [project-01-enterprise-platform](projects/project-01-enterprise-platform/README.md) (D6 FinOps & TCO model) |
| Multi-year capital planning | (implicit in 52% roadmap citations) | [mod-603-multi-year-investment](lessons/mod-603-multi-year-investment/) |

**Note on vendor strategy climb (24% → 32%)**: Crosses the 30% threshold modestly. BMO (AWS/Azure/MS365), Raymond James (AWS SageMaker + Bedrock + multi-platform), S&P Global (AWS/Azure/GCP), Vuori (Azure/AWS/GCP), Comcast (build/buy/partner on models + cloud + orchestration), Nordea (Azure/AWS), BNC (AWS/Azure), Avalara (multi-model). Fully covered by project-02 technology radar / build-vs-buy.

## Group 6 — Modernization, M&A and thought leadership

Each is covered by a dedicated project, even though the frequency is low — these are the kind of requirements that show up in only ~1 in 25 postings but are characteristic of the role when they do.

| Requirement | Freq (Δ) | Primary coverage |
|---|---|---|
| Brownfield modernization / strangler-fig migration | (implicit in roadmap + ref-arch asks) | [mod-605-tech-debt-modernization](lessons/mod-605-tech-debt-modernization/); [project-01-enterprise-platform](projects/project-01-enterprise-platform/README.md) (§6 migration of 600+ models off 23 stacks) |
| M&A technical due diligence | 0% | [project-04-ma-integration](projects/project-04-ma-integration/README.md) |
| Thought leadership / conference / whitepaper / patents | 0% | [project-05-thought-leadership](projects/project-05-thought-leadership/README.md) |
| Standards-body / foundation engagement (CNCF, LF AI, MLCommons) | 0% (this window) | [mod-602-industry-standards](lessons/mod-602-industry-standards/) |

**Note**: Zero-frequency ≠ removal candidate. These are role-characteristic requirements that surface when they surface (M&A due diligence when the employer is mid-transaction; thought leadership when the employer wants a public-face architect). Removals require a separate proposal per the packet rules.

## Group 7 — First-time low-frequency and downgraded signals (watch)

Below the 30% not-covered threshold. Retained here as a running record.

| Requirement | Freq (Δ) | Primary coverage / rationale |
|---|---|---|
| **Model Context Protocol (MCP) explicit** | **20% ▲** | **Confirms the 15% principal-altitude bullet trigger for a SECOND consecutive cycle.** 5 postings: GE Vernova (MCP Servers + Registries), DIRECTV (MCP + A2A), Raymond James (MCP-based tooling preferred), ManTech (MCP Gateway Registry — new), Execo (MCP servers for internal systems — new). Trigger action: bullet refinement inside [project-01-enterprise-platform](projects/project-01-enterprise-platform/README.md) §4 adding MCP alongside existing gateway/orchestration bullets, routed to the subsequent lesson-authoring run. MCP implementation depth stays at `ai-infra-agentic-systems-architect-learning` (level 48). The 30% delta gate for module/exercise/project is NOT met. |
| AI security / threat modeling for AI/ML | 16% ▲ | Execo "prompt injection, data exfiltration, least-privilege tools, sandboxed code execution", S&P Global "security", Comcast "security, privacy, safety", Vuori "security, risk management". Owned at `ai-infra-security-learning` (level 35). |
| Edge AI / physical AI | 8% ▲ | Caterpillar "Physical AI / autonomous systems"; HARMAN implicit. Covered via [project-02-technology-roadmap](projects/project-02-technology-roadmap/README.md). |
| EU AI Act (standalone, not embedded) | 4% ▲ | First-ever explicit standalone citation this cycle — Vuori "EU AI Act" in requirements. Covered via [project-01-enterprise-platform](projects/project-01-enterprise-platform/README.md) §5 (EU AI Act embedded). Watch for climb. |
| NIST SP 800-171 / CMMC (defense sector) | 4% ▼ | Carry-forward churn — Centific and CACI USSS both aged out; only ManTech remains with explicit defense context. No true market decline. Covered via [project-01-enterprise-platform](projects/project-01-enterprise-platform/README.md) regulated scenario. |
| Agent-to-agent (A2A) orchestration (explicit) | 4% ▼ | Carry-forward churn — Scotiabank aged out; DIRECTV only. Owned deep at `ai-infra-agentic-systems-architect-learning` (level 48). |
| NIST AI RMF (explicit) | 0% ▼ | **DOWNGRADED TO 0%** per 2026-10 watchlist pre-commitment. Wells Fargo r-555203 remains non-direct-verifiable across three consecutive cycles. Moved to `stale_context_only`. Watchlist retained at low priority. |
| ISO/IEC 42001 (explicit) | 0% ▼ | **DOWNGRADED TO 0%**. Same story. |
| OWASP LLM Top 10 (explicit) | 0% ▼ | **DOWNGRADED TO 0%**. Same story. Owned at `ai-infra-security-learning` (level 35) regardless. |
| Sovereign cloud (standalone) | 0% ▼ | Bull/Atos p34 (sole prior-cycle citation) aged out. No net-new sovereign-cloud standalone citations. Embedded in [project-01-enterprise-platform](projects/project-01-enterprise-platform/README.md)'s regulated-multinational scenario. |

## Requirements covered at lower-level roles (linked, not duplicated)

The principal architect needs to be conversant — not hands-on — with these. Coverage stays at the lowest level per the ownership rule.

| Requirement | Owning role | Why not principal-architect-owned |
|---|---|---|
| AI/ML security threat modeling (model extraction, prompt injection, supply chain, OWASP LLM Top 10) | `ai-infra-security-learning` (level 35) | Principal architects set the standard via [project-03-governance-framework](projects/project-03-governance-framework/README.md); deep technical content owned at security level |
| Agentic frameworks hands-on (LangGraph, AutoGen, CrewAI, Google ADK, **MCP server/registry implementation**) | `ai-infra-agentic-systems-architect-learning` (level 48); `ai-infra-senior-agentic-ai-engineer-learning` (level 40) | Principal architects make platform-level choices and set MCP adoption policy; the implementation patterns are taught one level down |
| MLOps / LLMOps pipeline implementation (now 36% principal frequency) | `ai-infra-mlops-learning` (level 30) | Principal architects set governance (project-01 D5 + MRM control catalogue); pipeline construction is MLOps-owned |
| GPU capacity planning / scheduler tuning (Caterpillar GPU clusters, NVLink, InfiniBand) | `ai-infra-performance-learning` (level 35) | Principal architects reference the FinOps and capacity plan; engineering depth is owned elsewhere |
| Feature store / vector DB / lakehouse implementation | `ai-infra-ml-platform-learning` (level 30) | Principal architects evaluate; implementation is platform-engineer territory |
| 10+ years architecture experience (general gating criterion) | N/A (admissions criterion) | Already enforced as a prerequisite in the README |

## Continuity-bias verdict

- Zero requirements clear the gate of `(freq ≥ 30%) AND (≥ 3 distinct postings) AND (not covered anywhere in the curriculum)`.
- The 30%+ requirements — ref-architecture ownership (100%), AI governance framework (88%), regulated-industry compliance (68%), agentic AI (68%), executive influence (64%), gen-AI/LLM platform (72%), multi-year roadmap (52%), responsible AI (52%), MLOps/LLMOps (36%), TOGAF (32%), multi-cloud (32%), vendor strategy (32%) — are each explicitly covered by existing modules, projects, or lower-level roles per the ownership rule.
- The **MCP climb (16% → 20%)** confirms the watchlist bullet trigger for a *second consecutive cycle* and the trajectory is now unambiguous. It remains a *watchlist bullet trigger*, not a *delta gate*. The 2026-09 cycle's pre-committed remediation path (bullet refinement inside project-01 §4 to be executed by a subsequent lesson-authoring run) remains the correct action. MCP is a protocol owned deep at level 48; principal-architect altitude framing is adoption policy and reference-architecture integration, not framework implementation. **Do not propose a new module, exercise, or project.**
- Agentic AI (60% → 68%) continues toward the 70% module-opening threshold but does not cross. Watch 2027-02 for cross-over.
- MLOps/LLMOps (16% → 36%) crosses the 30% threshold this cycle but is owned at level 30 per the ownership rule; principal-altitude framing already in project-01 D5.
- NIST AI RMF / ISO/IEC 42001 / OWASP LLM Top 10 / sovereign cloud (all now at 0%): downgraded per 2026-10 pre-commitment. No action.
- First-ever explicit EU AI Act standalone citation (4%, Vuori) — covered; watch for climb.
- Proposed additions in `.aicg/curriculum-plan-delta.json`: **none** (empty `modules`, `exercises`, and `projects` arrays).

## Cycle-over-cycle diff (2026-10 → 2026-12)

**Climbers**:

- **MLOps / LLMOps governance at platform level: 16% → 36%** (+20pp). Sharp climb — real signal driven by named platform-level MLOps/LLMOps in GE Vernova, Raymond James, BMO, BNC, Caterpillar, Nordea, S&P Global, NVIDIA. Owned at level 30; principal framing in project-01 D5.
- **Generative AI / LLM platform architecture: 60% → 72%** (+12pp). Companion to agentic. Covered.
- **Agentic AI architecture: 60% → 68%** (+8pp). Continued climb. Still below 70% threshold.
- **AI governance framework: 80% → 88%** (+8pp). Sustained. Fully covered by project-03.
- **Vendor / partner-tool strategy: 24% → 32%** (+8pp). Crosses 30% modestly. Covered.
- **ARB / design-authority governance: 20% → 28%** (+8pp). Near 30%. Covered.
- **AI security / threat modeling: 8% → 16%** (+8pp). Owned at security level 35.
- **Multi-year AI/architecture roadmap: 48% → 52%** (+4pp). Covered.
- **Responsible AI / ethical AI: 48% → 52%** (+4pp). Covered.
- **Regulated-industry compliance: 64% → 68%** (+4pp). Covered.
- **Enterprise AI reference architecture ownership: 96% → 100%** (+4pp). Sample-filter artifact.
- **Model Context Protocol (MCP) explicit: 16% → 20%** (+4pp). Confirms watchlist bullet trigger for second consecutive cycle. Not a delta item.
- **FinOps for AI: 16% → 20%** (+4pp). Covered.
- **Model risk management: 16% → 20%** (+4pp). Covered.
- **EU AI Act (standalone): 0% → 4%** (+4pp). First-ever explicit standalone citation. Covered.
- **Edge AI / physical AI: 4% → 8%** (+4pp). Covered.

**Decliners**:

- **NIST AI RMF (explicit): 4% → 0%** (-4pp). Downgraded per 2026-10 watchlist pre-commitment (Wells Fargo r-555203 confirmed stale across three consecutive cycles).
- **ISO/IEC 42001 (explicit): 4% → 0%** (-4pp). Same.
- **OWASP LLM Top 10 (explicit): 4% → 0%** (-4pp). Same.
- **Sovereign cloud (standalone): 4% → 0%** (-4pp). Bull/Atos p34 aged out of window.
- **NIST SP 800-171 / CMMC: 8% → 4%** (-4pp). Carry-forward churn (Centific + CACI USSS aged out; ManTech-only).
- **Agent-to-agent (A2A) orchestration explicit: 8% → 4%** (-4pp). Carry-forward churn (Scotiabank aged out; DIRECTV-only).

**Flat (±2pp)**:

- Executive influence (64% → 64%), TOGAF (32% → 32%), multi-cloud (32% → 32%), reusable patterns (28% → 28%).

**Closed / aged-out prior-cycle postings** (retained for context in `.aicg/job-requirements.json` under `postings_closed_since_prior_cycle`):

- Prior carry-forwards aged out of window or verified closed this cycle: p01 Molina Governance/Finance Ops (indexed-but-not-corroborated; Molina enterprise AI hiring is active via new p76), p05 Scotiabank (not re-corroborated), p24 Truist (263 days old), p33 TIAA (Dice 410 Gone), p34 Bull/Atos (112 days old — sovereign cloud exits standalone list), p38 Wells Fargo r-560817 (139 days old), p41 Sierra Nevada (151 days), p42 CACI USSS (103 days), p48 CVS/Aetna (101 days), p49 Priceline (133 days), p54 Ford Credit (unverified), p55 Lenovo (135 days), p58 Elevance EA Executive (deadline past), p60 First Citizens (104 days), p61 Huntington (unverified), p62 Centific (unverified — NIST SP 800-171 drops to ManTech-only).
- Already-closed prior-cycle context-only postings (unchanged): p03 Cisco, p06 UHG Optum, p07 Celonis, p08 Costco, p09 Cognizant Bangalore, p10 Slalom, p12 Citi, p13 Fidelity SVP, p14 BECU, p15 3Cloud, p18 Sentara, p19 NTT, p21 AIG, p22 CDW, p23 Wells Fargo Reconciliation, p25 Thoughtworks, p26 Wells Fargo r-555203 (now moved to `stale_context_only`), p27 Vanguard, p28 BlackRock, p29 IQVIA, p30 Elevance Distinguished Engineer, p31 SAP Tokyo, p32 Deloitte, p35 Humana, p36 US Bank Chief Architect, p40 Baldwin, p43 Cigna, p44 Empower, p45 Clinisys, p46 Celanese, p47 Acosta.

**Access-blocked without corroboration** (excluded from frequency counts): p11 Caylent, p17 Vonage, p20 Salesforce — all three retained in `access_blocked_unresolved` for a third consecutive cycle.

**Stale-context-only (downgraded this cycle)**: p26 Wells Fargo r-555203 (three consecutive non-verifiable cycles — pre-committed downgrade).

## Watchlist for the 2027-02 cycle

1. **Model Context Protocol (MCP) explicit at platform level** — climb trajectory now unambiguous (0% → 16% → 20% over three cycles). Watchlist bullet trigger confirmed for second consecutive cycle. **Trigger action already fired** (bullet refinement inside `project-01-enterprise-platform` §4 routed to subsequent lesson-authoring run, per 2026-10 cycle). If MCP reaches ≥30% in 2027-02 AND principal-altitude postings start naming MCP registry governance, MCP server auth patterns, or MCP policy enforcement at fleet scale that is NOT yet covered at level 48, propose an *exercise* inside `mod-601-org-wide-architecture` on MCP adoption policy. Do NOT open a new module.
2. **Agentic AI architecture** — climbed 60% → 68% this cycle, continued climb. Watchlist retained at the same threshold: **70% frequency AND re-validated gap at levels 40/48 are both required before opening `mod-606-agentic-platform-architecture`**. Neither condition is met this cycle, but crossing is now plausible for 2027-02. Note that 6 of 25 in-scope titles now include "Agentic" explicitly — a title-cluster shift worth tracking.
3. **MLOps/LLMOps governance at platform level** — crossed 30% threshold this cycle (36%, +20pp). Owned at level 30 per the ownership rule; principal-altitude framing already in project-01 D5. Watch whether a *principal-specific* LLMOps capability (e.g., multi-platform LLM gateway orchestration, LLM evaluation catalogue at fleet scale, LLM agent observability at principal-altitude) emerges in ≥30% of postings and is NOT covered at level 30 or project-01. If so, propose an exercise. If not, no action.
4. **AI governance framework (88%, +8pp this cycle)** — strongest sustained climber. Watch for a specific governance capability (EU AI Act Annex III mapping explicit, agentic AI governance primitives, AI incident response playbook, AI MRM control catalogue reference implementation) emerging in ≥30% of postings and NOT already in project-03. If so, propose an exercise.
5. **Agent-to-agent (A2A) orchestration explicit** — dropped 8% → 4% (carry-forward churn; DIRECTV only). Multi-agent/agent orchestration (implicit A2A) remains ubiquitous. Keep watch — if A2A climbs AND the signal is specifically about cross-agent handoff protocols (not just multi-agent orchestration), consider bullet refinement inside project-01 §4.
6. **EU AI Act (standalone)** — first-ever explicit standalone citation this cycle (Vuori). If climbs to ≥15% next cycle, consider bullet refinement inside project-01 §5 adding EU AI Act Annex III mapping as a named sub-question. Not module-worthy.
7. **NIST AI RMF + ISO/IEC 42001 + OWASP LLM Top 10 explicit citations** — all downgraded to 0% this cycle (Wells Fargo r-555203 confirmed stale across three consecutive cycles). Next cycle: if any resurfaces in ≥15% principal-altitude postings via other employers, re-open watchlist. Current status: effectively dormant.
8. **NIST SP 800-171 / CMMC** — dropped 8% → 4% via carry-forward churn, not market signal decline (Centific + CACI aged out; ManTech-only). Watch for defense-sector rebound. If ≥15% principal-altitude via multiple employers, extend `project-01-enterprise-platform`'s regulated multinational scenario with a defense/CMMC sub-question. Do NOT open a new module.
9. **Governance-in-title cluster** — now two postings: Vuori "Principal AI Architect & Governance" (new this cycle) + Sarepta "Director, AI Architecture & Governance" (carry). Joins the Chief AI Architect / Chief Enterprise Architect title cluster. Mild framing shift; `mod-604-stakeholder-coalition` executive-influence framing continues to land at this title cluster; no refresh needed yet.
10. **Pharma/life-sciences cluster (AstraZeneca refresh, GSK, Sarepta)** — three carry-forwards but no distinct GxP / clinical-trial AI / drug-discovery AI requirement cluster emerges. If a pharma-specific capability (e.g., GAMP 5 for AI/ML, GLP-compliant model training, clinical trial AI governance) appears in ≥15% of in-scope postings, propose an exercise inside project-01 regulated multinational scenario adding a life-sciences sub-question.
11. **First-ever APAC in-scope posting in two cycles** (Execo, India). Watch whether APAC in-scope representation grows; currently US-dominated at 72%.
12. **Verification debt cleared** — Wells Fargo r-555203 downgraded to context-only after three consecutive non-verifiable cycles. No remaining long-term stale citations driving watchlist frequency. Clean slate for 2027-02 cycle.
13. **Cross-cycle meta** — fifth consecutive hold-steady cycle. The curriculum structure (5 modules + 5 projects) has now held for four consecutive cycles. The bullet-refinement path (project-01 §4 MCP update) remains the only outstanding content action from the watchlist system. Consider whether the lesson-authoring run has fired yet; if not, promote as a priority action for the 2027-02 cycle.
