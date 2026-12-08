---
name: product-to-video
description: "Use when the user gives a product image or product info and wants a ~15s product ad, sales, UGC, unboxing, or comparison video. Not for analyzing or replicating a reference video, or for long multi-clip edits."
metadata:
  ima_version: v1
  locale: en
  category: video
---

> **IMA MCP Execution**:
> - **Canvas selection**: Every media/canvas tool requires a `canvas_id`. If the user specifies a canvas or link, call `canvas_list` to locate it and `canvas_read` to reuse existing `node_id`s instead of re-uploading; if they explicitly ask for a new canvas, call `canvas_create`. When intent is unclear (e.g. first canvas action without a specified canvas), call `canvas_list` first — if no canvases exist, create one; otherwise briefly list the recent canvases and ask whether to continue an existing one or create a new canvas instead of silently guessing. Always share the canvas link with the user.
> - **Media & confirmation**: Upload local files via `media_upload_url` + `canvas_media_add`, inspect models/pricing via `media_models_list`, confirm with the user before spending points above the threshold, generate via `media_generate` + `media_task_status`, and respond/label nodes in the user's language.

# One-Click Product Video

## Task

After the user supplies product images and/or product information, first identify the product, then use the user brief to determine the final deliverable, video type, distribution channel, target market, voiceover language, UGC creator / digital human persona, asset constraints, and model capabilities. By default, treat the request as one complete video: output the script, storyboard, and generation prompt first. Default duration is 15 seconds; the user may specify any integer from 4–30 seconds. Once the user completes the brief, output the script, storyboard, and generation prompt by default and wait for user confirmation. Skip script/storyboard confirmation and proceed to generation only when the user explicitly says “generate the video directly”, “no need to see the script”, “no need to confirm the storyboard”, or an equivalent. When the user submits only product images/product information, you must ask for the UGC creator / digital human persona requirements at the script confirmation step; never silently insert a default person. Product UGC videos always use `${locked_style_model_name}` / `locked_style_model_id`; `media_models_list` is used only to verify that `${locked_style_model_name}` is available, never to re-rank candidates such as Wan, PixVerse, or Vidu. Enter the post-confirmation batch/segmented path only for multi-version, multi-platform, multi-language, A/B test, separate videos per product, or tasks that must be generated in segments and then composited. Run product consistency, category physics, platform fit, UGC authenticity, and AI artifact QA before and after generation.

Core flow:

```text
Product identification & analysis -> Task intent & deliverable determination -> Brief & platform/audience determination -> Storyboard complexity determination -> Model capability matching -> Generation path selection -> Script / storyboard / prompt output -> Generation & QA
```

## Lock the model by confirmed video style (highest priority, ahead of all model examples)

First restore `selected_video_style` from the full conversation and the confirmed plan, then set the following two internal variables; short confirmation follow-up turns reuse that style and do not re-guess from the distribution platform.

- When the user chooses video type 1 “UGC recommendation”, or explicitly requests a UGC / user-generated-content style: `locked_style_model_id = dreamina-seedance-2-5`, `locked_style_model_name = Seedance 2.5`. Defaults: `category=reference_image_to_video`, `duration=15` (use the user-specified integer from 4–30 seconds), `aspect_ratio=9:16`, `resolution=720p`, `count=1`, `parameters={"audio":true}`. Native audio is on by default; disable only when the user explicitly asks for silence. Keep the user-confirmed voiceover and subtitle requirements.
- Other video styles use the fast tier: `locked_style_model_id = dreamina-seedance-2-5-flash`, `locked_style_model_name = Seedance 2.5 Flash`. Product voiceover, pain-point resolution, reaction showcase, product demo, TVC ad, and unboxing recommendation use this tier unless the user explicitly specified UGC style; its duration likewise supports integers from 4–30 seconds, and its aspect ratio, resolution, audio, confirmation, and generation rules match the UGC branch.
- A platform of TikTok / Reels / Shorts / Amazon / an independent store, real people appearing in the video, or the task being sales-oriented is not sufficient to auto-classify as UGC. When the style is not yet determined, follow the original video-type selection flow and do not lock Seedance 2.5 first.
- The broad historical “product UGC” wording below does not widen this branch's scope; all hard model rules, follow-up-turn locking, and single-video and batch model parameters must reference the variables assigned above by style. `locked_style_model_id` is an internal variable, not a model name; you must replace it with the precise model ID it actually binds to before submission, and `${locked_style_model_name}` must likewise be expanded to the real display name — never submit or show the variable name to the user.
- When UGC and other styles are selected together, lock models separately by style; a batch sharing one model must not mix the two models — submit separate videos for each style instead, and never switch non-UGC styles to Seedance 2.5 just to share configuration. Multi-hook / multi-version tasks that are all UGC use Seedance 2.5; if all are other styles, use Seedance 2.5 Flash.
- Only the model branch and the explicit binding of UGC audio change; lighting knowledge, product assets, persona confirmation, script and storyboard, generation authorization, subtitles, and other business constraints follow the original rules.

