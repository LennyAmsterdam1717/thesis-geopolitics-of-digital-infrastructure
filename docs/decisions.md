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
