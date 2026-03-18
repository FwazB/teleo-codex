# Astra Research Journal

Cross-session pattern tracker. Review after 5+ sessions for convergent observations.

---

## Session 2026-03-11
**Question:** How fast is the reusability gap closing, and does this change the single-player dependency diagnosis?
**Key finding:** The reusability gap is closing much faster than predicted — from multiple directions simultaneously. Blue Origin landed a booster on its 2nd orbital attempt (Nov 2025) and is reflying it by Feb 2026. China demonstrated controlled first-stage sea landing (Feb 2026) and launches a reusable variant in April 2026. The KB claim of "5-8 years" for China is already outdated by 3-6 years. BUT: while the reusability gap closes, the capability gap widens — Starship V3 at 100t to LEO is in a different class than anything competitors are building. The nature of single-player dependency is shifting from "only SpaceX can land boosters" to "only SpaceX can deliver Starship-class payload mass."
**Pattern update:** First session — establishing baseline patterns:
- Pattern 1: Reusability convergence across 3 independent approaches (tower catch / propulsive ship landing / cable-net ship catch). This suggests reusability is now a solved engineering problem, not a competitive moat.
- Pattern 2: Institutional timelines slipping while commercial capabilities accelerate (Artemis III descoped, commercial stations delayed, but Varda at 5 missions, Blue Origin reflying boosters).
- Pattern 3: Governance gap confirmed across every dimension — debris removal at 5-8% of required rate, Artemis Accords at 61 nations but no enforcement, ISRU blocked by resource knowledge gaps.
**Confidence shift:** Belief #6 (single-player dependency) weakened — the dependency is real but narrower than stated. Belief #4 (microgravity manufacturing) strengthened — Varda executing faster than KB describes. Belief #3 (30-year attractor) unchanged in direction but lunar ISRU timeline component is weaker.
**Sources archived:** 12 sources covering Starship V3, Blue Origin NG-2/NG-3, China LM-10/LM-10B, Varda W-5, Vast Haven-1 delay, Artemis restructuring, Astroscale ADR, European launchers, Rocket Lab Neutron, commercial stations.

## Session 2026-03-18
**Question:** What is the emerging commercial lunar infrastructure stack, and can it bypass government ISRU programs?
**Key finding:** A four-layer commercial lunar infrastructure stack is emerging (transport → resource mapping → power → extraction) that could bypass government ISRU programs. VIPER's cancellation (Jul 2024) and PRIME-1's failure (IM-2 tipped, Mar 2025) made commercial-first the default path by government program failure, not strategic choice. However, the binding constraint is landing reliability — only 1 of 5 CLPS landing attempts achieved clean success (20%), worse than NASA's own 50% pre-program estimate. Every downstream ISRU system must survive landing first.
**Pattern update:**
- Pattern 2 STRENGTHENED: Institutional timelines slipping while commercial capabilities accelerate — now extends to lunar ISRU. VIPER cancelled, Artemis III descoped, PRIME-1 barely operated. Commercial operators (Interlune, Astrobotic LunaGrid, Blue Origin Oasis) are filling the gap.
- Pattern 4 (NEW): Helium-3 demand from quantum computing may reorder the cislunar resource priority. Water remains the keystone for in-space operations, but helium-3 has the first real terrestrial demand signal ($300M/yr Bluefors, DOE first purchase). "One quantum data center consuming more He-3 than exists on Earth" creates commercial pull independent of propellant economics.
- Pattern 5 (NEW): Landing reliability as independent bottleneck. Launch cost and ISRU technology readiness are not the only gates — the 20% clean lunar landing success rate is a binding constraint that cascades into every infrastructure deployment timeline.
**Confidence shift:** Belief #3 (30-year attractor) pathway needs updating — commercial-first, not government-led for lunar ISRU. Belief about water as sole keystone cislunar resource challenged — helium-3 creates a parallel demand path. New constraint identified: landing reliability independent of launch cost.
**Sources archived:** 6 sources covering CLPS landing reliability, VIPER cancellation/ISRU shift, Interlune DOE helium-3 contract, Astrobotic LunaGrid, Starship V3 Flight 12 status, Blue Origin NG-3 booster reuse, Varda W-5 vertical integration, SpaceNews lunar economy overview.