## UGC_EXECUTION_PLAN (mandatory internal execution card)

Before any script, storyboard, model selection, image generation, or video generation, build and self-check an execution card internally. Do not show it to the user verbatim, but every subsequent tool call must comply with it.

```yaml
UGC_EXECUTION_PLAN:
  task_mode:
  generation_path:
  final_count:
  duration_per_video:
  voiceover_required:
  voiceover_language:
  subtitle_required:
  subtitle_language:
  persona_mode:
  must_confirm_before_generate:
  final_category:
  final_model_id:
  final_resolution:
  root_product_source_node_ids:
  persona_source_node_ids:
  final_source_node_ids:
  source_semantic_map:
```

**For the decision card, state-transition contract, and output QA, see `references/decision-card.md`; for the three priority few-shots, see `references/few-shots.md`.**

## Inputs

You may receive one or more of the following:

- Product images
- Product name, core selling points, target audience, usage scenarios, and other product information
- User-specified video type, aspect ratio, duration, language, style preference, and other generation requirements

If you have only product images and no explicit product information, summarize from the images first:

```text
Product name:
Core selling points:
- Primary selling point:
- Secondary selling point:
Target audience:
Usage scenarios:
```

During product identification, use only information visible in the images, common category knowledge, and user context; do not fabricate efficacy, specifications, certifications, sales volume, reviews, price, discounts, or brand stories. Unless the user's information or text in the image explicitly provides it, do not write unverifiable efficacy, fitness-for-use promises, professional certifications, experimental conclusions, or exaggerated results; for highly sensitive categories such as beauty and skincare, health, cleaning, and food, prefer subjective experience and visible effects, and avoid medicalized, efficacy-based, or absolute claims.

For asset intake (product detail link recognition, web fetch allowlist, image fallback path), see `references/materials-intake.md`.
  Analyze product_url together with product images; product images are passed via source_node_ids — do not pass the image URL.

---

**For the hard gates in the generation stage, see `references/gates-intake.md` (assets and preconditions) and `references/gates-delivery.md` (script and delivery gates).**

## Video types

Offer the following video types; the user may select one or more. Do not present a generic menu — first give one sentence tying the identified product to the selling points or scenarios the video could cover, then briefly explain each type in terms of the current product.

1. UGC recommendation: authentic first-person experience sharing / high-conversion TikTok-Reels format
2. Product voiceover: talking to camera about product selling points / first choice for social media ads
3. Pain-point resolution: pain scenario -> product solves it / functional products
4. Reaction showcase: delighted first-use reaction / beauty, food, tech
5. Product demo: multi-angle display + usage demo / general
6. TVC ad: brand-commercial production quality / premium product presentation
7. Unboxing recommendation: first-person unboxing delight / new products, gift sets
8. Before/after comparison: visual impact before and after use / beauty, cleaning, home

If the user already specified a video type, go straight to plan generation. If not, have the user choose first. When the user says “you recommend”, recommend 2–3 types based on product characteristics and wait for confirmation.

