---
title: "General Article and Feature Cover Design System — Aspect Ratios, Reference Images, Prompts, and QA"
summary: "Channel ratios and safe zones, reference image roles, protection limits, and the Prompt template; read when writing final prompts and QA."
---

# General Article and Feature Cover Design System — Aspect Ratios, Reference Images, Prompts, and QA

## 7. Channel Aspect Ratios and Safe Zones

| Ratio | Common use | Composition notes |
|---|---|---|
| 16:9 | Blogs, WeChat article hero images, website features, horizontal video covers | Split subject and title left/right; allow for centre cropping |
| 2.35:1 | Cinematic banners, wide feature pages | Copy must be shorter; keep the subject away from the edges |
| 4:3 | Editorial illustration, knowledge platforms, desktop content cards | Suits conceptual, typography, metaphor |
| 3:2 | Magazine-style article opener, photographic narrative | Suits scene and low-text covers |
| 1:1 | Social single image, feature entry card | Concentrate title and subject hierarchy; avoid multi-column horizontal layouts |
| 3:4 | Mobile portrait cover, knowledge feature entry | Stack the title vertically; reduce long horizontal text lines |

General rules:

- Keep roughly 40–60% breathing space; minimal covers may take more.
- Give the title zone a low-texture, high-contrast background; never let text sit on faces, products, key symbols, or busy edges.
- Keep a clearly generous margin between key subjects, titles, and the logo and the edge, and account for centre cropping across channels.
- Reserve position and size for the logo only; never let the image model fabricate or redraw an official wordmark.

## 8. Reference Image Roles

### 8.1 Optional Roles

| Role | Meaning | Execution |
|---|---|---|
| subject | User-authorized retention of the reference subject, product, or person's features | Use the real reference image in `image_to_image`; state in the prompt what to keep and what to change |
| composition | Inherit region proportions, visual centre of gravity, whitespace, and reading direction | Describe spatial relationships in text; do not copy specific content |
| palette | Inherit the relationships among primary, background, and accent colours | Extract colours and their usage ratios; ignore the original copy |
| style | Inherit line work, materials, lighting, and graphic language | Describe transferable traits; do not demand one-to-one replication |
| typography_character | Inherit typeface character, weight, size contrast, and alignment | Treat as visual direction only; set the actual text anew |

### 8.2 Reference Image Analysis

Extract: subject, compositional regions, visual centre of gravity, whitespace, primary and secondary colours, materials, line work, lighting, typeface character, decorative patterns, and what should be ignored. Every item must be specific enough to act on — for example "the right 35% is a low-texture warm beige title zone" rather than "premium, clean".

### 8.3 Protection Boundaries

- Do not copy the publication name, logo, copy, watermark, personal identity, protected characters, or distinctive brand assets from the reference image, unless the user owns them and explicitly requests approved assets.
- Replace "exactly the same" or "copy it verbatim" with transferable colour, composition, material, and typeface character; the output keeps a new subject and new content semantics.
- When the user asks only for colour scheme or style, do not carry the reference person, product, or copy into the result.
- When the reference image conflicts with the user's explicit text, the user's current explicit instructions and factual boundaries take precedence.

## 9. Prompt Assembly Template

Organize the final prompt in the following order and preserve it in full before invoking the image capability:

```text
Task: Generate a [ratio] article/feature cover for [channel].

Content context:
- Exact title: [original text]
- Core meaning: [one sentence]
- Audience: [who]
- Keywords: [only 3–6 words from the input]

Six-dimension settings:
- Type: [type and its compositional responsibility]
- Palette: [primary, background, and accent colours and how they relate]
- Rendering: [line work, materials, depth, and graphic language]
- Text: [none/title-only/title-subtitle/text-rich]
- Mood: [subtle/balanced/bold]
- Font: [typeface character; do not name unverifiable font files]

Composition:
- Hero visual: [object, position, share of area, viewpoint]
- Title safe zone: [position, area, background complexity, alignment]
- Reading order: [what to look at first, then what next]
- Crop safety: [edge margins and centre cropping]

Exact text:
- Title: [must be verbatim]
- Subtitle/author/date: [only when present in the input]

Reference image roles:
- Keep: [confirmed items among subject/composition/palette/style/typography_character]
- Ignore: [original copy, logo, watermark, unauthorized people or elements]

Negative constraints:
- Do not add titles, numbers, awards, certifications, rankings, logos, quotations, or brands.
- Do not show colour names, Hex values, design-dimension labels, or prompt instructions.
- Do not use tiny text, do not obscure the subject, do not copy unauthorized reference elements.

Quality goals:
- Recognizable as a thumbnail, clean title zone, clear hierarchy, accurate ratio, ample whitespace.
```

Formal text appearing in the image is still a candidate. Attach an accurate text transcript and layout notes in the reply so it can be re-laid out in professional software.

## 10. Quality Check and Single-Variable Rework

Check in order:

1. **Facts**: Can every title, number, person, logo, badge, and conclusion be traced back to the input?
2. **Title**: Is it the original characters, in the original language, with no added subtitle? Any error means the formal text is a FAIL.
3. **Hero visual**: Does it express the single core meaning instead of piling up generic icons?
4. **Composition**: Are the focal point, reading order, title zone, and edge safe zones clear?
5. **Ratio and cropping**: Will the subject and text be cut off by the channel?
6. **Reference boundaries**: Were only the confirmed dimensions inherited, and were people, logos, publication names, copy, or watermarks carried over by mistake?
7. **Style consistency**: Do line work, materials, icons, shadows, and colours belong to one visual system?
8. **Formal delivery boundaries**: Are an accurate text transcript, layout notes, and a re-layout reminder all provided?

Rework changes only one major variable at a time: content, Type, Palette, Rendering, Text, Mood, Font, ratio, or reference role. State the failure point, update the full prompt, then generate a new candidate; never patch text or core composition onto an old bitmap with code.
