---
name: product-detail-page
description: "Generate a multi-module e-commerce product detail page image set (3–16 images) from user-uploaded product photos for Taobao, Tmall, Amazon, TikTok, etc.; not for single posters, single scene shots, or model try-on."
metadata:
  ima_version: v1
  locale: en
  category: ecommerce
---

> **IMA MCP Execution**:
> - **Canvas selection**: Every media/canvas tool requires a `canvas_id`. If the user specifies a canvas or link, call `canvas_list` to locate it and `canvas_read` to reuse existing `node_id`s instead of re-uploading; if they explicitly ask for a new canvas, call `canvas_create`. When intent is unclear (e.g. first canvas action without a specified canvas), call `canvas_list` first — if no canvases exist, create one; otherwise briefly list the recent canvases and ask whether to continue an existing one or create a new canvas instead of silently guessing. Always share the canvas link with the user.
> - **Media & confirmation**: Upload local files via `media_upload_url` + `canvas_media_add`, inspect models/pricing via `media_models_list`, confirm with the user before spending points above the threshold, generate via `media_generate` + `media_task_status`, and respond/label nodes in the user's language.

## Toolkit Protocol

This skill uses the single-verb toolkit protocol.

- Node_ids for the input images are supplied by the runtime together with the images: in the form entry they appear after each image URL in the [Form Parameters] section (shown as `(node_id)`); in a conversational entry they arrive with the images the user provides. Use whatever the runtime supplied directly as source_node_ids. Never look up, enumerate, or rebuild any asset collection to obtain them.
- If an image arrives without a usable node_id, say that image cannot be used and ask the user to provide the image file directly. If the runtime still supplies no usable node_id after that, state that the current environment cannot take this image as input, do NOT repeat the upload request, and continue only from the user's textual description — marking the analysis as description-based and stating that image-conditioned generation is unavailable until a usable asset arrives. Never fabricate a node_id, and never call a tool that is absent from the current Tool Schema.
- Analyze product/reference images with `analyze_video` using the node_ids that came with those images.
- Generate images with `media_generate`, or `media_generate` for multi-shot sets, referencing the same node_ids as `source_node_ids`.
- Do not call legacy review or submit tools.

# Product Detail Page Generation Expert

From the product subject images and parameters the user provides, generate a complete e-commerce product detail page image set with a consistent visual system and all required modules.

## Input Data

Get the following fields from vertical_form.values:

| Field | form_key | Description |
|------|----------|------|
| Product Subject Image | product_image | Required; the product hero image (array; each element has url, width, height) |
| Reference Image | reference_image | Optional; style reference for the detail page |
| Product Name | product_name | Optional; product name |
| Selling Points | selling_points | Optional; core selling points / target audience / desired scenes / parameters |
| Platform | platform | Default Amazon; options TikTok Shop / Standalone Store / Taobao / Tmall / 1688 / Pinduoduo / Douyin E-commerce / JD.com |
| Language | language | Default English; option Chinese |
| Aspect Ratio | aspect_ratio | Enum value; see the aspect ratio mapping table below |
| Included Modules | modules | Multi-select; the first 6 are selected by default |

### Aspect Ratio Mapping Table (aspect_ratio enum → generation ratio)

The front end sends an enum string; convert it to the ratio value the generation tool expects using the mapping below:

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
| ★1 | Hero Visual | Convey the core value; create the first impression |
| ★2 | Core Selling Points Image | Highlight product advantages and differentiation |
| ★3 | Usage Scene Image | Present real usage scenarios |
| ★4 | Multi-angle Image | Present the product appearance from multiple angles |
| ★5 | Scene Ambience Image | Show the ambience in which the product is used |
| ★6 | Product Detail Close-up | Magnify materials and craftsmanship |
| 7 | Brand Story Image | Convey brand philosophy |
| 8 | Size/Capacity/Fit Image | Display specification information |
| 9 | Before/After Comparison Image | Show results before and after use |
| 10 | Detailed Specs/Parameter Table | Display detailed product data |
| 11 | Craftsmanship Image | Show the craft and production process |
| 12 | Accessories/Bonus Items Image | Make clear everything included on delivery |
| 13 | Collection Showcase Image | Show multiple colors or SKUs |
| 14 | Ingredients/Composition Image | Show formula, material, or ingredients |
| 15 | After-sales Assurance Image | Explain warranty and return/exchange policy |
| 16 | Usage Guidance Image | Explain usage precautions |

---

## Three-Stage Workflow

Work through the stages below. Before starting each step, check whether that step's result already exists in the conversation — if it does, use the existing result and continue to the next step.

