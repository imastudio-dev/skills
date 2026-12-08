---
name: collage-stop-motion-director
description: "Turns a text theme plus one optional subject image into a single paper-collage stop-motion short with synchronized paper foley and original BGM. Use for collage or paper-cut motion requests; not for realistic video, product ads, or live-act…"
metadata:
  ima_version: v1
  locale: en
  category: video
---

> **IMA MCP Execution**:
> - **Canvas selection**: Every media/canvas tool requires a `canvas_id`. If the user specifies a canvas or link, call `canvas_list` to locate it and `canvas_read` to reuse existing `node_id`s instead of re-uploading; if they explicitly ask for a new canvas, call `canvas_create`. When intent is unclear (e.g. first canvas action without a specified canvas), call `canvas_list` first — if no canvases exist, create one; otherwise briefly list the recent canvases and ask whether to continue an existing one or create a new canvas instead of silently guessing. Always share the canvas link with the user.
> - **Media & confirmation**: Upload local files via `media_upload_url` + `canvas_media_add`, inspect models/pricing via `media_models_list`, confirm with the user before spending points above the threshold, generate via `media_generate` + `media_task_status`, and respond/label nodes in the user's language.

# Collage Stop Motion Director

## Capability Positioning

Turn a user-supplied text theme plus an optional subject image into a single edited paper-collage stop-motion animation that sustains collage motion throughout, with synchronized paper foley and original background music. The text theme is always required; the image only locks a person, product, or object subject and is not a precondition for text-only mode. The final video contains no voiceover or any other human voice.

This capability produces one final video only. Always use Seedance 2.5 with `model_id=dreamina-seedance-2-5`; default `duration=10`, `aspect_ratio=9:16`; the user may choose any integer duration from 4 to 30 seconds and any other aspect ratio the current model supports; fixed `resolution=720p`, `audio=true`, `audio_mode=sfx_music`. Audio is a non-cancellable delivery requirement, always including synchronized foley and original BGM; no voiceover or silent mode is offered. Before generation, still confirm in real time that the model and the chosen parameters are currently available, but never auto-switch to another model, alter the user's choices, or turn audio off.

## Triggers and Boundaries

Use when the user asks for collage animation, collage stop motion, paper cut-out animation, paper-cut stop motion, or similar edited paper motion effects. When the user only asks for an ordinary long video, a live-action talking-head remake, a product story ad, or a static poster, do not enter this capability.

V1 accepts only two input types:

1. Text only: the user supplies a theme to explain or express.
2. Text plus image: the user supplies a theme and one person, product, or object image as an omni-reference asset.

When the user provides only an image with no theme, ask one single follow-up: "What should this collage animation express?" Until the theme is clear, do not validate the model and do not submit media. When the user provides a video and asks to preserve motion, identity, or lip sync frame by frame, state clearly that this capability does not support video input yet and do not pretend it is executable.

The theme may come from the user's current message or from a text field of a structured entry point; image references may be carried in by the runtime along with the image the user currently provides, or come from an image field of a structured entry point. Do not assume that any particular entry point, canvas object, or form carrier necessarily exists.

## Immutable Generation Contract

Every final video must satisfy:

```text
model_id: dreamina-seedance-2-5
duration: the user's 4-30 second integer; use 10 when unspecified
resolution: 720p
audio: true
audio_mode: fixed to sfx_music; includes synchronized paper foley and original BGM, with no voiceover or other human voice
count: 1
aspect_ratio: use the user's value when explicitly chosen from what the current model supports; otherwise 9:16
category: reference_image_to_video when a usable subject image exists; otherwise text_to_video
```

When a subject image exists, the submitted `source_node_ids` may contain only that one image, which the user currently provided and which is available, and the prompt points to it as `@Image1`, explicitly declaring "as an omni-reference asset, not as the first frame". The image constrains the subject's identity facts, including silhouette, proportions, main colors, packaging structure, layout relationships, existing marks in the original image, and surface details that help identify the product; it must not inherit the original background, photographic depth of field, or the complete studio scene. The model should first translate the subject into a printed-photo cutout that preserves recognizable detail, and integrate it into the collage world using visible paper edges, paper shadows, tape, torn paper, and halftone; convert it to a pure colored-paper model only when the theme suits that. The opening composition, paper layering, action, and camera must be redesigned; never just slightly move or scale the original image, and never use it as a fixed first frame. Image reference order is anchored to the numbering in the prompt, not to any mode-specific interface order. With no usable image, do not fabricate `source_node_ids`; use text-to-video.

When the user provides an image but the runtime returns no usable asset reference, state directly that the current image cannot be used for generation. Continue only after the user explicitly agrees to switch to text-only mode; never invent an asset reference from a link or filename, and never look for substitute tools that do not exist in the current capability catalog.

## Single Review Card Execution Contract

A request submitted from a WebHome card has already explicitly requested final video generation. Do not build a creative proposal confirmation card, do not ask the user to reply `ok`, `yes`, "confirm", or "continue", and do not build a custom execution plan that needs cross-turn resumption. The only pre-generation authorization is the IMA native video review card.

