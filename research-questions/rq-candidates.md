# Research-question candidates

_Drafted 26 Nov 2026 from `gap-analysis.md` (G1–G8). Evidence links point to `literature/papers.csv` entries (citation-checked). † = advanced at title/abstract but not yet read in full → **screen and citation-check first**. Screening is provisional until Frank verifies the included set. Balance: five hands-on RQs (A–E), one critical/conceptual RQ (F)._

---

## RQ-A (themes 3, 1, 6) – Agentic dependency mapping: automating "Big AI" technography

**RQ:** Can an LLM multi-agent pipeline reconstruct, from public documents, the infrastructure-dependence network of the AI industry (cloud, compute, chip and investment ties between AI developers and Big Tech), and which orchestration pattern gives the most accurate and maintainable map?

- **A1.** How accurately (precision/recall per relation type) do single-agent, pipeline and supervisor-worker extraction systems recover the partnerships, investments and cloud/chip supply relations that Big AI documented by hand?
- **A2.** Which failure modes (MAST categories) dominate, and does a verification agent reduce hallucinated ties?
- **A3.** What does the updated map (2024 → 2026) show about concentration, and what does automation make newly *observable*?

- **Type:** hands-on. **Gap:** G1 (+G5).
- **Evidence:** hand-built technography [vlist2024big](https://doi.org/10.1177/20539517241232630), [luitse2024platform](https://doi.org/10.14763/2024.2.1768); production-network lens [ferrari2023neural](https://doi.org/10.1177/26349825231193226); "industrial observability" [ferrari2023observe](https://doi.org/10.1177/14614448231214811); LLM-built supply-chain graphs are error-prone [heus2025exploring](https://arxiv.org/abs/2510.01115); orchestration benchmarks for document extraction [kulkarni2026benchmarking](https://arxiv.org/abs/2603.22651); failure taxonomy [cemri2025multi](https://arxiv.org/abs/2503.13657).
- **AI component:** build and evaluate LLM multi-agent information-extraction and knowledge-graph pipelines (agents for retrieval, extraction, entity resolution, verification); compare orchestration patterns against an annotated gold standard. Standard AI method: IE/KG construction with controlled evaluation.
- **Method:** (1) build a gold standard by hand-annotating ~300–500 relations from a fixed document set (cloud product pages, investor and partnership press releases, SEC/annual filings, the Big AI appendix as reference); (2) implement 3–4 orchestration patterns with the same tools and models; (3) evaluate per relation type, cost and failure modes; (4) run the best pipeline on 2026 documents and analyse the network (centrality, concentration).
- **Data:** **Public** (filings, press releases, product documentation, Big AI's published data); **Simulated** (pipeline runs); **Expert** (TS&T colleagues validate a sample of extracted ties).
- **Feasibility (8 months): high.** M1–2 corpus + gold standard; M3–4 pipelines; M5 evaluation; M6 2026 map; M7–8 writing. Risks: annotation effort (mitigate: limit to 3 firms × 4 relation types); API cost (mitigate: open-weight model for most runs); moving target (freeze corpus date).
- **Fit with Fabian:** extends his own Big AI and neural-production-network work with an AI method; a direct contribution to the SIG question "who controls chokepoints".
- **Why Accenture TS&T:** vendor and supply-chain dependency intelligence for clients' AI strategies ("which of our AI stack depends on whom"), as a reusable tool.
- **Ethics and FAIR:** public data only; risk of publishing wrong claims about firms → human verification of every published tie; release code, gold standard and the map under an open licence.

---

## RQ-B (themes 1, 2, 5, 6, 7) – Simulating semiconductor statecraft with LLM agents, validated by retrodiction

**RQ:** To what extent can a multi-agent LLM simulation of a real semiconductor export-control episode reproduce the moves and counter-moves that actually followed, and how do orchestration and adjudication design affect that fidelity?

- **B1.** Given only information available before the US October 2022 controls (and, separately, the 2023 Dutch lithography controls), do agents playing the US, the Netherlands/ASML, China, Taiwan/TSMC and the EU generate the documented responses (e.g. alignment of allies, Chinese counter-controls on critical materials, indigenous substitution)?
- **B2.** How do orchestration choices (free group chat vs. turn-based with a separate adjudicator agent vs. a rule-based adjudicator) and model choice change outcomes and their variance?
- **B3.** Which of the IR mechanisms described in the literature (chokepoint activation → adaptation → counter-chokepoint) appear, and which are missing?

- **Type:** hands-on. **Gaps:** G2 + G3.
- **Evidence:** chokepoint–counter-move dynamics [shen2026weaponized](https://doi.org/10.62327/rj3nfd17t4), [jin2026u](https://arxiv.org/abs/2606.15999); East Asian responses [aoyama2024geopolitics](https://doi.org/10.1515/zfw-2024-0046); LLM wargames and escalation [rivera2024escalation](https://arxiv.org/abs/2401.03408), [hogan2024open](https://arxiv.org/abs/2404.11446), [elbaum2025managing](https://arxiv.org/abs/2508.01056); validation gap [matlin2025shall](https://arxiv.org/abs/2509.17192), [riedl2026position](https://arxiv.org/abs/2609.16189); only semiconductor agent model is firm-level [luo2026topology](https://arxiv.org/abs/2604.11041); weaponised interdependence (Farrell & Newman 2019, background); † R00022 corporate chokehold.
- **AI component:** design and run an LLM multi-agent simulation (agents with role briefs, memory, an adjudicator/world model), and evaluate it against historical ground truth with a coded event set. Counts as AI: multi-agent system design + evaluation methodology.
- **Method:** (1) code a timeline of documented moves 2022–2024 from public sources (rules, statements, trade measures) as ground truth; (2) knowledge cut-off control: agents get only pre-episode briefs, and models with training cut-offs before the episode are preferred, or the episode is checked for leakage; (3) 3 orchestration designs × 2–3 models × ~30 runs; (4) score fidelity (event matching, timing, actor), variance and failure modes; (5) qualitative reading with IR theory.
- **Data:** **Public** (export-control rules, government statements, trade data); **Simulated** (runs); **Expert** (TS&T or academic experts rate plausibility of non-matching moves).
- **Feasibility (8 months): medium.** Risks: training-data leakage (the models may "know" what happened) → mitigate with cut-off-dated models, counterfactual variants and a leakage probe; validity of LLM "states" → present as a testbed, not a predictor; API cost of many runs → open-weight models for part of the grid.
- **Fit with Fabian:** SIG themes (chokepoints, semiconductor export controls, leverage); a method to *explore* scenarios his field theorises.
- **Why Accenture TS&T:** scenario planning for clients exposed to chip and export-control shocks (manufacturing, tech, public sector).
- **Ethics and FAIR:** dual use (geopolitical simulation could be read as forecasting or advice) → clear framing as a research testbed, no real-time prediction claims; overclaiming risk → report variance and failures; release code, briefs and the coded timeline.

---

## RQ-C (themes 5, 2, 6) – Orchestration patterns for export-control analysis

**RQ:** Which LLM orchestration pattern (single agent, sequential pipeline, supervisor-worker, debate-and-verify) most reliably interprets export-control rules for semiconductor and AI items, at what cost, and with which failure modes?

- **C1.** On a benchmark of item-classification and entity-screening questions built from the EU dual-use list and US control/entity lists, how do the patterns compare on accuracy, legal-reasoning quality and cost?
- **C2.** Which MAST failure modes and hand-off failures occur in legal reasoning chains (e.g. extraterritorial rules such as the foreign direct product rules)?
- **C3.** Does a verification agent or retrieval over the legal text reduce confident wrong answers?

- **Type:** hands-on. **Gap:** G4.
- **Evidence:** export-control law complexity [voetelink2023extraterritorial](https://doi.org/10.25518/2952-7597.57), [lee2023emerging](https://doi.org/10.52783/crlsj.384); orchestration comparisons in other domains [kulkarni2026benchmarking](https://arxiv.org/abs/2603.22651), [nechepurenko2026coordination](https://arxiv.org/abs/2605.03310), [sanabria2026openai](https://doi.org/10.3389/frobt.2026.1877762); failure taxonomies [cemri2025multi](https://arxiv.org/abs/2503.13657), [shekkizhar2026agent](https://arxiv.org/abs/2610.19342); hallucination in trade documents [mingkwan2026generative](https://doi.org/10.33545/26633140.2026.v8.i5a.276); search found no LLM export-control study (round 4, Q4.4).
- **AI component:** controlled experiment comparing multi-agent orchestration patterns on a new annotated legal-reasoning benchmark; RAG and verification agents.
- **Method:** build ~200–300 questions with answers grounded in the legal text (item descriptions → control entries; company scenarios → licence requirements), annotated with legal reasoning steps; hold models, tools and prompts fixed and vary only orchestration; evaluate accuracy, calibration, cost and failure modes.
- **Data:** **Public** (EU Regulation 2021/821 annexes, US Commerce Control List and Entity List, official guidance); **Expert** (Accenture trade-compliance colleagues validate a sample of questions); **Simulated** (runs).
- **Feasibility (8 months): high.** Risks: benchmark annotation needs legal expertise → keep scope to semiconductor/AI items, get expert spot checks; rules change → freeze legal texts at a date.
- **Fit with Fabian:** SIG theme "can law reshape power in digital infrastructure"; makes the legal leverage of export controls computationally testable. Weaker on his media/cultural side.
- **Why Accenture TS&T:** trade-compliance automation is a direct client need; evidence on which agent design to trust and what it costs.
- **Ethics and FAIR:** no legal advice claims; error analysis central; risk of facilitating evasion is low (public rules) but discussed; release benchmark and code.

---

## RQ-D (themes 3, 4, 5) – Who supplies Europe's public AI infrastructure? An NLP audit of procurement and AI-factory documents

**RQ:** What do public procurement records and EU public-compute programme documents reveal about who supplies Europe's public AI infrastructure, and to what extent do the conditions proposed for public-interest computing appear in them?

- **D1.** Can an LLM extraction pipeline identify suppliers, products (cloud, AI services, hardware), contract values and terms in procurement notices (EU TED, Dutch TenderNed) with measured accuracy?
- **D2.** How concentrated are suppliers by country of origin and firm, and how much stays hidden (e.g. direct awards, framework contracts)?
- **D3.** Which public-value conditions (openness, data location, exit options, access for research) appear in calls and contracts for AI factories and public supercomputing?

- **Type:** hands-on (NLP on policy documents). **Gaps:** G7 + G1.
- **Evidence:** procurement opacity [kamphorst2026opaque](https://doi.org/10.1016/j.jrt.2026.100178); states as buyers and producers [ferrari2023state](https://doi.org/10.1177/10245294231218335); public share of AI compute falling [pilz2025trends](https://arxiv.org/abs/2504.16026); EU cloud sovereignty policy [blancato2023cloud](https://doi.org/10.1002/poi3.358); Chips Act promise vs delivery [wuttke2026eu](https://doi.org/10.34669/wi.wjds/6.3.5); *Conditional Computing* (FEPS 2024, background); † R00082 supercomputers and the public interest.
- **AI component:** an LLM-based information-extraction and classification pipeline with an annotated evaluation set (precision/recall), plus a coding scheme for conditions applied by LLM with human validation.
- **Method:** corpus of procurement notices for cloud/AI/HPC categories (2019–2026) plus EuroHPC/AI-factory calls and agreements; annotate a stratified sample; compare extraction set-ups (single prompt vs agent pipeline with verification); descriptive and network analysis of suppliers; qualitative-quantitative content analysis of conditions.
- **Data:** **Public** (TED, TenderNed, EuroHPC documents); **Expert** (interviews with public procurement or TS&T public-sector staff, optional).
- **Feasibility (8 months): high.** Risks: notices are inconsistent and in many languages → start with Dutch + English, use LLM translation and normalisation; missing contract details → report what is unknowable (itself a finding).
- **Fit with Fabian:** the strongest fit with the *Conditional Computing* Veni and the Opaque procurement paper; directly feeds public-AI-infrastructure governance.
- **Why Accenture TS&T:** public-sector clients on sovereign cloud and AI procurement strategy; market intelligence.
- **Ethics and FAIR:** public records; named firms → careful wording, verification; release the cleaned dataset and code (FAIR), which is itself a transparency contribution.

---

## RQ-E (themes 3, 4, 6) – Conditional computing for agents: the compute footprint and provider dependence of orchestration choices

**RQ:** How do multi-agent orchestration choices change the compute footprint and the infrastructure dependence of an agentic AI system, and can a set-up on European or open-weight infrastructure match a hyperscaler-dependent one on task quality?

- **E1.** For a fixed policy-analysis task, how do orchestration patterns differ in tokens, latency, energy estimate and number of external providers and jurisdictions involved?
- **E2.** What quality is lost or gained when the same system runs on open-weight models on European infrastructure (e.g. SURF/EuroHPC) instead of hyperscaler APIs?
- **E3.** What "conditions" (in the sense of conditional computing) could public funders attach to agentic workloads, based on these trade-offs?

- **Type:** hands-on (with a policy implication). **Gap:** G5 (+G7).
- **Evidence:** compute as cost in MAS [chen2025kairos](https://arxiv.org/abs/2508.06948), [qiu2026maservebench](https://arxiv.org/abs/2610.40293), [luo2026hive](https://arxiv.org/abs/2604.17353), [chen2026collator](https://arxiv.org/abs/2605.14483); compute as power [vlist2024big](https://doi.org/10.1177/20539517241232630), [sastry2024computing](https://arxiv.org/abs/2402.08797), [lehdonvirta2024compute](https://doi.org/10.1609/aies.v7i1.31683); sovereign model training feasibility [malagon2025feasibility](https://arxiv.org/abs/2510.19801); AI infrastructure sovereignty [cruzes2026ai](https://arxiv.org/abs/2602.10900).
- **AI component:** controlled experiment with multi-agent systems across orchestration patterns and deployment stacks; measurement of compute and dependency metrics alongside task metrics.
- **Method:** pick one realistic task (e.g. RQ-C's export-control questions or RQ-D's extraction); 3 orchestration patterns × 2 stacks (hyperscaler API vs open-weight on European HPC/cloud); log tokens, time and energy estimates, and map every external dependency (model provider, cloud region, chip vendor); analyse Pareto fronts.
- **Data:** **Simulated** (runs); **Public** (provider documentation for the dependency map).
- **Feasibility (8 months): medium–high.** Risks: access to European GPU compute (mitigate: apply early for SURF/EuroHPC access via UU, or use a smaller model on university hardware); energy measurement is approximate (report as estimate).
- **Fit with Fabian:** applies *Conditional Computing* to agentic AI, a new object for his Veni; links to Big AI dependence.
- **Why Accenture TS&T:** clients ask whether "sovereign AI" set-ups are viable; this gives cost/quality/dependence evidence per architecture.
- **Ethics and FAIR:** low risk; open code and logs; careful not to overgeneralise from one task.

---

## RQ-F (themes 4, 6, 1) – Does agentic AI unsettle digital sovereignty? (critical/conceptual)

**RQ:** How do LLM multi-agent systems, whose orchestration, models and tools run across providers and jurisdictions, challenge the concepts of digital sovereignty and strategic autonomy, and what vocabulary would better capture the dependencies they create?

- **F1.** Where in a multi-agent stack (models, orchestration framework, tool protocols, hosting, payment/identity infrastructure) do dependence and control sit, and who holds them?
- **F2.** How do EU instruments (AI Act GPAI obligations, data/cloud rules) address – or miss – agents acting across borders and on behalf of different principals?
- **F3.** Do practitioners (Accenture TS&T, client organisations) frame agentic dependence in terms of sovereignty, resilience, security, or something else?

- **Type:** critical/conceptual (with qualitative empirics). **Gap:** G6.
- **Evidence:** sovereignty concepts [pohle2020digital](https://doi.org/10.14763/2020.4.1532), [fratini2024digital](https://doi.org/10.1007/s44206-024-00146-7), [roberts2024digital](https://doi.org/10.1007/s10676-024-09810-5), [lange2023rethinking](https://doi.org/10.1111/gec3.12728), [cruzes2026ai](https://arxiv.org/abs/2602.10900); agents across boundaries and agent infrastructure [shekkizhar2026agent](https://arxiv.org/abs/2610.19342), [ko2025seven](https://arxiv.org/abs/2505.23847), [chan2025infrastructure](https://arxiv.org/abs/2501.10114); state roles and dependence [ferrari2023state](https://doi.org/10.1177/10245294231218335); governance as institutional reordering (Kuai & Ferrari 2026, background seed); † R00018 weaponised interdependence at the cognitive layer.
- **Relation to AI (for the programme):** the object of analysis is an AI architecture. The thesis would (1) technically decompose real multi-agent stacks (e.g. open-source orchestration frameworks and agent protocols) into layers and dependencies, which needs AI-systems knowledge; (2) argue how architectural choices in AI (orchestration, tool protocols, model routing) create or reduce dependence; and (3) give AI developers and policymakers design implications. The theoretical contribution concerns how AI systems are conceptualised in governance, which falls within "placing AI in its interdisciplinary field".
- **Method:** conceptual analysis + architecture case studies (2–3 agent frameworks/protocols) + document analysis of EU instruments + 8–12 semi-structured expert interviews (Accenture TS&T and clients); thematic analysis.
- **Data:** **Public** (framework documentation, legal texts); **Expert** (interviews).
- **Feasibility (8 months): high.** Risks: programme acceptance of a conceptual thesis → strengthen the technical decomposition part; interview access → Accenture network.
- **Fit with Fabian:** core SIG question on whether sovereignty/autonomy still explain what is happening or need new vocabulary; very close to his media/STS approach.
- **Why Accenture TS&T:** helps clients frame "sovereign AI" and agent-platform choices strategically.
- **Ethics and FAIR:** interviews need informed consent, anonymisation and the Ethics Quickscan; no confidential client information in the thesis; publish the interview guide and coding scheme.

---

## Not developed as a separate RQ

- **G8 (forecasting technology-statecraft events)** could be added to RQ-B as a fourth sub-question (prospective forecasting of new export-control events), or to RQ-E as the test task.
