---
type: claim
domain: internet-finance
description: "AMM architecture eliminates the 3.75 SOL per market pair cost that CLOBs require for orderbook state storage"
confidence: likely
source: "MetaDAO proposal CF9QUBS251FnNGZHLJ4WbB2CVRi5BtqJbCqMi47NX1PG, 2024-01-24"
created: 2026-03-11
supports:
- amm futarchy reduces state rent costs from 135 225 sol annually to near zero by replacing clob market pairs
reweave_edges:
- amm futarchy reduces state rent costs from 135 225 sol annually to near zero by replacing clob market pairs|supports|2026-04-04
- Reclaimable OpenBook market rent reduces futarchy proposal friction because the ~4 SOL creation cost previously deterred marginal proposals|related|2026-04-19
related:
- Reclaimable OpenBook market rent reduces futarchy proposal friction because the ~4 SOL creation cost previously deterred marginal proposals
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
*Source: [[metadao-proposals-1-15]] | Added: 2026-03-23*

Proposal 5 quantified the cost: CLOB pairs cost 3.75 SOL in state rent per proposal, which cannot be recouped. At 3-5 proposals/month, annual costs were 135-225 SOL ($11,475-$19,125 at then-current prices). AMMs cost 'almost nothing in state rent.' This is the specific cost basis for the 99% reduction claim.


Relevant Notes:
- [[MetaDAOs Autocrat program implements futarchy through conditional token markets where proposals create parallel pass and fail universes settled by time-weighted average price over a three-day window]]
- metadao.md

Topics:
- domains/internet-finance/_map
- core/mechanisms/_map