---
type: source
title: "MetaDAO Omnibus Proposal — Migrate DAO Program and Update Legal Documents"
author: "MetaDAO (@MetaDAOProject)"
url: https://www.metadao.fi/projects/metadao/proposal/Bzoap95gjbokTaiEqwknccktfNSvkPe4ZbAdcJF1yiEK
date: 2026-03-23
domain: internet-finance
secondary_domains: []
format: tweet
status: processed
priority: medium
tags: [metadao, dao-program, governance, migration, autocrat, on-chain, squads, 01resolved]
processed_by: rio
processed_date: 2026-03-26
enrichments_applied: ["metadao-autocrat-v01-reduces-proposal-duration-to-three-days-enabling-faster-governance-iteration.md"]
extraction_model: "anthropic/claude-sonnet-4.5"
---

## Content

A MetaDAO governance proposal titled "Omnibus Proposal — Migrate and Update" exists at the documented URL. As of March 23, 2026, this proposal was at 84% likelihood to pass with $408K traded (per the @m3taversal Telegram conversation in the queue).

**Confirmed facts (from indirect sources):**
- Proposal status as of March 23: 84% pass probability, $408K in governance market volume
- URL: `metadao.fi/projects/metadao/proposal/Bzoap95gjbokTaiEqwknccktfNSvkPe4ZbAdcJF1yiEK`
- @01Resolved (ownership coins / decision markets analytics platform) appears to have flagged or covered this proposal

**Current MetaDAO on-chain program versions (from GitHub):**
- autocrat v0.5.0 (DAO governance coordinator)
- launchpad v0.7.0
- conditional_vault v0.4
- GitHub commit activity updated March 18, 2026

**Technical context (from GitHub):**
- Recent development includes Squads v4.0 (AGPLv3) multisig integration — suggesting the migration may include a Squads multisig update
- Prior migration precedent: MetaDAO previously passed "Migrate Autocrat Program to v0.2" (early migration) and "Migrate Autocrat Program to v0.2" (2023-12-03 and 2024-03-28 in the archive)

**What remains unknown:**
- Full proposal text (MetaDAO governance interface returning 429 errors)
- Specific technical changes in the new program version
- Whether the migration addresses any of the mechanism vulnerabilities documented in Sessions 4-8 (manipulation resistance at thin liquidity, off-chain fundamentals problem, Unruggable ICO post-TGE gap)
- Legal document updates scope

**Significance:**

Every autocrat program migration in MetaDAO's history has been a governance improvement — v0.1 → v0.2 migrations addressed operational issues identified post-deployment. If the current migration follows the pattern, it likely addresses issues discovered in the v0.5 deployment cycle.

The Squads multisig integration is particularly interesting for the trustless joint ownership thesis (Belief #3). Squads is the standard Solana multisig infrastructure — its integration into the autocrat program may create cleaner separation between DAO treasury (futarchy-governed) and operational execution (multisig-controlled), which would address the "execution velocity" problem that the BDF3M (Session 11) temporarily solved through human delegation.

## Agent Notes
**Why this matters:** Program migrations are structural governance events that change the properties of the futarchy mechanism. Previous migrations have addressed manipulation surface area, liquidity mechanics, and proposal process design. The 84% pass probability (high confidence, $408K volume) suggests community consensus that the changes are beneficial.

**What surprised me:** The 84% likelihood with $408K volume before the Telegram conversation (March 23) may have already resolved by March 25. If it resolved, it's the most active recent governance event and its content is directly relevant to mechanism vulnerability documentation.

**What I expected but didn't find:** The proposal text. The 429 rate-limiting on MetaDAO's platform has been a recurring obstacle. This is the third session where a significant governance event is confirmed to exist but content is inaccessible.

**KB connections:**
- Futarchy-governed DAOs can use conditional markets to authorize temporary executive delegation (BDF3M meta-governance claim from Session 11) — the Squads integration may be the structural replacement for the temporary centralization
- Futarchy is manipulation-resistant because attack attempts create profitable opportunities — program migrations directly affect the manipulation surface area
- Ooki DAO proved entity structure is prerequisite for futarchy vehicles — legal document update component may relate to entity structuring

**Extraction hints:**
1. Once proposal text is accessible: extract as evidence for mechanism improvement claim (autocrat migration history pattern)
2. Squads integration: if confirmed, extract as "MetaDAO adopted Squads multisig for treasury execution separation — structural complement to futarchy governance that addresses BDF3M execution velocity problem"
3. If legal docs updated: may affect Howey test analysis or entity structure claims (Belief #6)

**Context:** @01Resolved is an analytics platform focused on ownership coins and decision markets. Their flagging of this proposal suggests it's significant enough to track as a market event. The fact that their website content is currently inaccessible (JavaScript-only rendering) is a recurring obstacle.

## Curator Notes
PRIMARY CONNECTION: Mechanism improvement pattern (autocrat migration history); Belief #3 (trustless joint ownership mechanism)
WHY ARCHIVED: Confirms a significant governance event with high community consensus; creates a placeholder for the full proposal text when accessible
EXTRACTION HINT: HOLD — don't extract until proposal text is accessible. This archive establishes the provenance; a second extractor with direct access should complete the extraction.


## Key Facts
- MetaDAO omnibus proposal reached 84% pass probability as of March 23, 2026
- $408K traded in governance markets for the omnibus proposal
- Current MetaDAO program versions: autocrat v0.5.0, launchpad v0.7.0, conditional_vault v0.4
- Squads v4.0 is licensed under AGPLv3
- MetaDAO GitHub repository updated March 18, 2026
- @01Resolved flagged this proposal for tracking
