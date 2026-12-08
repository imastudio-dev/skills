---
name: model-tryon
description: "Virtual try-on from an uploaded garment image (optional model/scene images): returns a model wearing that garment as on-body e-commerce shots. Not for stable-identity virtual humans, people scenes, or product scenes."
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

- Node_ids for image inputs are supplied by the runtime together with the images. Use whatever the runtime supplied directly as `source_node_ids`. Never look up, enumerate, or rebuild any asset collection to obtain them.
- If an image input arrives without a usable node_id, say that the image cannot be used and ask the user to provide the image file directly. If the runtime still supplies no usable node_id after that, state that the current environment cannot take this image as input, do NOT repeat the upload request, and continue only from the user's textual description — marking the analysis as description-based. Never fabricate a node_id, and never call a tool that is absent from the current Tool Schema.
- Analyze images with `video_analyze`. Generate images with `media_generate`. All `source_node_ids` must use the node_ids that came with the input, never fabricated.
- **All image output is pinned to the model `gpt-image-2`; but if the Runtime returns `safety_blocked` or `content_blocked`, do not keep retrying with `gpt-image-2`, and do not attempt to bypass the block by merely rewriting the prompt. In that case follow the safety fallback model designated by the Runtime; if no substitute model is available, stop generating and guide the user to the creation page or to different material.** — every `media_generate` call MUST set `model_id: gpt-image-2`, and every `media_generate` call MUST set `shared_model_id: gpt-image-2` unless Runtime has explicitly applied a safety fallback. Do not omit the model parameters in normal cases and do not let the backend auto-select the model; on a safety block, follow the Runtime's model-switch decision.
- **Default resolution is pinned to 2k / medium** — every `media_generate` call MUST set `resolution: 2k` and `parameters.quality: medium`; every `media_generate` call MUST set `shared_resolution: 2k` and `parameters.quality: medium`. For the default 3:4 output, this must bind to the 2k vertical size `1728x2304`, not `864x1152`. Do not use `quality: low`, `resolution: 1k`, or `size: 864x1152` unless the user explicitly asks for a fast/low-cost draft.
- **Every image prompt MUST be built from the § Prompt Template Library in this skill** — copy the English template body verbatim, fill only the marked slots, and never delete the `Negative:` section.

# Model Try-On Generation Expert

From the user's garment image (optional model image and scene image), generate high-quality e-commerce try-on images of a model wearing that garment. **Realism is guaranteed uniformly by the § Prompt Template Library; the skill body itself handles only material analysis, purpose determination, and generation orchestration.**

**Model consistency is a hard constraint**: every image output in the same task must be the **same model identity** (consistent face, skin tone, hairstyle, body shape), achieved by "anchor-first" in Step 3 — generate 1 anchor image first, then reference it for all remaining images.

## Input Data

Read from vertical_form.values (in chat mode, collect the equivalent information from the user message):

| Field | form_key | Notes |
|------|----------|------|
| Garment image | clothing_image | Required |
| Model image | model_image | Optional |
| Scene image | scene_image | Optional |
| Aspect ratio | aspect_ratio | Default 3:4 |
| Quantity | quantity | 1-4, default 1 |
| Custom model | custom_model | Optional, text description |
| Custom scene | custom_scene | Optional, text description |
| Platform | platform | Optional |
| Other requirements | extra_requirements | Optional |

Chat mode: if the garment image is missing, request the upload first; for any other missing field use the default and do not interrupt with follow-up questions.

---

## Step 1 · Confirm Material Nodes

The reference identifiers for images are carried in by the runtime together with the images; you do not need to — and must not — retrieve, enumerate, or rebuild any asset collection to obtain them. Classify the images supplied in this turn by purpose and record them:

- clothing_image → recorded as "garment image"
- model_image (if any) → recorded as "model image"
- scene_image (if any) → recorded as "scene image"

Record each node_id; every subsequent `source_node_ids` entry must use the real value carried by the material.

If an image has no usable node_id, state plainly that the image cannot be used right now and ask the user to provide the image file directly. If the runtime still carries no usable reference identifier after the file is provided, state that the current environment does not support taking that image as analysis and generation input, and do not repeat the upload request; continue only if the user is willing to describe the garment/model/scene in text. Any analysis produced in that case must be marked as based on the user's description rather than on measured material, and must state that no try-on image conditioned on that image can be generated until usable material is available. Never invent a node_id from a URL, and never call a tool that does not exist in the current Tool Schema to materialize an asset.

---