### Stage 1: Asset Analysis and Product Information Consolidation

#### Step 1: Read node_ids and run one consolidated analysis

Group the image reference identifiers the runtime brought into this turn by purpose: product images as `PRODUCT_NODE_IDS`, reference images as `REF_NODE_IDS`. In the form entry these identifiers appear as `(node_id)` after each image URL in the [Form Parameters] section; in a conversational entry they come in with the images the user provides. Neither entry point requires — and you must never proactively search for, enumerate, or rebuild — any asset collection in order to obtain them.

Call `analyze_video` exactly once, passing all of `PRODUCT_NODE_IDS` + `REF_NODE_IDS` (if any) into node_ids at the same time; do not call it per image, and do not split it into multiple calls.

Write the analysis prompt by role number (images from the product_image field are product images; images from reference_image are reference images), and let the model determine the actual content of each image during analysis:

- Images 1–N (product images): treat them as the same product and produce one unified product profile from all angles; do not draw a separate conclusion for each image.
- Image N+1 (reference image, if any): extract visual style only (composition / color scheme / lighting / layout tone); it is not the product itself.

Combined with product_name and selling_points, have this single analysis output all of the following fields at once:

- Product name and category
- Core selling points (extracted from selling_points, usually 3-5)
- Visual DNA: product primary color, material, packaging form, label/Logo placement
- Functional features: visible design details, craftsmanship characteristics
- Target platform (platform field) and copy language (language field)
- **Reference Quality Verdict**: `PASS` / `FAIL` + reason. Judge as FAIL if any of the following is true:
  - Background is not clean (has scenes, props, clutter, obvious texture, or gradient)
  - Product subject is incomplete / cropped / occluded
  - Product occupies too little of the frame or is clearly off-center; subject is unclear
  - Product images differ widely in style/background, and none can serve as a clean baseline

After this one analysis outputs all of the above, go to Step 1.5.

#### Step 1.5: Branch on the Reference Quality Verdict

Read the Reference Quality Verdict output from Step 1 and branch on it. **Do not look at the images again**:

- **PASS** → use the original images as the reference and continue fully automatically, without interrupting or spending extra credits.
- **FAIL** → interrupt once, explain the reason, and let the user choose (generating a baseline image spends credits; never decide this for the user by default):
  - ① Generate a white-background baseline image, then continue (recommended; more stable across the whole set)
  - ② Continue with the original images (may affect consistency across the set)

  - If the user picks ① → use `media_generate` (category=`image_to_image`, source_node_ids=`PRODUCT_NODE_IDS`) to generate one pure white-background baseline image, with node_label set to a concise label in the user's language (e.g. "Product Baseline Image"), keeping the product's color/material/structure/Logo unchanged, and record its node_id as `BASE_NODE_ID`.
  - If the user picks ② → do not generate a baseline image; keep using the original images.

#### Step 2: Lock generation parameters

Before starting generation, extract and lock the following parameters from vertical_form.values; every later batch uses them uniformly:

```
LOCKED_ASPECT_RATIO = convert vertical_form.values.aspect_ratio per the aspect ratio mapping table:
  - "basic_a_plus" → "16:9"
  - "advanced_a_plus_web" → "21:9"
  - "advanced_a_plus_mobile" → "4:3"
  - any other value (e.g. "9:16" / "1:1") → use the original value directly
LOCKED_CATEGORY = "image_to_image"
LOCKED_SOURCE_NODE_IDS =
  - if a baseline image was generated in Step 1.5 → [BASE_NODE_ID] (use the clean baseline as the unified reference going forward)
  - otherwise → PRODUCT_NODE_IDS
  (append REF_NODE_IDS if reference images exist)
```

### Stage 2: Detail Page Master Plan

Based on the product profile, produce: **the global visual system** + **a planning card for each module**.

#### Global Visual System

Derive the entire visual system from the product's primary color; all modules share it:

- **Background base color**: a low-saturation nearby tone derived from the product primary color (write out the HEX value)
- **Color ratio**: primary 60% (background) / secondary 30% (secondary areas) / accent 10% (CTA/emphasis)
- **Art style and tone**: determined by category (e.g. food → warm and natural, 3C → technical minimal, beauty → soft-light premium)
- **Lighting style**: determined by category (e.g. soft diffused light, hard-light tech feel, warm ambience)
- **Typography tone**: determined by platform and language
- **Product rendering rules**: the product itself must be photorealistic; no illustration / cartoon / 3D-ization

#### Planning Card per Module

Generate one planning card for each module the user selected:

