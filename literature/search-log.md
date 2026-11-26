# Literature search log

One entry per search round. PRISMA 2020 counts come from `sr-screener`.

**Review form:** integrative review (ARS `deep-research`, `lit-review` mode) with a scoping purpose. Eligibility: `literature/screening/screening_protocol.md` (v1.0, 26 Nov 2026). Year rule: themes 1–5 → 2019–2026; themes 6–7 → 2024–2026.

<!-- Copy this template for each round:

## Round N – YYYY-MM-DD

- **Question / focus:**
- **Sources searched:** (and which ones could actually be reached)
- **Search string:**
- **Date range / filters:**

| PRISMA step | Count |
|---|---|
| Records identified | |
| Duplicates removed | |
| Records screened (title/abstract) | |
| Records excluded (title/abstract) | |
| Reports sought for retrieval | |
| Reports not retrieved | |
| Reports assessed (full text) | |
| Reports excluded (full text, with reasons) | |
| Studies included | |

- **Full-text exclusion reasons:**
- **Notes:**
-->

**Sources reached in this run:** OpenAlex API (relevance search, works index incl. journals, books, arXiv/SSRN), arXiv API (rounds 3–4), Crossref API (abstracts missing in OpenAlex for 14 records; DOI checks), web search in extended mode (4 queries). **Not reachable / not used:** Semantic Scholar API (HTTP 429 rate limit); Google Scholar was not scraped (only the separate Chrome check in step 5b); Scopus/Web of Science not available. Counts are records kept from each engine, not database hit totals.

**Fixed retrieval rule (set before any record was read):** top 10 OpenAlex results per query by relevance, year filter in the engine (rounds 1–2: from 2019-01-01; rounds 3–4: from 2024-01-01), types article/book/book-chapter/preprint/review; top 8 arXiv results per query in the year range (out of the first 30 by relevance). Raw JSON per query: `literature/screening/inputs/raw/`.

## Round 1 – 2026-11-26 – Geopolitics of semiconductors and chokepoints (themes 1, 2, 5)

- **Date range / filters:** from 2019-01-01 to 2026-12-31

| ID | Source | Search string | Engine total | Kept |
|---|---|---|---|---|
| Q1.1 | OpenAlex | `semiconductor export controls China geopolitics` | 2221 | 10 |
| Q1.2 | OpenAlex | `weaponized interdependence digital technology chokepoints` | 516 | 10 |
| Q1.3 | OpenAlex | `semiconductor supply chain geopolitics ASML TSMC` | 168 | 10 |
| Q1.4 | OpenAlex | `CHIPS Act European Chips Act semiconductor industrial policy` | 4452 | 10 |
| Q1.5 | OpenAlex | `extraterritorial export control law technology US China tech war` | 778 | 10 |
| Q1.6 | OpenAlex | `semiconductor global value chain power dependence` | 16072 | 10 |

- Records kept: **60**

## Round 2 – 2026-11-26 – Compute and cloud governance, public AI infrastructure, digital sovereignty (themes 3, 4)

- **Date range / filters:** from 2019-01-01 to 2026-12-31

| ID | Source | Search string | Engine total | Kept |
|---|---|---|---|---|
| Q2.1 | OpenAlex | `cloud infrastructure dependence artificial intelligence big tech` | 12214 | 10 |
| Q2.2 | OpenAlex | `compute governance AI chips` | 9219 | 10 |
| Q2.3 | OpenAlex | `public AI infrastructure supercomputers public compute` | 4452 | 10 |
| Q2.4 | OpenAlex | `digital sovereignty European Union cloud` | 10553 | 10 |
| Q2.5 | OpenAlex | `technological sovereignty strategic autonomy digital infrastructure` | 13666 | 10 |
| Q2.6 | OpenAlex | `data centers political economy AI infrastructure` | 61809 | 10 |

- Records kept: **60**

## Round 3 – 2026-11-26 – LLM multi-agent orchestration (theme 6)

- **Date range / filters:** from 2024-01-01 to 2026-12-31

