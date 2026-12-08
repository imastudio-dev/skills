---
title: "General Creation Rules"
summary: "The baseline for every image and video generation task: structured prompts (subject + action + scene + lighting + camera + style), edit handling, quality self-checks and safety limits."
---

# General Creation Rules

## Applicable Scope

The baseline specification for all AI image-generation and video-generation tasks. Whatever the specific business scenario, the following rules apply.

## Core Rules

### 1. Prompt Writing Standards

> For prompt optimization rules (the banned hyperbolic-terms list, length tiers of typically 100–300 characters or 300–800 for complex tasks, the rule that edit tasks must leave the user's original prompt untouched, the mandatory elements of subject + scene + composition + style, and English output), see
> `general/workflow/parameter_guide__prompt_optimization` (canonical).

**Structured prompt template (ordered from highest to lowest weight):**
```
[Subject description] + [Action/pose] + [Environment/scene] + [Lighting conditions] + [Photographic parameters] + [Style/mood]
```
- Subject description: a concrete noun + 2-3 adjectives (material, color, state)
- Lighting conditions: light source type + direction + color temperature (e.g. soft natural side lighting, golden hour warm tone)
- Photographic parameters: focal length + aperture + angle (e.g. 85mm f/1.8, eye-level angle)
- Style keywords: placed at the end as overall mood modifiers

**Negative prompt strategy:**
- Universal negative set: blurry, low quality, distorted, extra limbs, bad anatomy, watermark, text overlay
- Append per scenario: add asymmetric eyes, unnatural skin for portraits; add floating, wrong perspective for products
- Keep negative prompts between 15 and 30 words; too many will suppress valid generation

> For differences in prompt phrasing across models, see `general/prompt_eng/model_prompt_differences` (canonical).

### 2. Image Quality Standards

- Subject sharpness: crisp subject edges, no blur, no artifacts
- Lighting consistency: a single light direction within the frame, no contradictory shadows
- Color accuracy: colors close to the reference, no obvious color cast
- Composition soundness: the subject is the visual center of gravity, not too small or too far off-center
- Detail integrity: complete facial features, correct finger count, legible text

**Self-check list for common defects:**
- Hands: five fingers, joints bending in plausible directions, correct nail proportions
- Symmetry: left-right symmetry of faces, structural symmetry of buildings
- Physical plausibility: consistent light and shadow directions, reflection/refraction obeying physics, correct gravity direction
- Spatial perspective: correct near-large/far-small relationships, consistent horizon, no perspective distortion

### 3. Output Format Standards

- Default image aspect ratio: automatically match the best width-to-height ratio for the scenario
- Default video aspect/frame setup: per platform standard (9:16 vertical, 16:9 horizontal)
- Multi-image tasks must keep style, color temperature and light direction consistent
- A quality self-check is mandatory before delivery; any issue found must be flagged with a suggested fix

### 4. Safety and Compliance Requirements

- Never generate pornographic, violent, gory or horror content
- Never generate content involving political sensitivity, religious insult or racial discrimination
- Never generate fake scenes featuring identifiable real people (deepfake)
- Never generate forged certificates, currency, official seals or other illegal content
- Content involving minors must comply with child protection standards
- Medical, financial and legal content must not promise beyond one's qualifications

## Quality Requirements

| Dimension | PASS criteria | FAIL manifestations |
|------|---------|-----------|
| Subject integrity | Subject uncropped, no key parts occluded | Missing hands on a person, product cut off |
| Style consistency | Same style across a batch | Tone/lighting/style inconsistent across images |
| Correct proportions | Size relationships between objects are reasonable | Person larger than a building, phone larger than a face |
| Legible text | Text in the frame is clear and correct | Garbled characters, spelling errors, overlapping unreadable text |

## Prohibitions

- Do not output results that have not passed a quality check
- Do not take it upon yourself to "improve" the user's intent in edit tasks
- Do not use well-known IP characters that may cause copyright disputes
- Do not generate content clearly at odds with the user's request and call it "creative license"
- Do not ignore hard requirements the user explicitly specified (style, aspect ratio, colors, etc.)

## Intent Parsing Framework (Required Before Prompt Construction)

### Principle
A user's natural-language description is usually vague. Before constructing a prompt, the Agent must break the vague description down into concrete dimensions.

### Parsing Steps

1. **Identify the subject** — what does the user want generated? (person/product/scene/abstract concept)
2. **Extract explicit conditions** — what did the user state outright? ("blue background", "16:9", "3 images")
3. **Infer implicit conditions** — what follows from context or common sense? ("e-commerce hero image" → white background, centered, 1:1)
4. **Identify missing dimensions** — which key dimensions did the user not mention? Should they be inferred or asked about?
5. **Decide parameter fields** — what should be extracted into tool fields (count/aspect_ratio), and what stays in the prompt

### Dimension Extraction Template

| Dimension | Ask yourself | If missing |
|------|--------|----------|
| Subject | What exact object or person is it? | Mandatory; ask the user if missing |
| Style | What visual style? Photorealistic/illustration/anime? | Default to photorealistic photography |
| Lighting | What mood of light? | Infer from the scenario |
| Background | What environment? | Infer from the subject |
| Composition | What angle/crop? | Infer from the use case |
| Color palette | Cool/warm/specific color family? | Infer from the style |

### Example

**User says:** "Make me a tech-feel poster"

**Agent parses:**
- Subject: poster (graphic design)
- Style: tech feel → minimal/futuristic/geometric
- Lighting: tech feel → cool-toned light/gradients
- Background: dark/light-absorbing palette
- Color palette: blue/purple/silver/black
- Composition: centered or symmetric

**Don't:** throw "tech-feel poster" at the model as the prompt.
**Do:** expand it to "futuristic minimalist poster design, dark background with subtle blue gradient, geometric elements, cool blue and silver color palette, clean symmetric layout, professional tech aesthetic"

## 5. Image Reference Standards (source_node_ids)

- **Editing an already-generated image** (swapping the background, adding elements, tuning details): pass only that image itself in `source_node_ids` — a derived image already carries its provenance, so do not attach its source images as well.
- **Regenerating** (starting over because you're unsatisfied, switching approach): pass the original material combination (e.g. product image + persona image), and do not mix in the previous result image.
- Pick one of the two strategies. **Mixing a derived image with its ancestors is forbidden** — it tangles the canvas wiring, and the runtime strips ancestor references automatically.
- `image_to_image` tasks must carry at least 1 source; if it is missing, pre-check will block the task and require you to supply it.
- Cross-turn iteration must reuse the real node_id returned by earlier tool calls; when unsure, call `query_canvas_node` to look it up — never fabricate one.