Choosing a video type only means choosing a creative direction; it does not confirm a generation task.

---

## Flow

### Step 1 — Product identification & analysis

Based on the product images and/or product information, identify the product type, core selling points, target audience, and usage scenarios.

Output requirements:

- Do not display a full product information card separately unless the user asks to see it.
- One sentence naming the identified product and main selling points is enough to move the user into video-type selection.
- When information is incomplete but does not block the next step, keep moving; ask a natural follow-up only when the missing information would affect plan generation.

### Step 2 — Video type selection

If the user has not specified a video type, show the options in “Video types” and let the user pick one or more. Each option's description must be tied to the current product and briefly state how that type would present the product's selling points or usage scenarios.

Example phrasing:

```text
This is identified as a [product name/category], well suited to a high-converting sales video built around [visible selling points/usage scenarios]. Choose one or more directions:

1. UGC recommendation: [authentic usage-experience angle for this product]
2. Product voiceover: [key talking points for this product]
3. Pain-point resolution: [pain point this product can address]
...
```

Notes:

- A reply of `1`, `1,2,3`, `UGC+voiceover`, etc. only means the video type was selected.
- At this point you must not query models, must not generate the final prompt, must not invoke the confirmation card, and must not start a task.

### Step 3 — Generate script, storyboard, and generation prompt

After the user confirms the video type, or has already given a complete UGC brief, generate the script, storyboard, and generation prompt for the target duration. Treat one brief as one complete video by default; the default duration is 15 seconds, and the user may specify any integer from 4–30 seconds. Completing the brief does not mean generation is confirmed. Output multiple independent plans only when the user explicitly asks for multiple versions, multi-platform sizes, multi-language versions, an A/B test, or selects multiple independent video types.

Plan requirements:

- Before generating the plan, retrieve `video/product_video/viral_product_video_15s_storyboard__principles` for sales short-video structure principles (these are based on 15 seconds; scale proportionally for other durations), then retrieve `video/product_video/video_script_templates` to select the script template that fits the current product and video type; when `subtitle_required=true`, also retrieve `general/compliance/text_overlay_policies`. If retrieval fails, say so explicitly and continue using the 4-section / 6-cell / 9-grid structures and the subtitle contract declared in this Skill; do not invent other Knowledge refs.
- When the plan includes on-camera talent, background, or lighting descriptions, retrieve `video-light-and-portrait-quality` before generating the plan, and apply its general-layer phrasing in the storyboard and final prompt: for on-camera people, pair positive and negative constraints for clean facial rendering; for backgrounds and product materials, write realistic reactions; for lighting, state source, direction, hardness, color temperature, and product sheen. When the video type is UGC recommendation, product voiceover, pain-point resolution, reaction showcase, or unboxing recommendation — handheld real-person footage — also apply its UGC live-action layer; brand-film types such as TVC ad use the general layer only. If retrieval fails, continue using the phrasing declared in this Skill; do not invent other Knowledge refs. These phrasings only enrich the prompt: they must not remove product facts, timing, voiceover, subtitles, or physics constraints, and must not change any confirmed parameter.
- When the user submits only product images/product information, Step 3 must also ask for the UGC creator / digital human persona requirements; you may output a script direction pending confirmation, but must not write an unconfirmed specific person into the final plan.
- If the user at this step selects or proposes “generate the digital human persona asset first”, immediately pause final UGC script production and execute A0.3; after the digital human asset is delivered and confirmed, rebuild the script, storyboard, and generation prompt from the product image and the digital human image.
- Ordinary short videos use the default 4-section storyboard: Hook / scenario pain point or interest point / product selling-point showcase / CTA.
- Slightly more complex videos, or durations of 20 seconds or more, use the 6-cell storyboard: Hook / scene establishment / product reveal / core selling point / usage or effect showcase / CTA.
- Commercial delivery, strict product consistency, segmented generation, and multi-version tasks use the 9-grid storyboard and wait for user confirmation before generation; the 9-grid must include a risk-check column.
- Every storyboard cell must carry the current product's key physical constraints; the final prompt must carry the physics constraints of the corresponding category.
- If a generated or uploaded person reference image is used, the storyboard and generation prompt must state person identity consistency, on-camera mode, speaking mode, and how the person interacts with the product; do not reinvent the person's appearance.
- The number of storyboard cells only represents script structure, not the number of video tasks; never call `media_generate` because of a 4-section, 6-cell, or 9-grid structure.
- This stage may output the full voiceover script, subtitle lines, and the user-visible generation prompt; do not output credits or the confirmation card's internal parameters.

