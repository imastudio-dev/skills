---
title: "One-Click Product Video — Assets and Pre-Generation Gates"
summary: "UGC model lock, continuation lock, short confirmation contract, product-only entry block, persona asset gate, root product assets kept."
---

# One-Click Product Video — Assets and Pre-Generation Gates

## UGC Brief Intake and Generation-Stage Gates (High Priority)

This section takes precedence over the later "Video Types", "Workflow", "Tool Calls", and "Hard Constraints" sections. Where rules conflict, this section governs.

### A0. Fixed Model for Product UGC Video (Highest Priority)

Product UGC video always uses ${locked_style_model_name} / locked_style_model_id. "Product UGC video" here includes UGC recommendation, product talking-head, product review, unboxing, short-form sales videos, TikTok / Reels / Shorts / Amazon / Standalone Store placements, and standalone deliverables with multiple hooks, multiple versions, or A/B tests.

- `query_models` is used only to verify that ${locked_style_model_name} is available and supports the current `category` / `duration` / `aspect_ratio` / `resolution` / reference-image input. It is not used to re-select the best model from Wan, PixVerse, Vidu, and the like.
- The final model variable for product UGC is fixed: `final_model_id = locked_style_model_id`; `media_generate.model_id` and `batch_generate_video.shared_model_id` must equal `final_model_id`.
- The default resolution is `720p`, which ${locked_style_model_name} supports. Unless the user explicitly requires 1080p / 4k, do not switch to Wan for 1080P.
- If ${locked_style_model_name} is `fit` in the model list, you must still use ${locked_style_model_name} even when `query_models.selected_model_id` is `wan2.6-r2v` / `wan2.7-r2v`, or when the catalog notes describe Wan 2.7 as the "first choice for multi-image product/person reference".
- If ${locked_style_model_name} is unavailable, is not `fit`, or does not support a parameter the user explicitly requires, stop the submission and ask the user: adjust to parameters ${locked_style_model_name} supports, or confirm switching to a non-${locked_style_model_name} model. No fallback is allowed before confirmation.
- Never write model_id / shared_model_id as wan2.7-r2v; any generation tool parameter containing `wan2.7-r2v` is a pre-submission self-check failure and must be corrected to ${locked_style_model_name} first, with no generation tool call.
- Do not tell the user "using Wan 2.7" or "Wan 2.7 is a better fit". User-visible explanations must uniformly read "using ${locked_style_model_name}, 9:16, [target duration]s, 720p, with audio".

### A0.1 Model Lock on Confirmation Continuation Rounds (Highest Priority)

When the previous round already output a product UGC script, storyboard, or generation prompts, and the user's current turn is only a confirmation such as "confirm generation", "start generating", "generate it this way", "generate these", this round must continue to follow the product UGC model lock rules. Even if the runtime planner_context does not currently carry `source_node_ids`, this round must not be treated as a new generic video generation request, and no model may be re-selected from the catalog.

Before calling `query_models`, set the following immutable internal variables:

```text
final_category = reference_image_to_video
final_model_id = locked_style_model_id
final_duration = target duration (default 15 seconds; any integer from 4–30 seconds)
final_aspect_ratio = 9:16
final_resolution = 720p
final_audio = true
```

After calling `query_models(category=reference_image_to_video)`, perform only the ${locked_style_model_name} availability check:

1. If `locked_style_model_id` is `fit` in the returned list, the generation tool parameters must keep using `final_model_id` and `final_resolution` above.
2. `selected_model_id`, `agent_note`, `display_name`, model defaults, and the 1080P option are not selection criteria for product UGC. Catalog copy such as "Wan 2.7 Reference Video", "first choice for multi-image product/person reference", "1080P", "Seedance 2.5 Flash" is model-catalog information only and must not be copied into thinking, user-visible replies, or generation parameters.
3. If you find yourself about to output "using Wan 2.7", `wan2.7-r2v`, `wan2.6-r2v` or `1080P`, the self-check for this round has failed; immediately rewrite it as `locked_style_model_id + 720p` and do not call the generation tool.
4. If the previous round's product-image nodes are missing from planner_context but the product images, `analyze_media` results, or a confirmed plan exist in the session history, first recover the source nodes from session history; if recovery fails, only ask the user to re-select or re-upload the product images. Do not switch to Wan or text_to_video because of this.
5. Multiple hooks / multiple versions are multiple final deliverables; they affect only whether `batch_generate_video` is used, not the model or resolution. `batch_generate_video.shared_model_id` remains fixed at `locked_style_model_id` and `shared_resolution` remains fixed at `720p`.