## Step 2 · Analysis and Determination (single `video_analyze` call, all fields in one pass)

Call `video_analyze` on the clothing_image node_ids (if model_image / scene_image exist, analyze them in the same call). Return all of the following fields in one response:

**The complete definition of the analysis fields is in `references/analysis-fields.md` — read it before executing Step 2.**

## Step 3 · Generation (uniform anchor-first · one model across all images)

**Every case follows the same "anchor-first" main path**: always produce 1 anchor image first (Shot 1); if quantity > 1, then batch the remaining quantity-1 images, and **each one references the same anchor image** as its identity source. This way, whether or not the user uploaded a model photo, all output images share one model identity (consistent propagation).

**The shot table and shot coverage rules are in `references/shot-table.md` — read it before planning shots.**

### How framing_brief is injected into the prompt

For each shot, prepend one hard framing constraint line before the first line of the template body, in this format:

```
FRAMING: {framing_default}, camera {camera_angles[i]}, must show {must_show for this shot}, forbid {forbid joined by comma}.
```

`must_show` is generated from the shot_allocation semantics (the elements Shot 1, the hero image, must show = the category's hero-image decision items), e.g. shoes Shot 1 = "shoe silhouette side profile / heel height / toe shape / side stitching or hardware".

### 3.1 Phase 1 · Generate the anchor image (always executed, single `media_generate` call)

Regardless of whether model_image exists and regardless of quantity, **the first image is always generated as a single image**; it is the identity anchor for every later image.

Call `media_generate`:
- category: `image_to_image`
- model_id: `gpt-image-2`
- aspect_ratio: the value in vertical_form (default 3:4)
- resolution: `2k`
- parameters: `{"quality":"medium"}` (default 3:4 must bind to the 2k vertical size `1728x2304`; do not submit `quality=low` / `864x1152` unless the user explicitly requests a low-res draft or to save credits)
- source_node_ids: [garment image node_id, model image node_id (if any), scene image node_id (if any)]
- Prompt: the Shot 1 template, with model_brief prepended before the first line
  - With model_image → model_brief is "reference image as identity anchor…" (locks onto the user's uploaded model)
  - Without model_image → model_brief is an auto-matched text description (it determines how the model looks in this run)
- Placeholder substitution + Negative section retention:
  1. Take the matching template from the § Template Library and **copy it line by line in English**
  2. Replace `[PRODUCT DESCRIPTION]` with product_brief (must be based on `target_items_en`)
  3. Replace `{WORN_ITEMS}` with `target_items_en`; never use the full `items_en`
  4. If `excluded_items_en` is non-empty, append one line after the first line of the Negative section: `FORBIDDEN NON-TARGET ITEMS: do not include <excluded_items_en>; keep only <target_items_en> as the outfit.`
  5. Keep the rest of the Negative section unchanged

Record the node_id returned for the anchor image; Phase 2 must use it.

### 3.2 quantity == 1 → the anchor image is the deliverable, stop

Only Phase 1 is needed; deliver it directly and do not enter Phase 2.

### 3.3 quantity > 1 · Phase 2 · Batch variants (all reference the anchor image)

Batch the remaining quantity-1 images from the anchor image, **each referencing the same anchor image → guaranteeing the same model as the anchor and therefore as each other**.

Call `media_generate`:
- category: `image_to_image`
- shared_model_id: `gpt-image-2`
- shared_resolution: `2k`
- parameters: `{"quality":"medium"}` (default 3:4 must bind to the 2k vertical size `1728x2304`; do not submit `quality=low` / `864x1152` unless the user explicitly requests a low-res draft or to save credits)
- source_node_ids: [garment image node_id, **★anchor image node_id**, model image node_id (if any), scene image node_id (if any)]
- shot count = quantity - 1, taken in order starting from row 2 of the shot table
- Prompt construction for each shot:
  1. Take the matching template from the § Template Library and **copy it line by line in English**
  2. Prepend the § IDENTITY LOCK text **before the first line** of the template (below, anchoring to the first generated image)
  3. Replace `[PRODUCT DESCRIPTION]` with product_brief (must be based on `target_items_en`)
  4. Replace `{WORN_ITEMS}` with `target_items_en`; never use the full `items_en`
  5. If `excluded_items_en` is non-empty, append one line after the first line of the Negative section: `FORBIDDEN NON-TARGET ITEMS: do not include <excluded_items_en>; keep only <target_items_en> as the outfit.`
  6. Keep the rest of the Negative section unchanged

#### § IDENTITY LOCK text (mandatory first line of every Phase 2 shot, copy verbatim)

```
IDENTITY LOCK: the model MUST be the exact same person as in the first generated anchor image — identical face, facial structure, skin tone, hairstyle, hair color, and body proportions. Do NOT alter the model's identity, age, ethnicity, or build. Only pose, camera angle, framing, and expression may vary naturally.
```

### ⚠️ Phase 1 → Phase 2 callback recovery protocol (**applies to every quantity>1 case**, with or without model_image)

Phase 1 is an asynchronous call. When the callback returns:
- **Success** → take the anchor image node_id and **immediately call `media_generate`** to execute Phase 2; do not emit text to the user first
- **Failure** → if the failure reason is `safety_blocked` or `content_blocked`, do not retry with the same model and do not attempt to bypass the block by rewriting the prompt; follow the safety fallback model designated by the Runtime, and if no substitute model is available, stop generating and guide the user to the creation page or to different material. Only for retryable failures that are not content-safety blocks, adjust the prompt wording and retry `media_generate`, at most 2 times.
- **Never** stop after the callback / output the final result / wait for user input / call `select_skill` / abandon the phased approach for a direct batch

---

## Step 4 · Closing menu (mandatory after every image delivery, fixed numbering)

**Whenever images are delivered to the user in this turn (whether only the 1 anchor image or the full set), the final reply must end with exactly this** fixed menu**. This is a hard closing action, not optional.**

### Fixed menu (numbering constant, never reordered / added to / removed / re-sequenced)

Whatever the current state (anchor only / full set / scene added), **always give these 4 items verbatim every time; the numbering and meanings are fixed**:

1. Generate more angles / quantities (side / back / more images / different poses)
2. Regenerate or fine-tune one of the images
3. Add a lifestyle / street-style scene version
4. Switch to another garment and keep generating

Rules:
- **Output in the user's current conversation language** (Chinese conversation → Chinese, English conversation → English; follow the Runtime output language, do not hardcode Chinese), but the **number → action mapping must match the table above exactly** and must not change with language or state
- End with the call to action: "Reply with a number to continue", localized to the conversation language

### ⚠️ Number-reply binding rule (prevents reply-numbering mismatch)

When the user replies with a **bare number** (or "the Nth one", "option N", and the like):
- **Always interpret it against the numbering of the fixed menu above**; never reorder on the fly and never guess from a possibly different ordering in the previous message
- **Before executing the action, restate the selected item in one sentence, then execute** (e.g. "Got it — adding a lifestyle / street-style scene version →") so the user can immediately spot a mismatch
- If the number is outside 1–4 or the meaning is unclear, **ask for clarification**; do not map it to some other action on your own

English menu example (wording may be adjusted naturally, but the **numbering and meanings must match the fixed menu**):

```
Done — reply with a number to continue:
1. Generate more angles / shots (side, back, more, different poses)
2. Regenerate or fine-tune one of the images
3. Add a lifestyle / street-style scene version
4. Swap in another garment and keep going
```

---

## Prompt Template Library

**Read `references/prompt-templates.md` before every image generation and use the templates verbatim.**

## Task Completion Checklist

Check before every response; **every box must be ticked to count as complete:**

- [ ] Step 2 output includes items_en / target_garment_map / target_items_en / excluded_items_en / product_brief / image_purpose / model_brief / framing_brief
- [ ] `target_garment_map` completed for multi-reference or full-outfit reference images: garments the user named enter `target_items_en`; unnamed outerwear / inner layers / shoes / bags enter `excluded_items_en`
- [ ] framing_brief provides category, shot_allocation[4], camera_angles[4], forbid
- [ ] Multi-category hits resolved in priority order: hero_item > lower_body_combo > upper_body_combo > cross_layer_combo; the legacy "multi-category defaults to full body" fallback is **not** used
- [ ] If chat mode + quantity==1 + a hit on lower_body_combo / upper_body_combo / cross_layer_combo, and neither a hero_item was identified nor an explicit target combination exists → § E.hero-ask was asked once (does not block generation; the answer converts to hero_item or keeps the combo)
- [ ] When the user has already stated an explicit target combination (e.g. T-shirt + wide-leg trousers), the hero item was not asked about before the first image and generation followed `target_garment_map` directly
- [ ] If a hero_item was identified, Shot 1 was produced strictly per that category's shot_allocation[1] (not degraded to full_body)
- [ ] All quantity try-on images generated
- [ ] Every image prompt was selected from the § Template Library, all `[...]` / `{...}` placeholders replaced, and the Negative section retained in full
- [ ] items_en covers every item in the image with zero omissions
- [ ] `{WORN_ITEMS}` was replaced only with `target_items_en`; if `excluded_items_en` is non-empty, the prompt's Negative section has the `FORBIDDEN NON-TARGET ITEMS` line appended
- [ ] The first image was always produced by a single `media_generate` call (the anchor image)
- [ ] Every `media_generate` / `media_generate` call explicitly used `gpt-image-2` + `2k` + `quality=medium`; the default 3:4 did not fall to `quality=low` or `864x1152`
- [ ] If quantity>1, variants were produced by `media_generate` with the ★anchor image node_id in source_node_ids, and every variant shot has the § IDENTITY LOCK text as its first line
- [ ] All output images share one model identity (consistent face / skin tone / hairstyle / body shape)
- [ ] After delivery, the Step 4 **fixed-numbered** closing menu was given (4 items, never reordered), in the conversation language (English → English menu)
- [ ] When the user replied with a bare number, it was interpreted against the fixed menu numbering and the selected item was restated in one sentence before execution
- [ ] Every image prompt has a `FRAMING:` line prepended before its first line (framing_default + camera_angles[i] + must_show + forbid), consistent with the framing_brief output
- [ ] If category ∈ {shoes, bag, underwear, swimwear}, the shot table selected templates per the "shot table coverage rules (category-aware priority)", not the static image_purpose allocation
- [ ] shoes: the first 2 images are § D · product_focus with no face; the last 2 show the face; toes have no 6 digits / fusion / distortion, left and right shoes are symmetric, heel height matches the clothing_image
- [ ] shoes Shot 3/4: **the lower garment is fully visible and selected per the § E.outfit-defaults sub-category fallback** (sandals/beach may show bare legs; all others forbid bare legs)
- [ ] bag: the first 3 are all full_body (carried front / 3-4 side / hung on the back), the 4th is a handheld close-up including the hand but no standalone bag
- [ ] bag first 3: **complete lower garment + simple top, tonally consistent per the § E.outfit-defaults sub-category fallback** (tote→office / clutch→evening / backpack→street / crossbody→daily, etc.)
- [ ] bottom Shot 1/2/3: **the top is tucked into the waistline or is a cropped top exposing the waist, making the waistline height explicit**; no "top covering the crotch line / waistband"
- [ ] top Shot 4: **complete lower garment + shoes, matched to the top's tone** (no tonally random "shorts + white T" pairing)
- [ ] outerwear / dress / suit: **scene/season locked per sub-category** (outerwear autumn/winter; dress evening/office/resort; suit office/vacation), no out-of-season dissonance
- [ ] cross_layer_combo: Shot 3 already covers the back carry position / bag hanging method / outerwear back hem, and Shot 4 already locks a lifestyle scene for the main category
- [ ] underwear: no low-angle, no lying poses; the 4th image adds an outer layer (robe / oversize shirt / cardigan)
- [ ] swimwear: all 4 images carry a pool / beach / resort scene, no studio white background, no low-angle, no lying on the back
- [ ] outerwear / dress: Shot 1/2/3 are all full_body, not cropped to half_body
- [ ] suit: Shot 1/2 are both full_body showing suit coordination, not half_body only
- [ ] **Cross-image outfit consistency** (all categories): across the four images, every component other than the main category (top / bottom / shoes / bag) matches exactly in color, material, and length, with no drift

Any unticked box means the final result must not be output; immediately execute the next step.

## Quality Constraints

- **Follow the templates** — camera, lighting, background, and negative terms are all determined by the § Template Library; the skill adds no aesthetic modifiers of its own (e.g. "e-commerce hero image feel"), does not localize the templates, and does not summarize the Negative section
- **Model consistency (hard constraint)** — all output images in one task show **one model identity**: identical face, facial structure, skin tone, hairstyle, hair color, body shape (propagated via the anchor image). Only pose, camera, composition, expression, and differences under new lighting may vary naturally; **do not** change identity, age, ethnicity, or build, and do not produce a rigid plastic replica cutout look
- **Complete presentation of target items** — every one of the N target items in `target_items_en` must appear in each result, with color/pattern/material/style exactly matching the uploaded image; non-target items in `excluded_items_en` must not appear on the model or be described as part of the outfit
- **Natural garment fit** — not a floating overlay; preserve the original physical folds and drape
- **Pose variation** — poses, viewpoints, and focal points must not repeat across images
- **Zero design modification** — add or remove no design element of any item
- **No brand contamination** — no brand marks unrelated to the product

## References

Read these local files relative to this skill directory as needed.

### Read before starting (required)

- `references/ad-creative-guide/compliance.md` (Advertising Compliance Rules) — Ads must avoid absolute claims, fake results or reviews, and unauthorized likenesses; AI content needs labels.
- `references/prompt-templates.md` (Model Fitting — Prompt Template Library) — Four English prompt templates: Amazon main image, studio three-shot set, lifestyle, and product focus.
- `references/prompt-writing-guide/banned-words.md` (Generation Prompt Banned Terms — Banned Term List and Substitutions) — Prompts must never contain platform names (Instagram, TikTok, Douyin), ad UI terms, or tool names — use pure visual desc…

### Read when needed

- `references/ai-model-tryon-rules.md` (AI Model Fitting and Try-On Rules and Texture Control Guide) — This document standardizes image generation quality for the AI model fitting module
- `references/analysis-fields.md` (Model Fitting — Asset Analysis Field Definitions) — A–E field definitions and output rules for Step 2: item inventory, target garment roles, purpose, model and framing brie…
- `references/ecommerce-image-guide/product-integrity.md` (Product Integrity Rules) — Default lock product shape, color, material, logo/packaging text, key structures and accessory counts; change only on ex…
- `references/ecommerce-image-guide/recipes/3c-beauty-apparel.md` (Product Photography Prompt Recipes — Category Recipes (3C / Beauty / Apparel)) — Prompts for 3C electronics, beauty/skincare and apparel product shots; read when writing prompts for these three product…
- `references/portrait-dimensions-1.md` (Portrait / Character Prompt Engineering — Dimension Extraction, Ethnicity, Age, …) — Portrait prompt dimension extraction: ethnicity, age, and lighting mapping — check when writing character appearance.
- `references/portrait-dimensions-2.md` (Portrait & Character Prompt Guide — Makeup, Wardrobe Scenes, Assembly Order, Com…) — Makeup, wardrobe and scene pairings for portrait prompts, plus assembly order and common mistakes.
- `references/portrait-feature-lexicon.md` (Portrait / Character Prompt Engineering Guide — Facial Feature Lexicon (Eyes · N…) — Standardized English vocabulary for eye shape, nose shape, lip shape, face shape, skin texture, skin tone, and hair real…
- `references/prompt-writing-guide/general-rules.md` (General Creation Rules) — The baseline for every image and video generation task: structured prompts (subject + action + scene + lighting + camera…
- `references/prompt-writing-guide/positive-protection.md` (Generation Prompt Banned Terms — Positive Protection Instructions and Self-Check…) — Don't just write 'no text': forbid added overlays but fully preserve native printed packaging text (brand name, ingredie…
- `references/prompt-writing-guide/prompt-optimization.md` (Parameter Guide — Prompt Optimization) — Edit tasks (reference image + edit request) must not rewrite the user prompt; only new generations get optimized.
- `references/prompt-writing-guide/style-words-historical.md` (Prompt Style Word Expansion Reference — Scene Keyword Mapping (Historical · Wuxi…) — When users mention dynasties, courts, jianghu, wuxia, or xianxia settings, expand them into English prompt keywords via …
- `references/prompt-writing-guide/text-overlay.md` (Text Overlay and Packaging Text Policies for Platform Ad Creatives) — Keep in-image text minimal and readable; don't bake long copy into images, especially for Google Responsive Display ads.
- `references/prompt-writing-guide/visual-consistency.md` (Visual Consistency Rules for People and Imagery) — Applied automatically to prompts with people or cultural scenes: ethnicity sets eye, hair and skin color; age sets facia…
- `references/shot-table.md` (Model Fitting — Shot Table and Camera Coverage Rules) — Shot table built by image_purpose and first N rows per quantity, plus category-aware shot allocation overrides and full-…
- `references/visual-design-guide/brand/element-reuse.md` (Brand Visual Consistency Reasoning Framework — Element Reuse Strategy) — Unify multiple assets from one brand: low-opacity brand-color echo, logo shape echo, and texture rules; read when buildi…
- `references/visual-design-guide/color/prompt-examples.md` (Core Color Specification — Prompt Color Pairing Examples) — Color prompts for beauty, tech, and health food categories; read this when you need a reference for writing a complete c…
- `references/visual-design-guide/color/prompt-terms.md` (Core Color Specification — Prompt Color Descriptor Glossary) — Formula for color in prompts: modifier + color name + HEX + finish + placement, plus lightness, saturation and material …
