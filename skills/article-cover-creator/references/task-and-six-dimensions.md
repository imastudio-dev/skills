---
title: "Article & Feature Cover Design System — Task Identification and Six-Dimension Selection"
summary: "Cover task boundaries and minimum inputs; the six design dimensions; read when choosing a cover design direction"
---

# Article & Feature Cover Design System — Task Identification and Six-Dimension Design Selection

## 1. Cover Task Identification and Input Analysis

### 1.1 When to Use This Knowledge

- Article covers, blog hero images, newsletter headers, WeChat official account article headers.
- Entry covers for columns, courses, reports, or content features.
- A single key visual for one piece of content, requiring a title area, a visual anchor, and a distribution ratio.

### 1.2 When Not to Use This Knowledge

| Request | Should move to |
|---|---|
| Multi-layer event information such as date, price, registration, QR code, sponsors, coupons | Event poster / KV |
| Multiple knowledge modules, steps, metrics, or comparisons packed into one image | Infographic |
| Splitting one piece of content into 3–10 consecutive images | Social media card series |
| Multi-screen product selling points, specs, scenes, and SKU displays | E-commerce product detail page |
| Requires calculation, coordinates, error bars, or precise data encoding | Data analysis / charting tools |
| Compression, cropping, or format conversion | Image processing tools |
| Only changing the title or the Markdown structure | Text editing capability |

### 1.3 Minimum Inputs

Before generating, establish at least:

1. **Content topic**: which article or feature the cover corresponds to.
2. **Exact title**: if a text-bearing cover is chosen, the title must be provided by the user or the source.
3. **Single core message**: what the reader should understand after seeing the key visual.
4. **Audience and channel**: who sees it and where it is displayed.
5. **Ratio**: specified by the user or chosen per channel.
6. **Reference image role**: when reference images exist, state which dimensions they control — subject, composition, color scheme, style, or typeface character.

If the title is missing but the user accepts a text-free cover, proceed with `text=none`; if the core topic is missing, do not patch it with decorative words to fake a cover concept.

### 1.4 Analysis Checklist

- Article type: technical, business, opinion, interview, education, narrative, lifestyle, history, entertainment, etc.
- Core argument and emotion: explain, inspire, contemplate, announce, warn, warm, dramatize, etc.
- Subject to visualize: person, scene, object, system, abstract relationship, or visual metaphor.
- Must be preserved verbatim: title, proper nouns, numbers, issue numbers, author, date.
- Must not be added: facts, badges, logos, people, brands, quotes, or implied outcomes.
- Channel constraints: ratio, cropping, safe areas, thumbnail legibility, and mobile readability.

## 2. Six Design Dimensions

Each dimension answers a different question; do not treat style as one vague catch-all term:

| Dimension | Decision question | Options |
|---|---|---|
| Type | What composition logic carries the information | hero, conceptual, typography, metaphor, scene, minimal |
| Palette | What tone the color conveys | warm, elegant, cool, dark, earth, vivid, pastel, mono, retro, duotone, macaron |
| Rendering | What texture the image is rendered with | flat-vector, hand-drawn, painterly, digital, pixel, chalk, screen-print |
| Text | How much text the image carries | none, title-only, title-subtitle, text-rich |
| Mood | How strong the emotion and visual weight are | subtle, balanced, bold |
| Font | What typeface character the title area presents | clean, handwritten, serif, display |

Dimensions combine freely, but compatibility must be checked. Font character only describes a visual direction for the image model or a formal typesetter; it does not mean the model can reliably generate a specific typeface.

A named style preset is not a seventh composition type; it is a bundled constraint on Palette, Rendering, Mood, Font, and visual fingerprint. `style_preset=blueprint` must not be read as an ordinary flowchart under `cover_type=conceptual`; it must also satisfy the engineering paper, fine grid, and drafting-line invariants of `style-card: blueprint`.

## 3. Six Composition Types

### 3.1 Hero

**Applies to**: product launches, major feature launches, major announcements, content led by a person or a core object.

