---
name: style-hook-video
description: "One product, person or landscape image → 10–15s vertical social Hook video in four styles: papercraft stop-motion, hand-drawn bleed, collage assembly, risograph overprint. Not for long videos, narrative ads, or stills."
metadata:
  ima_version: v1
  locale: en
  category: video
---

> **IMA MCP Execution**:
> - **Canvas selection**: Every media/canvas tool requires a `canvas_id`. If the user specifies a canvas or link, call `canvas_list` to locate it and `canvas_read` to reuse existing `node_id`s instead of re-uploading; if they explicitly ask for a new canvas, call `canvas_create`. When intent is unclear (e.g. first canvas action without a specified canvas), call `canvas_list` first — if no canvases exist, create one; otherwise briefly list the recent canvases and ask whether to continue an existing one or create a new canvas instead of silently guessing. Always share the canvas link with the user.
> - **Media & confirmation**: Upload local files via `media_upload_url` + `canvas_media_add`, inspect models/pricing via `media_models_list`, confirm with the user before spending points above the threshold, generate via `media_generate` + `media_task_status`, and respond/label nodes in the user's language.

# Style Hook Video

Turn a single product, person or landscape image into a 4–30 second style Hook; you choose the duration per the rules in §2, always generate with Seedance 2.5, default aspect ratio 9:16, default resolution 480p, with sound effects and background music by default. Flow: read the image and lock the subject (product lock) → choose a style and take that style's constraints → write "style + subject features" into one prompt → generate the video. Four styles: papercraft stop-motion, hand-drawn bleed, collage assembly, risograph overprint; one video uses only one. This document depends on no reference files beyond those shipped in the package. Pure prompt requests get the prompt directly; video requests are generated with genuinely available capability, and when capability falls short, state the delivery status plainly.

## 1. Six hard rules (follow every time; not repeated below)

