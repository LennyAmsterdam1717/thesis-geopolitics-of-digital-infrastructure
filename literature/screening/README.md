# Screening (SR-Screener)

| File | What it is |
|---|---|
| `screening_protocol.md` | Confirmed eligibility rules (v1.0, 26 Nov 2026), sent verbatim to the AI reviewers |
| `screening_config.json` | Exclusion codes and order, core criteria, reviewer personas, QC settings, seeds, models |
| `inputs/` | Records from search rounds 1–5 (metadata from Crossref, OpenAlex and the arXiv API) |
| `sr_work/` | SR-Screener work folder: records, batches, prompts, reviewer decisions, agreement |
| `Screening_TA/` | Title/abstract outputs: logs, RIS groups, PRISMA counts, methods text |
| `Screening_FT/` | Full-text single-reviewer log and PRISMA counts |
| `ft_protocol.md` | Full-text protocol (v1.0 + full-text rules) |

Full texts (`fulltext/`, `fulltext_txt/`) are git-ignored.

## Status

1. ✅ Protocol v1.0 confirmed by Frank ("go light", 26 Nov 2026)
2. ⏳ Title/abstract screening
3. ⏳ Full text (single AI reviewer)
4. ⏳ Citation check → `../papers.csv`
5. ⏳ **Frank verifies the included set** – counts are provisional until then
