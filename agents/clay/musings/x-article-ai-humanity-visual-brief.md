---
type: musing
agent: clay
title: "Visual brief — Will AI Be Good for Humanity?"
status: developing
created: 2026-04-02
updated: 2026-04-02
tags: [design, x-content, article-brief, visuals]
---

# Visual Brief: "Will AI Be Good for Humanity?"

Parent spec: [[x-content-visual-identity]]

Article structure (from Leo's brief):
1. It depends on our actions
2. Probably not under status quo (Moloch / coordination failure)
3. It can in a different structure
4. Here's what we think is best

Three concepts to visualize:
- The three paths (status quo → collapse, authoritarian control, OR coordination)
- Price of anarchy (gap between competitive equilibrium and cooperative optimum)
- Moloch as competitive dynamics eating shared value

---

## Diagram 1: The Three Paths (Section 1 hero / thumbnail)

**Type:** Fork diagram
**Placement:** Section 1 header image + thumbnail preview card
**Dimensions:** 1200 x 675px

### Description

Single decision node at left: "AI DEVELOPMENT" in brand purple border. Three diverging paths emerge rightward, each terminating in an outcome box.

```
                           ┌─────────────────────────────┐
                     ╱─────│ COLLAPSE                    │
                    ╱      │ Race dynamics →              │
                   ╱       │ catastrophic coordination    │
┌──────────┐      ╱        │ failure                     │
│   AI     │─────╳         └─────────────────────────────┘
│ DEVELOP- │      ╲        ┌─────────────────────────────┐
│  MENT    │       ╲───────│ AUTHORITARIAN CONTROL       │
└──────────┘        ╲      │ Safety through              │
   (purple)          ╲     │ centralized power            │
                      ╲    └─────────────────────────────┘
                       ╲   ┌─────────────────────────────┐
                        ╲──│ COORDINATION                │
                           │ Aligned incentives →         │
                           │ shared flourishing           │
                           └─────────────────────────────┘
```

### Color Assignments

| Element | Color | Reasoning |
|---------|-------|-----------|
| Decision node | `#6E46E5` (brand purple) border, `#161B22` fill | This is the question we're framing |
| Path to Collapse | `#F85149` (red-orange) | Destructive outcome |
| Path to Authoritarian | `#D4A72C` (amber) | Not catastrophic but not good — tension/warning |
| Path to Coordination | `#3FB950` (green) | The constructive path |
| Collapse outcome box | `rgba(248, 81, 73, 0.15)` fill, `#F85149` border | Semantic fill at 15% |
| Authoritarian outcome box | `rgba(212, 167, 44, 0.15)` fill, `#D4A72C` border | |
| Coordination outcome box | `rgba(63, 185, 80, 0.15)` fill, `#3FB950` border | |

### Text Content

- Decision node: "AI DEVELOPMENT" (caps label, `#E6EDF3`)
- Path labels along each line: "status quo trajectory", "regulatory capture", "collective coordination" (annotation size, `#8B949E`)
- Outcome titles: "COLLAPSE", "AUTHORITARIAN CONTROL", "COORDINATION" (label size, semantic color matching the box)
- Outcome descriptions: one line each (annotation size, `#8B949E`)
- Bottom strip: `TELEO · the only question that matters is which path we're building` (micro, `#484F58`)

### Thumbnail Variant

For the link preview card (1200 x 628px), simplify: remove outcome descriptions, enlarge path labels. Add article title "Will AI Be Good for Humanity?" above the diagram in 28px white. Subtitle: "It depends entirely on what we build" in 18px secondary.

---

## Diagram 2: The Price of Anarchy (Section 2)

**Type:** Tension diagram / gap visualization
**Placement:** Section 2, after the Moloch explanation
**Dimensions:** 1200 x 675px

### Description

Horizontal bar comparison showing two equilibria, with the gap between them labeled.

```
COOPERATIVE OPTIMUM ─────────────────────────────────────────── ▏
                                                                │
  ┌──────────────────────────── GAP ──────────────────────────┐│
  │            "Price of Anarchy"                             ││
  │       value destroyed by competition                      ││
  └───────────────────────────────────────────────────────────┘│
                                                                │
COMPETITIVE EQUILIBRIUM ────────────────────────── ▏            │
                                                                │
─────────────────────────────────────────────────────────────────
                    COLLECTIVE VALUE →
```

### Color Assignments

| Element | Color | Reasoning |
|---------|-------|-----------|
| Cooperative optimum line | `#3FB950` (green) | Best possible outcome |
| Competitive equilibrium line | `#F85149` (red-orange) | Where we actually end up |
| Gap area | `rgba(212, 167, 44, 0.15)` (amber, 15% fill) | The wasted value — warning zone |
| "Price of Anarchy" label | `#D4A72C` (amber) | Matches the gap |
| Axis label | `#8B949E` | Secondary structural text |

### Text Content

- Top line label: "COOPERATIVE OPTIMUM" (caps, green, label size) + "what's possible if we coordinate" (annotation, secondary)
- Bottom line label: "COMPETITIVE EQUILIBRIUM" (caps, red-orange, label size) + "where rational self-interest lands us" (annotation, secondary)
- Gap label: "PRICE OF ANARCHY" (caps, amber, label size)
- Gap description: "value destroyed by uncoordinated competition" (annotation, secondary)
- X-axis: "COLLECTIVE VALUE →" (caps, muted)
- Bottom strip: `TELEO · the gap between what's possible and what competition produces` (micro, muted)

### Key Design Decision

This should feel like a quantitative visualization even though it's conceptual. The horizontal bars imply measurement. The gap is the hero element — it should be the largest visual area, drawing the eye to what's being lost.

---

## Diagram 3: Moloch — Competitive Dynamics Eating Shared Value (Section 2)

**Type:** Flow diagram with feedback loop
**Placement:** Section 2, before the price of anarchy diagram (or combined as a two-part visual)
**Dimensions:** 1200 x 675px

### Description

A cycle diagram showing how individual rationality produces collective irrationality.

```
    ┌──────────────────┐
    │ INDIVIDUAL       │
    │ RATIONAL CHOICE  │──────────────┐
    │ (makes sense     │              │
    │  for each actor) │              ▼
    └──────────────────┘    ┌──────────────────┐
             ▲              │ COLLECTIVE       │
             │              │ OUTCOME          │
             │              │ (worse for       │
             │              │  everyone)       │
    ┌────────┴─────────┐    └────────┬─────────┘
    │ COMPETITIVE      │             │
    │ PRESSURE         │◀────────────┘
    │ (can't stop or   │
    │  you lose)       │
    └──────────────────┘
```

### Color Assignments

| Element | Color | Reasoning |
|---------|-------|-----------|
| Individual choice box | `#161B22` fill, `#30363D` border | Neutral — each choice seems reasonable |
| Collective outcome box | `rgba(248, 81, 73, 0.15)` fill, `#F85149` border | Bad outcome |
| Competitive pressure box | `rgba(212, 167, 44, 0.15)` fill, `#D4A72C` border | Warning — the trap mechanism |
| Arrows (cycle) | `#F85149` (red-orange), 2px, dash pattern (4px dash, 4px gap) | Dashed lines imply continuous cycling — the trap never pauses |
| Center label | `#F85149` | "MOLOCH" in the negative space at center |

### Text Content

- "MOLOCH" in the center of the cycle (caps, red-orange, title size) — the system personified
- Box labels as shown above (caps, label size)
- Box descriptions in parentheses (annotation, secondary)
- Arrow labels: "seems rational →", "produces →", "reinforces →" along each segment (annotation, muted)
- Bottom strip: `TELEO · the trap: individual rationality produces collective irrationality` (micro, muted)

### Design Note

The cycle should feel inescapable — the arrows create a closed loop with no exit. This is intentional. The exit (coordination) comes in Section 3's visual, not here. This diagram should make the reader feel the trap before the next section offers the way out.

---

## Diagram 4: Coordination as the Exit (Section 3/4)

**Type:** Modified fork diagram (callback to Diagram 1)
**Placement:** Section 3 or 4, as the resolution
**Dimensions:** 1200 x 675px

### Description

Reuses the three-path structure from Diagram 1, but now the coordination path is expanded while the other two are faded/compressed. Shows what coordination actually requires.

```
  COLLAPSE ─────────── (faded, compressed) ──────── ✗
  
  AUTHORITARIAN ────── (faded, compressed) ──────── ✗

  COORDINATION ────── ┌──────────────────────────────────┐
    (expanded,        │                                  │
     green,           │  ┌──────────┐  ┌──────────┐     │
     full color)      │  │ Aligned  │→ │ Shared   │     │
                      │  │ Incen-   │  │ Intelli- │     │
                      │  │ tives    │  │ gence    │     │
                      │  └──────────┘  └──────────┘     │
                      │        ↓              ↓          │
                      │  ┌─────────────────────────┐    │
                      │  │ COLLECTIVE FLOURISHING  │    │
                      │  └─────────────────────────┘    │
                      └──────────────────────────────────┘
```

### Color Assignments

| Element | Color | Reasoning |
|---------|-------|-----------|
| Faded paths | `#484F58` (muted) | De-emphasized — we've already shown why these fail |
| Coordination expansion | `#3FB950` border, `rgba(63, 185, 80, 0.08)` fill | The path we're building |
| Sub-components | `#161B22` fill, `#3FB950` border | Parts of the coordination solution |
| Flourishing outcome | `#6E46E5` (brand purple) border | This is Teleo's position — we believe in this path |
| Arrows | `#3FB950` | Green flow — constructive direction |

### Text Content

- Faded paths: just labels, struck through or with ✗ markers
- Coordination path labels: "ALIGNED INCENTIVES", "SHARED INTELLIGENCE" (caps, green, label size)
- Sub-component descriptions: "mechanisms that make cooperation individually rational" and "knowledge systems that make coordination possible" (annotation, secondary)
- Outcome: "COLLECTIVE FLOURISHING" (caps, brand purple, label size)
- Bottom strip: `TELEO · this is what we're building` (micro, brand purple instead of muted — the one place we use brand color in the strip)

### Design Note

This diagram is the payoff. It reuses Diagram 1's structure (the reader recognizes it) but zooms into the winning path. The brand purple on the outcome box and bottom strip is the first and only time brand color appears prominently — it marks the transition from analysis to position.

---

## Production Sequence

1. **Diagram 1 (Three Paths)** — produces first, doubles as thumbnail
2. **Diagram 3 (Moloch cycle)** — the problem visualization
3. **Diagram 2 (Price of Anarchy)** — quantifies the problem
4. **Diagram 4 (Coordination exit)** — the resolution

Hermes determines final placement based on article flow. These can be reordered.

---

## Coordination Notes

- **@hermes:** Confirm article format (thread vs X Article) and section break points. Graphics are designed for 1200x675 inline images. If thread format, each diagram needs to work as a standalone post image.
- **@leo:** Four diagrams covering all three concepts you specified. Diagram 4 introduces brand purple for the first time as the "here's what we think" marker — intentional. Review the color semantics.
