---
type: decision
entity_type: decision_market
name: "MetaDAO: Approve Performance-Based Compensation for Proph3t and Nallok"
domain: internet-finance
status: passed
parent_entity: "[[metadao]]"
platform: metadao
proposer: "Proph3t, Nallok"
proposal_url: "https://v1.metadao.fi/metadao/trade/BgHv9GutbnsXZLZQHqPL8BbGWwtcaRDWx82aeRMNmJbG"
proposal_date: 2024-05-27
resolution_date: 2024-05-31
category: hiring
summary: "Proposal 2 (Autocrat v0.3) — Convex payout: 2% of token supply per $1B market cap up to 10% at $5B. $90K/year salary each. 4-year cliff to April 2028. 22.6K volume, 65 trades, +29.6% TWAP spread."
key_metrics:
  proposal_number: 2
  proposal_account: "BgHv9GutbnsXZLZQHqPL8BbGWwtcaRDWx82aeRMNmJbG"
  autocrat_version: "0.3"
  volume: "$22,600"
  trades: 65
  twap_spread: "+29.6%"
tags: [metadao, compensation, founder-incentives, convex-payout, passed]
tracked_by: rio
created: 2026-03-11
last_updated: 2026-03-24
---

# MetaDAO: Approve Performance-Based Compensation for Proph3t and Nallok

## Summary & Connections

**Proposal 2 (Autocrat v0.3) — founder compensation via convex payout system.** 2% of token supply per $1B market cap increase, up to 10% at $5B. $90K/year salary each. No tokens unlock before April 2028. DAO clawback until December 2024. $22.6K volume, 65 trades, passed at +29.6% TWAP spread.

**Outcome:** Passed (2024-05-31).

**Connections:**
- The convex payout structure is the most sophisticated compensation mechanism in any MetaDAO proposal — utility-theory-based design with explicit reservation wage calculations, probability-weighted expected value, and game-theoretic justification
- "If Nallok and I walk away, its probability of success drops by at least 50%" — honest framing of founder dependence that makes the decentralization argument harder. Relevant to [[futarchy-governed entities are structurally not securities because prediction market participation replaces the concentrated promoter effort that the Howey test requires]] — the compensation proposal explicitly acknowledges concentrated effort
- 4-year cliff (no unlock before April 2028) is the longest lock in MetaDAO's history — signals genuine long-term commitment. Compare with the 12-month vests on OTC trades ([[metadao-otc-trade-theia-2]])
- The utility calculation methodology (sqrt of payout in millions) is novel mechanism design for compensation — could be extracted as a standalone claim about incentive-compatible compensation design
- [[metadao-appoint-nallok-proph3t-benevolent-dictators]] — the earlier BDF3M proposal provided interim authority; this formalizes the long-term relationship
- [[performance-unlocked-team-tokens-with-price-multiple-triggers-and-twap-settlement-create-long-term-alignment-without-initial-dilution]] — this proposal is the origin of that mechanism

---

## Full Proposal Text

### Type
Operations Direct Action

### Author(s)
Proph3t, Nallok

### Objective
Align the incentives of key insiders, Proph3t and Nallok, with the long-term success and growth of MetaDAO.

### Overview

We propose that MetaDAO adopt a convex payout system. Specifically, Proph3t and Nallok would receive 2% of the token supply for every $1 billion increase in META's market capitalization, up to a maximum of 10% at a $5 billion market cap. Additionally, we propose a salary of $90,000 per year for each.

### Details

- **Fixed Token Allocation**: 10% of supply equals 1,975 META per person. This number remains fixed regardless of further META dilution.
- **Linear Unlocks**: For example, a $100M market cap would release 0.2% of the supply, or 39.5 META (~$200k at a $100M market cap), to each person.
- **Unlock Criteria**: Decided at a later date, potentially using a simple moving average (SMA) over a month or an option-based system.
- **Start Date**: April 2024 for the purposes of vesting & retroactive salary.
- **Vesting Period**: No tokens unlock before April 2028, no matter what milestones are hit. This signals long-term commitment to building the business.
- **Illiquid Vest**: The DAO can claw back all tokens until December 2024 (8 months from start). Thereafter, tokens vest into a smart contract / multisig that can't be accessed by Proph3t or Nallok.
- **Market Cap Definition**: $1B market cap is defined as a price of $42,198 per META. This allows for 20% dilution post-proposal. Payouts are based on the value per META, not total market capitalization.

