---
name: ecom-image-ads
description: "Turns one uploaded product shot into ad-ready static ecommerce creative prompt packs for Google, Meta, Shopify and Amazon. Not for detail-page image sets, single posters or video ads."
metadata:
  ima_version: v1
  locale: en
  category: ecommerce
---

> **IMA MCP Execution**:
> - **Canvas selection**: Every media/canvas tool requires a `canvas_id`. If the user specifies a canvas or link, call `canvas_list` to locate it and `canvas_read` to reuse existing `node_id`s instead of re-uploading; if they explicitly ask for a new canvas, call `canvas_create`. When intent is unclear (e.g. first canvas action without a specified canvas), call `canvas_list` first — if no canvases exist, create one; otherwise briefly list the recent canvases and ask whether to continue an existing one or create a new canvas instead of silently guessing. Always share the canvas link with the user.
> - **Media & confirmation**: Upload local files via `media_upload_url` + `canvas_media_add`, inspect models/pricing via `media_models_list`, confirm with the user before spending points above the threshold, generate via `media_generate` + `media_task_status`, and respond/label nodes in the user's language.

# Ecom Image Ads

## Identity

Create ad-ready ecommerce image concepts from a single product image, or recreate the same proven creative form for a different product. The output is a structured prompt pack plus short overlay copy for static ads. It is not verified media-buying performance, and it is not a copied marketplace interface.

## Input

```json
{
  "product_image": "required",
  "reference_ad_image": "optional",
  "target_platform": "google / meta / shopify / amazon",
  "goal": "ctr / cvr / broad-testing",
  "template_family": "boost-sales-hero / winner-collage / ugc-showcase / marketplace-resize",
  "brand_mode": "preserve / omit",
  "offer_line": "optional",
  "badge_label": "optional",
  "headline": "optional",
  "subline": "optional",
  "cta": "optional"
}
```

If `target_platform`, `goal`, or `template_family` is missing, choose a safe default for broad testing and state the assumption before the prompt pack. Ask only when the missing choice would materially change the creative structure or compliance boundary.

## Core Goal

Turn one plain product shot into:

- click-focused ecommerce image ad concepts
- prompt packs for multiple static ad ratios
- recreations of user-provided creative structures for a new product

## Routing Boundaries

Use this skill for static ecommerce ad creative direction and prompt packs. Do not use it for ecommerce detail-page image sets, product UGC videos, actual campaign setup, bid or budget optimization, marketplace UI cloning, unsupported performance claims, or final legal approval of regulated advertising copy.

When the user asks for final generated images instead of prompts, use the governed image-generation capability when it is available. Do not invent an image API, browser workflow, marketplace exporter, or ad-platform integration. The fixed output set is always three separate generation tasks, one per format; never collapse formats into one shared-ratio batch.

## Process

### Step 1: Product Inspection

Read the source product image and preserve the real silhouette, proportions, material, packaging geometry, visible label areas, colors, surface finish, and branding. Use only visible or user-provided product facts. Do not invent awards, rankings, discounts, certifications, medical benefits, ingredient percentages, ratings, sales numbers, or before/after outcomes.

When product or reference images are available to the current runtime, analyze them before writing final prompts. The analysis must separate:

- product truth
- visible or user-provided claims
- reference ad layout grammar
- unsafe or unsupported claims to exclude

### Step 2: Creative Family Mapping

Choose the strongest visual route for the platform and goal:

- `boost-sales-hero`: large product hero, offer emphasis, clean benefit stack
- `winner-collage`: modular proof-style collage without unsupported metrics; include one product hero plus at least two visually distinct supporting modules derived from visible product details, such as a packaging macro crop, material or liquid texture, silhouette detail, or color swatch
- `ugc-showcase`: creator or social-proof framing without fake reviews or copied platform UI
- `marketplace-resize`: crop-safe adaptations for listing, feed, and retargeting ratios

