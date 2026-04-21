---
type: decision
entity_type: decision_market
name: "MetaDAO: Engage in $250,000 OTC Trade with Colosseum"
domain: internet-finance
status: passed
parent_entity: "[[metadao]]"
platform: futardio
proposer: pR13Aev6U2DQ3sQTWSZrFzevNqYnvq5TM9c1qTKLfm8
proposal_url: "https://v1.metadao.fi/metadao/trade/5qEyKCVyJZMFZSb3yxh6rQjqDYxASiLW7vFuuUTCYnb1"
proposal_date: 2024-03-19
resolution_date: 2024-03-24
category: fundraise
summary: "Colosseum acquired up to $250,000 USDC worth of META tokens with dynamic pricing based on TWAP and 12-month vesting structure"
tracked_by: rio
created: 2026-03-11
key_metrics:
  offer_amount: "$250,000 USDC"
  price_mechanism: "TWAP-based with $850 cap, void above $1,200"
  immediate_unlock: "20%"
  vesting_period: "12 months linear"
  meta_spot_price: "$468.09 (2024-03-18)"
  meta_circulating_supply: "17,421 tokens"
  transfer_amount: "2,060 META (overallocated for price flexibility)"
source_archive: "inbox/archive/2024-03-19-futardio-proposal-engage-in-250000-otc-trade-with-colosseum.md"
supports:
- vesting-with-immediate-partial-unlock-plus-linear-release-creates-alignment-while-enabling-liquidity-by-giving-investors-tradeable-tokens-upfront-and-time-locked-exposure
reweave_edges:
- vesting-with-immediate-partial-unlock-plus-linear-release-creates-alignment-while-enabling-liquidity-by-giving-investors-tradeable-tokens-upfront-and-time-locked-exposure|supports|2026-04-20
---

# MetaDAO: Engage in $250,000 OTC Trade with Colosseum

## Summary
Colosseum proposed acquiring META tokens from MetaDAO's treasury for $250,000 USDC with a dynamic pricing mechanism tied to the pass market TWAP. The structure included 20% immediate unlock and 80% linear vesting over 12 months through Streamflow. The proposal included a sponsored DAO track ($50,000-$80,000 prize pool) in Colosseum's next hackathon as strategic partnership commitment.

## Market Data
- **Outcome:** Passed
- **Proposer:** pR13Aev6U2DQ3sQTWSZrFzevNqYnvq5TM9c1qTKLfm8
- **Resolution:** 2024-03-24
- **Proposal Number:** 13

## Pricing Mechanism
The acquisition price per META was determined by conditional logic:
- If pass market TWAP < $850: price = TWAP
- If pass market TWAP between $850-$1,200: price = $850 (capped)
- If pass market TWAP > $1,200: proposal void, USDC returned

This created a price discovery mechanism with downside flexibility and upside protection for the treasury.

## Execution Structure
The proposal transferred 2,060 META to a 5/7 multisig (FhJHnsCGm9JDAe2JuEvqr67WE8mD2PiJMUsmCTD1fDPZ) with members from both Colosseum and MetaDAO. The overallocation (beyond the $250k/$850 = 294 META minimum) provided flexibility for price fluctuations, with excess META returned to treasury.

## Strategic Rationale
Colosseum positioned the investment as ecosystem development rather than pure capital deployment, emphasizing their ability to funnel hackathon participants and accelerator companies to MetaDAO. The sponsored DAO track commitment ($50k-$80k value) represented immediate reciprocal value beyond the token purchase.

## Significance
This represents one of the earliest institutional OTC acquisitions through futarchy governance, demonstrating that prediction markets can price complex multi-party agreements with conditional terms. The vesting structure and multisig execution show how futarchy-governed DAOs handle treasury operations requiring operational security beyond pure market mechanisms.

## Relationship to KB
- [[metadao]] — treasury management decision
- [[colosseum]] — strategic investor
- [[futarchy-governed DAOs converge on traditional corporate governance scaffolding for treasury operations because market mechanisms alone cannot provide operational security and legal compliance]] — confirms pattern

## Full Proposal Text

*Source: futard.io, tabled 2024-03-19*