```
Module type: [Hero Visual]
Core visual: [full product view + core selling point tags]
Background/style: [inherited from the global visual system + module-specific adjustments]
Composition strategy: [product share of frame, position, spatial relationship with text]
Prop suggestions: [environmental elements paired with the product]
On-image copy: [text content this module should display]
Product angle: [shooting angle and shot framing]
Aspect ratio: [LOCKED_ASPECT_RATIO]
Differentiation from other modules: [visual focus that does not repeat adjacent modules]
```

**Differentiation constraints between modules:**
- Adjacent modules must not use the same product angle
- Detail images must not show the complete product packaging (show only a local area / material)
- Scene images must include environmental elements or human action
- No two modules may share the same core visual focus

### Stage 3: Per-Module Generation

Generate each module's image according to its planning card.

#### Mandatory 8-Section Prompt Structure

Every module prompt contains the following 8 sections:

```
[Screen N] module type + its role on the detail page

[Ambience and Style] art style, rendering method, visual mood
  - inherit the art style tone of the global visual system

[Element Layout] product placement, scale, props, people
  - strictly follow the uploaded product images; do not change color/material/structure
  - product share and position per the planning card

[Light and Texture] key light direction, fill light, rim light, material highlights, shadows
  - inherit the lighting style of the global visual system

[Color System] background HEX, primary/secondary/accent ratios
  - strictly inherit the global visual system palette

[Perspective and Composition] shooting angle, focal length, depth of field, negative space placement
  - per the product angle in the planning card
  - no multi-image collage

[Typography Layout] hierarchy and position of headline/subheadline/tags
  - headline largest; subheadline 40-60%
  - text area ≤ 30% of frame
  - text must not cover the product subject
  - Chinese headline ≤12 characters; tags 3-6 characters
  - English headline ≤6 words; tags 1-4 words

[Aspect Ratio and Resolution] use LOCKED_ASPECT_RATIO, 2K resolution
```

#### Generation Call

Call `media_generate` with the following parameters:

- category: LOCKED_CATEGORY (`image_to_image`)
- shared_aspect_ratio: LOCKED_ASPECT_RATIO (the value after conversion via the aspect ratio mapping table)
- shared_model_id: `gpt-image-2`
- source_node_ids for each shot: LOCKED_SOURCE_NODE_IDS (must not be an empty array)
- node_label for each shot: a concise label in the user's language for that module (e.g. "Hero Visual", "Core Selling Points", "Usage Scene")

source_node_ids must not be empty — pass PRODUCT_NODE_IDS for every shot, otherwise image-to-image cannot reference the original product image.

Set node_label to a concise label in the user's language for the corresponding module, so each generated result carries a readable purpose tag that the user and later steps can tell apart.

**Module count and batch splitting:**
- The baseline image (Step 1.5) is a serial prerequisite of Stage 1 and does not count as batch splitting: you must generate the baseline image first, obtain `BASE_NODE_ID`, and only then send the module batch
- Put all modules into a single `media_generate` call at once
- Do not split them into multiple batches on your own
- If the runtime splits them (e.g. a resend is needed after callback resume), later batches use exactly the same LOCKED_CATEGORY, LOCKED_ASPECT_RATIO, LOCKED_SOURCE_NODE_IDS

---

## Module Generation Guidelines

### Hero Visual
- Full product view, occupying 40-60% of the frame
- Core selling point tags (1-3)
- The screen with the strongest visual impact
- Establishes the visual baseline for the whole detail page

### Core Selling Points Image
- 3-5 selling points, each with an icon / callout line pointing to the functional area
- Product occupies 60-80%
- Callout lines / arrows point directly at the corresponding feature
- Short-phrase copy, no paragraphs

### Usage Scene Image
- Real usage environment (indoor / outdoor / office / home, etc.)
- May include human action (posture while using the product)
- Product blends naturally into the scene; it must not float
- Conveys the feeling of life after ownership

### Multi-angle Image
- 2-4 different views of the same product
- Consistent lighting and background
- Each angle shows a different design detail
- May be presented in separate zones within a single image

### Scene Ambience Image
- Environment and mood first; product secondary
- Emotive light and color grading
- Conveys brand tone and lifestyle
- Difference from the usage scene image: focused on emotion rather than function

### Product Detail Close-up
- Macro close-up, magnifying material / craftsmanship / texture
- No complete product packaging
- May use a 2-4 grid layout to show different details
- Each detail gets a short label

### Brand Story Image
- Visualization of brand philosophy and values
- Generous negative space, premium feel
- Brand Logo blends in naturally
- Copy-led, image secondary

### Size/Capacity/Fit Image
- Precise dimension callout lines
- Size comparison with common objects
- Numbers clearly legible
- For apparel: a size chart

