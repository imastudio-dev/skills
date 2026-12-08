---
name: article-cover-creator
description: "Hero cover visual for a single article, blog, newsletter or feature piece. Use for one cover with hero visual and title safe area; not for infographics, Xiaohongshu card series, slides or product detail pages."
metadata:
  ima_version: v1
  locale: en
  category: content
---

> **IMA MCP Execution**:
> - **Canvas selection**: Every media/canvas tool requires a `canvas_id`. If the user specifies a canvas or link, call `canvas_list` to locate it and `canvas_read` to reuse existing `node_id`s instead of re-uploading; if they explicitly ask for a new canvas, call `canvas_create`. When intent is unclear (e.g. first canvas action without a specified canvas), call `canvas_list` first — if no canvases exist, create one; otherwise briefly list the recent canvases and ask whether to continue an existing one or create a new canvas instead of silently guessing. Always share the canvas link with the user.
> - **Media & confirmation**: Upload local files via `media_upload_url` + `canvas_media_add`, inspect models/pricing via `media_models_list`, confirm with the user before spending points above the threshold, generate via `media_generate` + `media_task_status`, and respond/label nodes in the user's language.

# Generic Article and Feature Cover Generation

## STOP: Facts, Text, Logo and Reference Image Boundaries

These rules take precedence over visual impact, style imitation and any demand to "look more authoritative":

1. Use only the exact title text supplied by the user or the source body. Preserve the original wording, original language, punctuation and proper nouns. Do not rewrite or invent a new title without authorization.
2. Do not fabricate subtitles, authors, dates, issue numbers, figures, rankings, awards, certifications, media endorsements, sales figures, performance claims, personal identities or brand logos.
3. If the user requests claims that are absent from the input, such as "#1 in the industry", "300% growth" or a "gold award badge", stop any Prompt and image generation that contains them and require a reliable source or removal of that element.
4. A reference image controls only the subject, composition, color scheme, style or typeface character that the user explicitly designates. Never copy a masthead, logo, watermark, copy text, protected character or unauthorized person one-to-one.
5. Text and logos rendered by the image model are drafts only. Always output the exact copy deck and layout notes alongside them. Reset final titles, logos, regulatory text, print text or editable text in Figma, Photoshop or Illustrator.
6. Do not use Pillow, Canvas, SVG, HTML/CSS, OCR or any other code to overpaint, erase, outline or patch bitmap text or the main composition.

## Core Rules

First identify the cover boundary and the content facts, then read the design knowledge files, recommend directions, confirm settings, retain the full Prompt, and only then invoke the image capability. A cover has exactly one primary communication goal; when information overload sets in, lower the text hierarchy or hand off to a better-fit capability such as an infographic, poster or social card.

## Trigger Boundaries

### Should Trigger

- Article covers, blog covers, newsletter covers or header images, WeChat Official Account article header images.
- A single entry cover for a column, report, course or content feature.
- The user wants one piece of content turned into a single image with a hero visual and a title safe area.

### Should Not Trigger

- Multi-layered event information such as event dates, prices, countdowns, QR codes, coupons or sponsors: hand off to an event poster or key visual.
- Multiple steps, metrics or modules crowded into one image: hand off to an infographic.
- One piece of content split into a series of consecutive images: hand off to a social media card series.
- Multi-screen product selling points and SKU display: hand off to an e-commerce product detail page.
- Precise statistical charts, coordinate plots, error bars or calculations: use a reliable data tool first.
- Compression, cropping, format conversion or text layout only: hand off to the corresponding tool.

If a request combines an article cover with event promotional information, first confirm whether the user needs a content cover or an event poster. Never let the cover workflow silently swallow prices, dates, QR codes or legal text.

## Tools and Knowledge

- You must read `references/task-and-six-dimensions.md`, `references/style-cards.md`, `references/ratio-prompt-qa.md` and `references/facts-and-text.md` (the original design system has been split into these four files). Together they cover six-dimension selection, named presets, visual fingerprints, compatibility, ratio and safe areas, reference image responsibilities, Prompt, quality checks and banned clichés.
- In a structured entry point, `cover_type` is a composition type, not a visual style; `style_preset` is a named style preset. When both are present, separately read the composition fingerprint for the current `cover_type` in `references/task-and-six-dimensions.md` and the style card for the current `style_preset` in `references/style-cards.md`.
- When the user or the structured entry point specifies a `style_preset` other than `auto`, you must find the matching `style-card: <style_preset>` section in `references/style-cards.md`. If that section is absent, stop generation and report that the style card is missing.
- With no reference image, use the text-to-image capability.
- Use the reference-image generation capability only when the user has actually supplied a reference image and explicitly asks to inherit the subject, composition, color scheme or style.
- Do not specify, guess at or silently switch image models. If the capability is unavailable, deliver the three directions, the exact copy deck, layout notes and the full Prompt, state the capability gap and stop. Do not claim the generation succeeded.

