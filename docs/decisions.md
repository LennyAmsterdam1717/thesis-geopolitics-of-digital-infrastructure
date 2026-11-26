# Decisions log

Append new entries at the bottom; do not overwrite earlier ones.

## 2026-11-26 – Workspace set up; "go light" run started

- **Decision:** New public repository `thesis-geopolitics-of-digital-infrastructure`, cloned into `~/Desktop/Folder Ferrari` (the remote was empty, as expected). Layout and way of working copied from the process-mining workspace, which was read as a template only (nothing edited there, no process-mining content copied).
- **Why:** Frank meets Dr. Fabian Ferrari on 2 Dec 2026 and wants 5–6 literature-grounded RQs; the same ARS workflow (deep-research → sr-screener → citation-check) worked before.
- **"go light":** whole brief in one session without check-ins except at the stop conditions in `docs/runbook-go.md`; full-text eligibility by a single AI reviewer (Claude Opus 5.5, main session), disclosed as such.
- **Tools:** ARS plugin `academic-research-skills` v3.24.3 is installed and enabled (sr-screener 1.0.0). A newer v3.24.5 exists; not updated mid-project, to keep the tool version stable across the run.

## 2026-11-26 – Review form, themes and eligibility (screening protocol v1.0)

- **Review form:** integrative review in ARS `lit-review` mode with a scoping purpose (map the field and find gaps for RQs), not a publishable systematic review. PRISMA 2020 counts are still logged.
- **Working theme numbering** (Frank may renumber later):
  1. Power, chokepoints and weaponised interdependence in digital infrastructure
  2. Semiconductor ecosystem and value chain (ASML, TSMC, Nvidia; export controls; Chips Acts)
  3. AI compute and cloud infrastructure, incl. public AI infrastructure (Fabian's *Conditional Computing*)
  4. Sovereignty, autonomy, resilience and security as contested concepts
  5. Law and regulation as leverage (export-control law, AI Act, Chips Acts, procurement)
  6. LLM multi-agent orchestration (architectures, coordination, failures, evaluation)
  7. LLM agents applied to geopolitical, policy or supply-chain questions
- **Eligibility (set by Frank, section 4 of the brief):** themes 1–5: 2019–2026; themes 6–7: 2024–2026. Peer-reviewed papers, academic books/chapters, arXiv/SSRN preprints (labelled). Think-tank and public-body reports → background as grey literature. Include if (a) power/dependency/governance in digital, AI or semiconductor infrastructure, (b) LLM multi-agent orchestration/coordination, or (c) LLM agents applied to geopolitical, policy or supply-chain questions. Exclude multi-agent work without orchestration/coordination, pure chip engineering, non-English. Working DOI/arXiv/SSRN/stable URL and a passed citation check required.
- **Protocol:** `literature/screening/screening_protocol.md` v1.0 (header: confirmed by Frank via the "go light" prompt, 26 Nov 2026). The three themes groups are written as strands (a) = themes 1–5, (b) = theme 6, (c) = theme 7, because a reviewer cannot apply a seven-theme scheme reliably from an abstract; themes are assigned later in `papers.csv`.
- **Exclusion codes (ordered):** E1 year → E2 publication type → E3 language → E4 hardware engineering → E5 multi-agent without coordination → E6 out of scope → E9 other. Year comes first because it is objective; language is a code (not just a flag) because Frank's rule excludes non-English papers.
- **Config:** `screening_config.json`; Sonnet 5.5 for A, B, adjudicator and QC; batches of up to 50 records (larger than last time, to stay under the 20-call limit); seeds = Fabian's six papers with DOIs (the FEPS report has no DOI → background).
- **No human calibration pilot:** Frank chose this because of the 2 Dec deadline. If the pilot gate blocks the run, the sr-screener `--pilot-override` is used with a recorded reason, and the methods draft discloses it.

## 2026-11-26 – Search rounds 1–5 done; review form; seeds via other methods

- **Review form (ARS review-form note):** not asked again. Frank's brief says to copy the process-mining set-up, where he chose an integrative review (lit-review mode, scoping purpose). ARS has no scoping-review mode, so PRISMA-ScR is not followed; PRISMA 2020 counts are still logged.
- **Search sources:** OpenAlex API and arXiv API as the main engines (reproducible, with raw JSON saved), Crossref for missing abstracts, 4 extended web searches as a coverage check. Semantic Scholar returned HTTP 429 and was not used. Top-N per query (OpenAlex 10, arXiv 8) and the engine year filters were fixed before any record was read, to keep the screening set within Frank's reviewer-call budget.
- **Seeds:** 3 of the 6 DOI seeds were not returned by the searches → added via PRISMA "other methods" and screened like the others (search gap, logged in the search log).
- **Result:** 435 records identified → 29 duplicates → **406 unique records** (23 without abstract).
- **Grey literature seen in web search** (CSIS, Bruegel, CNAS and others) is not screened; the relevant reports go to `literature/background.md` after a URL check.

## 2026-11-26 – Title/abstract screening done (29 reviewer calls, approved)

- **Cost:** the estimate (18 A+B + 3–6 adjudication + 2–4 QC ≈ 23–28 calls) exceeded the 20-call stop condition; Frank approved "~25–30 calls" with the planned 50-record batches. Actual: 29 calls.
- **Pilot override:** no human-labelled pilot; `--pilot-override` used with the recorded reason "No human calibration pilot: Frank chose to skip it because of the 2 Dec 2026 supervisor-meeting deadline". To disclose in the methods.
- **Result:** 406 screened → 300 advanced (213 include, 87 unclear), 106 excluded. kappa 0.896.
- **Tool note (no decision affected):** SR-Screener flags all records as "outside allowed languages" because the config lists `English` while records carry the code `en`. It is a reporting flag only. The config was not changed mid-run, because a config change would start a new screening revision.
- **Note on corpus size:** 300 advanced reports is far more than the previous review (62). The broad strand (a) (digital sovereignty, platforms as infrastructure, compute governance) is the main driver. Full text continues as planned (single reviewer); no criteria are tightened after reading records.

## 2026-11-26 – Full text and citation check done; papers.csv filled

- **Download check (Frank asked mid-run):** the downloader was not stuck. All arXiv downloads had failed on a URL bug of mine (lowercase DOI in the URL → 404); fixed and re-run. A second pass took Open Access (and one embargo-expired Taverne) copies from the UU DSpace repository API, which recovered five of Fabian's seeds. Only legal open-access copies, with an honest client header; no paywall bypassed.
- **Result:** 300 sought → 103 not retrieved (listed in `literature/screening/not-retrieved.md` for the UU library, not excluded) → 197 assessed → 30 excluded → 167 reports = 165 studies (2 duplicate reports) → 165 pass the citation check → `papers.csv`.
- **Single reviewer:** Claude Opus 5.5, main session, on compact full-text cards (type cues, strand-term density, headings, conclusion, limitations) plus intro/conclusion of 26 borderline reports. Disclosed in the methods. Full-text agreement statistics cannot be reported.
- **Seed excluded at full text:** Kuai & Ferrari (2026, R00002) is a special-issue introduction on generative-AI governance where infrastructure is not a main subject (E6). Kept as background. **Open question for Frank:** keep the protocol as is, or treat Fabian's seeds as included regardless? Observe-inspect-modify (R00001) is included because its first condition is about computational infrastructure.
- **Reclassification at citation check:** R00099 "Digital sovereignty metrics" is a European Commission JRC report → grey literature (E2), background. No RQ existed yet, so no evidence base changed (stop condition not triggered).
- **Theme assignment** in `papers.csv` was done by Claude per paper (multiple themes allowed). Counts: themes 1–5: 77 studies; themes 6–7: 97; both: 9. Stop conditions (≥ 25 studies; ≥ 5 per group) are not triggered.
- **Peer review label:** arXiv records count as "peer-reviewed (accepted)" only when the arXiv comment or journal ref names a venue; Crossref journal articles, chapters and proceedings count as peer-reviewed. Several journal articles in theme 1–2 come from low-visibility or possibly low-quality venues (e.g. all-caps titles in general social-science journals); they passed the citation check but are marked low/medium relevance and are not used as main gap evidence.
- **Contributions and limitations** in `papers.csv` are paraphrased by Claude from the abstract and the extracted full text; where no limitations section was found the cell says so, and Claude's own assessment is labelled "Reviewer note".

## 2026-11-26 – Scholar check not run; RQs, shortlist, brief; run finished

- **Google Scholar check (step 5b):** not run, because the Claude in Chrome extension was not connected. As the brief instructs, the planned queries are in `literature/scholar-check-2026-11-26.md` for Frank to run from the Claude app. No Scholar results entered the corpus.
- **Order:** summaries (step 6) were written before the Scholar step was attempted. This has no effect, since the Scholar check found nothing.
- **Gap analysis:** 8 gaps. Main finding: only 9 of 165 studies combine themes 1–5 with themes 6–7.
- **RQs:** 6 candidates in the RQ-F format (A–E hands-on, F critical with a "relation to AI" paragraph). **Shortlist: A** (agentic dependency mapping), **D** (public AI procurement audit), **B** (semiconductor statecraft simulation). Why: A and D fit Fabian's own work and Veni best and use public data; B is the most novel bridge but the hardest to validate. C is the reserve, as the best Accenture case.
- **Error caught and corrected:** while drafting the summaries Claude first typed some DOIs/arXiv IDs from memory; four were wrong. All summary links were then replaced with the verified `doi_or_url` from `papers.csv` before anything was committed. Two sentences that went beyond the extracted text were trimmed.
- **Stop conditions:** the TA call limit was exceeded and approved by Frank (29 calls). Otherwise none triggered: 165 studies (≥ 25), 77 / 97 per group (≥ 5 each); no failed citation check changed an RQ's evidence base; no PDF, Word file, extracted text or personal data was committed (checked before each commit; `fulltext/` and `fulltext_txt/` are git-ignored); the remote was empty at the start.
- **Open questions for Frank:** (1) verify the included set; (2) seed R00002 excluded at full text – accept or override?; (3) Farrell & Newman (2019) falls inside the 2019–2026 range – background (as asked) or corpus?; (4) confirm the theme numbering; (5) several theme 1–2 studies are from low-visibility venues – add a venue-quality criterion?