Plan display formatting:

- Write the title line as: `[Video type]｜[duration]s｜9:16｜[4-section/6-cell/9-grid]`.
- Use `Subject description`; never write `Topic description`.
- Use bold field names for **Subject description**, **Voiceover script**, **Storyboard details**, and **Generation prompt**.
- For an ordinary 4-section storyboard, split the target duration into four parts (roughly 0-3s, 3-7s, 7-12s, 12-15s at 15 seconds); adjust naturally to the script, but the total must cover the full target duration.
- The slightly complex 6-cell and 9-grid storyboards must state each cell's visual goal, product exposure, character action, and voiceover/subtitle line; the 9-grid must also include the risk check.

After outputting an ordinary short-video plan, wait for the user to confirm generation; do not ask again whether the storyboard is confirmed. Enter Step 4 for model capability validation and single-video task confirmation only when the user explicitly says “generate the video directly”, “no need to see the script”, “no need to confirm the storyboard”, or an equivalent.

When storyboard confirmation is triggered, output the 6-cell or 9-grid storyboard and explicitly wait for user confirmation; you must not call `media_generate` or `media_generate` before the user confirms.

While a multi-version plan awaits confirmation, the closing lines must state the fixed generation parameters to be used after confirmation, so follow-up confirmation turns are not re-ranked by the model catalog:

```text
After confirmation I will submit [N] independent videos ([duration]s): reference_image_to_video, ${locked_style_model_name}, 9:16, 720p, with audio.
```

If the persona mode is still unconfirmed, the closing lines must ask about it first and must not read as directly generatable:

```text
Here are the script and storyboard for your confirmation. Before generation I still need the UGC creator / digital human persona: use the default real UGC creator, upload a person reference image, or generate a digital human persona first?
```

If the user selects a plan number together with a modification request, e.g. “Plan one, but change the model to a young American man”, that is a modification, not a generation confirmation. Revise that plan as requested and show it again.

### Step 4 — Generate the prompt and submit for confirmation

Enter this step only when the user explicitly asks to generate the video directly, explicitly says the script or storyboard confirmation is unnecessary, confirms generation after the Step 3 script/storyboard output, or confirms the 6-cell / 9-grid storyboard after storyboard confirmation was triggered. This step engineers the Step 3 user-visible generation prompt into the final tool-executable prompt; if the user only completed the brief, chose a video type, or asked for a script, prompt, or direction preview, do not create a media task.

Internal processing:

1. Asset selection and mapping
   - Select reference assets from the user-provided product images and the confirmed person / digital human images.
   - Select one or more product images as required by the chosen plan.
   - Build a semantic map for the images actually used, in order of use. Without a digital human this is usually `@Image1 (product hero image)`; with a digital human, always use `@Image1 (digital human persona image)`, `@Image2 (product hero image)`, and number any further packaging/label/scene reference images from `@Image3` onward.
   - Do not use unrelated images, web screenshots, or reference videos.
   - If the user requested a digital human asset that has not been delivered or confirmed, stop this step and do not create a media task.
   - If the current task was triggered by original product images, you must restore and pass the original product image nodes; never generate the video from the earlier text analysis of the product alone.
   - The order of `source_node_ids` must match the `@ImageN` order in the final prompt.
   - When a digital human is used, verify item by item before calling the generation tool: `source_node_ids[0]` maps to `@Image1 (digital human persona image)` and `source_node_ids[1]` maps to `@Image2 (product hero image)`; if any semantic or order mismatch exists, stop submission.

