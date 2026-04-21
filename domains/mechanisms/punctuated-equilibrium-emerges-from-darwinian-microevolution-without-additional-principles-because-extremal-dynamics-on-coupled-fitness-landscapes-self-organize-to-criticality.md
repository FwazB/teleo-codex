---
type: claim
domain: mechanisms
description: "Long stasis interrupted by rapid change is not a separate evolutionary mechanism -- it's the emergent behavior of coupled adaptive systems that push each other to the edge of instability"
confidence: experimental
source: "Bak and Sneppen (1993), Gould and Eldredge (1972), Kauffman 'Origins of Order' (1993), Bak 'How Nature Works' (1996)"
created: 2026-04-21
secondary_domains: [grand-strategy, collective-intelligence]
related_claims:
  - "hill-climbing-gets-trapped-at-local-maxima-because-it-can-only-accept-improvements-and-has-no-way-to-see-beyond-the-nearest-peak"
  - "simulated-annealing-maps-the-physics-of-cooling-onto-optimization-by-starting-with-high-randomness-and-gradually-reducing-it"
  - "comfortable-stagnation-is-a-self-terminating-attractor-basin-because-the-stability-it-optimizes-for-degrades-capacity-to-respond-to-external-shocks"
---

# Punctuated equilibrium emerges from darwinian microevolution without additional principles because extremal dynamics on coupled fitness landscapes self-organize to criticality

The fossil record shows long periods of morphological stasis punctuated by brief bursts of rapid change. Gould and Eldredge (1972) proposed punctuated equilibrium as a macroevolutionary pattern, but the mechanism remained contested. Bak and Sneppen (1993) demonstrated that this pattern emerges naturally from coupled fitness landscapes without any additional principles beyond standard Darwinian selection.

The mechanism: consider a network of species, each sitting on its own fitness landscape, where species' landscapes are coupled (your fitness depends on neighboring species). At each time step, the least-fit species mutates randomly (finds a new position on its landscape), and this mutation changes the landscapes of its neighbors (because their fitness depends on the species that just changed). The system self-organizes to criticality: it reaches a state where most species are well-adapted but a few are marginal. When a marginal species mutates, it can trigger an avalanche of cascading mutations through the network.

The avalanche size distribution follows a power law -- most avalanches are small (one species adapts, neighbors are unaffected) but occasionally an avalanche spans the entire network (mass extinction followed by rapid radiation). This is self-organized criticality: the system drives itself to the boundary between stability and chaos, where perturbations propagate at all scales.

The transfer to human systems is structural, not metaphorical. Markets, institutions, and civilizations are coupled adaptive systems. Each agent optimizes locally, their optimizations change neighbors' landscapes, and the system self-organizes to a critical state. The result: long periods of apparent stability (stasis) punctuated by rapid cascading change (revolutions, market crashes, paradigm shifts) whose size distribution follows a power law. The 2008 financial crisis was an avalanche in a system at criticality -- not an exogenous shock, but the inevitable consequence of coupled systems self-organizing to the edge of instability.

## Evidence
- Bak-Sneppen model (1993) -- minimal model reproducing punctuated equilibrium from extremal dynamics alone, power-law avalanche distribution with exponent approximately 1.07
- Fossil record -- stasis durations and speciation rates consistent with power-law avalanche distributions (Raup 1986, mass extinction statistics)
- Bak sandpile model (1987) -- first demonstration of self-organized criticality; sandpile avalanches follow same power-law distribution as extinction events
- Financial market crashes -- crash size distribution follows power law (Mandelbrot 1963, Gabaix et al. 2003), consistent with self-organized criticality in coupled trading strategies

## Challenges
- Self-organized criticality may not apply to all coupled systems -- some systems have characteristic scales (preferred sizes of perturbation) rather than scale-free power laws
- The Bak-Sneppen model is extremely abstract -- mapping it to specific biological mechanisms remains debated