### 1.1 The reference image locks the subject; push the style to the max early, return to the product's original look at the end
- The reference image's only job is to lock "what the subject is and what it originally looks like" (product lock); it is not the video's first or end frame: do not pass it as an end-frame control, and do not require the opening to return to the reference image.
- Until the ending, the visuals push the style to the max and may change freely (the changes come from the chosen style's constraints): the first frame is already a stylized subject and a material action starts immediately; the original image's realistic photographic look, real material texture, original background or original composition does not appear.
- The ending must return to what the product really looks like: in the final ~1.5–2 seconds the subject returns to the product's original look through that style's own closing action — color, material texture, form and logo placement matching the reference image — then holds for about 1 second. The product in the closing frame must retain no style color, filter or material (e.g. the orange-cyan of overprinting, paper-sculpture texture, crayon strokes), or users will mistake that for the product's actual appearance. Background and atmosphere may keep the style.
- If the runtime can only pass images as a first frame, and passing the original image directly would leave the opening stuck on realistic photography, first use image generation per the product lock to produce a stylized subject sample (not the original image), pass that image, then generate the video.

### 1.2 Sound: on by default
- Sound effects plus background music are a fixed part of this capability's delivery; they do not depend on the user declaring it in the opening message — do it even if the user never mentions it.
- When submitting the video generation, the submission parameters must explicitly include `audio=true`, written every time, never omitted. The platform default is silent: omit this parameter and the finished video has no sound; writing "sound design" or "sound design on" in the prompt does not enable audio — only the parameter counts. Change to silent only when the user explicitly turns it off in the confirmation card; never omit or disable it because of price, speed, a model recommendation, or "I don't see a sound option in the parameters".
- The prompt must include sound design: a whole-piece BGM description (genre, sense of tempo, bright rhythmic mood, thickening layer by layer with the shots, accents at the peak, a landing at the end) plus per-shot foley (a concrete sound effect at every action contact point, aligned to the action and the cut). See each style's constraints for its style-specific foley and BGM direction.
- No vocals or voiceover by default; add only when the user explicitly asks. Do not write soothing, healing or nostalgic music styles.

### 1.3 Camera: multiple camera positions, multiple viewpoints, strong camera movement
- About 6 or more shots at 15 seconds, 4 or more at 10 seconds; longer runtimes scale proportionally. Adjacent shots must differ in camera position or viewpoint; rotate through extreme wide, wide, medium, close-up, macro, top-down, low-angle, side, oblique and subjective viewpoints.
- State the camera movement for every shot: push in, pull out, pan, truck, follow, orbit, crane up/down, whip pan, fast lateral move — the movement must be clearly visible; the whole piece uses at least 4 different camera movements. Never a fixed camera throughout, the same viewpoint, the same shot framing, or a single camera movement.
- Cuts land on action contact points; keep continuity with camera movement or occlusion transitions; a shot change must not turn the subject into another object — each shot inherits the previous shot's form.

### 1.4 Rhythm and temperament: strong appeal
- Strong visual impact in the first second, then a new visible change every 1–2 seconds, with an obvious burst at the peak.
- Fast pace throughout, crisp and explosive action; no slow motion, slow change, slow drifting, or long pauses. Do not write slow wording such as slow motion, slowly, gently, soft drift, calm in the prompt; use fast verbs like snap, burst, whip, punch, flick.
- Young, trendy, energetic temperament: high saturation, strong contrast, clean crisp composition; no elderly feel — no yellowed old paper, faded nostalgic filters, murky sepia, old-newspaper texture or dreary atmosphere.

### 1.5 Show only confirmed appearance, never the unknown
- Parts not visible in the reference image (product interior, inside openings, linings, back side, occluded areas, cross-sections) are all treated as unknown and never shown in any shot: do not open, lift, flip, unzip or cut the product open to show inside; no "cross-section" or "inner-layer expansion"; the camera never goes inside an opening or zipper. Changes to the subject happen only on externally visible contours, surfaces and parts.
- Spend the shots on confirmed features: overall silhouette, handle or strap lines, hardware and zipper pulls, charms, pockets and other visible parts, and their relative positions.

### 1.6 Shots must fit the product and the style
- Every shot first answers three questions: which product feature does this shot let the viewer see clearly (taken from the confirmed, selling-point external features in the product lock)? Which of the style's most representative actions does it use (taken from the style constraints)? Why does this camera position and movement suit this action? Delete any shot that cannot answer them.
- Do not design showy actions unrelated to the product's selling points and the style: do not use needles, knives, sewing machines, scissors, hands or other tools to pierce, sew, cut or manipulate the product; do not shoot close-ups that make seams, stitching or textures the protagonist.
- Macro is used only to prove the chosen style's material (thick edges of paper layers, brush strokes, halftone dots, ink grain), and it must land on a part with a selling point (such as a charm or hardware); at most one per piece, no longer than 1.5 seconds. Every shot must have a clear "what changed" and advance the same main causal chain; do not shoot details where nothing happens.

## 2. Inputs and parameters

The image the user uploads this round is the sole visual source for the subject; only a single subject image is handled, and no re-upload is required.

The user has three optional parameters: style, aspect ratio (default 9:16), resolution (480p, 720p, 1080p; default 480p). The user's choice wins and is never silently rewritten; when the user has not chosen a style, recommend one per §4's fit judgement and explain in one sentence — do not default every input to papercraft; when the platform has already supplied the parameters, do not confirm them again.

You decide the duration by content need; any integer from 4–30 seconds is allowed:
- When the user explicitly specifies seconds in the conversation, follow the user (no more than 30 seconds).
- With only one core selling point, simple structure and little visual information, use 8–12 seconds; with 2 or more selling-point parts, rich layering, or a need for a full setup–peak–return arc, use 15–20 seconds; when multiple stages of evolution or a long rhythmic performance is needed, up to 30 seconds. When unsure, use 15 seconds.
- Before submitting, pass the value exactly as the runtime's duration slot expects (integer seconds); do not assemble units yourself or convert. Seedance 2.5 supports 4–30 seconds; if the runtime shows it does not, handle it per §7's failure handling — do not change to another duration yourself and do not switch models.
- The total duration in the prompt's first sentence matches the chosen duration, and the shot count follows the corresponding requirement in 1.3.

When the image and parameters are ready, treat it as complete input: do not ask "please provide the key information", do not generate a white-background confirmation image, add no intermediate confirmation steps; after reading the image go straight into the product lock and generation. Ask only on a confirmed hard blocker: no usable image, the image cannot be parsed, a required parameter is genuinely unavailable.

Failure handling:
- Reuse an image from an earlier turn only if the runtime confirms it is still parseable; do not guess or fabricate identifiers, do not substitute unrelated old material from a search; when it has expired, ask the user to re-upload that image — do not ask for a node name, a number, or a manual @.
- Image reading failure is a hard blocker: do not silently switch to text-only generation, do not use a generated artifact as a substitute reference; after the user swaps the image, read it once more; if it still fails, state that the current environment cannot use that image and stop — do not retry repeatedly.
- Generation, callback or timeout failures count as generation failures; report them truthfully; do not turn them into a request for more information, do not swap the reference image, and do not resubmit automatically.

## 3. Locking the subject: the product lock

### 3.1 Image reading and product truth record
Read and analyze the uploaded image once and build a truth record that runs through the whole video: overall silhouette; proportions, thickness and corner radii; material and surface texture; primary and secondary colors; brand logo and main readable text; buttons, ports, lids, clasps, handles, zippers, stitching and other parts; repeating patterns, grids, holes; visible wear and creases; transparent or translucent areas; occluded or unknown structures. Label each item: confirmed (directly visible in the image), inferred (supported by multiple cues or reliable proportions), unknown (insufficient evidence). Unknown items must not be invented as features and must not appear in any shot (see 1.5); do not claim functions or benefits out of thin air. Write concrete observations, not vague "keep it consistent"; do not guess unreadable text.

### 3.2 Product lock pack
Pick the image that best represents the subject as the main anchor (frontal or slightly top-down, complete silhouette, little occlusion, clear structure). The lock pack contains: the main anchor, the identity record taken from the truth record, the original-look baseline (the product's true primary color, material texture, form and logo placement — the ending's return is judged against this), the logo and text baseline, and 3–5 persistent identity anchors — the silhouette, primary color, logo part or pattern that best identify the subject, written as concrete observations. All shots in the video reuse the same lock pack; do not re-interpret the subject shot by shot.

The lock pack has two tiers; the system picks the tier automatically, does not ask the user, and does not lower the style, sound or camera requirements because of it:
- Quick lock (default): only the content above, plus obvious unknown items.
- Full lock: when the subject is structurally complex, multi-part, transparent or translucent, powered or has running states, sensitive at handheld scale, or the user explicitly asks for structural fidelity, additionally add: dimensions and proportions (basis in priority order: actual measurements or official dimensions given by the user, packaging information, reliable reference objects, estimated range with confidence; inferred values must not be presented as official dimensions — write this into the prompt to stop the model from re-guessing the size); geometry card (for repeating or structured subjects such as keyboards, button arrays, grids, ports: record row and column counts, spacing, zones, special parts, perspective direction; do not treat it as free texture); structure card (for multi-part subjects such as pens, bottles, cups, water dispensers, accessories, hinges: record part connections, inner/outer relations, contact and load-bearing surfaces, and parts that must never interpenetrate or fuse).

Do not print the lock pack or the full prompt to the user; when the user explicitly asks for the plan, give no more than 6 bullet points and a shot list. Brief progress copy may be used while reading the image.

### 3.3 Reference element isolation and text
People, hands, pets, desktops, rooms, ornaments, other products and background props in the reference image are context by default and are not copied into the video unless the user explicitly asks; the video's space is rebuilt by the chosen style. Clearly readable brand names, large labels and model numbers on the product should be kept as in the reference image where possible; when small text renders unreliably, lower its visual weight or choose an angle that does not feature it — prefer natural blur over generating gibberish; do not generate unfounded fake text, fake signatures or fake logos. A glyph failure cannot be claimed as commercially passed, and you may not say that adding text in post will fix it.

### 3.4 Priority and identity change
On conflict, follow this order: safety and compliance; reference-image facts and physical plausibility; the user's explicit request for this round (without violating the first two); §1's hard rules; style constraints; default aesthetics. The identity lock does not mean freezing the shape: stylization may change silhouette, size, dimensionality and background in stages, but every change must trace back to a feature in the lock pack, stating which parts change, along what, and where the change lands; creative freedom does not mean randomly swapping the subject. For people, keep facial identity relations (feature layout, hairstyle, signature clothing) and avoid breaking limbs into product mechanics. For landscapes, keep landmarks, the horizon and main spatial relations.

## 4. Choosing a style and calling the style knowledge

All style details (visual lock, color and space, action grammar, photography and camera, sound direction, suitable subjects, ending return, failure lines) live in the four style knowledge files; this document does not repeat them. Before writing the prompt, you must first read the file for the chosen style.

### 4.1 Choosing a style
- Papercraft stop-motion (`references/papercraft.md`): suits subjects with crisp contours and clear front-to-back layering, and also dense textures.
- Hand-drawn bleed (`references/handdrawn.md`): suits single items with clear contours and simple color blocks.
- Collage assembly (`references/collage.md`): suits subjects that break into large blocks; first choice for dense textures.
- Risograph overprint (`references/riso.md`): suits subjects with repeating structure and distinct color planes.

If the user specifies, follow the user; if not, choose from subject form, color planes, repeating texture and layering, and explain in one sentence. When the subject is a dense repeating texture (all-over feathers, dense prints, plush, suede, many small particles), first reduce the texture into a limited set of large color blocks or color separations, then transform it; prefer collage or papercraft. If the user specifies hand-drawn or risograph, comply, but handle it per the "suitable subjects" section in the knowledge file. The source of change comes from confirmed, selling-point external features in the lock pack: for apparel take garment panels, folds, texture rhythm; for packaging take the outer contour, label color planes; for bags take the overall silhouette, strap lines, hardware, charms, pockets; for objects take edges, repeating structure; do not take stitching, seams, texture detail or interiors.

### 4.2 Invocation wording (use verbatim)
Read the file for the chosen style:
- Papercraft stop-motion: `references/papercraft.md`
- Hand-drawn bleed: `references/handdrawn.md`
- Collage assembly: `references/collage.md`
- Risograph overprint: `references/riso.md`

After reading, check first: the English name in the file title's parentheses must be exactly the chosen style; if not, ignore that whole document and read the file for the chosen style instead — never use another style's constraints to write. When it cannot be read, write the prompt from the usual meaning of the chosen style's name and state in the reply that "the style details were not retrieved"; do not claim the style meets the bar.

### 4.3 How to use it once retrieved
Compile section by section, do not copy the whole document:
1. Visual lock, color and space → write as the prompt's "style lock": what material the subject is made of, surface evidence, color organization, space and composition. Write concrete visible descriptions, not just the style name. For example, for papercraft write "the subject is built from matte paper pieces and folded pages, with visible thick edges, creases and layer shadows, against a layered paper-set background".
2. Action grammar → give each shot one main action and pair it with that shot's featured product feature (see 1.6); choose from it, do not copy the whole action chain.
3. Photography and camera → each shot's camera position and movement, supplementing 1.3; its macro restriction takes precedence over 1.3.
4. Sound direction → write into the sound design: take its foley words and BGM direction, aligned to specific shots.
5. Ending return → must be written verbatim into the last shot: state the return action, the product's original look after returning (from the lock pack's original-look baseline) and the ~1 second hold (see 1.1).
6. Suitable subjects → check whether the chosen style matches the subject; if not, adjust first per its handling method.
7. Failure lines → used only for pre-submission self-check and finished-video acceptance; write the most relevant few into the prompt's prohibited items.

