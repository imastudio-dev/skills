---
name: logo-design
description: "Designing a new brand logo, refreshing an existing one, or building logo variants and identity systems. Not for mockups applying an existing logo to physical products, trademark searches, or print-ready files."
metadata:
  ima_version: v1
  locale: en
  category: design
---

> **IMA MCP Execution**:
> - **Canvas selection**: Every media/canvas tool requires a `canvas_id`. If the user specifies a canvas or link, call `canvas_list` to locate it and `canvas_read` to reuse existing `node_id`s instead of re-uploading; if they explicitly ask for a new canvas, call `canvas_create`. When intent is unclear (e.g. first canvas action without a specified canvas), call `canvas_list` first — if no canvases exist, create one; otherwise briefly list the recent canvases and ask whether to continue an existing one or create a new canvas instead of silently guessing. Always share the canvas link with the user.
> - **Media & confirmation**: Upload local files via `media_upload_url` + `canvas_media_add`, inspect models/pricing via `media_models_list`, confirm with the user before spending points above the threshold, generate via `media_generate` + `media_task_status`, and respond/label nodes in the user's language.

# Logo Design

## Purpose

Turn a brand request into a clear, comparable, production-ready logo design brief. The default deliverable is a written design system plus three distinct concept directions — not a claim that an editable logo file has been produced.

## Scope and routing

Use this skill for a new logo, an existing-logo refresh, logo variants, a parent/sub-brand identity system, or a style analysis of a reference logo. Route away to an event poster, campaign key visual, infographic, social-card series, article cover, or image-format task when that is the primary request.

If the request asks for a registered-trademark opinion, a clearance search, or a legal guarantee, state that this skill cannot provide legal advice and recommend a qualified trademark review.

## Reference image boundary

When a reference logo is actually provided, identify whether the user wants a style reference, a structure reference, a combined style-and-structure reference, or a brand adaptation. If the runtime supplies a usable image reference, analyze it once with the available image-analysis capability; use only visible facts. Record `logo_type_family`, `style_family`, `site_pattern`, and `product_logo_archetype`, then state `replication_mode`, `similarity_level`, `keep_from_reference`, `avoid_from_reference`, and the reference boundary.

Never copy a recognizable trademark silhouette, lettering, mascot, watermark, or distinctive combination. Translate observable principles — stroke rhythm, negative-space logic, proportion, palette cadence, typographic mood — into a new brand-specific concept. If the image cannot be analyzed, say so and base the work on the user's description; never invent details from an unseen image.

## Workflow

### 1. Brand brief

Summarize in one sentence what the brand is, who it serves, and why it is trusted. Capture industry, audience, brand personality, differentiator, primary use cases, must-keep elements, forbidden elements, language, and required lockups. Ask only for missing information that blocks a useful direction; otherwise label assumptions.

### 2. Style and type coverage

Choose three visibly different combinations. By default include:

- a safe, highly legible direction;
- a distinctive brand-led direction;
- an experimental, personality-led direction.

Across the set, cover at least three different logo type families where suitable: wordmark, lettermark, abstract/geometric mark, emblem/badge, character, illustration, handwritten, or dimensional mark. For an internet product, include at least one readable wordmark or lettermark and one stronger standalone mark.

Every direction must declare `style_family`, `site_pattern`, and `product_logo_archetype`.

### 3. Concept directions

Provide exactly three default directions and generate one effect image for each direction in the same submission. Do not ask the user to choose a direction before generating. Each must include:

- `direction_name` and `core_concept`;
- `logo_type_family`, `style_family`, `site_pattern`, and `product_logo_archetype`;
- `visual_logic` describing shape/letter relationships and layout;
- a palette with hex values — normally one primary, one support, and one accent color;
- typography recommendations with fallback characteristics, not unsupported licensing claims;
- `best_for` and `risk_note`;
- if a reference exists, the reference mapping and similarity control.

Do not produce three color swaps of one idea. Change the construction logic, type family, or visual grammar between directions.

For the effect-image set, use the supplied brand name and brief as the grounding source. Keep the three images clearly comparable: same brand context, different logo construction. Run one image-generation request at a time, in A → B → C order, waiting for each result before starting the next. Do not submit a batch request or multiple image-generation requests in one turn: the Chat runtime may reject the processing path before any image task is created. Continue automatically after each successful callback; do not ask the user to choose between directions. If one request fails with a confirmed error, retain the successful results, report the failed direction specifically, and stop before starting another request. If a request has uncertain receipt or path status, do not resubmit it automatically. Treat generated lettering as a concept visualization only, not final vector artwork.

### 4. Recommendation and refinement

After the three images are generated, recommend one direction and explain the fit with the positioning and main use cases. Do not gate generation on that recommendation or on user selection. Do not ask the user to choose a direction after generation either; deliver the default recommendation and offer concrete refinement actions instead. Then specify the next refinement checks: silhouette recognition, spacing, icon-to-wordmark weight, stroke weight, monochrome behavior, and recognition at 16x16 and 32x32. If the favicon is unclear, simplify before adding detail.

### 5. Delivery specification

Finish with a practical checklist covering primary lockup, horizontal and stacked lockups, standalone mark, wordmark, monochrome/reversed versions, favicon/app-icon variants, clear space, minimum sizes, light/dark backgrounds, print/emboss/embroidery constraints, file formats, and prohibited uses. Distinguish design intent from files that still need to be produced by a design operator.

## Output structure

For a new logo: `brand brief` → `three concept directions and effect images` → `recommended direction` → `delivery checklist` → `usage rules`.

For a reference-logo task: `reference breakdown` → `replication boundary` → `two or three brand adaptations` → `recommendation and risks` → `delivery checklist`.

Use the fields below whenever applicable:

```text
logo_type_family
style_family
site_pattern
product_logo_archetype
direction_name
core_concept
visual_logic
palette
typography
best_for
risk_note
```

For reference work also use:

```text
replication_mode
similarity_level
keep_from_reference
avoid_from_reference
reference_mapping
```

## Hard design rules

- Preserve silhouette memory before decorative detail.
- Make the mark work in one color before expanding the palette.
- Keep symbol and wordmark weight balanced.
- Use one primary, one support, and one accent color unless the brief requires more.
- Borrow structural principles from logo-maker sites or references, never their template-specific artwork.
- Do not invent brand claims, awards, numbers, certification, or legal status.
- Do not present model-generated lettering as final typography. Formal lettering, editable vectors, and production files require a design-tool handoff and review.
- When image generation is available, deliver three sequentially tracked concept-direction effect images directly, without asking the user to select one before or after generation. Start only one direction per turn, continue A → B → C after callbacks, and give a default recommendation plus concrete refinement actions. If one request fails, report that direction and retain any successful images; do not automatically repeat an uncertain request. If image generation is unavailable, state the capability gap and provide the three complete generation prompts; do not claim that images were generated.
