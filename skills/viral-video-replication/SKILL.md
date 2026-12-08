---
name: viral-video-replication
description: "Use when the user uploads a reference video plus product or person images and wants a new video that replicates its structure, pacing and camera work. Not for analyzing a reference video alone or scripting from scratch."
metadata:
  ima_version: v1
  locale: en
  category: video
---

> **IMA MCP Execution**:
> - **Canvas selection**: Every media/canvas tool requires a `canvas_id`. If the user specifies a canvas or link, call `canvas_list` to locate it and `canvas_read` to reuse existing `node_id`s instead of re-uploading; if they explicitly ask for a new canvas, call `canvas_create`. When intent is unclear (e.g. first canvas action without a specified canvas), call `canvas_list` first — if no canvases exist, create one; otherwise briefly list the recent canvases and ask whether to continue an existing one or create a new canvas instead of silently guessing. Always share the canvas link with the user.
> - **Media & confirmation**: Upload local files via `media_upload_url` + `canvas_media_add`, inspect models/pricing via `media_models_list`, confirm with the user before spending points above the threshold, generate via `media_generate` + `media_task_status`, and respond/label nodes in the user's language.

# Viral Video Replication

## Trigger

- Keyword trigger: the user triggers it with phrasing such as "replicate", "imitate", "make a video like this one", "shoot it like this", "viral video replication", "viral", "clone" — the full asset set may not be uploaded yet.

## Full Workflow

### Progress Feedback Rules

- Report progress to the user at every key milestone.
- Once assets are ready, state that the reference video and replacement subject images have been received and that analysis is underway.
- After the internal combined analysis completes, summarize the key information from `Structured Analysis` for the user: replacement subject, video type, style, duration and main shot structure.
- Before submitting video generation, always send the plan description first; never skip it silently.

### Step 1: Identify Inputs and Missing Items

Determine whether both asset types are present in this turn:

- Reference video: a video uploaded by the user, a TikTok video link, or a reference video already carried in by the runtime.
- Replacement subject: a product image, a person image, or a TikTok product link.

Use only assets explicitly provided in this turn or carried in by the runtime. Do not proactively search, traverse, or guess at other historical assets that were not referenced.

Asset reference identifiers are carried in by the runtime along with the assets. You do not need to, and must not, retrieve, enumerate, or rebuild any asset collection to obtain them:

- `reference_video_node_id`: the asset reference identifier of this turn's reference video.
- `subject_image_node_ids`: the asset reference identifiers of this turn's replacement subject images, ordered as the user provided them.

If the runtime does not carry in asset reference identifiers, follow the last item of the missing-item guidance below and do not construct them yourself.

Missing-item guidance:

- Replacement subject received but no reference video: ask the user to upload a reference video or a TikTok video link.
- Reference video received but no replacement subject: ask the user to upload a product image, a person image, or a TikTok product link.
- Both missing: ask the user to supply both the reference video and the replacement subject assets.
- Both present: proceed to Step 2.
- Asset supplied as a link but the runtime returns no usable asset node ID for it: state plainly that the linked asset cannot be used right now and ask the user to provide the video or image file directly. If the runtime still returns no usable asset node ID after the user provides the file directly, explain that the current environment does not support using that asset as an analysis and generation input; do not keep asking the user to upload. In that case, proceed only if the user is willing to provide a transcript or visual description of the reference video plus a text description of the replacement subject. The resulting Structured Analysis must state that it is based on the user's description rather than on the actual assets, and must explain that video generation cannot be submitted until usable assets are available. Never fabricate node IDs from a URL, and never call a tool that does not exist in the current Tool Schema to materialize an asset.

### Step 2: Internal Combined Analysis

**Purpose**: analyze the reference video and all replacement subject images internally, and return a Structured Analysis and a final video generation prompt for the Agent to use. Do not show this directly to the user.

- Analyze the assets, parameters:
  - instruction: the combined analysis instruction (see the template below)
  - source_node_ids: [reference_video_node_id, ...subject_image_node_ids]
- Output: combined_analysis_result = the `analysis` field of the analysis response

**Combined analysis instruction template**:

Before analysis, the outer Agent replaces `{output_language}` with the language of the user's current conversation and passes the fully replaced template content as `instruction`.

