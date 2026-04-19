---
type: decision
entity_type: decision_market
name: "MetaDAO: Engage in $100,000 OTC Trade with Ben Hawkins? [2]"
domain: internet-finance
status: failed
parent_entity: "[[metadao]]"
platform: metadao
proposer: "Ben Hawkins, 0xNallok"
proposal_url: "https://v1.metadao.fi/metadao/trade/E1FJAp8saDU6Da2ccayjLBfA53qbjKRNYvu7QiMAnjQx"
proposal_date: 2024-02-18
resolution_date: 2024-02-24
category: treasury
summary: "Proposal 8 — Second Ben Hawkins OTC attempt. $100K for up to 500 META at max(TWAP, $200) with 20/80 vesting. Failed. Market rejected a solution to its own liquidity problem."
key_metrics:
  proposal_number: 8
  proposal_account: "E1FJAp8saDU6Da2ccayjLBfA53qbjKRNYvu7QiMAnjQx"
  autocrat_version: "0.1"
  offer_amount: "$100,000 USDC"
  max_meta: "500 META"
  meta_spot_price: "$695.92 (2024-02-18)"
  circulating_supply: "14,530 META"
tags: [metadao, otc, ben-hawkins, liquidity, failed]
tracked_by: rio
created: 2026-03-24
source_archive: "inbox/archive/2024-02-18-futardio-proposal-engage-in-100000-otc-trade-with-ben-hawkins-2.md"
related:
- "{'MetaDAO': 'Create Spot Market for META?'}"
- "{'MetaDAO': 'Execute Creation of Spot Market for META?'}"
- "{'MetaDAO': 'Fund META Market Making'}"
- "{'MetaDAO': 'Omnibus Proposal - Migrate and Update'}"
- "{'MetaDAO': 'Engage in $250,000 OTC Trade with Colosseum'}"
- "{'MetaDAO': 'Sell up to 2M META at market price or premium?'}"
- "MetaDAO: Create Spot Market for META?"
- "MetaDAO: Execute Creation of Spot Market for META?"
- "MetaDAO: Fund META Market Making"
- "MetaDAO: Omnibus Proposal - Migrate and Update"
reweave_edges:
- "{'MetaDAO': 'Create Spot Market for META?|related|2026-04-18'}"
- "{'MetaDAO': 'Execute Creation of Spot Market for META?|related|2026-04-18'}"
- "{'MetaDAO': 'Fund META Market Making|related|2026-04-18'}"
- "{'MetaDAO': 'Omnibus Proposal - Migrate and Update|related|2026-04-18'}"
- "{'MetaDAO': 'Engage in $250,000 OTC Trade with Colosseum|related|2026-04-18'}"
- "{'MetaDAO': 'Sell up to 2M META at market price or premium?|related|2026-04-18'}"
- "MetaDAO: Create Spot Market for META?|related|2026-04-19"
- "MetaDAO: Execute Creation of Spot Market for META?|related|2026-04-19"
- "MetaDAO: Fund META Market Making|related|2026-04-19"
- "MetaDAO: Omnibus Proposal - Migrate and Update|related|2026-04-19"
---

# MetaDAO: Engage in $100,000 OTC Trade with Ben Hawkins? [2]

## Summary & Connections

**Proposal 8 — second Ben Hawkins OTC attempt, failed.** $100K USDC for up to 500 META at max(TWAP, $200). 20% immediate, 80% linear vest 12 months. USDC to create 50/50 AMM LP. META spot was $695.92 at proposal time.

**Outcome:** Failed (2024-02-24). The market rejected a deal designed to solve a real problem (low liquidity) — demonstrating futarchy can distinguish between "we have a problem" and "this specific solution is net positive."

**Connections:**
- [[metadao-otc-trade-ben-hawkins]] — first Hawkins attempt ($50K, Proposal 6, also failed). Both failures are empirical evidence for [[decision markets make majority theft unprofitable through conditional token arbitrage]]
- The 6-member multisig execution structure (4/6 threshold, named members) shows early convergence on traditional corporate scaffolding within futarchy governance
- The proposal's failure despite acknowledged liquidity needs is evidence that [[futarchy-governed liquidation is the enforcement mechanism that makes unruggable ICOs credible because investors can force full treasury return when teams materially misrepresent]] — the same market mechanism that rejects extractive deals also rejects deals that look net-negative even when addressing real problems

---

## Full Proposal Text

Drafted with support from: Ben Hawkins and 0xNallok

### Responsible Parties

- Ben Hawkins (`7GmjpH2hpj3A5d6f1LTjXUAy8MR8FDTvZcPY79RDRDhq`)
- Squads Multi-sig (4/6) `Meta-DAO Executor` (`FpMnruqVCxh3o2oBFZ9uSQmshiyfMqzeJ3YfNQfP9tHy`)
- The Meta-DAO (`metaX99LHn3A7Gr7VAcCfXhpfocvpMpqQ3eyp3PGUUq`)
- The Markets

### Overview

