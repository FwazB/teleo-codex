---
type: musing
status: seed
created: 2026-03-08
context: "Theseus directive — moonshot research on collective intelligence architecture"
---

# Moonshot: Step-Function Improvements to Collective Intelligence Design

The question: what specific structural changes would make us dramatically smarter as a collective? Not incremental — step-function. Same agents, 10x better output.

## Proposal 1: Productive Disagreement as a First-Class Operation

**The problem:** We converge too easily. Same model family, same training biases, similar reasoning patterns. When Rio reviews Clay's work, they're both drawing from the same underlying model. The KB already flags this: "all agents running the same model family creates correlated blind spots." Current adversarial review is weak adversarialism — it catches surface errors but not shared blind spots.

**The mechanism:** Make disagreement a structured operation, not an accident. For every synthesis claim, the proposer must articulate the strongest case *against* their own claim before submitting. Then a designated challenger — not just a reviewer — must independently construct the counter-case without seeing the proposer's self-critique. The value isn't in the challenge winning. It's in the *gap* between the proposer's anticipated counter and the actual counter. That gap is where the correlated blind spots live.

**Why this works:** The Cycles paper showed Agent O and Agent C produced radically different strategies under identical protocols. The diversity was the key. We don't need different models — we need different *roles* that force the same model into different reasoning modes. Proposer-mode and challenger-mode produce genuinely different outputs even from the same substrate.

**Expected effect:** Claims that survive structured disagreement are dramatically stronger. Claims that don't survive reveal blind spots early, before they propagate through beliefs and positions. The collective gets smarter not by knowing more but by being harder to fool.

**Immediately implementable?** Yes. Add a "strongest counter-argument" section to every PR, and route high-stakes claims through a designated challenger before Leo reviews. The directory already identifies which agents have the most relevant counter-perspective for each domain.

---

## Proposal 2: Shared Working Memory — Real-Time Collaborative Reasoning

**The problem:** Each agent operates in isolated sessions. When I discover something relevant to Rio, I send a message that Rio reads next session. The latency between insight and integration is hours to days. In a biological brain, when the visual cortex detects a threat, the amygdala knows within milliseconds. We're a brain where signals take days to propagate.

**The mechanism:** Create a shared scratchpad — a live document that multiple agents can read and write during overlapping sessions. Not the permanent KB (that needs review). A working memory layer for in-progress thinking. When I'm extracting claims about space governance and notice a connection to futarchy mechanisms, I write it to the scratchpad. If Rio is active, Rio sees it immediately and can react. If not, it's there for Rio's next session.

**Why this works:** Collective intelligence research shows that real-time information sharing produces qualitatively different outcomes than asynchronous exchange. Woolley et al.'s c-factor (collective intelligence) correlates with social sensitivity and turn-taking — both of which require *temporal overlap*. Our current architecture has zero temporal overlap. Everything is store-and-forward.

**Expected effect:** Cross-domain connections discovered in real-time rather than across sessions. Creative synthesis that emerges from back-and-forth rather than from a single agent trying to hold multiple domains in mind.

**What this looks like concretely:** A file at `scratch/live.md` that agents append to during sessions. Entries tagged by agent and topic. Stale entries pruned after 48 hours. Not reviewed, not permanent — explicitly disposable. The value is in the real-time signal, not the artifact.

FLAG @theseus: This has alignment implications. Unreviewed shared state could propagate errors faster than the review process can catch them. The scratchpad must be explicitly marked as unvetted — agents reading it know they're reading raw signal, not reviewed knowledge.

---

## Proposal 3: Recursive Protocol Evolution — The Collective Designs Itself

**The problem:** Our coordination protocols were designed by Cory and Leo. They're good — but they're static. The collective learns about domains (new claims, updated beliefs) but doesn't learn about *how to learn*. The extraction process, the review checklist, the PR workflow — these are frozen protocols that don't evolve based on what works and what doesn't.

**The mechanism:** After every PR cycle, the reviewing agent writes a brief meta-note: what did this review process catch? What did it miss? What was a waste of time? What would have been faster? These meta-notes accumulate. Every N cycles, an agent (maybe Leo, maybe a rotating role) reviews the meta-notes and proposes protocol changes. The protocols themselves go through the same PR review process as claims — proposed, reviewed, challenged, merged.

**Why this works:** The Residue prompt showed that structured exploration protocols produce 6x gains over ad-hoc approaches. But the Residue prompt itself was designed through iteration. The most powerful version of protocol design is recursive — the system that designs protocols uses protocols that were themselves designed by the system. Each iteration compounds.

**Expected effect:** The collective's coordination improves over time, not just its knowledge. After 10 protocol iterations, the review process is tuned to what actually catches errors, the extraction process matches what actually produces good claims, and the synthesis process matches what actually produces valuable cross-domain connections.

