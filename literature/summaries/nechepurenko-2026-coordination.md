# Nechepurenko & Shuvalov (2026) – Coordination as an architectural layer for LLM-based multi-agent systems

**Reference:** Nechepurenko & Shuvalov (2026). Coordination as an architectural layer for LLM-based multi-agent systems. arXiv.  
**Link:** https://arxiv.org/abs/2605.03310  
**Themes · discipline:** 6 · CS/AI  
**Source checked:** full text (paraphrased notes, 26 Nov 2026)

## Question
Argues that coordination should be a configurable architectural layer, separate from agent logic and information access, to make failure signatures predictable.

## How
Information-controlled experiment: one LLM, fixed tools and prompts, five coordination configurations, tested on 100 Polymarket forecasting questions; Brier score decomposed (Murphy) into calibration and discrimination.

## Findings
Configurations leave distinct signatures even when aggregate scores coincide. Two configurations form the cost–quality Pareto frontier; three of five pre-registered predictions held. Larger n (~500) is needed for some contrasts.

## Limitations
n = 100 is underpowered for some comparisons; one domain.

## Why it matters for this thesis
Methodological template for a controlled orchestration comparison, notably on *forecasting real-world events*, which bridges to geopolitical forecasting.
