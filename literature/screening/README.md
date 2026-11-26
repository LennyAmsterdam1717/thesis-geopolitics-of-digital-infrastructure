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

| `not-retrieved.md` | 103 advanced reports without a legal open-access full text (for the UU library) |
| `fulltext_meta/` | OA locations and retrieval log |

## Status (26 Nov 2026)

1. ✅ Protocol v1.0 confirmed by Frank ("go light", 26 Nov 2026); `ft_protocol.md` written before full-text reading
2. ✅ Title/abstract screening: 406 → 300 advanced, 106 excluded (29 reviewer calls; pilot override recorded)
3. ✅ Full text (single AI reviewer): 197 assessed → 167 reports included (165 studies), 30 excluded, 103 not retrieved
4. ✅ Citation check 165/165 → `../papers.csv`
5. ⏳ **Frank verifies the included set** – counts are provisional until then
