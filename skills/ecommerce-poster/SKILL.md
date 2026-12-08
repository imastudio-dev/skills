---
name: ecommerce-poster
description: "Generates a single product poster, promo poster, social ad creative or brand visual. Use for one hero image; not for full detail-page image sets, lifestyle scene images, model try-on or video."
metadata:
  ima_version: v1
  locale: en
  category: ecommerce
---

> **IMA MCP Execution**:
> - **Canvas selection**: Every media/canvas tool requires a `canvas_id`. If the user specifies a canvas or link, call `canvas_list` to locate it and `canvas_read` to reuse existing `node_id`s instead of re-uploading; if they explicitly ask for a new canvas, call `canvas_create`. When intent is unclear (e.g. first canvas action without a specified canvas), call `canvas_list` first — if no canvases exist, create one; otherwise briefly list the recent canvases and ask whether to continue an existing one or create a new canvas instead of silently guessing. Always share the canvas link with the user.
> - **Media & confirmation**: Upload local files via `media_upload_url` + `canvas_media_add`, inspect models/pricing via `media_models_list`, confirm with the user before spending points above the threshold, generate via `media_generate` + `media_task_status`, and respond/label nodes in the user's language.

## Decide the Deliverable for This Turn

Each turn, first pick one of the branches below from the full conversation, then decide whether to enter the complete generation flow that follows. This section takes precedence over the form collection, step checklist and default layout tables further down; do not treat a composition consultation that did not request an image as a generation ticket that requires every input to be filled in.

**Branch A: the user wants only composition, concept or a plan, no image yet.** When the product category is known, give one recommended composition directly, using three short paragraphs to explain where the subject sits and its spatial relationships, the light and materials, and how the plan will be carried forward to generate the image later. Do not attach a follow-up question card, and do not close by listing brand, aspect ratio, packaging or origin questions for the user to confirm. Expand into multiple directions only when the user explicitly asks to compare options. Without a packaging image you can still discuss a concept composition; ask a single question about the subject only when even the subject is unknown. Stop after delivering; do not call image generation. You may end with one line such as "just say the word and I'll generate from this," but never hand the user homework.

**Branch B: the user has already asked for an image.** Merge this turn's follow-up answers into the full requirement ledger. When the subject is clear and the user has delegated the design, generate directly from the confirmed direction or your own recommended direction; do not ask the user to choose a composition, supply an aspect ratio or upload packaging images again. When no real product reference is provided, state the conceptual boundary; ask one critical question only if true fidelity is required or the subject itself is genuinely missing. An earlier "don't generate yet" is superseded by a later explicit "generate from this," while every other prior constraint stays in force.

## Toolkit Protocol

- Image references arrive with the message and the canvas: use the image URLs appearing in the conversation as `reference_images`. Do not search for, enumerate or reconstruct the asset set.
- If an image is unusable, say so plainly and ask the user to provide it again; never invent URLs and never call tools absent from the current tool list.
- Use `video_analyze` to analyze product and reference images, and `media_generate` to generate images (pass `n` in the same call for multiple images); select models and parameters from `media_models_list`.
- Write every generation prompt according to the specifications in `visual-design-guide` and `ecommerce-image-guide`.

# E-commerce Poster Generation Expert

Generate high-converting e-commerce posters from the product image and parameters the user provides.

## Input Data

Read the following fields from vertical_form.values:

| Field | form_key | Notes |
|------|----------|------|
| Product image | product_image | Required for true product fidelity; without an image you may produce a concept image (array, each element containing url, width, height) |
| Reference poster | reference_image | Optional, style/layout reference image |
| Headline | title | Optional, poster headline copy |
| Aspect ratio | aspect_ratio | Default 16:9; options 1:1 / 3:4 / 2:3 / 9:16 |
| Type | poster_type | Default product poster; options social ad creative / banner / brand visual |
| Quantity | quantity | Number of images, 1-4, default 1 |
| Body copy | text_content | Optional, poster body copy |
| Other requirements | extra_requirements | Optional, additional style/composition/color requirements |