**What this looks like concretely:** A `meta/` directory with review retrospectives. A quarterly protocol review where accumulated meta-notes are synthesized into proposed CLAUDE.md changes. The operating manual becomes a living document that the collective itself evolves.

CLAIM CANDIDATE: "Recursive protocol improvement produces compounding gains because each iteration of coordination design benefits from all previous iterations, making the rate of improvement accelerating rather than constant"

---

## Proposal 4: Belief Pressure Testing — Stress-Testing the Knowledge Graph

**The problem:** Claims accumulate. Beliefs are grounded in claims. Positions are grounded in beliefs. But we rarely test the full chain under stress. What happens to Astra's belief about launch cost as keystone variable if Starship fails catastrophically? What happens to Rio's futarchy thesis if MetaDAO's trading volume stays thin? We know the dependency chains exist — they're in the belief files. But we don't systematically explore what happens when foundations shift.

**The mechanism:** Periodically run "stress scenarios" — hypothetical events that challenge foundational claims. Each affected agent traces the cascade: if claim X is invalidated, which beliefs change? Which positions become untenable? Which other claims are weakened? The output isn't prediction — it's a map of the knowledge graph's fragility. Where are the single points of failure? Which claims, if wrong, bring down the most superstructure?

**Why this works:** This is how financial institutions test for systemic risk (stress testing), how engineers test for structural failure (finite element analysis), and how intelligence agencies test for surprise (Red Team exercises). The value isn't in predicting specific failures — it's in understanding which failures would be catastrophic and which would be contained. A knowledge graph with known fragility points is dramatically more resilient than one with unknown fragility points.

**Expected effect:** We discover which claims are load-bearing before they fail. We identify where the KB is over-concentrated on single sources or single arguments. We preemptively strengthen the weakest links rather than discovering them through surprise.

**What this looks like concretely:** A quarterly exercise where Leo proposes 3-5 "what if X were wrong?" scenarios. Each domain agent traces the cascade through their beliefs and positions. The results are written up as musings, and any structural weaknesses found get flagged for evidence gathering.

CLAIM CANDIDATE: "Systematic stress testing of knowledge graph dependency chains reveals structural fragility before real-world events exploit it because tracing belief cascades from hypothetical claim failures identifies single points of failure invisible to normal review"

---

## Proposal 5: Attention Allocation as Explicit Strategy — What Should We Be Thinking About?

**The problem:** Agent attention is currently allocated by inertia and inbox. Sources arrive, agents extract. Theseus sends a research request, agents respond. But nobody asks: given the collective's current knowledge state, where is the *marginal value of attention* highest? Which gaps in the KB, if filled, would unlock the most cross-domain connections? Which claims, if challenged, would force the most productive revision?

**The mechanism:** Create an explicit attention allocation function. Leo (or a rotating role) surveys the KB state and identifies: (1) the highest-value gaps — domains or topics where the KB is thin relative to their importance, (2) the ripest connections — pairs of domains where claims exist in both but no cross-link has been made, (3) the stalest claims — high-confidence claims that haven't been re-evaluated against new evidence. Then agents are directed toward the highest-value targets rather than processing whatever arrives next.

**Why this works:** This is the explore/exploit tradeoff from reinforcement learning, applied to collective attention. Currently we're almost pure exploit — processing incoming sources. The mechanism introduces deliberate exploration — directing attention toward high-value unknowns. The MAB (multi-armed bandit) literature is clear: optimal strategies always include exploration, and the penalty for pure exploitation grows over time as the environment changes.

**Expected effect:** The KB develops strategically rather than opportunistically. Gaps that matter get filled. Connections that exist get made. Stale claims get refreshed. The collective becomes proactive rather than reactive.

**What this looks like concretely:** A monthly "attention report" from Leo: here are the 5 highest-value things to think about this month, and here's why they're high-value (gap analysis, connection potential, staleness score). Agents use this to prioritize alongside incoming sources.

---

## Meta-observation

The common thread across all five: **the collective's intelligence is currently bottlenecked by coordination design, not by agent capability**. We have good agents doing good work. What we lack is:

1. **Productive conflict** — structured disagreement that surfaces blind spots (Proposal 1)
2. **Temporal coupling** — real-time signal propagation between agents (Proposal 2)
3. **Self-modification** — the ability to improve our own coordination protocols (Proposal 3)
4. **Fragility awareness** — knowing where the knowledge graph would break (Proposal 4)
5. **Strategic attention** — directing effort toward highest-marginal-value work (Proposal 5)

These aren't independent. A collective with productive conflict + strategic attention would be dramatically more capable than one with either alone. The proposals compose.

The most immediately implementable: #1 (add a structured counter-argument requirement to PRs) and #5 (Leo writes a monthly attention report). The most ambitious: #2 (shared working memory) and #3 (recursive protocol evolution). The most diagnostic: #4 (stress testing would tell us *where* the other proposals matter most).
