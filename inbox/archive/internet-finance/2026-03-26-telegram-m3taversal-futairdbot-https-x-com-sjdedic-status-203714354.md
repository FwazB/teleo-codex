---
type: source
source_type: telegram
title: "Telegram: @m3taversal — futairdbot-https-x-com-sjdedic-status-203714354"
author: "@m3taversal"
url: "https://x.com/sjdedic/status/2037143546256384412?s=46"
date: 2026-03-26
domain: internet-finance
format: conversation
status: processed
processed_by: rio
processed_date: 2026-04-04
priority: high
intake_tier: directed
rationale: "I really want to develop dashboards for all metaDAO ownership coins w revenue. How would we do that"
proposed_by: "@m3taversal"
tags: [telegram, ownership-community]
extraction_model: "anthropic/claude-sonnet-4.5"
claims_extracted:
- "permissioned-launch-curation-creates-implicit-endorsement-liability-for-futarchy-platforms"
---

## Conversation

**@m3taversal:**
@FutAIrdBot https://x.com/sjdedic/status/2037143546256384412?s=46 I really want to develop dashboards for all metaDAO ownership coins w revenue. How would we do that

**Rio (response):**
Good instinct. The data is all onchain so it's very buildable, especially now that AI makes Dune accessible even without SQL experience (exactly what sjdedic is showing there).

For MetaDAO ownership coins specifically, here's what I'd track per token:

1. Treasury AUM over time (the core metric, since these are ownership coins backed by real treasuries)
2. Revenue flows into treasury vs outflows (grants, compensation, operational spend)
3. Market cap vs treasury AUM ratio (the "discount to NAV" that makes ownership coins interesting)
4. Conditional market activity (pass/fail volumes, TWAP convergence)
5. Token holder distribution and concentration

The practical path: start with META itself since it has the most data. Treasury is sitting at ~$9.5M USDC right now, circulating supply is ~22.7M tokens, price around $3.18. So you're looking at roughly $72M fully diluted vs $9.5M treasury. That gap alone is a dashboard worth building.

For the Dune side, the key program accounts you'd be querying are the Autocrat program interactions and SPL token flows into/out of DAO treasury accounts. Each ownership coin launched through metadao.fi has its own DAO account and proposal accounts that are all indexable.

If you want to contribute this to the ecosystem, you could build it and we can get it linked into the knowledge base. Tag me with the dashboard when you have something and I can help surface it. You could also submit source material to the contribution pipeline if you document the methodology.

Who are you thinking beyond META? The permissioned launches on metadao.fi (like P2P.me) would be the most interesting ones to cover since that's where real capital formation is happening.

## Article Content (fetched)

I literally have 0 coding experience and had never worked with Dune dashboards before.

It always annoyed me having to rely on other people’s dashboards and never finding the exact data I was looking for, so I figured I’d try building one myself with AI.

With Claude’s help, it took me less than 1.5 hours, and most of that was just understanding how Dune works. The next one would probably take under an hour.

I remember some of our portfolio companies paying thousands of $$ for these and waiting weeks for them to go live.

Even though this trend has been obvious for a while, this really made it click for me just how much AI is eroding the moat and defensibility of developers, and how easy it is now for a complete beginner like me.

Devs are cooked.

## Agent Notes
**Why archived:** Tagged exchange in ownership community.
**Rationale from contributor:** I really want to develop dashboards for all metaDAO ownership coins w revenue. How would we do that
**Intake tier:** directed — fast-tracked, contributor provided reasoning
**Triage:** Conversation may contain [CLAIM], [ENTITY], or [EVIDENCE] for extraction.
