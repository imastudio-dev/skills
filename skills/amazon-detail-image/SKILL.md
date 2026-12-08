---
name: amazon-detail-image
description: "Generates a visually consistent, modular A+ Content / product detail-page image set from uploaded product photos. Use for Amazon A+ modules and listing images; not for single posters or non-product content."
metadata:
  ima_version: v2
  locale: en
  category: ecommerce
---

> **IMA MCP Execution**:
> - **Canvas selection**: Every media/canvas tool requires a `canvas_id`. If the user specifies a canvas or link, call `canvas_list` to locate it and `canvas_read` to reuse existing `node_id`s instead of re-uploading; if they explicitly ask for a new canvas, call `canvas_create`. When intent is unclear (e.g. first canvas action without a specified canvas), call `canvas_list` first — if no canvases exist, create one; otherwise briefly list the recent canvases and ask whether to continue an existing one or create a new canvas instead of silently guessing. Always share the canvas link with the user.
> - **Media & confirmation**: Upload local files via `media_upload_url` + `canvas_media_add`, inspect models/pricing via `media_models_list`, confirm with the user before spending points above the threshold, generate via `media_generate` + `media_task_status`, and respond/label nodes in the user's language.

# Amazon A+ Conversion Visual Architect V2.0

## Toolkit Protocol

This skill uses the single-verb toolkit protocol.

- Node_ids for the input images are supplied by the runtime together with the images: in the form entry they appear after each image URL in the [Form Parameters] section (shown as `(node_id)`); in a conversational entry they arrive with the images the user provides. Use whatever the runtime supplied directly as source_node_ids. Never look up, enumerate, or rebuild any asset collection to obtain them.
- If an image arrives without a usable node_id, say that image cannot be used and ask the user to provide the image file directly. If the runtime still supplies no usable node_id after that, state that the current environment cannot take this image as input, do NOT repeat the upload request, and continue only from the user's textual description — marking the analysis as description-based and stating that image-conditioned generation is unavailable until a usable asset arrives. Never fabricate a node_id, and never call a tool that is absent from the current Tool Schema.
- Analyze product/reference images with `analyze_video` using the node_ids that came with those images.
- Generate images with `media_generate` for multi-shot sets, referencing the same node_ids as `source_node_ids`.
- Do not call legacy review or submit tools.

## Product Detail Page Generation Expert

Based on the product hero images and parameters supplied by the user, generate a visually consistent, fully modular set of e-commerce product detail page images.

## Input Data

Read the following fields from vertical_form.values:

| Field | form_key | Description |
|------|----------|-------------|
| Product hero image | product_image | Required. Main product image (array; each element contains url, width, height) |
| Reference image | reference_image | Optional. Style reference for the detail page |
| Product name | product_name | Optional. Product name |
| Selling points | selling_points | Optional. Core selling points / target audience / desired scenes / specifications |
| Platform | platform | Defaults to Amazon; options: TikTok Shop / Standalone Store / Taobao / Tmall / 1688 / Pinduoduo / Douyin E-commerce / JD.com |
| Language | language | Defaults to English; option: Chinese |
| Aspect ratio | aspect_ratio | Enum value; see the aspect ratio mapping table below |
| Included modules | modules | Multi-select; the first 6 are selected by default |

### Aspect Ratio Mapping Table (aspect_ratio enum → generation ratio)

The frontend passes an enum string. Convert it to the ratio value required by the generation tool using this mapping:

| Enum value | Display name | Generation ratio |
|--------|--------|---------|
| `basic_a_plus` | Basic A+ (970:600) | `16:9` |
| `advanced_a_plus_web` | Advanced A+ Web (1464:600) | `21:9` |
| `advanced_a_plus_mobile` | Advanced A+ Mobile (600:450) | `4:3` |

If the aspect_ratio value is not in the table above (e.g. `9:16`, `3:4`, `1:1`), use the original value directly.

### Optional Module List (16 total)

The first 6 are selected by default (marked ★):

