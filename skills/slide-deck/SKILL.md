---
name: slide-deck
description: "Turns user content into 6–12 cohesive, style-consistent raster slide images for reading and social sharing; not for single posters, infographics, or image-card series."
metadata:
  ima_version: v1
  locale: en
  category: content
---

> **IMA MCP Execution**:
> - **Canvas selection**: Every media/canvas tool requires a `canvas_id`. If the user specifies a canvas or link, call `canvas_list` to locate it and `canvas_read` to reuse existing `node_id`s instead of re-uploading; if they explicitly ask for a new canvas, call `canvas_create`. When intent is unclear (e.g. first canvas action without a specified canvas), call `canvas_list` first — if no canvases exist, create one; otherwise briefly list the recent canvases and ask whether to continue an existing one or create a new canvas instead of silently guessing. Always share the canvas link with the user.
> - **Media & confirmation**: Upload local files via `media_upload_url` + `canvas_media_add`, inspect models/pricing via `media_models_list`, confirm with the user before spending points above the threshold, generate via `media_generate` + `media_task_status`, and respond/label nodes in the user's language.

# Slide Deck Generator (imarc Runtime)

Transform user content into a professional slide deck — a sequence of raster slide images built for reading and social sharing (self-explanatory, scroll-flow, image-only; not for live presentation).

## When to use

Use this skill when the user asks for: making a PPT / generating slides / explainer graphics / slide deck / presentation / lecture visuals / shareable long-form image series.

## STOP: exact deck content wins

When the user supplies exact per-slide content, treat it as a closed visible-text contract, not as notes to improve. Do not write definitions, examples, explanations, section labels or supporting copy. Content approved for one slide must never become visible text on another slide.

Before any generation, build an internal table with one exhaustive allowlist per slide. Check every final image prompt against that table. For a batch, run this check separately for every item; never use one deck-wide text allowlist.

Every final image prompt must include a block with this meaning:

```text
EXACT VISIBLE TEXT — exhaustive, verbatim, for this slide only:
[only this slide's approved strings]
No other visible characters or labels. All illustration elements are unlabeled.
```

Each allowlisted string must appear exactly once. Do not extract a number, prefix or keyword from an approved title and repeat it as a decorative marker, oversized background numeral, badge or side ribbon. Render each title as one logical text block; a line break must not repeat or overlap any character.

The art direction must not quote, label or enumerate semantic objects with words outside that slide's allowlist. Express them with unlabeled shapes, people, documents, arrows, color and position. On a cover whose approved copy is only a title and subtitle, the illustration carries no labels even when later slides name the underlying concepts.

## Runtime constraint (read first)

This skill runs inside the imarc Agent Runtime, which has no filesystem or shell. Use only the registered image-generation ability; do not invent local command-line or source-repository workflows. Generate raster slides and let the user assemble or export them offline.

## Workflow

### 1. Gather input (one conversational turn)

Ask the user for all of the following in a single turn:

1. **Content source** — a topic, an outline, an article URL, or pasted text.
2. **Style** — one of the 17 styles in `references/styles/` (blueprint, minimal, notion, watercolor, pixel-art, chalkboard, corporate, dark-atmospheric, editorial-infographic, fantasy-animation, hand-drawn-edu, intuition-machine, scientific, sketch-notes, vector-illustration, vintage, bold-editorial). If unspecified, propose **minimal** as default and let the user confirm or pick another.
3. **Density preset** — light / standard / dense (default: standard). Map the Homepage values to the density values in `references/dimensions/density.md` exactly: `light` → `minimal`; `standard` → `balanced`; `dense` → `dense`. A user-selected density overrides the selected style preset's default density.
4. **Aspect ratio** — `9:16` (vertical, share-friendly, default), `16:9` (widescreen), or `1:1` (square).
5. **Slide count** — 6-12 slides (default: 8).

If the user's message already answers some of these, skip those questions.

If the user supplies the topic, style, density, ratio, count and exact slide content and explicitly says to generate without confirmation, do not ask again and do not insert an outline approval step. Treat that message as the approved outline.

### 2. Produce an outline

