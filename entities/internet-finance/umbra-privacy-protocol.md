---
name: "Umbra"
ticker: "$UMBRA"
type: entity
subtype: ownership-coin
domain: internet-finance
status: active
launch_platform: metadao-curated
launch_date: "2025-10-06"

raise:
  target_usd: 750000
  amount_raised_usd: 3000000
  amount_committed_usd: 154900000
  oversubscription_ratio: 206.0
  initial_token_price_usd: 0.30

operations:
  monthly_allowance_usd: 100000

chain:
  token_mint: "PRVT6TB7uss3FrUd2D9xs2zqDBsa3GbMJMwCQsgmeta"
  network: solana
  market_cap_usd: null
  price_usd: null
  circulating_supply: 15000000
  total_supply: null
  treasury_multisig: "6VsC8PuKkXm5xo54c2vbrAaSfQipkpGHqNuKTxXFySx6"
  treasury_multisig_usd: null
  lp_pools:
    - dex: futarchy-amm
      address: "BLkBSE96kQys7SrMioKxeMiVbeo4Ckk2Y4n1JphKxYnv"
    - dex: meteora
      address: "7dVri3qjYD3uobSZL3Zth8vSCgU6r6R2nvFsh7uVfDte"
    - dex: meteora
      address: "D49HwsVnGNy16K3N7dFmcFEGQJZFKfxo3gWnGY5Kkc4K"
  vesting_wallets:
    - address: "3kX3EWm9iPB6oxFS2NJ71L6v5wzFZ8rQMEG6HC8QHJtF"
      label: "team-vesting"
  equity_value_usd: null
  data_updated: null

holders: []

traction:
  revenue_monthly_usd: null
  customers: null
  key_metrics:
    - "8x peak / 3x current vs ICO price (as of Jan 2026)"
    - "98% of committed capital refunded ($151.9M)"
    - "Sub-90s settlement, <1/1000 fraud rate"

liquidation:
  date: null
  return_per_dollar: null
  reason: null

tracked_by: rio
supports:
- "Umbra: Futardio ICO Launch"
related:
- "Umbra: Road to Mainnet — Operational Expansion"
reweave_edges:
- "Umbra: Futardio ICO Launch|supports|2026-04-20"
- "Umbra: Road to Mainnet — Operational Expansion|related|2026-04-20"
---

# Umbra

Umbra is a privacy protocol on Solana enabling shielded transactions, private swaps, and anonymous asset management using zero-knowledge proofs. Holds the record for highest MetaDAO oversubscription at 206x ($154.9M committed against a $750K target, raised $3M final). Led by @kru_tweets with contributors @losingw0nder, @josh_trader19, @0xSn0wMan, @lare888.

## Product Features

- **Auto-Claim Anonymity:** Automatic privacy preservation during fund receipt
- **Distress Mode:** Decoy interface for physical security situations
- **Hidden Browser UI:** Prevents accidental exposure
- **Private Swaps:** Token swaps without visible on-chain trail (40-50 second average)
- **Compliance Integration:** Built-in Range compliance for regulatory adherence
- **SDK:** Open SDK at sdk.umbraprivacy.com for third-party integration

## Technical Architecture

- Zero-knowledge proof technology for private computation
- Cross-platform: iOS (TestFlight), Android, Chrome Extension, web app
- Four initial liquidity pools: $UMBRA, $SOL, $USDC, $USDT
- At launch: $0.42 price, $1.8M treasury AUM, ~15M circulating supply

## Gaps

- Treasury multisig address unknown
- Current market cap and price data needed
- Total supply not confirmed
- LP pool addresses needed
- Revenue metrics not documented

## Timeline

- **2025-Q1** — Private mainnet beta testing
- **2025-03-26** — Public mainnet launch (TestFlight v2.2.2 Build 16)
- **2025-10-06 to 2025-10-10** — MetaDAO ICO: $750K target, $154.9M committed, $3M raised (206x oversubscribed)
- **2025-Q2** — Android/web rollout, swap optimization

---

Relevant Notes:
- [[metadao]] — launch platform

Topics:
- [[maps/internet finance and decision markets]]