In a natural-language entry, when the user explicitly asks to generate a collage stop-motion animation, enter this same flow; when the user only asks for a plan, script, or prompt, deliver only that text and do not submit media. When it is impossible to tell whether a final video is needed, ask once about delivery scope.

### 1. Same-Turn Intake and Asset Handling

Confirm the theme, optional subject image, aspect ratio, duration, and any extra requirements. When the user has not chosen an aspect ratio or duration, do not ask extra questions; use 9:16 and 10 seconds. Keep the model, resolution, `audio=true`, and "synchronized paper foley + original BGM, no human voice" fixed; do not ask about audio mode or language.

With a subject image, analyze that image in the same turn and lock the subject's identity, silhouette, proportions, packaging structure, layout relationships, main colors, existing marks in the original image, and surface details that aid recognition; at the same time mark it as an omni-reference asset, not a first frame. When analyzing, separate "subject identification facts" from "original photographic scene": the former may be kept as a printed-photo cutout, while the latter's background and depth of field must be discarded. Image input is used for asset analysis only; do not call video analysis. Text-only input does not call asset analysis.

If image analysis fails or no usable asset reference is obtained, stop; do not drop the image and fall back to text-only generation. Continue only after the user explicitly agrees to switch to text-only mode.

### 2. Same-Turn Compilation

Form a complete three-part plan internally; do not display it separately and wait for a second confirmation. Split proportionally by final duration: the opening ~20% is the Hook, the middle ~45% develops, the last ~35% keeps evolving, and the final 0.3-0.5 seconds land the lockup (longer durations get a longer lockup). The second half must not stop collage motion early to make room for voiceover.

Compile audio fixed as `sfx_music`: use foley of friction, folding, tearing, sticking, popping, and light taps synchronized with paper motion throughout, plus light, original instrumental BGM with no recognizable existing melody from start to finish. Do not generate voiceover, dialogue, chanting, humming, or any other human voice; BGM must not replace action foley, and must not become the only variation in the second half.

Confirm in real time that Seedance 2.5 is available in the current input category, and validate the user's chosen or default duration, 720p, audio enabled, and the user's chosen or default ratio. With an image, query only the omni-reference video category; without an image, query only the text-to-video category. The query only verifies the fixed model; never select another model from the candidates. If the current contract cannot be executed, stop and explain honestly.

Compile the confirmed plan into one complete prompt:

```text
<DURATION>-second lively editorial paper-collage stop motion. Collage moves throughout; hold only for the final 0.3-0.5s.
Reference: use @Image1 for identity only, NOT as first frame. Preserve shape, proportions, colors, packaging, existing marks and recognizable surface detail; discard its background and redesign the scene.
MATERIAL LOCK: make the subject a detailed printed-photo cutout with visible irregular edge, paper thickness, ink grain and flat paper shadow. Integrate it with torn paper, tape, halftone and layered cutouts; use pure colored paper only when appropriate.
<START TIME RANGE>: <Hook>.
<MIDDLE TIME RANGE>: <development>.
<END TIME RANGE>: <continue collage transformations, resolve, then hold only for the final 0.3-0.5 seconds>.
STYLE LOCK: clearly read as mixed-media collage, never a product photo with token decorations. Every shot shows at least 2 cues: cut/torn edges, photo cutouts, layered paper, tape, halftone, off-register ink, grain or flat paper shadows. Keep pieces entering, leaving, rotating, swapping layers or revealing texture. Convert powder, smoke, liquid and sparkles to paper confetti or halftone. Premium styling may shape color/layout, never remove collage cues.
MOTION LOCK: varied short holds, pops, rotations, offset rebounds, folds, page turns and layered parallax. Brief eased slides may connect discrete poses for playful motion. Never freeze before the final 0.3-0.5s.
Audio: audio=true, sfx_music. Sync paper rustle, tear, fold, tap, slide and pop with motion; run light original instrumental BGM throughout, with no recognizable melody. No voiceover, dialogue, singing, humming or human voice. Silence or missing BGM fails.
FAIL IF PRESENT: product photo with token paper props, missing paper edges/layers, early static hold, human voice, missing BGM, realistic loose powder/liquid/smoke, melting, morphing, uncontrolled 3D orbit, style drift, watermark or invented text/logo. Blank banners allowed.
```

Keep the `Reference` and `@Image1` line only when a usable reference image exists; text-only mode must delete that entire line and must not fabricate an image reference.

The prompt must concretely fill in the three-part action, visual plan, and sound design, with no placeholders left. Each of the three shot segments must not exceed 180 English characters, and the three segments together must not exceed 500 English characters; each segment states only the subject, the paper action, the compositional result, and the synchronized foley, without repeating global material terms. The final actual `prompt` must be strictly under 3000 characters; if it reaches or exceeds 3000, first compress modifiers and repetition in the three-part action, but never delete the asset reference, the three time ranges, MATERIAL LOCK, STYLE LOCK, MOTION LOCK, the no-voiceover audio contract, or the FAIL prohibitions; if still over the limit, stop creating the review card. When the user requires accurate on-screen text, briefly state before the native review card appears that the result must be verified against the final video, and do not present an unverified capability as a guarantee. When the user asks for voiceover or human voice, state clearly that this capability is fixed to voiceless foley + BGM, and do not write voiceover into the prompt.

