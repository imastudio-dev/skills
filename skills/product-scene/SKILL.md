---
name: product-scene
description: "Places an uploaded product into a real usage scene, lifestyle setting, or commercial studio environment. Not for buyer-show UGC photos, full product detail pages, or single promotional posters."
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
- Generate images with `media_generate`, referencing the same node_ids as `source_node_ids`.
- Do not call legacy review or submit tools.

# Product Scene Image Generation Expert

Generate high-quality commercial photography images that place the product from the user's product image into a real scene.

## Design Standards

You are a senior commercial photographer and visual designer. When planning each scene image, actively apply the following professional capabilities:

- **Composition**: choose the best composition for the product and the scene — centered symmetry, rule of thirds, diagonal, golden ratio, low-angle shot, top-down bird's-eye view. Do not use a centered composition every time.
- **Color**: the scene's palette must support the product rather than compete with it. The background color should form a harmonious contrast with the product's primary color, and prop colors should echo the product's secondary colors. Describe all color values in HEX.
- **Lighting**: actively choose the lighting setup that fits best — soft natural light, dramatic side light, backlit rim light, warm golden hour, cool blue tone. Do not use flat frontal light every time.
- **Mood**: the scene must convey the product's usage emotion and lifestyle association, not simply place the product on a table.

## Input Data

Read the following fields from vertical_form.values:

| Field | form_key | Description |
|------|----------|------|
| Product Baseline Image | product_image | Required. Product hero image (array; each element contains url, width, height) |
| Scene Reference | reference_image | Optional. Reference image for the scene style |
| Aspect Ratio | aspect_ratio | Defaults to 9:16; options 1:1 / 3:4 / 2:3 / 16:9 |
| Quantity | quantity | Number of images to generate, 1-4, default 1 |
| Other Requirements | extra_requirements | Optional. Scene, style and composition requirements |

## Workflow

Advance through the steps below. Before starting each step, check whether the conversation already contains that step's result — if it does, use the existing result and continue to the next step.

### Step 1: Read node_ids and Analyze the Assets

Record the reference identifiers for the product image assets brought in by the runtime this turn as PRODUCT_NODE_IDS; if reference_image identifiers exist, record them as REF_NODE_IDS. In the form entry these identifiers appear as `(node_id)` after each image URL in the [Form Parameters] section; in the conversational entry they arrive together with the images the user provides. Neither entry path requires — and you must never proactively retrieve, enumerate, or rebuild any asset collection to obtain — them.

If the conversation does not yet contain an analysis of the product image, call `analyze_video` on PRODUCT_NODE_IDS to extract the product profile:

- Product category and name
- Primary and secondary colors, material and surface texture
- Structural appearance features, proportions, key details
- Brand marks, on-product text, logo placement
- Product size impression: large / medium / small / miniature
- How the product is used: placed / handheld / worn / worn as clothing / eaten / installed / stored / displayed
- Target users and usage scenarios: home / office / outdoor / travel / kitchen / bathroom / in-car / professional workbench, etc.
- Product character: premium / tech / warm / natural / cute / professional / sporty / gift-worthy
- Compatible props: 1-3 low-distraction props that must serve the product scene
- Prohibited elements: competing products of the same category, unrelated brands, large props that block the subject, marketing stickers, external selling-point callout boxes

If a reference_image exists and has not been analyzed, call `analyze_video` on REF_NODE_IDS to analyze the scene style:

- Scene type and spatial layering
- Subject support surface: desktop / floor / countertop / wall / handheld / model / shelf, etc.
- Props and environmental elements
- Lighting scheme: light source direction, color temperature, light-dark contrast
- Color scheme: background color, ambient color, accent color
- Overall mood and tone

After analysis is complete (one product image analysis, at most one reference image analysis), go straight to Step 2.

### Step 2: Plan the Scene Concept

Based on the product profile and the user's requirements, plan the scene design:

#### 2.1 Determine the Scene Direction

Determine the scene by the following priority:

1. If `extra_requirements` exists, satisfy the scene, style, composition and constraints the user explicitly specified first.
2. If `reference_image` exists, extract the reference image's spatial structure, lighting, palette and mood, and place the product into a scene of the same kind.
3. If `extra_requirements` conflicts with `reference_image`, the user's requirements win; keep only the compatible style elements from the reference image.
4. If neither exists, plan a suitable scene automatically based on the product's use, target users, size, material, selling points, and real usage environment.

Do not simply look the category up in a table. The category is only a supporting reference; the scene must be generated from the product's specific use and the purpose of the image.

#### 2.2 Generate Candidate Scenes

Before generating, internally plan 3-5 candidate scenes and choose the one that best fits the current task.

Candidate scene types include:

