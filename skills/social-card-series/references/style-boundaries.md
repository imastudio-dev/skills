---
title: "Xiaohongshu Image Cards — Style Boundaries and Hard Rules"
summary: "Required reading for Xiaohongshu image cards: notion is knowledge line-art, never Notion product UI; ordered cards generate one at a time."
---

# Xiaohongshu Image Cards — Style Boundaries and Hard Rules

This rule set is pre-injected as a Runtime constraint for `xhs-card-series-creator` and takes priority over general visual rules. It does not replace `xhs-card-visual-styles`, `xhs-card-layouts-canvas`, or `xhs-card-palettes-presets`; it only tightens the boundaries so the style is not dragged off course by general rules.

## 1. Style Boundary Priority

The final style is decided in the following priority order:

1. A style the user explicitly specified
2. The main visual mechanism shown in a user-supplied reference image
3. The hard boundaries in this rule set
4. Automatic recommendation from content signals

Content-signal recommendations may only fill a gap. They must not override a style the user explicitly specified, nor override a visual mechanism the reference image already clearly demonstrates.

## 2. Hard Boundaries for notion

`notion` in xhs-card means the knowledge line-art style — not a Notion product page, database interface, or SaaS workspace style.

### notion must keep

- Black / dark-grey single-weight wide line art
- Slightly shaky hand-drawn lines
- Simple doodles, geometric shapes, stick figures, whitespace
- Hand-drawn title feel + simple sans-serif labels
- Pastel blue / yellow / pink as sparing accent colors

### notion explicitly forbids

- Notion app / database / page UI semantics
- `clean digital page layout`
- `callout boxes`, `toggle rows`, `dashboard`, `workspace`, `software page`
- emoji navigation labels, product-page tofu blocks, screenshot-feel modules
- Replacing hand-drawn line art with a generic digital-product layout feel

If any of the above semantics appear in a prompt, they must be deleted and rewritten.

## 3. Priority Boundaries for sketch-notes

When any of the following signals appear, prefer `sketch-notes` and do not degrade to `notion`:

- The user says "hand-drawn explainer", "illustrated notes", "talk-summary style", "a hand-drawn productivity card like the reference image"
- The reference image shows large handwritten titles, pastel rounded color blocks, wavy arrows, doodle icons, sketch balloons
- The content is productivity-tool recommendations, tutorial breakdowns, process explanations, or knowledge summaries, and the user expects a clearly hand-drawn educational infographic feel

`sketch-notes` is the hand-drawn educational infographic style; `notion` is the more restrained knowledge line-art style. Both can make knowledge cards, but neither may be mixed into a product-UI look.

## 4. Boundary Comparison: notion / study-notes / sketch-notes

| Style | Must keep | Must avoid |
|-------|-----------|------------|
| notion | Black / dark-grey single-line art, maximum whitespace, simple doodles, sparing pastel accents | Notion product UI, large pastel blocks, digital-product layout, database / callout / toggle / dashboard semantics |
| study-notes | Overhead shot of handwritten notes, lined or grid paper, blue-black-red pens, yellow highlighter, dense annotations and correction marks | Pastel rounded info cards, wavy arrows, cartoon explainer drawings, talk-summary style, lots of whitespace |
| sketch-notes | Pastel hand-drawn explainer diagrams, rounded color blocks, wavy arrows, doodle icons, hand-filled color and zoning logic | Realistic note photographs, pages of red-blue-black annotations, dense notes on lined paper, Notion product UI |

At acceptance the three are mutually exclusive: `study-notes` fails if it looks like a pastel hand-drawn explainer card; `sketch-notes` fails if it looks like a realistic photograph of handwritten notes; `notion` fails if large pastel blocks or digital-product UI treatment appear.

## 5. Retrieval and Assembly Order

Before any real image generation, the following order is fixed:

1. Read this rule set first
2. Then retrieve one primary style document
3. Then retrieve one primary layout document
4. Then, if the user explicitly specified it or the system recommends it, retrieve one palette document

Do not assemble a style from generic `general/*` rules or content signals alone; the final prompt must explicitly restate the background color, accent colors, visual elements, typographic feel, and do/don't from the chosen style document.

## 6. Hard Rules for Canvas Aspect Ratio

`aspect_ratio` is a structured entry field and takes priority over natural language in `extra_requirements`. The final prompt must write the physical size according to the canvas field:

