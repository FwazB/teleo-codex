---
name: "OmniPair"
ticker: "$OMFG"
type: entity
subtype: ownership-coin
domain: internet-finance
status: active
launch_platform: metadao-curated
launch_date: "2025-H2"

raise:
  target_usd: 300000
  amount_raised_usd: 1118102
  amount_committed_usd: 5500000
  oversubscription_ratio: 5.0
  initial_token_price_usd: 0.1118

operations:
  monthly_allowance_usd: 50000

chain:
  token_mint: "omfgRBnxHsNJh6YeGbGAmWenNkenzsXyBXm3WDhmeta"
  network: solana
  market_cap_usd: null
  price_usd: null
  circulating_supply: null
  total_supply: null
  treasury_multisig: "8s6Jdoh7tgUqmU3D2EmpNJHSvuN5U4NybpLAdsiMitwB"
  treasury_multisig_usd: null
  lp_pools:
    - dex: futarchy-amm
      address: "s45fTDhkzKPMFbNmUXA3bJNdF92z5cbVvHdY8LpznWQ"
    - dex: meteora
      address: "BiNnErm2VDkbKGiABj9ZRUjybz879NhH2heeWE7m5M6d"
    - dex: meteora
      address: "JBFvVa5nVLjR3tsDqQwa7ZYBBVceDebQSr6DoCPqwRf8"
    - dex: raydium
      address: "2WNhaB6TPyZ3ynJjAUM4ZZ1Hdeep8FJ3A76FjGjTVjjS"
  equity_value_usd: null
  data_updated: null

holders:
  - name: "Community (futarchy participants)"
    role: "early"
    estimated_pct: null

traction:
  revenue_monthly_usd: null
  customers: null
  key_metrics:
    - "Mainnet launched Feb 16, 2026 (borrowing enabled)"
    - "Audited by Offside Labs + Ackee Blockchain Security (64K USDC)"
    - "4 governance proposals completed on MetaDAO"

liquidation:
  date: null
  return_per_dollar: null
  reason: null

tracked_by: rio
---

# OmniPair

OmniPair is a generalized AMM with permissionless margin on Solana, enabling synthetic leverage loops where users borrow USDC against collateral and repost as collateral for leveraged positions. Raised $1.1M through MetaDAO's curated ICO with 5x oversubscription after founder @rakka_sol ran a 3-week roadshow. Notable as the first futarchy-governed permissionless market creation mechanism in production — borrowing went live on mainnet February 16, 2026.

## Gaps

- Treasury multisig address unknown
- Current market cap, price, and supply data needed (auto-fetch will populate)
- Revenue and user metrics not documented
- Monthly allowance discrepancy: MetaDAO launchpad page shows $10K/month, spreadsheet says $50K — needs verification

## Timeline

- **2025-H2** — Raised $1.1M on MetaDAO in 4 days after 3-week roadshow (5x oversubscribed)
- **2025-10-31** — Allocated 64K USDC for dual audit (Offside Labs + Ackee Blockchain Security)
- **2026-02-16** — Mainnet launch: borrowing enabled, leveraged longs staged
- **2026-04** — 4 governance proposals completed via MetaDAO futarchy

---

Relevant Notes:
- [[metadao]] — launch platform
- [[rakka]] — founder

Topics:
- [[maps/internet finance and decision markets]]
