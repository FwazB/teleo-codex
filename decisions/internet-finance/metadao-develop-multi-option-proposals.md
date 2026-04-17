---
type: decision
entity_type: decision_market
name: "MetaDAO: Develop Multi-Option Proposals?"
domain: internet-finance
status: failed
parent_entity: "[[metadao]]"
platform: "futardio"
proposer: "agrippa"
proposal_url: "https://v1.metadao.fi/metadao/trade/J7dWFgSSuMg3BNZBAKYp3AD5D2yuaaLUmyKqvxBZgHht"
proposal_date: 2024-02-20
resolution_date: 2024-02-25
category: "mechanism"
summary: "Proposal to develop multi-modal proposal functionality allowing multiple mutually-exclusive outcomes beyond binary pass/fail, compensated at 200 META across four milestones"
tracked_by: rio
created: 2026-03-11
source_archive: "inbox/archive/2024-02-20-futardio-proposal-develop-multi-option-proposals.md"
related:
- agrippa
reweave_edges:
- agrippa|related|2026-04-17
---

# MetaDAO: Develop Multi-Option Proposals?

## Summary
Proposal by agrippa to build multi-modal proposal functionality for MetaDAO, enabling decisions with N mutually-exclusive outcomes rather than just pass/fail. The feature would allow futarchic selection among alternatives (e.g., choosing contest winners from multiple applicants). Compensation requested: 200 META distributed across four development milestones, evaluated by a 5-member multisig.

## Market Data
- **Outcome:** Failed
- **Proposer:** agrippa (99dZcXhrYgEmHeMKAb9ezPaBqgMdg1RjCGSfHa7BeQEX)
- **Proposal Account:** J7dWFgSSuMg3BNZBAKYp3AD5D2yuaaLUmyKqvxBZgHht
- **Created:** 2024-02-20
- **Completed:** 2024-02-25

## Significance
This proposal represents a significant architectural expansion of MetaDAO's futarchy implementation. Multi-option proposals address a fundamental limitation: binary pass/fail cannot handle selection among alternatives, which is required for many governance decisions (hiring, grants, strategic choices). The proposer estimated this would add 12.1% value to MetaDAO by exponentially increasing decision-making bandwidth and providing a mechanism to reduce pork-barrel spending through mandatory draft stages where alternatives can be proposed.

The proposal failed despite strong technical rationale, suggesting either market skepticism about the value proposition, concerns about the proposer's ability to deliver, or insufficient liquidity/participation in the decision market.

## Technical Approach
The proposal outlined a from-scratch multi-modal conditional vault program with no hard limits on number of outcomes, requiring deep Solana/Anchor expertise. Four milestones: (1) immediate payment on passage, (2) conditional vault completion, (3) futarch integration, (4) frontend implementation. A 5-member multisig (Proph3t, DeanMachine, 0xNallok, LegalizeOnionFutures, sapphire) would evaluate milestone completion.

## Relationship to KB
- [[metadao]] - governance mechanism expansion
- futarchy-implementations-must-simplify-theoretical-mechanisms-for-production-adoption-because-original-designs-include-impractical-elements-that-academics-tolerate-but-users-reject - demonstrates specific simplification need
- MetaDAOs-Autocrat-program-implements-futarchy-through-conditional-token-markets-where-proposals-create-parallel-pass-and-fail-universes-settled-by-time-weighted-average-price-over-a-three-day-window - architectural evolution

## Full Proposal Text

*Source: futard.io, tabled 2024-02-20*

This is a proposal to pay me (agrippa) in META to create multi-modal proposal functionality.

As it stands proposals have two outcomes: Pass or Fail.
A multi-modal proposal is one with multiple mutually-exclusive outcomes, one of which is Fail and the rest of which are other things.

For example, you can imagine a proposal to choose the first place prize of the Solana Scribes contest, where there's a conditional market on each applicant![^1] Without multi-modal proposals, a futarchic DAO has basically no mechanism for making choices like this, but multi-modal proposals solve it quite well.

Architecturally speaking there is no need to hard-limit the number of conditions in a conditional vault / number of outcomes in a proposal.

I believe even in the medium term it will prove to be a crucial feature that provides a huge amount of value to the DAO[^2], and I believe the futarchic DAO software is currently far and away the DAO's most important asset and worth investing in.

### Protocol complexity and risk
Unlike other potential expansions of DAO complexity, multi-modal proposals do not particularly introduce any new security / mechanism design considerations. If you can maliciously get through "proposal option 12", you could have also gotten through Pass in a binary proposal because conditional markets do not compete with eachother over liquidity.

[^1]: You'd probably filter them down at least a little bit, though in principle you don't need to. Also, you could award the 2nd and 3rd place prizes to the 2nd and 3rd highest trading contestants... kinda neat.

[^2]: Down the line, I think multi-modal proposals are really quite interesting. For example, for each proposal anyone makes, you could have a mandatory draft stage where before the conditional vault actually goes live anyone can add more alternatives to the same proposal. **I think this would be really effective at cutting out pork** and is the primary mechanism for doing so.

