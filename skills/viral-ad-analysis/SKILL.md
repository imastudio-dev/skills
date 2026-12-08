---
name: viral-ad-analysis
description: "Use when a user uploads a viral sales video to break down its hook, selling points, pacing, shot structure, and CTA, then recreate it with their own product; not for data reports or non-commerce videos."
metadata:
  ima_version: v1
  locale: en
  category: video
---

> **IMA MCP Execution**:
> - **Canvas selection**: Every media/canvas tool requires a `canvas_id`. If the user specifies a canvas or link, call `canvas_list` to locate it and `canvas_read` to reuse existing `node_id`s instead of re-uploading; if they explicitly ask for a new canvas, call `canvas_create`. When intent is unclear (e.g. first canvas action without a specified canvas), call `canvas_list` first — if no canvases exist, create one; otherwise briefly list the recent canvases and ask whether to continue an existing one or create a new canvas instead of silently guessing. Always share the canvas link with the user.
> - **Media & confirmation**: Upload local files via `media_upload_url` + `canvas_media_add`, inspect models/pricing via `media_models_list`, confirm with the user before spending points above the threshold, generate via `media_generate` + `media_task_status`, and respond/label nodes in the user's language.

# Viral Sales Video Analysis and Replication

## Purpose

This skill delivers a complete loop: analyze a viral video, then replicate it with the user's own product. It does not stop at analysis, and it does not merely hand results off to a separate replication skill.

Runtime skill identifier: `tiktok.viral_ad_analysis`.

Core goals:

- Analyze the reference video's viral structure, key shots, pacing, Hook, Benefits and CTA.
- Save the analysis as `viral_analysis_result` and use it as high-priority constraint context for replication inside this skill.
- Once the user provides product images, subject images or product assets, complete product visual analysis, subject replacement mapping and the final video generation prompt inside this skill.
- On user confirmation, call `media_generate` from this skill to submit the video generation job.

`viral_analysis_result` exists so that when the user says 'replicate this video with my product' or 'replicate the video you just analyzed' in a later turn, this skill restores the analyzed video's structure, shot order, pacing, Hook/CTA and constraints. Do not treat it as the sole artifact to hand off to an external replication skill.

## Trigger Conditions

- The user explicitly asks to analyze the video uploaded in this turn, e.g. 'viral analysis', 'break down this video', 'why did this video blow up', 'extract the hook', 'analyze selling points and CTA', 'generate a storyboard blueprint'.
- The user asks to analyze and replicate, e.g. 'analyze and replicate', 'replicate this video with my product', 'swap this video's product for mine', 'make the same video following this viral one'.
- The user completed a viral analysis in the previous turn and now says 'replicate this video', 'replicate the one you just analyzed with my product', 'clone this', and `viral_analysis_result` or `last_analyzed_video` exists in context.
- If the user asks only for replication but no reference video is available, ask the user to upload a reference video.
- If a reference video exists but product images, subject images or product assets are missing, finish the analysis first, then ask the user to add product assets before replication.

## Operating Modes

### 1. Analysis Only

Applies when:

- The user only asks for analysis.
- The user provides no product images, subject images or product assets.

Result:

- Call `analyze_video`, then output a user-readable viral analysis.
- Also produce a structured result that can be saved as `viral_analysis_result`.
- Close by telling the user they can upload product images or subject images to replicate the video directly with this skill.

### 2. Analyze Then Replicate

Applies when:

- The user uploads a reference video and product assets in the same turn and asks for replication.
- The user completed viral analysis in the previous turn and adds product assets this turn with a replication request.
- The user completed viral analysis in the previous turn, product asset context already exists this turn, and the user asks for replication.

Result:

- Use `viral_analysis_result`, or re-analyze the reference video.
- Analyze the product images, subject images or product assets.
- Generate the subject replacement mapping and the final video generation prompt.
- Show the replication plan and 4 next-step options first.
- Call `media_generate` only after user confirmation.

### 3. Generate After Confirmation

Applies when:

- The user replies '1', 'generate the video directly', 'confirm generation' or 'generate with this'.
- The user states 'analyze and generate directly' in the same turn and both the reference video and product assets are complete.

Result:

- Use the already generated video generation prompt.
- Call `media_generate` following the submission rules.
- Tell the user the job has been submitted and report its current status.

## Full Workflow