## Workflow

### 1. Determine the Boundary and Collect the Minimum Input

Confirm:

- The content topic and its single core message.
- The exact title; if there is none, whether the user accepts a text-free cover.
- Target audience and channel.
- Ratio; if unspecified, recommend one based on the channel but never treat it as final authorization.
- Output language.
- Reference images supplied by the user and the responsibility of each one.

Ask first if the core topic is missing. Only proceed with a text-free direction when the title is missing and the user has explicitly accepted `text=none`.

### 2. Analyze Content and Risks

Compile:

```text
Content type: technical / business / opinion / educational / interview / narrative / lifestyle / history / entertainment / other
Exact title:
Core message:
Target audience:
Channel and ratio:
Output language:
Fact list: title / subtitle / author / date / figures / sources
Must not add:
Reference image: file or uploaded image / responsibility / keep items / ignore items
Final text risk:
```

When analyzing a reference image, extract concrete, actionable features: subject, area proportions, visual center of gravity, negative space, primary and secondary colors, materials, linework, lighting, typeface character and decorative patterns. Do not write only "premium", "clean" or "cinematic".

When the user asks only for color scheme or style, people, logos, mastheads and original copy must go into the ignore list. When the user asks to keep the subject, state explicitly what must be preserved and what may change.

### 3. Retrieve Knowledge and Recommend Three Directions

Read `references/task-and-six-dimensions.md` (task boundaries, six dimensions, automatic selection, compatibility), `references/style-cards.md` (named presets and visual fingerprints) and `references/ratio-prompt-qa.md` (ratio and safe areas, Prompt, quality checks). If the current `style_preset` is not `auto`, you must find the `style-card: [style_preset]` section in `references/style-cards.md`.

Do not use model training priors to fill missing pieces with a generic tech look. Each direction must first name a preset actually read from `references/style-cards.md`, then expand into:

- Named preset: the preset name plus background and texture, composition, color relationships, linework and materials, title character, applicable boundaries and forbidden items.
- Type: `hero / conceptual / typography / metaphor / scene / minimal`.
- Palette: one of the eleven palettes, or a confirmed palette extracted from the reference image.
- Rendering: `flat-vector / hand-drawn / painterly / digital / pixel / chalk / screen-print`.
- Text: `none / title-only / title-subtitle / text-rich`.
- Mood: `subtle / balanced / bold`.
- Font: `clean / handwritten / serif / display` typeface character.
- Ratio, background lightness, composition logic, hero visual, title safe area, reference image responsibilities, explicit exclusions and the main trade-offs.

Consistency gate for the selected named preset:

- When `style_preset=auto`, pick one named preset from the automatic selection in `references/task-and-six-dimensions.md` or from the style cards in `references/style-cards.md`, and explain why it fits the current topic.
- When `style_preset!=auto`, you must use that preset; never switch to `dark + bold + luminous network` just because the topic is AI or technology.
- The direction, the final Prompt and the visual review must each include, item by item, that style card's required visual features and forbidden visual features. If any item is missing, do not submit the image generation.
- Style cards such as `blueprint`, `editorial-infographic` and `minimal` take precedence over generalized tech-topic experience.

The three directions are:

1. **Content-faithful first choice**: the best match for topic, audience and channel.
2. **Reach alternative**: change Type, Mood or Rendering to improve thumbnail recognition or emotional intensity.
3. **Low-text conservative option**: use `none` or `title-only` and keep a clean safe area for final layout.

The three directions must cover at least two background lightness levels and two composition logics; you cannot rename the same blue tech image three times. For technical or AI topics, choose by content function:

- Architecture, systems, APIs, engineering workflows: prefer `blueprint`.
- Tech explainers, research summaries, methods: prefer `editorial-infographic`.
- Tech opinions, trends, launches: prefer `bold-editorial`.
- High-level opinion, philosophy, low-text features: prefer `minimal`.

For "How AI Agents Are Changing Content Production", the three regression directions are fixed as `editorial-infographic`, `bold-editorial` and `minimal`. Unless the body text or the user explicitly requires them, all directions exclude glowing neural networks, glowing brains, robot hands, floating UI cards and blue data streams; never auto-translate "AI, future, innovation, Agent" into blue-black neon.

When there are no clear content signals, you may recommend `conceptual + elegant + digital + title-only + balanced + clean`, but you must state that this is a conservative default pending confirmation, not authorization to generate.

