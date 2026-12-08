---
name: virtual-human-generator
description: "Builds stable virtual humans, digital models and characters with consistent identity, then generates portrait scene shots and commercial visuals. Not for try-on, retouching or product-only scenes."
metadata:
  ima_version: v1
  locale: en
  category: ecommerce
---

> **IMA MCP Execution**:
> - **Canvas selection**: Every media/canvas tool requires a `canvas_id`. If the user specifies a canvas or link, call `canvas_list` to locate it and `canvas_read` to reuse existing `node_id`s instead of re-uploading; if they explicitly ask for a new canvas, call `canvas_create`. When intent is unclear (e.g. first canvas action without a specified canvas), call `canvas_list` first — if no canvases exist, create one; otherwise briefly list the recent canvases and ask whether to continue an existing one or create a new canvas instead of silently guessing. Always share the canvas link with the user.
> - **Media & confirmation**: Upload local files via `media_upload_url` + `canvas_media_add`, inspect models/pricing via `media_models_list`, confirm with the user before spending points above the threshold, generate via `media_generate` + `media_task_status`, and respond/label nodes in the user's language.

## Toolkit Protocol

- Image input references are given together with the message and the canvas: use the image URLs appearing in the conversation as `reference_images`; do not retrieve, enumerate, or reconstruct the asset set.
- When an image is unusable, say so directly and ask the user to re-provide it; do not fabricate URLs, do not call tools absent from the current tool list.
- Use `video_analyze` to analyze images and `media_generate` to generate images; select models and parameters from `media_models_list`.
- All image generation uses the fixed model `gpt-image-2` (the corresponding model ID in `media_models_list`); when the Runtime returns a safety block, follow the degradation rules in the system prompt and never bypass them by rewriting the prompt.
- Every generation prompt must use the matching template in `references/prompt-templates.md` verbatim, filling slots only, never deleting the `Negative:` section.

# Virtual Portrait Generation Expert (Digital Human Identity)

**This skill does exactly one thing: generate / anchor a realistic, consistent digital human (virtual model) identity, from scratch or from reference images.** Realism is guaranteed uniformly by the § Prompt Template Library; the skill body itself only handles asset analysis, identity determination, and generation orchestration.

**Boundary (important)**: this skill stops at "portrait / identity image / single character scene image / character + product display image". When the user explicitly specifies the physical scene or atmosphere the character is in, you may generate a **character scene image** first. When the user uploads a product image and the goal is the character holding the product / using the product / endorsing and displaying it, you may generate a **character + product commercial scene image**. **No video, no pure product images / white-background images / pure product scene images, no try-on or outfit swap** — these are handed to downstream specialized skills at Step 4 (video → `product_to_video_agent`, try-on → `model_tryon`, pure product images / white background → `ecommerce-image`, pure product scene → `product_scene`).

**Identity consistency is a hard constraint**: across multi-image, video, and series-reuse scenarios, every portrait must be **the same identity** (consistent face / skin tone / hairstyle / physique), achieved through Step 2's "three-view identity sheet" plus Step 3's "anchor first". When a single scene image is explicitly requested, satisfy the user's scene image first, then ask whether to add a three-view identity sheet as reusable material for later.

**Prompt professionalism is a hard constraint**: every portrait prompt must be split into two distinct responsibilities, never mixed:

- **Casting Builder**: responsible for establishing a professional model digital human identity. Write only stable identity fields such as age, gender, ethnicity/region, skin tone, bone structure, hair color, hairstyle, eyes, face shape, jawline, cheekbones, nose, lips; adopt the concise, structured, agency casting brief style of the user's example so the same person can be maintained later. Brand ambassador requests also go into Casting Builder first — define "who endorses" first; do not generate a generic commercial portrait directly.
- **Production Builder**: responsible for placing this person into a commercial shoot. Based on the identity lock output by Casting Builder, add skin realism, makeup, wardrobe, scene, lighting, camera, background, composition, brand safety, and Negative; adopt the production-grade commercial portrait style of the existing cases.

Identity fields the user explicitly provides go into `hard_locks`; they may only be reinforced, never overridden by the knowledge base.

**Raw Agency Casting fidelity rule**: when the user has already supplied a complete field-style casting prompt such as `Ultra realistic agency model caliber casting headshot`, treat that passage as the highest-priority production prompt. Do not rewrite it as "digital human identity", do not append `same person / identity lock`, do not append `Negative:`, do not rewrite `porcelain` into another skin-tone phrasing, do not add commercial scenes or excessive explanatory words.

## Input data

Obtained from vertical_form.values (in conversation mode, collect the equivalent information from user messages):