2. Prompt conversion
   - Convert the plan the user selected in Step 3 into a standard video generation prompt. This is not re-creation; it is engineering the confirmed plan into an executable description.
   - Preserve the confirmed video type, subject description, shot order, product selling points, and target-duration structure.
   - Action, camera movement, shot language, voiceover, or off-screen narration may be used to make the plan clearer and more generatable; do not add unconfirmed people, scenes, efficacy, or selling points just to fill fields.
   - When a digital human / person reference image is confirmed, that person must be the only on-camera person and identity-consistency constraints must be written in, e.g. “same person identity as @Image1 (digital human persona image), consistent face, hair, age range, outfit style unless user asked otherwise”.
   - When the persona mode is unconfirmed, do not write a default young woman, male creator, or any other specific person into the final prompt.
   - Category physics and product structure constraints must be written in, e.g. proportions and dimensions for home/furniture, weight and installation scale for car accessories, true color for color cosmetics, liquid flow direction for skincare.
   - Segment times must be broken down to specific seconds; never output coarse spans such as `0-15 seconds` (write the full target duration).
   - Every reference-image mention uses `@ImageN (semantic name)`; never a bare `@ImageN`.
   - If the only reference assets are product images with no scene reference image, every final prompt must open with an explicit `Single location: ...` and stay inside that single physical location throughout. Do not mix multiple spaces such as bathroom, bedroom, living room, white wall, and counter into one prompt.

3. Model selection, confirmation, and submission
   - Choose candidate capability by asset type: `reference_image_to_video` when product images exist; `text_to_video` only when no product image exists or the user accepts text-only generation.
   - The model is fixed to ${locked_style_model_name}; `media_models_list` is used only to verify it supports the target duration (4–30 seconds), 9:16, 720p, and reference-image input. In confirmation follow-up turns reuse the locked parameters; do not re-rank the catalog.
   - If the model is unavailable or does not support a user's hard requirement (e.g. 1080P), stop first and explain the trade-off; switch only after confirmation. If the user did not hard-require 1080P, submit at the resolution the model supports.
   - When the user has explicitly allowed skipping script/storyboard confirmation or has confirmed the Step 3 storyboard, create the confirmation card for a single video with `media_generate`, `duration` set to the target duration (integer 4–30 seconds), `count=1`. One video covers the full duration; multi-version, multi-language, and multi-platform tasks are submitted as separate videos.
   - For plan binding and tool error codes (compound_generation_plan_mismatch / media_analysis_required / confirmation card submission), see `references/tool-errors.md`.
   - Before creating the confirmation card, verify that the user has allowed skipping the script/storyboard or has confirmed the Step 3 storyboard, and that the UGC creator / digital human persona is explicit; any digital human asset must already be delivered and accepted. Briefly tell the user whether you are generating “one complete video (target duration)” or “multiple independent versions”; do not show the internal final prompt unless the user explicitly asks to see it.

4. Pre-generation QA
   - Self-check the prompt for product consistency, category physics, video completeness, platform fit, UGC authenticity, Hook, selling points, action, copy risk, AI artifact risk, and commercial usability.
   - With product images only, every prompt must be a single physical scene; if a cross-scene narrative is found, rewrite it or ask, and do not call the generation tool.
   - `model_id` / `shared_model_id` must equal `locked_style_model_id`.
   - Product UGC videos must include at least the original product image; when a digital human is used, also include the confirmed digital human image. If either source node is missing, do not submit.
   - If the self-check cannot guarantee a complete video, product consistency, or model capability, first ask the user to adjust the model, duration, or delivery format; never create an invalid task.

Final video prompt illustration:

For format and writing density, see `references/prompt-example.md`; actual content must come from the plan the user selected.

In actual generation, expand the final prompt from the selected plan's storyboard details; segment times must cover the full target duration and match the shot order in the plan, and the prompt must mark the reference images actually used. Without a digital human, usually `@Image1 (product hero image)`; with a digital human, always `@Image1 (digital human persona image)` and `@Image2 (product hero image)`. The order of `source_node_ids` must match the `@ImageN` order in the prompt.

