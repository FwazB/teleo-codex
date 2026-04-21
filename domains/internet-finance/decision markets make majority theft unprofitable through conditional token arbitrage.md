---
description: The futarchy mechanism forces would-be attackers to either buy worthless pass tokens above fair value or sell fail tokens below fair value
type: framework
domain: internet-finance
created: 2026-02-16
source: "Heavey, Futarchy as Trustless Joint Ownership (2024)"
confidence: proven
tradition: "futarchy, mechanism design, DAO governance"
related:
- DeFi insurance hybrid claims assessment routes clear exploits to automation and ambiguous disputes to governance, resolving the speed-fairness tradeoff
- MetaDAO futarchy has a perfect OTC pricing record rejecting every below market deal and accepting every at or above market deal across 9 documented proposals
reweave_edges:
- DeFi insurance hybrid claims assessment routes clear exploits to automation and ambiguous disputes to governance, resolving the speed-fairness tradeoff|related|2026-04-18
- MetaDAO futarchy has a perfect OTC pricing record rejecting every below market deal and accepting every at or above market deal across 9 documented proposals|related|2026-04-21
---

Decision markets create a mechanism where attempting to steal from minority holders becomes a losing trade. The four conditional tokens (fABC, pABC, pUSD, fUSD) establish a constraint: for a treasury-raiding proposal to pass, pABC/pUSD must trade higher than fABC/fUSD. But from any rational perspective, 1 fABC is worth 1 ABC (DAO continues normally) while 1 pABC is worth 0 (DAO becomes empty after raid).

This creates an impossible situation for attackers. To pass the proposal, they must buy worthless pABC above spot price and sell fABC below fair value. If they try to manipulate with small positions, defenders keep selling pABC at a premium until running out of tokens—the attacker ends up buying all defender tokens above fair value. If they focus on pushing down fABC price, any defender with capital buys discounted fABC until the proposal fails AND the attacker loses money selling ABC below its worth.

The mechanism works at any ownership threshold, not just above 50%. MetaDAO proposal 6 provided empirical validation: Ben Hawkins failed to make the DAO sell him tokens at a discount despite spending significant capital to manipulate the market. As he noted, "the potential gains from the proposal's passage were outweighed by the sheer cost of acquiring the necessary META."

This mechanism proof connects to [[optimal governance requires mixing mechanisms because different decisions have different manipulation risk profiles]]—the arbitrage protection is strongest for clear-cut value transfers, making futarchy ideal for treasury decisions even when other mechanisms suit different decision types.

**Bidirectional protection (Mar 2026 evidence).** The Ranger Finance liquidation demonstrates that the mechanism works not only to protect minorities from majority theft, but also to protect investors from team extraction. Tokenholders alleged material misrepresentation ($5B volume/$2M revenue claimed vs $2B/$500K actual), and the conditional market priced liquidation at 97% pass with $581K in volume. The team had no viable path to prevent liquidation through market manipulation — the same arbitrage dynamics that protect against majority raids also prevent teams from blocking investor-initiated liquidation. Since [[futarchy-governed liquidation is the enforcement mechanism that makes unruggable ICOs credible because investors can force full treasury return when teams materially misrepresent]], the conditional token arbitrage mechanism is the enforcement layer for the entire "unruggable ICO" thesis.


### Additional Evidence (confirm)
*Source: [[2026-03-17-metadao-q1-2026-update]] | Added: 2026-03-18*

The VC discount rejection case shows the mechanism working in practice: the market literally priced in 'we rejected the extractive deal' as positive (16% price surge), proving that conditional markets make minority exploitation unprofitable. The community rejected a deal that would have diluted their position, and the token price rewarded that decision.


### Additional Evidence (confirm)
*Source: X research — @jimistgeil, @arihantbansal, @donovanchoy, @nonstopTheo | Added: 2026-03-20*

**NAV floor arbitrage (mtnCapital, ~Sep 2025).** The mtnCapital wind-down is the FIRST futarchy-governed liquidation, predating Ranger by ~6 months. When the fund failed to deploy capital successfully, futarchy governance enabled orderly wind-down with capital returned at ~$0.604/MTN. Theia Research executed the textbook NAV arbitrage: bought 297K $MTN at avg $0.485 (below redemption value), voted for wind-down, redeemed at $0.604 — profiting ~$35K. This confirms the conditional token arbitrage mechanism creates a price floor at NAV: when token price < redemption value, rational actors buy and vote to liquidate, guaranteeing profit and enforcing the floor. The mechanism works in both directions — preventing extraction (Ben Hawkins, VC discount rejection) AND creating orderly liquidation when projects fail (mtnCapital, Ranger). See [[mtncapital-wind-down]] for full decision record.

---

Relevant Notes:
- [[futarchy is manipulation-resistant because attack attempts create profitable opportunities for arbitrageurs]] — general principle this mechanism implements
- [[optimal governance requires mixing mechanisms because different decisions have different manipulation risk profiles]] — explains when this protection is most valuable
- [[token economics replacing management fees and carried interest creates natural meritocracy in investment governance]] — shows how mechanism-enforced fairness enables new organizational forms
- [[mechanism design changes the game itself to produce better equilibria rather than expecting players to find optimal strategies]] -- conditional token arbitrage IS mechanism design: the market structure transforms a game where majority theft is rational into one where it is unprofitable
- [[the Vickrey auction makes honesty the dominant strategy by paying winners the second-highest bid rather than their own]] -- decision markets achieve a Vickrey-like property: honest pricing becomes dominant because manipulation creates arbitrage opportunities that informed defenders exploit

Topics:
- [[livingip overview]]