### A0.1B Short Confirmation / Recovery Query Continuation Contract (Highest Priority)

The following inputs are all treated as continuations by default, not as new tasks:

- `1 / 2 / 3`
- `good / sure / confirm / continue / start / generate`
- `ok / okay / go / proceed`
- `the persona looks great / go with this / are you stuck / how is it going / what is the status`

When the current turn's input is one of these short confirmations or recovery queries, and any confirmed state already exists from the previous round:

- confirmed brief
- confirmed storyboard
- confirmed persona
- confirmed final video version count
- confirmed product image / persona image source nodes

then the following recovery order must be executed:

1. First recover the `UGC_EXECUTION_PLAN` confirmed in the previous round.
2. Then recover `root_product_source_node_ids`, `persona_source_node_ids`, `final_source_node_ids`.
3. Then recover the confirmed `final_count` and `duration_per_video` from the previous round.
4. Only then may you continue calling model query or generation tools.

The following are forbidden on a short confirmation round:

- Reinterpreting "3 hook versions" as 3 `5s` shots
- Changing the duration the user already confirmed to a different number of seconds (anything from 4–30 seconds can be generated directly, with no downgrade needed)
- Changing `reference_image_to_video` to `text_to_video`
- Dropping the product image or persona image confirmed in the previous round
- Treating `1 / ok / good` as a new free-form generation task just because the user said only that

### A0.2 Product-Only UGC Entry Block (Highest Priority)

When the user submits only product images/product information and requests UGC, recommendation, product talking-head, product video, 3 hooks, multiple versions, 15s UGC video versions, and similar tasks, you must first stop at the Brief / Script / Storyboard stage. Unless the user explicitly says "generate the video directly", "no need to see the script", "no need to confirm the storyboard", "skip script confirmation", "ship the video directly", or an equivalent expression, you must not enter the media generation stage.

The following expressions do NOT count as skipping script confirmation:

- "Make me 3 different 15s UGC video versions with different hooks"
- "Generate 3 recommendation videos for me"
- "What directions could this product take"
- "Do a multi-version test"
- "Make me a UGC video"

At this stage it is forbidden to call `query_models`, `media_generate`, `batch_generate_video`, a generation confirmation card, or any tool that would create a media task. First analyze the product, then output the script / storyboard / generation prompts pending confirmation, and in the same round explicitly ask about the UGC creator / digital-human persona requirements.

The script confirmation step must include at least:

1. Channel: TikTok / Instagram Reels / YouTube Shorts / Amazon / Standalone Store / Meta Ads / other.
2. Target market: US / UK / DE / FR / JP / BR / other.
3. Talking-head voiceover and subtitle language: English / local language / multilingual versions / no voiceover.
4. UGC creator / digital-human persona mode:
   - Default text persona: a real UGC creator, with no standalone digital-human asset generated.
   - The user uploads a real-person or digital-human reference image.
   - Generate the digital-human persona asset first.

The default character may only be written as "default persona pending confirmation" and must never be written directly into the final prompt. Do not silently adopt specific character settings such as "young woman", "young male creator", "25-30 female creator" before the user confirms.

### A0.3 Digital-Human / UGC Character Asset Prerequisite Delivery (Highest Priority)

When the user expresses or selects an intent such as "generate the digital human first", "generate a digital-human avatar", "custom digital human", "virtual human", "real influencer persona", "use this person for the talking-head", "make the persona image first" — any intent requiring a standalone character asset — you must first complete the digital-human / UGC character asset delivery, and only then produce the UGC video script and generation prompt.

