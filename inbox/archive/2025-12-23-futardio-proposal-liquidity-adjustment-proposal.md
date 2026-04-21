---
type: source
title: "Futardio: Liquidity Adjustment Proposal"
author: "futard.io"
url: "https://www.metadao.fi/projects/loyal/proposal/GXdWao4Cy6EsvvS9atMb1kCPEAFwPXBe5kKCeLDtRJNm"
date: 2025-12-23
domain: internet-finance
format: data
status: processed
tags: [futarchy, solana, governance, loyal]
event_type: proposal
derived_items:
  - "decisions/internet-finance/loyal-liquidity-adjustment.md"
claims_extracted:
- "shared-liquidity-amms-could-solve-futarchy-capital-inefficiency-by-routing-base-pair-deposits-into-all-derived-conditional-token-markets"
- "token-migration-fees-distributed-to-staked-nft-holders-create-revenue-sharing-without-direct-dao-treasury-capture"
- "treasury-buyback-model-creates-constant-buy-pressure-by-converting-revenue-to-governance-token-purchases"
- "dao-event-perks-as-governance-incentives-create-plutocratic-access-structures-that-may-reduce-rather-than-increase-participation"
- "token-migration-projected-revenue-assumes-linear-adoption-without-accounting-for-market-saturation-or-competitive-dynamics"
- "memecoin-governance-is-ideal-futarchy-use-case-because-single-objective-function-eliminates-long-term-tradeoff-ambiguity"
- "futuredao-token-migrator-enables-community-takeovers-through-structured-on-chain-migration-with-presale-fundraising-and-conditional-success-thresholds"
- "futarchy-governed-memecoin-launchpads-face-reputational-risk-tradeoff-between-adoption-and-credibility"
---

## Proposal Details
- Project: Loyal
- Proposal: Liquidity Adjustment Proposal
- Status: Passed
- Created: 2025-12-23
- URL: https://www.metadao.fi/projects/loyal/proposal/GXdWao4Cy6EsvvS9atMb1kCPEAFwPXBe5kKCeLDtRJNm
- Description: If passed, 90% of tokens remaining in the single-sided Meteora DAMM v2 pool will be withdrawn and burned. USDC withdrawn will remain in the project's treasury.

## Content

**Type:**   
**Author(s): community members.**  
    
If passed, 90% of tokens remaining in the [single-sided Meteora DAMM v2 pool](https://www.meteora.ag/dammv2/BGg7WsK98rhqtTp2uSKMa2yETqgwShFAjyf1RmYqCF7n) will be withdrawn and burned. USDC withdrawn will remain in the project's treasury.

### **Motivation**

As stated by the community members: The single-sided DAMM pool does not provide price support and creates unnecessary selling pressure. Withdrawing and burning the tokens would reduce the circulating supply and result in a better price.

Withdrawing the full liquidity and closing the position would cause visibility issues with some apps and Dexscreener as they don’t index Futarchy AMM pool at the moment of writing. Therefore, we propose to withdraw 90% of the tokens in the pool. 

**Note from the MetaDAO team:** If, at the time of execution, fewer than 809,995 LOYAL tokens are withdrawn from the Meteora pool, the SPL burn instruction will fail. To prevent that, 50% of the withdrawn tokens will be burned, and the remaining 50% will be held to be burned under a subsequent proposal.

### **Specification**

* Pool address: *BGg7WsK98rhqtTp2uSKMa2yETqgwShFAjyf1RmYqCF7n*  
* Total LOYAL amount: 809,995

### **Process**

1. Withdraw 809,995 LOYAL tokens remaining in the single-sided Meteora DAMM v2 pool.  
2. Execute SPL *burn* instruction.



## Raw Data

- Proposal account: `GXdWao4Cy6EsvvS9atMb1kCPEAFwPXBe5kKCeLDtRJNm`
- Proposal number: 2
- DAO account: `GxpJkPEsPmuRCCTNnfZaDKg4X3gf4ZPgmqgFqtibaPtK`
- Proposer: `ELT1uRmtFvYP6WSrc4mCZaW7VVbcdkcKAj39aHSVCmwH`
- Autocrat version: 0.6