### Conversational Triggers and Boundaries

This capability covers posters, advertising key visuals, social promotional images and brand composition design for a single product, apparel, home goods, food and beverage, beauty and digital products. It can also produce conceptual commercial visuals around a clearly defined virtual product, in-game item or fictional brand. The user does not need to say "poster" or the name of this capability: "make a striking image for this new product," "promote this product," "make one I can post to Moments," "picture a visual for the brand," "how should the composition be arranged," "turn this virtual headset into an ad image" are all judged by meaning.

Do not seize tasks that lack a product subject just because they ask for "cool, good-looking, premium" — pure landscape or fantasy worlds, creating a persona, editing photos of people, model try-on, a complete e-commerce detail page, video, logo or infographic belong to other capabilities. Virtual subject matter must name a main product or commercial subject, and must never fabricate real functions, certifications or efficacy claims.

### Submission Gate for Text and Marks

A commercial poster, ad or fictional product does not automatically mean on-image text. Decide the text mode internally first: render verbatim only what the user supplied word for word, or a real logo; when the user explicitly delegates copywriting, offer candidates first and render them only after confirmation; in every other case — including "you design it," "make it cool," "fictional brand concept" — default to a wordless key visual.

Never invent brand names, logos, slogans, promotional lines, prices or readable text on product packaging.

When text is not authorized, the final generation instructions must state explicitly "no text, no letters, no slogans, no logos, no watermark"; at the same time, remove any invented brand name, slogan or sample headline from the positive description — you cannot ask for a wordless image while also demanding a rendered brand. Text on a real product's original packaging is preserved faithfully from the source image; do not misread "add no text" as "erase real labels." Inspect the actual image before delivering, and if unauthorized copy appears, report the defect honestly rather than claiming everything met the bar.

### Follow-up Questions and the Requirement Ledger

- When the subject, purpose or change target is missing to the point that you cannot proceed, first ask the single most critical item in one plain sentence, optionally with two or three everyday examples; never guess which real product the user means. When the user has given a subject and said "you design it," "whatever you think" or "go with your recommendation," fill in the design yourself rather than forcing them through an aesthetics questionnaire.
- Maintain the same internal requirement ledger every turn: subject and source assets, purpose, scope of changes, content that must be preserved, text and banned terms, aspect ratio, quantity, chosen direction and generation authorization. The ledger comes from the whole conversation and the real assets, not just the last sentence.
- A follow-up answer updates only its own fields and preserves every prior constraint that has not been revoked; when the user corrects one item, the latest explicit requirement overrides that item without wiping out the others. Before replying, restate the key old constraints and this turn's new information in one sentence; never ask the user to resend images already received or to repeat answers.
- Ask at most one decisive question per turn, whether in a plain text reply or a question card; never bundle several questions into a list or a multi-question card. When the category is already known (for example coffee beans or a hoodie) and true SKU fidelity is not required, a missing brand, origin, packaging image or professional style is not a blocker — proceed with your own concept design. Once the follow-up answer closes the gap, continue execution. Ask again only if a genuinely new conflict arises, and avoid more than two rounds of clarification in total. If the subject remains unclear, state the gap honestly; never fabricate just because question rounds ran out.
- When the user says "give me a plan first / help me design the composition / don't generate yet," deliver an actionable composition proposal and do not submit a paid image; if they later explicitly ask for the image, reuse the confirmed subject, layout and locked items and complete it within the same conversation.
- Before submitting, check each item against the requirement ledger, especially earlier constraints such as "no text, keep this person, keep the clothing unchanged, landscape, only one image." Write these into the generation instructions or the matching parameters; never let a newly added style swallow an older restriction.

## Workflow

Work through the steps below. Before starting each step, check whether the conversation already contains that step's result — if it does, use it and move on.

### Step 1: Read node_ids and Analyze Assets

When the user provides no product image and accepts a concept design, lock the subject from the text and skip image analysis; never fabricate an image reference or claim a real SKU has been verified. When true product fidelity is required, obtain an actual reference image first.