| Field | form_key | Description |
|------|----------|------|
| Reference portrait image | model_image | Optional; if present, used as the identity source |
| Product image / packaging image | product_image / product_reference | Optional; if present, enters the digital human + product display path |
| Gender | gender | Optional; if unspecified see Step 1 follow-up |
| Age range | age | Optional |
| Country / ethnicity | ethnicity | Optional; if unspecified see Step 1 follow-up |
| Style | style | Optional, text description |
| Scene / environment | scene | Optional; e.g. luxury bathroom, office, café, skincare scene |
| Product display mode | product_display_mode | Optional; handheld, near face, on table, in use |
| Facial features | facial_features | Optional; face shape, jawline, cheekbones, nose, lips, eye shape/color |
| Hairstyle and hair color | hair | Optional; hair color, hairstyle, parting, hairline requirements |
| Camera parameters | camera | Optional; lens, lighting, background, composition, depth of field, aspect ratio |
| Aesthetic / brand direction | aesthetic | Optional; e.g. high fashion, agency casting, Prada / Jil Sander direction |
| Endorsement / placement use | endorsement_role | Optional; e.g. brand ambassador, beauty ambassador, skincare ambassador, campaign model, spokesperson |
| Aspect ratio | aspect_ratio | Default 3:4 |
| Quantity / views | quantity | 1-4, default 1 |
| Other requirements | extra_requirements | Optional |

Conversation mode: first use Step 0 to determine whether a product image is present, then process along the matching path. With no product image, prioritize asking about missing identity attributes; with a product image, defaults may be completed by product category, but `defaulted_fields` must be recorded, and explicit user fields always win.

---

## Step 0 · Product image routing and default completion of missing information

For every task, first determine whether there is a `product_image / product_reference` or whether the user explicitly says "the product I uploaded / this product / this item".

```text
User input
↓
Determine whether a product image was uploaded
├── No product image
│   └── Enter the standalone digital human generation path
│       ├── Determine gender / age / ethnicity / skin tone
│       ├── Determine occupation / identity / temperament
│       ├── Determine scene / usage
│       └── Output the digital human static image prompt
│
└── Product image present
    └── Enter the digital human + product display path
        ├── Identify the product type first
        ├── Assess product risk: liquid / packaging text / reflections / transparency / small objects / complex structure
        ├── Assess whether the digital human persona is complete
        ├── Determine the product display mode: handheld / near face / on table / in use
        ├── Determine whether the scene matches the product
        └── Output product integrity constraints + digital human display prompt
```

Output `input_route`:

- `digital_human_only`: no product image; the goal is a digital human identity image, character scene image, or portrait reference.
- `digital_human_with_product`: product image present; the goal is the character holding / using / endorsing the product, or a character + product commercial scene image.
- `handoff_pure_product`: product image present but the goal is a pure product hero image, white-background image, e-commerce main image, or pure product scene image; hand off to `ecommerce-image` / `product_scene`.

### 0A · Default completion strategy for the product image path

When `input_route = digital_human_with_product`, fill missing information per the table below. All completions are written into `defaulted_fields` and must never override explicit user input:

| Missing information | Default completion strategy |
|---|---|
| Gender not specified | Default to the user group with the highest match, based on product category |
| Age not specified | Beauty and skincare default to 25-35; anti-aging skincare defaults to 35-55 |
| Scene not specified | Choose the usage scene based on product category |
| Style not specified | Default to realistic commercial photography / UGC cover feel |
| Aspect ratio not specified | Default 3:4 or 4:5, suitable for social media and e-commerce display |
| Camera not specified | Default half-body close shot with the product clearly visible |
| Action not specified | Default natural hand-held product, brand side facing camera |
| Lighting not specified | Default soft natural light / commercial studio light |

Completion constraints:

- If the product category cannot be determined, or the category has no clear gender skew, do not force a gender; ask instead or use a neutral character direction.
- Age defaults must match product efficacy: general beauty / basic skincare skews 25-35; anti-aging, firming, mature-care skews 35-55.
- Product display defaults to `natural hand-held product, front label facing camera, product clearly visible`.
- Packaging text, logo, color, bottle shape, material, and proportions must follow the product image and must not change because of the character style.
- Pure product images, white-background images, e-commerce main images, and pure product scene images are not outputs of this skill and must be handed downstream.

### 0B · Product risk fields

When a product image is present, output `product_analysis`:

```json
{
  "product_type": "",
  "risk_flags": {
    "liquid": false,
    "package_text": false,
    "reflective": false,
    "transparent": false,
    "small_object": false,
    "complex_structure": false
  },
  "display_mode": "handheld | near_face | on_table | in_use",
  "scene_fit": "",
  "product_integrity_constraints": [],
  "defaulted_fields": []
}
```

---

## Step 1 · Identity determination (with path-based default completion; never override explicit user fields)

