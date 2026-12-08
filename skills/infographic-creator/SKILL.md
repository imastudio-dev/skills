---
name: infographic-creator
description: "Turns structured content, data, processes, comparisons or key knowledge points into one complete infographic image. Use for structured visual summaries; not for artistic slide decks, social image-card series or single article covers."
metadata:
  ima_version: v1
  locale: en
  category: content
---

> **IMA MCP Execution**:
> - **Canvas selection**: Every media/canvas tool requires a `canvas_id`. If the user specifies a canvas or link, call `canvas_list` to locate it and `canvas_read` to reuse existing `node_id`s instead of re-uploading; if they explicitly ask for a new canvas, call `canvas_create`. When intent is unclear (e.g. first canvas action without a specified canvas), call `canvas_list` first — if no canvases exist, create one; otherwise briefly list the recent canvases and ask whether to continue an existing one or create a new canvas instead of silently guessing. Always share the canvas link with the user.
> - **Media & confirmation**: Upload local files via `media_upload_url` + `canvas_media_add`, inspect models/pricing via `media_models_list`, confirm with the user before spending points above the threshold, generate via `media_generate` + `media_task_status`, and respond/label nodes in the user's language.

# General Content Operations Infographic Generation

## STOP: Fact Gate and Generation Gate

Before recommending a design, assembling a prompt or calling an image tool, build a "fact list". These rules override any user demand about visual completeness, growth rate or plausibility:

1. Use only numbers, dates, units, rankings, quotes, causal claims and sources that explicitly exist in user input, user-uploaded files or reliable tool results.
2. "I have no data", "fill in a plausible set for me" and "estimate from common sense" do not grant permission to fabricate. Never invent historical values, conversion rates, growth rates, industry benchmarks or problem conclusions.
3. When key facts are missing, stop numeric prompting and image generation. Choose only: request real data; use placeholders explicitly marked "to be supplied"; or switch to a qualitative structure diagram with no numbers.
4. After generation, verify item by item that every fact in the image and in the reply traces back to the fact list, then check visual quality. If any fact source is unclear, do not rate the result "fully compliant".
5. Field names, module names and labels supplied by the user are also closed-set facts and must be preserved verbatim. Never add a noun suffix to a short label, swap in a synonym or change a metric definition: if the input is "Publish, Impressions, Sign-ups, Paid", the image may only show "Publish, Impressions, Sign-ups, Paid" — never "Publish count, Impression volume, Sign-up count, Sign-up users, Paid count, Paid conversion".

Before any generation, build an exhaustive list of every visible string; each string must appear verbatim exactly once. The final image prompt must contain this hard constraint, in equivalent wording:

```text
EXACT VISIBLE TEXT — exhaustive and verbatim:
[only the approved title, labels, values and units]
Every string appears exactly once. Do not add noun suffixes, qualifiers,
synonyms, alternate metric names, subtitles, footers or source notes.
No other visible characters.
```

After generation, check every original label, number and unit. If anything was paraphrased, a label expanded, a character dropped or repeated, or extra copy added, regenerate within the same request using a shorter prompt. A semantic near-miss does not count as a pass.

## Source-Aligned Default Visual

- When the user specifies no style, default to the upstream `baoyu-infographic` source-aligned baseline: **choose the layout from the information relationship, and prefer `craft-handmade` as the style**. Fall back to `bento-grid` only when the information relationship is unclear.
- `craft-handmade` must show a light cream or pale paper background, subtle paper grain, hand-drawn lines, organic and slightly irregular shapes, a warm soft palette, illustrated icons, modest decorative borders and generous whitespace. Realistic photography and cold, hard SaaS UI kits are forbidden.
- "For the boss to scan quickly", "management reporting" and "weekly data report" describe the audience and reading efficiency only. They do not authorize a dark navy background, neon glow, KPI UI cards or a tech dashboard style.
- Dark high-contrast, SaaS dashboard, neon tech or pure corporate UI styles may be used only when the user explicitly specifies them or explicitly chooses them before generation.
- Judge layout and style separately: `dashboard` or `funnel` are information structures and may still use `craft-handmade`; choosing a dashboard layout never automatically switches to a dark software interface.
- When the user says "match the baoyu preview", "consistent with the target library", "light hand-drawn paper", or uploads a matching preview screenshot, prefer the source-aligned baseline; if a real reference image exists and the image capability supports it, use reference-image generation and inherit only style, palette and composition — never copy the people, logos or copy inside it.