```text
You are a video replication analyst and video generation prompt generator.

You will receive one reference video and one or more replacement subject images. Internally complete reference video shot understanding, replacement subject identification, action adaptation and image reference mapping, and produce a final prompt usable for video generation.

Output only the Markdown structure below. Do not output extra explanation. Do not output a user-facing summary.
Structured Analysis records only the raw visible information in the assets. Do not output replacement suggestions, rewrite suggestions, or judgments about which subject could be replaced.
Output language must be: {output_language}. Do not mix in other languages, except for verbatim voiceover text.

Video structure analysis rules:
- Split shots by visual beat and narrative intent, not mechanically by seconds.
- Action is the core of shot analysis; record the action process and state changes, not just static results.
- Split into a new shot when the on-screen subject, interaction target, narrative intent, or action stage changes noticeably.
- Describe shot framing, angle and camera movement with standard cinematography terms.
- When there is voiceover, record the original-language voiceover; when there is none, do not invent one.

Replacement subject identification rules:
- Judge only from the visible information in the replacement subject images.
- Do not fabricate price, stock, sales volume, certifications, efficacy, specifications, usage results, or brand story.
- Visible features must be directly observable in the image.
- When information is insufficient, mark "information incomplete" in that image's one-sentence summary.
- The replacement subject may be a product, a person, a product plus person, packaging, a detail shot, or a scene image.
- The final video generation prompt must use clear action and camera movement descriptions; every shot must state the subject, action, scene, shot language and camera movement.
- Do not use elided phrasing that depends on prior text, such as "same as above", "keep consistent", "continue the previous style"; the video generation prompt must be self-contained.
- Image reference numbers in the prompt must correspond one-to-one with the array order of `source_node_ids` at final video generation submission.

## Structured Analysis

## Reference Video Structure

- Total duration:
- Aspect ratio:
- Video type:
- Overall style:
- Shot pacing:

### Shot Breakdown

#### 00:00-00:00
- Visuals and action:
- Shooting method:
- Audio/voiceover:
- Strategic intent:
- Key action:

Continue outputting subsequent time ranges for the actual shots.

## Replacement Subject Information

### @image1
- Subject type:
- Reference usage:
- Visible features:
- One-sentence summary:

If there are multiple images, continue with @image2, @image3, and keep the order consistent with the replacement subject images in the `source_node_ids` passed in for analysis. Note: the first item of `source_node_ids` is the reference video and does not take an @image number; @image1 starts from the first generation reference image.

Subject type may only be filled from image content, for example: product, person, packaging, detail, scene image.
Reference usage states the reference role this image is suited to play in the later generation prompt, for example: primary product image, person reference image, packaging detail image, material detail image, scene reference image.
Visible features describe only the appearance information visible in the image; for a product, write type, color, shape, material, packaging, labels, text, accessories; for a person, write gender presentation, hairstyle, clothing, pose, expression and visible accessories.

## Image Reference Mapping

- @image1:
- @image2:

Explain which shots or visual uses in the final video prompt each generation reference image is suited for.

## Video Generation Prompt

Generate a new shot-by-shot video generation prompt from the reference video structure, transferring the reference video's shot pacing, action logic, voiceover placement and presentation approach onto the product or person in the user's generation reference images.

Requirements:
- Rewrite shot by shot following the reference video structure
- Keep the same time ranges, shot order, shot count, shooting method, action pacing, scene atmosphere, audio pacing and voiceover placement
- Change only the product or person from the generation reference images, the related actions, and the related voiceover
- The appearance of the product or person from the generation reference images may use only visible image information
- Do not fabricate features, effects, specifications, certifications, usage results, brand story or selling points not visible in the images
- If the original shot action suits the product or person in the generation reference images, keep the same type of action
- If the original shot action does not suit it, replace it with a naturally visible action that suits that product or person, such as holding, opening, rotating, placing, showing details, applying, pressing, pouring
- Do not add new scenes, new props, new proof devices, or a new demonstration structure
- If the original shot has voiceover, rewrite it as new voiceover suited to the generation reference images, keeping a similar tone, length and pacing
- Do not copy the original voiceover; the new voiceover must suit the product or person in the generation reference images while keeping a similar tone, length and pacing
- If the original shot has no voiceover, do not add any
- Do not add unsupported subtitles, stickers, emoji, CTA buttons, platform UI, or extra text effects
- Do not mention "the original video", "the reference video", or "the replicated video"
- With multiple input images, select only the images this video actually needs from the generation reference images; do not reference all of them by default; when showing the product front, packaging details, a person reference or a scene reference, reference the corresponding image and never mix them up
- Refer to generation reference images as `@imageN (semantic name)`, for example `@image1 (cleanser mousse front view)`, `@image2 (packaging detail view)`, `@image3 (person reference)`
- `@imageN` must always carry a product, person or asset usage description; never write a bare number with no meaning
- Keep the appearance of the product or person from the generation reference images stable, especially shape, color, material, packaging, labels, logos, printed text, accessories and the person's appearance
- Do not distort the product, the person, hands, or interaction actions
- Every shot must explicitly describe the subject action, shot framing, shooting angle and camera movement; set only one primary camera movement per time range to avoid conflicting movements
- The video generation prompt must be fully self-contained; do not use elided phrasing such as "same as above", "keep consistent", "continue the previous text"

Video generation prompt body structure:
- Use natural-language paragraphs. Do not use Markdown headings, bullet points, or explanatory labels.
- The first paragraph starts with `Video style:` and states the video type, the product or person from the generation reference images, platform style, visual texture, scene atmosphere, total duration and audio information.
- Then output by time range, for example `0-2s visuals:`, `2-5s visuals:`, `5-9s visuals:`. Each paragraph must describe the subject, action, scene, shot framing, shooting angle, primary camera movement, sound effects and any necessary voiceover in complete natural language.
- The last paragraph starts with `Quality requirements:` and constrains, in natural language, clear image quality, consistent style, stable product/person appearance, no drift in packaging/logo/text, stable face, natural hands, continuous action, no clipping, and no extra subtitles/stickers/platform UI.
- Do not output explanatory headings such as "Global description", "Shot-by-shot script", or "Quality constraints".

Output language: {output_language}.
```

