---
title: "UGC Scene Product Images — Examples and Post-Generation Handling"
summary: "Reference worked examples, disabled auto-regeneration, async status contract, duration guidance, outputs and post-generation handoff card."
---

# UGC Scene Product Images — Examples and Post-Generation Handling

## 19. Example of the Preferred Reference-Grounded Logic

A strong result should come from this logic:

**Reference images tell the model what the product truly is.**

**The Skill tells the model how a believable UGC photo should obey light, gravity, material, camera and real-world context.**

**The user’s current request tells the model what should change in this generation.**

**The scene plan tells the model what this particular frame is trying to show.**

Do not collapse these layers into a short generic text-to-image sentence.

---

## 20. Automatic Post-Generation Regeneration Is Disabled

Temporary product decision:

- Run only the lightweight per-image review defined in Section 22; that review reports recommendation and support-contact status but never authorizes a retry by itself.
- Do not run an automatic “AI-feel QA → retry” loop after generation.
- Do not automatically replace a generated frame because the Skill predicts it may be imperfect.
- Deliver the generated six-image set directly after generation.
- Only regenerate or revise when the user explicitly requests a correction or retry.

Pre-generation reasoning constraints remain active. Product lock, camera, support, gravity, lighting and physical rules should be encoded into the prompt before generation.

### Async generation status contract

After a generation request has been accepted, keep the user-facing task in an explicit processing/waiting state until all six image artifacts, the callback chain and the result card are terminal. While any batch item or callback is pending, say that generation is still in progress and do not use wording equivalent to completed, terminated, stopped or failed. Do not ask the user to resubmit merely because an intermediate status or the visible stream has ended.

Only after all expected artifacts are present may the task be described as complete and the post-generation selection invitation be shown. If a runtime or frontend status says terminated while an async task or callback is still pending, preserve the pending interpretation in the assistant message and report the state mismatch as a platform/runtime issue; this Skill must not invent a successful result or silently start a duplicate run.

### Approximate duration guidance

When the Runtime or frontend exposes an in-progress spinner/status message, include an approximate wait range:
- Fast mode image generation: `Usually about 1–3 minutes`.
- Precision mode image generation: `Usually about 3–8 minutes`.
- Delayed callback: `Downstream processing is still in progress and may take longer; please do not resubmit`.

These are ranges, not guarantees or countdowns. If the Runtime provides `estimated_duration_seconds` or a phase-specific estimate, prefer it and render it as an approximate range. Keep the range visible through `running` and `waiting_callback`, and remove it only after all expected artifacts and callbacks are terminal. If no estimate is exposed, use the static mode range; do not fabricate dynamic progress.

This section overrides any older version that required automatic post-generation QA or automatic per-image retry.

---

## 21. Output

Deliver:

Group A — 3 images
1. Main display
2. Use / interaction / scale
3. Material / structure detail

Group B — 3 images
1. Lifestyle scene
2. Different camera angle / interaction
3. Detail or contextual close-up

Total: 6 independent images.

Do not merge them into one collage unless the user explicitly asks for a contact sheet.

## 22. Post-generation Video Continuation Card

After all six images have successfully landed, run a lightweight internal review of all six expected images, one by one. For each image, record `support_contact=pass|fail|uncertain` from visible evidence: the load-bearing contact zone, shared support plane when applicable, attached contact shadow, material compression when relevant, and absence of an unexplained air gap. Also review product identity, composition, stable geometry and video-friendly subject framing.

If any expected image was not inspected, the set must not be described as fully compliant. An image marked `fail` or `uncertain` must not be used as a video recommendation. Report the support defect plainly and offer an explicit user-triggered retry for that image. Do not automatically regenerate it, replace it or discard it. The review supplies recommendation and defect labels only; it does not authorize generation spend.

From the remaining `pass` images, identify one to three images with the clearest product identity, strongest composition, stable geometry and most video-friendly subject framing.

**Mandatory continuation gate:** once the six image artifacts are terminal, the very next user-visible action in the same turn MUST be the interactive video-continuation card below. Do not end the turn with an open-ended question such as “would you like to make a video?”, and do not wait for a new user request before presenting this card. The card is an automatic continuation of the completed image task, not an automatic consent to generate video.

When the card is created, carry this structured continuation metadata with it (replace every placeholder with the actual runtime value):

```json
{
  "handoff_type": "ugc_product_image_to_video",
  "source_skill_code": "linfeng_ugc_product_image",
  "target_skill_code": "ugc_product_video_pipeline",
  "completion_event": "six_images_landed",
  "generated_image_refs": ["<image-1>", "<image-2>", "<image-3>", "<image-4>", "<image-5>", "<image-6>"],
  "original_product_reference_refs": ["<original-reference-1>"],
  "recommended_image_ref": "<recommended-image>",
  "user_confirmation_required_before_video": true
}
```

If the platform cannot preserve this metadata or cannot create the interactive card, state the capability gap and use the transparent numbered fallback. Never claim that the fallback invoked the target Skill.

Then present a prominent, user-facing **interactive user-choice card**. Use the platform’s user-selection interaction capability rather than writing a Markdown table as the primary control. The card is an invitation to prepare a product video, not permission to submit video generation. It must appear only after the image artifacts are ready.