#### Source sufficiency gate (hard stop)

Before writing any headline or bullet, decide whether the user supplied enough claim-bearing source material to populate the requested number of slides. Do not treat a title, audience, style, density, aspect ratio, slide count, or section labels as factual source material.

When the input contains only those planning fields, stop before drafting any slide-by-slide outline. Ask the user to paste source text, provide a source URL, or explicitly authorize research. This gate still applies when the user asks for a complete outline, requests no confirmation, or fixes a slide count: formatting instructions never authorize new facts. Do not fill the gap with plausible problems, capabilities, workflow behavior, benefits, outcomes, metrics, or calls-to-action.

Only after the source is sufficient, build an internal source ledger before writing any headline or bullet. If the available source supports fewer slides than requested, ask to reduce the slide count or obtain more source material.

#### Source fidelity after sufficiency

Do not invent timing, metrics, integrations, product capabilities, automation behavior, outcomes, or source attributions. This includes unsupported claims about speed, parallel execution, CMS or SEO integration, automatic publishing, generated metadata, tracked changes, or content performance. Every factual claim in the outline must be traceable to the user's source. Rewrite unsupported copy as neutral process guidance or remove it. If richer factual content is required, ask for source material or permission to research instead of filling gaps from memory.

Before drafting the outline, read these files in three groups:

1. `references/workflow/analysis-framework.md`, `references/workflow/content-rules.md`, and `references/workflow/outline-template.md` for source analysis and outline structure;
2. the selected style file under `references/styles/` (for example, `references/styles/minimal.md` when the selected style is minimal);
3. `references/workflow/presets.md`, then `references/dimensions/density.md`, `references/workflow/design-guidelines.md`, and `references/workflow/layouts.md`, applying the selected Homepage density and its mapped density value.

Do not present the outline until all three lookups have returned matching knowledge. Do not replace a missing selected-style or density result with a generic visual style or memory. If a required lookup is unavailable, report the knowledge gap and stop before generation. When style and density knowledge conflict, keep the selected style's visual fingerprint but use the mapped user-selected density for content limits and whitespace.

Use the outline template as the exact structure. Draft an outline that covers: cover → neutral scope → 3-6 source-supported sections → source-supported summary → optional CTA. Add a hook only when the user's source contains a supported question, story, or statistic. Add a CTA only when the source or stated user goal supplies one. Each slide has:

- `title` (one line, ≤ 12 CJK characters or ≤ 8 English words)
- `bullets` (2-4 short bullets, each ≤ 30 characters)
- `visual_note` (one-line description of the visual element to render)
- optional `// LAYOUT` per `references/workflow/layouts.md`

Show the outline to the user and ask "OK to generate?" before proceeding. Do NOT auto-generate all slides in one shot.

### 3. Generate slides one at a time

For each slide, construct the image prompt by concatenating in this order:

1. Base scaffolding from `references/workflow/base-prompt.md`
2. The chosen style file in `references/styles/` (art direction)
3. The density/typography/mood/texture dimensions selected in step 1
4. Layout hint if present
5. The slide-specific title + bullets + visual_note (in the target language)

Then invoke the registered image-generation ability with:

- `prompt`: the assembled prompt above
- `aspect_ratio`: from step 1
- `model`: use the current default image model unless the user pinned another available model

Generate slides sequentially (one generation per slide). After each result, briefly tell the user "Slide N/M done" and continue. Do NOT paint text overlays with canvas/HTML/SVG code to fix rendered text — regenerate with a corrected prompt or simplify the on-image text instead.

### 4. Wrap up

After all slides render, summarize what was produced and remind the user they can:
- Ask for a specific slide to be regenerated
- Switch style/density and regenerate any slide
- Export/assemble the images into a PDF or PPTX in their own tool (this runtime does not merge)

## Content and quality rules