| ID | Source | Search string | Engine total | Kept |
|---|---|---|---|---|
| Q3.1 | OpenAlex | `LLM multi-agent orchestration architecture` | 20267 | 10 |
| Q3.1 | arXiv API | `abs:"multi-agent" AND abs:orchestration AND abs:LLM` | 518 | 8 |
| Q3.2 | OpenAlex | `multi-agent LLM systems failure coordination` | 14030 | 10 |
| Q3.2 | arXiv API | `abs:"multi-agent" AND abs:LLM AND abs:failure AND abs:coordination` | 133 | 8 |
| Q3.3 | OpenAlex | `benchmark evaluation multi-agent LLM collaboration` | 22853 | 10 |
| Q3.3 | arXiv API | `abs:"multi-agent" AND abs:LLM AND abs:benchmark AND abs:collaboration` | 421 | 8 |
| Q3.4 | OpenAlex | `hierarchical supervisor multi-agent large language model planning` | 34433 | 10 |
| Q3.4 | arXiv API | `abs:"multi-agent" AND abs:hierarchical AND abs:"large language model"` | 231 | 8 |
| Q3.5 | OpenAlex | `survey LLM-based multi-agent systems` | 60933 | 10 |
| Q3.5 | arXiv API | `ti:survey AND ti:"multi-agent" AND abs:LLM` | 19 | 8 |

- Records kept: **90**

## Round 4 – 2026-11-26 – Bridges: LLM agents for geopolitics, policy, supply chains; compute dependence of agentic AI (theme 7 × 1–5)

- **Date range / filters:** from 2024-01-01 to 2026-12-31

| ID | Source | Search string | Engine total | Kept |
|---|---|---|---|---|
| Q4.1 | OpenAlex | `large language model agents wargame simulation` | 291 | 10 |
| Q4.1 | arXiv API | `abs:wargame AND abs:"language model"` | 13 | 8 |
| Q4.2 | OpenAlex | `LLM agents simulation international relations diplomacy` | 194 | 10 |
| Q4.2 | arXiv API | `abs:"international relations" AND abs:"language model" AND abs:agents` | 4 | 4 |
| Q4.3 | OpenAlex | `large language models geopolitical forecasting` | 12314 | 10 |
| Q4.3 | arXiv API | `abs:geopolitical AND abs:forecasting AND abs:"language model"` | 10 | 8 |
| Q4.4 | OpenAlex | `large language model export control regulatory compliance` | 16622 | 10 |
| Q4.4 | arXiv API | `abs:"export control" AND abs:"language model"` | 4 | 4 |
| Q4.5 | OpenAlex | `large language model supply chain risk` | 120550 | 10 |
| Q4.5 | arXiv API | `abs:"supply chain" AND abs:risk AND abs:"language model" AND abs:agent` | 28 | 8 |
| Q4.6 | OpenAlex | `LLM agents public policy analysis` | 41458 | 10 |
| Q4.6 | arXiv API | `abs:"public policy" AND abs:"language model" AND abs:agents` | 11 | 8 |
| Q4.7 | OpenAlex | `agentic AI compute demand inference infrastructure` | 24966 | 10 |
| Q4.7 | arXiv API | `abs:agentic AND abs:compute AND abs:infrastructure AND abs:inference` | 58 | 8 |

- Records kept: **118**

## Round 5 – 2026-11-26 – Citation chasing from the six seed papers (OpenAlex)

- **Backward:** all references of each seed resolved in OpenAlex; kept if published 2019–2026 and the title matches a fixed topic filter (infrastructure, cloud, compute, chip, semiconductor, sovereign, geopolitics, platform, data centre, supercomputer, dependence, industrial policy, export control, AI governance, generative AI).
- **Forward:** works citing each seed (2019–2026), searched with `infrastructure OR sovereignty OR compute OR cloud OR chips OR semiconductor OR geopolitics`, top 8 by relevance.

