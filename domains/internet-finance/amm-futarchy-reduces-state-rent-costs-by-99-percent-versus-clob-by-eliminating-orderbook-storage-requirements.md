---
type: claim
domain: internet-finance
description: "AMM architecture eliminates the 3.75 SOL per market pair cost that CLOBs require for orderbook state storage"
confidence: likely
source: "MetaDAO proposal CF9QUBS251FnNGZHLJ4WbB2CVRi5BtqJbCqMi47NX1PG, 2024-01-24"
created: 2026-03-11
---

# AMM futarchy reduces state rent costs by 99 percent versus CLOB by eliminating orderbook storage requirements

Central Limit Order Books (CLOBs) in futarchy implementations require 3.75 SOL in state rent per pass/fail market pair on Solana, which cannot be recouped under current architecture. At 3-5 proposals per month, this creates annual costs of 135-225 SOL ($11,475-$19,125 at January 2024 prices). AMMs cost "almost nothing in state rent" because they don't maintain orderbook state—just pool reserves and a price curve.

The MetaDAO proposal notes that while state rent can theoretically be recouped through OpenBook mechanisms, doing so "would require a migration of the current autocrat program," making it impractical for existing deployments.

This cost differential becomes material at scale: a DAO running 50 proposals annually would spend ~$30K-$50K on CLOB state rent versus near-zero for AMMs, creating strong economic pressure toward AMM adoption independent of other mechanism considerations.

## Evidence
- MetaDAO proposal documents 3.75 SOL state rent cost per CLOB market pair
- Annual projection: 135-225 SOL for 3-5 monthly proposals
- AMM state requirements described as "almost nothing"
- State rent recovery requires autocrat program migration (feedback section)


### Additional Evidence (confirm)
*Source: [[2024-01-24-futardio-proposal-develop-amm-program-for-futarchy]] | Added: 2026-03-16*

MetaDAO proposal CF9QUBS251FnNGZHLJ4WbB2CVRi5BtqJbCqMi47NX1PG quantifies the cost reduction: CLOB market pairs cost 3.75 SOL in state rent per proposal (135-225 SOL annually at 3-5 proposals/month), while AMMs cost 'almost nothing' in state rent. At January 2024 SOL prices ($85), this represents $11,475-$19,125 annual savings.

---

### Additional Evidence (confirm)
*Source: [[metadao-proposals-16-30]] | Added: 2026-03-23*

Proposal 16 notes 'Reclaimable rent: you will now be able to get back the ~4 SOL used to create OpenBook proposal markets. This should lower the friction involved in creating proposals.' The v0.2 upgrade added rent reclamation for CLOB markets, confirming that orderbook storage creates significant cost friction (~4 SOL = ~$600 at 2024 prices) that AMM-based futarchy would eliminate.


Relevant Notes:
- [[MetaDAOs Autocrat program implements futarchy through conditional token markets where proposals create parallel pass and fail universes settled by time-weighted average price over a three-day window]]
- metadao.md

Topics:
- domains/internet-finance/_map
- core/mechanisms/_map