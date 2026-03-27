---
type: entity
entity_type: product
name: "Futardio"
domain: internet-finance
handles: ["@futarddotio"]
website: https://futardio.com
status: active
tracked_by: rio
created: 2026-03-11
last_updated: 2026-03-11
launched: 2025-10-01
parent: "[[metadao]]"
category: "Futarchy-governed token launchpad (Solana)"
stage: growth
key_metrics:
  total_launches: "65"
  successful_raises: "8 (12.3%)"
  total_committed_successful: "$481.2M"
  total_raised_targets: "$12.15M"
  mechanism: "Unruggable ICO — futarchy-governed launches with treasury return guarantees"
competitors: ["pump.fun (memecoins)", "Doppler (liquidity bootstrapping)"]
built_on: ["Solana", "MetaDAO Autocrat"]
tags: ["launchpad", "ownership-coins", "futarchy", "unruggable-ico", "permissionless-launches"]
source_archive: "inbox/archive/2026-03-04-futardio-proposal-futardio-001-omnibus-proposal.md"
---

# Futardio

## Overview
MetaDAO's token launch platform. Implements "unruggable ICOs" — permissionless launches where investors can force full treasury return through futarchy-governed liquidation if teams materially misrepresent. Replaced the original uncapped pro-rata mechanism that caused massive overbidding (Umbra: $155M committed for $3M raise = 50x; Solomon: $103M committed for $8M = 13x).

## Current State
- **Launches**: 45 total (verified from platform data, March 2026). Many projects show "REFUNDING" status (failed to meet raise targets). Total commits: $17.8M across 1,010 funders.
- **Mechanism**: Unruggable ICO. Projects raise capital, treasury is held onchain, futarchy proposals govern project direction. If community votes for liquidation, treasury returns to token holders.
- **Quality signal**: The platform is permissionless — anyone can launch. Brand separation between Futardio platform and individual project quality is an active design challenge.
- **Key test case**: Ranger Finance liquidation proposal (March 2026) — first major futarchy-governed enforcement action. Liquidation IS the enforcement mechanism — system working as designed.
- **Low relaunch cost**: ~$90 to launch, enabling rapid iteration (MycoRealms launched, failed, relaunched)

## Timeline
- **2025-10** — Futardio launches. Umbra is first launch (~$155M committed, $3M raised — 50x overbidding under old pro-rata)
- **2025-11** — Solomon launch ($103M committed, $8M raised — 13x overbidding)
- **2026-01** — MycoRealms, VaultGuard launches
- **2026-02** — Mechanism updated to unruggable ICO (replacing pro-rata). HuruPay, Epic Finance, ForeverNow launches
- **2026-02/03** — Launch explosion: Rock Game, Turtle Cove, VervePay, Open Music, SeekerVault, SuperClaw, LaunchPet, Seyf, Areal, Etnlio, and dozens more
- **2026-03** — Ranger Finance liquidation proposal — first futarchy-governed enforcement action

