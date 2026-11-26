# Thesis – Geopolitics of Digital Infrastructure

See README.md for the topic, people and key facts.

## Literature workflow

Use the **academic-research-skills** plugin (ARS, by Imbad0202) for all literature work:

1. **Search** – `deep-research` in **lit-review** mode. Log every round (search strings,
   sources reached, counts) in `literature/search-log.md`.
2. **Screen** – `sr-screener` (title/abstract with two blinded AI reviewers + adjudication +
   QC recheck, then full text). Log the PRISMA 2020 counts in `literature/search-log.md`.
3. **Verify** – run the `academic-paper` **citation-check** on every paper. A paper goes into
   `literature/papers.csv` only after it passes the citation check.

Never add a paper to `papers.csv` from memory or from a search result alone. Never invent a
paper, author, venue, DOI or finding. Paraphrase, don't copy.

## Eligibility in one line

Themes 1–5 (geopolitics/infrastructure): 2019–2026. Themes 6–7 (LLM multi-agent orchestration;
LLM agents applied to geopolitics/policy/supply chains): 2024–2026. Older classics and grey
literature (think tanks, public bodies) go to `literature/background.md`, not into the screened
corpus or PRISMA counts. Full rules: `literature/screening/screening_protocol.md`.

## Pending run

If Frank says **"go"** or **"go light"**, follow `docs/runbook-go.md` step by step.

## Files and privacy

- The repository is **public**. No email addresses, phone numbers, verbatim emails or personal
  notes. Summarise correspondence in your own words.
- PDFs, Word files, extracted full texts and raw data are git-ignored (see `.gitignore`); do not
  commit them. Check `git status` before every commit.
- `docs/decisions.md` is append-only.