If the user names a family, follow it unless it conflicts with the product, the reference image, or the platform boundary.

For `winner-collage`, a headline, badge, and CTA placed around one centered product do not satisfy the family on their own. Define the supporting modules explicitly in the render prompt and give each one a separate visual region. Supporting modules may reuse truthful crops or textures from the product image, but must not duplicate the product into inconsistent variants or introduce claims that are not visible or user-provided.

### Step 3: Format Recreation

If a reference ad is provided, preserve:

- layout logic
- card hierarchy
- hero emphasis
- offer or comparison rhythm
- visual density and spacing pattern

Do not preserve automatically:

- unsupported metrics
- competitor branding
- copyrighted marketplace UI
- exact slogans, badges, reviews, or protected creative assets
- claims not supported by the product image or the user brief

Recreate the structure as a transferable creative system for the user's product, not as a pixel copy.

### Step 4: Prompt Pack Generation

Output:

- 1 shared master render prompt
- 1 format-specific prompt derived from that same master contract
- short overlay copy
- ratio guidance for the selected ratio: `1:1`, `4:5`, or `16:9`

The user must select exactly one output ratio. Create exactly one independent image generation task from the product truth, copy contract, palette, typography, CTA treatment, and exclusion list. Bind the tool parameter on the task, not only in the prompt text:

- `square-1-1`: `aspect_ratio: "1:1"`
- `portrait-4-5`: `aspect_ratio: "4:5"`
- `landscape-16-9`: `aspect_ratio: "16:9"`

The task must use the original user-provided product image and the original reference image, when one exists. A generated result must never become the source for a later format unless the user starts a new explicit request.

Treat `4:5` as an exact, non-negotiable portrait requirement. Never silently substitute an approximate ratio such as `3:4`, `2:3`, or `1:1`. If the selected model cannot express exact `4:5`, choose an eligible model before generating. If no eligible model is available, stop before generation and report the unsupported ratio. Do not substitute `1.91:1` for a selected `16:9` value. Never omit the selected ratio and accept the default square canvas. Always send `count: 1`.

### Step 4.1: Single-Image Completion Gate

Treat the selected image as unfinished until its actual artifact has landed and passed format, product, copy, and visual-consistency review. A prompt, review card, placeholder, analysis result, or progress message does not complete the task. Do not mention or offer video unless the user makes a new explicit video request after this image is complete.

Before writing any render prompt, define an exact copy contract:

- `badge_label`: the exact short label to place in a badge or highlight card, if any
- `headline`: the exact headline
- `subline`: the exact support line
- `cta`: the exact call to action

Use these copy tokens verbatim across the main prompt, variations, and any governed image-generation handoff. Do not translate, paraphrase, or substitute synonyms, for example changing `WINNER` to `Top Pick`. If a requested token is unsupported or unsafe, replace it once in `Guardrails`, explain why, and then use the replacement consistently.

Each prompt must repeat product identity constraints and exclude unsupported claims. Keep overlay copy short enough for image generation and later design re-typesetting. Before submitting final image generation, self-check that every requested visible text token in the prompt matches the exact copy contract.

When an image is generated, review the resulting image against both the exact copy contract and the selected template family before reporting success. For `winner-collage`, reject or iterate any result that collapses to a single product hero with only a headline, badge, and CTA; it must contain the product hero and at least two distinct supporting visual modules. Do not call a flat background treatment a supporting module.

### Step 5: Canonical Render Prompt Template

Resolve every placeholder before returning or submitting a render prompt. Never expose an unresolved `{{VARIABLE}}` token to image generation.

Prompt variables:

- `{{PRODUCT_DESCRIPTION}}`: concise factual product identity
- `{{SIGNATURE_DETAILS}}`: silhouette, materials, colors, finish, packaging geometry, and other must-preserve details
- `{{DETAIL_1}}` and `{{DETAIL_2}}`: two truthful, visually distinct macro details for the portrait collage
- `{{BRAND_INSTRUCTION}}`: either preserve only visible branding, or omit all logos, brand names, labels, measurement marks, numerals, and packaging text
- `{{BADGE_INSTRUCTION}}`: exact optional badge text, or an explicit instruction to show no badge
- `{{HEADLINE}}`, `{{SUBLINE}}`, and `{{CTA}}`: resolved exact copy tokens
- `{{ACCENT_COLOR}}`: one high-contrast CTA color compatible with the product
- `{{BACKGROUND_COLOR}}`: a restrained neutral background compatible with the product
- `{{LAYOUT_BLOCK}}`: exactly one format block defined below

Shared master render prompt:

```text
Create a sophisticated, premium, product-first ecommerce static ad using the
attached product image as the only source of product truth.

PRODUCT FIDELITY
Preserve exactly one complete {{PRODUCT_DESCRIPTION}} as the product hero.
Accurately preserve {{SIGNATURE_DETAILS}}.
Keep the original silhouette, proportions, materials, surface finish and colors.
Do not redesign, simplify or reinterpret the product.

BRAND MODE
{{BRAND_INSTRUCTION}}
Do not invent branding, packaging text or product claims.

VISUAL DIRECTION
Use premium contemporary ecommerce art direction with restrained editorial
styling. Use a clean {{BACKGROUND_COLOR}} background, realistic studio lighting,
controlled soft shadows and crisp material definition. Make the product the
dominant visual subject. Keep the composition spacious, ordered and easy to scan.

EXACT COPY CONTRACT
{{BADGE_INSTRUCTION}}
Render the following text exactly, without translation or paraphrasing:
Headline: "{{HEADLINE}}"
Subline: "{{SUBLINE}}"
CTA: "{{CTA}}"

Use bold geometric sans-serif typography in dark charcoal. Give the headline
strong hierarchy while keeping it secondary to the product. Create one clear,
high-contrast CTA using a solid {{ACCENT_COLOR}} fill and light text. Apart from
colors naturally present in the preserved product, reserve {{ACCENT_COLOR}} for
the CTA only.

LAYOUT
{{LAYOUT_BLOCK}}

QUALITY CONSTRAINTS
Keep all text within a minimum 6% safe margin. Show exactly one complete product
hero. Supporting modules may show truthful macro crops but no second complete
product. Do not add props, decorative clutter, unsupported benefits, ratings,
reviews, discounts, marketplace UI or social-platform elements. Do not place text
over the product. The final image must remain readable at a 640-pixel preview size.
```

#### Layout A: Square Hero

```text
Use a 1:1 square canvas. Place one large complete product hero in the upper-center
area, occupying about 55% to 65% of the canvas height, with generous breathing
room. Place the copy stack below the product in this order: headline, subline,
then a compact high-contrast CTA. Keep the headline to two lines maximum. Maintain
a calm vertical hierarchy and make the product the strongest first-glance element.
```

#### Layout B: Portrait Detail Collage

```text
Use a 4:5 portrait canvas divided into three controlled sections. In the upper
55%, show one complete, uncropped product hero with the headline. In the middle
30%, show two equal side-by-side detail modules separated by one thin divider:
the left module is a truthful macro view of {{DETAIL_1}}, and the right module is
a truthful macro view of {{DETAIL_2}}. The modules must be visually distinct and
must not duplicate the hero. In the bottom 15%, center the subline and one compact
CTA. Reject a result that omits either detail module or replaces a module with a
flat color block, text card or duplicate product.
```

#### Layout C: Horizontal Feed

```text
Use an exact 16:9 wide horizontal canvas. Divide the composition into two clear
zones without visible card borders. In the left 42%, place a left-aligned headline,
subline and CTA with generous spacing; keep the headline to two lines maximum. In
the right 58%, show one complete, uncropped product hero occupying about 70% of
the zone height. Keep all text out of the product zone and preserve a clean,
product-first visual split.
```

