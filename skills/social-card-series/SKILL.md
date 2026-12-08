---
name: social-card-series
description: "Turns content into a 1–10 card Xiaohongshu or social-media card series read in sequence, or a visual story set; not for art-styled slide decks, structured infographics, or single article covers."
metadata:
  ima_version: v1
  locale: en
  category: content
---

> **IMA MCP Execution**:
> - **Canvas selection**: Every media/canvas tool requires a `canvas_id`. If the user specifies a canvas or link, call `canvas_list` to locate it and `canvas_read` to reuse existing `node_id`s instead of re-uploading; if they explicitly ask for a new canvas, call `canvas_create`. When intent is unclear (e.g. first canvas action without a specified canvas), call `canvas_list` first — if no canvases exist, create one; otherwise briefly list the recent canvases and ask whether to continue an existing one or create a new canvas instead of silently guessing. Always share the canvas link with the user.
> - **Media & confirmation**: Upload local files via `media_upload_url` + `canvas_media_add`, inspect models/pricing via `media_models_list`, confirm with the user before spending points above the threshold, generate via `media_generate` + `media_task_status`, and respond/label nodes in the user's language.

# Xiaohongshu-Style Card Series Generation

Break an article, practical tips piece, review, tutorial, or story into a series of 1-10 social-media image cards with consistent styling (cover + content cards + ending card). The core assets are the three-dimensional visual combination system of '12 visual styles × 8 layouts × 3 palettes', structured canvas ratios, and the per-card self-contained prompt consistency methodology.

## Trigger Boundaries

### Should trigger

- The user asks for Xiaohongshu images, Xiaohongshu recommendation images, Xiaolüshu, WeChat graphic post images, an image card series, cards, or a content card breakdown.
- The user wants to split one piece of content into several connected vertical images (a cover-content-ending swipe narrative).
- The user supplies a topic or article and asks to 'make N cards / a series of images'.

### Should not trigger

- A single infographic (one-image explainer, long-image summary) - route to the infographic capability.
- A single poster / KV / article cover key visual - route to the corresponding poster or cover capability.
- Precise statistical charts, coordinate plots, or data visualizations that require computation.
- Posting, uploading, account operations and similar platform actions - this capability only produces images and copy suggestions; it does not publish.

## Three-Dimensional Visual Combination + Canvas Ratio (Core)

The three visual dimensions combine freely and are not coupled to one another; canvas ratio is an independent structured field:

| Dimension | What it controls | Options |
|------|---------|------|
| Style | Visual aesthetics (linework, decoration, rendering rules) | cute (default) / fresh / warm / bold / minimal / retro / pop / notion / chalkboard / study-notes / screen-print / sketch-notes - 12 in total |
| Layout | Information structure (density, arrangement) | sparse (default) / balanced / dense / list / comparison / flow / mindmap / quadrant - 8 in total |
| Palette | Color coverage (replaces the style's default colors; rendering rules unchanged) | macaron / warm / neon - 3 sets (optional) |
| Aspect ratio | Physical ratio and safe zones | 3:4 (default) / 16:9 / 1:1 / 2:3 |

- When no palette is specified, use the style's built-in colors; sketch-notes is bound to macaron by default.
- Detailed specs must be read with file reading: first read `references/style-boundaries.md` for hard boundaries, canvas ratios, and negative constraints, then read `references/visual-styles.md`, `references/layouts.md`, and `references/palettes-and-presets.md`. Do not rewrite hex color values or style rules from memory, and do not rewrite style definitions using generic UI semantics.
- Style boundary hard rules are fully constrained by `references/style-boundaries.md`: `notion` is a knowledge line-art style, not the Notion product UI; when the request or reference image is clearly a hand-drawn diagram or pastel infographic, prefer `sketch-notes`.
- 16:9 is a structured canvas choice and must not be written only into supplementary requirements; the final prompt must state `strict 1280x720 horizontal canvas` and forbid the model from falling back to 1376×768 or any other near-landscape size.
- All visible text inside images must come from each card's planned visible-text allowlist, preserving verbatim the user-supplied characters, spaces/whitespace, Simplified or Traditional form, case, numbers, and punctuation. Do not generate synonymous titles, delete spaces, convert between Simplified and Traditional Chinese, repeat numbering, add decorative readable punctuation, pseudo text, gibberish, color names, or hex values.

## Using the Capability

- All cards are always generated through the available text-to-image capability, vertical 3:4 by default; when the user or a template specifies `aspect_ratio`, select the canvas by that structured field. Concrete tools and models are bound by the asset declarations.
- Canvas mapping must follow `references/layouts.md`: 3:4 → 1242×1660; 16:9 → 1280×720; 1:1 → 1242×1242; 2:3 → 1242×1863. 16:9 batch tests and homepage assets must output exactly 1280×720.
- Series consistency anchor: generate card 1 (cover) first with the text-to-image capability; from card 2 onward keep using the text-to-image capability and fully repeat the same style fingerprint (color hex, linework, decoration, typographic character, character design, and rendering rules) in every prompt to hold the series together.
- When the user supplies reference images, only extract style / palette / composition fingerprints during analysis; final generation still runs per-card text-to-image, and never pass the reference image or the previous card's output as `source_node_ids`.
- Do not specify, guess, or silently switch to another image model; if a required tool is unavailable, deliver the series outline plus each card's final prompt and state the capability gap - never fake a successful generation.

## Workflow

### 1. Analyze the Content

Extract and report:

- Content type (recommendation / practical tips / personal story / review comparison / tutorial steps / pitfall guide / list roundup).
- Hook strength (number / pain point / curiosity / benefit / identity hook, 1-5 stars) and optimization suggestions.
- Target audience and content language (output language follows the content language; visible text inside images follows the original characters and spaces of the allowlist and is not overridden by the system reply language, automatic language detection, or Chinese typographic conventions).
- Recommended card count (2-10; cover 1 + content cards N-2 + ending card 1).
- Recommended canvas (3:4 by default; use 16:9 when the user asks for landscape, a homepage carousel, a PPT/video cover, or explicitly 16:9).
- Auto-recommend style × layout × palette from content signals (the signal mapping table is in `references/palettes-and-presets.md`; fall back to cute + balanced when nothing matches).
- If the user explicitly specifies a style, or the reference image already clearly shows the key-visual mechanism, the content-signal recommendation may only fill gaps and must not override them. On `notion` / `sketch-notes` ambiguity, read `references/style-boundaries.md` first.

### 2. Confirm the Plan (Required Before Generation)

Present the recommended plan in ordinary conversation and ask the user to confirm or adjust - do not depend on any host-side structured question tool:

```
📋 Content analysis: topic / type / key points / audience
🎨 Recommended plan: style × layout × palette (or default) · canvas ratio · card count · narrative strategy (A story-driven / B information-dense / C visual-first)
```

Skip confirmation only when the user explicitly says in this turn 'generate directly / no need to confirm / go with defaults' or an equivalent; even when skipping, first list the adopted style, layout, palette, canvas ratio, and card count before generating.

### 3. Generate the Series Outline

Plan each card (show it in full in the reply):

- Position role: Cover (cover card, sparse layout, strongest hook) / Content (content card, each carries only 1-2 core points, layout chosen by density) / Ending (ending card, sparse or balanced, summary + interaction prompt).
- Each card's title, bullet text, visual concept, and swipe hook (a prompt to view the next card, e.g. 'the first one is already powerful 👇').
- Every card must list an independent `visible-text allowlist` keyed by card number: `01-cover` may show only the cover title/subtitle; from `02-content` onward only the corresponding step short sentences/CTA; a global whitelist must not be used to let text leak across cards. The allowlist is an exact-character contract - copy the user-supplied text verbatim, including spaces/whitespace; do not translate, do not paraphrase, do not delete spaces, do not convert between Simplified and Traditional Chinese. Decorative elements must be non-readable shapes and must not contain extra readable characters.
- When content exceeds single-card capacity, add cards or suggest splitting into a series; do not cram it in by shrinking the font.

### 4. Assemble Each Prompt

First read `references/style-boundaries.md`, then read the full specs for the chosen style, layout, and palette in `references/visual-styles.md`, `references/layouts.md`, and `references/palettes-and-presets.md`, and finally assemble each card's English generation prompt in this fixed structure:

1. Canvas: write the fixed physical spec per `aspect_ratio`; default `vertical 3:4 canvas, 1242x1660`. For 16:9, must write `strict 1280x720 horizontal canvas, exact 16:9 physical output, do not output 1376x768 or any near-16:9 size`. The bottom 10% and the top-right corner are safe zones - keep no key information there.
2. Core principles: hand-drawn texture throughout, no photorealistic photographic elements; text must be hand-drawn in style, no computer typeset fonts (screen-print style exception: switch to bold condensed sans-serif plus screen-printing rules).
3. Style fingerprint: fully write the background color, palette hex values, visual elements, typographic character, and do/don't constraints - never only the style name; `notion` must explicitly forbid degrading into Notion app / database page / callout box UI / clean digital page layout.
4. Palette override (if any): the palette replaces the style colors while rendering rules stay unchanged; attach palette semantic constraints; do not render color names as visible text.
5. Layout: information density, whitespace ratio, structure, and reading order.
6. Content: that card's position role, title, bullet text, and visual concept; text language matches the content language (use that language's own punctuation conventions), but visible text inside the image must follow the original text of the allowlist.
7. Visible text contract: explicitly write in the `visible text allowlist`, and state preserve exact characters and spaces from the allowlist, do not delete or collapse whitespace, do not translate, do not convert between Simplified and Traditional Chinese, no extra readable text, no synonym title, no repeated numbering, no decorative readable punctuation, no pseudo text, no gibberish.
8. Consistency: from card 2 onward repeat exactly the same character design, illustration style, color hex values, linework, decoration, typographic character, and rendering rules as the cover; do not rely on the previous image node as a reference source.