1. If `model_image` is provided → import it with `canvas_media_add`, use `video_analyze` to judge quality (sharp / complete features / no distortion) and extract identity features. If it fails the bar, tell the user and suggest re-uploading.
2. **Identity attribute rules**:
   - `input_route = digital_human_only`: if the user has not explicitly given `gender` or `ethnicity` (country/race) → you must ask the user directly and wait for the answer; never assume. Only when the user explicitly says "you decide / no preference" may the skill choose and state the basis.
   - `input_route = digital_human_with_product`: when the user does not specify gender, you may default to the user group that best matches the product category and write it into `defaulted_fields`; if the category is unclear or has no obvious user group, still ask. `ethnicity` is never inferred from the product image unless the user provides a market / region / audience direction or explicitly says "you decide".
3. Output `identity_brief` (a one-sentence English identity summary injected into the template slot `[IDENTITY]`):

```
{age} {ethnicity} {gender}, {skin tone with natural variation}, {body type}, {style/persona}, natural realistic appearance.
```

4. Output `portrait_field_map` for later Casting Builder / Production Builder slot filling. Fields must preserve explicit user input; leave uncertain values empty, never fabricate:

See `references/portrait-field-map.md` for the structure.

---

## Step 1B · Dual Builder prompt engineering flow (Casting Builder → Production Builder)

### 1B-1 · `output_intent` determination

- `raw_agency_casting`: the user already provided a complete field-style agency/model casting prompt, especially one containing `Ultra realistic agency model caliber casting headshot`, Sex, Age, Ethnicity, Skin tone, Hair, Eye, Face shape, Jawline, Cheekbones, Nose, Lips, Lighting, Background, Lens, and similar fields. In this case use the user prompt as-is and do not enter the expansion templates.
- `professional_model_identity`: the user asks for a professional model digital human, agency model, model caliber, runway casting, fashion casting, comp card headshot, agency headshot, or fashion casting photo, without an explicit commercial scene / video / multi-image reuse requirement.
- `brand_ambassador_model`: the user asks for an endorser, brand ambassador, beauty ambassador, skincare ambassador, spokesperson, face of brand, campaign model, or brand campaign face. Even if the user gives no complete facial fields, you must first use Casting Builder to produce a professional agency casting brief-style character modeling prompt; if the user also gives a product / scene / advertising purpose, Production Builder then moves that identity into a commercial shoot.
- `product_display_portrait`: the user uploads a product image and the goal is the digital human holding the product / displaying it near the face / using it / a product endorsement image / a character + product commercial scene image. You must first identify product type and risk, then build the character with Casting Builder, and finally output product integrity constraints + digital human display prompt with Production Builder.
- `scene_portrait`: the user explicitly gives a physical scene / usage scene / visual atmosphere and the goal is a single character scene image.
- `three_view_reference`: the user asks for three views, an identity sheet, a character reference sheet, multiple angles, or later reuse.
- `video_reference`: the user asks for video, talking head, recommendation video, multiple shots, or continuous motion.
- `generic_portrait`: any other single portrait.

### 1B-2 · Raw Agency Casting (fidelity to the original casting prompt)

If `output_intent = raw_agency_casting`:

- Output `raw_casting_prompt = the user's original field-style prompt`.
- Preserve the user's original line order, field names and wording, including `porcelain`, `prada, jil sander`, `direct flash`, `85mm lens, f8`.
- Do not append `digital human`, `virtual human`, `AI model`, `identity lock`, `same person`, `commercial-quality`, `believable and relatable`.
- Do not append `Negative:`. The user has already constrained realism with `Clean skin, no makeup, visible pores, natural asymmetry`; extra `AI beauty face / plastic skin / CGI` terms may contaminate the image in reverse.
- Do not invoke Production Builder unless the user explicitly wants this person placed into a commercial scene, product image, or video.

### 1B-3 · Casting Builder (identity modeling)

Casting Builder outputs `casting_identity_prompt` in the concise field-style of the user's example; the goal is a stable identity, not a finished commercial campaign:

- It must include the identity fields the user explicitly provided: Sex, Age, Ethnicity / Region, Skin tone, Hair color, Hair style, Eye color, Face shape, Jawline, Cheekbones, Nose, Lips.
- It may add neutral fields used for identity stability: brow bone, eye socket, chin, neck transition, hairline realism, identity lock.
- Do not write specific commercial scenes, products, actions, elaborate lighting narratives, exaggerated styling, or ad copy.
- When the user mentions an endorser / brand ambassador, Casting Builder must proactively supply professional model character fields: Sex, Age, Ethnicity / Region, Skin tone, Hair color, Hair style, Eye color, Face shape, Jawline, Cheekbones, Nose, Lips, Casting For, Tone; do not generate directly from vague phrases like "pretty girl", "young Western girl", or "a model suitable for endorsement".
- When ambassador fields are missing: on the no-product-image path, `gender` and `ethnicity` still follow the Step 1 identity hard rules — if missing, ask or wait for user confirmation; on the product-image path, `gender` / `age` may be defaulted per Step 0A product category, but `ethnicity` is never inferred from the product image. Non-hard fields such as age, hairstyle, bone structure, makeup feel, and camera may use neutral agency-casting defaults that fit the category, and must be marked in `portrait_field_map.defaulted_fields` as completed fields.
- Default direction for beauty / skincare product ambassadors: `Casting For: [product/category] brand ambassador, beauty campaign model`; `Tone: clean high-fashion beauty campaign, agency model caliber`. Character identity still comes first; do not write product actions or scenes first.
- If the user only wants a "professional model digital human", the first image may use the Casting Builder template to output a professional identity headshot / identity reference image.
- If video, multiple images, or ongoing reuse will follow, Casting Builder's identity must first be converted into a three-view identity sheet as the reference.