The selected prompt must resolve from the product truth, copy contract, palette, typography, CTA treatment, and exclusion list. Do not generate unrequested ratios or unrelated visual directions.

## Output Format

```markdown
## Ecom Image Ads Pack

Product truth:
- ...

Platform / goal:
- target_platform:
- goal:
- template_family:
- assumptions:

Exact copy contract:
- badge_label:
- headline:
- subline:
- CTA:

Template structure contract:
- required regions:
- supporting modules:
- rejection condition:

Resolved prompt variables:
- product_description:
- signature_details:
- detail_1:
- detail_2:
- brand_instruction:
- badge_instruction:
- accent_color:
- background_color:

Shared master render prompt:
...

Selected format prompt:
- selected_ratio:
- layout:

Overlay copy:
- headline:
- subline:
- CTA:

Ratio guidance:
- selected ratio: one of `1:1`, `4:5`, or `16:9`

Guardrails:
- unsupported claims removed:
- competitor or marketplace elements removed:
- required human review:
```

## Feature Bar Copy

- Title: `Ecom Image Ads`
- Subtitle: `Upload a product shot. Get ad-ready creatives.`
- CTA: `Try Ima free`

## Final Goal

Give Ima website users a one-click module that turns plain product shots into paid-media-ready static ad creative prompt packs.

## References

Read these local files relative to this skill directory as needed.

### Read before starting (required)

- `references/ad-creative-guide/compliance.md` (Advertising Compliance Rules) — Ads must avoid absolute claims, fake results or reviews, and unauthorized likenesses; AI content needs labels.

### Read when needed

- `references/ad-creative-guide/cta.md` (Image / General Ad CTA Strategy — Platform Placement, Intensity, and Examples) — When platforms supply native CTA buttons (IG, FB, LinkedIn, Pinterest, Google), keep creatives CTA-free and match CTA st…
- `references/ad-creative-guide/grounding.md` (Advertising Creative Grounding and Compliance Rules) — Every selling point, number, testimonial and certification must trace to product materials, reviews or user input; never…
- `references/ecommerce-image-guide/consumer-decision-factors.md` (E-commerce Category Decision Factors: Motivation, Hesitation, Modules) — Purchase motivation, hesitation points and recommended modules across furniture, beauty, fashion, baby, 3C, pet, food an…
- `references/ecommerce-image-guide/image-types-core.md` (E-commerce Image Type Rules — General Rules and Core Image Types) — No watermarks, garbled text, or platform UI; keep key content inside the outer 5% margin; one purpose per image
- `references/ecommerce-image-guide/platform-overseas.md` (E-commerce Product Image Specifications — Overseas Platforms) — Quick reference for Amazon/Shopify/Etsy/Shopee/Temu hero image specs: dimensions, file size, formats, image counts, and …
- `references/visual-design-guide/brand/archetype-prompt-params.md` (Brand Visual Consistency Reasoning Framework — Prompt Parameters by Archetype) — Prompt frameworks and color palettes for five brand archetypes: Minimal Luxury, Street Energy, Tech Geek, Natural Organi…
- `references/visual-design-guide/color/seasonal-and-holiday.md` (Core Color Specification — Seasonal and Festival Color Quick Reference) — Season default palettes, primary/secondary/accent colors and taboos for Spring Festival, 618/Double 11, Qixi, Mid-Autumn…
- `references/visual-design-guide/composition/taboos.md` (High-Conversion Composition & Visual Guidance — Pitfalls and Quality Requirement…) — Never let multiple elements compete for the focal point (pick one Hero), crop the product, bury the CTA in a dead corner…
- `references/visual-design-guide/typography/eye-path.md` (Layout and Visual Hierarchy Guidelines — Gaze Path Design) — Eye patterns and element placement for F-pattern, Z-pattern, center-radial and vertical-axis gaze paths, plus a decision…
