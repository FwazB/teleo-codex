---
type: decision
entity_type: decision_market
name: "Omnipair: OMFG-003 — Migrate to V0.6"
domain: internet-finance
status: passed
parent_entity: "[[omnipair]]"
platform: "futardio"
proposer: "Rakka_sol"
proposal_url: "https://www.metadao.fi/projects/omnipair/proposal/3zsLbaVTYkJb7a4ETyxLeedemkrFkFi3MiJketcRNXDS"
proposal_date: 2026-02-16
resolution_date: 2026-02-19
category: "mechanism"
summary: "Migrate Omnipair liquidity from Raydium CPMM to MetaDAO v0.6 futarchyAMM (90%) + Meteora DAMM V2 (10%), enabling optimistic governance"
tracked_by: rio
created: 2026-03-24
source_archive: "inbox/archive/2026-02-16-futardio-proposal-omfg-003-migrate-to-v06.md"
related:
- "{'Omnipair': 'OMFG-001 — Increase Allowance to $50K/mo'}"
- "Omnipair: OMFG-001 — Increase Allowance to $50K/mo"
reweave_edges:
- "{'Omnipair': 'OMFG-001 — Increase Allowance to $50K/mo|related|2026-04-18'}"
- "Omnipair: OMFG-001 — Increase Allowance to $50K/mo|related|2026-04-19"
---

# Omnipair: OMFG-003 — Migrate to V0.6

## Summary
Migrated Omnipair's liquidity and DAO to MetaDAO v0.6 program. 100% of Raydium CPMM pool liquidity reallocated: 90% to OMFG/USDC futarchyAMM, 10% to Meteora DAMM V2. Introduces team-sponsored proposals (-300 bps threshold), community proposals (300 bps threshold), 1.5M OMFG base stake requirement, and optimistic governance (one-off expenses up to 3x spending limit with 3-day contestation period).

## Market Data
- **Outcome:** Passed
- **Proposal Account:** 3zsLbaVTYkJb7a4ETyxLeedemkrFkFi3MiJketcRNXDS
- **Duration:** 2026-02-16 to ~2026-02-19

## Significance
Demonstrates the standard v0.6 migration pattern for FaaS-launched projects. The optimistic governance feature (one-off expenses up to 3x spending limit, contestable within 3 days) introduces a new governance primitive balancing operational speed with market oversight.

## Relationship to KB
- [[omnipair]] — parent entity, governance upgrade
- [[metadao]] — v0.6 infrastructure provider

## Full Proposal Text

*Source: metadao.fi, tabled 2026-02-16. Proposer: Rakka_sol.*

Migrates Omnipair's liquidity and DAO to MetaDAO v0.6 program. 100% of Raydium CPMM pool liquidity withdrawn and reallocated: 90% to OMFG/USDC futarchyAMM, 10% to Meteora DAMM V2.

Configuration changes: team-sponsored proposals with -300 bps pass threshold, community proposals with 300 bps threshold, 1.5M OMFG base stake requirement. Accepts optimistic governance enabling one-off expenses up to 3x spending limit with 3-day contestation period. If contested, enters traditional proposal process.

Custom migration contract unwinding Raydium liquidity and initializing futarchyAMM + Meteora pool. New DAO address: s45fTDhkzKPMFbNmUXA3bJNdF92z5cbVvHdY8LpznWQ.