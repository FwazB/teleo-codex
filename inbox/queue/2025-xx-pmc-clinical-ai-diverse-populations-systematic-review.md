---
type: source
title: "AI performs poorly for darker skin, lower-income populations in current deployment: 129-article systematic review"
author: "PMC11796235 (multiple authors)"
url: https://pmc.ncbi.nlm.nih.gov/articles/PMC11796235/
date: 2025-01-01
domain: health
secondary_domains: [ai-alignment]
format: peer-reviewed-systematic-review
status: unprocessed
priority: medium
tags: [clinical-ai, health-equity, disparities, bias, dermatology, systematic-review]
flagged_for_theseus: ["systematic review of AI performance degradation in underrepresented populations; training data bias creates structural performance gap — relevant to AI safety and deployment governance"]
---

## Content

Systematic review of AI performance in diverse populations. 129 articles reviewed (screened 1,173). Published PMC11796235.

**Dermatological AI:** Accurate for light-skinned patients, consistently poor for darker skin tones due to training data imbalance. Documented across multiple dermatological AI tools.

**Resource allocation algorithms:** Use cost as proxy metric for health need; systematically undervalues Black patient needs because historical cost data reflects historical undertreatment (circular bias).

**"Dual role" conclusion:** AI can promote health equity OR exacerbate disparities depending on implementation design. Current deployment predominantly takes the disparities-widening path.

**Scale of bias in public programs:** ~40% of Medicare/Medicaid-facing algorithms show racial bias. 40% of Americans are on Medicare/Medicaid, making this a large-scale public health concern.

**Limitation:** Systematic review reflects published literature, which may be biased toward reporting AI failures for underrepresented populations as anomalies rather than systemic issues. Heterogeneous included studies limit pooled quantitative conclusions.

## Agent Notes

**Why this matters:** This is the highest-quality evidence base (129 articles, systematic methodology) for the clinical AI disparities claim. The systematic review design provides stronger evidence than the Frontiers narrative review (PMC11922879). The cost-as-proxy finding is particularly important: it's not a bug to fix but a feature of how algorithms are designed — using cost as a proxy for health need encodes historical undertreatment into future resource allocation.

**What surprised me:** The circularity of the cost-proxy bias: algorithms undervalue Black patient needs because historical data shows lower costs for that population — lower costs that reflected historical undertreatment, not lower genuine need. Algorithmic perpetuation of past harm through seemingly neutral efficiency optimization.

**What I expected but didn't find:** Evidence of systematic correction mechanisms or debiasing requirements in deployed healthcare algorithms. The review finds the problem is documented but solutions are not systematically implemented.

**KB connections:**
- Converges with PMC11922879 (Frontiers review) on direction; higher methodology quality
- Relevant to Belief 2 framing: if clinical AI compounds SDOH rather than counteracting it, the marginal value of clinical AI spending may actually be negative for equity outcomes
- Connects to regulatory claims: FDA enforcement discretion expansion (2026) + algorithmic bias = reduced safety oversight for the most vulnerable populations

**Extraction hints:**
1. Contributes to divergence file: `divergence-clinical-ai-equity-widens-vs-narrows.md` — this is the primary "widens" evidence with systematic review strength
2. Can be cited alongside PMC11922879 as a two-source evidence base for the AI-widens-disparities direction
3. The cost-as-proxy mechanism is extractable as a separate claim: "Healthcare resource allocation algorithms systematically undervalue Black patient needs by using historical cost data as a proxy for health need, encoding past undertreatment into future allocation decisions"

**Context:** Should be archived alongside PMC11922879 — the two sources are complementary (one narrative review + one systematic review) and together constitute a reasonable evidence base for an AI equity divergence file.

## Curator Notes

PRIMARY CONNECTION: Clinical AI safety claims and the new divergence candidate `divergence-clinical-ai-equity-widens-vs-narrows.md`

WHY ARCHIVED: Systematic review methodology (129 articles) provides highest-quality evidence base for AI-widens-disparities direction; cost-as-proxy mechanism is extractable as its own claim

EXTRACTION HINT: The cost-as-proxy circularity mechanism is the most important finding — it's not just bias but an architectural feature that perpetuates historical inequity
