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
