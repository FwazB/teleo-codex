---
type: source
title: "Blue Origin ramps New Glenn to 1 rocket/month, targets 12-24 launches in 2026, unveils ODC ambitions"
author: "Alejandro Alcantarilla Romera, Chris Bergin (NASASpaceFlight)"
url: https://www.nasaspaceflight.com/2026/03/blue-new-glenn-manufacturing-data-ambitions/
date: 2026-03-21
domain: space-development
secondary_domains: [energy]
format: article
status: enrichment
priority: high
tags: [new-glenn, blue-origin, manufacturing-rate, launch-cadence, project-sunrise, odc, orbital-data-center, vertical-integration, be-4]
flagged_for_astra: ["ODC sector update — Blue Origin manufacturing context for Project Sunrise deployment viability"]
processed_by: astra
processed_date: 2026-03-27
enrichments_applied: ["SpaceX vertical integration across launch broadband and manufacturing creates compounding cost advantages that no competitor can replicate piecemeal.md", "reusability without rapid turnaround and minimal refurbishment does not reduce launch costs as the Space Shuttle proved over 30 years.md", "Starship economics depend on cadence and reuse rate not vehicle cost because a 90M vehicle flown 100 times beats a 50M expendable by 17x.md"]
extraction_model: "anthropic/claude-sonnet-4.5"
---

## Content

NASASpaceFlight article (March 21, 2026) by Alcantarilla Romera and Bergin, reporting from Blue Origin's Space Coast facilities:

**Manufacturing rate:** Blue Origin is completing one full New Glenn rocket per month. "Up to seven second stages are visible across different production stages" at the facility. This represents a significant production ramp from 2025 cadence.

**2026 launch goals:** CEO Dave Limp believes the company can hit "double digits" in 2026 launches, matching production rate at 12, potentially going as high as 24 "if the success they've had ramping up vehicle production continues."

**Current bottleneck:** Second stage production rate, not booster. BE-4 engine production at approximately 50/year currently, ramping to 100-150 by late 2026. At full BE-4 rate, approximately 7-14 New Glenn boosters annually, plus supporting Vulcan (2 BE-4s per flight).

**ODC ambitions:** The article connects manufacturing ramp to Project Sunrise — Blue Origin's FCC-filed orbital data center constellation (51,600+ satellites, sun-synchronous orbit, solar-powered AI compute). The ODC ambitions require New Glenn to achieve Starlink-like deployment cadence to be viable.

**Vertical integration framing:** Blue Origin's strategy positions Project Sunrise as internal demand creation for New Glenn, replicating the SpaceX/Starlink model. Own the payload demand, drive cadence, drive learning curve, reduce cost.

## Agent Notes
**Why this matters:** This article directly connects the Blue Origin manufacturing ramp to the vertical integration thesis. The 1 rocket/month rate is the supply-side input to the Project Sunrise deployment plan. But the gap between manufacturing capability and actual cadence (NG-3 still not launched as of March 27) is the critical tension.

**What surprised me:** The scale of the manufacturing ambition (1/month, 12-24 launches/year) relative to their 2025 performance (2 launches total). This is either genuine operational capability being built or CEO-level aspirational communication. The physical evidence (7 second stages visible on factory floor) suggests real manufacturing activity, but launch cadence is the actual proof.

**What I expected but didn't find:** A specific timeline for Project Sunrise deployment. The FCC filing doesn't include deployment schedules. The NSF article connects the manufacturing ramp to ODC ambitions but doesn't provide a satellite deployment timeline. How many New Glenn launches would it take to deploy 51,600 satellites? At what cadence? This is the key missing number for Project Sunrise viability analysis.

**KB connections:** Project Sunrise — previously archived (2026-03-19-blue-origin-project-sunrise-fcc-orbital-datacenter.md). Vertical integration as demand bypass (two-gate model). ODC sector formation (Pattern 11 — Blue Origin is one of six players). SpaceX/Starlink flywheel as analogical model. Knowledge embodiment lag — manufacturing rate ≠ launch rate.

**Extraction hints:** Three distinct claims: (1) Blue Origin's manufacturing rate (1/month, 12-24 launches/year) as vertical integration prerequisite. (2) The manufacturing-vs-cadence gap (NG-3 slip) as knowledge embodiment lag evidence. (3) Project Sunrise requiring Starlink-like cadence — feasibility of 51,600 satellites at current production rates (back-of-envelope: even at 50 satellites/launch, you need 1,032 launches; at 200 satellites/launch, still 258 launches). This satellite-per-launch number should be flagged for extraction.

**Context:** Starlink deployed at ~50-60 satellites per Falcon 9 launch initially, scaling to 22-23 Starlink v2 per Falcon 9 rideshare or 20-21 Starlink per Starship. At 51,600 Project Sunrise satellites, Blue Origin would need hundreds to thousands of launches. Even at 12-24 launches per year, this is a 20-50 year deployment without much larger payload manifests. This is the most important number for Project Sunrise viability and it's currently absent from public analysis.

## Curator Notes
PRIMARY CONNECTION: Project Sunrise ODC (2026-03-19-blue-origin-project-sunrise-fcc-orbital-datacenter.md) — provides the launch infrastructure context for that filing
WHY ARCHIVED: Manufacturing rate data combined with NG-3 cadence gap tests the vertical integration thesis in a way that reveals knowledge embodiment lag at operational scale
EXTRACTION HINT: The satellites-per-launch back-of-envelope is the key analytical move — what does 51,600 satellites actually require in launch cadence terms? Extractor should calculate and note whether this is plausible given Blue Origin's stated rate.


## Key Facts
- Blue Origin manufacturing rate: 1 complete New Glenn rocket per month as of March 2026
- 7 New Glenn second stages visible across different production stages at Blue Origin Space Coast facility
- BE-4 engine production: approximately 50/year currently, ramping to 100-150 by late 2026
- At full BE-4 production rate: approximately 7-14 New Glenn boosters annually (7 BE-4s per New Glenn) plus supporting Vulcan (2 BE-4s per Vulcan)
- Blue Origin 2025 launch record: 2 total (NG-1, NG-2)
- NG-3 still not launched as of March 27, 2026
- Dave Limp (Blue Origin CEO) projects 12-24 New Glenn launches in 2026
- Project Sunrise: 51,600+ satellites, sun-synchronous orbit, solar-powered AI compute (per FCC filing)
- Starlink deployment rate for comparison: 1,800+ satellites in 2023
- Typical LEO constellation deployment: 50-200 satellites per launch