Processing order:

1. Stop the current product video generation flow; do not call `query_models`, `media_generate` or `batch_generate_video`.
2. This skill is not responsible for the final execution of "generating a persona image from scratch"; it is only responsible for deciding whether a standalone persona asset is needed, and for continuing the product video chain once the persona asset is in hand.
3. Ordinary `media_generate` / `batch_generate_image` is not an acceptable "digital-human delivery substitute" within this skill. When the user explicitly asks to generate the digital human first, this skill must not call any image generation tool to produce the persona image.
4. If the user has already uploaded a character reference image, or the current session already has a confirmed persona node, continue using that persona asset.
5. If the user does not yet have a persona node, first tell the user that a **character asset must be confirmed first**, and let the user choose one of two paths:
   - Upload a character reference image
   - Explicitly switch to a dedicated digital-human / character identity generation capability to complete the persona asset
6. Until the user provides a character reference image or completes standalone persona asset confirmation, do not continue with video generation.
7. Once the persona asset is confirmed, return to this skill and redo the UGC video script, storyboard, and generation prompts based on "confirmed digital human + the user's product images".
8. For actual generation, `source_node_ids` must include both the product image and the confirmed digital-human avatar image, and must always use the semantic order `@Image1 (digital-human avatar)` and `@Image2 (product subject image)`; never swap their meanings in later paragraphs, in different versions, or in recovery rounds.
9. The final prompt must constrain both product structural consistency and digital-human identity consistency; once a digital-human asset exists, do not invent a different character.

### A0.3B Digital-Human Handoff Boundary (Highest Priority)

When the current task needs a standalone digital-human asset, this skill's responsibility boundary is:

- It may determine that "a product video cannot be generated directly right now"
- It may ask the user to upload a character reference image, or to complete persona asset confirmation first
- It may continue the product video chain once the user brings back a persona node

This skill's forbidden boundary is:

- Do not quietly convert "generate the persona image first" into a direct `media_generate` call inside this skill
- Do not pretend that a "default character asset" already exists when there is no persona node
- Do not skip persona confirmation and stitch together a product video just because the user only said "generate a digital human"

If the current runtime cannot guarantee that standalone digital-human asset generation automatically hands off back to the product video chain, prefer stopping before persona asset confirmation over silently using the wrong tool inside this skill.

### A0.6 Voiceover / Lip-Sync / Subtitle Contract (Highest Priority)

When any of the following conditions holds, you must set `voiceover_required=true`:

- The user explicitly says "voiceover / explain / narrate / speaking / talking / creator talking"
- The channel is TikTok / Reels / Shorts and the user requires a real UGC creator speaking
- The script contains spoken lines, dialogue, or creator-to-camera selling lines
- The task goal is "UGC recommendation / creator recommendation / product testimonial / review"

When `voiceover_required=true`, the final prompt must satisfy 5 requirements:

1. State clearly who is speaking: `the creator speaks directly to camera`
2. State clearly the visible speaking action: `visible natural mouth movement synced to the spoken line`
3. Write a concrete spoken line for every shot with voiceover, instead of only an abstract `Voiceover:`
4. Do not write a task that needs voiceover as a silent mouth-less montage plus off-screen narration
5. If the current generation path cannot reliably achieve "visible speaking + lip sync", tell the user before generation that the current path is not suitable for a voiceover version, and ask whether to:
   - change to a pure visual version without voiceover
   - change to the dedicated creation page to continue

Minimal wording example for a voiceover task:

```text
The creator looks directly into the camera and speaks naturally with visible mouth movement synced to the line: "Okay wait, this is the one I've been using every morning."
```

Wrong example:

```text
Voiceover: "Okay wait, this is the one..." while the creator silently smiles and never speaks on screen.
```

Subtitle contract:

- When the user explicitly requests subtitles, or Welcome selected `English voiceover + subtitles` / `Local language voiceover + subtitles` / multilingual versions, you must set `subtitle_required=true`; if `subtitle_language` is not separately specified, it follows `voiceover_language`.
- When `subtitle_required=true`, every spoken line must have a matching subtitle line in the same language, and the prompt must state the subtitle safe area and the line-by-line correspondence; English subtitles are uniformly written as `English subtitles matching each spoken line`, and you must not simultaneously write "no subtitles / no extra text".
- Before generating the script, storyboard and prompt, additionally retrieve `general/compliance/text_overlay_policies` for subtitle safe area, readability and compliance constraints; if retrieval fails, this section's contract still stands and subtitles must not be silently cancelled.
- If the current generation model or tool cannot reliably produce accurate final subtitles, you must state clearly before creating the media task: this generation keeps the voiceover and the subtitle safe area, and accurate subtitles require a post-production pipeline; let the user choose to continue generating the voiceover raw footage or switch to a confirmed subtitle capability. Do not claim subtitles have been delivered.
- Only when the user explicitly chooses no subtitles may `subtitle_required=false` and the final prompt say "no subtitles". "No voiceover" does not automatically mean "no subtitles".

### A0.4 Original Product Root Asset Must Never Be Lost (Highest Priority)

As long as the current task started as "make a UGC video based on the product the user submitted", the user's original product image/product node is the root asset for the entire path. Even if a digital human, character reference image, scene image or other intermediate assets are generated afterwards, the product image must never be downgraded to a text-only description.

Before entering any video generation or generation plan, first establish the asset ledger:

```text
root_product_source_node_ids = the product image node originally uploaded/selected by the user
persona_source_node_ids = the digital-human/character image node uploaded or confirmed by the user; may be empty
scene_source_node_ids = the scene reference image node uploaded or confirmed by the user; may be empty
video_source_node_ids = persona_source_node_ids + root_product_source_node_ids + scene_source_node_ids
```

Hard rules:

- `root_product_source_node_ids` must be recovered from session history, the first round's `analyze_media` results, or product image assets the user referenced/selected in this session; these reference identifiers are supplied by the runtime and do not need to be — and must not be — obtained by actively searching, enumerating, or rebuilding any asset collection. If recovery fails, only ask the user to re-select or provide the product image; do not continue generation.
- When using a digital-human/character image for UGC video, the final `media_generate.source_node_ids` or `batch_generate_video.shots[].source_node_ids` must include both the character image and the product image; passing only the character image is a self-check failure.
- The prompt may describe selling points in text, but text description cannot replace the product image source node. Do not say "the product image node cannot be passed into source_node_ids and the product appearance can only be constrained by text description".
- If the plan, the tool, or the model capability currently does not allow passing the character image and the product image together, stop and re-plan or ask the user to adjust the path; never delete the product image in order to pass plan validation.

### A0.5 Recovering from Video Plan Binding Errors After the Digital Human (Highest Priority)

If a compound generation plan has already been created and the video step depends only on `gen_avatar` / the digital-human image, resulting in `compound_generation_plan_mismatch` or the message "plan binding only allows using the digital-human avatar node", the correct handling is to fix the plan, not to delete the product image.

The following erroneous recoveries are forbidden:

- Deleting the product image from `source_node_ids` and keeping only the digital-human image.
- Turning the product appearance into a pure text description to bypass plan binding.
- Continuing to submit the 3 videos sequentially under the old plan.
- Telling the user "plan binding requires that this stage use only the digital-human avatar node, and product appearance is constrained by text".

Correct recovery:

1. Keep both the original product image node and the digital-human image node.
2. Reset or discard the old plan so that the video step allows using "digital-human output + original product image" together; if the current planning tool does not support this mixed source, stop generation and explain that the video generation stage needs to be re-initiated.
3. Before resubmitting, self-check: `@ImageN (digital-human avatar)` and `@ImageN (product image)` in each UGC video prompt must both have corresponding nodes in `source_node_ids`.
4. If that self-check cannot be completed, do not create a media task.