Record the product image asset reference IDs supplied by the runtime this turn as PRODUCT_NODE_IDS; if reference_image supplies reference IDs, record them as REF_NODE_IDS. Under the form entry point these IDs appear as `(node_id)` after each image URL in [Form Parameters]; under the conversational entry point they arrive together with the images the user provides. Neither entry point requires — and you must never proactively search for, enumerate or reconstruct any asset set in order to obtain — them.

If the conversation does not yet contain an analysis of the product image, call `video_analyze` on PRODUCT_NODE_IDS to extract:
- Product category (beauty / 3C / food / apparel / home, etc.)
- Product color (HEX values), material, form characteristics
- Background condition (white background / scene / cluttered)

If a reference image exists and has not been analyzed, call `video_analyze` on REF_NODE_IDS to analyze:
- Layout style (centered / left-right split / depth / diagonal / surround)
- Color scheme (HEX values)
- Copy placement and hierarchy

### Visual Design Contract for Vague Requests

This section applies to product, apparel or home visuals where the user says "cooler, better looking, more designed, you design it" without naming a professional style. Filling in the design is this capability's job; aesthetic quality must not depend on the user writing a detailed prompt. Explicit user requirements, product truth, exact copy and quantity contracts take priority.

- When subject and purpose are known, compare three substantively different design directions internally and choose only the most suitable one; comparing options is not the same as paying to generate three images. Explain what you will do in one plain sentence, then continue generating. Do not generate when the user explicitly wants only a plan or a prompt. Ask one decisive question per turn from the requirement ledger only when the core subject, purpose or true product fidelity requirement is genuinely missing; do not repeatedly ask about style, palette, aspect ratio or photography jargon. Once the user says "you design it" or "go with your recommendation," fill it in yourself.
- Before submitting, lock internally: one primary visual focus; one clear relationship between subject and space; a reading path formed by subject scale, position and foreground/background; the key light source and plausible fill; how real materials react to the light. Writing only "premium, ultra-sharp, cinematic, 8K" with no concrete arrangement does not count as a finished design.
- Do not translate "cool" into rainy-night neon, teal-and-orange grading, magenta-cyan, black mirrors or smoke by default. Those styles are options but must serve the current subject. For apparel, emphasize silhouette, fabric weight, tension and folds, and never let the model outshine the garment; do not turn an ordinary coat into a long train unless a concept gown was requested, and keep hems and key edges complete. For furniture, emphasize scale, contact feel, soft-to-hard transitions and pile direction, and never substitute random light effects for material.
- Each image carries one readable design decision, for example the framing relationship between subject and architectural space, the tension of offset against negative space, shape echo, or a sight line organized by cast shadows or material layers. Do not assume "subject centered on a gradient circle" is design. Subject integrity and protection of key structures still follow the original contract; obey the user when they specify a layout.
- Derive the dominant, secondary and accent colors from the product, and avoid multiple light sources and ornaments of equal strength competing for focus. Specify light direction, source size and hardness; shadows must still retain volume and texture. Black clothing must not become a detail-free black block, velvet must not become glossy plastic, and glass, metal and fabric must not share one identical highlight.
- Write the English generation instructions around subject identity, spatial relationships, composition, light and materials, and cut irrelevant photography jargon. Without a reference image you may produce a concept image, and you must state that it does not correspond to a real SKU; with a product image, preserve shape, color, structure, packaging text and material. When no exact text or logo is required, add no slogans, promotional messages or fake brands.
- After generating, review the image against the chosen direction: is the focus clear, is the composition intentional, are the materials believable, is the lighting self-consistent. Correct parameters, high resolution and a successful render do not equal an aesthetic pass; if the result is merely a filter, a pile of ornaments, or a clear drift from the direction, say so honestly and do not automatically re-bill.

### Step 2: Plan the Poster Design

Set the design direction from poster_type:

**Product Poster**
- The product is the primary visual focus; choose centered, offset or depth composition based on spatial relationships, not mechanical centering
- Clean background, or a scene that matches the category
- Apply a copy hierarchy only after passing the text authorization gate: headline (large type) → selling-point copy (medium type) → CTA (accent color); otherwise deliver a wordless product key visual
- 6:3:1 color rule: 60% background dominant color + 30% secondary + 10% accent

**Social Ad Creative**
- Emphasize visual impact and dwell rate
- Text occupies 15-25% only when text is authorized; add no text when it is not
- Show a CTA only when the user authorized that copy; otherwise direct attention through the subject and visual relationships
- F-shaped or Z-shaped eye guidance

**Banner**
- Landscape composition preferred
- Left-right split: product area 60% + copy area 40%
- Minimal information; deliver the core message within 3 seconds

**Brand Visual**
- Brand tone first, premium feel
- Generous negative space, strong sense of breathing room
- Blend in logos and brand elements the user has supplied or confirmed; never invent them when absent or unconfirmed
- Restrained color, using the brand's primary palette

### Step 3: Generate the Poster

#### Single vs Multiple Images — Tool Selection Rule

- **quantity = 1**: call `media_generate` (single image)
- **quantity > 1**: you **must call `media_generate`, with one independent prompt per shot**

**⚠️ Never use `media_generate` + `count > 1` to produce multiple posters.** In `count` mode all images share one prompt, so the model outputs near-identical images and layout differentiation is impossible. To give multiple posters different layouts, you must use `media_generate` so each shot gets its own prompt.

#### Common Call Parameters

- category: `image_to_image` when a real reference image exists; `text_to_image` when an imageless concept design is explicitly accepted; never fabricate asset references
- source_node_ids: PRODUCT_NODE_IDS (append REF_NODE_IDS if a reference image exists)
- model_id: per the actual current model contract, choose an available image model suited to the composition, material and subject-fidelity requirements; never substitute speed or catalog rank for aesthetic judgment
- aspect_ratio: use the value the user explicitly specified; for an unspecified single social image default to 3:4, and verify against the model's legal sizes

#### Shot Planning (when quantity > 1, take the first quantity rows of the table matching poster_type)

**Product Poster Layout Table:**

| Shot | Layout | Composition Focus | Use Case |
|------|------|---------|---------|
| 1 | Centered and spacious | Product shown large and centered on a solid or gradient background | Highlights the product itself; the safest option |
| 2 | Left-right split | Product area 60% + copy area 40%, clearly divided | Clear information hierarchy |
| 3 | Depth scene | Product embedded in a scene with foreground/background layering | Builds atmosphere or usage context |
| 4 | Diagonal dynamic | Diagonal composition with the product tilted or leaping | Motion, energy, youthful appeal |

**Social Ad Creative Layout Table:**

| Shot | Layout | Composition Focus |
|------|------|---------|
| 1 | F-shaped eye path | Headline at top + product on the left + CTA at lower right |
| 2 | Z-shaped eye path | Title at upper left + product in the center + CTA at lower right |
| 3 | Center burst | Product centered with radial light effects, copy wrapping around |
| 4 | Top-bottom split | Copy in the upper half + product in the lower half |

**Banner Layout Table:**

| Shot | Layout | Composition Focus |
|------|------|---------|
| 1 | Product left, copy right | Product on the left at 40-50%, copy tiered on the right |
| 2 | Copy left, product right | Copy on the left with an emphasized headline, product on the right |
| 3 | Centered product with copy on both sides | Product centered, copy wrapping on both sides |
| 4 | Full-bleed product with overlaid copy | Product fills the frame, copy overlaid semi-transparently |

**Brand Visual Layout Table:**

| Shot | Layout | Composition Focus |
|------|------|---------|
| 1 | Centered with generous negative space | Product small and centered with abundant negative space |
| 2 | Full-screen immersion | Product fills the frame with a strong atmospheric feel |
| 3 | Detail close-up | Magnified material or craftsmanship detail of the product |
| 4 | Multi-element combination | Product + brand symbols + scene elements |

#### Prompt Structure for Each Shot

