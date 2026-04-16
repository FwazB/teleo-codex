---
type: source
title: "Omar Khattab — DSPy, ColBERT, GEPA, and RLM Collected Works"
author: "Omar Khattab et al."
url: "https://arxiv.org/abs/2310.03714 (DSPy), https://arxiv.org/abs/2004.12832 (ColBERT), https://arxiv.org/abs/2603.25723 (RLMs)"
date_published: 2020-2026
date_accessed: 2026-04-16
status: processed
processed_by: theseus
processed_date: 2026-04-16
claims_extracted:
  - "late interaction retrieval preserves token-level semantic distinctions that single-vector embeddings destroy because MaxSim scoring matches each query token independently against all document tokens"
  - "programmatic LM pipelines compiled against task metrics outperform hand-crafted prompts because automated optimization explores more of the prompt design space than human intuition can cover"
  - "recursive language model self-calls process inputs orders of magnitude beyond context windows by treating context as an external environment navigated through generated code"
  - "scale improvements compound with modular problem specification rather than substituting for it because larger models amplify the benefit of well-decomposed pipelines"
  - "inline constraint enforcement via assertion-backtracking produces higher constraint satisfaction than post-hoc evaluation because failure context injected into retries enables targeted correction"
enrichments:
  - "evolutionary trace-based optimization — added Khattab et al. GEPA quantitative results (35x efficiency over RL, 6% average improvement)"
tags: [information-retrieval, prompt-optimization, language-models, self-improvement]
---

# Omar Khattab — DSPy, ColBERT, GEPA, and RLM Collected Works

Compound source covering Omar Khattab's research arc from Stanford NLP to MIT LINGO Lab. Four interconnected systems expressing a unifying thesis about modular decomposition in language model usage.

## Works Covered

### ColBERT (2020, updated 2022)
- Khattab & Zaharia, "ColBERT: Efficient and Effective Passage Search via Contextualized Late Interaction over BERT" (SIGIR 2020)
- Santhanam et al., "ColBERTv2: Effective and Efficient Retrieval via Lightweight Late Interaction" (NAACL 2022)
- 7,000+ citations combined

### DSPy (2023-2024)
- Khattab et al., "DSPy: Compiling Declarative Language Model Calls into Self-Improving Pipelines" (ICLR 2024 Spotlight)
- Khattab et al., "DSPy Assertions: Computational Constraints for Self-Refining Language Model Pipelines" (2024)
- 22,000+ GitHub stars, adopted by major platforms

### GEPA (2025)
- Khattab et al., "Guided Evolutionary Prompt Architecture" (ICLR 2026 Oral)
- 35x more sample-efficient than RL-based prompt optimization
- 6% average improvement over RL baselines across benchmarks

### RLMs (2025)
- Khattab et al., "Recursive Language Models" (arXiv:2603.25723, March 2026)
- 91.33% on BrowseComp+ where base models score 0%
- Processes inputs 2 orders of magnitude beyond context windows
- Cited by Anthropic in managed agents blog (April 2026)

## Unifying Thesis

The "bitter free lunch": scale must replace hand engineering (Sutton's bitter lesson), but scale never replaces modular problem specification (no-free-lunch theorem). The resolution is programming-over-prompting — define typed interfaces, compose modules, compile against metrics. Every system in Khattab's arc instantiates this principle at a different layer: retrieval (ColBERT), pipeline design (DSPy), optimization (GEPA), context management (RLMs).

## X Research Context

Omar Khattab (@oaborevkov on X) actively discusses these systems. Key threads identified:
- DSPy adoption reports from enterprise users showing 25-65% improvements over hand-crafted prompts
- RLM announcement with Anthropic citation
- "Bitter free lunch" framing in multiple posts and talks
- GEPA ICLR 2026 Oral acceptance announcement