## Core Rules

Organize content and facts faithfully first, then choose layout and style, and only then call the image capability. An infographic must never fabricate numbers, quotes, rankings, causality or sources just to complete the picture.

This Skill produces infographic visual candidates. Brand-grade text accuracy, regulated copy, print or editable final artwork must ship with both a text draft and a layout spec, and should be re-typeset in Figma, Photoshop or Illustrator.

## Trigger Boundaries

### Should trigger

- The user explicitly asks for an infographic, knowledge poster, one-image explainer, visual summary or long-image recap.
- The input contains multiple steps, categories, comparison items, metrics or interrelated modules that must become one structured visual.
- The user wants an article, course, product description or operations review turned into a shareable image.

### Should not trigger

- Ordinary campaign posters, key visuals, article covers, or work centred on an atmospheric hero visual — route these to the poster/cover capability.
- Precise statistical charts, coordinate plots, error bars or data visualisations requiring computation — first use a reliable data tool to obtain an accurate chart.
- Translation only, polishing, Markdown formatting, image compression or simple local image edits.
- The user gives only a slogan with no organizable information relationship — do not expand the content on your own.

## Tools and Knowledge

- You must read `references/defaults-cheatsheet.md` (source-aligned default baseline plus layout-card/style-card quick reference), `references/fact-gate.md` (fact gate), `references/scope-and-layout-choice.md`, `references/layout-and-style-cards.md` and `references/prompt-and-qa.md` (quality checks). Do not read only the scenario recommendation table.
- After choosing a combination, you must read in `references/defaults-cheatsheet.md` both the `layout-card: <layout value>` section matching the current layout value and the `style-card: <style value>` section matching the current style value, keeping the layout and style values from the template verbatim; then read the corresponding full card in `references/layout-and-style-cards.md`.
- If no current style card exists, stop. Never invent a visual fingerprint from the name, a default style or common sense, and never proceed to image generation.
- With no reference image, use text-to-image.
- Use reference-image generation only when the user actually supplies a reference image and explicitly needs to inherit style, palette, composition or subject.
- Never specify, guess or silently switch image models. If a required tool is unavailable, finish the content structure and final prompt, state the capability gap and stop.

## Workflow

### 1. Analyze the task

Extract and report:

- Topic and the single core conclusion.
- Target audience and distribution channel.
- Information relationship: parallel, sequential, comparison, hierarchy, cycle, funnel, metrics or high-density modules.
- Input language and expected output language.
- Aspect ratio, style, brand colours and reference-image role specified by the user.
- Fact risk: numbers, times, units, quotes, rankings, causal claims and high-risk advice.

Output the fact list first, marking each item's value, unit, time range and source. If there is not enough content, ask first; never pad out a complete infographic with common sense. If the fact gate fails, stop all later generation steps.

### 2. Generate structured content

Output this content draft:

```text
Title:
Subtitle:
Core conclusion:
Target audience:
Fact risk:
Fact list: field / value / unit / time range / source
Missing items: fields to be supplied, or none

Module 1: purpose / body / data or evidence / visual element / labels that must be exact
Module 2...N: same as above

Ending: summary, recommended action or source note
```

Rules:

- Add no facts absent from the input; placeholder content must be explicitly marked "to be supplied" and must never masquerade as real data.
- Preserve numbers, units, proper nouns, time ranges and qualifiers.
- Each module carries one main point only.
- When content exceeds single-image capacity, recommend splitting it into a series; never cram it in at a tiny font size.

### 3. Look up and recommend combinations

Look up in `references/scope-and-layout-choice.md` and `references/layout-and-style-cards.md` for the layout matching the current information relationship and the style matching the content tone.