- The key visual takes about 60–70%, establishing a single strong focal point.
- Place the title in a clearly quiet area; never across a heavily textured subject.
- Avoid automatically turning an ordinary article into a promotional ad; use `bold` with caution when there is no launch or announcement tone.

### 3.2 Conceptual

**Applies to**: technology, methodology, systems, frameworks, abstract concepts, and knowledge features.

- Explain the concept with simplified structures, abstract shapes, and core objects; do not fabricate precise architecture or data diagrams.
- Keep clear zones and one primary visual relationship; do not stuff in multiple infographic modules.
- Pairs well with `flat-vector` or `digital`; prioritize preserving a title safe area.

### 3.3 Typography

**Applies to**: opinion, commentary, quotable lines, and covers where the title itself is the main content being circulated.

- The title takes about 40% of the frame or becomes the largest visual anchor.
- Use only the exact title; decorative elements stay subordinate, and no subtitles or quotes are added.
- Formal delivery requires re-typesetting. At the model generation stage you may use a text-free background and supply the typeset layout separately.

### 3.4 Metaphor

**Applies to**: philosophy, growth, transformation, relationships, and abstract themes that are hard to draw directly.

- Choose one concrete object or scene to carry the abstract meaning, such as a bridge, door, seed, mirror, or path.
- State the metaphor mapping explicitly in the prompt so the metaphor is not rendered as a literal scene unrelated to the body text.
- Do not use multiple paragraphs of body copy or fabricated result labels.

### 3.5 Scene

**Applies to**: people stories, travel, lifestyle, interviews, and narratives with a sense of time or place.

- Build mood through environment, lighting, posture, and shot framing.
- Character identity, clothing, and scene details may come only from the input or the reference images; do not invent celebrities or brands.
- Keep the title minimal, and the background must reserve a low-texture area for text.

### 3.6 Minimal

**Applies to**: focus, zen, a single core concept, and features that need strong negative space.

- Keep only one main element, with about 60% or more negative space.
- Suits `none` or `title-only`; incompatible with `text-rich` and with an overly strong `bold`.
- Minimalism is not missing information: the core object and the title hierarchy must still be clear.

## 4. Eleven Palettes

Color values are rendering guidance only; the prompt must state “do not display color names, hex values, or role labels as text in the image”.

| Palette | Visual fingerprint | Suits | Main risk |
|---|---|---|---|
| warm | cream base, warm orange, golden yellow, terracotta, deep brown | people stories, community, lifestyle, growth | do not over-orange or drift into festive promotion |
| elegant | warm beige, soft coral, gray-teal, dusty pink, a little gold-bronze | business, opinion, editorial, professional features | gold as accent only; do not manufacture luxury symbols automatically |
| cool | light gray / warm white base, engineering blue, navy, cyan, a little amber | technology, systems, APIs, data topics | do not render a concept cover as a fabricated precise dashboard |
| dark | black / deep purple base, electric purple, cyan-blue, magenta, white highlights | entertainment, cinematic, night scenes, games | use only when the content or the user clearly needs it; do not equate professional with dark tech by default |
| earth | sand beige, forest green, sage, earth brown, sky blue | nature, health, travel, sustainability | avoid unfounded eco-certification implications |
| vivid | high-saturation red, green, blue, orange, yellow, and dynamic color blocks | launches, games, high-spread features | high energy does not license invented promotions, rankings, or badges |
| pastel | white / light cream base, pink, mint, lavender, light blue | children, soft, creative, beginner content | avoid infantilizing serious topics |
| mono | black, white, gray plus one content-related accent color | minimal, focus, philosophy, clean design | must retain enough contrast and an identity anchor |
| retro | cream paper, coral, mint, mustard, wine red, aged-paper texture | history, retrospectives, culture, nostalgia | decoration must not fabricate historical eras or archival authenticity |
| duotone | pick one dominant two-color pair, high contrast, silhouettes, halftone transitions | film, music, cultural commentary, dramatic features | the two colors must dominate; a third color only as a very small accent |
| macaron | warm cream paper, sky blue, mint, lavender, peach, coral accents | education, courses, knowledge explainers, beginner features | stay friendly without turning a knowledge feature into a toddler cartoon |

