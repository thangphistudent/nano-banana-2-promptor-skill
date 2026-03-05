# Nano Banana 2 Prompt Patterns Reference

## Table of Contents
1. [Core Prompting Principles](#core-principles)
2. [Camera & Lens Specifications](#camera-specs)
3. [Lighting Setups](#lighting)
4. [Platform Aspect Ratios](#aspect-ratios)
5. [Text Rendering Rules](#text-rendering)
6. [Category-Specific Patterns](#category-patterns)
7. [Example Prompts by Category](#examples)

---

## Core Prompting Principles {#core-principles}

Nano Banana 2 is a **thinking model** that understands creative intent, spatial reasoning, and visual physics. These principles are non-negotiable:

1. **Narrative over keywords** — "Create a warm lifestyle photograph of a handcrafted ceramic mug resting on a weathered oak table beside an open book" crushes "mug, ceramic, table, book, warm, lifestyle, 4k, masterpiece"

2. **Describe the scene, don't list attributes** — Write as if directing a photographer or set designer. Explain the creative vision.

3. **Specificity creates quality** — "Weathered ceramic bowl with visible glaze cracks catching afternoon light" produces dramatically better results than "old bowl"

4. **Camera language = photorealism** — The model translates real camera specifications into precise visual behavior. Naming a lens focal length is worth more than 10 quality adjectives.

5. **Film stock as aesthetic shorthand** — "Shot on Kodak Portra 400" instantly communicates warm tones, fine grain, and a specific color science. Other useful references: Fuji Pro 400H (cooler tones), Kodak Ektar 100 (vivid saturation), Ilford HP5 (classic B&W grain).

6. **Ignore quality modifiers** — Do NOT use "4k, ultra HD, masterpiece, best quality, highly detailed" — Nano Banana 2 ignores these. Quality comes from descriptive specificity, not quality keywords.

7. **Prompt length sweet spot** — 100-250 words. Enough to guide, not enough to confuse. Start simple, add detail incrementally if refining.

8. **Cultural shorthand works** — "Wes Anderson color palette" or "National Geographic editorial style" communicates rich aesthetic directions efficiently.

---

## Camera & Lens Specifications {#camera-specs}

Use these for photorealistic categories (product_hero, lifestyle, social_media with photo style):

### By Purpose

| Purpose | Camera | Lens | Aperture | Notes |
|---------|--------|------|----------|-------|
| Product hero shot | Sony A7R IV | 85mm macro | f/2.8 | Sharp detail, shallow DOF |
| Product flat lay | Canon 5D Mark IV | 50mm | f/8 | Deep focus, even sharpness |
| Portrait/lifestyle | Sony A7III | 85mm | f/1.4-f/1.8 | Creamy bokeh, subject isolation |
| Wide lifestyle scene | Sony A7III | 35mm | f/2.8 | Environmental context |
| Food/drink | Canon R5 | 100mm macro | f/2.8 | Tight detail, texture emphasis |
| Architecture/interior | Canon 5D | 24mm tilt-shift | f/11 | Straight lines, deep focus |
| Fashion editorial | Hasselblad 500C | 80mm | f/2.8 | Medium format quality |

### Aperture Guide

- **f/1.4-f/2.0** — Maximum background blur, dreamy bokeh. Best for portraits, single-product isolation
- **f/2.8-f/4.0** — Moderate depth. Background visible but soft. Good for lifestyle with context
- **f/5.6-f/8.0** — Deep focus. Multiple objects sharp. Best for flat lays, group shots
- **f/11-f/16** — Maximum sharpness edge-to-edge. Architecture, detailed product arrays

---

## Lighting Setups {#lighting}

### Product Photography Lighting

| Setup | Description | Best For |
|-------|-------------|----------|
| Single softbox key | Soft directional light from upper-left, gentle shadows on right | Clean product shots, beauty |
| Three-point | Key light (45 deg), fill (opposite, dimmer), rim light (behind) | Professional product, fashion |
| Natural window | Soft diffused daylight from large window, light shadow side | Lifestyle, food, organic products |
| Dramatic single source | Hard directional light, deep shadows | Luxury, moody, premium products |
| Flat/even | Multiple soft sources, minimal shadows | E-commerce catalog, flat lays |
| Golden hour | Warm low-angle natural light, long shadows | Outdoor lifestyle, warm aesthetics |
| Studio HDRI | Even, controlled studio illumination | Clean product isolation |

### Lighting Language for Prompts

Instead of just naming the setup, describe the effect:
- "Soft key light from upper-left casting gentle shadows that define the product's contours"
- "Golden hour sunlight streaming through a window, creating warm pools of light on the surface"
- "Dramatic single-source spotlight with deep shadows creating a sense of luxury and mystery"
- "Even, diffused studio lighting that reveals every texture and detail without harsh shadows"

---

## Platform Aspect Ratios {#aspect-ratios}

| Platform/Use | Ratio | Pixels (4K) | Prompt Language |
|-------------|-------|-------------|-----------------|
| Instagram feed | 4:5 | 3200x4000 | "vertical social post format" |
| Instagram story/Reels | 9:16 | 2160x3840 | "vertical full-screen story format" |
| Instagram square | 1:1 | 4000x4000 | "square format" |
| Facebook feed | 4:5 or 1:1 | 3200x4000 | "social media feed format" |
| Pinterest | 2:3 | 2667x4000 | "tall vertical pin format" |
| TikTok | 9:16 | 2160x3840 | "vertical video thumbnail format" |
| YouTube thumbnail | 16:9 | 3840x2160 | "widescreen landscape format" |
| Web banner | 16:9 or 21:9 | 3840x2160 | "widescreen banner format" |
| Email header | 3:1 | 3600x1200 | "wide horizontal banner" |
| POD t-shirt | 4:5 or 3:4 | 3200x4000 | "vertical print-ready format" |
| POD mug wrap | 11:4.5 | 4400x1800 | "wide horizontal wrap format" |
| POD poster | 2:3 or 3:4 | varies | "vertical poster format" |
| POD phone case | 9:19.5 | varies | "tall narrow vertical format" |

---

## Text Rendering Rules {#text-rendering}

Nano Banana 2 has 95%+ text rendering accuracy. To maximize it:

1. **Always wrap text in quotation marks**: `"MEMENTO MORI"` not just MEMENTO MORI
2. **Describe the font style, not the font name**: "bold condensed sans-serif" not "Bebas Neue"
3. **Specify placement**: "centered below the main graphic" or "arced along the top edge"
4. **Keep text short**: Headlines under 5 words render most reliably
5. **Specify case**: "ALL-CAPS" or "lowercase" explicitly
6. **For multiple text elements**, describe hierarchy: "large headline text above, smaller tagline below"
7. **Describe integration**: "text integrated into the design as a visual element" vs "text overlaid on top"

### Font Style Descriptions (use these instead of font names)

| Desired Look | Prompt Description |
|-------------|-------------------|
| Bebas/Futura | "bold condensed geometric sans-serif, ALL-CAPS" |
| Cloister Black | "ornate gothic blackletter with sharp serifs" |
| Helvetica Bold | "clean modern sans-serif, heavy weight" |
| Script/cursive | "flowing hand-written script with natural curves" |
| Distressed | "weathered, partially worn sans-serif with grunge texture" |
| Retro | "rounded retro display font with 70s character" |
| Stencil | "military-style stencil lettering with characteristic gaps" |

---

## Category-Specific Patterns {#category-patterns}

### Product Hero

```
Formula: "Create a [lighting] product photograph of [detailed product description]
on/against [surface/background]. Shot with [camera] [lens] at [aperture].
[Lighting description]. [Composition notes]. [Mood/atmosphere]."
```

Key elements: camera hardware, specific surface material, lighting direction and quality, product details (texture, finish, color), atmosphere.

### Lifestyle

```
Formula: "Create a [mood] lifestyle photograph showcasing [product] in [real-world setting].
[Environmental details — props, furniture, plants]. [Lighting — natural preferred].
[Human interaction if any]. Shot with [camera] [lens]."
```

Key elements: environmental storytelling, natural lighting, contextual props, aspirational setting, human touch.

### Social Media

```
Formula: "Create a [platform]-optimized [style] image of [subject].
[Composition for scroll-stopping impact]. [Bold colors/high contrast].
[Aspect ratio]. [Text if any, in quotes]."
```

Key elements: platform-specific ratio, high visual impact in first 50ms, bold colors, clear focal point, text integration if needed.

### Marketing Banner

```
Formula: "Create a [width:height] marketing banner for [product/campaign].
[Product positioned in left/right third]. [Large negative space zone on opposite side
for text overlay]. [Brand colors]. [Clean, professional composition]."
```

Key elements: deliberate negative space for copy overlay, brand color integration, clean zones, product positioning rules.

### Infographic

```
Formula: "Create a [style] infographic about [topic]. [Grid/bento layout description].
[Module descriptions with content]. [Color coding system]. [Icon style].
[Aspect ratio — usually 2:3 or 4:5 for vertical]."
```

Key elements: clear grid structure, data hierarchy, icon consistency, color coding, readable at glance.

---

## Example Prompts by Category {#examples}

### Product Hero — Luxury Headphone

"Create a cinematic product photograph of a matte-black wireless headphone on a polished obsidian surface. Shot with Sony A7R IV, 85mm macro lens at f/2.8, 45-degree product angle. Single soft key light from upper-left creates gentle shadows that define the headphone's contours, with a subtle reflection in the obsidian surface. Deep shadows on the right add drama and luxury. The headphone's ear cushion texture is clearly visible — soft leather grain catching the light. Dark, moody atmosphere. 4:5 aspect ratio, 4K resolution."

### Lifestyle — Bookshelf Speaker

"Create a warm, inviting lifestyle photograph showcasing a compact walnut bookshelf speaker in a cozy reading nook. The speaker sits on a mid-century modern side table beside a plush armchair with a knitted throw blanket. A half-drunk cup of coffee and an open paperback add lived-in charm. Warm afternoon light streams through linen curtains, casting soft shadows across the scene. Shot with Sony A7III, 35mm lens at f/2.8. The composition draws the eye from the warm light to the speaker naturally. Aspirational but attainable — the kind of moment you want to step into."

### POD T-Shirt — Gothic Skull

"Create a dark gothic illustration of a highly detailed human skull with ornate filigree engravings carved into the bone surface. Blooming roses with thorned vines intertwine through the eye sockets and jaw, their petals showing individual vein details. The composition follows a center-radiate pattern — skull as the dominant focal point surrounded by organic flourishes that draw the eye outward and back. Rendered in a hand-drawn etching style with meticulous crosshatching, suggesting countless hours of painstaking craftsmanship. Color palette strictly limited to bone white and blood red on a pure solid black background. Sharp edges between design and background with no gradients, no ambient shadows, no noise. 4:5 vertical format, 4K resolution."

### Social Media — Instagram Product Feature

"Create a vibrant, scroll-stopping Instagram feed image featuring a artisanal honey jar with a hand-lettered label reading \"GOLDEN GROVE\" positioned on a rustic wooden board with a honey dipper and scattered wildflowers. Morning sunlight creates a golden backlit glow through the honey, making it luminous. Shot with Canon R5, 100mm macro at f/2.8 for tight detail with dreamy background blur. Bold warm color palette — amber, gold, cream, forest green from the herbs. The composition places the jar at the left-third power point with the honey dipper creating a diagonal leading line. 4:5 vertical format, 4K resolution."