### Q&A

**Why do we need founder incentives at all? I thought MetaDAO was supposed to be decentralized?**
Whether we like it or not, MetaDAO is not fully decentralized today. If Nallok and I walk away, its probability of success drops by at least 50%. This proposal creates financial incentives to help us build MetaDAO into a truly decentralized entity. This proposal does not grant us decision-making authority. Ultimate power remains with the market. We can be replaced at any time and must follow the market's direction to keep our roles.

**What exactly would this proposal execute on the blockchain?**
Nothing directly. It involves a call to the Solana memo program. The purpose is to gauge market receptiveness to this structure. A future proposal would handle the transfer of the required META, possibly from a BDF3M multisig.

**What would be our roles?**

Nallok: Firefighter, Problem-Solver, Operations Manager

Proph3t: Architect, Mechanism Designer, Smart Contract Engineer

**What would be our focus areas?**
Frankly, we don't know. When we started work on MetaDAO, Vota looked like the most viable business for bootstrapping MetaDAO's legitimacy. Now it looks like offering futarchy to other DAOs. MetaDAO LLC, the Marshall Islands DAO LLC controlled by MetaDAO, states our business purpose as "Solana-based products and services." We expect this to hold true for several years.

### Appendix — How we picked 2% per $1B

To be successful, an incentive system needs to do two things: retain contributors and get them to exert maximum effort. So to be effective, the system must offer more utility than alternative opportunities and make exerting effort more beneficial than not.

**Methodology:** We estimated our reservation wages (potential earnings elsewhere) and verified that the utility of those wages is less than our expected payout from MetaDAO.

**Utility Calculation:** We used the square root of the payout in millions to define our utility function.
- $100,000 payout gives utility of 0.3162 (sqrt of 0.1)
- $1,000,000 payout gives utility of 1 (sqrt of 1)
- $10,000,000 payout gives utility of 3.162 (sqrt of 10)

**Assumptions:**
- Earnings Elsewhere: Estimated at $250,000 per year
- Timeline: 6 years to achieve MetaDAO success
- Failure Payout Utility: 0.5 (including $90k/year salary and lessons learned)
- Very low probability of success w/o maximum effort: both believe MetaDAO will not succeed unless both pour their soul into it. This gives $1.5M in foregone income, with utility of 1.2 (sqrt of 1.5).

**Nallok's Estimate:**
- Probability of Success: 20%
- Effort Cost Utility: 3 (equivalent to $10M)
- Calculation: Nallok needs a success payout of at least $361M for it to be rational to stay and exert maximum effort.

**Proph3t's Estimate:**
- Probability of Success: 10%
- Effort Cost Utility: 1.7 (equivalent to $3M)
- Calculation: Proph3t needs a success payout of at least $562M for it to be rational to stay and exert maximum effort.

**Conclusion:** 10% token allocation each at $5B market cap = ~$500M payout. This exceeds both minimum thresholds, making maximum effort the rational choice for both founders.

---

## Raw Data

- Proposal account: `BgHv9GutbnsXZLZQHqPL8BbGWwtcaRDWx82aeRMNmJbG`
- Proposal number: 2
- DAO account: `CNMZgxYsQpygk8CLN9Su1igwXX2kHtcawaNAGuBPv3G9`
- Proposer: `HfFi634cyurmVVDr9frwu4MjGLJzz9XbAJz981HdVaNz`
- Autocrat version: 0.3
- Completed: 2024-05-31
- Volume: $22,600 across 65 trades
- Approved/Rejected TWAP spread: +29.6%

## Relationship to KB
- [[metadao]] — parent entity
- [[metadao-appoint-nallok-proph3t-benevolent-dictators]] — earlier interim authority proposal
- [[proph3t]] — proposer/beneficiary
- [[nallok]] — proposer/beneficiary
- [[performance-unlocked-team-tokens-with-price-multiple-triggers-and-twap-settlement-create-long-term-alignment-without-initial-dilution]] — this proposal is the origin
- [[token economics replacing management fees and carried interest creates natural meritocracy in investment governance]] — convex payout as meritocratic alternative to traditional comp