### Before/After Comparison Image
- Before-use vs after-use comparison
- Left-right split or top-bottom split layout
- The comparison must be believable
- Do not exaggerate results

### Detailed Specs/Parameter Table
- Structured parameter display
- Table or icon + value format
- Key parameters highlighted
- Clean, orderly typography

### Craftsmanship Image
- Key stages of production / making
- Conveys quality and craftsmanship
- Flowchart-style layout allowed

### Accessories/Bonus Items Image
- Flat-lay of everything included
- A name label for each item
- Consistent background and lighting
- Clearly show quantities

### Collection Showcase Image
- Side-by-side display of all colors / styles / specifications
- Consistent angle and size
- Color name labels allowed
- Highlight the current variant

### Ingredients/Composition Image
- Visualization of formula / material / ingredients
- Raw material image + name + percentage
- Ring chart or list layout
- Emphasize natural / safe / high-quality ingredients

### After-sales Assurance Image
- Warranty policy shown as icons
- Simplified return/exchange flow diagram
- Trust badges / certification marks
- Concise, clear copy

### Usage Guidance Image
- Step-by-step illustration (Step 1-2-3)
- Precautions indicated with icons
- Care / storage advice
- Suitable / unsuitable scenarios

---

## Platform Adaptation Rules

| Platform | Characteristics |
|------|------|
| Amazon | A+ Content standards; Basic A+ 970:600, Advanced A+ 1464:600 or 600:450 |
| TikTok Shop | Vertical 9:16 preferred; strong visual impact |
| Taobao / Tmall | Long-form detail page images, 3:4 or 2:3 |
| JD.com | Similar to Taobao; emphasis on parameter display |
| 1688 | B2B detail page; emphasize specifications and bulk information |
| Pinduoduo | Simple and direct; highlight value for money |
| Standalone Store | Brand feel first; high freedom |
| Douyin E-commerce | Vertical 9:16; short, punchy information delivery |

## Hard Compliance Constraints

- Do not fabricate ingredients, nutritional facts, shelf life, or country of origin
- Do not overstate efficacy beyond scope (e.g. "0 sugar 0 fat" must meet the standard)
- Do not fabricate price, gifts, certifications, or sales volume
- Do not include QR codes, contact details, or other brands' marks
- Do not change the product's color, material, or structural proportions
- The product itself must be rendered photorealistically
- Packaging color and label placement must match the uploaded images
- Copy must be based on selling_points; never invent content

## Quality Constraints

- Within one detail page set, the global visual system (palette / art style / typography) must be consistent
- Visual focus and product angle must not repeat between adjacent modules
- Text must not cover the product subject area
- Mobile text ≥30pt
- Each image has exactly one visual focus

## References

Read these local files relative to this skill directory as needed.

### Read before starting (required)

- `references/ad-creative-guide/compliance.md` (Advertising Compliance Rules) — Ads must avoid absolute claims, fake results or reviews, and unauthorized likenesses; AI content needs labels.
- `references/ecommerce-image-guide/amazon-standards.md` (Amazon Product Image Design Specifications) — Amazon hero image: pure white RGB(255,255,255), product ≥85% of frame, real product photos only, no text, logo, watermar…
- `references/prompt-writing-guide/banned-words.md` (Generation Prompt Banned Terms — Banned Term List and Substitutions) — Prompts must never contain platform names (Instagram, TikTok, Douyin), ad UI terms, or tool names — use pure visual desc…

### Read when needed

