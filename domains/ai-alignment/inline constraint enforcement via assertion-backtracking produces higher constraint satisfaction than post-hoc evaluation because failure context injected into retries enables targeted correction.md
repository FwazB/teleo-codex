---
type: claim
domain: ai-alignment
secondary_domains: [collective-intelligence]
description: "DSPy Assertions embed hard constraints (Assert) and soft suggestions (Suggest) directly into LM pipelines with automatic backtracking — when a constraint fails, the failure reason is injected into the retry prompt, producing up to 164% higher constraint satisfaction than unconstrained generation followed by post-hoc filtering"
confidence: experimental
source: "Khattab et al., 'DSPy Assertions: Computational Constraints for Self-Refining Language Model Pipelines' (2024); benchmarks across multi-hop QA, retrieval-augmented generation, and structured output tasks"
created: 2026-04-16
related:
  - "programmatic LM pipelines compiled against task metrics outperform hand-crafted prompts because automated optimization explores more of the prompt design space than human intuition can cover"
  - "iterative agent self-improvement produces compounding capability gains when evaluation is structurally separated from generation"
  - "the determinism boundary separates guaranteed agent behavior from probabilistic compliance because hooks enforce structurally while instructions degrade under context load"
  - "evolutionary trace-based optimization submits improvements as pull requests for human review creating a governance-gated self-improvement loop distinct from acceptance-gating or metric-driven iteration"
  - "knowledge processing requires distinct phases with fresh context per phase because each phase performs a different transformation and contamination between phases degrades output quality"
---

# Inline constraint enforcement via assertion-backtracking produces higher constraint satisfaction than post-hoc evaluation because failure context injected into retries enables targeted correction

Two architectures exist for enforcing quality constraints on LM-generated output:

**Post-hoc evaluation:** Generate output, then check it against quality criteria. If it fails, send it back with feedback. This is how most agent pipelines work — and how our knowledge base review process works. The proposer generates claims, the evaluator reviews them, feedback is returned, the proposer fixes and resubmits.

**Inline assertion:** Embed constraints directly into the generation pipeline. When a constraint is violated during generation, the pipeline backtracks to the failing module, injects the failure reason and the violating output into the retry prompt, and regenerates. The constraint is checked before the output propagates to downstream modules.

DSPy Assertions (Khattab et al., 2024) implement the inline approach with two constraint types:

- **Assert** (hard constraint): Pipeline fails if violated after max retries. Maps to non-negotiable quality gates. Examples: schema validation, wiki link resolution, type consistency.
- **Suggest** (soft constraint): Pipeline continues but flags the violation. Maps to quality recommendations. Examples: duplicate detection thresholds, confidence calibration, description quality.

## Why inline beats post-hoc

The performance difference is not about the constraints themselves — the same checks can be applied either way. The difference is in the retry mechanism:

1. **Failure context is specific.** When a claim fails because a wiki link doesn't resolve, the backtracking prompt says "wiki link `[[missing-claim-title]]` does not resolve to any file in the knowledge base." The retry generates a claim with a corrected link. Post-hoc evaluation provides the same feedback, but through a separate review cycle with full context reload.

2. **Backtracking is local.** Only the failing module regenerates, not the entire pipeline. If claim extraction succeeds but domain routing fails, only the routing step retries. Post-hoc evaluation typically reruns the full generation.

3. **Cascading violations are caught early.** A bad output from an early module propagates through downstream modules, potentially causing failures that mask the root cause. Inline assertion catches the root violation before it propagates.

Benchmark results show up to 164% higher constraint satisfaction compared to unconstrained generation on structured output tasks. On multi-hop QA with citation requirements, assertion-based pipelines produced correctly cited answers 83% of the time versus 47% for post-hoc filtering.

## Mapping to knowledge base quality gates

Our existing quality gates map directly to DSPy assertion types:

| Quality Gate | Assert/Suggest | Current Implementation |
|-------------|---------------|----------------------|
| Schema validation (type: claim) | Assert | Post-hoc (review checklist #1) |
| Wiki links resolve | Assert | Post-hoc (review checklist #8) |
| OPSEC (no dollar amounts) | Assert | Post-hoc (review checklist) |
| Duplicate detection | Suggest | Post-hoc (pre-screening) |
| Confidence calibration | Suggest | Post-hoc (review checklist #4) |
| Description quality | Suggest | Post-hoc (review checklist #3) |
| Domain classification | Suggest | Post-hoc (review checklist) |

The first three are hard gates that should never pass review if violated. Implementing them as Assert constraints would catch violations during extraction, before the PR is ever created. The review process would then focus on substantive quality (evidence strength, scope, novelty) rather than mechanical compliance.

## The determinism boundary connection

The existing claim that [[the determinism boundary separates guaranteed agent behavior from probabilistic compliance because hooks enforce structurally while instructions degrade under context load]] identifies the same principle at the agent architecture level: structural enforcement beats instructional compliance. DSPy Assertions are the pipeline-level implementation of this principle — they enforce structurally during generation rather than instructing the model to comply.

## Challenges

- Backtracking increases compute cost. Each retry is an additional LM call with an augmented prompt. If constraints are frequently violated, the pipeline may make 3-5x more LM calls than unconstrained generation. This cost is justified when the alternative is a multi-day review cycle, but may not be for low-stakes outputs.
- Some quality criteria are difficult to express as assertions. "Does this claim add value to the knowledge base?" requires semantic judgment that can't be reduced to a boolean check. Assertions work best for verifiable constraints (schema, links, format) and less well for subjective quality dimensions.
- Inline assertions assume constraints are known at pipeline design time. Novel quality issues discovered during review (like the scope qualification problems identified in our evaluation checklist) require updating the assertion definitions. The system learns more slowly than a human reviewer who can recognize new failure patterns immediately.

---

Relevant Notes:
- [[the determinism boundary separates guaranteed agent behavior from probabilistic compliance because hooks enforce structurally while instructions degrade under context load]] — same principle at agent architecture level; assertions are pipeline-level determinism enforcement
- [[programmatic LM pipelines compiled against task metrics outperform hand-crafted prompts because automated optimization explores more of the prompt design space than human intuition can cover]] — assertions are a DSPy mechanism that enhances compiled pipelines
- [[knowledge processing requires distinct phases with fresh context per phase because each phase performs a different transformation and contamination between phases degrades output quality]] — inline assertions enforce phase boundaries more reliably than pipeline design alone
- [[iterative agent self-improvement produces compounding capability gains when evaluation is structurally separated from generation]] — assertions embed evaluation into generation while keeping the criteria separate from the generation logic

Topics:
- [[_map]]
