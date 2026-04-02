---
type: claim
domain: health
description: The attribution problem in adverse event reporting means that when harm occurs in clinical encounters involving AI, the causal role of the AI system cannot be determined from regulatory database records
confidence: experimental
source: npj Digital Medicine 2026, analysis of regulatory database design limitations
created: 2026-04-02
attribution:
  extractor:
    - handle: "vida"
  sourcer:
    - handle: "npj-digital-medicine-authors"
      context: "npj Digital Medicine 2026, analysis of regulatory database design limitations"
---

# AI medical device contribution to patient harm is systematically unidentifiable from existing regulatory reports because reporting mechanisms lack fields for capturing whether AI contributed, what AI recommended, or how clinicians interacted with outputs

The paper identifies 'attribution problems' as a fundamental challenge: when a patient is harmed in a clinical encounter involving an AI tool, the reporting mechanism doesn't capture whether the AI contributed, what the AI recommended, or how the clinician interacted with the output. The authors state that 'the contribution of AI to harm is systematically unidentifiable from existing reports.' This is distinct from the general MAUDE data quality problem—it's specifically about the impossibility of determining causation even when reports are filed. The mechanism is that regulatory databases were designed for hardware devices with clear failure modes (device malfunction, material defect), not for software that operates as clinical decision support where harm can result from correct AI output used incorrectly, incorrect AI output followed correctly, or complex human-AI interaction failures. This creates a structural blind spot where AI safety signals cannot be detected even with perfect reporting compliance.

---

Relevant Notes:
- [[fda-maude-cannot-identify-ai-contributions-to-adverse-events-due-to-structural-reporting-gaps]]
- [[human-in-the-loop clinical AI degrades to worse-than-AI-alone because physicians both de-skill from reliance and introduce errors when overriding correct outputs]]

Topics:
- [[_map]]