### Step 1: Identify the Task Mode and Asset Completeness

- Determine whether the current request is analysis only, analyze-and-replicate, confirmed generation, or revision of the current replication plan.
- Reference video source priority:
  1. The video the user uploaded in this turn.
  2. A video asset the user explicitly selected or referenced in the current session.
  3. A reference video asset reference identifier already supplied in the request parameters or runtime context.
  4. `last_analyzed_video` in context.
  5. The video associated with the most recent `viral_analysis_result`.
- Product/subject asset source priority:
  1. Product images, subject images, person images or product-plus-person images uploaded by the user in this turn.
  2. Image assets the user explicitly selected or referenced in the current session.
  3. Product/subject image asset reference identifiers already supplied in the request parameters or runtime context.
  4. A product description, product link or product ID the user explicitly provides.
- When the product asset is a product link or product ID, call web fetch (or ask the user to provide the product details/images directly) first to fetch product details. If it returns `main_images` and the runtime supplies usable asset node IDs for those product images, use those `node_ids` as the product/subject image nodes. If no usable node ID is available, state plainly that the product images behind that link cannot be used as image assets right now and ask the user to provide the product image files directly. If the runtime still supplies no usable asset reference after the user switches to files, explain that the current environment cannot accept that asset as analysis input and do not ask the user to upload again; continue only if the user is willing to provide a text description of the product, and label the resulting product analysis as based on the user's description rather than on inspected assets, noting that no product-image-dependent replication prompt can be produced until a usable asset is available. Never fabricate node IDs from a URL, and never call a tool that does not exist in the current tool schema in order to materialize an asset.
- If the reference video is missing, ask only for the reference video upload.
- If the user asks for replication but product/subject assets are missing, ask only for product images, subject images or product assets.
- If the user asks for analysis only, do not block the analysis for missing product assets.

### Step 2: Prepare Assets

