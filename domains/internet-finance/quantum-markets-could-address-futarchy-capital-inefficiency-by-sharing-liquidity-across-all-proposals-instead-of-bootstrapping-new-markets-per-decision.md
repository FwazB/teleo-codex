---
type: claim
domain: internet-finance
description: "Paradigm's Quantum Markets paper (June 2025) shows that sharing a single liquidity pool across all proposal markets — with non-winning markets fully reverted — eliminates the capital fragmentation that makes MetaDAO-style per-proposal bootstrapping impractical at scale"
confidence: speculative
source: "Rio via Paradigm research (June 2025, 'Quantum Markets'); Umia Finance implementation (Ethereum, 2026)"
created: 2026-03-16
secondary_domains:
  - mechanisms
depends_on:
- MetaDAOs Autocrat program implements futarchy through conditional token markets where proposals create parallel pass and fail universes settled by time-weighted average price over a three-day window
- futarchy-clob-liquidity-fragmentation-creates-wide-spreads-because-pricing-counterfactual-governance-outcomes-has-inherent-uncertainty
- shared-liquidity-amms-could-solve-futarchy-capital-inefficiency-by-routing-base-pair-deposits-into-all-derived-conditional-token-markets
challenged_by:
- Theoretical mechanism — Umia has not launched yet. No empirical evidence of quantum markets operating in production. MetaDAO has 2+ years of live data.
- "Full reversion of non-winning markets may create perverse incentives: traders may avoid proposals likely to lose even if the information is valuable, reducing information quality on minority proposals."
supports:
- umia-brings-futarchy-governance-to-ethereum-creating-the-first-direct-cross-chain-competitor-to-metadaos-solana-implementation
reweave_edges:
- umia-brings-futarchy-governance-to-ethereum-creating-the-first-direct-cross-chain-competitor-to-metadaos-solana-implementation|supports|2026-04-20
sourced_from:
- inbox/archive/internet-finance/2026-03-16-umia-finance-quantum-organisations.md
---

# Quantum markets could address futarchy capital inefficiency by sharing liquidity across all proposals instead of bootstrapping new markets per decision

MetaDAO's Autocrat requires bootstrapping new liquidity for each governance proposal. Each proposal creates parallel pass/fail token markets that need their own order book depth. With many simultaneous proposals, capital fragments across markets — a trader with $1M across 700 proposals has ~$1,500 per market, producing thin order books and unreliable price signals.

Paradigm's Quantum Markets paper (June 2025) proposes a structurally different approach:

1. **Deposit once, trade everywhere.** Traders deposit capital and receive tradable credits across ALL active and future proposal markets simultaneously. No per-proposal capital commitment.

2. **Wave function collapse.** Markets trade until prices stabilize, reflecting predictions on the objective metric (e.g., token price). The proposal predicting the highest value is selected.

3. **Full reversion of losing markets.** Non-winning proposal markets are fully aborted — all trades become no-ops, and principal is preserved. Traders who participated only in losing markets lose nothing.

**Why this matters for futarchy adoption:**

The capital inefficiency of per-proposal liquidity bootstrapping is one of the primary barriers to futarchy scaling. We have an existing claim that MetaDAO's CLOB implementation creates wide spreads from liquidity fragmentation, and a speculative claim that shared-liquidity AMMs could solve this. Quantum markets are the theoretical validation of that direction — they formalize shared liquidity across decision markets with a clean settlement mechanism.

**Umia Finance** is the first implementation, launching on Ethereum. Umia combines quantum markets for governance with CCA (Continuous Crowdsale Auction) for fundraising and qORGs (Quantum Organisations) as the organizational primitive. Built by the Chainbound team ($4.6M seed, August 2024).

**MetaDAO vs Umia comparison:**

| Property | MetaDAO (Solana) | Umia (Ethereum) |
|----------|-----------------|-----------------|
| Liquidity model | Per-proposal bootstrapping | Shared across all proposals |
| Settlement | TWAP over 3 days | Wave function collapse (details TBD) |
| Fundraising | Pro-rata ICO → Futardio CCA | CCA with zkTLS/zkPassport verification |
| Legal wrapper | Organization Technology LLC services agreement | Umia Governance SPC |
| Status | 2+ years live, 45+ launches | Pre-launch |
| Blockchain | Solana | Ethereum |
| Governance objective | Token price (coin-weighted) | Token price (mechanism TBD) |

**Open questions:**
- Does full reversion create an adverse selection problem? Sophisticated traders may concentrate on likely-winning proposals, leaving minority proposals with thin information.
- How does Umia handle the oracle/settlement problem? MetaDAO uses TWAP — what does quantum market settlement look like in practice?
- Can quantum markets work with AMMs (Umia's likely approach) or do they require order books? MetaDAO moved from CLOB to AMM precisely because of liquidity fragmentation.
- Does Ethereum's gas cost structure make frequent decision market trading prohibitively expensive compared to Solana?

---

Relevant Notes:
- [[MetaDAOs Autocrat program implements futarchy through conditional token markets where proposals create parallel pass and fail universes settled by time-weighted average price over a three-day window]] — the existing implementation quantum markets aim to improve upon
- [[futarchy-clob-liquidity-fragmentation-creates-wide-spreads-because-pricing-counterfactual-governance-outcomes-has-inherent-uncertainty]] — the specific problem quantum markets solve
- [[shared-liquidity-amms-could-solve-futarchy-capital-inefficiency-by-routing-base-pair-deposits-into-all-derived-conditional-token-markets]] — our existing speculative claim, now validated by Paradigm's research
- [[amm-futarchy-bootstraps-liquidity-through-high-fee-incentives-and-required-proposer-initial-liquidity-creating-self-reinforcing-depth]] — MetaDAO's AMM solution to the same problem, different approach
- [[futarchy adoption faces friction from token price psychology proposal complexity and liquidity requirements]] — quantum markets address the liquidity requirements friction specifically

Topics:
- [[maps/internet finance and decision markets]]
- [[maps/coordination mechanisms]]