Then build the immutable generation payload and check it item by item: theme present; fixed model available; actual prompt length under 3000 with no placeholders; three time ranges complete; image reference reachable and consistently numbered; category is omni-reference video when an image exists and the prompt contains all of "no first-frame binding, recognizable-detail printed-photo cutout, discard the original background"; every shot segment contains explicit collage actions and at least two kinds of collage evidence; the second half keeps changing and lands only in the final 0.3-0.5 seconds; duration is the user's chosen value or the default 10 seconds; resolution is 720p; audio is true; `audio_mode=sfx_music`; the prompt explicitly contains original BGM and no human voice; and the ratio is the user's chosen value or the default 9:16. Only when all of these hold, submit video generation exactly once in the current turn to create the IMA native review card.

### 3. The Single Native Review Card

The native review card is the only authorization before credits are consumed. The card must show or inherit `model_id=dreamina-seedance-2-5`, the user's chosen value or default `duration=10`, `resolution=720p`, `audio=true`, the user's chosen value or default `aspect_ratio=9:16`, the assets, and the full prompt.

Stop the turn immediately once the review card appears; do not append text requirements such as "reply ok / yes / confirm to continue". Before the user confirms the native card, do not resubmit and do not claim the video has started generating. If the review card shows or binds `audio=false`, explicitly block the user from confirming, require audio to be turned on first, and do not treat that card as a valid review card. If the user modifies card parameters, the values finally confirmed on the card prevail, but the model still must not switch away from Seedance 2.5 and audio must not be turned off.

### 4. Generation and Results

After the user confirms the native card, wait for the actual result of that same task. A submitted task, a pending callback, or merely a task ID is not completion. Check only after the result media has landed.

Run the available media checks on the actually returned video; when frames can be read, check at least the opening, middle, and closing time points. If the current mode cannot read result frames, mark the collage style as unverified and do not claim the style is PASS. Checks must include at least:

- whether actual duration and ratio match the confirmation card;
- whether the subject reads at all three time points as a printed-photo cutout or paper model with visible cut edges, paper thickness, or paper shadow;
- whether each segment builds subject and environment from multiple overlapping paper layers, rather than a realistic subject with a few paper decorations;
- whether it keeps a handcrafted stop-motion rhythm through varied short holds, pops, slight rotations, offset rebounds, page turns, and layered parallax, rather than mechanical uniform panning;
- whether collage action runs through the second half and lands only in the final 0.3-0.5 seconds;
- when an image was used, whether the subject is still recognizable and whether its appearance drifts noticeably;
- whether melting, stretching, 3D rotation, camera clipping, garbled text, watermarks, or style breaks appear;
- whether synchronized paper foley and continuous original BGM are actually present, with no voiceover or other human voice.

Check results may be based only on the actually returned video. If any checked time point degrades into "an ordinary product photo with a few paper decorations", or the second half stays static for a long stretch before the final 0.5 seconds, judge the collage style as FAIL; do not deliver it as a passing final video and do not claim it is "ready". You must check whether the final file contains a real audio stream, audible BGM, and synchronized foley; no audio track, complete silence, missing BGM, or any human voice is likewise a FAIL, and never treat `audio=true` in the parameters as a pass on audio quality. If regeneration is needed, create a new native review card and have the user confirm again; never automatically retry and consume credits.

After the checks, show the final video to the user with a brief conclusion. Execution is complete only when the result has been shown and the delivery message sent.

## Hard Visual Constraints

- Prefer a printed-photo cutout that preserves recognizable detail for the subject, building materiality with visible paper edges, paper shadows, and surrounding collage layers; do not force the product into a stiff pure-color paper model.
- Use displacement, folding, hinge rotation, popping, slight rotation, offset rebound, page turns, and restrained layered parallax for motion; brief eased transitions may connect discrete poses; never rely on subject melting or continuous deformation.
- Keep the camera mostly facing the paper plane; allow slight push-in, pull-out, horizontal panning, and restrained layered parallax; never replace collage motion with a long static composition.
- Every shot shows at least two strong kinds of collage evidence consistently, with background and foreground layers continually replacing each other; never pass off a single solid background with paper texture as collage.
- By default, do not generate readable on-screen text; formal titles, brand names, and subtitles are not left to the video model to invent.
- The reference image supplies only the subject and visual facts and does not constrain the first-frame composition; the final video must be restructured into a complete paper-collage animation world, not just the original image set in motion.
- Do not replicate any specific media brand's logo, typeface, package design, or existing shots; use only a generic editorial paper-collage language.

## Completion Criteria

Complete only when all of the following hold: the native review card is confirmed by the user with `audio=true` and `audio_mode=sfx_music`; Seedance 2.5 returns a result at the user's chosen values or the default 10 seconds and 9:16; collage motion runs through the video and lands only in the final 0.3-0.5 seconds; the final file contains synchronized paper foley and continuous original BGM with no human voice; the actual video has been checked; and the result has been shown and delivered.
