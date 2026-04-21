---
type: claim
domain: internet-finance
description: "Solomon DP-00001 requires subcommittees, SOPs, confidentiality undertakings, segregated wallets, and three law firms just to begin treasury deployment — evidence that futarchy handles decision quality while traditional structures handle operational execution"
confidence: experimental
source: "rio, based on Solomon DAO DP-00001 Treasury Subcommittee proposal (Mar 2026)"
created: 2026-03-05
depends_on:
- Solomon DP-00001 full proposal text
- Three-step staged rollout for treasury deployment
- "Pass threshold asymmetry: -300 bps team-sponsored, +300 bps non-team"
supports:
- "Solomon: DP-00001 — Treasury Subcommittee and Legal Budget"
related:
- solana-defi-will-overtake-hyperliquid-within-two-years-through-composability-advantage-compounding
- "Solomon: Futardio ICO Launch"
- "Solomon: DP-00002 — SOLO Acquisition and Restricted Incentives Reserve"
reweave_edges:
- solana-defi-will-overtake-hyperliquid-within-two-years-through-composability-advantage-compounding|related|2026-04-19
- "Solomon: Futardio ICO Launch|related|2026-04-19"
- "Solomon: DP-00002 — SOLO Acquisition and Restricted Incentives Reserve|related|2026-04-19"
- "Solomon: DP-00001 — Treasury Subcommittee and Legal Budget|supports|2026-04-19"
sourced_from:
- inbox/archive/internet-finance/2026-03-05-metadaoproject-treasury-subcommittee.md
- inbox/archive/internet-finance/2026-03-05-solomon-dp-00001-treasury-subcommittee-full.md
---

# Futarchy-governed DAOs converge on traditional corporate governance scaffolding for treasury operations because market mechanisms alone cannot provide operational security and legal compliance

Solomon DAO's DP-00001 proposal is a detailed governance document that would not look out of place at a traditional fund. Subcommittee designates with named bios. Confidentiality undertakings. A segregated legal budget wallet. Three law firms (Morrison Cohen, NXT Law, GVRN). SOP registries with versioning and ratification processes. Operational packs batched for governance approval. A three-step staged rollout where each step has its own proposal and vote.

This is not a failure of futarchy. It is evidence that futarchy and corporate governance are complements, not substitutes. Futarchy excels at decision quality — should we deploy the treasury? should we liquidate this project? should we approve this spending? But operational execution — who holds the keys, what's the multisig threshold, how do we handle a compromised signer, what's the incident response playbook — requires procedural controls that markets cannot provide.

The mechanism insight: since [[optimal governance requires mixing mechanisms because different decisions have different manipulation risk profiles]], the same principle applies to operations. Market mechanisms handle strategic decisions where information aggregation matters. Procedural mechanisms handle operational decisions where execution reliability matters. Solomon is discovering this empirically.

The pass threshold asymmetry is a subtle mechanism design detail worth noting. Team-sponsored proposals need only clear -300 bps (the market must believe they won't hurt). Non-team proposals must clear +300 bps (the market must believe they will help). This encodes an implicit trust calibration: teams get benefit of the doubt on operational proposals, while external proposals face a higher bar. This is a pragmatic acknowledgment that not all proposals carry equal information asymmetry.

The contrast with Ranger is instructive. Ranger's liquidation shows futarchy handling a strategic decision decisively ($581K volume, 97% pass). Solomon's treasury proposal shows futarchy handling a procedural decision with low engagement ($5.79K volume, 50% pass). Since [[MetaDAOs futarchy implementation shows limited trading volume in uncontested decisions]], the Solomon proposal validates the existing claim — procedural governance is a weak spot for futarchy markets.

## Evidence

- Solomon DP-00001 full proposal text (Mar 2026) — subcommittees, SOPs, legal budgets, staged rollout
- Pass threshold asymmetry: -300 bps (team) vs +300 bps (non-team)
- $5.79K volume at 50% pass — low engagement on procedural proposal
- Three-step rollout: designates -> buyback framework -> treasury activation

## Challenges

- This convergence may be temporary — early-stage organizational overhead that streamlines as tooling matures. Future DAO tooling might automate the procedural layer
- The "traditional corporate governance" framing may overstate the similarity — Solomon's SOPs are ratified through futarchy votes, not board decisions, preserving decentralized authority
- The subcommittee model introduces trusted roles that could recentralize power over time, undermining the trustless property that makes futarchy valuable
- Since [[Ooki DAO proved that DAOs without legal wrappers face general partnership liability making entity structure a prerequisite for any futarchy-governed vehicle]], some of this scaffolding is legally required rather than a failure of market mechanisms


### Additional Evidence (confirm)
*Source: [[2024-10-30-futardio-proposal-swap-150000-into-isc]] | Added: 2026-03-15*

MetaDAO's rejection of ISC treasury diversification shows futarchy markets applying conservative risk assessment to treasury operations. Despite theoretical inflation hedge benefits, markets rejected a 6.8% allocation to an early-stage stablecoin, prioritizing capital preservation over yield optimization - a pattern consistent with traditional treasury management.

---

### Additional Evidence (confirm)
*Source: [[2026-03-24-tg-shared-unknown-metadao-appoint-nallok-proph3t]] | Added: 2026-03-24*

MetaDAO appointed Proph3t and Nallok as 'Benevolent Dictators For 3 Months' (BDF3M) with authority over retroactive compensation, business operations, contributor compensation, and security improvements. The proposal explicitly stated this was to address 'slow execution speed caused by a costly and time-consuming proposal process' and estimated failure would decrease success probability by over 20%. The three-month term was designed as a bridge until futarchy could function autonomously.


Relevant Notes:
- [[optimal governance requires mixing mechanisms because different decisions have different manipulation risk profiles]] — extends to operations: markets for strategy, procedures for execution
- [[MetaDAOs futarchy implementation shows limited trading volume in uncontested decisions]] — Solomon DP-00001 confirms: procedural proposals get thin markets
- [[Ooki DAO proved that DAOs without legal wrappers face general partnership liability making entity structure a prerequisite for any futarchy-governed vehicle]] — some scaffolding is legally mandated
- [[MetaDAO is the futarchy launchpad on Solana where projects raise capital through unruggable ICOs governed by conditional markets creating the first platform for ownership coins at scale]] — Solomon governance maturation enriches platform analysis

Topics:
- [[maps/internet finance and decision markets]]