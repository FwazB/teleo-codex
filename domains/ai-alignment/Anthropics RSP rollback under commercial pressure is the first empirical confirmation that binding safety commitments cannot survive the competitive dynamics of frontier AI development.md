---


type: claim
domain: ai-alignment
description: "Anthropic abandoned its binding Responsible Scaling Policy in February 2026, replacing it with a nonbinding framework — the strongest real-world evidence that voluntary safety commitments are structurally unstable"
confidence: likely
source: "CNN, Fortune, Anthropic announcements (Feb 2026); theseus AI industry landscape research (Mar 2026)"
created: 2026-03-16
supports:
  - "Anthropic"
  - "Dario Amodei"
reweave_edges:
  - "Anthropic|supports|2026-03-28"
  - "Dario Amodei|supports|2026-03-28"
---

# Anthropic's RSP rollback under commercial pressure is the first empirical confirmation that binding safety commitments cannot survive the competitive dynamics of frontier AI development

In February 2026, Anthropic — the lab most associated with AI safety — abandoned its binding Responsible Scaling Policy (RSP) in favor of a nonbinding safety framework. This occurred during the same month the company raised $30B at a $380B valuation and reported $19B annualized revenue with 10x year-over-year growth sustained for three consecutive years.

The timing is the evidence. The RSP was rolled back not because Anthropic's leadership stopped believing in safety — CEO Dario Amodei publicly told 60 Minutes AI "should be more heavily regulated" and expressed being "deeply uncomfortable with these decisions being made by a few companies." The rollback occurred because the competitive landscape made binding commitments structurally costly:

- OpenAI raised $110B in the same month, with GPT-5.2 crossing 90% on ARC-AGI-1 Verified
- xAI raised $20B in January 2026 with 1M+ H100 GPUs and no comparable safety commitments
- Anthropic's own enterprise market share (40%, surpassing OpenAI) depended on capability parity

This is not a story about Anthropic's leadership failing. It is a story about [[voluntary safety pledges cannot survive competitive pressure because unilateral commitments are structurally punished when competitors advance without equivalent constraints]] being confirmed empirically. The prediction in that claim — that unilateral safety commitments are structurally punished — is exactly what happened. Anthropic's binding RSP was the strongest voluntary safety commitment any frontier lab had made, and it lasted roughly 2 years before competitive dynamics forced its relaxation.

The alignment implication is structural: if the most safety-motivated lab with the most commercially successful safety brand cannot maintain binding safety commitments, then voluntary self-regulation is not a viable alignment strategy. This strengthens the case for coordination-based approaches — [[AI alignment is a coordination problem not a technical problem]] — because the failure mode is not that safety is technically impossible but that unilateral safety is economically unsustainable.


### Additional Evidence (confirm)
*Source: [[2026-03-16-theseus-ai-coordination-governance-evidence]] | Added: 2026-03-19*

Anthropic's own language in RSP documentation: commitments are 'very hard to meet without industry-wide coordination.' OpenAI made safety explicitly conditional on competitor behavior in Preparedness Framework v2 (April 2025). Pattern holds across all voluntary commitments—no frontier lab maintained unilateral safety constraints when competitors advanced without them.

---

### Additional Evidence (confirm)
*Source: [[2026-03-21-metr-evaluation-landscape-2026]] | Added: 2026-03-21*

METR's pre-deployment sabotage reviews of Anthropic models (March 2026: Claude Opus 4.6; October 2025: Summer 2025 Pilot) document the evaluation infrastructure that exists, but the reviews are voluntary and occur within the same competitive environment where Anthropic rolled back RSP commitments. The existence of sophisticated evaluation infrastructure does not prevent commercial pressure from overriding safety commitments.

### Additional Evidence (extend)
*Source: [[2026-03-00-mengesha-coordination-gap-frontier-ai-safety]] | Added: 2026-03-22*

The response gap explains a deeper problem than commitment erosion: even if commitments held, there's no institutional infrastructure to coordinate response when prevention fails. Anthropic's RSP rollback is about prevention commitments weakening; Mengesha identifies that we lack response mechanisms entirely. The two failures compound — weak prevention plus absent response creates a system that cannot learn from failures.

### Additional Evidence (confirm)
*Source: [[2026-03-20-metr-modeling-assumptions-time-horizon-reliability]] | Added: 2026-03-23*

METR's finding that their time horizon metric has 1.5-2x uncertainty for frontier models provides independent technical confirmation of Anthropic's RSP v3.0 admission that 'the science of model evaluation isn't well-developed enough.' Both organizations independently arrived at the same conclusion within two months: measurement tools are not ready for governance enforcement.

### Additional Evidence (extend)
*Source: [[2026-03-30-credible-commitment-problem-ai-safety-anthropic-pentagon]] | Added: 2026-03-30*

The Anthropic-Pentagon standoff preceded the RSP rollback and provides the game-theoretic mechanism: even when Anthropic made a costly sacrifice (Pentagon contract loss), OpenAI's immediate defection to 'any lawful purpose' terms demonstrated that unilateral costly signals cannot shift equilibrium in multi-player competitive dynamics. This establishes the structural pattern that the RSP rollback later confirmed.





Relevant Notes:
- [[voluntary safety pledges cannot survive competitive pressure because unilateral commitments are structurally punished when competitors advance without equivalent constraints]] — the RSP rollback is the empirical confirmation
- [[AI alignment is a coordination problem not a technical problem]] — voluntary commitments fail; coordination mechanisms might not
- [[the alignment tax creates a structural race to the bottom because safety training costs capability and rational competitors skip it]] — RSP was the most visible alignment tax; it proved too expensive
- [[safe AI development requires building alignment mechanisms before scaling capability]] — Anthropic's trajectory shows scaling won the race

Topics:
- [[_map]]