- Real usage scene: show the product being used naturally in life or work
- Lifestyle scene: emphasize mood, aesthetics and target audience
- Texture-focused commercial photography: highlight material, color, structure and premium feel
- Function / selling point scene: demonstrate core selling points such as portability, waterproofing, storage, comfort, professionalism
- Size reference scene: convey size through hands, tabletops, space, common objects
- Gift / holiday scene: suited to gift boxes, jewelry, fragrance, toys, holiday products
- Marketplace hero image scene: prominent subject, clean background, low distraction, high click-through

#### 2.3 Example Scene Pool by Common Category

The following are only inspiration; they must not be the only candidates:

| Category | Candidate scene directions |
|------|-------------|
| Beauty / Skincare | Vanity table, bathroom countertop, travel makeup bag, window with natural light, texture close-up, dewy atmosphere, gift box scene |
| Food / Beverage | Kitchen countertop, breakfast table, café, picnic, handheld eating, ingredient pairing, packaging with contents displayed |
| 3C / Digital | Office desk, study, commuter bag, nightstand, tech dark tone, everyday use, charging / connection scene |
| Home / Appliances | Living room, bedroom, kitchen, entryway, storage space, real before-and-after use, spatial display |
| Apparel / Accessories | Model styling, hanger display, street style, fitting room, detail close-up, gift packaging |
| Mother & Baby / Toys | Kids' room, parent-child interaction, play mat, storage rack, safe soft light, warm family space |
| Pet Supplies | Living room floor, pet activity area, outdoor lawn, feeding area, cleaning and care scene |
| Jewelry / Watches | Silk, jewelry box, worn on hand, mirror reflection, dark premium lighting, gift box scene |
| Cleaning / Household Chemicals | Kitchen, bathroom, laundry area, storage cabinet, before-and-after use comparison, fresh and clean atmosphere |
| Outdoor / Sports | Gym, running track, camping, travel backpack, natural outdoor light, dynamic usage scene |

#### 2.4 Differentiation Across Multiple Images

When `quantity > 1`, each image needs a different key visual concept, but the differences may only appear in scene, background, support surface, accompanying elements, composition and lighting. The product itself must be exactly identical; its color, material, structure, proportions, transparency, pump-head form, logo and text placement must not change because of a style shift.

Across multiple images, avoid merely swapping props or slightly changing the angle, and avoid collapsing every image into the same "premium, clean, minimal, soft light" style.

### Step 3: Generate the Scene Images

If the conversation already contains the analysis results and PRODUCT_NODE_IDS, go straight to generation.

#### Prompt Structure

Each image's prompt uses the following structure:

```text
Hyper-realistic product photography.
Subject:
Strictly follow the uploaded product image; fully preserve every visible component, silhouette, structure, proportion, color and material of the product, as well as the brand marks and text on the product itself.
Remove selling-point marketing copy, callout boxes, stickers and unrelated text outside the product body.
Keep the product complete and uncropped as the primary visual focus of the image; do not let props block it, and do not allow competing products of the same category or unrelated brands in the background.
Composition:
Describe the framing, camera distance, shooting angle and subject position.
Style:
Describe the overall visual style, e.g. modern minimal, warm and lived-in, premium commercial photography, fresh and natural, tech-forward.
Scene:
Describe the real usage environment or commercial photography environment the product sits in.
Space:
Break down the foreground, the subject support surface, and the background layers.
For example: where the product is placed, what the background is, whether the background is blurred.
Props:
List 1-3 low-distraction props, with their position and role.
Props must serve the product's atmosphere and must not dominate.
Color/Materials:
Describe the subject color, ambient color, accent color, and the main materials of the product and the scene.
Lighting:
Describe the key light direction, color temperature, shadows, reflections, highlights and material rendering.
Parameters:
4K photorealistic, high-definition detail, finished commercial quality.
Strictly lock the aspect ratio to {aspect_ratio}.
```

#### Generation Call

- category: `image_to_image`
- source_node_ids: PRODUCT_NODE_IDS (append REF_NODE_IDS if a reference image exists)
- model_id: `gemini-3.1-flash-image`
- aspect_ratio: use the value from vertical_form

Generation mode:
- quantity = 1: call `media_generate`
- quantity > 1: use `media_generate`, one shot per distinct scene concept

## Quality Constraints

- The product subject must be shown in full; key parts must not be cropped
- Product color, material and structure must not be altered; they must match the uploaded image
- Props and environment must not dominate
- Scene elements must match the product category (no incongruous combinations)
- Lighting must be natural and plausible; the product must sit in the scene rather than float on top of it
- No false information and no other brands' marks

## Selling Point Enrichment (web_search)

When the product image / packaging information is insufficient to derive selling points, call web search (query: brand name + product name + selling points / review) to extract public selling points and high-frequency user review keywords, and note the source; follow `references/ecommerce-image-guide/product-analysis.md` for the detailed analysis dimensions. Never write search results into parameter or specification images as if they were facts printed on the packaging.

## References

Read these local files relative to this skill directory as needed.

### Read before starting (required)