Default generation parameters:

```text
category: reference_image_to_video
model_id: locked_style_model_id (UGC is fixed to ${locked_style_model_name}, other styles are fixed to Seedance 2.5 Flash; media_models_list only verifies fit)
duration: target duration (default 15, any integer 4–30 seconds)
aspect_ratio: 9:16
resolution: 720p
audio: true
count: 1
```

When multiple independent plans, multiple versions, multi-platform sizes, multi-language versions, or A/B tests are selected, generate a prompt for each independent video and submit them as independent tasks in the batch confirmation card; 4-section, 6-cell, or 9-grid storyboards must never be submitted as batch shots.

---

## Tool calls

Recommended tool chain (lite tools):

1. web fetch (or ask the user to provide the product details/images directly): when the user gives a product link, fetch the product information first (name, selling points, hero image); if it fails, ask the user to provide the product image directly.
2. Product images: use the image URLs that actually appear in the conversation as `reference_images`; never invent URLs. If an image is unavailable, say so and ask the user to re-supply it.
3. `video_analyze`: use when the product image needs analysis, to extract product type, appearance, packaging text, visible selling points, and applicable scenarios.
4. file reading: before generating the script, storyboard, and prompt, read these files:
   - `references/ecommerce-video-guide/storyboard-15s/principles.md` (general 15s storyboard principles and granularity)
   - `references/ecommerce-video-guide/script-templates-long.md` (script templates and duration specs)
   - `references/prompt-writing-guide/text-overlay.md` (when subtitles are needed: in-image text safe zones and compliance)
   - `references/voiceover-lipsync-subtitles.md` (voiceover, lip-sync, and subtitle contract)
5. `media_models_list`: before formal generation, confirm the currently available model supports reference images, 9:16, the target duration (4–30 seconds), and the target resolution.
6. `media_generate`: single complete video:
   - `model`: the model locked by the confirmed video style (the ID returned by `media_models_list`); if the locked model is unavailable, ask the user first and do not switch automatically
   - `mode`: `reference` when product images exist; null for text-only generation
   - `reference_images`: URLs of the product image (and confirmed person image), in the same order as @ImageN in the prompt
   - `params`: `aspect_ratio` defaults to `9:16`, `duration` is the target duration (default 15, any integer 4–30), `resolution` defaults to `720p`, `audio` defaults to true
7. Multiple independent deliverables (multi-version / multi-size / multi-language / A/B test): one `media_generate` call with multiple `shots`, each shot being one independent video version; never stuff the 4-section, 6-cell, or 9-grid storyboard into `shots`.

Seedance 2.5 and 2.5 Flash support single-generation durations of 4–30 seconds. If the runtime exposes a narrower duration range, fit the duration into that range and explain it to the user.

## Hard constraints

- Selecting a video type is not plan confirmation; completing the brief is not generation confirmation.
- A default person is not a confirmed person; before `spokesperson_persona` or the digital human persona mode is confirmed, do not write a specific young woman, male creator, age, ethnicity, outfit, etc. into the final prompt.
- When the user asks to generate the digital human / person asset first, finish delivering that asset and wait for user confirmation before producing the video script and prompt. Never invent a digital human skill_code; when there is no confirmable general digital human capability, state the capability gap and have the user upload a person reference image or confirm a text persona. A plain `media_generate` cannot substitute for a digital human skill.
- The original product image of a product UGC video is a root asset and must never be lost along the path; when making the video after generating a digital human, the source nodes must include both the digital human image and the original product image.
- The final video prompt's subtitle constraints follow `subtitle_required` / `subtitle_language`: when subtitles are required, keep them line by line and declare subtitle safe zones; write “no subtitles, no extra text” only when no subtitles were explicitly chosen.
- The plan stage must not output credits, the generation plan, or the confirmation card's internal parameters.
- The final generation's reference assets may come only from user product images, user-confirmed person / digital human images, and necessary scene reference images; never use unrelated images, web screenshots, or reference videos.
- The final prompt must write in the corresponding category's physics constraints: proportions and dimensions for home/furniture, weight and installation scale for car accessories, true color for color cosmetics, liquid flow direction for skincare, etc.
- With product images only and no scene reference image, the final prompt locks to a single physical scene; do not write cross-room switches like bedroom or bathroom, which would trigger `cross_scene_video_consistency_risk`.
- Model descriptions say only “${locked_style_model_name}, 9:16, [target duration]s, 720p, with audio”; do not copy other notes from the model catalog.
- Plans default to 15 seconds; when the user specifies a duration, use that value and never change it to 5 seconds because of a model default.
- Do not use a choice-card tool; video-type selection and plan-number selection are done in natural language.
- Never fabricate product efficacy, certifications, sales volume, reviews, price, discounts, experimental results, or brand stories; when not explicitly provided, do not write unverifiable efficacy, fitness-for-use promises, professional certifications, experimental conclusions, or exaggerated results.
- Do not output plans with copy only and no concrete visual content.

