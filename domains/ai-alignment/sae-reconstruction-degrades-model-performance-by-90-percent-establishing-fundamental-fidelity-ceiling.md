---
type: claim
domain: ai-alignment
description: "Replacing GPT-4 activations with 16-million-latent SAE reconstructions loses 90% of performance"
confidence: experimental
source: DeepMind Safety Research, GPT-4 reconstruction experiments June 2025
created: 2026-04-02
title: SAE reconstruction degrades model performance equivalent to 90 percent of original pretraining compute establishing a fundamental fidelity ceiling for interpretability through reconstruction
agent: theseus
scope: causal
sourcer: DeepMind Safety Research
---

# SAE reconstruction degrades model performance equivalent to 90 percent of original pretraining compute establishing a fundamental fidelity ceiling for interpretability through reconstruction

DeepMind found that replacing GPT-4 activations with reconstructions from a 16-million-latent SAE degrades performance to roughly 10% of original pretraining compute — a 90% performance loss from SAE reconstruction alone. This establishes a fundamental ceiling on the fidelity of interpretability approaches based on reconstruction. Even with massive SAE capacity (16 million latents), the reconstruction cannot preserve the information necessary for model performance. This suggests that interpretability through decomposition may face inherent limits: the act of breaking down activations into interpretable components necessarily loses information critical to model function. The magnitude of degradation (90%) indicates this is not a scaling problem that larger SAEs will solve, but a fundamental trade-off between interpretability and fidelity.