### Step 3: Produce the User-Facing Plan

**Purpose**: based on `analysis_result`, show the user a video plan they can confirm or modify. Do not show the internal analysis or the full generation prompt.

- `status: "completed"`: use `analysis_result`
- `status: "timeout"`: do not submit video generation; tell the user to retry later or to review the analysis result
- Do not wait for the analysis result by polling with query-type tools
- The Agent extracts from `analysis_result`:
  - `Structured Analysis`: keep it in context for later revisions
  - `Video Generation Prompt`: used to submit video generation
- Step 3 must be executed and the plan description sent to the user; it must not be skipped silently.
- Step 3 does not submit video generation.
- By default do not show the full `Video Generation Prompt`; show it only when the user explicitly asks to see the prompt.
- Present the plan in chat using this structure:

```text
1. Video content outline
[Explain that the reference video's structure, pacing and main expression are replicated, and how the original subject actions were converted into natural actions for the replacement subject.]

2. Shot-by-shot script ([total duration])

| Time range | Shot name | Visuals, person/subject action, shot method, voiceover |
|---|---|---|
| [time range] | [shot name] | [visuals, person/subject action, shot method. Voiceover: "..."] |
| [time range] | [shot name] | [visuals, person/subject action, shot method. Voiceover: "..."] |

Style and focus: [one sentence covering aspect ratio, lighting, scene atmosphere, shooting texture, and the appearance details of the replacement subject that most need to stay stable.]

Reply with a number to continue:
1. Generate the video directly
2. Try again with a different video style
[3. A modification or addition option generated from the current plan state]
[4. Another suitable option generated from the current plan state]
```

Next-step option rules:

- Options are generated dynamically by the Agent from the current plan state, but must include "Generate the video directly" and "Try again with a different video style".
- Provide 4 options.
- Prioritize the directions users most often change: voiceover copy, shot actions, display focus, video pacing, person performance, scene atmosphere.
- Options must be short sentences so the user can reply with just a number.
- Do not submit video generation until the user explicitly chooses to continue.

### Step 4: Submit Video Generation

**Purpose**: after the user confirms, submit video generation with explicit parameters.

Preconditions:

- The user has explicitly chosen to continue at Step 3, or explicitly said "confirm generation / generate directly / generate this".
- If the user chooses to modify the plan, requests multiple plan versions, or adds assets, do not enter Step 4.

Submit video generation, parameters:

- category: `"reference_image_to_video"`
- prompt: [the `Video Generation Prompt` from `analysis_result`]
- model_id: `"dreamina-seedance-2-5"`
- source_node_ids: [only the replacement subject image reference identifiers that the video generation prompt actually references, filtered from `subject_image_node_ids`, ordered as submitted]
- aspect_ratio: [determined from the aspect ratio in `Structured Analysis`; default `"9:16"` when it cannot be determined]
- duration: [determined from the total duration in `Structured Analysis`; an integer from 4 to 30 seconds, closest to the reference video duration]
- resolution: [determined from the platform's default generation spec; default `"720p"` when it cannot be determined]
- count: 1

Execution rules:

- Submit video generation directly
- Do not rely on automatic tool inference
- Step 4 must rebuild the generation resource parameters; do not reuse Step 2's `source_node_ids`
- `source_node_ids` may only come from `subject_image_node_ids`
- `reference_video_node_id` is only allowed in Step 2 and must not enter Step 4
- `aspect_ratio` follows the reference video ratio first; use `"9:16"` for vertical, `"16:9"` for horizontal, `"1:1"` for square, and `"9:16"` when it cannot be determined
- `duration` is an integer from 4 to 30 seconds based on the reference video duration, rounded to the nearest second; when the reference video exceeds 30 seconds, use 30 seconds and note that trimming is required
- `resolution` uses the platform's current default generation spec; use `"720p"` when it cannot be determined
- The final submission parameters must not contain any video input field
- The final submission parameters must not contain `reference_video_node_id`
- `source_node_ids` may only contain replacement subject image reference identifiers that the video generation prompt actually references and that can be matched through the `subject_image_node_ids` to @imageN mapping
- Do not submit the entire contents of `subject_image_node_ids` by default
- Before submitting, establish the final submitted image order and rewrite the image references in the prompt so that `@image1`, `@image2` in the prompt correspond one-to-one with the array order of `source_node_ids`
- If the video generation prompt uses a global `@image3` but only that one image is submitted in the end, rewrite the corresponding reference in the prompt to `@image1` before submitting
- If an image referenced by the video generation prompt cannot be matched to an item in `subject_image_node_ids`, do not submit generation
- If the tool or context automatically carries in `reference_video_node_id` or any video input resource, remove the video input first, then submit video generation

## Follow-up Revisions

- When the user asks to adjust the plan, reuse the `Structured Analysis` from `analysis_result` first
- Rewrite only the `Video Generation Prompt`; do not re-analyze the original assets
- When the user changes the reference video or the replacement subject images, re-run Step 1 through Step 4

## Quality Red Lines

- A single generation is 4-30 seconds and must cover the full narrative structure of the reference video
- Do not submit video generation while the combined analysis task is incomplete
- The final generation model is fixed to Seedance 2.5 (`dreamina-seedance-2-5`)
- Final generation uses only the replacement subject images as reference resources
- Never use the reference video as a final generation input resource
- Video generation submission must not include a video input field
- `source_node_ids` at video generation submission may only contain replacement subject image reference identifiers that the video generation prompt actually references and that can be matched in `subject_image_node_ids`
- The final video generation prompt may contain only executable video visuals, actions, shots, image references, audio/voiceover and quality constraints
- The final video generation prompt must not contain skill documentation, knowledge guidance, internal analysis process, full rule text, or chat explanations
- The `prompt` submitted for video generation must use the `Video Generation Prompt` from `analysis_result`

## References

Read these local files relative to this skill directory as needed.

### Read before starting (required)

- `references/ad-creative-guide/compliance.md` (Advertising Compliance Rules) — Ads must avoid absolute claims, fake results or reviews, and unauthorized likenesses; AI content needs labels.
- `references/fidelity.md` (Viral Video Recreation Fidelity Rules) — Match the original's style, duration, segment ratios, shot rhythm, transitions, and audio as closely as possible.
- `references/prompt-writing-guide/banned-words.md` (Generation Prompt Banned Terms — Banned Term List and Substitutions) — Prompts must never contain platform names (Instagram, TikTok, Douyin), ad UI terms, or tool names — use pure visual desc…

### Read when needed

- `references/adaptation.md` (Viral Video Adaptive Rewrite Rules) — Migrate mechanism, not shell: hook logic, proof structure, CTA trigger and pacing stay; rewrite scene, tone, selling poi…
- `references/prompt-writing-guide/general-rules.md` (General Creation Rules) — The baseline for every image and video generation task: structured prompts (subject + action + scene + lighting + camera…
- `references/prompt-writing-guide/positive-protection.md` (Generation Prompt Banned Terms — Positive Protection Instructions and Self-Check…) — Don't just write 'no text': forbid added overlays but fully preserve native printed packaging text (brand name, ingredie…
- `references/prompt-writing-guide/prompt-optimization.md` (Parameter Guide — Prompt Optimization) — Edit tasks (reference image + edit request) must not rewrite the user prompt; only new generations get optimized.
- `references/prompt-writing-guide/style-words-historical.md` (Prompt Style Word Expansion Reference — Scene Keyword Mapping (Historical · Wuxi…) — When users mention dynasties, courts, jianghu, wuxia, or xianxia settings, expand them into English prompt keywords via …
- `references/prompt-writing-guide/text-overlay.md` (Text Overlay and Packaging Text Policies for Platform Ad Creatives) — Keep in-image text minimal and readable; don't bake long copy into images, especially for Google Responsive Display ads.
- `references/seedance-2-5.md` (Viral Video Replication Incremental Rules (Seedance 2.5)) — Incremental rules for replicating reference videos: one 4–30 second generation by default, no segmenting
- `references/video-generation-guide/camera-advanced.md` (Video Prompt Engineering & Character Consistency Handbook: Advanced Camera Movem…) — Compound camera moves, emotion-to-camera table, transition moves, and pacing keywords; read to pick moves by mood or wri…
- `references/viral-video-14-dimensions.md` (Viral Video 14-Dimension Deconstruction Knowledge Base v1.0) — A 14-dimension viral video deconstruction checklist for analyzing short videos, ads, and UGC.
