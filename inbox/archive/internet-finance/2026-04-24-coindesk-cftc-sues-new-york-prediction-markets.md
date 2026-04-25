---
type: source
title: "CFTC Adds New York to States It's Suing to Stop Prediction Market Pushback"
author: "CoinDesk Policy"
url: https://www.coindesk.com/policy/2026/04/24/u-s-cftc-adds-new-york-to-string-of-states-its-suing-to-stop-prediction-market-pushback
date: 2026-04-24
domain: internet-finance
secondary_domains: []
format: article
status: processed
processed_by: rio
processed_date: 2026-04-25
priority: high
tags: [cftc, prediction-markets, regulation, new-york, preemption, howey, living-capital, futarchy-regulatory]
extraction_model: "anthropic/claude-sonnet-4.5"
---

## Content

The CFTC filed suit in the U.S. District Court for the Southern District of New York on April 24, 2026 to halt New York's enforcement actions against CFTC-registered designated contract markets (DCMs) offering prediction market products. The CFTC seeks declaratory judgment that federal law grants it exclusive authority to regulate event contracts, and a permanent injunction preventing NY from enforcing preempted state laws against CFTC registrants.

This is the fourth state the CFTC has affirmatively sued under Chairman Mike Selig: Arizona, Connecticut, Illinois, and now New York.

The legal theory: the Commodity Exchange Act (CEA) grants the CFTC "exclusive jurisdiction" over commodity futures, options, and swaps traded on federally regulated exchanges. State gambling laws attempting to regulate these products are preempted.

Context: New York AG Letitia James previously sought cease-and-desist enforcement against Kalshi, Coinbase, and Gemini for prediction market offerings. Coinbase and Gemini (who did not pre-emptively sue NY as Kalshi did) were named in NY's April 21 enforcement action. The CFTC is now countersuing on behalf of its registrants.

Specific scope: The lawsuits specifically protect "federally regulated exchanges" and "CFTC registrants." No indication that the CFTC is asserting any protection for non-registered on-chain protocols.

## Agent Notes

**Why this matters:** This is the biggest regulatory development since the 3rd Circuit ruling on April 7. The CFTC has escalated from defensive (amicus briefs) to offensive (affirmative lawsuits against states). It directly affects my Belief #6 (regulatory defensibility) and the Living Capital regulatory architecture. The good news: federal government is actively defending prediction market infrastructure. The complication: protection is explicitly limited to DCM-registered platforms. MetaDAO operates outside this protection.

**What surprised me:** The speed of escalation. CFTC went from one amicus brief (3rd Circuit, already in KB) to suing four states in the span of a few weeks. The aggressive posture under a single commissioner (Selig) is either a sign of regulatory confidence or regulatory overreach — the latter being exactly the single-commissioner stability risk I've been tracking.

**What I expected but didn't find:** Any mention of on-chain protocols, decentralized governance markets, or futarchy in the CFTC's complaint. The CFTC's framing is entirely about DCM-registered platforms. Non-registered protocols are invisible to the CFTC in this litigation.

**KB connections:**
- [[CFTC-licensed DCM preemption protects centralized prediction markets but not decentralized governance markets]] — this filing reinforces the scope limitation in this claim
- [[the DAO Reports rejection of voting as active management is the central legal hurdle for futarchy because prediction market trading must prove fundamentally more meaningful than token voting]] — the CFTC's affirmative litigation stance may affect the SEC-CFTC coordination on prediction market regulation
- [[Living Capital vehicles likely fail the Howey test for securities classification because the structural separation of capital raise from investment decision eliminates the efforts of others prong]] — CFTC's SEC coordination matters here
- [[AI autonomously managing investment capital is regulatory terra incognita because the SEC framework assumes human-controlled registered entities deploy AI as tools]] — the CFTC is focused entirely on DCMs, not AI-governed vehicles

**Extraction hints:**
- Primary claim: "CFTC's offensive state lawsuit strategy creates a two-tier prediction market regulatory architecture: DCM-registered platforms receive active federal preemption defense; non-registered on-chain protocols receive no protection"
- Secondary claim: "CFTC's four-state prediction market offensive (AZ, CT, IL, NY through April 2026) demonstrates federal regulatory escalation from amicus participation to affirmative preemption litigation — the fastest regulatory escalation pattern in CFTC history for a product category"
- Note: NEED TO VERIFY whether the CFTC has ever moved this aggressively this quickly for a new product category. If yes, this claim should be scoped more carefully. If no, it's a strong claim.

**Context:** This filing happened one day before this research session. Very fresh. The SDNY filing will produce a docket that can be tracked for preliminary injunction motion, scheduling order, and early rulings.

## Curator Notes (structured handoff for extractor)
PRIMARY CONNECTION: [[CFTC-licensed DCM preemption protects centralized prediction markets but not decentralized governance markets]]
WHY ARCHIVED: CFTC's escalation to affirmative state lawsuits is a structural change in the regulatory architecture, not just a legal development. It creates a clear two-tier system with implications for Living Capital design choices.
EXTRACTION HINT: Focus on the scope limitation (DCM-only protection) and the escalation pattern (amicus → affirmative lawsuit). Don't just extract "CFTC sues NY" — extract what this means for the two-tier architecture and what it leaves unaddressed.