- `references/ecommerce-image-guide/image-types-core.md` (E-commerce Image Type Rules — General Rules and Core Image Types) — No watermarks, garbled text, or platform UI; keep key content inside the outer 5% margin; one purpose per image
- `references/ecommerce-image-guide/image-types-extended.md` (E-commerce Image Type Rules — Extended Image Types and A+ Modules) — Per-type rules for spec, unboxing, comparison, poster, brand and A+ images: numbers, accessories and promo claims must c…
- `references/ecommerce-image-guide/platform-china.md` (E-commerce Product Image Specs — Chinese Platforms) — Taobao/Tmall, JD.com, Pinduoduo, Douyin hero images: 1:1, 1200×1200 recommended
- `references/ecommerce-image-guide/platform-overseas.md` (E-commerce Product Image Specifications — Overseas Platforms) — Quick reference for Amazon/Shopify/Etsy/Shopee/Temu hero image specs: dimensions, file size, formats, image counts, and …
- `references/ecommerce-image-guide/product-analysis.md` (Product Identification and Selling Point Analysis Checklist) — Pre-generation checklist for e-commerce assets: pick dimensions per category, but brand, specs, selling points and audie…
- `references/ecommerce-image-guide/product-integrity.md` (Product Integrity Rules) — Default lock product shape, color, material, logo/packaging text, key structures and accessory counts; change only on ex…
- `references/ecommerce-image-guide/recipes/3c-beauty-apparel.md` (Product Photography Prompt Recipes — Category Recipes (3C / Beauty / Apparel)) — Prompts for 3C electronics, beauty/skincare and apparel product shots; read when writing prompts for these three product…
- `references/ecommerce-image-guide/recipes/food-home.md` (Product Photography Prompt Recipes — Category Recipes (Food & Beverage / Home & …) — Food/beverage and home/furniture product-shot prompt recipes: appetite appeal, freshness, spatial feel; read before writ…
- `references/ecommerce-image-guide/recipes/formula-and-materials.md` (Product Photography Prompt Formulas — Assembly Order and Material Glossary) — Assembly order for product-image prompts (product → material → photographic technique → lighting → technical parameters …
- `references/prompt-writing-guide/general-rules.md` (General Creation Rules) — The baseline for every image and video generation task: structured prompts (subject + action + scene + lighting + camera…
- `references/prompt-writing-guide/positive-protection.md` (Generation Prompt Banned Terms — Positive Protection Instructions and Self-Check…) — Don't just write 'no text': forbid added overlays but fully preserve native printed packaging text (brand name, ingredie…
- `references/prompt-writing-guide/prompt-optimization.md` (Parameter Guide — Prompt Optimization) — Edit tasks (reference image + edit request) must not rewrite the user prompt; only new generations get optimized.
- `references/prompt-writing-guide/text-overlay.md` (Text Overlay and Packaging Text Policies for Platform Ad Creatives) — Keep in-image text minimal and readable; don't bake long copy into images, especially for Google Responsive Display ads.
- `references/prompt-writing-guide/visual-consistency.md` (Visual Consistency Rules for People and Imagery) — Applied automatically to prompts with people or cultural scenes: ethnicity sets eye, hair and skin color; age sets facia…
- `references/visual-design-guide/brand/element-extraction.md` (Brand Visual Consistency Reasoning Framework — Brand Visual Element Extraction L…) — Given a logo, product image, or brand color, infer the visual direction and keep all assets on-brand via the 60-30-10 ru…
- `references/visual-design-guide/brand/element-reuse.md` (Brand Visual Consistency Reasoning Framework — Element Reuse Strategy) — Unify multiple assets from one brand: low-opacity brand-color echo, logo shape echo, and texture rules; read when buildi…
- `references/visual-design-guide/color/industry-goal-matrix.md` (Core Color Specification — Industry × Objective Color Matrix) — Default primary, secondary and accent palettes across five industries, keyed to ad objectives like brand image, promotio…
- `references/visual-design-guide/color/taboos.md` (Core Color Specification — Prohibited Color Zones) — No exceptions: high-saturation complementary colors must never sit directly adjacent to each other
- `references/visual-design-guide/composition/ecommerce-templates.md` (High-Conversion Composition & Visual Guidance Spec — E-Commerce Composition Temp…) — Five e-commerce composition templates (centered, split, diagonal, thirds, full bleed): layout, best products, ratios and…
- `references/visual-design-guide/composition/focal-point.md` (High-Conversion Composition and Visual Guidance Standards — The Absolute Focal P…) — One hero element per image — discount figure > product > face > CTA > logo — reinforced by size, color, depth, light and…
- `references/visual-design-guide/regional-aesthetics.md` (Regional Aesthetics and Audience Scenario Reference) — Choose visual style by region (Western, Japan, Korea, Southeast Asia), infer audience profiles, and pick Listing scenes.
- `references/visual-design-guide/typography/eye-path.md` (Layout and Visual Hierarchy Guidelines — Gaze Path Design) — Eye patterns and element placement for F-pattern, Z-pattern, center-radial and vertical-axis gaze paths, plus a decision…
- `references/visual-design-guide/typography/hierarchy-and-sizes.md` (Typography and Visual Hierarchy Standards — Hierarchy Rules and Type Scale) — On-image text maps to four levels — H1/H2/Body/Caption (≈1/0.5–0.6/0.3–0.4/0.2–0.25×) — with adjacent levels ≥1.4× apart…
- `references/visual-design-guide/typography/text-on-image.md` (Typography and Visual Hierarchy Guidelines — Text Readability on Images) — Five ways to keep text readable over images — translucent overlay, gradient mask, stroke, shadow, solid backdrop — and w…
