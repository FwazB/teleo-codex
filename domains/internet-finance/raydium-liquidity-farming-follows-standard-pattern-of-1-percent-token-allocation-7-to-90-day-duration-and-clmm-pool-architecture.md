---
type: claim
domain: internet-finance
description: "Raydium's liquidity farming infrastructure has converged on standardized parameters that projects adopt for token launches"
confidence: likely
source: "FutureDAO Raydium farm proposal, 2024-11-08; Raydium documentation"
created: 2026-03-11
supports:
- "{'FutureDAO': 'Initiate Liquidity Farming for $FUTURE on Raydium'}"
- "FutureDAO: Initiate Liquidity Farming for $FUTURE on Raydium"
reweave_edges:
- "{'FutureDAO': 'Initiate Liquidity Farming for $FUTURE on Raydium|supports|2026-04-18'}"
- "FutureDAO: Initiate Liquidity Farming for $FUTURE on Raydium|supports|2026-04-19"
---

# Raydium liquidity farming follows standard pattern of 1% token allocation, 7-90 day duration, and CLMM pool architecture

Raydium has established a standardized liquidity farming template that projects adopt when launching tokens. The FutureDAO proposal demonstrates this pattern: 1% of total token supply allocated as rewards, farming period between 7-90 days per platform guidelines, and Concentrated Liquidity Market Maker (CLMM) pool architecture.

The proposal specifies standard implementation steps: create CLMM pool for token-stablecoin pair, establish farm linked to the pool with defined emission rate and duration, and ongoing monitoring. Raydium offers four fee tiers (0.01%, 0.05%, 0.25%, 1%) that projects select based on token volatility and expected trading volume.

Operational costs are minimal—approximately 0.1 SOL for pool and farm creation according to Raydium documentation. This low barrier to entry combined with standardized parameters suggests Raydium has productized liquidity bootstrapping into a repeatable template that reduces decision complexity for new projects.

The standardization extends beyond technical parameters to expected outcomes: proposals cite "enhanced liquidity," "reduced slippage," and "community engagement" as the value proposition, indicating convergence on both mechanism and narrative.

## Evidence
- FutureDAO proposal allocates exactly 1% of total $FUTURE supply for Raydium farm rewards
- Raydium guidelines specify 7-90 day farming periods as standard range
- CLMM pool creation costs ~0.1 SOL per Raydium documentation
- Four standardized fee tiers: 0.01%, 0.05%, 0.25%, 1%

---

Relevant Notes:
- [[futarchy-governed DAOs converge on traditional corporate governance scaffolding for treasury operations because market mechanisms alone cannot provide operational security and legal compliance]]
- [[MetaDAO is the futarchy launchpad on Solana where projects raise capital through unruggable ICOs governed by conditional markets creating the first platform for ownership coins at scale]]

Topics:
- domains/internet-finance/_map