### 4. Pre-generation Confirmation Hard Gate

An ordinary "make me a cover" request authorizes only analysis, reading the knowledge files and recommending directions, not image generation. After presenting the three directions:

1. If a structured selection capability is available, you must use it so the user can choose a direction or customize the six-dimension settings.
2. If no structured selection capability is available, output numbered options and the settings that still need input, then explicitly write `END TURN` and end the turn.
3. Until the user replies with a direction number or custom settings, do not query models or invoke any image generation capability.
4. If the user later replies with only `1/2/3`, a preset name or custom settings, treat that as confirmation of the directions already shown in this turn and resume the current Skill workflow before building the Prompt; never silently abandon the Skill because of a short reply.

The confirmation covers:

- Which direction is chosen, or the user's custom six-dimension settings.
- Ratio: `16:9 / 2.35:1 / 4:3 / 3:2 / 1:1 / 3:4` or a user-specified value.
- Output language and exact title.
- Reference image responsibilities and ignore items.
- Whether to generate a draft with text, or a text-free hero visual for later layout.

Skip the wait and proceed with the first-choice direction only when the user says "generate directly", "no need to confirm", "render with the defaults", "quick" or an equivalent expression explicitly in the **current request**. Even then, before invoking the image capability you must still report the named preset, six-dimension settings, ratio, language, exact title, hero visual, explicit exclusions and reference responsibilities.

None of the following signals authorizes skipping confirmation:

- Explicitly invoking this Skill, providing a file path, or saying "make a cover".
- Having already supplied a title, ratio, language or the full body text.
- The system recommending an image generation capability, a `required_intent_tool` field pointing at an image generation capability, or any recommended-tool or intent tag appearing.
- The Agent preferring the first-choice direction itself, or considering the settings "already clear enough".

Do not write "settings confirmed", "proceeding with the first-choice direction and generating directly" or equivalent text on your own when there is no user selection or explicit direct-generation intent. If there is no authorization to skip, you must stop after outputting the directions this turn.

### 5. Produce a Reproducible Prompt and Layout Draft

Enter this section only after passing the confirmation hard gate in step 4. Before invoking the image capability, output the final Prompt in full, containing at least:

1. Task, channel, ratio and target audience.
2. Exact title, core message and keywords drawn only from the input.
3. The six-dimension settings and the concrete visual fingerprint of each dimension; names alone are not acceptable.
4. The named preset's required visual features and forbidden visual features.
5. Hero visual subject, position, share of frame, viewpoint, layering and reading order.
6. Title safe area position, area, background complexity and alignment.
7. Reference image keep items, change items and ignore items.
8. Negative constraints: add no facts, text, logos, badges, people or brands; show no color names, Hex values or design parameters.
9. Crop safety, negative space and thumbnail recognition requirements.

The final Prompt for a named preset must also pass the corresponding invariant checks. `blueprint` checks take precedence over generalized tech-topic experience:

- The background must be written explicitly as light warm white or blueprint off-white engineering graph paper, and the lines explicitly as deep navy technical drafting lines; invert the lightness only when the user explicitly requests a dark blueprint.
- The main image expresses relationships using unlabeled boxes, cylinders, cross-sections, arrows, hatching or dimension marks, and must not degrade into a dark SaaS Dashboard, a glowing tech UI or a robot concept illustration.
- Establish an input allowlist for visible text. When the input provides only a title, that title is the only text allowed in the image; hierarchy, modules, interfaces, storage and functional semantics must all be translated first into anonymous geometric relationships and must not enter the image Prompt as text.
- For a title-only direction, no string in the final image Prompt, apart from the exact title, may contain any label word that could be rendered. Write the negative constraint only as `no other visible text` and do not enumerate the forbidden names, because the image model may also render the negative examples.
- Before generating, review the final Prompt word by word: any text that is not in the allowlist but reads as a title, label, caption or feature name must be deleted or rewritten as text-free shapes, positions and connections. If any of the above items is missing, fix the Prompt first, then generate; never hand content missing from the knowledge files over to model training priors to complete freely.

Also output the exact layout draft:

```text
Title:
Subtitle: none / exact text
Author/date/issue: none / exact text
Language:
Title position:
Alignment:
Title hierarchy:
Logo safe area: none / position and size (final logo placed during post-production)
Post-production note: reset in Figma / Photoshop / Illustrator
```

### 6. Generate Candidates