Use this structure for a Chinese-language task (replace the placeholders with the actual generated-image references):

| Ready for your next step | Details |
|---|---|
| My recommendation | `@Image2` (system recommendation: the product body is complete, the frame is clean and the subject is clear — well suited as the opening frame of a video) |
| You can choose | Select 1–6 of the generated images; you may deselect the recommendation, switch to other images, or select several to compare different video directions |
| I will take it forward | Turn the images you confirm directly into product-video material and carry them into the product-video Skill; the original product reference images are still retained to protect product appearance consistency |
| All you need to do | Confirm the images, then tap “Make a product video” |

**These product images are ready! I took a first look for you: `@Image2` has the most complete product body, the cleanest frame and is the best fit to become a short video next. You do not need to upload anything again or repeat your description — I have already prepared it. You can also switch to other images, or select 1–6 at a time; once you have chosen, tap “Make a product video” and I will carry on bringing your product to life and prepare social publishing material as needed. Want to give it a try?**

The interactive card must expose these controls:

- six generated images as selectable thumbnails, each with a stable image reference (`@Image1` … `@Image6`);
- the system recommendation preselected by default, but never treated as user confirmation;
- minimum selection count `1`, maximum selection count `6`;
- replace/remove/reselect behavior before confirmation;
- a clear confirmation action such as `Make a product video`;
- no video-generation submission before that confirmation action.

When creating the card, set `selection_mode=multiple`, `min_select=1`, and `max_select=6`. Each option must carry the generated image reference and its stable media identity in option metadata, so the confirmation response returns the actual selected images rather than only the displayed label. Use the card title “Make a product video” and the question “Have you decided which product images you want to bring to life? I will continue helping you through the rest of the product-video workflow.”

If the runtime cannot create the interactive card, use the table as a fallback and explicitly ask for image numbers. Do not claim that the fallback is clickable.

For an English-language task, use the same interactive-card semantics and this copy:

**Your product images are ready! I reviewed them and preselected `@Image2` because the product is complete, clear and well framed for a video opening. You do not need to upload anything again or repeat your brief. You can keep my recommendation, switch to another image, or select 1–6 images to explore different video directions. Once you confirm, I’ll pass the chosen images into the product-video workflow and keep the original product reference attached for visual consistency. Want to bring it to life?**

The task language is the language used for the current user-facing interaction. When the task is being executed in English, all user-facing completion guidance and every final generation prompt must be written in English. When the task is being executed in Chinese, use Chinese for the completion guidance and final generation prompts unless the user explicitly requests another language.

### Selection and handoff contract

1. The recommendation is derived from the completed image set, but it is only a default selection. Never claim the user selected it.
2. The card must support a user replacement and multi-selection. A selection outside `1..6` is invalid and must remain unconfirmable.
3. On confirmation, pass the selected generated image references as the next-step visual references to the product UGC video workflow, preserving their displayed order. Preserve the original product reference set as the root product source whenever available.
4. Carry forward the selected-image list, the recommendation reason, original reference set, task language and prior user constraints. The user should not need to repeat them.
5. Do not submit video generation from the card display, from the default selection, or from a vague reply such as “looks good”. Submit only after an explicit confirmation action or an unambiguous equivalent such as “make the video with the recommended image”.
6. If the runtime cannot render an interactive selector or cannot carry the selected references into the next Skill, use the table as a transparent fallback and ask the user to reply with image numbers; do not pretend that a non-interactive table is a one-click handoff.

### Single-image video fallback inside this Skill

This fallback exists only for the post-generation dead end where all six images are already terminal, the user has explicitly selected exactly one generated image for video, and the runtime keeps this Skill active instead of acknowledging the structured handoff. It must not change the normal six-image workflow or handle a standalone video request.

Treat a response such as `A2`, `make a video from A2`, `regenerate the video from A2`, or an equivalent confirmed card selection as an authoritative selection when it maps to one of the six completed outputs. Resolve it to that output’s stable media reference. Do not ask the user to confirm the same image again, and do not reinterpret `A2` as an instruction to generate or regenerate an image.

After the single selection is confirmed:

1. Prefer the structured handoff to `ugc_product_video_pipeline` when the runtime acknowledges it.
2. If the handoff is not acknowledged and the current Runtime still exposes video-generation capability to this Skill, continue locally with one video request whose requested output count is exactly `1`. The selected generated image is the primary image-to-video source. Preserve the original product-reference set in the task context for product-identity checking, but do not add extra images to the video source list unless the live video contract exposes a separate identity-reference role.
3. Build a compact motion plan from the selected frame: preserve the product, hand, label, geometry, lighting and scene; use one physically plausible subject or camera motion; forbid scene replacement, product redesign, new text and identity drift.
4. Present the normal video-generation review checkpoint and wait for explicit confirmation before submission. A previous image-selection confirmation is not permission to spend credits on video generation.
5. After the review checkpoint is confirmed, submit one video generation and follow its callback until the video result is terminal. Never call image-generation or batch-image-generation capability in response to this confirmed video intent.
