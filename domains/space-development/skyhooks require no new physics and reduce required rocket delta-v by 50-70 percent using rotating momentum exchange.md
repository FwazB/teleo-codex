---
type: claim
domain: space-development
description: "Rotating momentum-exchange tethers in LEO catch suborbital payloads and fling them to orbit using well-understood orbital mechanics and near-term materials, though engineering challenges around tether survivability, debris risk, and momentum replenishment are non-trivial"
confidence: speculative
source: "Astra, synthesized from Pearson (1975) original skyhook concept, Moravec (1977) rotating tether analysis, and subsequent NASA/NIAC studies on momentum-exchange electrodynamic reboost (MXER) tethers"
created: 2026-03-10
---

# skyhooks require no new physics and reduce required rocket delta-v by 50-70 percent using rotating momentum exchange

A skyhook is a rotating tether in low Earth orbit that catches suborbital payloads at its lower tip and releases them at orbital velocity from its upper tip. The physics is well-understood: a rotating rigid or semi-rigid tether exchanges angular momentum with the payload, boosting it to orbit without propellant expenditure by the payload vehicle. The rocket carrying the payload need only reach suborbital velocity — roughly 50-70% of orbital velocity depending on tether geometry — drastically reducing the mass fraction penalty imposed by the Tsiolkovsky rocket equation.

The key engineering challenges are real but do not require new physics:

**Tether materials:** High specific-strength materials (Zylon, Dyneema, future carbon nanotube composites) can theoretically close the mass fraction for a rotating skyhook, but safety margins are tight with current materials. The tether must survive continuous rotation, thermal cycling, and micrometeorite impacts. This is a materials engineering problem, not a physics problem.

**Momentum replenishment:** Every payload boost costs the skyhook angular momentum, lowering its orbit. The standard proposed solution is electrodynamic tethers interacting with Earth's magnetic field — passing current through the tether generates thrust without propellant. This adds significant complexity and continuous power requirements (solar arrays), but the physics is demonstrated (NASA's Propulsive Small Expendable Deployer System experiments).

**Orbital debris:** A multi-kilometer rotating tether in LEO presents a large cross-section to the debris environment. Tether severing is a credible failure mode. Segmented or multi-strand designs mitigate this but add mass and complexity.

**Buildability with near-term launch:** A skyhook could plausibly be constructed using Starship-class heavy-lift capacity (100+ tonnes to LEO per launch). The tether mass for a useful system is estimated at hundreds to thousands of tonnes depending on design — within range of a dedicated launch campaign.

The skyhook is the most near-term of the megastructure launch concepts because it requires the least departure from existing technology. It is the bootstrapping entry point for the broader sequence of momentum-exchange and electromagnetic launch infrastructure.

---

Relevant Notes:
- [[launch cost reduction is the keystone variable that unlocks every downstream space industry at specific price thresholds]] — skyhooks extend the cost reduction trajectory beyond chemical rockets
- [[Starship economics depend on cadence and reuse rate not vehicle cost because a 90M vehicle flown 100 times beats a 50M expendable by 17x]] — Starship provides the launch capacity to construct skyhooks
- [[orbital debris is a classic commons tragedy where individual launch incentives are private but collision risk is externalized to all operators]] — tether debris risk compounds the existing orbital debris problem
- [[power is the binding constraint on all space operations because every capability from ISRU to manufacturing to life support is power-limited]] — electrodynamic reboost requires continuous power for momentum replenishment

Topics:
- [[space exploration and development]]