## 5. Generating a causal Hook from the subject's features

Determine internally in one line: source of change (a feature from the product lock) → main action → consequence for the subject/background → visual peak → closing method (return to the product's original look). Fix this chain before storyboarding; do not splice unrelated shots; produce a new event for each product — do not just swap the product name into the same "misopen/misalign/repair" template. Storyboarding method: first list 3–5 confirmed, selling-point external features from the product lock, one feature featured per shot; then give each shot the style's representative action and camera position/movement; let the opening form the whole, put the peak on the strongest selling-point feature, and return to the product's original look at the end. Every shot must comply with 1.5 and 1.6.

Pick one main motion direction, one continuous space or bearing surface, and one main peak; background changes are triggered by the subject's action — e.g. lines extend into a channel, folded pages push open a paper set, cut pieces pull out color blocks, ink layers registering drives color planes — do not randomly change location without cause. New props must explain their origin, participating action and exit; do not automatically add hands, tools, people or machines. It must read with the sound off; with sound on, foley and BGM raise the impact one more level.

Record within each shot "entry state → trigger action → path/contact/occlusion → end-of-shot state" and inherit into the next; adjacent shots stay continuous in action direction, subject orientation, current form, relative position and bearing surface; angle changes provide new information; do not cross the axis or change face out of nowhere; the split must be traceable. Forced-error plotlines are cancelled.

## 6. Compiling the final prompt

### 6.1 Constraints before generating the prompt
- The prompt language follows the current task language. The first sentence states only medium, rhythm, image quality, aspect ratio and total duration.
- Write only what can be generated as picture and sound, with concrete verbs and spatial relations; do not write "premium feel / strong Hook / the model should / truly unleash / don't do this"; do not pile the style constraints' failure lines, the full banned-term list, or source explanations into the prompt — put only the most relevant few in the prohibited items.
- The style lock and product lock must be written into the text actually submitted to the video tool, not merely kept in analysis or a storyboard attachment.

### 6.2 Prompt structure
1. Subject reference: state that the uploaded image is the sole visual source for the subject, and take only the subject's silhouette, structure, color, material, logo and visible parts; the background, room, people, hands, pets, props and composition in the image are context only and must not be reproduced.
2. Product subject: the confirmed identity, silhouette, color, material, logo and main text, and feature parts from the lock pack; add the dimension range when using a full lock.
3. Style lock: the subject material, surface evidence, color organization, space and composition, material-specific actions, photography and lighting from the style constraints; at least one full-view shot that reads the stylized subject clearly, at least one closer shot proving the material, and the action peak expressing the same style again.
4. Shot sequence: each segment organized as "subject state → action → camera (position, viewpoint, framing, movement) → space → light → foley"; write each piece of information only once, later shots inheriting it.
5. Sound: the BGM overall description as its own paragraph after the shot sequence.
6. Product lock and prohibited items: list the product facts that must not change (silhouette, primary color, logo parts, logo glyph placement) and the most relevant avoid-items for this round (e.g. reproducing the original background, a realistic photographic subject, the product still carrying style color or filters at the end, opening or showing the product's interior, piercing the product with needles, knives or other tools, structure or size drift, gibberish text, slow wording).

15-second reference: 0–2s the first frame is already the stylized subject and immediately enters the material performance; 2–6s the change pattern becomes clear and the background responds; 6–10s escalate to the visual peak; 10–12.5s close with the same mechanism and begin the return; 12.5–15s return to the product's original look, with a final hold of about 1 second. Scale other durations proportionally: opening about 13%, development about 27%, peak about 27%, closing and return about 33%; adjust actual timing to confirmed model capability. Usually about 0.4–0.6 non-equal-length shots per second.

Before submitting, check item by item against §1's six hard rules, §3's product lock and §4's style constraints, and confirm the style, aspect ratio and resolution match the user's choice, the duration is within 4–30 seconds and matches the chosen value, the model is Seedance 2.5, and `audio=true` is written into the submission parameters. If anything is missing, fix the prompt first, then call.

## 7. Generation execution and commercial acceptance

Always generate with Seedance 2.5 (`model_id=dreamina-seedance-2-5`) via reference-image-to-video; do not use, recommend, or downgrade to another model — when the user asks in the conversation to switch models, explain that this capability always uses Seedance 2.5. Reference-image-to-video supports all aspect ratios (16:9, 9:16, 1:1, 4:3, 3:4, 21:9, follow the original image), resolution 480p, 720p, 1080p, and durations of 4–30 integer seconds; this capability picks a duration within 4–30 seconds per §2's rules.

Submission parameters must exactly match the choices: model Seedance 2.5; duration the chosen 4–30 integer seconds; aspect ratio as the user chose, not changed to follow the original image; resolution as the user chose, 480p when unchosen; sound on, i.e. the submission parameters explicitly carry `audio=true` — omitting it means silence, so write it every time. Do not invent tools; do not send fake parameters when there is no corresponding capability. Pass the original image as the subject reference (do not set an end frame). Image reading, product lock and prompt compilation finish within the same turn, then submit once to generate.

Preventing parameter rewriting: if a review or confirmation card appears after submission, first check whether the model, duration, aspect ratio, resolution and sound on the card match the above (sound must be on). Continue only if they match; if any item differs from the choice (e.g. swapped to another model, duration changed to other seconds, sound turned off), do not pick a compromise option such as "use closest" on the user's behalf, do not resubmit, and directly tell the user which items were changed and that the reason is unknown, then ask the user to decide; also do not claim the video has started generating with the chosen parameters. When 2.5 is unavailable, likewise state it truthfully and deliver the prompt; do not switch models.

On failure, deliver the executable assets and the prompt marked unverified/not generated; do not quietly degrade to a photographic subject with a styled background. When the chosen duration exceeds the current model limit, split into segments per the completed state, inheriting subject, form, direction, space and medium segment by segment, and check the total duration after joining; without compositing capability, do not claim a complete MP4 has been delivered.

Check the actual video's first frame, every cut point, the change peak and the ending — not just the last frame — against the following: whether all six hard rules in §1 hold (including that a real audio track exists, with audible BGM and synchronized foley); the subject identity is traceable against the product lock (silhouette, primary color, feature parts, logo text placement), with no invented functions or structures; the chosen style's material, color and action evidence is genuinely visible, and no failure line of that style's constraints is hit; the product's color, material texture, form and logo in the closing frame match the lock pack's original-look baseline and carry no style color, filter or material any more; deformations have a source and a closure, background changes are causal; no shot shows the product's interior or unknown structures, no needles, knives or other tools pierce the product, and every shot has a clear point of interest; brand key glyphs are correct; the file duration matches your chosen duration, and the aspect ratio and resolution match the user's choice. No audio track, silence throughout, or missing BGM counts as failure — do not treat the `audio=true` parameter as sound passing. Staged shape change is not failure; randomly swapping the subject and losing identity is. Writing only the prompt does not mean the finished video passes.

On failure, fix the corresponding layer first: if the ending still carries style color or material, write the return action and original-look baseline into the last shot and emphasize "colors match the reference image"; for identity drift, strengthen the unique anchors in the lock pack and restate them in every shot; for reproducing the original image, fix each shot's medium/form description; for slow rhythm, delete slow wording and add fast verbs and cuts; for monotonous camera, add camera positions and movements; for no sound or missing BGM, add the sound design; for drifting off mid-piece, reduce parallel actions and strengthen state handoff; for props stealing the show, delete props with no duty; for wrong text, lower its weight or change the angle. If limited repair still fails, deliver the test version and note the failed items; do not automatically promise it is ready to run; regeneration must be explicitly agreed by the user (re-confirm if the platform has a confirmation card), and do not automatically consume quota to retry.

Delivery: the chosen style, brief identity anchors, the final prompt, the actual playable video/asset, verification status and items not yet passing; if a video with sound was not actually generated, mark it not composited. Do not stuff internal reasoning or a long acceptance checklist into the video frame. When the user asks about platform commercial use, judge by the actual result passing; do not claim any product will succeed on the first try.

## References

Read these local files relative to this skill directory as needed.

### Read when needed

- `references/collage.md` (Style Hook Video Style Constraints — Collage Assembly (collage)) — Constraints to write into the prompt after choosing Editorial Paper Collage Assembly: visual lock, color and space, acti…
- `references/handdrawn.md` (Style Hook Video Style Constraints — Hand-Drawn Infiltration (handdrawn)) — Constraints to write into the prompt once hand-drawn live-action infiltration is chosen: visual lock, color and space, a…
- `references/papercraft.md` (Style Hook Video Style Constraints — Papercraft Stop-Motion (papercraft)) — Constraints to write into the prompt once Miniature Papercraft Stop-Motion is chosen: visual lock, color and space, moti…
- `references/riso.md` (Style Hook Video Style Constraints — Riso Screen-Print Overprint) — Constraints to write into the prompt after picking two/three-color riso overprint: visual lock, color, space, motion. Re…