## 5. Seven Renderings

| Rendering | Lines and texture | Suits | Avoid or use with caution |
|---|---|---|---|
| flat-vector | even outlines, flat color fills, geometric simplification, no complex texture | technology, education, modern editorial, concept covers | do not add realistic shadows, photographic texture, or mixed brushwork |
| hand-drawn | organic jittery lines, paper grain, casual marks, light hatching | people, knowledge, warmth, personal expression | do not pair with `clean` font character as the first choice; avoid messy scribbles |
| painterly | watercolor/painting brushwork, soft edges, washes, paper grain, airy feel | travel, life, narrative, emotion | unsuitable for technical concept images that demand precise structure |
| digital | precise edges, restrained gradients, soft shadows, modern layering | business, SaaS, editorial, concept | do not auto-generate UI cards, charts, or nonexistent metrics |
| pixel | pixel grid, limited palette, no anti-aliasing, blocky layering | games, retro tech, 8-bit themes | unsuitable for minimal, refined luxury, or long titles |
| chalk | blackboard, chalk grain, erased marks, classroom doodles | tutorials, education, classroom features | unsuitable for scene, minimal, and strict corporate visuals |
| screen-print | flat color blocks, halftone dots, misregistration, paper grain, negative shapes | cultural commentary, film, music, strong opinion | no gradients or realistic detail; keep to 2–5 colors |

## 6. Automatic Selection and Compatibility

### 6.1 Content Signal Mapping

| Content signal | Type | Palette | Rendering | Mood | Font |
|---|---|---|---|---|---|
| technology, architecture, systems, APIs | conceptual | cool | flat-vector / digital | subtle / balanced | clean |
| business, opinion, thought leadership | typography / conceptual | elegant | digital / flat-vector | subtle | serif / clean |
| education, tutorials, courses, beginner | conceptual | macaron | hand-drawn / flat-vector / chalk | balanced | handwritten / clean |
| people, interviews, community, growth | scene / metaphor | warm | hand-drawn / painterly | subtle / balanced | handwritten |
| nature, travel, health, sustainability | scene | earth | painterly / hand-drawn | subtle / balanced | handwritten / serif |
| history, classics, cultural retrospectives | scene / typography | retro | hand-drawn / digital / screen-print | subtle / balanced | serif / display |
| film, music, cultural commentary | hero / typography | duotone / dark | screen-print / digital | balanced / bold | display / serif |
| games, 8-bit, retro tech | hero | vivid / retro | pixel | balanced / bold | display |
| focus, core, philosophy | minimal / metaphor | mono | flat-vector / digital | subtle | clean / serif |

When there is no clear content signal, use the conservative default: `conceptual + elegant + digital + title-only + balanced + clean`, and present it as a suggestion pending confirmation, not as user authorization.

### 6.2 Hard Compatibility Hints

- `scene × flat-vector`, `minimal × pixel/chalk`, `metaphor × pixel` are generally not preferred.
- `text-rich` is unsuitable for `metaphor`, `scene`, `minimal`; large amounts of text should move to an infographic, a poster, or a separate text layer.
- `clean` font character pairs first with `flat-vector`, `digital`; `handwritten` pairs first with `hand-drawn`, `painterly`, `chalk`.
- `duotone` favors `screen-print`; avoid `hand-drawn`, `painterly`, `pixel`, `chalk`.
- `pastel` avoids `screen-print`; `earth` avoids `pixel` and `chalk`.
- `minimal` does not use `bold`; `conceptual`, `metaphor`, `scene` default to `subtle/balanced`.

### 6.3 Recommend Three Directions

Always give three genuinely different directions:

1. **Content-faithful first choice**: best matches the article type, core message, and channel.
2. **Distribution alternative**: change Type, Mood, or Rendering to improve thumbnail legibility or emotional intensity.
3. **Low-text conservative option**: `none` or `title-only`, strengthening safe areas and post-production typesetting, reducing garbled-text and crowding risk.

Each direction must list the six-dimension settings, ratio, key visual, title area, and main trade-offs — not just a style name.