- **2026-03-07** — Areal DAO launch: $50K target, raised $11,654 (23.3%), REFUNDING status by 2026-03-08 — first documented failed futarchy-governed fundraise on platform
- **2026-03-04** — [[seekervault]] fundraise launched targeting $75,000, closed next day with only $1,186 (1.6% of target) in refunding status
- **2026-03-05** — [[insert-coin-labs-futardio-fundraise]] launched for Web3 gaming studio (failed, $2,508 / $50K = 5% of target)
- **2026-03-05** — [[git3-futardio-fundraise]] failed: Git3 raised $28,266 of $100K target (28.3%) before entering refunding status, demonstrating market filtering even with live MVP
- **2024-06-14** — [[futardio-fund-rug-bounty-program]] passed: Approved $5K USDC funding for RugBounty.xyz platform development to incentivize community recovery from rug pulls
- **2024-08-28** — MetaDAO proposal to develop futardio as memecoin launchpad with futarchy governance failed. Proposal would have allocated $100k grant over 6 months to development team. Key features: percentage of each new token supply allocated to futarchy DAO, points-to-token conversion within 180 days, revenue distribution to $FUTA holders, immutable deployment on IPFS/Arweave. Proposal rejected by market, suggesting reputational risks outweighed adoption benefits.
- **2025-11-14** — Solomon launch: $8M raised (12.9x oversubscribed, $102.9M committed) for composable yield-bearing stablecoin
- **2026-02-03** — Hurupay fundraise launched targeting $3M, closed Feb 7 at $2M (67% of target) in refunding status
- **2026-03-05** — Seyf AI-native wallet launch: raised $200 against $300,000 target, refunded (99.93% shortfall)
- **2026-03-06** — LobsterFutarchy launch raised $1,183 against $500,000 target, closed in refunding status after one day
- **2024-08-28** — MetaDAO proposal to create futardio memecoin launchpad failed. Proposal would have allocated portion of each launched memecoin to futarchy DAO, with $100k grant over 6 months for development team. Identified potential advantages (drive futarchy adoption, create forcing function for platform security) and pitfalls (reputational risk, resource diversion from core platform).
- **2024-08-28** — MetaDAO proposal to develop futardio (memecoin launchpad with futarchy governance) failed. Proposal would have allocated $100k grant over 6 months to development team. Platform design: percentage of each launched memecoin allocated to futarchy DAO, points-to-token conversion within 180 days, revenue distributed to $FUTA holders, immutable deployment on IPFS/Arweave.
- **2026-03-05** — Areal Finance launch: $50k target, $1,350 raised (2.7%), refunded after 1 day
- **2026-03-25** — Platform totals: $17.9M committed across 52 launches from 1,030 funders; 97.2% of capital concentrated in top 2 projects (Futardio Cult $11.4M, Superclaw $6M)
## Competitive Position
- **Unique mechanism**: Only launch platform with futarchy-governed accountability and treasury return guarantees
- **vs pump.fun**: pump.fun is memecoin launch (zero accountability, pure speculation). Futardio is ownership coin launch (futarchy governance, treasury enforcement). Different categories despite both being "launch platforms."
- **vs Doppler**: Doppler does liquidity bootstrapping pools (Dutch auction price discovery). Different mechanism, no governance layer.
- **Structural advantage**: The futarchy enforcement mechanism is novel — no competitor offers investor protection through market-governed liquidation
- **Structural weakness**: Permissionless launches mean quality varies wildly. Platform reputation tied to worst-case projects despite brand separation efforts.

## Investment Thesis
Futardio is the test of whether futarchy can govern capital formation at scale. If unruggable ICOs produce better investor outcomes than unregulated token launches (pump.fun) while maintaining permissionless access, Futardio creates a new category: accountable permissionless fundraising. The Ranger liquidation is the first live test of the enforcement mechanism.

**Thesis status:** ACTIVE

## Launch Activity Log

All permissionless launches on the Futardio platform. Successfully raised projects graduate to their own entity files. Data sourced from futard.io platform.