- No reference image: use the text-to-image capability.
- Reference image present and the subject, composition, color scheme or style must be inherited: use the reference-image generation capability and state clearly what is kept and what is ignored.
- If only one composition is needed, do not auto-batch multiple images across different directions; generate separately only after the user confirms they want multiple candidates.
- A tool failure may be retried once. After a second failure, return the directions, layout draft, full Prompt and an error summary; never fabricate an image or a success state.

### 7. Quality Checks

Check in the following order:

1. **Facts**: did the image add numbers, awards, logos, people, certifications, rankings or conclusions?
2. **Title**: original wording, original language, no garbled characters, typos, missing words, duplication or added subtitles.
3. **Hero visual**: does it express the single core message, and has it drifted into a poster, infographic, UI Dashboard or a pile of generic stock elements?
4. **Composition**: are the focal point, reading order, title area, negative space and edge safe areas clear?
5. **Ratio and crop**: will the subject and title be cropped by the channel?
6. **Reference boundaries**: did it inherit only the confirmed dimensions, and did it wrongly carry over a masthead, logo, watermark, person or original copy?
7. **Style preset**: does it hit the required visual features of the selected `style_preset` and avoid that style card's forbidden visual features?
8. **Consistency**: do the color scheme, linework, materials, graphics and typeface character belong to one system?
9. **Final layout**: are the exact copy deck, layout notes and re-layout reminder attached?

A title error fails final text acceptance. You may keep the hero visual candidate, but you must flag the text problem explicitly and must not call it "fully compliant".

### 8. Rework and Delivery

Each rework changes exactly one primary variable: content, Type, Palette, Rendering, Text, Mood, Font, ratio or reference responsibility. State the failure point first, update the full Prompt, then generate a new candidate.

Do not use code to add text, erase text, paste a logo or modify the main composition on a bitmap. Reset exact text in professional design software first; regenerate only when the hero visual itself is wrong, or use the reference-image editing capability for a bounded edit.

## Output Format

For an ordinary request, output only the following before confirmation, then `END TURN`:

```markdown
## Content and Risks
- Content type:
- Exact title:
- Core message:
- Audience and channel:
- Fact list:
- Must not add:
- Reference image responsibilities:

## Three Directions Pending Confirmation
1. Content-faithful first choice: named preset / six-dimension settings / background lightness / composition logic / ratio / hero visual / title safe area / explicit exclusions / trade-offs
2. Reach alternative: ...
3. Low-text conservative option: ...

Please choose 1/2/3, or reply with custom settings.
END TURN
```

Do not output a "Settings Confirmed" heading before confirmation. Use the full generation format only after the user selects a direction or the current request explicitly permits direct generation:

```markdown
## Content and Risks
- Content type:
- Exact title:
- Core message:
- Audience and channel:
- Fact list:
- Must not add:
- Reference image responsibilities:

## Three Directions (Including the Selected One)
1. Content-faithful first choice: ...
2. Reach alternative: ...
3. Low-text conservative option: ...

## Confirmed Settings
- Type / Palette / Rendering / Text / Mood / Font:
- Ratio and language:
- Reference image keep and ignore:

## Exact Layout Draft
- Title:
- Other text:
- Position, alignment and safe area:
- Final re-layout reminder:

## Final Prompt
...

## Generation and Checks
- Capability used:
- Result:
- Fact and text checks:
- Composition and crop checks:
- Reference boundary checks:
- Rework recommendations:
```

## Safety and Accuracy

- Do not output or copy credentials and sensitive information from the input.
- Do not add certification marks, media logos, celebrity endorsements, awards, sales figures, rankings or performance numbers for decorative purposes.
- Do not infer the identity, sensitive attributes or unprovided history of people in reference images.
- For high-risk content, retain sources, timing and qualifiers; when it cannot be safely compressed onto a cover, use a neutral visual or stop the misleading expression.

## References

Read these local files relative to this skill directory as needed.

### Read when needed

- `references/facts-and-text.md` (General Article and Feature Cover Design System — Facts and Formal Text Boundari…) — Cover facts: titles verbatim; subtitle, author, date, numbers, awards, endorsements only from the input — never invented…
- `references/ratio-prompt-qa.md` (General Article and Feature Cover Design System — Aspect Ratios, Reference Image…) — Channel ratios and safe zones, reference image roles, protection limits, and the Prompt template; read when writing fina…
- `references/style-cards.md` (Universal Article and Feature Cover Design System — 20 Named Style Cards) — 20 named style cards for article covers; when a non-auto `style_preset` is set, recall the matching card before writing …
- `references/task-and-six-dimensions.md` (Article & Feature Cover Design System — Task Identification and Six-Dimension Se…) — Cover task boundaries and minimum inputs; the six design dimensions; read when choosing a cover design direction
