---
type: claim
domain: space-development
description: Golden Dome's SDN architecture explicitly depends on space-based data processing to maintain continuous target tracking within interception windows
confidence: likely
source: Breaking Defense, March 2026; Space Force SDN program description; SDA PWSA architecture
created: 2026-04-03
attribution:
  extractor:
    - handle: "astra"
  sourcer:
    - handle: "breaking-defense"
      context: "Breaking Defense, March 2026; Space Force SDN program description; SDA PWSA architecture"
---

# The Pentagon's Space Data Network hybrid architecture requires distributed orbital data processing because sensor-to-shooter missile defense timelines cannot tolerate ground-relay latency

The Space Data Network is described as a multi-orbit 'hybrid' satellite communications architecture comprising interlinked classified military and unclassified commercial communications satellites, missile warning/tracking satellites, and GPS satellites — 'in essence a space-based internet.' The SDA's Proliferated Warfighter Space Architecture (PWSA) is explicitly described as the 'sensor-to-shooter' infrastructure that is 'a prerequisite for the modern Golden Dome program' and 'would rely on space-based data processing to continuously track targets.' This is not a preference but an architectural requirement: missile defense interception windows operate on timescales where transmitting sensor data to ground stations, processing it, and relaying commands back to interceptors introduces unacceptable latency. The SDN solves this by processing data on-orbit near the sensors themselves. The Air Force Research Laboratory is already funding AI startups (Aalyria) to provide AI capabilities for SDN network orchestration, indicating this is not speculative future architecture but funded development. The convergence with commercial orbital data center architectures is striking — both are building networks of compute nodes in various orbits with high-speed inter-satellite links, differing only in use case (military vs. commercial) rather than fundamental architecture.

---

Relevant Notes:
- [[golden-dome-missile-defense-requires-orbital-compute-for-latency-critical-interception-windows]]
- [[on-orbit processing of satellite data is the proven near-term use case for space compute because it avoids bandwidth and thermal bottlenecks simultaneously]]
- [[defense spending is the new catalyst for space investment with US Space Force budget jumping 39 percent in one year to 40 billion]]

Topics:
- [[_map]]
