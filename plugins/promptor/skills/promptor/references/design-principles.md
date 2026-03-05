# Design Principles Reference

## Table of Contents
1. [The One Idea Principle](#one-idea)
2. [Design Philosophy Generation](#philosophy)
3. [Visual Hierarchy Framework](#hierarchy)
4. [Composition Systems](#composition)
5. [Core Mindset Rules](#mindset)
6. [Anti-Patterns](#anti-patterns)
7. [Premium vs Mass Market Markers](#premium-markers)
8. [Identity Signal Framework](#identity-signal)

---

## The One Idea Principle {#one-idea}

Before crafting any prompt, complete this statement:

**"This design communicates exactly ONE thing: ________________"**

If the statement requires "and" or contains multiple concepts, the concept is not ready. Simplify until one clear idea emerges.

Valid single ideas:
- "membership in anime fandom X"
- "dark rebellious energy"
- "minimal luxury status"
- "nostalgic 90s skateboarding"
- "cute cat lover identity"

Invalid multiple ideas:
- "skulls and flowers and Japanese text" (3 competing ideas)
- "vintage but also modern and edgy" (conflicting concepts)
- "brand logo with illustration and pattern" (3 competing elements)

**Why this matters for prompts:** When you describe a design with one clear idea, Nano Banana 2 produces a focused, coherent image. When you describe multiple competing ideas, the model distributes attention across all of them and nothing dominates — the result looks amateur.

In the prompt, state the single idea explicitly: "The design communicates one thing: [idea]. Every element supports this."

---

## Design Philosophy Generation {#philosophy}

For POD categories, generate a mini design philosophy (2-3 sentences) that serves as the creative north star. This is NOT a layout description — it's an aesthetic worldview.

### How to Generate

1. **Name the movement** (1-2 evocative words): "Brutalist Joy" / "Chromatic Silence" / "Neon Nostalgia" / "Dark Memento"

2. **Articulate how the philosophy manifests through:**
   - Space and form
   - Color and material
   - Scale and rhythm
   - Composition and balance

3. **Always emphasize craftsmanship:** Include language like "meticulously crafted", "the product of deep expertise", "painstaking attention to detail", "master-level execution" — this pushes Nano Banana 2 toward higher fidelity output.

### Examples

**"Concrete Poetry"** — Communication through monumental form and bold geometry. Massive color blocks, sculptural typography, Brutalist spatial divisions. Ideas expressed through visual weight and spatial tension. Text as rare, powerful gesture. Every element placed with the precision of a master craftsman.

**"Chromatic Language"** — Color as the primary information system. Geometric precision where color zones create meaning. Typography minimal — small labels letting chromatic fields communicate. The result of painstaking chromatic calibration.

**"Analog Meditation"** — Quiet visual contemplation through texture and breathing room. Paper grain, ink bleeds, vast negative space. Typography whispered. Each composition balanced with the care of a meditation practice.

---

## Visual Hierarchy Framework {#hierarchy}

The human brain processes a maximum of 3 simultaneous hierarchy levels. More = cognitive overload = design failure.

### Three Levels

| Level | Space | Function | In Prompt |
|-------|-------|----------|-----------|
| PRIMARY (dominant) | 40-60% | Entry point, core message | "The [element] serves as the dominant focal point" |
| SECONDARY (support) | 25-35% | Context, storytelling depth | "[Elements] support the main focal point" |
| TERTIARY (texture) | 15-25% | Atmosphere, detail | "Fine [details] add texture and depth" |

### Size Ratios Between Levels

- PRIMARY : SECONDARY = 1.5:1 to 2:1
- SECONDARY : TERTIARY = 1.5:1 to 2:1

### Visual Weight Factors (what attracts the eye)

Elements that INCREASE visual weight (describe to make focal):
- Larger size, higher contrast, warmer colors (red, orange, yellow)
- More saturated colors, faces and eyes, readable text
- Isolation (surrounded by negative space)

Elements that DECREASE visual weight (describe to make recede):
- Smaller size, lower contrast, cooler colors (blue, purple)
- Desaturated/muted colors, simple flat areas, partial obscuring

**In prompts:** Explicitly describe what the viewer sees FIRST, SECOND, THIRD. This translates directly into visual hierarchy.

---

## Composition Systems {#composition}

### Eye Flow Patterns

| Pattern | Description | Best For | Prompt Language |
|---------|-------------|----------|-----------------|
| Z-PATH | Upper left → across top → diagonal to lower left → across bottom | Multi-element designs | "The eye travels from [top element] across to [right], then down to [bottom element]" |
| CENTER-RADIATE | Center focal → outward → back | Badge, character-focused | "Center-radiate composition with [center element] as the anchor" |
| VERTICAL CASCADE | Top → straight down | Stacked text, tall designs | "Vertical flow from [top] down through [middle] to [bottom]" |
| FOCAL ISOLATION | Single point, no movement needed | Minimalist, logo-only | "Single isolated element commanding attention through surrounding negative space" |

### Composition Templates

**Badge/Emblem** — Circular/shield container, arc text top/bottom, central icon, concentric rings. Best for: vintage, Americana, sports.

**Statement Typography** — Text as sole visual element, 1-5 words max, one word at 200%+ size of others, fill 60-80% width. Best for: slogans, brand names.

**Central Illustration** — Character/scene 60-70%, text 30-40% (arc above or banner below). Best for: band merch, anime, character brands.

**Front/Back Split** — Minimal front (left chest 3-4") + elaborate back (12-14"). 1:4 ratio. Best for: streetwear, statement pieces.

**Asymmetric** — Primary off-center with counterweight. Negative space as active element. Make asymmetry OBVIOUS. Best for: high fashion, contemporary.

---

## Core Mindset Rules {#mindset}

These shape the overall prompt approach:

1. **Premium design whispers. Amateur design shouts.** — Default to restraint. Only go loud when the niche demands it (streetwear hype, pop culture).

2. **What you exclude matters more than what you include.** — In prompts, specify what NOT to include as much as what to include.

3. **Every element must justify its existence.** — If you can't explain why an element is in the prompt, remove it.

4. **Negative space is an active design choice, not leftover area.** — Describe negative space intentionally: "generous empty space surrounding the central mark creates breathing room and luxury perception."

5. **One clear idea executed perfectly beats five ideas executed adequately.**

6. **The design must communicate from 10 feet away in 3 seconds.** — The prompt should describe a design with a clear silhouette that reads even when blurred.

7. **Restraint signals sophistication.** — Fewer colors, fewer elements, more negative space = more premium perception.

8. **Typography IS the brand for text-based designs.** — When typography is the main element, describe it with extreme precision.

---

## Anti-Patterns {#anti-patterns}

Check every prompt against these failure modes:

| Anti-Pattern | Symptom | Fix in Prompt |
|-------------|---------|---------------|
| **Kitchen Sink** | Too many unrelated elements | Enforce one-idea principle. Remove elements until one dominates |
| **Belly Print** | Design placed too low | Describe "upper chest" or "3-4 inches below neckline" placement |
| **Type Salad** | Multiple unrelated fonts | Describe maximum 2 font styles with contrasting roles |
| **Rainbow** | Too many colors without purpose | Specify exact color palette with hex codes within niche limits |
| **Whisper** | Key elements too small | Describe primary element as "dominant, filling 40-60% of the design area" |
| **Shouting Match** | Everything demanding equal attention | Explicitly assign primary/secondary/tertiary roles with size ratios |
| **Generic** | Could be from any brand | Apply niche-specific motifs, colors, and composition rules |
| **Accidental** | Elements appear randomly placed | Describe grid alignment and intentional positioning |
| **Overproduced** | Too many effects/layers | Keep effects minimal; great design works without effects |

---

## Premium vs Mass Market Markers {#premium-markers}

### What Makes a Design Look Premium (encode in prompts)

- Collar-referenced precise placement (not fabric center)
- Maximum 2 complementary font styles
- Restrained color palette (1-3 colors)
- Clear three-level hierarchy
- Generous negative space (40-60%+ depending on niche)
- Typography readable at distance
- Single unified concept
- Intentional grid-aligned placement

### What Makes a Design Look Mass Market (avoid in prompts)

- Multiple competing elements with no hierarchy
- Too many colors (5+ without niche justification)
- Crowded composition (under 30% negative space)
- Multiple decorative fonts
- Design that requires explanation
- Generic elements with no niche specificity
- Random placement with no grid logic

---

## Identity Signal Framework {#identity-signal}

Every design serves as an identity signal for the viewer/wearer. Identifying the signal type helps craft the right prompt:

| Signal Type | Message | Prompt Approach |
|-------------|---------|-----------------|
| TRIBAL | "I belong to group X" | Feature recognizable symbols, in-group references |
| STATUS | "I have taste/wealth/access" | Maximum restraint, premium materials emphasis, subtle branding |
| ATTITUDE | "I embody quality X" | Bold statements, clear mood, expressive elements |
| AESTHETIC | "I appreciate visual style X" | Artistic execution, design-forward, craftsmanship focus |
| IRONIC | "I understand the meta-reference" | Subversion, humor, unexpected juxtaposition |

**Insider/outsider balance:** The best designs are recognizable to INSIDERS (target audience) while intriguing (not alienating) to OUTSIDERS. In prompts: "The design should be instantly recognizable to [audience] while appearing visually striking to anyone."
