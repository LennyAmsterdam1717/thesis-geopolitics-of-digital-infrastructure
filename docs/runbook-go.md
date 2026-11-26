# Runbook: what happens when Frank says "go light"

_Prepared 2026-11-26 from Frank's brief. Claude follows this top to bottom. "go light" = the whole brief in one session, no check-ins except at the stop conditions; full text is a single-reviewer check by Claude, disclosed as such._

## Steps (commit and push after each one)

1. **Set up** the repo and docs. Write the screening protocol and config for `sr-screener` (header: "Version 1.0, confirmed by Frank (Lenny) Pam on 26 Nov 2026 via the 'go light' prompt"). Log in `docs/decisions.md`.
2. **Search** rounds 1–5 with ARS `deep-research` (lit-review mode); log each round with search strings and counts.
   1. Geopolitics of semiconductors and chokepoints (themes 1, 2, 5)
   2. Compute and cloud governance, public AI infrastructure, digital sovereignty (themes 3, 4)
   3. LLM multi-agent orchestration: patterns, coordination failures, evaluation (theme 6)
   4. Bridges (theme 7 × themes 1–5): LLM agents/multi-agent simulation of IR and wargaming, agents for policy/export-control analysis and compliance, supply-chain risk mapping, compute dependence of agentic AI
   5. Citation chasing (backward and forward) from the seed papers
3. **Title/abstract screening** with `sr-screener`: two blinded AI reviewers (`academic-research-skills:screening-reviewer-agent`, sonnet), adjudication, QC recheck of joint exclusions. No human calibration pilot (2 Dec deadline): use the pilot override if the gate blocks, and disclose it. PRISMA counts into the search log.
4. **Full text:** single reviewer (Claude), disclosed. Legal open-access versions only; otherwise "not retrieved" (never excluded for that reason; never bypass a paywall).
5. **Citation check** (`academic-paper` citation-check) on every included paper; only passes go into `papers.csv`, all columns filled.
   - 5b. **Google Scholar gap check in Chrome** (≈6, max 10 queries; Scholar only; stop on CAPTCHA). Write `literature/scholar-check-<date>.md`. Missed papers go through screening + citation check ("other methods").
6. **Summaries:** ~15–25 key papers incl. all seeds, in `literature/summaries/`.
7. **Gap analysis:** themes table + 6–8 gaps tied to papers; focus on where the AI/multi-agent and geopolitics/infrastructure literatures do not meet.
8. **RQ candidates:** exactly 5–6; 4–5 hands-on, 1–2 critical/conceptual with a "relation to AI" paragraph.
9. **Shortlist:** top 2–3 + scoring table against `docs/thesis-requirements.md`.
10. **Meeting brief** (`research-questions/meeting-brief-fabian.md`, max 2 pages, for a humanities reader) + `docs/meetings/2026-12-02-fabian-ferrari-prep.md`.
11. **Wrap-up:** decisions, timeline, next steps, README status; final commit and push.

## Stop conditions (stop and ask Frank)

- Fewer than 25 papers survive full text and citation check, or fewer than 5 in either group "themes 1–5" or "themes 6–7".
- The title/abstract run would need more than 20 reviewer calls (estimate first).
- A failed citation check changes the evidence base of an RQ.
- A step would push PDFs, Word files, personal data or other git-ignored material.
- The remote repo is not empty or has unexpected commits.

## Frank still has to do

- **Verify the included set** (every included paper and a sample of exclusions). Counts are provisional until then.
- Send Fabian the rubric and learning goals.
