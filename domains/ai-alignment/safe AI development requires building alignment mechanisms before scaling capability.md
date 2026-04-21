---
description: A phased safety-first strategy that starts with non-sensitive domains and builds governance, validation, and human oversight before expanding into riskier territory
type: claim
domain: ai-alignment
created: 2026-03-11
confidence: likely
source: "AI Safety Grant Application (LivingIP)"

### Additional Evidence (extend)
*Source: [[2024-12-00-uuk-mitigations-gpai-systemic-risks-76-experts]] | Added: 2026-03-19*

Expert consensus from 76 specialists across 5 risk domains defines what 'building alignment mechanisms' should include: third-party pre-deployment audits, safety incident reporting with information sharing, and pre-deployment risk assessments are the top-3 priorities with >60% cross-domain agreement. The convergence of biosecurity experts, AI safety researchers, critical infrastructure specialists, democracy defenders, and discrimination researchers on the same top-3 list provides empirical specification of which mechanisms matter most.

---

# safe AI development requires building alignment mechanisms before scaling capability

The standard AI development pattern scales capability first and attempts safety retrofits later. LivingIP inverts this: build the protective mechanisms -- transparent governance, human validation, proof-of-contribution protocols requiring multiple independent validations -- before expanding into sensitive domains. This is not caution for its own sake. It is the only development sequence that produces a system whose safety properties are tested under low-stakes conditions before high-stakes deployment.

The grant application identifies three concrete risks that make this sequencing non-optional: knowledge aggregation could surface dangerous combinations of individually safe information, the incentive system could be gamed, and the network could develop emergent properties that resist understanding. Each risk is easier to detect and contain while the system operates in non-sensitive domains. Since [[the alignment problem dissolves when human values are continuously woven into the system rather than specified in advance]], the safety-first approach gives the human-in-the-loop mechanisms time to mature before the stakes rise. Governance muscles are built on easier problems before being asked to handle harder ones.

This phased approach is also a practical response to the observation that since [[existential risk breaks trial and error because the first failure is the last event]], there is no opportunity to iterate on safety after a catastrophic failure. You must get safety right on the first deployment in high-stakes domains, which means practicing in low-stakes domains first. The goal framework remains permanently open to revision at every stage, making the system's values a living document rather than a locked specification.

## Additional Evidence

### Anthropic RSP Rollback (challenge)
*Source: [[2026-02-00-anthropic-rsp-rollback]] | Added: 2026-03-10 | Extractor: anthropic/claude-sonnet-4.5*

Anthropics RSP rollback demonstrates the opposite pattern in practice: the company scaled capability while weakening its pre-commitment to adequate safety measures. The original RSP required guaranteeing safety measures were adequate *before* training new systems. The rollback removes this forcing function, allowing capability development to proceed with safety work repositioned as aspirational ('we hope to create a forcing function') rather than mandatory. This provides empirical evidence that even safety-focused organizations prioritize capability scaling over alignment-first development when competitive pressure intensifies, suggesting the claim may be normatively correct but descriptively violated by actual frontier labs under market conditions.


### Additional Evidence (challenge)
*Source: [[2026-02-00-international-ai-safety-report-2026-evaluation-reliability]] | Added: 2026-03-23*

IAISR 2026 documents that frontier models achieved gold-medal IMO performance and PhD-level science benchmarks in 2025 while simultaneously documenting that evaluation awareness has 'become more common' and safety frameworks show 'limited real-world evidence of effectiveness.' This suggests capability scaling is proceeding without corresponding alignment mechanism development, challenging the claim's prescriptive stance with empirical counter-evidence.

## Relevant Notes
- [[intelligence and goals are orthogonal so a superintelligence can be maximally competent while pursuing arbitrary or destructive ends]] -- orthogonality means we cannot rely on intelligence producing benevolent goals, making proactive alignment mechanisms essential
- [[capability control methods are temporary at best because a sufficiently intelligent system can circumvent any containment designed by lesser minds]] -- Bostrom's analysis shows why motivation selection must precede capability scaling
- [[recursive self-improvement creates explosive intelligence gains because the system that improves is itself improving]] -- the explosive dynamics of takeoff mean alignment mechanisms cannot be retrofitted after the fact
- [[the alignment problem dissolves when human values are continuously woven into the system rather than specified in advance]] -- this note describes the development sequencing that allows that continuous weaving to mature
- [[existential risk breaks trial and error because the first failure is the last event]] -- the urgency that makes safety-first sequencing non-optional
- [[collective superintelligence is the alternative to monolithic AI controlled by a few]] -- the architecture within which this phased approach operates
- [[knowledge aggregation creates novel risks when dangerous information combinations emerge from individually safe pieces]] -- one of the specific risks this phased approach is designed to contain
- [[adaptive governance outperforms rigid alignment blueprints because superintelligence development has too many unknowns for fixed plans]] -- Bostrom's evolved position refines this: build adaptable alignment mechanisms, not rigid ones
- [[the optimal SI development strategy is swift to harbor slow to berth moving fast to capability then pausing before full deployment]] -- Bostrom's timing model suggests building alignment in parallel with capability, then intensive verification during the pause
- [[proximate objectives resolve ambiguity by absorbing complexity so the organization faces a problem it can actually solve]] -- the phased safety-first approach IS a proximate objectives strategy: start in non-sensitive domains where alignment problems are tractable, build governance muscles, then tackle harder domains
- [[the more uncertain the environment the more proximate the objective must be because you cannot plan a detailed path through fog]] -- AI alignment under deep uncertainty demands proximate objectives: you cannot pre-specify alignment for a system that does not yet exist, but you can build and test alignment mechanisms at each capability level

## Topics
- [[maps/livingip overview]]
- [[maps/LivingIP architecture]]
