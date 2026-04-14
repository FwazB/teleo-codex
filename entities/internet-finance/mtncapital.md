---
type: entity
entity_type: fund
name: "mtnCapital"
domain: internet-finance
status: liquidated
tracked_by: rio
created: 2026-03-20
last_updated: 2026-04-02
tags: [metadao-curated-launch, ownership-coin, futarchy, fund, liquidation]
token_symbol: "$MTN"
token_mint: "unknown"
parent: "[[metadao]]"
launch_platform: metadao-curated
launch_order: 1
launch_date: 2025-04
amount_raised: "$5,760,000"
built_on: ["Solana"]
handles: []
website: "https://v1.metadao.fi/mtncapital"
competitors: []
---

# mtnCapital

## Overview

Futarchy-governed investment fund — the first ownership coin launched through MetaDAO's curated launchpad. Created by mtndao, focused exclusively on Solana ecosystem investments. All capital allocation decisions governed through prediction markets rather than traditional DAO voting. Any $MTN holder could submit investment proposals, making deal sourcing fully permissionless.

## Investment Rationale (from raise)

The thesis was that futarchy-governed capital allocation would outperform traditional VC by removing gatekeepers from deal flow and using market-based decision-making instead of committee votes. The CoinDesk coverage quoted the founder claiming the fund would "outperform VCs." The mechanism: propose an investment → conditional markets price the outcome → capital deploys only if the market signals positive expected value.

## What Happened

The fund underperformed. DAO members initiated a futarchy proposal to liquidate in September 2025. The proposal passed despite team opposition — the market prices clearly supported unwinding. Funds were returned to MTN holders via a one-way redemption mechanism (redeem MTN for USDC, no fees). Redemption price: ~$0.604 per $MTN.

## Significance

mtnCapital is the **first empirical test of the unruggable ICO enforcement mechanism.** Three things it proved:

1. **Futarchy can force liquidation against team wishes.** The team opposed the wind-down but the market overruled them. This is the mechanism working as designed — investor protection without legal proceedings.

2. **NAV arbitrage is real.** Theia Research bought 297K $MTN at ~$0.485 (below NAV), voted for wind-down, redeemed at ~$0.604. Profit: ~$35K. This confirms the NAV floor is enforceable through market mechanics.

3. **Orderly unwinding is possible.** Capital returned, redemption mechanism worked, no rugpull. The process established the liquidation playbook that Ranger Finance later followed.

## Open Questions

- **Manipulation concerns.** @_Dean_Machine flagged potential exploitation "going as far back as the mtnCapital raise, trading, and redemption." He stated it's "very unlikely that the MetaDAO team is involved" but "very likely that someone has been taking advantage." Proposed fixes: fees on ICO commitments, restricted capital from newly funded wallets, wallet reputation systems.
- **Why did it underperform?** No detailed post-mortem published by the team. The mechanism proved the fund could be wound down — but the market never tested whether futarchy-governed allocation could outperform in a bull case.

## Timeline

- **2025-04** — Launched via MetaDAO curated ICO, raised ~$5.76M USDC (first-ever MetaDAO launch)
- **2025-04 to 2025-09** — Trading period. At times traded above NAV.
- **~2025-09** — Futarchy governance proposal to wind down passed despite team opposition. Capital returned at ~$0.604/MTN redemption rate. See [[mtncapital-wind-down]].
- **2025-09** — Theia Research profited ~$35K via NAV arbitrage
- **2025-11** — @_Dean_Machine flagged manipulation concerns
- **2026-01** — @AK47ven listed mtnCapital among 5/8 MetaDAO launches still green since launch
- **2026-03** — @donovanchoy cited mtnCapital as first in liquidation sequence: mtnCapital → Hurupay → Ranger

## Governance Activity

| Decision | Date | Outcome | Record |
|----------|------|---------|--------|
| Wind-down proposal | ~2025-09 | Passed (liquidation) | [[mtncapital-wind-down]] |

---

Relevant Notes:
- [[metadao]] — launch platform (curated ICO #1)
- [[ranger-finance]] — second project to be liquidated via futarchy
- [[futarchy is manipulation-resistant because attack attempts create profitable opportunities for arbitrageurs]] — mtnCapital NAV arbitrage supports this claim

Topics:
- [[internet finance and decision markets]]
