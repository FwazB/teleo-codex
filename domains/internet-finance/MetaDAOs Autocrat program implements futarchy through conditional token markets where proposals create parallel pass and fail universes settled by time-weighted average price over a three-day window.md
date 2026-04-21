---
description: The on-chain governance mechanism -- anyone stakes 500K META to create a proposal that splits tokens into conditional pass/fail variants traded in parallel AMMs with TWAP-based settlement at a 1.5 percent threshold
type: analysis
domain: internet-finance
created: 2026-03-04
confidence: likely
source: "MetaDAO Founder/Operator Legal Pack, Solomon Labs governance docs, MetaDAO Terms of Service, inbox research files"
supports:
- "MetaDAO: Migrate Autocrat Program to v0.2"
reweave_edges:
- "MetaDAO: Migrate Autocrat Program to v0.2|supports|2026-04-19"
---

# MetaDAOs Autocrat program implements futarchy through conditional token markets where proposals create parallel pass and fail universes settled by time-weighted average price over a three-day window

Autocrat is MetaDAO's core governance program on Solana -- the on-chain implementation of futarchy that makes market-tested governance concrete rather than theoretical. Understanding how it works mechanically is essential because this is the mechanism through which Living Capital vehicles would govern investment decisions.

**Proposal lifecycle:**
1. **Creation.** Anyone can create a proposal by staking 500K META tokens (the project's governance token). This stake functions as an anti-spam filter -- high enough to prevent trivial proposals, but refunded with meaningful participation. The stake threshold creates a permissionless attention market: [[agents create dozens of proposals but only those attracting minimum stake become live futarchic decisions creating a permissionless attention market for capital formation]].

2. **Conditional token minting.** When a proposal is created, the conditional vault splits the project's base tokens into two variants: pass tokens (pMETA) and fail tokens (fMETA). Each holder's tokens are split equally into both conditional sets. This is the mechanism that creates "parallel universes" -- one where the proposal passes and one where it fails.

3. **Trading window.** Two parallel AMMs open: one for pass tokens, one for fail tokens. Traders express beliefs about whether the proposal should pass by trading in these conditional markets. If you believe the proposal will increase token value, you buy pass tokens and sell fail tokens. If you believe it will decrease value, you do the reverse. The trading happens over a 3-day decision window.

4. **TWAP settlement.** At the end of the decision window, a time-weighted average price (TWAP) is calculated for both markets. The lagging TWAP prevents last-minute manipulation by weighting prices over the full window rather than using the final spot price.

5. **Threshold comparison.** If the pass TWAP exceeds the fail TWAP by 1.5% or more, the proposal passes. If the fail TWAP exceeds the pass TWAP by 1.5%, the proposal fails. Ties default to the status quo (fail). The threshold prevents trivially close decisions from producing unstable outcomes.

6. **Settlement.** The winning conditional tokens become redeemable for the underlying base tokens. The losing conditional tokens become worthless. Holders who bet correctly profit. Holders who bet incorrectly lose. This is the skin-in-the-game mechanism that makes futarchy different from voting -- wrong beliefs cost money.

**The buyout mechanic is the critical innovation.** Since [[futarchy enables trustless joint ownership by forcing dissenters to be bought out through pass markets]], opponents of a proposal sell in the pass market, forcing supporters to buy their tokens at market price. This creates minority protection through economic mechanism rather than legal enforcement. If a treasury spending proposal would destroy value, rational holders sell pass tokens, driving down the pass TWAP, and the proposal fails. Extraction attempts become self-defeating because the market prices in the extraction.

**Why TWAP over spot price.** Spot prices can be manipulated by large orders placed just before settlement. TWAP distributes the price signal over the entire decision window, making manipulation exponentially more expensive -- you'd need to maintain a manipulated price for three full days, not just one moment. This connects to why [[futarchy is manipulation-resistant because attack attempts create profitable opportunities for arbitrageurs]]: sustained price distortion creates sustained arbitrage opportunities.

**On-chain program details (as of March 2026):**
- Autocrat v0 (original): `meta3cxKzFBmWYgCVozmvCQAS3y9b3fGxrG9HkHL7Wi`
- Conditional Vault v0: `vaU1tVLj8RFk7mNj1BxqgAsMKKaL8UvEUHvU3tdbZPe`
- Autocrat v0.5: `auToUr3CQza3D4qreT6Std2MTomfzvrEeCC5qh7ivW5`
- Futarchy v0.6: `FUTARELBfJfQ8RDGhg1wdhddq1odMAJUePHFuBYfUxKq`
- TypeScript SDK: `@metadaoproject/futarchy-sdk` (FutarchyRPCClient with fetchAllDaos(), fetchProposals(), token balance queries)
- GitHub: github.com/metaDAOproject/programs (AGPLv3 license)

**Conditional vault mechanics.** Each proposal creates two vaults -- a base vault (DAO token, e.g. META) and a quote vault (USDC). When tokens are deposited, holders receive two conditional token types: conditional-on-finalize (redeemable if proposal passes) and conditional-on-revert (redeemable if proposal fails). This is how "parallel universes" are implemented on an irreversible blockchain -- Solana cannot revert finalized transactions, so conditional tokens simulate reversal by splitting value into pass/fail variants that settle based on outcome. After settlement, the winning conditional tokens are redeemable 1:1 for underlying tokens; losing conditional tokens become worthless.

**TWAP oracle -- lagging price, not raw price.** MetaDAO uses a special "lagging price TWAP" where the number fed into the TWAP is not the raw market price but an approximation that can only move by a bounded amount per update. MetaDAO's specific configuration: first observation $500, max change per update $5. The recommendation for new DAOs is 1-5% of spot price per minute. This bounded movement means a flash crash or spike only moves the TWAP observation by the max step size per update, requiring sustained price distortion over the full 3-day window to manipulate the outcome. The cost of manipulation scales linearly with window length but the potential profit from a single manipulated proposal is bounded.

**Execution is immediate.** After the 3-day trading window, anyone can trigger finalization. Autocrat checks the TWAP comparison, and if pass exceeds fail by the threshold, it finalizes the pass market, reverts the fail market, and allows the embedded SVM instruction to execute immediately -- no additional timelock. This makes governance decisions fast-executing once market consensus is established.

**NAV floor protection.** At ICO launch, market cap equals Net Asset Value (the USDC in treasury). If price trades below NAV for a meaningful period, anyone can raise a proposal to return USDC to tokenholders -- creating a structural floor. This is why the ICOs are "unruggable": the treasury cannot be drained without market approval, and trading below NAV triggers rational proposals to return capital.

**Current parameters (may vary by project):**
- Anti-spam stake: 500K tokens (project-specific)
- Decision window: 3 days
- Pass/fail threshold: 1.5% (some sources report 3%)
- Settlement: Lagging TWAP
- Default on ties: Fail (status quo)

**Limitations.** [[MetaDAOs futarchy implementation shows limited trading volume in uncontested decisions]] -- when proposals are clearly good or clearly bad, few traders participate because the expected profit from trading in a consensus market is near zero. This is a structural feature, not a bug: contested decisions get more participation precisely because they're uncertain, which is when you most need information aggregation. But it does mean uncontested proposals can pass or fail with very thin markets, making the TWAP potentially noisy.


### Additional Evidence (extend)
*Source: [[2025-03-28-futardio-proposal-should-sanctum-build-a-sanctum-mobile-app-wonder]] | Added: 2026-03-11 | Extractor: anthropic/claude-sonnet-4.5*

Sanctum's Wonder proposal (2frDGSg1frwBeh3bc6R7XKR2wckyMTt6pGXLGLPgoota, created 2025-03-28, completed 2025-03-31) represents the first major test of Autocrat futarchy for strategic product direction rather than treasury operations. The team explicitly stated: 'Even though this is not a proposal that involves community CLOUD funds, this is going to be the largest product decision ever made by the Sanctum team, so we want to put it up to governance vote.' The proposal to build a consumer mobile app (Wonder) with automatic yield optimization, gasless transfers, and curated project participation failed despite team conviction backed by market comparables (Phantom $3B valuation, Jupiter $1.7B market cap, MetaMask $320M swap fees). This demonstrates Autocrat's capacity to govern strategic pivots beyond operational decisions, though the failure raises questions about whether futarchy markets discount consumer product risk or disagreed with the user segmentation thesis.


### Additional Evidence (extend)
*Source: [[2024-06-22-futardio-proposal-thailanddao-event-promotion-to-boost-deans-list-dao-engageme]] | Added: 2026-03-15 | Extractor: anthropic/claude-sonnet-4.5*

Dean's List DAO proposal (DgXa6gy7nAFFWe8VDkiReQYhqe1JSYQCJWUBV8Mm6aM) used Autocrat v0.3 with 3-day trading period and 3% TWAP threshold. Proposal completed 2024-06-25 with failed status. This provides concrete implementation data: small DAOs (FDV $123K) can deploy Autocrat with custom TWAP thresholds (3% vs. typical higher thresholds), but low absolute dollar amounts may be insufficient to attract trader participation even when percentage returns are favorable.


### Additional Evidence (extend)
*Source: [[2023-12-03-futardio-proposal-migrate-autocrat-program-to-v01]] | Added: 2026-03-15*

Autocrat v0.1 made the three-day window configurable rather than hardcoded, with the proposer stating it was 'most importantly' designed to 'allow for quicker feedback loops.' The proposal passed with 990K META migrated, demonstrating community acceptance of parameterized proposal duration.


### Additional Evidence (confirm)
*Source: [[2024-07-04-futardio-proposal-proposal-3]] | Added: 2026-03-15*

Proposal #3 on MetaDAO (account EXehk1u3qUJZSxJ4X3nHsiTocRhzwq3eQAa6WKxeJ8Xs) ran on Autocrat version 0.3, created 2024-07-04, and completed/ended 2024-07-08 - confirming the four-day operational window (proposal creation plus three-day settlement period) specified in the mechanism design.


### Additional Evidence (confirm)
*Source: [[2025-03-05-futardio-proposal-proposal-1]] | Added: 2026-03-15*

Production deployment data from futard.io shows Proposal #1 on DAO account De8YzDKudqgeJXqq6i7q82AgxxrQ1JXXfMgouQuPyhY using Autocrat version 0.3, with proposal created, ended, and completed all on 2025-03-05. This confirms operational use of the Autocrat v0.3 implementation in live governance.


### Additional Evidence (confirm)
*Source: [[2024-12-02-futardio-proposal-approve-deans-list-treasury-management]] | Added: 2026-03-15*

Dean's List DAO treasury proposal required TWAP > 3% for passage, with the proposal arguing potential 5-20% FDV increase from de-risking would exceed this threshold. Proposal completed December 5, 2024 after 3-day duration.


### Additional Evidence (extend)
*Source: [[2025-02-10-futardio-proposal-addy-dao-proposal]] | Added: 2026-03-16*

Addy DAO proposal 16 explicitly instructs 'Do NOT TRADE' during testing phase, revealing that futarchy implementations require operational testing modes where the market mechanism is deliberately disabled. This suggests production futarchy systems need dual-track proposal types: live governance proposals with active markets and testing proposals with frozen markets.

---

### Additional Evidence (extend)
*Source: [[2026-03-23-x-research-metadao-governance-proposal]] | Added: 2026-03-24*

@LauncherEco working on adding 'MetaDAO-style multi-outcome futarchy to Moloch.sol as an autonomous governance mechanism' indicates the Autocrat architecture is being adapted to Ethereum governance frameworks, expanding beyond Solana.


Relevant Notes:
- [[futarchy enables trustless joint ownership by forcing dissenters to be bought out through pass markets]] -- the economic mechanism for minority protection
- [[futarchy is manipulation-resistant because attack attempts create profitable opportunities for arbitrageurs]] -- why TWAP settlement makes manipulation expensive
- [[MetaDAOs futarchy implementation shows limited trading volume in uncontested decisions]] -- the participation challenge in consensus scenarios
- [[agents create dozens of proposals but only those attracting minimum stake become live futarchic decisions creating a permissionless attention market for capital formation]] -- the proposal filtering this mechanism enables
- [[STAMP replaces SAFE plus token warrant by adding futarchy-governed treasury spending allowances that prevent the extraction problem that killed legacy ICOs]] -- the investment instrument that integrates with this governance mechanism
- [[MetaDAOs Cayman SPC houses all launched projects as ring-fenced SegCos under a single entity with MetaDAO LLC as sole Director]] -- the legal entity governed by this mechanism

Topics:
- [[maps/internet finance and decision markets]]