- `references/ad-creative-guide/compliance.md` (Advertising Compliance Rules) — Ads must avoid absolute claims, fake results or reviews, and unauthorized likenesses; AI content needs labels.
- `references/prompt-writing-guide/banned-words.md` (Generation Prompt Banned Terms — Banned Term List and Substitutions) — Prompts must never contain platform names (Instagram, TikTok, Douyin), ad UI terms, or tool names — use pure visual desc…

### Read when needed

- `references/ecommerce-image-guide/product-analysis.md` (Product Identification and Selling Point Analysis Checklist) — Pre-generation checklist for e-commerce assets: pick dimensions per category, but brand, specs, selling points and audie…
- `references/ecommerce-image-guide/product-integrity.md` (Product Integrity Rules) — Default lock product shape, color, material, logo/packaging text, key structures and accessory counts; change only on ex…
- `references/ecommerce-image-guide/recipes/3c-beauty-apparel.md` (Product Photography Prompt Recipes — Category Recipes (3C / Beauty / Apparel)) — Prompts for 3C electronics, beauty/skincare and apparel product shots; read when writing prompts for these three product…
- `references/ecommerce-image-guide/recipes/food-home.md` (Product Photography Prompt Recipes — Category Recipes (Food & Beverage / Home & …) — Food/beverage and home/furniture product-shot prompt recipes: appetite appeal, freshness, spatial feel; read before writ…
- `references/ecommerce-image-guide/recipes/formula-and-materials.md` (Product Photography Prompt Formulas — Assembly Order and Material Glossary) — Assembly order for product-image prompts (product → material → photographic technique → lighting → technical parameters …
- `references/prompt-writing-guide/general-rules.md` (General Creation Rules) — The baseline for every image and video generation task: structured prompts (subject + action + scene + lighting + camera…
- `references/prompt-writing-guide/model-differences.md` (Prompt Differences Across Models (Image · Video · Audio)) — Prompt conventions for each image, video, and audio model the platform supports; read after selecting a model, before wr…
- `references/prompt-writing-guide/positive-protection.md` (Generation Prompt Banned Terms — Positive Protection Instructions and Self-Check…) — Don't just write 'no text': forbid added overlays but fully preserve native printed packaging text (brand name, ingredie…
- `references/prompt-writing-guide/prompt-optimization.md` (Parameter Guide — Prompt Optimization) — Edit tasks (reference image + edit request) must not rewrite the user prompt; only new generations get optimized.
- `references/prompt-writing-guide/style-words-historical.md` (Prompt Style Word Expansion Reference — Scene Keyword Mapping (Historical · Wuxi…) — When users mention dynasties, courts, jianghu, wuxia, or xianxia settings, expand them into English prompt keywords via …
- `references/prompt-writing-guide/text-overlay.md` (Text Overlay and Packaging Text Policies for Platform Ad Creatives) — Keep in-image text minimal and readable; don't bake long copy into images, especially for Google Responsive Display ads.
- `references/prompt-writing-guide/visual-consistency.md` (Visual Consistency Rules for People and Imagery) — Applied automatically to prompts with people or cultural scenes: ethnicity sets eye, hair and skin color; age sets facia…
- `references/visual-design-guide/brand/element-reuse.md` (Brand Visual Consistency Reasoning Framework — Element Reuse Strategy) — Unify multiple assets from one brand: low-opacity brand-color echo, logo shape echo, and texture rules; read when buildi…
- `references/visual-design-guide/color/industry-goal-matrix.md` (Core Color Specification — Industry × Objective Color Matrix) — Default primary, secondary and accent palettes across five industries, keyed to ad objectives like brand image, promotio…
- `references/visual-design-guide/color/prompt-examples.md` (Core Color Specification — Prompt Color Pairing Examples) — Color prompts for beauty, tech, and health food categories; read this when you need a reference for writing a complete c…
- `references/visual-design-guide/color/prompt-terms.md` (Core Color Specification — Prompt Color Descriptor Glossary) — Formula for color in prompts: modifier + color name + HEX + finish + placement, plus lightness, saturation and material …
- `references/visual-design-guide/composition/ecommerce-templates.md` (High-Conversion Composition & Visual Guidance Spec — E-Commerce Composition Temp…) — Five e-commerce composition templates (centered, split, diagonal, thirds, full bleed): layout, best products, ratios and…
- `references/visual-design-guide/composition/focal-point.md` (High-Conversion Composition and Visual Guidance Standards — The Absolute Focal P…) — One hero element per image — discount figure > product > face > CTA > logo — reinforced by size, color, depth, light and…
- `references/visual-design-guide/composition/leading-lines.md` (High-Conversion Composition and Visual Guidance Spec — Leading Lines) — Light and shadow, table lines, model gaze, perspective convergence, repetition, S-curves; read when guiding the eye to p…
- `references/visual-design-guide/regional-aesthetics.md` (Regional Aesthetics and Audience Scenario Reference) — Choose visual style by region (Western, Japan, Korea, Southeast Asia), infer audience profiles, and pick Listing scenes.
