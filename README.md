# Thesis – Geopolitics of Digital Infrastructure

Working repository for a potential MSc Artificial Intelligence thesis (Utrecht University) on the geopolitics of digital infrastructure, carried out alongside a thesis internship at Accenture (Technology Strategy & Transformation). Intended first supervisor: Dr. Fabian Ferrari.

## Topic in one paragraph

Digital and AI infrastructure – advanced chips, chipmaking machines, compute, cloud – is concentrated in a few firms and countries. That concentration creates chokepoints and leverage (export controls, chip allocation, cloud dependence, infrastructure financing), and governments answer with industrial policy and claims to "sovereignty". The thesis looks for a research question where this geopolitics-of-infrastructure literature meets AI research, preferably with a hands-on AI component such as LLM multi-agent systems that simulate, analyse or map these dependencies – and that also asks how agentic AI itself depends on the infrastructure it would help to analyse.

## People

| Role | Person |
|---|---|
| Student | Frank (Lenny) Pam, final-year MSc Artificial Intelligence, Utrecht University |
| Intended first supervisor | Dr. Fabian Ferrari, Assistant Professor in Cultural AI, Dept. of Media and Culture Studies (Faculty of Humanities), UU |
| Second reader | to be found: must come from the AI faculty (ICS staff or the affiliated list on Brightspace, INFOMTIMAI) |
| Internship | Accenture, Technology Strategy & Transformation, Amsterdam |

Details on supervision rules: [`docs/supervision.md`](docs/supervision.md).

## Key facts

- **Student background:** explainable AI, AI Act/GDPR compliance (working student at Algorithm Audit, assessing algorithms used by Dutch and European public bodies), LLM validation. Strong interest in geopolitics and the semiconductor ecosystem (ASML, TSMC, Nvidia); organised the "Future Business" symposium in Utrecht with former ASML CEO Peter Wennink as a speaker.
- **Supervisor fit:** Fabian Ferrari leads the special interest group *Geopolitics of Digital Infrastructure* (Shaping Digital Societies) and is PI of the NWO Veni project *Conditional Computing: Reimagining the Governance of Public AI Infrastructure*.
- **Internship:** starts **4 January 2027** (Jan–Jul 2027; 8 months if a 2-month extension is approved). The thesis should combine with the internship.
- **First meeting with Fabian:** **2 December 2026, 11:00** – bring 5–6 research questions grounded in the literature.
- **Deadline:** supervision should be settled by **Christmas 2026** so the internship contract can be signed.
- **AI programme rule:** a hands-on approach (using, developing or testing AI models) is the straightforward route; a theoretical, critical or ethical approach needs a dedicated section on how the RQ relates to AI.

## Repository contents

- [`docs/supervision.md`](docs/supervision.md) – supervisor, second reader, programme rules
- [`docs/thesis-requirements.md`](docs/thesis-requirements.md) – learning goals and rubrics (checklist for every RQ)
- [`docs/timeline.md`](docs/timeline.md) · [`docs/next-steps.md`](docs/next-steps.md) · [`docs/decisions.md`](docs/decisions.md) (append-only)
- [`docs/runbook-go.md`](docs/runbook-go.md) – the "go light" step list
- [`docs/meetings/`](docs/meetings/) – meeting preparation and notes
- [`literature/search-log.md`](literature/search-log.md) – search rounds and PRISMA 2020 counts
- [`literature/papers.csv`](literature/papers.csv) – papers that passed screening and the citation check
- [`literature/screening/`](literature/screening/) – SR-Screener protocol, config, records and logs
- [`literature/summaries/`](literature/summaries/) – notes on key papers
- [`literature/background.md`](literature/background.md) – classics, grey literature, out-of-range papers
- [`literature/methods-draft.md`](literature/methods-draft.md) – methods text for the literature selection
- [`literature/scholar-check-2026-11-26.md`](literature/scholar-check-2026-11-26.md) – Google Scholar gap check (planned, **not run**: browser not connected)
- [`research-questions/`](research-questions/) – gap analysis, RQ candidates, shortlist, meeting brief

## Status (26 Nov 2026)

- **Literature review done ("go light"):** 435 records identified → 406 screened (two blinded AI reviewers, κ 0.896) → 300 advanced → 197 assessed at full text (103 not retrieved, listed for the UU library) → **165 studies in `papers.csv`**, all citation-checked (98 peer-reviewed/accepted, 67 preprints; themes 1–5: 77, themes 6–7: 97, both: 9). **Provisional until Frank verifies the included set.**
- **Gap analysis:** 8 gaps; the two literatures barely meet.
- **RQs:** 6 candidates (A–E hands-on, F critical). Shortlist: **A** agentic dependency mapping (automating "Big AI"), **D** NLP audit of public AI-infrastructure procurement, **B** simulating semiconductor statecraft with LLM agents.
- **Next:** meeting with Fabian Ferrari on 2 Dec 2026, 11:00 (brief: `research-questions/meeting-brief-fabian.md`). Send him the rubric and learning goals first.