| Date | Project | Target | Committed | Status | Entity |
|------|---------|--------|-----------|--------|--------|
| 2025-10-06 | Umbra | $750K | $154.9M | Complete | [[umbra]] |
| 2025-10-14 | Avici | $2M | $34.2M | Complete | [[avici]] |
| 2025-10-18 | Loyal | $500K | $75.9M | Complete | [[loyal]] |
| 2025-10-20 | ZKLSOL | $300K | $14.9M | Complete | [[zklsol]] |
| 2025-10-23 | Paystream | $550K | $6.1M | Complete | [[paystream]] |
| 2025-11-14 | Solomon | $2M | $102.9M | Complete | [[solomon]] |
| 2026-01-01 | MycoRealms | $125K | N/A | Initialized | — |
| 2026-01-01 | VaultGuard | $10 | N/A | Initialized | — |
| 2026-01-06 | Ranger | $6M | $86.4M | Complete | [[ranger-finance]] |
| 2026-02-03 | HuruPay | $3M | $2M | Refunding | — |
| 2026-02-17 | Epic Finance | $50K | $2 | Refunding | — |
| 2026-02-21 | ForeverNow | $50K | $10 | Refunding | — |
| 2026-02-22 | Salmon Wallet | $350K | N/A | Refunding | — |
| 2026-02-25 | Donuts | $500K | N/A | Refunding | — |
| 2026-02-25 | Fancy Cats | $100 | N/A | Refunding | — |
| 2026-02-25 | Rabid Racers | $100 | $100 | Complete (trivial) | — |
| 2026-02-25 | Rock Game | $10 | $272 | Complete (trivial) | — |
| 2026-02-25 | Turtle Cove | $69.4K | $3 | Refunding | — |
| 2026-02-26 | Fitbyte | $500K | $23 | Refunding | — |
| 2026-02-28 | Salmon Wallet (v2) | $375K | N/A | Refunding | — |
| 2026-03-02 | Reddit | $50K | N/A | Refunding | — |
| 2026-03-03 | Cloak | $300K | $1.5K | Refunding | — |
| 2026-03-03 | DigiFrens | $200K | $6.6K | Refunding | — |
| 2026-03-03 | Manna Finance | $120K | $205 | Refunding | — |
| 2026-03-03 | Milo AI Agent | $250K | $200 | Refunding | — |
| 2026-03-03 | MycoRealms (v2) | $200K | $158K | Refunding | — |
| 2026-03-03 | Open Music | $250K | $27.5K | Refunding | — |
| 2026-03-03 | Salmon Wallet (v3) | $375K | $97.5K | Refunding | — |
| 2026-03-03 | The Meme is Real | $55K | N/A | Refunding | — |
| 2026-03-03 | Versus | $500K | $5.3K | Refunding | — |
| 2026-03-03 | VervePay | $200K | $100 | Refunding | — |
| 2026-03-03 | Superclaw | $50K | $5.95M | Complete | [[superclaw]] |
| 2026-03-04 | Futara | $50K | N/A | Refunding | — |
| 2026-03-04 | Futarchy Arena | $50K | $934 | Refunding | — |
| 2026-03-04 | iRich | $100K | $255 | Refunding | — |
| 2026-03-04 | Island | $50K | $250 | Refunding | — |
| 2026-03-04 | LososDAO | $50K | $1 | Refunding | — |
| 2026-03-04 | Money for Steak | $50K | N/A | Refunding | — |
| 2026-03-04 | One of Sick Token | $50K | $50 | Refunding | — |
| 2026-03-04 | PLI Crêperie | $350K | N/A | Refunding | — |
| 2026-03-04 | Proph3t | $50K | N/A | Refunding | — |
| 2026-03-04 | SeekerVault | $75K | $1.2K | Refunding | — |
| 2026-03-04 | Send Arcade | $288K | $114.9K | Refunding | — |
| 2026-03-04 | SizeMatters | $75K | $5K | Refunding | — |
| 2026-03-04 | Test | $100K | $9 | Refunding | — |
| 2026-03-04 | Xorrabet | $410K | N/A | Refunding | — |
| 2026-03-05 | Areal Finance | $50K | $1.4K | Refunding | — |
| 2026-03-05 | BitFutard | $100K | $100 | Refunding | — |
| 2026-03-05 | BlockRock | $500K | $100 | Refunding | — |
| 2026-03-05 | Futardio Boat | $150K | N/A | Refunding | — |
| 2026-03-05 | Git3 | $100K | $28.3K | Refunding | — |
| 2026-03-05 | Insert Coin Labs | $50K | $2.5K | Refunding | — |
| 2026-03-05 | LaunchPet | $60K | $2.1K | Refunding | — |
| 2026-03-05 | Ludex AI | $500K | N/A | Refunding | — |
| 2026-03-05 | Phonon Studio AI | $88.9K | N/A | Refunding | — |
| 2026-03-05 | RunbookAI | $350K | $3.6K | Refunding | — |
| 2026-03-05 | Seyf | $300K | $200 | Refunding | — |
| 2026-03-05 | Torch Market | $75K | N/A | Refunding | — |
| 2026-03-05 | Tridash | $50K | $1.7K | Refunding | — |
| 2026-03-05 | You Get Nothing | $69.1K | N/A | Refunding | — |
| 2026-03-06 | LobsterFutarchy | $500K | $1.2K | Refunding | — |
| 2026-03-07 | Areal (v2) | $50K | $11.7K | Refunding | — |
| 2026-03-07 | NexID | $50K | N/A | Refunding | — |
| 2026-03-08 | Seeker Vault (v2) | $50K | $2.1K | Refunding | — |
| 2026-03-09 | Etnlio | $500K | $96 | Refunding | — |

**Summary (as of 2026-03-11):**
- Total launches: 65
- Successfully raised: 8 (12.3%)
- Refunding/failed: 53
- Initialized: 2
- Trivial/test: 2
- Total capital committed (successful): ~$481.2M
- Total capital raised (targets met): ~$12.15M

## Relationship to KB
- [[MetaDAO is the futarchy launchpad on Solana where projects raise capital through unruggable ICOs governed by conditional markets creating the first platform for ownership coins at scale]] — parent claim
- [[futarchy-governed liquidation is the enforcement mechanism that makes unruggable ICOs credible because investors can force full treasury return when teams materially misrepresent]] — enforcement mechanism
- [[futarchy-governed permissionless launches require brand separation to manage reputational liability because failed projects on a curated platform damage the platforms credibility]] — active design challenge

---

Relevant Entities:
- [[metadao]] — parent protocol
- [[solomon]] — notable launch
- [[omnipair]] — ecosystem infrastructure

Topics:
- [[internet finance and decision markets]]