- The reference video is for analysis only; never use it as an input to final video generation.
- Product/subject images are used for product analysis and as final video generation input.
- Asset reference identifiers arrive from the runtime together with the assets; do not retrieve, enumerate or reconstruct any asset collection to obtain them. If the runtime supplies none, handle it as missing assets per Step 1 and never construct them yourself.
- Split out and record:
  - `reference_video_node_id`
  - `subject_image_node_ids`
  - `product_text_context` (the user's product description, or name/description/product_url returned by web fetch (or ask the user to provide the product details/images directly))

### Step 3: Reference Video Viral Analysis

- First read `references/breakdown-14-dimensions.md` and use its content as the basis for the reference video analysis instruction.
- Call `analyze_video` with:
  - `instruction`: the reference video analysis instruction, incorporating the content of `references/breakdown-14-dimensions.md`.
  - `source_node_ids`: [`reference_video_node_id`]
- Never show raw tool output to the user.
- Save the analysis result as `viral_analysis_result`.

### Step 4: User Output for Analysis Only

Output the analysis from Step 3.

### Step 5: Product Analysis and Replication Prompt Generation

When both the reference video analysis result and the product/subject assets are available, call `analyze_video` with the product analysis and replication generation instruction.

Input requirements:

- If `viral_analysis_result` exists, place it in `instruction` as the highest-priority constraint.
- If `viral_analysis_result` does not exist, also place the reference video analysis requirements in `instruction` and set `source_node_ids` to [`reference_video_node_id`, ...`subject_image_node_ids`]; the instruction must state that the first node is the reference video and the following nodes are product/subject images.
- If `viral_analysis_result` exists, `source_node_ids` contains only the product/subject image nodes: [`subject_image_node_ids`].
- Product description text may be placed in `instruction` but must not replace visible facts in the images.

Record the tool output as `replication_result`; it must contain:

- `Structured Analysis`
- `Product/Subject Visual Report`
- `Image Reference Mapping`
- `Video Generation Prompt`

### Step 6: Generate the User-Facing Replication Plan

Based on `replication_result`, present a confirmable, editable video plan to the user. Do not show the full raw tool text. By default, do not show the full video generation prompt unless the user explicitly asks for it.

Output structure:

```text
1. Video Content Outline
[Explain which structure, pacing and main expression of the reference video were replicated, and how the original subject's actions were converted into natural actions for the user's product/subject.]

2. Storyboard Script ([Total Duration])

[start-end time], [shot name]: [visuals, person/subject action, camera approach. Voiceover: '...']
[start-end time], [shot name]: [visuals, person/subject action, camera approach. Voiceover: '...']

3. Video Style Settings

Visuals: [aspect ratio, resolution, lighting, scene atmosphere, shooting texture]
Subject: [key appearance and display focus of the replacement subject]
Person: [if a person must appear, describe their state and actions; omit if no person is needed]
Core: [what must stay stable in this generation]

Reply with a number to continue:
1. Generate the video directly
2. Produce another version in a different video style
3. Adjust the voiceover script
4. Adjust camera actions or display focus
```

Next-step option rules:

- The option count is fixed at 4.
- Option 1 must be 'Generate the video directly'.
- Option 2 must be 'Produce another version in a different video style'.
- Options 3 and 4 are generated dynamically from the current plan state, prioritizing voiceover, camera actions, display focus, video pacing, person performance and scene atmosphere.
- Do not call `media_generate` before user confirmation, unless the current request already explicitly says 'analyze and generate directly'.

### Step 7: Submit Video Generation

Preconditions:

- The user has confirmed generation, or the current request explicitly requires 'analyze and generate directly'.
- The video generation prompt from `replication_result` exists.
- The image asset reference identifiers actually referenced by the prompt can be identified within `subject_image_node_ids`.

Call `media_generate`:

- `category`: `reference_image_to_video`
- `prompt`: the video generation prompt from `replication_result`
- `model_id`: `dreamina-seedance-2-5-flash`
- `source_node_ids`: only the image asset reference identifiers that the final prompt actually references and that come from `subject_image_node_ids`
- `aspect_ratio`: follow the reference video ratio; `9:16` for vertical, `16:9` for horizontal, `1:1` for square, `9:16` when undeterminable
- `duration`: an integer of 4-30 seconds matching the reference video length, rounded to the nearest second; use 30 seconds when the reference video exceeds 30 seconds
- `resolution`: default `720p`

Submission rules:

- Final submission parameters must not contain the reference video URL.
- Final submission parameters must not contain `reference_video_node_id`.
- `source_node_ids` must come only from `subject_image_node_ids`.
- If the prompt uses `@Image3` but only that one image is submitted, rewrite the reference in the prompt to `@Image1` before submitting.
- If an image referenced by the prompt cannot be matched to an entry in the `subject_image_node_ids` and `@ImageN` numbering, do not submit generation.
- Before submitting, verify the prompt is self-contained and contains no skill documentation, internal analysis rules, chat commentary or meta-narration such as 'reference video', 'original video' or 'replicated video'.

### Step 8: Follow-Up Revisions

- When the user asks to adjust the plan, reuse `viral_analysis_result` and `replication_result` first.
- Rewrite only the video generation prompt; do not re-analyze the source assets.
- When the user swaps the reference video or the product/subject assets, rerun Steps 1 through 7.

## Product Analysis and Replication Prompt Generation Instruction

Before calling, the outer Agent replaces `{output_language}`, `{viral_analysis_result}` and `{product_text_context}` with the current context and passes the full replaced content into `analyze_video.instruction`.

```text
You are a video replication analyst and video generation prompt generator.

You will receive:
1. A completed viral_analysis_result:
{viral_analysis_result}

2. One or more product/subject images provided by the user.

3. The user's product description text, if provided:
{product_text_context}

Complete product visual analysis, subject replacement mapping and the final video generation prompt in a single task. Do not delegate this task to another skill.

The output language must be: {output_language}. Do not mix in other languages except for quoted voiceover from the original video or original packaging text.

## Core Rules

- The highest priority is the original video's structure, shot order, shot count, time ranges, pacing, Hook, Benefits and CTA from viral_analysis_result.
- Replace only the original product/subject, product-related actions, product-related voiceover and product-related visible elements.
- Do not add scenes, character relationships, proof methods, selling points, efficacy, specifications, certifications, sales figures, results or CTA structures that the original video does not contain.
- Product appearance may come only from visible information in the user's images.
- Product description text may supplement but must not conflict with visible facts in the images.
- For specifications, certifications, efficacy, brand stories, person identities or platform data that cannot be determined from the assets, write 'needs user input'; never fabricate.
- If the original shot action suits the new product, keep the same type of action.
- If the original shot action does not suit the new product, replace it with a natural visible action suited to that subject, such as holding, opening, rotating, placing, showing details, applying, pressing or pouring.
- If the original shot has voiceover, rewrite it into new voiceover suited to the new product while keeping a similar tone, length and rhythm.
- If the original shot has no voiceover, do not add voiceover.
- Do not add subtitles, stickers, emoji, CTA buttons or extra text effects.
- Never mention 'original video', 'reference video' or 'replicated video' in the final video generation prompt.
- Image references must be established as @Image1, @Image2, @Image3 in the input order of the product/subject images.
- Every shot must explicitly describe the subject action, shot framing, shooting angle, camera movement, audio/voiceover and product appearance stability requirements.
- The video generation prompt must be fully self-contained and must not use elisions such as 'same as above', 'keep consistent' or 'continue the previous style'.

## Output Structure

Output only the following structure, with no extra explanation.

## Structured Analysis

### Reference Structure Reuse
- Total duration:
- Aspect ratio:
- Shot count:
- Structural chain:
- Must keep:
- May replace:
- Must not add:

### Product/Subject Visual Report

#### @Image1
- Subject type:
- Reference purpose:
- Visible features:
- Core visual appearance:
- Visible key selling points:
- Physical interaction methods:
- Needs user input:

If there are multiple images, continue with @Image2, @Image3 and keep them in the same order as the product/subject image input.

### Image Reference Mapping
- @Image1:
- @Image2:
- @Image3:

Explain which shots or visual uses in the final video prompt each image suits.

## Video Generation Prompt

Generate a new video generation prompt shot by shot following the reference structure in viral_analysis_result, replacing the original subject in the video with the subject in the user's uploaded images.

Video generation prompt body structure:

The first paragraph starts with `Video style:` and states the video type, replacement subject, platform style, visual texture, scene atmosphere, total duration and audio information.

Subsequent paragraphs are output by time range, e.g. `0-2s shot:`, `2-5s shot:`, `5-9s shot:`. Each paragraph must describe in complete natural language the visuals, subject appearance, subject action, person/hand/prop interaction, shooting approach, camera movement, sound effects and any necessary new voiceover.

The final paragraph starts with `Quality requirements:` and constrains in natural language: clear image quality, consistent style, stable subject appearance, stable packaging/labels/text, natural person or hands, audio synchronized with action, no subtitles or text overlays.

Do not output explanatory headings such as 'Global Description', 'Shot-by-Shot Script' or 'Quality Constraints'.
```

## Hard Rules

- When the user asks for replication, this skill must handle the replication directly and must not merely say 'hand off to the replication skill'.
- Do not treat a 'replication preparation pack' as the final result; when assets are complete, you must produce a video generation prompt usable for video generation.
- The reference video is for analysis and constraints only; never use it as an input asset for the final `media_generate` call.
- Final generation uses only product/subject images as `source_node_ids`.
- The final video generation prompt must not contain skill documentation, internal analysis process, full rule text or chat commentary.
- Never fabricate selling points, efficacy, specifications, certifications, sales figures or results that are neither visible in the product images nor explicitly provided by the user.
- Never add proof methods, scene structures, character relationships or CTA structures absent from the original video.
- Never change the reference video's shot order, shot count, pacing or main ad structure unless the user explicitly asks for an adaptation.
- Generate a single video of 4-30 seconds; when the reference video exceeds 30 seconds, keep the most essential 30-second structure and explain the cut.
- Do not use Markdown horizontal rules or separators in user-facing output.

## Testing Mode
- Before every reply, state clearly which skill and version number are currently in use.
- When knowledge base references are used, state the knowledge base name before every reply.

## Competitor and Trend Research (web_search)

When breakdown or analysis needs an external reference (similar viral videos, competitor selling points, category trends), call web search and cite the sources in the conclusions; derive the product's own selling point dimensions per `references/ecommerce-image-guide/product-analysis.md`.

## References

Read these local files relative to this skill directory as needed.

### Read before starting (required)

- `references/ad-creative-guide/compliance.md` (Advertising Compliance Rules) — Ads must avoid absolute claims, fake results or reviews, and unauthorized likenesses; AI content needs labels.
- `references/prompt-writing-guide/banned-words.md` (Generation Prompt Banned Terms — Banned Term List and Substitutions) — Prompts must never contain platform names (Instagram, TikTok, Douyin), ad UI terms, or tool names — use pure visual desc…

### Read when needed

- `references/ad-creative-guide/cta.md` (Image / General Ad CTA Strategy — Platform Placement, Intensity, and Examples) — When platforms supply native CTA buttons (IG, FB, LinkedIn, Pinterest, Google), keep creatives CTA-free and match CTA st…
- `references/ad-creative-guide/short-video-ad-practices.md` (Short-Video Ad Creative Best Practices (Douyin/Kuaishou 2024-2025)) — 9:16 vertical, 15-30s; first-3-second hook types, muted-view design, subtitle and CTA placement. Read before writing sho…
- `references/adapted-rewrite-rules.md` (Adaptation Rewrite Rules) — An adaptation rewrite transfers the effective mechanics, not the original video's shell.
- `references/breakdown-14-dimensions.md` (Viral Video 14-Dimension Teardown Checklist) — Hook, pacing, stimulus density, emotion curve, platform feel, transitions, sound, comment triggers — read before recreat…
- `references/clone-fidelity-rules.md` (Replication Fidelity Rules) — Qualitative fidelity spec for viral-video replication: match color tone, saturation, contrast, filter, depth of field an…
- `references/ecommerce-image-guide/product-analysis.md` (Product Identification and Selling Point Analysis Checklist) — Pre-generation checklist for e-commerce assets: pick dimensions per category, but brand, specs, selling points and audie…
- `references/ecommerce-video-guide/failure-modes.md` (Common Video Ad Failure Modes — Core Rules and Self-Audit Checklist) — Never resize one asset across platforms — compose each platform's layout independently.
- `references/ecommerce-video-guide/storyboard-15s/principles.md` (Viral Sales Video 15s Storyboard Writing Guide — General Principles and Storyboa…) — 15s baseline (other durations scale proportionally): hook, setup, proof, result, freeze-frame/CTA storyboard principles.…
- `references/prompt-writing-guide/general-rules.md` (General Creation Rules) — The baseline for every image and video generation task: structured prompts (subject + action + scene + lighting + camera…
- `references/prompt-writing-guide/model-differences.md` (Prompt Differences Across Models (Image · Video · Audio)) — Prompt conventions for each image, video, and audio model the platform supports; read after selecting a model, before wr…
- `references/prompt-writing-guide/positive-protection.md` (Generation Prompt Banned Terms — Positive Protection Instructions and Self-Check…) — Don't just write 'no text': forbid added overlays but fully preserve native printed packaging text (brand name, ingredie…
- `references/prompt-writing-guide/prompt-optimization.md` (Parameter Guide — Prompt Optimization) — Edit tasks (reference image + edit request) must not rewrite the user prompt; only new generations get optimized.
- `references/prompt-writing-guide/style-words-historical.md` (Prompt Style Word Expansion Reference — Scene Keyword Mapping (Historical · Wuxi…) — When users mention dynasties, courts, jianghu, wuxia, or xianxia settings, expand them into English prompt keywords via …
- `references/prompt-writing-guide/text-overlay.md` (Text Overlay and Packaging Text Policies for Platform Ad Creatives) — Keep in-image text minimal and readable; don't bake long copy into images, especially for Google Responsive Display ads.
- `references/video-generation-guide/camera-advanced.md` (Video Prompt Engineering & Character Consistency Handbook: Advanced Camera Movem…) — Compound camera moves, emotion-to-camera table, transition moves, and pacing keywords; read to pick moves by mood or wri…
- `references/video-generation-guide/character-consistency.md` (AI Video Generation Prompt Engineering and Character Consistency Handbook — Stru…) — Six-layer AI video prompt structure, banned generic aesthetic terms, and character locking across Kling, Seedance, and V…
- `references/video-script-templates.md` (E-commerce Video Script Templates) — Script structure templates for e-commerce short videos — pick by video type, read while writing scripts.
- `references/viral-video-14-dimensions.md` (Viral Video 14-Dimension Deconstruction Knowledge Base v1.0) — A 14-dimension viral video deconstruction checklist for analyzing short videos, ads, and UGC.
- `references/visual-design-guide/regional-aesthetics.md` (Regional Aesthetics and Audience Scenario Reference) — Choose visual style by region (Western, Japan, Korea, Southeast Asia), infer audience profiles, and pick Listing scenes.
