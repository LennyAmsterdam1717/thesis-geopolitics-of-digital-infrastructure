# PRISMA 2020 counts - title/abstract stage

```mermaid
flowchart TD
  I["Records identified from databases (n = 435)<br/>Other methods (seed papers) n = 3; OpenAlex R1 n = 60; OpenAlex R2 n = 60; arXiv R3 n = 40; OpenAlex R3 n = 50; arXiv R4 n = 48; OpenAlex R4 n = 70; OpenAlex R5 citation chasing n = 97; Web search n = 7"]
  R["Records removed before screening:<br/>duplicate records (n = 29)"]
  S["Records screened (n = 406)"]
  X["Records excluded (n = 106)<br/>E2 Not a peer-reviewed paper, academic book/chapter or preprint (news, blog, vendor page, grey-literature report, slides): 1<br/>E3 Not in English: 7<br/>E4 Pure chip-engineering or hardware-design work without a power, dependency or governance angle: 7<br/>E5 Multi-agent work with no orchestration/coordination angle, or non-LLM multi-agent system, and no strand (a)/(c) angle: 4<br/>E6 None of strands (a) infrastructure geopolitics/governance, (b) LLM multi-agent orchestration, (c) LLM agents for geopolitics/policy/supply chains: 87"]
  F["Reports sought for retrieval (n = 300)"]
  I --> R
  I --> S
  S --> X
  S --> F
```

```json
{
 "stage": "ta",
 "tool": "sr-screener 1.0.0",
 "complete": true,
 "pending_records": 0,
 "state_problems": [],
 "identified_by_database": {
  "Other methods (seed papers)": 3,
  "OpenAlex R1": 60,
  "OpenAlex R2": 60,
  "arXiv R3": 40,
  "OpenAlex R3": 50,
  "arXiv R4": 48,
  "OpenAlex R4": 70,
  "OpenAlex R5 citation chasing": 97,
  "Web search": 7
 },
 "identified_total": 435,
 "duplicates_removed": 29,
 "records_screened": 406,
 "records_to_screen": 406,
 "records_excluded": 106,
 "excluded_by_code": {
  "E2": 1,
  "E3": 7,
  "E4": 7,
  "E5": 4,
  "E6": 87
 },
 "reports_sought_for_retrieval": 300,
 "advanced_include": 213,
 "advanced_unclear": 87,
 "advanced_outside_allowed_languages": 300,
 "agreement": {
  "n": 406,
  "both_advance": 284,
  "both_exclude": 105,
  "a_only_advance": 9,
  "b_only_advance": 8,
  "observed_agreement": 0.9581,
  "kappa": 0.896,
  "pabak": 0.916,
  "conflicts": 17,
  "resolved_by": {
   "ADJ": 13,
   "A+B": 383,
   "QC": 10
  }
 },
 "decided_by": {
  "ADJ": 13,
  "A+B": 383,
  "QC": 10
 }
}
```