## Session 2026-03-18 (Continuation: He-3 Physics and Economics Deep-Dive)
**Question:** How realistic is helium-3 as the first commercially viable lunar resource extraction product — what do the physics, economics, and Interlune's technology maturity actually say?
**Belief targeted:** Belief #1 (launch cost keystone) and implicit assumption that water-for-propellant is the first viable cislunar resource product. Specifically targeted the Moon Village Association critique as the strongest available disconfirmation evidence.
**Disconfirmation result:** Partial disconfirmation of the "water as keystone cislunar resource" assumption, not disconfirmation of Belief #1 itself. The MVA critique (power-mobility dilemma for He-3 extraction) is credible but applies specifically to heat-based methods (800°C, 12 MW). Interlune's non-thermal approach claims 10x power reduction — directly addressing the critique's core objection. This moves the question from "He-3 extraction is physically impractical" to "He-3 non-thermal extraction is unproven at scale." The disconfirmation case requires the non-thermal method to fail — which remains possible. Key gating event: 2027 Resource Development Mission.
**Key finding:** Helium-3 has a demand structure fundamentally different from all other proposed lunar resources: multiple confirmed terrestrial buyers at commercial prices ($2,000-$20,000+/liter) before extraction infrastructure exists. Bluefors ($200-300M/year contract), DOE (first government purchase of a space-extracted resource), Maybell Quantum. This inverts the chicken-and-egg problem that makes water-for-propellant ISRU economically fragile — water needs in-space customers who need the infrastructure to exist first; He-3 needs Earth-based customers who already exist and are paying premium prices due to supply scarcity.

Secondary finding: Interlune is also pursuing AFWERX-funded terrestrial He-3 extraction (cryogenic distillation from natural helium gas) — suggesting their thesis is "He-3 supply dominance" not exclusively "lunar mining company." This is a risk hedge but also potentially thesis-diluting.

Sequential gate structure: Starship (launch) → Griffin-1 July 2026 (concentration mapping + LunaGrid demo) → Interlune 2027 mission (scale validation) → 2029 pilot plant. The Griffin-1 mission carries BOTH the Interlune He-3 camera AND LunaGrid-Lite power demo on the same lander — correlated failure risk.

LunaGrid power gap identified: LunaGrid path (1kW 2026 → 10kW 2028 → 50kW later) is insufficient for commercial-scale He-3 extraction by 2029 unless nuclear fission surface power supplements. This is a new constraint on Interlune's timeline.

**Pattern update:**
- Pattern 4 DEEPENED: He-3 demand signal is stronger than the prior session noted — not just $300M/yr Bluefors but multiple independent buyers, DOE government purchase, and a structural reason (no terrestrial alternative at scale) that insulates He-3 price from competition in ways water-for-propellant cannot.
- Pattern 6 (NEW): First-mover commercial resource companies are hedging their primary thesis with terrestrial technology development (Interlune: terrestrial He-3 distillation; Astrobotic: power-as-a-service before lunar power infrastructure exists). The hedging behavior itself signals that the commercial lunar economy is maturing — companies are managing risk, not just pitching vision.
- Pattern 5 REFINED: Landing reliability constraint is multiplicative with He-3 infrastructure: both LunaGrid-Lite AND Interlune's characterization camera are on Griffin-1. Single mission failure delays two critical He-3 prerequisites simultaneously.

**Confidence shift:**
- Belief #1 (launch cost keystone): UNCHANGED in direction but qualified. The keystone framing holds for LEO/deep-space industries. For lunar surface resources specifically, landing reliability is an independent co-equal bottleneck. The claim needs scope qualification: "launch cost is the keystone variable for access to orbit; landing reliability is the independent keystone variable for lunar surface resource extraction."
- "Water as keystone cislunar resource" claim: NEEDS UPDATE. The claim is correct for in-space propellant and life support economics but misses that He-3 may produce the first commercially closed extraction loop because it has terrestrial customers at today's prices. Recommend adding scope qualifier rather than replacing the claim.
- New experimental belief forming: "Helium-3 extraction may precede water-for-propellant ISRU as the first commercially viable lunar surface industry not because the physics is easier, but because the demand structure is fundamentally different — terrestrial buyers at extraction-scale prices before in-space infrastructure exists."

**Sources archived:** 8 sources — Interlune full-scale excavator prototype (with Vermeer), Moon Village Association power-mobility critique, Interlune core IP (non-thermal extraction), Bluefors/quantum demand signal, He-3 market pricing and supply scarcity, Astrobotic LunaGrid-Lite CDR, Griffin-1 July 2026 delay with Interlune camera payload, NG-3 booster reuse NET March status, Starship Flight 12 April targeting, Interlune AFWERX terrestrial extraction contract.