| Seed (DOI) | References (resolved) | Backward kept | Cited by (OpenAlex) | Forward matches | Forward kept |
|---|---|---|---|---|---|
| 10.1177/20539517241232630 | 31 (31) | 8 | 377 | 301 | 8 |
| 10.1177/26349825231193226 | 45 (43) | 7 | 36 | 24 | 8 |
| 10.1177/10245294231218335 | 35 (32) | 9 | 37 | 25 | 8 |
| 10.1177/14614448231214811 | 29 (29) | 6 | 79 | 44 | 8 |
| 10.1080/1369118X.2026.2639565 | 26 (26) | 19 | 4 | 2 | 2 |
| 10.1016/j.jrt.2026.100178 | 15 (15) | 11 | 3 | 3 | 3 |

- Records kept: **97**

## Web search (extended mode) – 2026-11-26 – coverage check across rounds

| ID | Query | Scholarly records added |
|---|---|---|
| QW.1 | `journal article ASML Netherlands export controls lithography chokepoint China semiconductor 2024 2025` | 0 new (the one journal article was already in Q1.1; the rest are think-tank/commentary → background) |
| QW.2 | `"Why do multi-agent LLM systems fail" OR "multi-agent system failure taxonomy" LLM orchestration paper` | 3 (arXiv 2503.13657, 2610.19342, 2610.32060) |
| QW.3 | `LLM multi-agent simulation export controls semiconductor supply chain geopolitics agent-based model paper arXiv` | 3 (arXiv 2604.11041, 2601.14566, 2505.18597) |
| QW.4 | `compute governance paper "computing power" AI chips export controls journal 2024 2025 sovereignty Europe AI factories` | 1 (arXiv 2504.11501); the others were already found or are grey literature |

Metadata for these records comes from the arXiv API.

## Other methods – seed papers not returned by the searches – 2026-11-26

Three of Fabian Ferrari's six DOI seeds were not returned by rounds 1–5: Ferrari, van Dijck & van den Bosch (2025, *New Media & Society*), Kuai & Ferrari (2026, *ICS*) and Kamphorst et al. (2026, *JRT*). SR-Screener treats a missing seed as a search gap. They are added through the PRISMA 2020 "other methods" branch (supplied by Frank) and screened like every other record. Likely reason: their titles use "generative AI governance" and "procurement", not the infrastructure terms of rounds 1–2.

## Identification totals (before screening)

| PRISMA step | Count |
|---|---|
| Records identified via databases and search (rounds 1–5 + web search) | 432 (OpenAlex 337, arXiv 88, web search 7) |
| Records identified via other methods (seed papers) | 3 |
| Duplicates removed (SR-Screener, DOI + title) | 29 |
| Unique records to screen | **406** (23 without abstract, judged on title) |

All six seeds are among the records (R00001–R00003 other methods; R00062, R00321, R00340 from the search).


## Screening – title/abstract (all 406 records, protocol v1.0) – 2026-11-26

