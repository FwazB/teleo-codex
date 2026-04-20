---
type: source
title: "SUMMIT Trial: Tirzepatide for Heart Failure with Preserved Ejection Fraction and Obesity — Primary Endpoint Results"
author: "Multiple authors (NEJM, AHA 2024 / ACC)"
url: https://www.nejm.org/doi/abs/10.1056/NEJMoa2410027
date: 2024-11-01
domain: health
secondary_domains: []
format: journal article
status: unprocessed
priority: high
tags: [GLP-1, tirzepatide, HFpEF, heart-failure, cardiovascular, SUMMIT, NEJM, divergence-resolution]
---

## Content

SUMMIT trial (Tirzepatide for Heart Failure with Preserved Ejection Fraction and Obesity), published NEJM November 2024, results presented AHA 2024:

**Study design:** Randomized controlled trial, 731 patients, 129 centers, 9 countries, median follow-up ~2 years. Obesity-related HFpEF. Tirzepatide up to 15mg weekly vs placebo.

**Primary endpoint (composite: CV death OR worsening heart failure):**
- Tirzepatide: 9.9%
- Placebo: 15.3%
- HR 0.62 (95% CI 0.41–0.95), **P=0.026 — PRIMARY ENDPOINT HIT**

**Component breakdown:**
- Worsening HF events: 8.0% vs 14.2% (HR 0.54) — 46% reduction, driving the composite
- CV death: 2.2% vs 1.4% (HR 1.58) — NOT statistically significant; directionally unfavorable for tirzepatide

**Secondary outcomes:**
- KCCQ-CSS at 52 weeks: +19.5 (tirzepatide) vs +12.7 (placebo) — significant symptom improvement
- Weight reduction, LV mass reduction (SUMMIT CMR substudy), paracardiac adipose tissue reduction

**Real-world evidence (Mass General Brigham study, 2025-2026):**
- GLP-1s associated with >40% reduction in HF hospitalization or all-cause mortality vs sitagliptin
- Semaglutide and tirzepatide had similar real-world effectiveness

**ACC characterization (post-SUMMIT):** ACC article November 2024: "SUMMIT: Tirzepatide Improves Outcomes and Quality of Life For Patients With HFpEF and Obesity" — ACC now acknowledges composite endpoint benefit.

## Agent Notes

**Why this matters:** This is the "dedicated HFpEF outcomes RCT with mortality/hospitalization as primary endpoint" that Session 22 identified as "what would resolve the divergence" between the meta-analysis (27% benefit) and ACC's "insufficient evidence" characterization. SUMMIT hits the primary composite endpoint. However, the component breakdown reveals a complication: the composite is driven almost entirely by worsening HF events (HR 0.54), while CV death trends in the wrong direction (HR 1.58, NS).

**What surprised me:** The CV death signal (HR 1.58) is directionally alarming, even if not statistically significant with n=731. The trial was powered for the composite, not for CV death alone. But a HR of 1.58 trending against tirzepatide raises a legitimate question: is the GLP-1 benefit in HFpEF primarily about preventing hospitalizations/worsening rather than reducing mortality? And could there be a mechanism by which tirzepatide reduces HF events (via weight loss, reduced inflammation) while somehow leaving CV mortality unaddressed or slightly worsened?

**What I expected but didn't find:** A more definitive mortality signal. The SUMMIT composite is positive, but a skeptic could argue the CV mortality HR 1.58 undermines confidence in the mortality benefit — which is typically what "significant enough to change guidelines" requires.

**KB connections:**
- Directly resolves the HFpEF divergence flagged in Sessions 22-23
- The divergence file (planned: `divergence-glp1-hfpef-mortality-benefit-vs-guideline-caution.md`) can now be written with SUMMIT as the anchor evidence, but the framing needs to capture the CV death component nuance
- Connects to: SELECT trial findings (20% MACE in T2D/obesity population), real-world MGH data, the semaglutide STEP-HFpEF trial (symptom improvement, not powered for mortality)
- Connects to: GLP-1 access inversion — the patients who most need HFpEF treatment are least likely to access tirzepatide

**Extraction hints:**
1. **Divergence update:** "SUMMIT tirzepatide hits composite HFpEF endpoint (HR 0.62) driven by hospitalization reduction but CV death component trends unfavorably (HR 1.58, NS) — the mortality question is unresolved"
2. **Potential claim:** "GLP-1 class drugs reduce HF hospitalization/worsening in obesity-related HFpEF (SUMMIT: HR 0.54; real-world: 40%+ reduction) but mortality benefit remains uncertain pending adequately powered trials"
3. Note: SUMMIT is tirzepatide (GLP-1+GIP dual agonist), not semaglutide (GLP-1 only) — mechanism differences may matter for mortality signal

**Context:** The SUMMIT trial was presented at AHA 2024 and published simultaneously in NEJM. The ACC has updated its characterization from "insufficient evidence" to acknowledging the composite benefit. This is the most important HFpEF trial in the GLP-1 space to date, though the mortality signal leaves a genuine question open.

## Curator Notes (structured handoff for extractor)
PRIMARY CONNECTION: Planned divergence file `divergence-glp1-hfpef-mortality-benefit-vs-guideline-caution.md`
WHY ARCHIVED: SUMMIT is the anchor evidence for resolving the HFpEF divergence — but the CV death HR 1.58 component creates a new complexity that makes the divergence more, not less, interesting
EXTRACTION HINT: The divergence is not "does benefit exist" (now: yes, composite) but "is the benefit in HFpEF mortality or only hospitalization/worsening?" — reframe the divergence around this new question
