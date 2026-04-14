---
type: source
title: "P2P.me insider trading controversy resolved: proceeds to MetaDAO treasury, ICO extended with refund option"
author: "CoinTelegraph / CoinDesk / Pine Analytics"
url: https://cointelegraph.com/news/p2p-me-apologizes-prediction-bets
date: 2026-03-27
domain: internet-finance
secondary_domains: []
format: article
status: processed
processed_by: rio
processed_date: 2026-04-12
priority: medium
tags: [metadao, futarchy, insider-trading, p2p-me, governance, ico, manipulation-resistance]
extraction_model: "anthropic/claude-sonnet-4.5"
---

## Content

P2P.me insider trading controversy resolution (March 27 - April 5, 2026):

Timeline:
- P2P.me team placed ~$20,000 Polymarket bet on their own fundraising outcome 10 days before opening the ICO round publicly
- At the time, P2P.me had already secured an oral commitment of $3M from Multicoin Capital (not yet signed)
- P2P.me disclosed the trading on March 27, apologized, and announced it would route trading proceeds to the MetaDAO Treasury
- MetaDAO extended the ICO twice (March 30 and 31) with a refund window for investors
- MetaDAO governance voted: a buyback proposal passed after the refund window extension
- P2P.me adopted a "formal company policy" prohibiting future prediction market trading on own project outcomes

The ICO did raise approximately $500K in the end (from earlier session notes) — well below the $6M target, suggesting the insider trading disclosure significantly damaged investor confidence.

From Pine Analytics (session 18 data): The P2P.me case involved below-NAV token creation and a risk-free arbitrage for liquidation proposers. The mechanism allowed the buyback to pass even knowing about the insider trading.

Legal analysis: Some legal observers noted the $3M oral VC commitment could constitute "material non-public information" even absent signed documents, given P2P.me's knowledge of its own fundraising outlook. P2P.me disputed this, arguing the uncertainty of unsigned commitments made the outcome genuinely uncertain.

## Agent Notes

**Why this matters:** The resolution tests whether futarchy's self-policing capacity works. Result: MetaDAO governance passed the P2P.me buyback proposal AFTER the insider trading was disclosed. This means the governance mechanism processed the insider trading incident but did not punish the team — it allowed a favorable resolution (buyback vs. liquidation) despite the disclosure. The mechanism "worked" in the sense that a vote occurred, but it didn't punish the insider trading behavior.

**What surprised me:** The ICO ended up raising approximately $500K (from session 18 context), far below the $6M target. The insider trading disclosure appears to have functionally killed the fundraise even though the buyback proposal passed. This is market punishment working at the participant level (investors didn't fund), even if governance punishment didn't materialize (buyback passed).

**What I expected but didn't find:** Whether MetaDAO has since implemented any policy changes or vetting procedures to prevent future team-trading-on-ICO-outcome situations. The P2P.me case is a governance failure that was resolved at the market level, not the mechanism level.

**KB connections:**
- `futarchy-is-manipulation-resistant-because-attack-attempts-create-profitable-opportunities-for-arbitrageurs` — this case is in the KB's existing manipulation resistance claims; needs updating
- `conditional-decision-markets-are-structurally-biased-toward-selection-correlations-rather-than-causal-policy-effects` — the insider trading manipulation worked at the ICO level (Polymarket), not the governance level (MetaDAO)

**Extraction hints:** The distinction is important: the P2P.me insider trading happened on Polymarket (the ICO outcome prediction), not on MetaDAO's governance markets. The MetaDAO governance mechanism then processed the situation (buyback vote) separately. Two mechanisms, two outcomes. Polymarket mechanism exploited (team used nonpublic info). MetaDAO governance mechanism processed it but didn't punish. These are different claims.

**Context:** This thread is now largely resolved as of early April 2026. The P2P.me case is closed (buyback passed, ICO extended, team adopted policy). It won't generate new developments unless MetaDAO governance revisits it or a similar case emerges.

## Curator Notes

PRIMARY CONNECTION: `futarchy-is-manipulation-resistant-because-attack-attempts-create-profitable-opportunities-for-arbitrageurs`
WHY ARCHIVED: P2P.me case provides empirical evidence that ICO outcome prediction markets (Polymarket) are vulnerable to team insider trading, while MetaDAO governance processed but didn't punish the behavior; distinction between Polymarket manipulation and MetaDAO governance response is the key analytical point
EXTRACTION HINT: Write as two separate claims: (1) ICO outcome prediction markets are vulnerable to team insider trading using nonpublic VC commitment information; (2) futarchy governance passed a buyback proposal for an insider-trading team, suggesting the mechanism processes but doesn't automatically punish manipulation; these are different from the "attack creates arbitrage" manipulation resistance claim (which applies to token price markets, not ICO outcome prediction)