Show each card's final prompt in full in the reply before calling the tool, as a reproducible record.

### 5. Generate

- An ordered card series must be generated card by card; never merge several cards into one batch generation; batch is allowed only for unordered alternates or multiple candidates of the same card.
- Call `media_generate` exactly once per card with `category=text_to_image` and `count=1`, producing a single candidate for the current card only. From card 2 onward, do not pass `source_node_ids` and do not switch to `image_to_image`; series consistency must come from fully repeating the style fingerprint.
- When `card_count > 1` and the user has authorized generation, dispatch all single-card `media_generate` calls consecutively in the same assistant turn in the order `01-cover`, `02-content`, `03-content`. Do not wait for the `01-cover` callback before attempting `02-content`; the current runtime may close the turn after a callback and break the series.
- Each tool call's prompt must correspond to exactly one card and must state the card role at the start (e.g. `01-cover`, `02-content`). Card order is determined by tool-call dispatch order and the prompt roles, not by the return order of multiple candidates.
- Using `media_generate` to produce an ordered series is forbidden; setting `count>1` in `media_generate` as candidates is also forbidden, because multiple candidates make the remote return order unprovable.
- If the user already said 'generate directly / no need to confirm / go with defaults', do not reply 'cover is done, continuing with card 2' and end the turn, and do not require the user to say 'continue' again.
- Retry a single failed card once; if it fails again, deliver the finished cards + the remaining prompts + an error summary.

### 6. Quality Check and Rework

- Check every card: whether the actual pixel dimensions match the physical size of the chosen `aspect_ratio`; whether the text comes only from the allowlist and matches character for character (including spaces/whitespace, Simplified or Traditional form, case, numbers, punctuation); whether there is gibberish, wrong characters, occlusion, or cropping; whether style and palette match the series; whether layout density matches the plan; whether sensitive or copyrighted figures have been replaced with stylized cartoon forms.
- A 16:9 result that is not 1280×720 counts as a ratio failure; only fix the canvas constraint and regenerate - never accept a near size as passing.
- Extra titles, synonymous rewrites, deleted or collapsed spaces, Simplified/Traditional conversion, repeated numbering, decorative readable punctuation, pseudo text, or gibberish count as text failures; tighten the allowlist and regenerate.
- Output order must match the planned order: `01-cover`, `02-content`, ..., `NN-ending`; if a content card precedes the cover or the return order is scrambled, it cannot pass - switch to per-card generation and rerun.
- For text errors, always fix the prompt and regenerate that card; never overlay, paint over, or add text onto the bitmap with code.
- Rework changes one variable at a time (content / style / layout / palette / reference-image role); state the failure point first, show the new prompt, then generate.
- When fixing one card, keep the other successful cards; do not regenerate the whole series.

## Output Format

```markdown
## Content Analysis
- Type / hook score / audience / recommended card count:

## Series Plan
- Style × layout × palette × canvas:
- Narrative strategy and per-card plan:

## Final Prompts Per Card
01-cover: ...
02-content: ...

## Generation and Checks
- Capability used:
- Results and quality issues:
- Typesetting reminder: for brand-grade precise text, re-typeset in Figma / Photoshop / Illustrator
```

## Safety and Accuracy

- Do not fabricate data, rankings, endorsements, or performance numbers that are absent from the input; replace sensitive or copyrighted figures with stylized cartoons.
- Do not output credential-type information; do not perform posting, uploading, or account operations.

## References

Read these local files relative to this skill directory as needed.

### Read when needed

- `references/layouts.md` (Xiaohongshu Image Cards — Layout and Canvas (8 Layouts)) — Canvas ratios, safe zones, strict 16:9 sizing, and 8 image-card layouts (3 density, 5 structural). Read when planning a …
- `references/palettes-and-presets.md` (Xiaohongshu Image Cards — Color Palettes and Preset Combinations (3 Palettes + 2…) — macaron, warm and neon palettes for Xiaohongshu image cards; read when auto-recommending a combination or planning a ser…
- `references/style-boundaries.md` (Xiaohongshu Image Cards — Style Boundaries and Hard Rules) — Required reading for Xiaohongshu image cards: notion is knowledge line-art, never Notion product UI; ordered cards gener…
- `references/visual-styles.md` (Xiaohongshu Image Cards — 12 Visual Styles) — 12 image-card styles (cute, bold, notion, chalkboard…); read the chosen style's full spec before writing prompts
