---
type: source
title: "Futardio: OMFG-003 Migrate To V0.6"
author: "futard.io"
url: "https://www.metadao.fi/projects/omnipair/proposal/3zsLbaVTYkJb7a4ETyxLeedemkrFkFi3MiJketcRNXDS"
date: 2026-02-16
domain: internet-finance
format: data
status: processed
tags: [futarchy, solana, governance, omnipair]
event_type: proposal
derived_items:
  - "decisions/internet-finance/omnipair-migrate-to-v06.md"
---

## Proposal Details
- Project: Omnipair
- Proposal: OMFG-003 Migrate To V0.6
- Status: Passed
- Created: 2026-02-16
- URL: https://www.metadao.fi/projects/omnipair/proposal/3zsLbaVTYkJb7a4ETyxLeedemkrFkFi3MiJketcRNXDS
- Description: If passed, this proposal migrates Omnipair's liquidity and DAO to the MetaDAO v0.6 program.

## Content

**Proposer:** @rakka\_sol

**Action:** Liquidity migration

**Purpose:** Governance alignment

### **Summary**

If passed, this proposal migrates Omnipair's liquidity and DAO to the MetaDAO v0.6 program.

100% of liquidity currently held in the [Raydium CPMM pool](https://solscan.io/account/2WNhaB6TPyZ3ynJjAUM4ZZ1Hdeep8FJ3A76FjGjTVjjS) will be withdrawn and reallocated: 90% to an OMFG/USDC futarchyAMM pool, and 10% to a Meteora DAMM V2 pool.

### **Details**

At the time of Omnipair’s token launch, the futarchyAMM had not yet been deployed and its liquidity was established on Raydium. The proposed migration brings Omnipair’s governance structure fully up-to-date. 

The migration to a new DAO carries with it the following configuration changes:

- A team address for use in protocol team-sponsored proposals  
- Team-sponsored proposals with a negative pass threshold of \-300 bps  
- Community-driven proposals with a 300 bps pass threshold  
- Base stake requirement of 1.5M OMFG tokens

It also accepts the upcoming program update which allows for optimistic governance, enabling one-off expenses up to 3x the spending limit to be enqueued and executed after a 3-day contestation period. 

If contested, the transfer enters the traditional proposal process as a team-sponsored proposal.

### **Execution**

This proposal has a custom migration contract you can review the source code for [here](https://github.com/metaDAOproject/programs/pull/426/changes). It will unwind the liquidity on Raydium and initialize the futarchyAMM as well as set up the Meteora pool and transfer USDC funds from the existing Squads to the new DAO Squads.

Pool address: 2WNhaB6TPyZ3ynJjAUM4ZZ1Hdeep8FJ3A76FjGjTVjjS

New DAO address: s45fTDhkzKPMFbNmUXA3bJNdF92z5cbVvHdY8LpznWQ

FutarchyAMM address: s45fTDhkzKPMFbNmUXA3bJNdF92z5cbVvHdY8LpznWQ

**Why Now**

As Omnipair enters its post-launch phase, this migration aligns our liquidity and governance with the most up-to-date infrastructure and ensures efficient decision-making going forward.



## Raw Data

- Proposal account: `3zsLbaVTYkJb7a4ETyxLeedemkrFkFi3MiJketcRNXDS`
- Proposal number: 3
- DAO account: `B3AufDZCDtQN8JxZgJ5bSDZaiKCF4vtw7ynN9tuR9pXN`
- Proposer: `proPaC9tVZEsmgDtNhx15e7nSpoojtPD3H9h4GqSqB2`
- Autocrat version: 0.5