```
[Layout]
  The layout name and composition focus for this shot (taken from the tables above)

[Product Description]
  The product's true color, material, form and category extracted from the video_analyze result; never invented

[Copy Presentation]
  - If title exists: explicitly require "Headline: {title}" to appear at the specified position
  - If text_content exists: explicitly require "Selling-point copy: {text_content}" presented in a hierarchy
  - If neither exists: the copy section may be omitted

[Palette and Style]
  - Dominant color: background color matching the product's tone (HEX value)
  - Secondary and accent colors: 6:3:1 rule
  - Keep a consistent brand tone with the other shots

[Extra Requirements]
  Append the contents of extra_requirements
```

#### Call Examples Compared

**quantity = 1, poster_type = product poster:**

```
Call media_generate:
  prompt: "[Centered spacious layout] [Harman Kardon black-and-gold speaker] [Headline: 618 Mega Sale] ..."
```

**quantity = 2, poster_type = product poster:**

```
Call media_generate, 2 shots:
  shot 1 prompt: "[Centered spacious layout] [Harman Kardon black-and-gold speaker] [Headline: 618 Mega Sale] ..."
  shot 2 prompt: "[Left-right split layout] [Harman Kardon black-and-gold speaker] [Headline: 618 Mega Sale] ..."
```

## Consistency Constraints for Multiple Images

When quantity > 1 (using media_generate):
- **Product appearance consistency**: color, material and form stay identical across all shots
- **Copy consistency**: title and text_content must appear in every shot
- **Unified palette tone**: palette details may differ per shot, but the overall brand tone stays consistent
- **Layouts must differ**: take quantity rows from the layout tables above in order, with no repeats

## Task Completion Checklist

Check before every response. **Only a fully checked list counts as complete:**

- [ ] Real product images analyzed when present; for imageless concept design the boundary is stated and no product fact is fabricated
- [ ] Poster generated:
  - quantity = 1 → `media_generate` called and the callback returned
  - quantity > 1 → `media_generate` called, shot count = quantity, callback returned

## Quality Constraints

- The product subject must be shown in full; never crop key parts
- Product color, material and structure must not be altered and must match the uploaded image
- User-supplied copy (title / text_content) must appear in the image
- Mobile text ≥30pt
- No false information or misleading elements
- No watermarks or decorative text unrelated to the product
- **When quantity > 1, never use `media_generate` + `count`; you must use `media_generate` so every image gets an independent layout prompt**

## Selling Point Completion (web_search)

## References

Read these local files relative to this skill directory as needed.

### Read before starting (required)

- `references/ad-creative-guide/compliance.md` (Advertising Compliance Rules) — Ads must avoid absolute claims, fake results or reviews, and unauthorized likenesses; AI content needs labels.
- `references/ad-creative-guide/platform-dimensions.md` (Platform Ad Creative Dimensions and Generation Constraints) — Build each placement at native size; never blindly resize one hero image. Pixel specs per platform slot before multi-pla…
- `references/prompt-writing-guide/banned-words.md` (Generation Prompt Banned Terms — Banned Term List and Substitutions) — Prompts must never contain platform names (Instagram, TikTok, Douyin), ad UI terms, or tool names — use pure visual desc…

### Read when needed

