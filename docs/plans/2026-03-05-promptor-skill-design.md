# Nano Banana 2 Promptor Skill — Design Document

## Purpose

Automatically generate optimized Nano Banana 2 (Gemini 3.1) image generation prompts from natural conversation context. Specializes in ecommerce, marketing, and print-on-demand graphic design.

## Trigger

Auto-activates when user discusses creating/generating designs, graphics, or images for products, social media, marketing, or POD. No slash command required.

Intent signals: create/generate/make + design/graphic/image, product type mentions (mug, t-shirt, poster), platform mentions (instagram, etsy, facebook), POD context (printful, redbubble), marketing visuals, nano banana/gemini mentions.

## Input

`context` — any format (free-form text, structured key-value, or minimal keyword). The skill detects and infers all needed dimensions.

## Architecture

```
USER INPUT (any format)
        |
        v
  1. CONTEXT PARSER --> extracts/infers 8 dimensions
        |
        v
  2. CATEGORY ROUTER
        |
   +----+----+
   v         v
 POD       COMMERCIAL
 PATH      PATH
   |         |
   +----+----+
        |
        v
  3. PROMPT COMPOSER --> narrative prompt + anti-pattern guards
        |
        v
  4. JSON OUTPUT
```

### Phase 1: Context Parser

Detects 8 dimensions from any input format:

| Dimension | Description |
|-----------|-------------|
| subject | Core product/object/concept |
| category | One of 10 use cases |
| audience | Target demographic/psychographic |
| purpose | What the image is for |
| style_hints | Any style direction |
| text_content | Text to include in image |
| brand_voice | Tone/personality |
| constraints | What to avoid/include |

Infers missing dimensions from context clues (e.g., category=pod_tshirt + no style -> infer from audience/subject via cookbook niche modules).

### Phase 2: Category Router

Routes to two pipelines:

**POD Path** (t-shirt, mug, poster, wall art):
- Selects niche module from cookbook (10 modules)
- Generates mini design philosophy for creative direction
- Applies cookbook rules (color limits, negative space, typography, composition)
- Sets background: solid black or white for AI removal

**Commercial Path** (product hero, social media, banner, lifestyle, etc.):
- Applies camera/lens specifications
- Platform-optimized composition and aspect ratios
- Nano Banana 2 prompting best practices

### Phase 3: Prompt Composer

Assembles narrative-style prompt (not keyword lists) using formula:
`Style + Subject + Setting + Action + Composition + Technical`

Applies anti-pattern guards:
- No kitchen sink (too many elements)
- No poor hierarchy (everything competing)
- Correct negative space for niche
- One clear idea principle

### Phase 4: JSON Output

```json
{
  "context_analysis": {
    "detected": { ... },
    "inferred": { ... },
    "design_philosophy": "..." // POD only
  },
  "prompt_components": {
    "style": "...",
    "subject": "...",
    "setting": "...",
    "composition": "...",
    "typography": "...",
    "lighting": "...",
    "technical": "...",
    "constraints": "..."
  },
  "assembled_prompt": "...",
  "metadata": {
    "model_target": "nano_banana_2",
    "aspect_ratio": "...",
    "resolution": "...",
    "category": "...",
    "niche_module": "...",
    "design_rules_applied": [...]
  }
}
```

## 10 Supported Categories

1. Product hero shots
2. Lifestyle/contextual scenes
3. Social media graphics
4. POD t-shirts
5. POD mugs/accessories
6. POD posters/wall art
7. Marketing banners
8. Infographics
9. Logo/brand assets
10. Packaging mockups

## Key Rules

- Nano Banana 2 prefers narrative descriptions over keyword lists
- POD backgrounds: solid black (#000000) or white (#FFFFFF) auto-selected by design darkness for easy AI background removal (no transparent bg support)
- Design philosophy generation for POD creative categories
- Niche-specific rules from cookbook: typography, color limits, negative space targets, composition templates
- Anti-pattern guards from cookbook Section 9
- Camera/lens specs for product photography (Sony A7III, 85mm f/1.4, etc.)
- Platform-aware aspect ratios (Instagram 4:5, story 9:16, banner 16:9)
- Text rendering: wrap in quotes, descriptive font direction, bold sans-serif default
- Style inference: context-inferred (D) with commercially proven fallback (A)

## Design Intelligence Sources

- `docs/design-philosophy.md` — visual philosophy generation system
- `docs/tshirt-design-cookbook.md` — 10 niche modules, composition systems, color systems, typography, validation gates, anti-patterns, generation workflow
- `docs/graphic design fundamentals for t-shirt.md` — brand DNA patterns, validated placement dimensions, premium vs mass-market markers
- Research: Nano Banana 2 community prompts, Gemini image generation API docs, DeepMind prompt guide, ecommerce prompt engineering best practices