| aspect_ratio | Must be written into the final prompt |
|--------------|----------------------------------------|
| 3:4 | `vertical 3:4 canvas, 1242x1660` |
| 16:9 | `strict 1280x720 horizontal canvas, exact 16:9 physical output, do not output 1376x768 or any near-16:9 size` |
| 1:1 | `square 1:1 canvas, 1242x1242` |
| 2:3 | `vertical 2:3 canvas, 1242x1863` |

When the user asks for landscape, a home-page carousel, a video cover, a PPT cover, or explicitly writes 16:9, 16:9 must be selected. If the generated image metadata is not 1280×720, it cannot be marked PASS; tighten the canvas constraint and regenerate.

## 7. Hard Rules for Visible Text

Before generating, every card must list a `visible-text allowlist`. The final image may only show the titles, numbering, short key-point sentences, and CTA that are in the allowlist. The allowlist is a character-for-character contract: it must preserve the exact spaces / whitespace, simplified or traditional characters, casing, numbers, and punctuation the user provided — no translation, no paraphrase, no deleting or collapsing spaces, no conversion between simplified and traditional characters.

Explicitly forbidden:

- Paraphrasing a title or inventing a new one
- Deleting, collapsing, or auto-adjusting spaces in text the user provided
- Simplified-to-traditional or traditional-to-simplified conversion, or rewriting in-image text because of the system reply language
- Duplicate numbering, duplicate step badges, or extra sequence numbers
- Decorative readable punctuation such as extra `!!`, isolated `01/02/03`
- Pseudo-text, garbled characters, fake-English nonsense words, meaningless handwriting lines
- hex color values, color names, style names, or layout names as in-image visible text

If the image shows readable content outside the allowlist, or allowlist text has been translated, paraphrased, had spaces deleted, or been converted between scripts, it must be marked a text FAIL and regenerated — patching it with code or local painting is not allowed.

## 8. Hard Rules for Artifact Order

An ordered card series must be generated one card at a time; multiple cards such as `01-cover` and `02-content` must not be placed in the same batch generation. The current publishing configuration can only use single-image `media_generate` text-to-image calls:

- `01-cover`: `category=text_to_image`, `count=1`
- From `02-content` on: still `category=text_to_image`, `count=1`; do not pass `source_node_ids` and do not switch to `image_to_image`
- From the second card on, the style fingerprint, color hex values, lines, decorations, typographic feel, character design, and rendering rules of the cover must be repeated in full, holding series consistency through text constraints
- When `card_count > 1`, all single-image calls must be dispatched consecutively in card order within the same assistant turn, without waiting for the previous card's callback before dispatching the next
- `batch_generate_image` is forbidden
- `media_generate` with count>1 multi-candidate is forbidden, because candidate return order cannot be proven to match card order

At acceptance, judge by the dispatch order of tool calls and the prompt role: if a content card is dispatched before the cover, or cover and content cards land in the same batch / multiple candidates make the order unprovable, it cannot be marked PASS.

When the user has already authorized "just generate / no confirmation needed" and `card_count > 1`, all single-image tool calls must be dispatched within the same turn. Replying only "the cover is done, moving on to card 2" and then ending the turn counts as a broken flow and cannot be marked PASS.

## 9. Negative Constraints

The following must not enter the final image prompt:

- `clean digital page layout`
- `Notion app`, `database page`, `software dashboard`, `workspace UI`
- `callout box UI`, `emoji navigation`, `screenshot feel`
- Rendering hex color values, color names, or design-dimension labels as in-image visible text
- Replacing hand-drawn line language with generic modular product pages
- Passing on a near-16:9 size, `near 16:9 is acceptable`
- `random decorative text`, `placeholder text`, `fake handwriting`
- `batch generation for ordered cards`, `generate all cards together`
- `batch_generate_image`, `count>1`, `multiple candidates for ordered cards`
- `cover generated, ask user to continue`, `stop after 01-cover`

## 10. Conservative Decision Under Ambiguity

When the content is "knowledge / concept / productivity / SaaS" but the user also wants "hand-drawn, illustrated, that style from the reference image", classify it as `sketch-notes` rather than `notion`.

Only when the user explicitly wants a more restrained, more line-art, less decorated knowledge card does `notion` stay.