## About me
I have been leading development on https://github.com/solana-labs/governance-ui/ (aka the Realms frontend) for Solana Labs for the past year. Aside from smart contract dev, I'm an expert at making web3 frontends performant and developer-ergonomic (hint: it involves using react-query a lot). I started what was probably the very first high-school blockchain club in the world in 2014, with my then-Physics-teacher Jed who now works at Jito. In my undergrad I did research at Cornell's Initiative for Cryptocurrency and Contracts and in 2017 I was invited to a smart contract summit in China because of some Sybil resistance work I was doing at the time (Vitalik was there!).

I developed the [first conditional tokens vault on Solana](https://github.com/Nimblefoot/precogparty/tree/main/programs/precog) as part of a prediction market reference implementation[^3] (grant-funded by FTX of all people, rest in peace). This has influenced changes to the existing metadao conditional vault, [referenced here](https://discord.com/channels/1155877543174475859/1174824703513342082/1194351565734170664), which I've been asked to help test and review.

I met Proph3t in Greece this past December and we spent about 3 hours walking and talking in the pouring rain about the Meta-DAO and futarchy. During our conversation I told him what Hanson tells people: futarchy isn't used because organizations don't actually want it, they'd rather continue to get fat on organizational inefficiencies. But my thinking has changed!

1. I've now seen how excited talented builders and teams are about implementing futarchy (as opposed to wanting to cling to control)
2. I've realized just how fun futarchy is and I want it for myself regardless of anything else
[^3]: I did actually came up with the design myself, but it's been invented multiple times including for example Gnosis conditional vaults on Ethereum.

### Value
To me these are the main points of value. I have included my own subjective estimates on how much more the DAO is worth if this feature was fully implemented. (Bare in mind we are "double dipping" here, these improvements include both the functioning of the Meta-DAO itself and the value of the Meta-DAO's best asset, the dao software)

- Ability to weigh multiple exclusive alternatives at once literally exponentially increases the DAO's decision-making bandwidth in relevant cases (+5%)
- Multi-modal proposals with a draft stage are the best solution to the deeply real game-theoretic problem of pork barrel (+5%)
- Multi-modal proposals are cool and elegant. Selection among multiple alternatives is a very challenging problem in voting mechanism design, usually solved poorly (see: elections). Multi-modal futarchic proposals are innovative and exciting not just in the context of futarchy, but all of governance! That's hype (+2%)
- A really kickass conditional vault implementation is useful for other protocols and this one would be the best. It could collect very modest fees for the DAO each time tokens are deposited into it. (yes, protocols can just fork it, but usually this doesn't happen: see Serum pre explosion, etc) (+0.1%)
So that is (in my estimation) +12.1% value to the Meta-DAO.

According to https://dune.com/metadaohogs/themetadao circulating supply is 14,416 META. `14416 * (100 + 12.1)% = 16160`, so this feature set would be worth a dilution of **+1744 META**. I am proposing you pay me much less than that.

I also believe that I am uniquely positioned to do the work to a very high standard of competence. In particular, I think making the contract work without a limit on # of alternatives requires a deep level of understanding of Anchor and Solana smart contract design, but is necessary in order to future-proof and fully realize the feature's potential.

### Compensation and Milestones
I believe in this project and do not want cash. I am asking for 200 META disbursed in 50 META intervals across 4 milestones:

1. Immediately upon passage of this proposal
2. Upon completing the (new from scratch) multi-modal conditonal vault program
3. Upon making futarch work with multi-modal conditional vaults
4. Upon integrating all related features into the frontend
I think this would take me quite a few weeks to do by myself. I think it's premature to establish any concrete timeline because other priorities may take precedence (for example spending some time refactoring querying and state in the FE). However, if that does happen, I won't allow this project to get stuck in limbo (if nothing else, consider my incentive to subcontract from my network of talented crypto devs).

Milestone completion would be assessed by a (3/5) Squads multisig comprised of:

- **Proph3t** (65U66fcYuNfqN12vzateJhZ4bgDuxFWN9gMwraeQKByg), who needs no explanation
- **DeanMachine** (3PKhzE9wuEkGPHHu2sNCvG86xNtDJduAcyBPXpE6cSNt), who I believe is well known and trusted by both the Meta-DAO and the broader DAO community.
- **0xNallok** (4LpE9Lxqb4jYYh8jA8oDhsGDKPNBNkcoXobbAJTa3pWw), who is supporting in operations and early organization within The Meta-DAO, and who has committed to being available for review of progress and work.
- **LegalizeOnionFutures** (EyuaQkc2UtC4WveD6JjT37ke6xL2Cxz43jmdCC7QXZQE), who I believe is a sharp and invested member of the Meta-DAO who will hold my work to a high standard.
- **sapphire** (9eJgizx2jWDLbyK7VMMUekRBKY3q5uVwv5LEXhf1jP3s), who has done impactful security related-work with Realms, informal security review of the Meta-DAO contracts, and is an active member of the Meta-DAO.
I selected this council because I wanted to keep it lean to reduce overhead but also diverse and representative of the DAO's interests. I will pay each member 2.5 META upon passage as payment for representing the DAO.

I would be very excited to join this futarchic society as a major techinical contributor. Thanks for your consideration :-)