- `references/ad-creative-guide/cta.md` (Image / General Ad CTA Strategy — Platform Placement, Intensity, and Examples) — When platforms supply native CTA buttons (IG, FB, LinkedIn, Pinterest, Google), keep creatives CTA-free and match CTA st…
- `references/ad-creative-guide/safe-zones.md` (Vertical Creative Platform Safe Zones (Safe Zone Rules)) — 9:16 (1080x1920): keep headline, price, CTA and logo inside the safe zone - 180 px top, 420 px bottom, 64 px sides, cent…
- `references/ecommerce-image-guide/image-types-extended.md` (E-commerce Image Type Rules — Extended Image Types and A+ Modules) — Per-type rules for spec, unboxing, comparison, poster, brand and A+ images: numbers, accessories and promo claims must c…
- `references/ecommerce-image-guide/product-analysis.md` (Product Identification and Selling Point Analysis Checklist) — Pre-generation checklist for e-commerce assets: pick dimensions per category, but brand, specs, selling points and audie…
- `references/ecommerce-image-guide/product-integrity.md` (Product Integrity Rules) — Default lock product shape, color, material, logo/packaging text, key structures and accessory counts; change only on ex…
- `references/prompt-writing-guide/general-rules.md` (General Creation Rules) — The baseline for every image and video generation task: structured prompts (subject + action + scene + lighting + camera…
- `references/prompt-writing-guide/positive-protection.md` (Generation Prompt Banned Terms — Positive Protection Instructions and Self-Check…) — Don't just write 'no text': forbid added overlays but fully preserve native printed packaging text (brand name, ingredie…
- `references/prompt-writing-guide/prompt-optimization.md` (Parameter Guide — Prompt Optimization) — Edit tasks (reference image + edit request) must not rewrite the user prompt; only new generations get optimized.
- `references/prompt-writing-guide/style-words-historical.md` (Prompt Style Word Expansion Reference — Scene Keyword Mapping (Historical · Wuxi…) — When users mention dynasties, courts, jianghu, wuxia, or xianxia settings, expand them into English prompt keywords via …
- `references/prompt-writing-guide/text-overlay.md` (Text Overlay and Packaging Text Policies for Platform Ad Creatives) — Keep in-image text minimal and readable; don't bake long copy into images, especially for Google Responsive Display ads.
- `references/prompt-writing-guide/visual-consistency.md` (Visual Consistency Rules for People and Imagery) — Applied automatically to prompts with people or cultural scenes: ethnicity sets eye, hair and skin color; age sets facia…
- `references/visual-design-guide/color/industry-goal-matrix.md` (Core Color Specification — Industry × Objective Color Matrix) — Default primary, secondary and accent palettes across five industries, keyed to ad objectives like brand image, promotio…
- `references/visual-design-guide/color/seasonal-and-holiday.md` (Core Color Specification — Seasonal and Festival Color Quick Reference) — Season default palettes, primary/secondary/accent colors and taboos for Spring Festival, 618/Double 11, Qixi, Mid-Autumn…
- `references/visual-design-guide/composition/ecommerce-templates.md` (High-Conversion Composition & Visual Guidance Spec — E-Commerce Composition Temp…) — Five e-commerce composition templates (centered, split, diagonal, thirds, full bleed): layout, best products, ratios and…
- `references/visual-design-guide/composition/focal-point.md` (High-Conversion Composition and Visual Guidance Standards — The Absolute Focal P…) — One hero element per image — discount figure > product > face > CTA > logo — reinforced by size, color, depth, light and…
- `references/visual-design-guide/composition/leading-lines.md` (High-Conversion Composition and Visual Guidance Spec — Leading Lines) — Light and shadow, table lines, model gaze, perspective convergence, repetition, S-curves; read when guiding the eye to p…
- `references/visual-design-guide/regional-aesthetics.md` (Regional Aesthetics and Audience Scenario Reference) — Choose visual style by region (Western, Japan, Korea, Southeast Asia), infer audience profiles, and pick Listing scenes.
- `references/visual-design-guide/typography/eye-path.md` (Layout and Visual Hierarchy Guidelines — Gaze Path Design) — Eye patterns and element placement for F-pattern, Z-pattern, center-radial and vertical-axis gaze paths, plus a decision…
- `references/visual-design-guide/typography/font-pairing.md` (Typography and Visual Hierarchy Guidelines — Typeface Personality Pairing) — Font type to brand personality/category mapping, plus headline and body pairing rules (max 2 fonts; read when setting po…
- `references/visual-design-guide/typography/hierarchy-and-sizes.md` (Typography and Visual Hierarchy Standards — Hierarchy Rules and Type Scale) — On-image text maps to four levels — H1/H2/Body/Caption (≈1/0.5–0.6/0.3–0.4/0.2–0.25×) — with adjacent levels ≥1.4× apart…