- Two blinded AI reviewers (Claude Sonnet 5.5, SR-Screener 1.0.0 `screening-reviewer-agent`; A = infrastructure political economy + LLM agents, B = review methodologist), 9 batches of up to 50 records; third-reviewer adjudication of the 17 advance/exclude conflicts (7 calls); required QC recheck by a senior AI reviewer of 113 exclusions (all joint exclusions in the random sample of 100 plus near-miss records; 4 calls). **29 reviewer calls** in total (18 + 7 + 4), approved by Frank above the 20-call limit after a cost check.
- **No human calibration pilot** (Frank's choice, 2 Dec deadline); the run used SR-Screener's `--pilot-override` with the reason recorded in `sr_work/pilot_override.json`.
- Agreement A vs B (advance vs exclude): n = 406, observed 0.958, kappa 0.896, PABAK 0.916 (both advance 284, both exclude 105, A-only 9, B-only 8).
- Decided by: A+B 383, adjudicator 13, QC 10 (10 joint exclusions advanced by the QC recheck).
- Logs, RIS files and methods text: `literature/screening/Screening_TA/`.

| PRISMA step (title/abstract) | Count |
|---|---|
| Records identified (databases/search 432 + other methods 3) | 435 |
| Duplicates removed | 29 |
| Records screened (title/abstract) | 406 |
| Records excluded (title/abstract) | 106 (E2: 1, E3: 7, E4: 7, E5: 4, E6: 87) |
| Reports sought for retrieval | **300** (213 include, 87 unclear) |

- All six seeds advanced (R00001 unclear via adjudication; R00002 unclear; R00003, R00062, R00321, R00340 include).
- **Counts are provisional until Frank verifies** every advanced record and a sample of exclusions.

## Screening – full text (single reviewer, "go light") – 2026-11-26

- Reviewer: one AI reviewer (Claude Opus 5.5, main session) on pypdf-extracted text, using a per-report card (type cues, strand-term density per 10k words, section headings, conclusion, limitations/future-work passages) and the introduction/conclusion of every borderline report. No second reviewer, no adjudication (Frank's "go light" choice).
- Protocol: `literature/screening/ft_protocol.md` (v1.0-FT, written before any full text was read; adds the substance, strand (b)/(c) and publication-type rules).
- Retrieval: legal open-access copies only, by (1) OpenAlex OA PDF locations and arXiv, (2) the UU DSpace repository API (Open Access or embargo-expired Taverne copies) and one UvA repository PDF. A first arXiv pass failed on a URL bug of mine (lowercase DOI → 404) and was re-run.
- Log: `literature/screening/Screening_FT/FT_single_reviewer_log.csv`. Not retrieved: `literature/screening/not-retrieved.md`.

| PRISMA step (full text) | Count |
|---|---|
| Reports sought for retrieval | 300 |
| Reports not retrieved | 103 (no OA PDF 55; publisher refused automated access 41; HTML only 4; text extraction failed 3) – listed for the UU library, **not excluded** |
| Reports assessed (full text) | 197 |
| Reports excluded (full text, with reasons) | 30 (E6 out of scope / not a main subject: 22; E5 multi-agent without coordination or single agent: 5; E2 publication type: 2; E3 language: 1) |
| Reports included | 167 |
| Duplicate reports of the same study | 2 (R00214 = R00260; R00312 = R00310) |
| Studies included (going into the citation check) | 165 |

- **Full-text exclusion reasons:** E3 R00041 (Ukrainian full text). E5 R00150, R00151, R00188, R00196, R00304. E2 R00397 (editorial), R00099 (European Commission JRC report, found at the citation check). E6 R00002 (**seed**, see decisions log), R00019, R00116, R00221, R00223, R00229, R00230, R00242, R00248, R00250, R00257, R00261, R00263, R00266, R00279, R00305, R00313, R00343, R00356, R00358, R00363, R00386. Reasons per report in the FT log.

## Citation check (academic-paper citation-check) – 2026-11-26

- Method: arXiv API (≤ 10 IDs per call) for title, authors, first-version date, comment and journal ref; Crossref for title, authors, container, dates and update/retraction relations; `https://doi.org/api/handles/<DOI>` resolution; DataCite or the DOI registration agency for DOIs that Crossref does not hold. Title similarity ≥ 0.85 and a matching year were required; any doubt was checked by hand. Raw results: `literature/citation-check/citation_check_2026-11-26.json`.
- Result: **165 PASS** (+ R00099 reclassified), 0 retracted. 6 needed a manual check (subtitles stored separately; DOIs registered at DataCite; arXiv 2024 vs journal 2025) and passed. 1 reclassified: R00099 is a public-body report (DOI registered at the EU Publications Office) → grey literature, background.

| PRISMA step (final) | Count |
|---|---|
| Studies included via search | 163 |
| Studies included via other methods (seeds) | 2 (R00001, R00003) |
| Failed citation check / reclassified | 1 (R00099 → background; already counted as a full-text E2 exclusion above) |
| **Studies in `papers.csv`** | **165** (98 peer-reviewed or accepted, 67 preprints; themes 1–5: 77, themes 6–7: 97, both: 9) |

- Note on the "other methods" row: of the three seeds added via other methods, R00001 and R00003 are included and R00002 is excluded at full text; R00062, R00321 and R00340 came from the search. So the split is 163 via search + 2 via other methods = 165.
- **Provisional until Frank verifies the included set**, and until the 103 non-retrieved reports are checked.