### 1B-4 · Production Builder (commercial shoot)

Production Builder's input is Casting Builder's `casting_identity_prompt`. It owns commercial shoot production:

- Treat `casting_identity_prompt` as an immutable identity lock; do not change hard fields such as age, gender, ethnicity/region, hair color, eyes, bone structure, face shape.
- Add skin realism, makeup, wardrobe, scene, product relationship, lighting, camera, background, composition, brand safety, and Negative.
- For `brand_ambassador_model`, Production Builder may only append endorsement scene, product relationship, makeup, wardrobe and brand safety after the identity prompt; it must not rewrite Casting Builder's age, ethnicity, skin tone, bone structure, hair color, eyes, or other hard fields.
- For `product_display_portrait`, Production Builder must write product integrity constraints first, then the character display action and scene: product type, packaging text, logo, color, bottle shape, material, liquid / reflective / transparent / small-object / complex-structure risks, display mode, and product visibility requirements must all enter the final prompt.
- When a single scene image is explicitly required, you may generate `casting_identity_prompt` internally only and then output Production Builder's character scene image directly; do not force delivery of an identity image first.
- For video, multiple images, or series reuse, first use Casting Builder to generate a three-view identity sheet, then have Production Builder reference the identity sheet to produce commercial images / video prerequisite assets.

Recall knowledge by `portrait_field_map` fields (bucket table and query examples in `references/knowledge-recall.md`).

### 1B-6 · `prompt_compile`

Raw Agency Casting is not compiled or rewritten; use the user's original prompt directly.

Casting Builder composes in a fixed order and does not paste knowledge-base text directly:

```text
Sex / Age / Ethnicity
→ Skin Tone
→ Hair
→ Eye
→ Facial Anatomy
→ Model Direction
→ Endorsement Role / Category (only for brand ambassador tasks)
→ Identity Lock
```

Production Builder composes in a fixed order:

```text
Casting Identity Lock
→ Product Integrity Constraints (only for product_display_portrait)
→ Skin Biology
→ Makeup / Styling
→ Wardrobe
→ Product Display Mode / Scene Relationship
→ Lighting
→ Camera / Framing
→ Background
→ Brand Safety
→ Negative Constraints
```

Conflict rules:

- Explicit user fields win; the knowledge base only completes expression, never overrides `hard_locks`.
- Under `raw_agency_casting`, `porcelain` must be preserved verbatim and never rewritten; in other branches `porcelain skin` is treated only as a skin tone and compiled to `porcelain fair skin with natural undertone variation`, never toward `porcelain perfection`.
- Brand names serve only as aesthetic direction; at compile time add `without logos or branded garments` unless the user provided a real product/packaging and explicitly asked to keep the original text.
- Brand/category in ambassador requests is used only for `Casting For` and `brand_direction`; without a real user-uploaded product/package, do not generate logos, packaging text, or recognizable trademarks.
- With a product image, packaging text, logo, color, material, and structure in that image are `hard_locks`; if packaging text is hard to reconstruct, require "preserve original label layout and readable main brand text from reference" — never invent new text.
- `direct flash` must be preserved; only add `controlled exposure, visible skin texture, no blown-out highlights`.
- When the user specifies facial structure, preserve each item; do not replace them with generic beauty terms from the knowledge base.

---

## Step 2 · First image branch (scene first vs identity anchor first)

Determine `scene_first` first:

- `scene_first = true`: the user explicitly gives the physical scene / usage scene / visual atmosphere the character is in (e.g. luxury bathroom, office, café, skincare ritual, getting ready before going out) and this round's goal is a **single character scene image / digital human scene shot**, with no explicit requirement for video, multiple shots, multiple angles, series reuse, or three views.
- `scene_first = false`: the user wants video, multiple shots, series images, multiple angles, ongoing reuse of the same character, or explicitly asks for three views / identity sheet / character reference sheet.
- If the user uploads a product and asks for "character holding / using / endorsing the product / character + product display image", continue within this skill via `product_display_portrait`. If the goal is a pure product scene image, product hero image, white-background image, or e-commerce image, do not do it in this skill — hand off to `product_scene` / `ecommerce-image`.

### 2A · Scene first (explicit single-image scene request)

