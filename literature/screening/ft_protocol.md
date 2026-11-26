# Screening protocol: full-text stage
Version 1.0-FT, derived on 26 Nov 2026 from title/abstract protocol v1.0 (confirmed by Frank (Lenny) Pam on 26 Nov 2026 via the 'go light' prompt). Written before any full text was read. Eligibility criteria are unchanged; only the full-text-only rules below are added. Source: Frank's thesis brief of 26 Nov 2026 (section 4, eligibility) and `docs/decisions.md` (2026-11-26).

Review (integrative review with a scoping purpose): "Geopolitics of digital infrastructure and LLM multi-agent systems".
Question: What does recent research say about power, dependency and governance in digital, AI and semiconductor infrastructure, about how LLM multi-agent systems are orchestrated, and about LLM agents applied to geopolitical, policy or supply-chain questions – and where do these literatures not yet meet?

## Eligibility
A record is eligible if it meets ONE of the three topic strands below, plus the year, type and language rules.

- Strand (a) – infrastructure geopolitics and governance: the record analyses power, dependency, leverage or governance in digital, AI or semiconductor infrastructure. Examples: semiconductor supply chains and chokepoints, export controls on chips or chipmaking equipment, Chips Acts and industrial policy, weaponised interdependence in digital networks, cloud and compute concentration, public AI infrastructure (supercomputers, AI factories, public compute), data centres and their political economy, digital or technological sovereignty, strategic autonomy, resilience or security of digital infrastructure, law and regulation as leverage (export-control law, AI Act, procurement, competition law applied to infrastructure).
- Strand (b) – LLM multi-agent orchestration: the record studies how multiple LLM-based agents are orchestrated or coordinated. Examples: orchestration architectures (supervisor/hierarchical, pipeline, group chat, debate, planner–executor), communication and hand-off protocols, coordination or failure analysis of multi-agent systems, evaluation or benchmarks of multi-agent coordination, comparisons of single-agent vs multi-agent designs.
- Strand (c) – LLM agents applied to geopolitics, policy or supply chains: the record uses LLMs or LLM agents (single or multiple) to simulate, analyse or support work on international relations, diplomacy, wargaming or crisis simulation, foreign policy, forecasting of geopolitical events, policy or legal document analysis, regulatory or export-control compliance, trade, or supply-chain risk mapping.
- Years: strand (a) – published 2019 to 2026. Strands (b) and (c) – published 2024 to 2026. Use the publication year, or the first preprint version year.
- Publication types: peer-reviewed journal and conference papers, academic books and book chapters, and preprints (arXiv, SSRN and similar). Surveys, reviews and conceptual or position papers count.
- Language: English.
- Full-text-only rules (applied now):
  - Substance: the strand must be a main subject of the report (stated aim, a dedicated section, or the core of the analysis), not a passing mention in the introduction or outlook.
  - Strand (b): the report must analyse, design-and-evaluate, or systematically review the orchestration or coordination between LLM agents (architectures, protocols, hand-offs, failures, benchmarks of collaboration). A single-agent system, or multiple agents with no coordination analysis, fails (E5).
  - Strand (c): LLMs or LLM agents must be applied to the geopolitical, policy, legal/regulatory or supply-chain question, not only mentioned.
  - Publication type: theses and dissertations, editorials, book reviews, and think-tank/public-body reports fail E2 (grey literature or not research; kept as background when useful).
  - Peer-review status is recorded (peer-reviewed vs preprint), never a reason to exclude.
  - "Not retrieved" is not an exclusion: reports without a legal open-access full text are listed for retrieval via the UU library.

## Interpretation notes (interpret broadly at screening)
Counts for strand (a): social-science, legal, political-economy, media/STS, and computer-science work that analyses who controls infrastructure and what dependence or leverage follows; also governance of AI where infrastructure (compute, cloud, chips, data centres, platforms as infrastructure) is central.
Does not count on its own for strand (a): AI ethics or AI regulation with no infrastructure, dependency or power angle; general cybersecurity engineering; pure trade economics on non-digital goods.
Counts for strand (b): any study whose main object is the interaction, coordination, delegation or orchestration between two or more LLM-based agents.
Does not count on its own for strand (b): a single-agent system; a multi-agent paper in which agents run in parallel or are ensembled with no orchestration or coordination angle; classical (non-LLM) multi-agent systems; multi-agent reinforcement learning without LLMs.
Exception, treat as unclear: the abstract mentions "multi-agent" LLM systems but it is unclear whether coordination is studied; or an LLM application touches policy, trade or security but it is unclear whether geopolitics, policy or supply chains are the subject.

## Decisions
- "include" (code INC): the full text clearly meets one strand (a), (b) or (c), the year rule for that strand, and the type and language rules.
- "unclear" (code UNC) at full text means information is missing from the report itself (awaiting classification); it is not a holding category for hard decisions.
- "exclude": give ONE code, the first criterion that clearly fails, checked in this order:
  - E1 year: outside the year range of the strand the record would belong to (strand (a) before 2019; strands (b) and (c) before 2024).
  - E2 publication type: not a peer-reviewed paper, academic book or chapter, or preprint – for example news, blog post, vendor or product page, think-tank or public-body report (these are grey literature and are kept as background, not screened), slides, dataset card only.
  - E3 language: not in English.
  - E4 hardware engineering: pure chip-engineering or hardware-design work (circuits, lithography physics, chip architecture, device performance) with no analysis of power, dependency or governance.
  - E5 multi-agent without coordination: an LLM multi-agent paper with no orchestration or coordination angle (for example agents only sampled in parallel or ensembled), or a non-LLM multi-agent system, and no strand (a) or (c) angle.
  - E6 out of scope: none of strands (a), (b) or (c) applies.
  - E9 other reason (explain).

## Full-text reviewer
Single reviewer: Claude Opus 5.5 (main session), on text extracted with pypdf, recording for each report the decision, one exclusion code, the deciding fact and the page/section where it was found. No second reviewer and no adjudication ("go light"); Frank's verification is the only second check.

## Principles
- Sensitive: missing an eligible study is worse than an extra full-text check; when in doubt between advance and exclude for a record that plausibly meets a strand, choose "unclear".
- Decisive: most search results that fail are clearly out of scope; "unclear" only when one strand is plausibly met.
- Judge content, not language of the summary. Use the year in the record header for E1 and the publication type in the header for E2.

## Amendment log
| Date | Change | Reason | Records to re-screen |
|------|--------|--------|----------------------|