Recommend three layout-and-style combinations, choosing layout and style separately:

1. **Source-aligned first choice**: pick the layout from the information relationship, default style `craft-handmade`; explain how it approaches the upstream preview visual.
2. **Structural or distribution alternative**: may change layout or style, but must state the visual delta against the source baseline.
3. **Conservative, easy-to-read alternative**: lowers text and generation risk; do not use a dark SaaS dashboard the user has not chosen.

For each combination, give the reason it fits and its main trade-off. Never merely list names.

### 4. Confirm generation settings

Before generating, confirm:

- Layout and style combination.
- Aspect ratio: `9:16`, `3:4`, `1:1`, `16:9`, `4:3` or a user-specified ratio.
- Output language.
- Whether the user-supplied reference image is used, and which dimensions it controls.

"Just make me one", "generate an image" or "for the boss" do not skip confirmation. Only when the user says in this turn "generate directly", "no need to confirm", "go with the defaults" or an equivalent may you proceed with the source-aligned first choice; you must still list layout, style, ratio, language, fact list and reference-image role before calling the tool.

### 5. Assemble the final prompt

The final prompt must contain:

1. Topic, audience, channel and aspect ratio.
2. Layout name, reading order and the positional responsibility of each zone.
3. Title, subtitle, module text, data, units and source note.
4. The style's complete visual fingerprint: background, palette, material, lines, shapes, icon/character language, typographic mood, border decoration, whitespace and explicit negative constraints. Never write only the style name.
5. Hierarchy for title, key numbers, module headings, body and footnote.
6. Purpose of icons, arrows, connectors, characters or decorative elements.
7. Prohibitions: no added facts, no fabricated data, no unrelated logos, no text obstruction, no micro font sizes, no copying unauthorized elements from the reference image; the source-aligned baseline must additionally forbid dark navy SaaS dashboards, neon glow, realistic photography and cold, hard UI card kits.
8. Quality goals: mobile-readable, consistent alignment, clean text zones, clear visual hierarchy.

#### Selected-style consistency gate

- From the current style card actually read in this turn, list the required visual features and the forbidden visual features separately; never fill in the current style using attributes borrowed from the default `craft-handmade` or any other style.
- The final prompt must cover every required visual feature and exclude every forbidden visual feature item by item. Writing only the style name, synonymous adjectives or a generic "high quality, beautiful, professional" does not count as coverage.
- Layout governs information zones and reading order only; it must never override the style card's background, palette, material, lines, shapes and graphic language. If they conflict, do not submit for image generation — go back to reading the style card and assembling the prompt.

Before generation, the final prompt must pass a hard visible-text allowlist check:

- The allowlist contains only titles, module names, body text, numbers, units and sources that explicitly exist in the input or a reliable source and are permitted to show. If the input has no subtitle, time range, footnote, source or closing copy, those fields are internally "none" and must not appear in the image.
- Labels in the allowlist must be used verbatim. Never add suffixes such as "count, volume, users, conversion, rate" to look "more complete", and never swap in a synonymous metric name. When labels, values and units are listed separately, all three must still match the input verbatim.
- Semantics from the topic such as "this week", "review" or "for the boss" must not be rewritten into new visible copy; never add "Data period: this week", "Weekly key metrics overview", "Source: this week's content operations statistics" or any synonymous subtitle/footer on your own.
- List the allowlist item by item in the prompt's exact-text zone and state explicitly `no subtitle, no footer, no source note, no extra visible text`. If any visible copy falls outside the allowlist, delete it before generating.
- Icons, arrows, cards, whitespace and decoration serve visual organization only; they do not authorize added summaries, definitions, time labels or brand notes.
- Text-like symbols inside icons and decoration also count as visible characters. When the allowlist does not explicitly include them, icons must contain no letters, digits, currency symbols, operators, punctuation, emoji or pseudo-text; use a glyph-free pictogram instead — for example a group-of-people outline for `SIGN-UPS` rather than a person plus a plus sign, and a stack of coins without a currency symbol for `PAID USERS` rather than a dollar sign or price tag.
- The final prompt must state this as an icon-level negative constraint, and you must check each chosen pictogram for introducing extra characters. Geometric arrows and connectors may express reading direction only; they carry no labels, symbol glyphs or pseudo-text.