### Overview
- Colosseum wishes to acquire {tbd} META (METADDFL6wWMWEoKTFJwcThTbUmtarRJZjRpzUvkxhr) from The MetaDAO Treasury (ADCCEAbH8eixGj5t73vb4sKecSKo7ndgDSuWGvER4Loy).
- If the proposal passes, the price per META will be the TWAP of the pass market if below \$850. If this proposal is approved and the pass market TWAP surpasses \$850 per META, but is below \$1,200, then the acquisition price per META will be \$850. If the pass market TWAP surpasses \$1,200, then this proposal becomes void and the USDC in the multisig will be returned to Colosseum's wallet.
- A total of \$250,000 USDC (EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v) will be committed by Colosseum.
- The MetaDAO will transfer 20% of the final allocation of META to Colosseum's wallet immediately and place 80% of the final allocation of META into a 12 month, linear vest Streamflow program.

### Rationale
Colosseum runs Solana's hackathons, supports winning founders through a new accelerator program, and invests in their startups. Our mission is to bolster innovative improvements to technology, economics, and governance in crypto through all 3 pillars of our organization. In line with that mission, we believe MetaDAO is one of the most promising early experiments in crypto and we strongly believe we can help the project grow significantly due to our unique position in the Solana ecosystem.

In addition to the capital infusion provided by Colosseum, our primary value proposition is our ability to bring new entrepreneurs and cyber agents to MetaDAO over the long-term. Given that a majority of the VC-backed startups in the Solana ecosystem started in hackathons, we can utilize both our hackathons and accelerator program to funnel talented developers, founders, and ultimately revenue-generating startups to the DAO.

In practice, there are many ways Colosseum can promote MetaDAO and we want to collaborate with the DAO community around ongoing initiatives. To show our commitment towards future collaborations, we promise that if this proposal passes, the MetaDAO will be the sponsor of the DAO track in the next Solana hackathon after Renaissance, at no additional cost. The next DAO track prize pool will be between \$50,000 - \$80,000.

### Execution
The proposal contains the instruction for a transfer {tbd} META into a Squads multisignature wallet [FhJHnsCGm9JDAe2JuEvqr67WE8mD2PiJMUsmCTD1fDPZ] with a 5/7 threshold of which the following parties will be members:
- Colosseum (REDACTED)
- Colosseum (REDACTED)
- MetaProph3t (65U66fcYuNfqN12vzateJhZ4bgDuxFWN9gMwraeQKByg)
- 0xNallok (4LpE9Lxqb4jYYh8jA8oDhsGDKPNBNkcoXobbAJTa3pWw)
- Cavemanloverboy (2EvcwLAHvXW71c8d1uEXTCbVZjzMpYUQL5h64PuYUi3T)
- Dean (3PKhzE9wuEkGPHHu2sNCvG86xNtDJduAcyBPXpE6cSNt)
- Durden (91NjPFfJxQw2FRJvyuQUQsdh9mBGPeGPuNavt7nMLTQj)

The multisig members instructions are as follows:
1. Accept receipt of META into the multisig as defined by onchain instruction
2. Accept the full USDC amount of \$250,000 from Colosseum into the multisig
3.Determine and publish the price per META according to the definition above
4. Confirmation from two parties within The MetaDAO that the balances exist and are in fullTake \$250,000 / calculated per META and determine final allocation quantity of META
5. Transfer 20% of the final allocation of META to Colosseum's address [REDACTED]
6. Configure a 12 month Streamflow vesting program with a linear vest
7. Transfer 80% of the final allocation of META into the Streamflow program
8. Return any remaining META to the DAO treasury

> NOTE: The reason for transferring 2,060 META is due to the fact that there is only one transfer and by overallocating we have a wider price range to be able to execute the instructions above. This is due to the fluctuations in the price of META.
For example if the price of TWAP for META is \$250 by the time the proposal passes, the amount of META allocated for the \$250,000/\$250 = 1,000 META. In this case 1,060 META would be returned to the treasury.

### ROI to META
We won't speculate on what the exact ROI will be to META in the short to medium-term. However, if this proposal passes, we believe that our strategic partnership will increase the value of META significantly over the long-term due to Colosseum's unique ability to embed MetaDAO as a viable institution that can help future crypto founders grow their businesses.
### Details
- META Spot Price 2024-03-18 18:09 UTC: \$468.09
- META Circulating Supply 2024-03-18 18:09 UTC: 17,421
- Circulating supply could change depending on the current dutch auction
- Offer Price per 1 META: Any market price up to \$850 per 1 META
- Offer USDC: \$250,000