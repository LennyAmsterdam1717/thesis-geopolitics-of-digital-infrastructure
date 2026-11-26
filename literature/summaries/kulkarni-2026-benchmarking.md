# Kulkarni & Kulkarni (2026) – Benchmarking multi-agent LLM architectures for financial document processing

**Reference:** Kulkarni & Kulkarni (2026). Benchmarking multi-agent LLM architectures for financial document processing. arXiv.  
**Link:** https://arxiv.org/abs/2603.22651  
**Themes · discipline:** 6 · CS/AI  
**Source checked:** full text (paraphrased notes, 26 Nov 2026)

## Question
Compares four orchestration architectures (sequential, parallel fan-out, hierarchical supervisor-worker, reflexive loop) for structured extraction from SEC filings.

## How
Benchmark over five LLMs, 10,000 filings, 25 field types; F1, accuracy, latency, cost and token efficiency.

## Findings
Reflexive loops give the best F1 but at 2.3× the cost; hierarchical is the best cost–accuracy trade-off and, optimised, recovers most of the gains at 1.15× the baseline cost. Architecture choice interacts with scale, and failure modes are architecture-specific.

## Limitations
One document genre (reviewer note).

## Why it matters for this thesis
Close to a feasible thesis design: the same comparison on export-control or policy documents (e.g. extracting controlled items, entities, dependencies) instead of SEC filings.
