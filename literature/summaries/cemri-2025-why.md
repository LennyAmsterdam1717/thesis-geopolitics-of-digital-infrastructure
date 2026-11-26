# Cemri, Pan, Yang, Agrawal et al – (2025)

**Reference:** Cemri, Pan, Yang, Agrawal et al. (2025). Why do multi-agent LLM systems fail? arXiv.  
**Link:** https://arxiv.org/abs/2503.13657  
**Themes · discipline:** 6 · CS/AI  
**Source checked:** full text (paraphrased notes, 26 Nov 2026)

## Question
Asks why multi-agent LLM systems often show small gains over single agents.

## How
Grounded analysis of 150 traces with expert annotators (κ = 0.88) → taxonomy; LLM-as-judge pipeline to annotate 1,600+ traces across 7 frameworks (MAST-Data).

## Findings
MAST: 14 failure modes in 3 categories (system design issues, inter-agent misalignment, task verification). Simple fixes (better role specs, orchestration tweaks) help only partly; structural redesign is needed.

## Limitations
Taxonomy evolved between versions; judge pipeline approximates human labels.

## Why it matters for this thesis
The reference taxonomy for evaluating any multi-agent system built in the thesis (e.g. a geopolitical simulation or a compliance pipeline).