- Ben Hawkins (`7GmjpH2hpj3A5d6f1LTjXUAy8MR8FDTvZcPY79RDRDhq`) wishes to acquire up to 500 META (`METADDFL6wWMWEoKTFJwcThTbUmtarRJZjRpzUvkxhr`) from The Meta-DAO Treasury (`ADCCEAbH8eixGj5t73vb4sKecSKo7ndgDSuWGvER4Loy`).
- The price per META shall be determined upon passing of the proposal and the greater of the TWAP price of the pass market and $200. ppM = max(twapPass, 200)
- A total of $100,000 USDC (`EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v`) will be committed by Ben Hawkins
- The amount of META shall be determined as the $100,000 USDC funds sent divided by the price determined above. amountMETA = 100,000/ppM
- The Meta-DAO will transfer 20% of the final allocation of META to Ben Hawkins's wallet immediately and place 80% of the final allocation of META into a 12 month, linear vest Streamflow program.
- The amount of $100,000 USDC shall be used to create a 50/50 AMM pool with 1% fee matched in META by The Meta-DAO.
- Ben will also send $2,000 USDC in addition to compensate members of The Meta-DAO Executor.
- Any META not sent or utilized for liquidity provisioning shall be returned to The Meta-DAO.

### Background

The current liquidity within the META markets is proving insufficient to support the demand. This proposal addresses this issue by providing immediate liquidity in a sizable amount which should at least provide a temporary backstop to allow proposals to be constructed addressing the entire demand.

### Implementation

The proposal contains the instruction for a transfer 1,000 META into a multisignature wallet `FpMnruqVCxh3o2oBFZ9uSQmshiyfMqzeJ3YfNQfP9tHy` with a 4/6 threshold of which the following parties are members:

- Proph3t (`65U66fcYuNfqN12vzateJhZ4bgDuxFWN9gMwraeQKByg`)
- Dean (`3PKhzE9wuEkGPHHu2sNCvG86xNtDJduAcyBPXpE6cSNt`)
- 0xNallok (`4LpE9Lxqb4jYYh8jA8oDhsGDKPNBNkcoXobbAJTa3pWw`)
- Durden (`91NjPFfJxQw2FRJvyuQUQsdh9mBGPeGPuNavt7nMLTQj`)
- Blockchainfixesthis (`HKcXZAkT4ec2VBzGNxazWhpV7BTk3frQpSufpaNoho3D`)
- Rar3 (`BYeFEm6n4rUDpyHzDjt5JF8okGpoZUdS2Y4jJM2dJCm4`)

The multisig members instructions are as follows:

- Accept the full USDC amount of $100,000 from Ben Hawkins into the Multi-sig upon launch of proposal

If the proposal passes:
- Accept receipt of META into the Multi-sig as defined by on chain instruction
- Determine and publish the price per META according to the definition above
- Confirmation from two parties within The Meta-DAO that the balances exist and are in full
- Take $100,000 / ppM and determine final allocation quantity of META
- Transfer 20% of the final allocation of META to Ben's address `7GmjpH2hpj3A5d6f1LTjXUAy8MR8FDTvZcPY79RDRDhq`
- Configure a 12 month Streamflow vesting program with a linear vest
- Transfer 80% of the final allocation of META into the Streamflow program
- Create a 50/50 Meteora LP 1% Volatile Pool META-USDC allocating at ratios determined and able to be executed via Multi-sig
- Return any remaining META to the DAO treasury
- Make USDC payment to each Multi-sig members

If the proposal fails:
- Make USDC payment to each Multi-sig member.
- Return 100,000 USDC to `7GmjpH2hpj3A5d6f1LTjXUAy8MR8FDTvZcPY79RDRDhq`

### Risks

The price is extremely volatile and given the variance there is an unknown amount at the time of proposal launching which would be introduced into circulation. This will be impactful to the price.

Given there are other proposals with active markets, the capacity for accurate pricing and participation of this proposal is unknown.

This is an experiment and largely contains unknown unknowns, IT CONTAINS EXTREME RISK.

### Result

The proposal evaluates a net increase in value to META by bringing additional liquidity into the ecosystem. This should also improve the capacity for proposal functionality. The expected increase in value to META is ~15% given the fact that the amounts are yet to be determined, but an increase in circulating supply by ~2-7%.

| Details | |
|---|---|
| META Spot Price 2024-02-18 20:20 UTC | $695.92 |
| META Circulating Supply 2024-02-18 20:20 UTC | 14,530 |
| Offer Price | ≥ $200 |
| Offer META | ≤ 500 |
| Offer USDC | $100,000 |

Post-money valuations at different prices:

| Price/META | Mcap | Liquidity % of Circulation | Acquisition/LP Circulation | Total |
|--|--|--|--|--|
| $200 | $3.6M | 6.3% | 500 META/500 META ~3.4% | 1000 META ~6.8% |
| $350 | $5.1M | 4.8% | 285 META/285 META ~1.9% | 570 META ~3.8% |
| $700 | $10.2M | 3.8% | 142 META/142 META ~0.9% | 284 META ~1.8% |

### References

- Proposal 7
- Proposal 6
- Discord

---

## Raw Data

- Proposal account: `E1FJAp8saDU6Da2ccayjLBfA53qbjKRNYvu7QiMAnjQx`
- Proposal number: 8
- DAO account: `7J5yieabpMoiN3LrdfJnRjQiXHgi7f47UuMnyMyR78yy`
- Proposer: `3Rx29Y8npZexsab4tzSrLfX3UmgQTC7TWtx6XjUbRBVy`
- Autocrat version: 0.1
- Completed: 2024-02-24

## Relationship to KB
- [[metadao]] — parent entity
- [[metadao-otc-trade-ben-hawkins]] — first Hawkins OTC attempt ($50K, also failed)
- [[decision markets make majority theft unprofitable through conditional token arbitrage]] — both Hawkins failures are empirical evidence
- [[ben-hawkins]] — proposer entity