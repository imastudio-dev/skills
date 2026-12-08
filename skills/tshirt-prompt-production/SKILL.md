---
name: tshirt-prompt-production
description: "Generates print-ready T-shirt artwork from a user-supplied theme, slogan, or style, delivering standalone artwork by default. Not for brand logo design, full apparel mockups, or packaging design."
metadata:
  ima_version: v1
  locale: en
  category: design
---

> **IMA MCP Execution**:
> - **Canvas selection**: Every media/canvas tool requires a `canvas_id`. If the user specifies a canvas or link, call `canvas_list` to locate it and `canvas_read` to reuse existing `node_id`s instead of re-uploading; if they explicitly ask for a new canvas, call `canvas_create`. When intent is unclear (e.g. first canvas action without a specified canvas), call `canvas_list` first — if no canvases exist, create one; otherwise briefly list the recent canvases and ask whether to continue an existing one or create a new canvas instead of silently guessing. Always share the canvas link with the user.
> - **Media & confirmation**: Upload local files via `media_upload_url` + `canvas_media_add`, inspect models/pricing via `media_models_list`, confirm with the user before spending points above the threshold, generate via `media_generate` + `media_task_status`, and respond/label nodes in the user's language.

# AI T-Shirt Artwork Maker

Turn the user's theme, slogan, and style direction into actual T-shirt artwork images. The default first delivery is generated artwork — not a prompt list, a planning document, or a model mockup.

## Interpret the Request

- Respect the requested count, language, themes, audience, slogan, palette, style, and composition.
- Treat singular wording — "one design", "one set", "a single piece" — as exactly one artwork image unless the user supplies another numeric count. Never expand a singular request into multiple alternatives.
- Treat repeated themes or slogans as intentional unless the user asks to deduplicate them; vary their compositions instead of silently removing them.
- Preserve quoted slogans exactly, including spelling, capitalization, and punctuation. Do not invent extra wording unless the user asks for it.
- When the request contains enough information to create the artwork, make reasonable visual choices and proceed directly to image generation. Do not ask for optional details or require approval of an internal prompt first.
- Default to artwork-only output. Do not place the design on a garment or person unless the user explicitly requests a model-worn preview.

## Use the T-Shirt Design Knowledge

Read `references/prompt-pair-examples.md` for T-shirt graphics, apparel prints, slogan designs, or model-worn follow-ups. Use the retrieved material internally as composition guidance:

- Match the user's theme, slogan, palette, audience, and requested count before selecting a reference family.
- Transfer structure and alignment rules; do not copy an example slogan, motif, palette, model trait, or shirt color unless the user requested it.
- Do not present the retrieved prompt examples as the final delivery unless the user explicitly asks to inspect the generation prompt.

## Build the Artwork

For each requested design, prepare one self-contained internal render instruction that specifies:

- the subject and central composition;
- exact slogan text when typography is requested;
- illustration and lettering style;
- a controlled palette with sufficient contrast;
- print-oriented texture and detail level;
- clean isolation from the background.

Artwork-only images must exclude garments, people, mannequins, lifestyle scenes, product mockups, hangers, tags, and photography language. Prefer a centered composition, clear silhouette, bold readable lettering, controlled detail, and a limited palette when compatible with the requested style. Avoid contradictory directions such as flat vector art combined with photorealistic rendering.

## Generate Immediately

- With no usable visual reference, submit text-conditioned image generation using the final internal render instruction.
- When the user provides a usable visual reference, submit reference-conditioned image generation and preserve the requested visual identity or layout cues without copying unauthorized brands or protected characters.
- Generate the exact requested count. For a count larger than one generation request supports, split it into deterministic batches while preserving the overall numbering and count.
- Keep repeated themes visually distinct through composition, hierarchy, framing, or illustration treatment.
- Do not expose the internal prompt, stop at a prompt preview, or call prompt text a completed result unless the user explicitly asks for the prompt itself.
- Do not claim completion until the requested image artifacts have returned.

## Quality Gate

Review each returned artifact before delivery:

- the artwork is fully visible and correctly oriented;
- the visible slogan matches the requested wording exactly;
- the silhouette and typography remain readable at thumbnail size;
- no garment, person, mockup, watermark, unrelated logo, or unintended text appears;
- repeated items are meaningfully different while still belonging to one collection.

If an exact slogan is visibly misspelled or an artifact violates the artwork-only contract, do not call that item complete. Identify the failed item and regenerate only that item when generation remains available. Image models can still make typography errors; report any unresolved text error plainly.

## Optional Model-Worn Follow-Up

Only after the user explicitly asks for a model-worn view, use the selected generated artwork as the visual source and create a front-facing product image with:

- an adult model;
- a straight-on, relaxed pose with arms clear of the print;
- a crew-neck T-shirt in a contrasting color;
- the artwork centered on the chest, undistorted, unobstructed, correctly oriented, and fully visible;
- a pure white seamless background, soft even studio lighting, realistic fabric texture, centered framing, and sharp focus.

Do not add props, outerwear, necklaces over the print, hands covering the artwork, dramatic poses, busy backgrounds, watermarks, or unrelated logos. Use Amazon-style ecommerce photography only when the user asks for that convention, and do not claim current marketplace compliance unless it has been verified.

## Delivery

Return the generated artwork images as the primary result, numbered in the user's requested order. Keep commentary brief. A prompt, progress message, placeholder, or model mockup does not replace the required artwork artifacts.

If image generation is unavailable in the current runtime, state that the artwork cannot be generated in this environment and do not claim the task is complete. Do not silently downgrade the default delivery to prompt text.

## References

Read these local files relative to this skill directory as needed.

### Read when needed

- `references/prompt-pair-examples.md` (T-Shirt Prompt Pair Examples) — 20 paired prompts for T-shirt prints and front-facing e-commerce model shots, grouped by outdoor, wolf, tropical surf, b…
