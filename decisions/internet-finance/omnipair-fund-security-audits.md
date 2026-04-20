---
type: decision
entity_type: decision_market
name: "Omnipair: OMFG-002 — Fund Security Audits"
domain: internet-finance
status: passed
parent_entity: "[[omnipair]]"
platform: "futardio"
proposer: "Rakka_sol"
proposal_url: "https://www.metadao.fi/projects/omnipair/proposal/Eo4WZMiU6UHwxDh3Tn6ygX5Pmr5xMWeR1bYL1CSqhY1j"
proposal_date: 2025-10-31
resolution_date: 2025-11-03
category: "operations"
summary: "Allocate 64,000 USDC for two-part security audit: Offside Labs (manual review) + Ackee Blockchain Security (fuzzing)"
tracked_by: rio
created: 2026-03-24
source_archive: "inbox/archive/2025-10-31-futardio-proposal-omfg-002-fund-omnipair-security-audits.md"
related:
- "{'Omnipair': 'OMFG-001 — Increase Allowance to $50K/mo'}"
- "Omnipair: OMFG-001 — Increase Allowance to $50K/mo"
- "Omnipair: OMFG-004 — Strategic Ecosystem Investment"
reweave_edges:
- "{'Omnipair': 'OMFG-001 — Increase Allowance to $50K/mo|related|2026-04-18'}"
- "Omnipair: OMFG-001 — Increase Allowance to $50K/mo|related|2026-04-19"
- "Omnipair: OMFG-004 — Strategic Ecosystem Investment|related|2026-04-19"
- "Umbra: UMBRA-001 — Fund Security Audits|supports|2026-04-20"
supports:
- "Umbra: UMBRA-001 — Fund Security Audits"
---

# Omnipair: OMFG-002 — Fund Security Audits

## Summary
Omnipair allocated 64,000 USDC for a two-part audit before public launch. Offside Labs (past clients: Jupiter, Jito, Kamino, Meteora, MetaDAO) conducts a full manual line-by-line review. Ackee Blockchain Security (creators of Solana's Trident fuzzer) performs guided fuzzing and integration tests. Timeline: 2 weeks for first report, 3-5 weeks total including remediation. All audits invoiced to Omnipair DAO LLC.

## Market Data
- **Outcome:** Passed
- **Proposal Account:** Eo4WZMiU6UHwxDh3Tn6ygX5Pmr5xMWeR1bYL1CSqhY1j
- **Duration:** 2025-10-31 to ~2025-11-03
- **Budget:** 64,000 USDC (2 tranches: initiation + completion)

## Significance
Demonstrates futarchy-governed security spending where the market validates audit vendor selection and budget. Notable that 9 audit quotations were reviewed and shared publicly for DAO transparency — a level of procurement diligence unusual for early-stage protocols.

## Relationship to KB
- [[omnipair]] — parent entity, pre-launch security
- [[futardio]] — governance platform

## Full Proposal Text

*Source: metadao.fi, tabled 2025-10-31. Proposer: Rakka_sol. Requested: 64,000 USDC.*

After reviewing 9 audit quotations, selected Offside Labs and Ackee Blockchain Security for two-part audit:

**Offside Labs:** Deep manual audit for Solana programs. Past clients: Jupiter, 1inch, Jito, Kamino, Meteora, MetaDAO. Full line-by-line review of Omnipair's on-chain code.

**Ackee Blockchain Security:** Leading security firm focused on advanced fuzz testing (creators of Solana's Trident fuzzer). Guided fuzzing and integration tests.

Timeline: 2 weeks for first report, followed by remediation and final report (3-5 weeks total). Disbursement: 2 tranches. Progress updates every 14 days. All audits invoiced to Omnipair DAO LLC.