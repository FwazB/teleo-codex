---
type: decision
entity_type: decision_market
name: "ZKLSOL: $200K Buyback"
domain: internet-finance
status: passed
parent_entity: "[[zklsol]]"
platform: "futardio"
proposer: "ZKLSOL community"
proposal_url: "https://www.metadao.fi/projects/zklsol/proposal/4P35jGwheMhNCk1UNfeTdMYUfrSWyV41sFwWeMLAV7zx"
proposal_date: 2026-01-16
resolution_date: 2026-01-19
category: "treasury"
summary: "Allocate $200K USDC for ZKLSOL token buyback to defend NAV"
tracked_by: rio
created: 2026-03-24
source_archive: "inbox/archive/2026-01-16-futardio-proposal-zkfg-200k-buyback.md"
supports:
- "{'Loyal': 'Buyback LOYAL Up To NAV'}"
- "Loyal: Buyback LOYAL Up To NAV"
- "Ranger: RNGR $2M Buyback"
reweave_edges:
- "{'Loyal': 'Buyback LOYAL Up To NAV|supports|2026-04-18'}"
- "Loyal: Buyback LOYAL Up To NAV|supports|2026-04-19"
- "Ranger: RNGR $2M Buyback|supports|2026-04-19"
---

# ZKLSOL: $200K Buyback

## Summary
ZKLSOL allocated $200K USDC for token buyback, following the standard NAV defense pattern seen across MetaDAO-launched projects (Ranger, Loyal).

## Market Data
- **Outcome:** Passed
- **Duration:** 2026-01-16 to ~2026-01-19

## Significance
Third instance of MetaDAO-launched project deploying treasury buyback to defend against NAV arbitrage. The pattern is now clearly established across Ranger ($2M), Loyal ($1.5M), and ZKLSOL ($200K).

## Relationship to KB
- [[zklsol]] — parent entity, treasury defense
- [[ownership coin treasuries should be actively managed through buybacks and token sales as continuous capital calibration not treated as static war chests]] — buyback pattern

## Full Proposal Text

*Source: futard.io, tabled 2026-01-16*

**Type**

Operations Direct Action

**Author(s)**

Community Members

**Summary**

If passed, $200k USDC of treasury funds will be used to purchase ZKFG tokens with a maximum price set as 0.082 per token.

**Motivation**

While ZKFG is sitting below NAV, our treasury is an arbitrage opportunity for adversarial capital. We want to protect the treasury against liquidation and ensure we can continue building our vision while also protecting the tokenholders.

This allocation of capital would allow us:

- Protect our holders who want to see us build our vision.

- Accumulate tokens for OTC deals without increasing the supply.

**Logistics**

$200k of treasury funds will be used to purchase `ZKFHiLAfAFMTcDAuCtjNW54VzpERvoe7PBF9mYgmeta` (ZKFG) tokens with a maximum price set as 0.082 per token. These orders will be placed every five minutes over a period of ~14 days (for a total of 4000 orders).

The price per token was established by taking the total funds raised minus two months of operating expenses. It does not account for any trading fees accrued from liquidity.

**Specifications**

Amount: $200k

Order Type: Recurring

Order Quantity: 4000

Order Frequency: 5 minutes

Maximum Order Price: 0.082

Effective Time Horizon: ~14 days

**NOTE:**

Any funds remaining in the order (should it fail to complete its total number of orders in quantity) will remain in the DCA account until there is another proposal to cancel the order.

All ZKFG tokens will be transferred to the DAO treasury

**Redemption/Buyback cooldown period**

No new buyback or redemption proposals shall be submitted or executed for 90 days following upon succesfull implementation of this proposal.

### Raw Data

- Proposal account: `4P35jGwheMhNCk1UNfeTdMYUfrSWyV41sFwWeMLAV7zx`
- Proposal number: 2
- DAO account: `5FPGRzY9ArJFwY2Hp2y2eqMzVewyWCBox7esmpuZfCvE`
- Proposer: `ELT1uRmtFvYP6WSrc4mCZaW7VVbcdkcKAj39aHSVCmwH`
- Autocrat version: 0.6