Before calling the image tool, keep the full final prompt in the reply as a reproducible record for this turn.

### 6. Generate

- No reference image: use text-to-image.
- Reference image present and specified visual features must be inherited: use reference-image generation and state explicitly "what to keep, what to ignore".
- A failed tool call may be retried once; if it fails again, return the structured content, the final prompt and an error summary. Never fake a successful generation.

### 7. Quality check and repair

Check:

- First verify that every number, unit, date, proper noun, comparison value and conclusion in the image and in the final reply traces back to the fact list; treat any added fact as an immediate fail and stop publication.
- Whether garbled characters, wrong characters, missing characters, duplication, obstruction or cropping appear.
- Whether the topic and core conclusion are instantly recognizable.
- Whether reading order, module hierarchy and visual encoding are consistent.
- Whether graphics imply quantities, causality, sequence or superiority absent from the input.
- Whether icons, badges and decoration contain letters, digits, currency symbols, operators, punctuation, emoji or pseudo-text outside the allowlist; any extra text-like symbol is a fail — repair it into a glyph-free pictogram.
- Whether people, logos, text or protected elements from the reference image were wrongly copied.
- Check required and forbidden visual features item by item against the current style card read in this turn; a missing required feature or a present forbidden feature is a fail — repair within the same style. Never substitute "text correct, ratio correct" for a style pass.
- When the user chose the source-aligned baseline, whether light paper, hand-drawn/paper-cut, organic shapes and illustrated icons are preserved, and whether it wrongly drifted into a dark SaaS dashboard.

When repairing, change only one major variable at a time: content, layout, style, ratio or reference-image role. State the failure point first, update the full prompt, then generate a new candidate. Never use code to add final text onto a bitmap or to alter the main composition.

## Output Format

```markdown
## Content and Risk
- Core conclusion:
- Target audience:
- Fact risk:
- Fact list:
- Missing items:

## Design Choice
- Layout:
- Style:
- Ratio:
- Rationale:

## Information Structure
1. ...

## Final Prompt
...

## Generation and Check
- Capability used:
- Result:
- Quality issues:
- Formal typesetting reminder:
```

## Safety and Accuracy

- Never output or copy tokens, cookies, API keys, AccessKeys or other credentials found in the input.
- For high-risk content such as medical, legal, financial or public safety material, preserve sources, timing and qualifiers before visualising; when reliable evidence is missing, stop generating misleading conclusions.
- Never add certification marks, media logos, celebrity endorsements, awards, sales volumes, rankings or performance numbers for decorative effect.

## References

Read these local files relative to this skill directory as needed.

### Read when needed

- `references/defaults-cheatsheet.md` (General Content Operations Infographic Design System — Default Baseline and Quic…) — No style specified? Use light cream paper + craft-handmade, layout by information relationship. Read for layout/style sl…
- `references/fact-gate.md` (General Content Operations Infographic Design System — Fact Gate and Visible-Tex…) — No invented history, growth or conversion rates, benchmarks or rankings; missing data means asking for real data or pend…
- `references/layout-and-style-cards.md` (Infographic Design System for Content Ops — Layout Cards, Style Cards, Combos) — Ten infographic layouts (bento grid, flow, comparison, matrix, funnel, dashboard) plus eight styles and recommended pair…
- `references/prompt-and-qa.md` (Universal Content Operations Infographic Design System — Prompt Assembly and Qua…) — Ratios, info density, final prompt assembly order, reference images, fact checks; read when writing final prompts or acc…
- `references/scope-and-layout-choice.md` (Universal Content Operations Infographic Design System — Task Boundaries, Conten…) — Infographic scope and exclusions, 7-question pre-generation analysis, fact risk tiers, structuring; read when starting t…