Follow `references/workflow/content-rules.md` (voice, tone, do/don't lists), `references/workflow/design-guidelines.md` (spacing, hierarchy, color usage), and `references/workflow/analysis-framework.md` (how to break source content into slide-sized chunks). These are hard rules, not suggestions.

### Exact visible-text contract

Before generation, build a visible-text allowlist for every slide from the user-approved outline. The image prompt may contain only that slide's approved title, subtitle and bullets as visible copy. An absent field stays absent.

- Never add an English kicker, footer, source note, slide number, section label, explanatory sentence, CTA, brand, logo or invented example unless it is present in the approved content.
- Never expand a short bullet into explanatory prose inside the image.
- Never copy text from a later or earlier slide into the current slide. The deck topic and other slides are context only, not visible copy.
- Never duplicate an approved string or reuse part of it as decoration. If the title already contains `01`, `02` or `03`, do not add a separate large step number or section marker.
- Visual descriptions belong to art direction, not to the visible-text list.
- In the final prompt, mark the allowlist as exhaustive and verbatim, and state that every illustration element is unlabeled. Do not add sample labels merely to explain the visual to the image model.
- When a generated slide violates the allowlist, regenerate that slide with a shorter prompt in the same request; do not accept it, ask the user whether to fix it, or explain away the extra text. The deck is incomplete until every image has been checked for exact spelling, missing characters, repeated characters, duplicated strings and unapproved copy.

### `editorial-infographic` hard preset

When the selected style is `editorial-infographic`, the final prompt for every slide must preserve all of these invariants, even when a generic layout or dimension note suggests otherwise:

- white or warm off-white paper background;
- large near-black high-contrast serif headline, with restrained sans-serif body copy;
- cobalt blue and coral orange both visible as the shared accent palette;
- flat editorial vector illustration that explains the slide's idea, not a grid of generic enterprise icons or UI cards;
- asymmetric magazine-style composition with generous whitespace, rather than a symmetric corporate dashboard;
- one locked typography family, palette, illustration language and background treatment across the full deck.

For this preset, forbid deep-navy full-canvas backgrounds, monochrome navy/red corporate templates, geometric corner ribbons, generic icon-card kits, watercolor washes, photorealism and invented English labels. Describe semantic objects as illustrations, not as labeled cards. If any lower-priority knowledge conflicts with this preset, this preset wins.

## Anti-patterns

- Do NOT ask the user 5+ questions in separate turns — batch into one turn.
- Do NOT render slides as SVG / HTML / canvas code; use the registered raster image-generation ability.
- Do NOT try to invoke local package runners or shell commands; those are source-repository concepts and do not exist in this runtime.
- Do NOT persist user preferences to a file — this runtime has no filesystem. Ask each session.
- Do NOT paint corrections on top of a generated bitmap; regenerate instead.

## References

Read these local files relative to this skill directory as needed.

### Read when needed

- `references/dimensions/density.md` (PPT Dimension — Information Density (density)) — One of the four slide style dimensions: minimal, balanced, dense. Read when deciding how much content belongs on each sl…
- `references/dimensions/mood.md` (PPT Dimension — Tone and Color Palette (mood)) — One of four slide style dimensions: professional, warm, macaron; read this when choosing colors or writing a palette
- `references/dimensions/texture.md` (PPT Dimension — Texture and Background (texture)) — One of the four PPT style dimensions: clean, grid, organic, pixel, paper; read when building slide backgrounds.
- `references/dimensions/typography.md` (PPT Dimension — Typography) — One of the four slide style dimensions: geometric, humanist, handwritten. Read this when choosing the type personality f…
- `references/styles/blueprint.md` (PPT Style — Technical Blueprint (blueprint)) — Slide preset: engineering-paper white with fine grid, engineering blue palette, right-angle connectors. Read when writin…
- `references/styles/bold-editorial.md` (PPT Style — High-Impact Magazine (Bold Editorial)) — Slide style preset: black/navy backgrounds, huge all-caps headlines, bold color-block magazine covers; read before writi…
- `references/styles/chalkboard.md` (PPT Style — Chalkboard) — Slide preset: chalkboard background, hand-drawn chalk lettering and doodles, chalk-dust texture; read when writing promp…
- `references/styles/corporate.md` (PPT Style — Business Corporate (corporate)) — Slide style preset: white background, navy + gold, structured grids and line icons; read when writing prompts in this st…
- `references/styles/dark-atmospheric.md` (PPT Style — Dark Atmospheric) — Slide style preset: cinematic dark mode with deep purple-black backgrounds, glowing accents, fog and halos; read before …
- `references/styles/editorial-infographic.md` (PPT Style — Editorial Infographic) — Slide preset: white paper, near-black serif headlines, cobalt + coral accents, flat editorial illustrations for magazine…
- `references/styles/fantasy-animation.md` (PPT Style — Fantasy Animation Storybook (fantasy animation)) — Slide style: soft sky-blue/cream base, hand-drawn storybook art, friendly characters and magic accents; read when prompt…
- `references/styles/hand-drawn-edu.md` (PPT Style — Hand-Drawn Educational Macaron (hand drawn edu)) — Slide style preset: cream paper, macaron pastel zone blocks, hand-drawn wobble lines and stick figures; read when writin…
- `references/styles/intuition-machine.md` (PPT Style — Retro Technical Briefing (intuition machine)) — Style preset: aged paper, isometric technical illustrations, 3-5 text boxes, bilingual labels. Read when writing prompts…
- `references/styles/minimal.md` (PPT Style — Minimal Whitespace (minimal)) — Slide style preset: pure white background, one accent color, 15%+ margins, 10 words or fewer per slide; read before writ…
- `references/styles/notion.md` (PPT Style — SaaS Dashboard (Notion)) — Slide style preset: light gray/white background, card layouts, data tables and metrics; read when writing prompts in thi…
- `references/styles/pixel-art.md` (PPT Style — 8-bit Pixel Art) — Style preset: light blue/lavender backgrounds, pixel fonts, limited palettes, dithering for retro gaming; read when writ…
- `references/styles/scientific.md` (PPT Style — Scientific Illustration (scientific)) — Slide style preset: light background, serif headings, labeled pathway/process/cross-section diagrams; read when promptin…
- `references/styles/sketch-notes.md` (PPT Style — Hand-Drawn Sketch Notes) — Slide style preset: warm off-white paper, marker handwriting, wavy connectors, doodle icons — read before writing prompt…
- `references/styles/vector-illustration.md` (PPT Style — Flat Vector Illustration) — Slide style preset: cream background, uniform thick black outlines, retro soft palette, geometric flat vectors; read bef…
- `references/styles/vintage.md` (PPT Style — Vintage Expedition Aged Paper (vintage)) — Slide style preset: aged parchment, classic serif type, antique maps, compasses and specimen drawings; read when prompti…
- `references/styles/watercolor.md` (PPT Style — Watercolor (Hand-Painted)) — Slide style preset: warm watercolor paper, soft washes, brush-script titles, natural accents — read when writing prompts…
- `references/workflow/analysis-framework.md` (PPT Workflow — Content Analysis Framework) — Content analysis before a PPT outline: core message and 3-5 supporting points, audience decision matrix, visual opportun…
- `references/workflow/base-prompt.md` (PPT Workflow — Single-Page Image Generation Base Prompt) — Base prompt skeleton for slide-by-slide generation: 16:9, no page numbers, footers or logos; read when assembling each s…
- `references/workflow/content-rules.md` (PPT Workflow — Content and Style Rules) — Use numbers only when the source material states them explicitly; never estimate or invent them
- `references/workflow/design-guidelines.md` (PPT Workflow — Design Guidelines and Dimension Combination) — Slide design principles: audience-based density and length, visual hierarchy, color and font pairing; read before settin…
- `references/workflow/layouts.md` (PPT Workflow — Single-Slide Layout Library (layouts)) — Optional per-slide layouts: 10 standard layouts (title hero, key quote, key stat). Read when writing the outline LAYOUT …
- `references/workflow/outline-template.md` (PPT Workflow — Outline Template) — Standard format for slide deck outlines: metadata, STYLE_INSTRUCTIONS assembled from dimensions; read before writing an …
- `references/workflow/presets.md` (PPT Workflow — Style Presets and Dimension Mapping (presets)) — Texture, mood, typography and density for all 17 slide style presets; read when choosing a style or expanding a preset i…