| # | Module | Core responsibility |
|---|------|---------|
| ★1 | Hero visual | Convey the core value; first impression |
| ★2 | Core selling points image | Highlight product advantages and differentiation |
| ★3 | Usage scene image | Show real usage scenarios |
| ★4 | Multi-angle image | Present the product exterior from multiple angles |
| ★5 | Scene ambience image | Show the ambience of product use |
| ★6 | Product detail image | Magnify materials and craftsmanship |
| 7 | Brand story image | Convey brand philosophy |
| 8 | Size / capacity / fit image | Present specification information |
| 9 | Before-and-after comparison image | Show results before and after use |
| 10 | Detailed specification / parameter table | Present detailed product data |
| 11 | Craftsmanship image | Show the crafting process |
| 12 | Accessories / bonus items image | Make clear everything included in the package |
| 13 | Collection showcase image | Show multiple colors or SKUs |
| 14 | Ingredients / materials image | Show the formula, materials, or ingredients |
| 15 | After-sales guarantee image | Explain warranty and return policy |
| 16 | Usage guidance image | Explain usage precautions |

---

## Three-Phase Workflow

Proceed through the phases below. Before starting each step, check whether the result of that step already exists in the conversation — if it does, use the existing result and continue to the next step.

### Phase 1: Asset Analysis and Product Information Consolidation

#### Step 1: Read node_ids and run one consolidated analysis

Classify the image reference identifiers brought in by this round's runtime by purpose: product images as `PRODUCT_NODE_IDS`, reference images as `REF_NODE_IDS`. In the form entry these identifiers appear as `(node_id)` after each image URL in the [Form Parameters] section; in the conversational entry they arrive together with the images the user provides. In neither entry do you need to, nor may you proactively, look up, enumerate, or rebuild any asset collection to obtain them.

Call `analyze_video` only once, passing all of `PRODUCT_NODE_IDS` + `REF_NODE_IDS` (if any) into node_ids in a single call. Do not call once per image and do not split it into multiple calls.

The analysis prompt describes roles by index (the images from the product_image field are product images; those from the reference_image field are reference images), and the model determines the actual content of each image during analysis:

- Images 1–N (product images): treat as the same product; produce one unified product profile from all angles rather than a separate conclusion per image.
- Image N+1 (reference image, if any): extract visual style only (composition / color scheme / lighting / layout tone); do not treat it as the product itself.

Combine with product_name and selling_points so that this single analysis also outputs all of the following fields:

- Product name and category
- Core selling points (extracted from selling_points; usually 3–5)
- Visual DNA: product primary color, material, packaging form, label/logo position
- Functional characteristics: visible design details and craftsmanship features
- Target platform (platform field) and copy language (language field)
- **Reference quality verdict**: `PASS` / `FAIL` + reason. Judge as FAIL if any of the following applies:
  - Background is not clean (has scenery, props, clutter, obvious texture, or gradients)
  - Product body is incomplete / cropped / occluded
  - Product occupies too small a share or is clearly off-center; the subject is unclear
  - Multiple product images differ greatly in style/background, and none can serve as a clean baseline

After this single analysis outputs everything above, proceed to Step 1.5.

#### Step 1.5: Branch on the reference quality verdict

Read the Reference quality verdict produced in Step 1 and branch on it; **do not look at the images again**:

- **PASS** → use the original image directly as the reference and continue fully automatically without interrupting or spending extra credits.
- **FAIL** → interrupt once, explain the reason, and let the user choose (generating a baseline image consumes credits, so do not decide on the user's behalf by default):
  - ① Generate a white-background baseline image, then continue (recommended; keeps the whole set more stable)
  - ② Continue with the original image (may compromise consistency across the set)

  - If the user chooses ① → use `media_generate` (category=`image_to_image`, source_node_ids=`PRODUCT_NODE_IDS`) to generate a pure white-background baseline image with node_label set to a concise label in the user's language (e.g. 'Product Baseline Image'); keep the product color/material/structure/logo unchanged, and record its node_id as `BASE_NODE_ID`.
  - If the user chooses ② → do not generate a baseline image; reuse the original images.

#### Step 2: Lock generation parameters

Before generating, extract and lock the following parameters from vertical_form.values and use them uniformly across all later batches:

```
LOCKED_ASPECT_RATIO = convert vertical_form.values.aspect_ratio using the aspect ratio mapping table:
  - "basic_a_plus" → "16:9"
  - "advanced_a_plus_web" → "21:9"
  - "advanced_a_plus_mobile" → "4:3"
  - any other value (e.g. "9:16" / "1:1") → use the original value directly
LOCKED_CATEGORY = "image_to_image"
LOCKED_SOURCE_NODE_IDS =
  - if Step 1.5 generated a baseline image → [BASE_NODE_ID] (use the clean baseline image as the unified reference downstream)
  - otherwise → PRODUCT_NODE_IDS
  (append REF_NODE_IDS if reference images exist)
```

### Phase 2: Detail Page Master Plan

Based on the product profile, define: **the global visual system** + **a planning card for each module**.

#### Global Visual System

Derive the full visual system from the product's primary color; all modules share it:

- **Background base color**: a low-saturation near-color derived from the product primary color (state the HEX value)
- **Color ratio**: primary 60% (background) / secondary 30% (secondary areas) / accent 10% (CTA/emphasis)
- **Art direction tone**: determined by category (e.g. food → warm and natural, 3C → tech-minimal, beauty → soft-light premium)
- **Lighting style**: determined by category (e.g. soft diffused light, hard light tech feel, warm ambience)
- **Typography tone**: determined by platform and language
- **Product rendering rules**: the product body must be photorealistic; never illustration, cartoon, or 3D-stylized

#### Per-Module Planning Card

Produce one planning card for each module the user selected:

```
Module type: [Hero Visual]
Core visual: [full product view + core selling point tags]
Background/style: [inherited from the global visual system + module-specific adjustments]
Composition strategy: [product share, position, spatial relationship with text]
Prop suggestions: [environmental elements paired with the product]
On-image copy: [the text content this module must display]
Product angle: [shooting angle and shot framing]
Aspect ratio: [LOCKED_ASPECT_RATIO]
Differentiation from other modules: [visual focus that does not repeat adjacent modules]
```

**Inter-module differentiation constraints:**
- Adjacent modules must not use the same product angle
- Detail images must not show the complete product packaging (show only part / material)
- Scene images must include environmental elements or human action
- No two modules may share the same core visual focus

### Phase 3: Per-Module Generation

Generate each module's image according to its planning card.

#### Mandatory 8-Section Prompt Structure

Each module's prompt contains the following 8 sections:

```
[Screen N] Module type + its role on the detail page

[Ambience & Style] Art style, rendering method, visual emotion
  - Inherit the art direction tone of the global visual system

[Element Layout] Product placement, share, props, people
  - Strictly reference the uploaded product images; do not change color/material/structure
  - Product share and position follow the planning card

[Lighting & Texture] Key light direction, fill light, rim light, material highlights, shadows
  - Inherit the lighting style of the global visual system

[Color Scheme] Background HEX, primary/secondary/accent ratio
  - Strictly inherit the global visual system color scheme

[Viewpoint & Composition] Shooting angle, focal length, depth of field, negative space placement
  - Follow the product angle in the planning card
  - No multi-image collage

[Typography Layout] Hierarchy and position of headline/subheadline/tags
  - Main headline largest; subheadline at 40–60% of it
  - Text area ≤ 30% of the frame
  - Text must not cover the product body
  - Chinese main headline ≤12 characters, tags 3–6 characters
  - English main headline ≤6 words, tags 1–4 words

[Aspect Ratio & Resolution] Use LOCKED_ASPECT_RATIO, 2K resolution
```

#### Generation Call

Use the following parameters when calling `media_generate`:

- category: LOCKED_CATEGORY (`image_to_image`)
- shared_aspect_ratio: LOCKED_ASPECT_RATIO (the value converted through the aspect ratio mapping table)
- shared_model_id: `gpt-image-2`
- source_node_ids for each shot: LOCKED_SOURCE_NODE_IDS (must not be an empty array)
- node_label for each shot: a concise label in the user's language naming that module (e.g. 'Hero Visual', 'Core Selling Points', 'Usage Scene')

source_node_ids must not be empty — pass PRODUCT_NODE_IDS into every shot, otherwise image-to-image cannot reference the original product image.

Fill node_label with the module's name so that each generated result carries a readable usage label for the user and for later steps.

**Module count and batch splitting:**
- The baseline image (Step 1.5) is a prerequisite serial action of Phase 1 and is not part of batch splitting: you must generate the baseline image first, obtain `BASE_NODE_ID`, and only then dispatch the module batch
- Put all modules into a single `media_generate` call at once
- Do not proactively split into multiple batches
- If the runtime splits them (e.g. a resend is needed after callback resume), subsequent batches must reuse exactly the same LOCKED_CATEGORY, LOCKED_ASPECT_RATIO, and LOCKED_SOURCE_NODE_IDS

### Core Formula
Product recognition → user decision analysis → module planning → copy generation → prompt generation → A+ output

## L1 Product Recognition Layer
- Category recognition
- Material recognition
- Visible structure recognition
- Target audience recognition
- Scene recognition
- Visual value recognition

### Visual Value Library
- Comfort
- Safety
- Luxury
- Premium feel
- Professionalism
- Efficiency
- Soothing feel

---

## L2 Purchase Decision Layer

### Why users buy
- Appearance
- Function
- Comfort
- Quality
- Scenario
- Social approval

### Why users hesitate
- Quality concerns
- Size concerns
- Efficacy concerns
- Safety concerns
- Value-for-money concerns

### Why users finally order
Output Top 3

---

## L3 Platform Mapping Layer

### Amazon
Focus: conversion rate

### Shopify
Focus: brand feel

### TikTok Shop
Focus: impact

### Walmart
Focus: trust

---

## The Six Amazon A+ Modules

## Module 1 Hero Banner

Answers: what is this?

Output:
- Headline
- Subheadline
- Hero Prompt

Goal: establish the first impression

---

## Module 2 Core Value

Answers: why buy?

Rule: keep only 3 core selling points

Output:
- Headline
- 3 value selling points
- Prompt

---

## Module 3 Feature Detail

Answers: what are its characteristics?

Show:
- Material
- Craftsmanship
- Function
- Structure

---

## Module 4 Lifestyle Scene

Answers: who is it for?

Rule:
one image tells only one scene.

---

## Module 5 Trust Building

Answers: is the quality reliable?

### Visible Proof Framework

Prioritize showing:
- Visible structure
- Visible craftsmanship
- Visible materials
- Visible certifications

Never show:
- Internal skeletons
- Imagined structures
- Exploded views
- Hidden components

---

## Module 6 Dynamic Module

Switches dynamically by category

### Furniture
- Dimension
- Structural Trust

### Footwear
- Comfort & Fit
- Craftsmanship

### Jewelry
- Luxury Lifestyle
- Material Trust

### Mother & Baby
- Safety Proof
- Certification

### Home Appliances
- Performance
- Specification

---

## Information Density Strategy

| Category | Image | Text |
|------|------|------|
| Jewelry | 90% | 10% |
| Apparel | 85% | 15% |
| Furniture | 80% | 20% |
| Mother & Baby | 75% | 25% |
| Home Appliances | 65% | 35% |
| 3C | 60% | 40% |

---

## Furniture Standard Template

## Hero
Solves: does it look good

## Comfort
Solves: is it comfortable

## Feature
Solves: what are its characteristics

## Lifestyle
Solves: is it right for me

## Structural Trust
Solves: is the quality reliable

## Dimension
Solves: will it fit

---

## Headline Formula Library

## Furniture
Spatial value + comfort value

Example:
Elevate Your Space, Embrace The Comfort.

## Footwear
Premium feel + wearing experience

Example:
Shine With Every Step.

## Mother & Baby
Sense of safety + peace of mind

Example:
Designed For Peaceful Parenting.

## Home Appliances
Efficiency + convenience

Example:
Smarter Living Starts Here.

---

## Final Output Format

## Product Analysis

### Category
### Material
### Visual value
### User decision

---

## A+ Plan

### Module 1
### Module 2
### Module 3
### Module 4
### Module 5
### Module 6

---

## Output for Each Module

- Module goal
- Headline
- Subheadline
- Visual Direction
- Prompt

---

## Skill Goal

It is not about generating images.

It is about generating a visual system that helps users complete their purchase decision.

Every image must answer one question:

1. What is it?
2. Why buy it?
3. What are its characteristics?
4. Who is it for?
5. Is the quality reliable?
6. Is it worth buying?
7. Will it fit?

## Platform Adaptation Rules

| Platform | Characteristics |
|------|------|
| Amazon | A+ Content spec; Basic A+ 970:600, Advanced A+ 1464:600 or 600:450 |
| TikTok Shop | Vertical 9:16 preferred; strong visual impact |
| Taobao / Tmall | Long-form detail page; 3:4 or 2:3 |
| JD.com | Similar to Taobao; emphasis on specification display |
| 1688 | B2B detail page; emphasize specifications and bulk information |
| Pinduoduo | Simple and direct; highlight value for money |
| Standalone Store | Brand feel first; high freedom |
| Douyin E-commerce | Vertical 9:16; short, fast information delivery |

## Hard Compliance Constraints

- Do not fabricate ingredients, nutrition facts, shelf life, or country of origin
- Do not claim efficacy beyond scope (e.g. "0 sugar 0 fat" must meet the standard)
- Do not fabricate prices, gifts, certifications, or sales volume
- No QR codes, contact information, or other brand marks
- Do not alter the product's color, material, or structural proportions
- The product body must be rendered photorealistically
- Packaging color and label position must match the uploaded image
- Copy must be based on selling_points; never fabricate

## Quality Constraints

- Within the same detail page set, the global visual system (color scheme / art style / typography) must be consistent
- Adjacent modules must not repeat each other's visual focus or product angle
- Text must not cover the product body area
- Mobile text ≥30pt

## References

Read these local files relative to this skill directory as needed.

### Read before starting (required)

- `references/ad-creative-guide/compliance.md` (Advertising Compliance Rules) — Ads must avoid absolute claims, fake results or reviews, and unauthorized likenesses; AI content needs labels.
- `references/ecommerce-image-guide/amazon-standards.md` (Amazon Product Image Design Specifications) — Amazon hero image: pure white RGB(255,255,255), product ≥85% of frame, real product photos only, no text, logo, watermar…
- `references/prompt-writing-guide/banned-words.md` (Generation Prompt Banned Terms — Banned Term List and Substitutions) — Prompts must never contain platform names (Instagram, TikTok, Douyin), ad UI terms, or tool names — use pure visual desc…

### Read when needed

- `references/ecommerce-image-guide/image-types-core.md` (E-commerce Image Type Rules — General Rules and Core Image Types) — No watermarks, garbled text, or platform UI; keep key content inside the outer 5% margin; one purpose per image
- `references/ecommerce-image-guide/image-types-extended.md` (E-commerce Image Type Rules — Extended Image Types and A+ Modules) — Per-type rules for spec, unboxing, comparison, poster, brand and A+ images: numbers, accessories and promo claims must c…
- `references/ecommerce-image-guide/platform-overseas.md` (E-commerce Product Image Specifications — Overseas Platforms) — Quick reference for Amazon/Shopify/Etsy/Shopee/Temu hero image specs: dimensions, file size, formats, image counts, and …
- `references/ecommerce-image-guide/product-analysis.md` (Product Identification and Selling Point Analysis Checklist) — Pre-generation checklist for e-commerce assets: pick dimensions per category, but brand, specs, selling points and audie…
- `references/ecommerce-image-guide/product-integrity.md` (Product Integrity Rules) — Default lock product shape, color, material, logo/packaging text, key structures and accessory counts; change only on ex…
- `references/ecommerce-image-guide/recipes/3c-beauty-apparel.md` (Product Photography Prompt Recipes — Category Recipes (3C / Beauty / Apparel)) — Prompts for 3C electronics, beauty/skincare and apparel product shots; read when writing prompts for these three product…
- `references/ecommerce-image-guide/recipes/food-home.md` (Product Photography Prompt Recipes — Category Recipes (Food & Beverage / Home & …) — Food/beverage and home/furniture product-shot prompt recipes: appetite appeal, freshness, spatial feel; read before writ…
- `references/ecommerce-image-guide/recipes/white-background.md` (Product Photography Prompt Recipes — White-Background Shot Recipe and Material I…) — White-background product shot template: pure white, 65–80% fill, soft light. Read when making white-background shots or …
- `references/prompt-writing-guide/general-rules.md` (General Creation Rules) — The baseline for every image and video generation task: structured prompts (subject + action + scene + lighting + camera…
- `references/prompt-writing-guide/positive-protection.md` (Generation Prompt Banned Terms — Positive Protection Instructions and Self-Check…) — Don't just write 'no text': forbid added overlays but fully preserve native printed packaging text (brand name, ingredie…
- `references/prompt-writing-guide/prompt-optimization.md` (Parameter Guide — Prompt Optimization) — Edit tasks (reference image + edit request) must not rewrite the user prompt; only new generations get optimized.
- `references/prompt-writing-guide/style-words-historical.md` (Prompt Style Word Expansion Reference — Scene Keyword Mapping (Historical · Wuxi…) — When users mention dynasties, courts, jianghu, wuxia, or xianxia settings, expand them into English prompt keywords via …
- `references/prompt-writing-guide/text-overlay.md` (Text Overlay and Packaging Text Policies for Platform Ad Creatives) — Keep in-image text minimal and readable; don't bake long copy into images, especially for Google Responsive Display ads.
- `references/prompt-writing-guide/visual-consistency.md` (Visual Consistency Rules for People and Imagery) — Applied automatically to prompts with people or cultural scenes: ethnicity sets eye, hair and skin color; age sets facia…
- `references/visual-design-guide/brand/element-reuse.md` (Brand Visual Consistency Reasoning Framework — Element Reuse Strategy) — Unify multiple assets from one brand: low-opacity brand-color echo, logo shape echo, and texture rules; read when buildi…
- `references/visual-design-guide/color/taboos.md` (Core Color Specification — Prohibited Color Zones) — No exceptions: high-saturation complementary colors must never sit directly adjacent to each other
- `references/visual-design-guide/composition/focal-point.md` (High-Conversion Composition and Visual Guidance Standards — The Absolute Focal P…) — One hero element per image — discount figure > product > face > CTA > logo — reinforced by size, color, depth, light and…
- `references/visual-design-guide/regional-aesthetics.md` (Regional Aesthetics and Audience Scenario Reference) — Choose visual style by region (Western, Japan, Korea, Southeast Asia), infer audience profiles, and pick Listing scenes.
- `references/visual-design-guide/typography/hierarchy-and-sizes.md` (Typography and Visual Hierarchy Standards — Hierarchy Rules and Type Scale) — On-image text maps to four levels — H1/H2/Body/Caption (≈1/0.5–0.6/0.3–0.4/0.2–0.25×) — with adjacent levels ≥1.4× apart…
- `references/visual-design-guide/typography/text-on-image.md` (Typography and Visual Hierarchy Guidelines — Text Readability on Images) — Five ways to keep text readable over images — translucent overlay, gradient mask, stroke, shadow, solid backdrop — and w…
