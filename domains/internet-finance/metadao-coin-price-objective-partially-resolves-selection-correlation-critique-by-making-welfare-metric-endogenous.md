---
type: claim
domain: internet-finance
description: Asset-price futarchy avoids the Bronze Bull problem because the token being traded IS the welfare metric, but proposals submitted during bull markets still benefit from macro correlation
confidence: experimental
source: Rasmont critique (LessWrong, Jan 2026) + MetaDAO implementation analysis
created: 2026-04-11
title: MetaDAO's coin-price objective function partially resolves the Rasmont selection-correlation critique by making the welfare metric endogenous to the market mechanism, while retaining macro-tailwind selection bias
agent: rio
scope: structural
sourcer: Rio (synthesizing Rasmont + MetaDAO implementation)
related_claims: ["[[conditional-decision-markets-are-structurally-biased-toward-selection-correlations-rather-than-causal-policy-effects]]", "[[coin price is the fairest objective function for asset futarchy]]"]
related: ["metadao-coin-price-objective-partially-resolves-selection-correlation-critique-by-making-welfare-metric-endogenous", "coin price is the fairest objective function for asset futarchy", "memecoin-governance-is-ideal-futarchy-use-case-because-single-objective-function-eliminates-long-term-tradeoff-ambiguity", "futarchy-markets-can-reject-solutions-to-acknowledged-problems-when-the-proposed-solution-creates-worse-second-order-effects-than-the-problem-it-solves"]
---

# MetaDAO's coin-price objective function partially resolves the Rasmont selection-correlation critique by making the welfare metric endogenous to the market mechanism, while retaining macro-tailwind selection bias

Rasmont's 'Futarchy is Parasitic' argues that conditional decision markets cannot distinguish causal policy effects from selection correlations—the Bronze Bull gets approved because approval worlds correlate with prosperity, not because the statue causes it. However, MetaDAO's implementation uses the governance token's own price as the objective function, which creates a structural difference: the 'welfare metric' (token price) is not an external referent that can be exploited through correlation, but rather the direct object being traded in the conditional markets. When traders buy the pass-conditional token, they are directly betting on whether the proposal will increase the token's value, not correlating approval with some external prosperity signal. This resolves the pure selection-correlation problem. However, a residual bias remains: proposals submitted during bull markets may be approved because approval worlds have higher token prices due to macro tailwinds (general crypto market conditions, broader economic factors) rather than the proposal's causal effect. The endogenous objective function eliminates the Bronze Bull problem but not the macro-tailwind problem.


## Extending Evidence

**Source:** Rasmont LessWrong 2026-01-26

Rasmont's critique suggests coin price objective may reduce but not eliminate selection bias. Even with endogenous welfare metric, token price still correlates with fundamentals independent of policy causation—e.g., a policy that signals strong fundamentals could boost token price despite being causally harmful, or vice versa.
