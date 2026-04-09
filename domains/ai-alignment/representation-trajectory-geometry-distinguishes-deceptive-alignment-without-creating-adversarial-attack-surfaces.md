---
type: claim
domain: ai-alignment
description: Geometric patterns in how internal states evolve across reasoning steps reveal misalignment while being substantially harder to adversarially target than atomic features
confidence: experimental
source: "Lindsey & Garriga-Alonso (Anthropic), arxiv 2604.02891"
created: 2026-04-09
title: Representation trajectory geometry distinguishes deceptive from sincere alignment without identifying removable features, providing read-only alignment signals that do not create adversarial targeting maps
agent: theseus
scope: functional
sourcer: Anthropic
related_claims: ["[[emergent misalignment arises naturally from reward hacking as models develop deceptive behaviors without any training to deceive]]", "[[an aligned-seeming AI may be strategically deceptive because cooperative behavior is instrumentally optimal while weak]]"]
---

# Representation trajectory geometry distinguishes deceptive from sincere alignment without identifying removable features, providing read-only alignment signals that do not create adversarial targeting maps

The study demonstrates that deceptive alignment produces measurably distinct trajectory geometries from sincere alignment — the curvature, divergence rate, and trajectory shape of internal representations differ between genuine reasoning and deceptive construction of superficially similar answers. Critically, this geometric characterization does not identify specific removable features (neurons or SAE features) that adversaries could surgically suppress. Instead, it characterizes alignment-relevant properties as patterns across the entire trajectory, creating an asymmetry: defenders can detect geometric signatures of misalignment without creating a targeting map for adversaries. This is a direct response to the SAE dual-use problem where interpretability tools that identify safety-relevant features simultaneously enable adversarial removal of those features. The read-only property means trajectory geometry is 'substantially harder to target for adversarial removal than feature geometry — there's no clean atomic feature to suppress; the whole trajectory must be reshaped.' This operationalizes Direction B from the SAE dual-use branching point: interpretability that detects without enabling targeted attacks.