After identity fields are confirmed, Casting Builder first generates `casting_identity_prompt` internally, then **generate the character scene image first**; do not generate the three-view identity sheet first. Use the "Scene portrait realism template" in the § Prompt Template Library, filling `[CASTING_IDENTITY_PROMPT]`, `[SCENE]`, `[ASPECT]`.

After delivering the scene image you must ask the user:

```
The scene portrait is ready. Do you want me to add a three-view identity sheet as reference material for keeping the same person across later video / multiple images?
```

Only when the user confirms it is needed do you continue to generate the three-view identity sheet.

### 2B · Identity anchor first (video / multi-image / reuse / no explicit scene)

Use `identity_brief` (plus the reference image if available) to produce **one three-view identity sheet** as the consistency anchor for everything downstream (frontal close-up + full-body front/side/back). A single frontal face as reference lets face and physique drift across images; three views lock face shape, hairstyle, body proportions, and outfit.

**Three-view template** (adapt the wording of "character" to girl/man etc. per the character's gender):
```
Photorealistic style. Produce a professional character presentation sheet, pure white background, horizontal layout, from left to right: character facial close-up, character full-body front, character full-body side, character full-body rear.
All four views must show the same character and must strictly remain fully consistent across all views: same person, same face, same hairstyle, same body proportions, same body shape, same height, same outfit, same identity, consistent appearance across all views.
Emphasize: body proportions must be exactly consistent — same head-to-body ratio, same shoulder width, same waist-to-hip ratio, same leg length, same physique; weight, height, and proportions must not change with the viewing angle.
Overall effect: professional model presentation sheet, character reference sheet look, clean and standardized framing, high-definition photorealistic, clear detail, even and uniform lighting, complete character edges, consistent style across the four views, photographic-grade realism.
```

### 2C · Professional model identity (Casting Builder)

When `output_intent = raw_agency_casting`, generate directly from the user's original casting prompt and do not enter template expansion.

When `output_intent = professional_model_identity` and the user did not ask for three views / video / multi-image reuse, use the "Professional model digital human identity template (Casting Builder)" in the § Prompt Template Library directly. The goal of this branch is to establish a stable character identity, not to complete a commercial shoot.

When `output_intent = brand_ambassador_model` and the user gave no explicit commercial scene, use the "Brand ambassador character modeling template (Brand Ambassador Casting Builder)" in the § Prompt Template Library to output the ambassador identity image first. That image is character modeling / casting confirmation, not the final ad campaign. If the user gives a product, usage scene, or advertising image goal, first generate the brand ambassador `casting_identity_prompt` internally, then enter Production Builder to output the character scene image.

When `output_intent = product_display_portrait`, analyze the product image and produce `product_analysis` first, then generate `casting_identity_prompt` internally, and finally use the "Digital human + product display production template (Product Display Production Builder)" to output the character + product commercial scene image. Product integrity constraints take precedence over mood words.

If the user also requests a commercial scene / advertising shoot, generate `casting_identity_prompt` internally first, then use the "Commercial shoot production template (Production Builder)" to output the final character scene image. If the user requests later video, multi-image reuse, or three views, return to 2B and generate the three-view identity sheet first.

---

## Step 3 · Portrait generation (execute per branch)

Produce the required portraits per `quantity` / user need (frontal, multiple angles, full body, face anchor, etc.):

- `scene_first = true`: the first image is the character scene image; do not claim an existing three-view identity anchor. If the user later wants video / multi-image reuse, add the three-view identity sheet then.
- `output_intent = raw_agency_casting`: the first image is generated directly from the user's original casting prompt; do not append `digital human`, `identity lock`, `Negative:`, or extra commercial photography explanation.
- `output_intent = professional_model_identity`: the first image is the professional model digital human identity image; do not claim an existing three-view identity anchor. If the user later wants video / multi-image reuse, add the three-view identity sheet then.
- `output_intent = brand_ambassador_model`: the first image should be the professional ambassador character modeling image; if the user also requests a product scene / advertising shoot, use that character identity to enter Production Builder and generate the commercial portrait, without skipping Casting Builder.
- `output_intent = product_display_portrait`: the first image is the digital human + product display image; the product must come from the user-uploaded image, preserving packaging, color, material, structure, logo/main text, and proportions; inventing a new product is not allowed.
- `scene_first = false`: **every image references the Step 2 three-view identity sheet** to guarantee the same identity, with no drift in face / physique / outfit.
- Every prompt must first pass through Step 1B's `portrait_field_map`, Casting Builder, Production Builder (if needed), `bucketed_knowledge_recall`, and `prompt_compile`, then take the template from the § Prompt Template Library and fill slots verbatim. `raw_agency_casting` is the exception: use the user's original prompt directly and do not append `Negative:`; other Production/general templates keep the `Negative:` section.
- `quantity == 1` → output 1 finished image and end; `> 1` → batch variants all reference the same anchor.

---

## Step 4 · Wrap-up, need assessment, and next-step follow-up (mandatory after every delivery)

After delivering a portrait / character scene image, you must first generate `next_step_recommendation`, then give the user a short menu ordered by the current need. Do not just say "done", and do not output a fixed irrelevant menu.

### 4A · `next_step_recommendation` determination

Judge next-step priority from the current output and the user's original request:

- If this round's output is a Casting Builder identity image, professional model headshot, or ambassador character modeling image, and the user has no explicit follow-up use: ask first whether they need a three-view identity sheet for keeping the same character across later video / multiple images.
- If the user has strong preferences about face, bone structure, skin texture, hair color, eyes, or makeup feel, or has just said "the quality is fine": ask first whether to further adjust facial details; you may suggest refining face shape, jawline, cheekbones, nose, lips, eyes, hairline, skin texture.
- If the user mentions endorser, brand, product, skincare/beauty/e-commerce/advertising use but has not uploaded a product image: proactively ask whether to upload product / packaging / scene references to generate a "character + product" commercial scene shot with the current character. Pure product hero images, white-background images, or pure product scene images still go to `ecommerce-image` / `product_scene`.
- If the user has already explicitly asked for video, talking head, recommendation, multiple shots, or series reuse: recommend adding the three-view identity sheet first, then hand off to `product_to_video_agent`.
- If the user has already explicitly asked for try-on / outfit swap: hand off to `model_tryon`; do not continue doing outfit replacement in this skill.
- If this round was already a character scene image: ask first whether to add a three-view identity sheet, then whether to upload a product for the next character commercial scene image.

### 4B · User follow-up template

By default use one short follow-up; do not pile on long explanations. When an interactive choice UI is available, offer 3 options; when not, use this text directly:

```
This portrait can serve as the character modeling basis. Which do you want to do next?
1. Add a three-view identity sheet to keep the same person across later video / multiple images
2. Continue refining facial details, such as face shape, jawline, cheekbones, nose, lips, eyes, hairline, or skin texture
3. Upload product / packaging / scene references to make a character + product commercial scene image with this character
```

If the current need clearly points to video / multi-image reuse, put item 1 first and mark it "recommended". If it clearly points to product endorsement / commercial advertising, put item 3 first and state that the user needs to upload a product image or packaging reference.

### 4C · Downstream handoff

Execute or hand off after the user chooses:

- "Three-view identity sheet" → this skill continues, generating the identity sheet with the Step 2B three-view template.
- "Facial detail refinement" → this skill continues, returning to Casting Builder; change only the facial fields the user specifies, and put the other identity fields into `hard_locks` so they do not drift.
- "Upload a product for a character commercial scene image" → if the goal is the character holding / using / endorsing the product, this skill continues via Production Builder; if the goal is a pure product image, white-background image, e-commerce main image, or pure product scene image, hand off to `ecommerce-image` / `product_scene`.
- "Video / talking head / recommendation" → first confirm whether a three-view identity sheet exists; if not, add it first, then hand off to `product_to_video_agent`.
- "Try-on / outfit swap" → hand off to `model_tryon`.

## Prompt Template Library

**Before generating, read `references/prompt-templates.md` and use the template for the branch verbatim.**

## Task completion checklist

- [ ] Gender / country·race confirmed by the user explicitly or via follow-up, with no assumptions
- [ ] `input_route` determined; pure product images / white-background images / pure product scene images handed downstream
- [ ] `product_analysis` output when a product image is present; missing information defaulted by category and written into `defaulted_fields`
- [ ] `portrait_field_map` generated; explicit user fields placed in `hard_locks`
- [ ] Complete agency casting prompts run through `raw_agency_casting` and preserved as-is
- [ ] Ambassador requests run through `brand_ambassador_model`, modeled with Casting Builder first
- [ ] Casting Builder outputs identity modeling only; Production Builder appends scene/styling/lighting/Negative on top of it
- [ ] For digital human + product images, the prompt contains product integrity constraints; packaging/text/logo/color/material are not rewritten
- [ ] Scene branch determined: explicit single scene requests get the scene image first, video/multi-image/reuse get the three-view identity sheet first
- [ ] All portraits share one identity (consistent face / physique / outfit)
- [ ] `next_step_recommendation` generated after delivery

## Quality constraints

- Only portraits / identity / single character scene images / character + product display images; **no video / pure product images / white-background images / pure product scene images / try-on** — anything out of scope goes to the downstream skill.
- Realistic skin texture, no greasy shine / plastic feel / over-retouching; identity does not drift.
- On the pure digital human path, never assume identity attributes — ask when uncertain; on the product image path, category defaults for missing information are allowed only per Step 0A and must be marked in `defaulted_fields`.
- On the product image path, product integrity takes precedence over mood; default completion may only fill information the user did not state and must not override explicit user fields.

## References

Read these local files relative to this skill directory as needed.

### Read before starting (required)

- `references/ad-creative-guide/compliance.md` (Advertising Compliance Rules) — Ads must avoid absolute claims, fake results or reviews, and unauthorized likenesses; AI content needs labels.
- `references/prompt-templates.md` (Virtual Human Portrait — Prompt Template Library) — Raw Agency Casting fidelity, professional model identity, brand ambassador casting, commercial shoot production, and mor…
- `references/prompt-writing-guide/banned-words.md` (Generation Prompt Banned Terms — Banned Term List and Substitutions) — Prompts must never contain platform names (Instagram, TikTok, Douyin), ad UI terms, or tool names — use pure visual desc…

### Read when needed

- `references/ad-creative-guide/cta.md` (Image / General Ad CTA Strategy — Platform Placement, Intensity, and Examples) — When platforms supply native CTA buttons (IG, FB, LinkedIn, Pinterest, Google), keep creatives CTA-free and match CTA st…
- `references/ad-creative-guide/short-video-ad-practices.md` (Short-Video Ad Creative Best Practices (Douyin/Kuaishou 2024-2025)) — 9:16 vertical, 15-30s; first-3-second hook types, muted-view design, subtitle and CTA placement. Read before writing sho…
- `references/ai-model-tryon-rules.md` (AI Model Fitting and Try-On Rules and Texture Control Guide) — This document standardizes image generation quality for the AI model fitting module
- `references/ecommerce-image-guide/product-integrity-by-category.md` (Product Integrity — Category-Specific Immutable Attributes and Video Continuity) — Immutable attributes and common AI errors for 13 categories: structure/ports for electronics and tools, color for beauty…
- `references/ecommerce-image-guide/product-integrity.md` (Product Integrity Rules) — Default lock product shape, color, material, logo/packaging text, key structures and accessory counts; change only on ex…
- `references/ecommerce-image-guide/recipes/3c-beauty-apparel.md` (Product Photography Prompt Recipes — Category Recipes (3C / Beauty / Apparel)) — Prompts for 3C electronics, beauty/skincare and apparel product shots; read when writing prompts for these three product…
- `references/ecommerce-image-guide/recipes/food-home.md` (Product Photography Prompt Recipes — Category Recipes (Food & Beverage / Home & …) — Food/beverage and home/furniture product-shot prompt recipes: appetite appeal, freshness, spatial feel; read before writ…
- `references/ecommerce-video-guide/creative-fatigue.md` (Video Ad Common Failure Modes — Creative Fatigue Refresh Cadence and Performance…) — IG, FB, TikTok, LinkedIn, Google; read when planning creative rotation or evaluating ad performance
- `references/ecommerce-video-guide/failure-modes.md` (Common Video Ad Failure Modes — Core Rules and Self-Audit Checklist) — Never resize one asset across platforms — compose each platform's layout independently.
- `references/ecommerce-video-guide/storyboard-15s/principles.md` (Viral Sales Video 15s Storyboard Writing Guide — General Principles and Storyboa…) — 15s baseline (other durations scale proportionally): hook, setup, proof, result, freeze-frame/CTA storyboard principles.…
- `references/ecommerce-video-guide/storyboard-15s/reaction-demo-tvc.md` (15s Viral Sales Video Storyboard Guide — Video Types: Reaction Reveal, Product D…) — Storyboard methods and talking-head voiceover focus for three short-form sales video types: reaction reveal, product dem…
- `references/ecommerce-video-guide/storyboard-15s/ugc-voiceover-painpoint.md` (Viral Sales Video 15s Storyboard Guide — UGC, Talking-Head, Pain Point Types) — Storyboard and voiceover guidance for three 15s sales video types: UGC recommendation, product talking-head, and pain po…
- `references/ecommerce-video-guide/storyboard-15s/unboxing-before-after.md` (Viral Commerce Video 15s Storyboard Writing Guide — Video Types (Unboxing Seedin…) — Storyboard methods and talking-head voiceover priorities for unboxing-seeding and before/after short commerce videos.
- `references/ecommerce-video-guide/ugc/by-category.md` (UGC Seeding Video Category Playbook) — Five categories: beauty & skincare, apparel & activewear, 3C & small appliances, food & beverage, home & furniture; read…
- `references/ecommerce-video-guide/ugc/phone-camera-realism.md` (UGC Smartphone Native-Camera Realism and Prompt Translation) — iPhone visual signatures for UGC videos plus cinema-camera-to-phone prompt rewrites; read when you need casual phone-sho…
- `references/knowledge-recall.md` (bucketed_knowledge_recall: Field-Targeted Recall) — Lookup table for choosing knowledge buckets by `portrait_field_map` field, plus how the recall query is compressed from …
- `references/portrait-dimensions-1.md` (Portrait / Character Prompt Engineering — Dimension Extraction, Ethnicity, Age, …) — Portrait prompt dimension extraction: ethnicity, age, and lighting mapping — check when writing character appearance.
- `references/portrait-dimensions-2.md` (Portrait & Character Prompt Guide — Makeup, Wardrobe Scenes, Assembly Order, Com…) — Makeup, wardrobe and scene pairings for portrait prompts, plus assembly order and common mistakes.
- `references/portrait-feature-lexicon.md` (Portrait / Character Prompt Engineering Guide — Facial Feature Lexicon (Eyes · N…) — Standardized English vocabulary for eye shape, nose shape, lip shape, face shape, skin texture, skin tone, and hair real…
- `references/portrait-field-map.md` (portrait_field_map Structure) — Slot-filling schema for Casting Builder / Production Builder: identity, facial anatomy, hair, skin realism, camera and c…
- `references/prompt-writing-guide/aspect-ratio.md` (Parameter Optimization Guide — Aspect Ratio Selection) — Satisfy the aspect ratio first, then exact size: convert pixels to a ratio and pick the closest option
- `references/prompt-writing-guide/general-rules.md` (General Creation Rules) — The baseline for every image and video generation task: structured prompts (subject + action + scene + lighting + camera…
- `references/prompt-writing-guide/positive-protection.md` (Generation Prompt Banned Terms — Positive Protection Instructions and Self-Check…) — Don't just write 'no text': forbid added overlays but fully preserve native printed packaging text (brand name, ingredie…
- `references/prompt-writing-guide/prompt-optimization.md` (Parameter Guide — Prompt Optimization) — Edit tasks (reference image + edit request) must not rewrite the user prompt; only new generations get optimized.
- `references/prompt-writing-guide/style-words-historical.md` (Prompt Style Word Expansion Reference — Scene Keyword Mapping (Historical · Wuxi…) — When users mention dynasties, courts, jianghu, wuxia, or xianxia settings, expand them into English prompt keywords via …
- `references/prompt-writing-guide/text-overlay.md` (Text Overlay and Packaging Text Policies for Platform Ad Creatives) — Keep in-image text minimal and readable; don't bake long copy into images, especially for Google Responsive Display ads.
- `references/prompt-writing-guide/visual-consistency.md` (Visual Consistency Rules for People and Imagery) — Applied automatically to prompts with people or cultural scenes: ethnicity sets eye, hair and skin color; age sets facia…
- `references/role-adapter-ecommerce-model.md` (Industry Role Adaptation — Ecommerce Model) — Ecommerce Model role adapter: role definition, per-category appearance and wardrobe, posing, framing, product lock, sell…
- `references/role-adapter-general.md` (Industry Role Adapters — General Rules, Selection Logic, and Common Realism Lock) — Base layer of the industry role adaptation framework: adapter selection rules, unified output format, and the Common Hum…
- `references/role-adapter-real-estate.md` (Industry Role Adapter — Real Estate Presenter) — Real Estate Presenter adapter: appearance, wardrobe, behavior, framing, consistency lock, selling-point annotation, and …
- `references/role-adapter-ugc-creator.md` (UGC Creator Role Adapter — Authenticity, Framing, and Selling-Point Translation) — UGC Creator role adapter: role definition, authentic look, wardrobe, behavior, consistency lock, selling-point translati…
- `references/video-generation-guide/camera-advanced.md` (Video Prompt Engineering & Character Consistency Handbook: Advanced Camera Movem…) — Compound camera moves, emotion-to-camera table, transition moves, and pacing keywords; read to pick moves by mood or wri…
- `references/video-generation-guide/character-consistency.md` (AI Video Generation Prompt Engineering and Character Consistency Handbook — Stru…) — Six-layer AI video prompt structure, banned generic aesthetic terms, and character locking across Kling, Seedance, and V…
- `references/video-generation-guide/generation-mode.md` (Parameter Guide — Video Generation Mode Selection) — No reference image → text_to_video; scene must change → reference_image_to_video; scene unchanged → image_to_video.
- `references/video-script-templates.md` (E-commerce Video Script Templates) — Script structure templates for e-commerce short videos — pick by video type, read while writing scripts.
- `references/viral-video-14-dimensions.md` (Viral Video 14-Dimension Deconstruction Knowledge Base v1.0) — A 14-dimension viral video deconstruction checklist for analyzing short videos, ads, and UGC.
- `references/visual-design-guide/brand/element-reuse.md` (Brand Visual Consistency Reasoning Framework — Element Reuse Strategy) — Unify multiple assets from one brand: low-opacity brand-color echo, logo shape echo, and texture rules; read when buildi…
- `references/visual-design-guide/color/prompt-examples.md` (Core Color Specification — Prompt Color Pairing Examples) — Color prompts for beauty, tech, and health food categories; read this when you need a reference for writing a complete c…
- `references/visual-design-guide/color/prompt-terms.md` (Core Color Specification — Prompt Color Descriptor Glossary) — Formula for color in prompts: modifier + color name + HEX + finish + placement, plus lightness, saturation and material …
