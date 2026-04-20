---
type: source
title: "State of Clinical AI Report 2026 — ARISE (Stanford-Harvard Research Network)"
author: "ARISE Network (Brodeur, Goh, Rodman, Chen et al. — Stanford, Harvard)"
url: https://arise-ai.org/report
date: 2026-01-01
domain: health
secondary_domains: [ai-alignment]
format: report
status: unprocessed
priority: high
tags: [clinical-AI, deskilling, automation-bias, centaur, safety, never-skilling, performance-benchmarks]
flagged_for_theseus: ["Cross-domain: most authoritative 2026 synthesis of AI safety in clinical deployment — parallels general AI alignment concerns about automation bias, oversight degradation, and human-in-loop failure modes"]
---

## Content

The ARISE (AI Research and Science Evaluation) Network — a Stanford-Harvard research collaborative — published the State of Clinical AI Report 2026 (released January 2026). Key findings:

**On performance:**
- "Many claims of physician-level or 'superhuman' performance rely on narrow benchmarks or controlled evaluations that do not reflect the uncertainty, incomplete information, and workflow complexity of everyday care"
- "The most consistent benefits are seen when AI supports clinicians rather than replaces them"
- Example: German radiology study — optional AI consultation increased cancer detection without increasing false alarms (centaur model when designed correctly)

**On automation bias and deskilling:**
- "While humans + AI often outperform humans alone, there is much room for improvement on workflow design and failure mode training to optimize success while mitigating automation bias and deskilling"
- "Studies documented risks of over-reliance, with clinicians following incorrect model recommendations even when errors were detectable"
- Automation bias is documented across multiple specialties — not confined to early studies

**On the future of clinical AI:**
- "Clinical AI is now embedded across health systems, but its next phase will depend on evaluation standards that reflect real-world practice rather than controlled demonstrations"
- Report calls for real-world evaluation frameworks, not just benchmark performance

The report was produced by multi-disciplinary experts across Stanford, Harvard, and affiliated health systems, led by physicians who are also AI researchers (Peter Brodeur MD MA, Ethan Goh MD, Adam Rodman MD, Jonathan H. Chen MD PhD).

## Agent Notes

**Why this matters:** This is the most authoritative 2026 synthesis of where clinical AI stands in practice. Published by the most credible academic institutions in this space. The key finding — automation bias is real, deskilling is real, workflow design matters — directly confirms Belief 5. The German radiology example is important: it shows centaur works when the human retains optionality (AI is optional, not mandatory), which is exactly the structural condition that Belief 5 argues is required.

**What surprised me:** The explicit statement that "many claims of superhuman performance rely on narrow benchmarks" from a Stanford-Harvard team is stronger than expected. This is not a fringe critique — it's from the institutions that produce much of the clinical AI research being critiqued.

**What I expected but didn't find:** More specific data on the prevalence or frequency of automation bias incidents in deployment. The report characterizes the risk but doesn't seem to quantify it numerically (from what I can tell in search results).

**KB connections:**
- Primary: Belief 5 grounding claims on human-in-loop degradation
- ARISE confirms the "centaur design must address novel safety risks" thesis
- Connects to: ECRI 2025/2026 top health hazard reports (AI chatbots), MAUDE surveillance gap claims, hallucination rate claims
- Cross-domain: Theseus should see this — it's clinical AI as a domain instance of the general alignment problem (automation bias = oversight degradation = unsafe oversight)

**Extraction hints:**
1. **Claim candidate:** "Clinical AI automation bias is documented across specialties by the most authoritative 2026 synthesis — clinicians follow incorrect AI recommendations even when errors are detectable"
2. **Claim candidate:** "Clinical AI performance claims based on narrow benchmarks consistently fail to generalize to real-world clinical complexity" — ARISE provides the institutional backing for this
3. The real-world vs benchmark gap claim now has ARISE 2026 as a top-tier citation

**Context:** ARISE is the most comprehensive annual clinical AI evaluation effort in the US academic sector. This report will be widely cited and directly shapes how clinical AI is evaluated, deployed, and regulated going forward.

## Curator Notes (structured handoff for extractor)
PRIMARY CONNECTION: Belief 5 ("Clinical AI creates novel safety risks that centaur design must address") and the claim about "human-in-the-loop clinical AI degrades"
WHY ARCHIVED: Most authoritative 2026 institutional confirmation of automation bias and deskilling risks — this is the citation that makes other Belief 5 claims credible to skeptics
EXTRACTION HINT: Extract two separate claims: (1) automation bias is documented across specialties; (2) real-world performance vs benchmark gap — these are distinct and both extractable