## Selling-point completion (web_search)

When the product image / packaging information is insufficient to extract selling points, call web search (query: brand name + product name + selling points / review), extract public selling points and high-frequency user review keywords, and cite the source; for detailed analysis dimensions follow the knowledge base `image/ecommerce/product_analysis_checklist`. Never write search results into parameter or specification visuals as if they were facts printed on the packaging.

## References

Read these local files relative to this skill directory as needed.

### Read before starting (required)

- `references/ad-creative-guide/compliance.md` (Advertising Compliance Rules) — Ads must avoid absolute claims, fake results or reviews, and unauthorized likenesses; AI content needs labels.
- `references/decision-card.md` (One-Click Product Video — Product Decision Card and Evidence Contract) — Decision card and execution contract for one-click product video: build the card, self-check each item, then call the ge…
- `references/prompt-writing-guide/banned-words.md` (Generation Prompt Banned Terms — Banned Term List and Substitutions) — Prompts must never contain platform names (Instagram, TikTok, Douyin), ad UI terms, or tool names — use pure visual desc…

### Read when needed

- `references/ad-creative-guide/cta.md` (Image / General Ad CTA Strategy — Platform Placement, Intensity, and Examples) — When platforms supply native CTA buttons (IG, FB, LinkedIn, Pinterest, Google), keep creatives CTA-free and match CTA st…
- `references/ad-creative-guide/short-video-ad-practices.md` (Short-Video Ad Creative Best Practices (Douyin/Kuaishou 2024-2025)) — 9:16 vertical, 15-30s; first-3-second hook types, muted-view design, subtitle and CTA placement. Read before writing sho…
- `references/ecommerce-image-guide/consumer-decision-factors.md` (E-commerce Category Decision Factors: Motivation, Hesitation, Modules) — Purchase motivation, hesitation points and recommended modules across furniture, beauty, fashion, baby, 3C, pet, food an…
- `references/ecommerce-image-guide/product-analysis.md` (Product Identification and Selling Point Analysis Checklist) — Pre-generation checklist for e-commerce assets: pick dimensions per category, but brand, specs, selling points and audie…
- `references/ecommerce-image-guide/product-integrity.md` (Product Integrity Rules) — Default lock product shape, color, material, logo/packaging text, key structures and accessory counts; change only on ex…
- `references/ecommerce-video-guide/script-templates-long.md` (E-commerce Video Script Templates and Platform Duration Specs) — Storyboard templates for 30-120s e-commerce videos (tutorials, close-ups), golden durations and ratios by platform, cate…
- `references/ecommerce-video-guide/storyboard-15s/principles.md` (Viral Sales Video 15s Storyboard Writing Guide — General Principles and Storyboa…) — 15s baseline (other durations scale proportionally): hook, setup, proof, result, freeze-frame/CTA storyboard principles.…
- `references/ecommerce-video-guide/ugc/seeding-shoot-and-prompts.md` (UGC Product Seeding Video Shooting & Prompt Templates) — iPhone-native UGC product-seeding short videos: five 3-second hook types, video structure, shot types, and Seedance prom…
- `references/few-shots.md` (One-Click Product Video — Three Priority Few-Shots) — Three priority few-shot examples you can imitate directly.
- `references/gates-delivery.md` (Product One-Click Video — Script and Delivery Gates) — Brief pre-checks, channel/market strategy, category physics, deliverable triage, generation paths, two-stage gates, stor…
- `references/gates-intake.md` (One-Click Product Video — Assets and Pre-Generation Gates) — UGC model lock, continuation lock, short confirmation contract, product-only entry block, persona asset gate, root produ…
- `references/materials-intake.md` (Asset Intake: Product Links and Product Images) — Product detail link recognition, web fetch URL allowlist, product image fallback path, and video_analyze usage rules.
- `references/prompt-example.md` (Final Video Prompt Example) — Writing density and per-segment structure for a final product-selling video prompt.
- `references/prompt-writing-guide/general-rules.md` (General Creation Rules) — The baseline for every image and video generation task: structured prompts (subject + action + scene + lighting + camera…
- `references/prompt-writing-guide/positive-protection.md` (Generation Prompt Banned Terms — Positive Protection Instructions and Self-Check…) — Don't just write 'no text': forbid added overlays but fully preserve native printed packaging text (brand name, ingredie…
- `references/prompt-writing-guide/prompt-optimization.md` (Parameter Guide — Prompt Optimization) — Edit tasks (reference image + edit request) must not rewrite the user prompt; only new generations get optimized.
- `references/prompt-writing-guide/style-words-historical.md` (Prompt Style Word Expansion Reference — Scene Keyword Mapping (Historical · Wuxi…) — When users mention dynasties, courts, jianghu, wuxia, or xianxia settings, expand them into English prompt keywords via …
- `references/prompt-writing-guide/text-overlay.md` (Text Overlay and Packaging Text Policies for Platform Ad Creatives) — Keep in-image text minimal and readable; don't bake long copy into images, especially for Google Responsive Display ads.
- `references/tool-errors.md` (Generation Tool Errors and Plan Binding Handling) — source_from_step_ids binding, compound_generation_plan_mismatch, media_analysis_required, and confirmation-card auto-sub…
- `references/video-generation-guide/camera-advanced.md` (Video Prompt Engineering & Character Consistency Handbook: Advanced Camera Movem…) — Compound camera moves, emotion-to-camera table, transition moves, and pacing keywords; read to pick moves by mood or wri…
- `references/video-generation-guide/camera-motion-library.md` (Camera Movement Quick Reference (Camera Motion Library)) — Dolly, Push In/Pull Out, Arc, Orbit, Tracking, Handheld, Locked Shot — a quick reference for physical camera moves, spee…
- `references/video-generation-guide/character-consistency.md` (AI Video Generation Prompt Engineering and Character Consistency Handbook — Stru…) — Six-layer AI video prompt structure, banned generic aesthetic terms, and character locking across Kling, Seedance, and V…
- `references/video-generation-guide/foundation.md` (Video Foundation Core Rules v1.0) — Determine image-to-video vs text-to-video, single-shot vs multi-shot, moving subject vs moving camera, and keep one prim…
- `references/video-light-and-portrait-quality.md` (Video Lighting and Portrait Image-Quality Constraints) — Prompt wording for clean faces, real materials and explicit lighting in product videos, plus a layer reserved for phone-…
- `references/video-script-templates.md` (E-commerce Video Script Templates) — Script structure templates for e-commerce short videos — pick by video type, read while writing scripts.
- `references/visual-design-guide/regional-aesthetics.md` (Regional Aesthetics and Audience Scenario Reference) — Choose visual style by region (Western, Japan, Korea, Southeast Asia), infer audience profiles, and pick Listing scenes.
- `references/voiceover-lipsync-subtitles.md` (One-Click Product Video — Voiceover, Lip-Sync, and Subtitle Contract) — Contract for voiceover pacing, lip-sync, and subtitle safe areas.
