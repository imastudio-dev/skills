---
title: "Model Fitting — Prompt Template Library"
summary: "Four English prompt templates: Amazon main image, studio three-shot set, lifestyle, and product focus."
required: true
---

# Model Fitting — Prompt Template Library

Read this page before every image generation. You must use the English body of the matching template verbatim, filling in slots only, and never delete the `Negative:` section.

## § Prompt Template Library

Every image prompt must be taken from this library: copy the English line by line, replacing only the `[PRODUCT DESCRIPTION]` / `{ITEM WORN}` / `{POSE DETAIL}` / `{SCENE HINT}` placeholders. **The Negative section must be preserved.**

### § A · Amazon Main Image Template (image_purpose = amazon_main)

```
Amazon main product image.
Pure white seamless background (#FFFFFF).
Commercial apparel catalog photography of a real model wearing [PRODUCT DESCRIPTION].
Retail fashion catalog style.
Garment-focused presentation.
Model poses naturally with {POSE DETAIL: relaxed front / 3-quarter turn / detail mid-shot / side stance}, including subtle body movement and natural hand placement.
Soft even studio lighting.
Full-frame DSLR photography.
85mm lens.
RAW photo aesthetic.
Real-world commercial apparel photoshoot.
The model is wearing: {ITEM WORN}.

Negative:
CGI, 3D render, mannequin, doll face, wax skin, plastic skin, over-smoothed skin, beauty filter, over-retouched, AI-generated look, anime, illustration, painting, distorted anatomy, blurry, low quality
```

### § B · Studio Three-Shot Template (image_purpose = studio_three, default)

#### § B.1 · Front

```
Keep the same model identity and body proportions.
Create a completely different front-facing fashion pose from the reference image. The pose must not resemble the reference image in any limb position, torso angle, or stance.
Commercial studio fashion photography.
Clean seamless backdrop (white / soft gray) with a very subtle hint of color tone.
Professional studio lighting: soft key light + fill light + gentle rim light, even exposure, realistic shadows.
Natural grounding shadow under the subject.
The composition, framing, and crop should be naturally determined by the model pose and product presentation requirements.
Pose must be structurally different while remaining natural, realistic, and wearable-focused.
Natural skin texture with visible pores, fine facial details, subtle real skin imperfections. No over-smoothing.
Realistic fabric drape and true-to-life photographic detail.
The model is wearing: {ITEM WORN}.

Negative:
CGI, 3D render, mannequin, doll face, wax skin, plastic skin, over-smoothed skin, beauty filter, over-retouched, AI-generated look, fashion editorial, anime, illustration, painting, distorted anatomy, blurry, low quality
```

#### § B.2 · Side

```
Keep the same model, outfit, and studio setting.
Generate a natural side-facing fashion pose (approximately 60–90 degrees angle) different from the reference image.
Commercial studio shoot with consistent background and lighting.
The model is positioned in a clear side orientation, naturally showing the garment silhouette, structure, and drape from the side view.
Soft studio lighting with realistic shadows.
Natural skin texture, visible pores, realistic fabric drape, true-to-life photographic detail.
The model is wearing: {ITEM WORN}.

Negative:
CGI, 3D render, mannequin, doll face, wax skin, plastic skin, over-smoothed skin, beauty filter, over-retouched, AI-generated look, anime, illustration, painting, distorted anatomy, blurry, low quality
```

#### § B.3 · Back

```
Keep the same model, outfit, and studio setting.
Generate a natural back-facing fashion pose different from the reference image.
Commercial studio shoot with consistent background and lighting.
The model is positioned with her back fully facing the camera, in a natural and relaxed standing posture suitable for garment presentation.
The pose should clearly emphasize the back structure, fabric drape, and silhouette of the outfit.
Soft studio lighting with realistic shadows.
Natural skin texture, visible pores, realistic fabric drape, true-to-life photographic detail.
The model is wearing: {ITEM WORN}.

Negative:
CGI, 3D render, mannequin, doll face, wax skin, plastic skin, over-smoothed skin, beauty filter, over-retouched, AI-generated look, anime, illustration, painting, distorted anatomy, blurry, low quality
```

### § C · Lifestyle Template (image_purpose = lifestyle)

```
Reference image identity.
Keep same model and main clothing item.
Generate a natural lifestyle fashion scene in a realistic environment suitable for the outfit. {SCENE HINT: select the most appropriate setting from outdoor (street, grass field, park, garden, seaside) or indoor (café, apartment, hotel, corridor); if scene_image or custom_scene is provided, restrict to that environment}.
The model's pose, framing, and viewing direction should be naturally determined by the scene, outfit, and composition balance.
Optionally add styling-compatible accessories (hat, shoes, bag) that match the outfit and remain coherent in style.
Candid, unposed lifestyle photography.
Soft natural daylight with realistic shadows and depth.
Natural skin texture, visible pores, realistic fabric drape, true-to-life photographic detail.
The model is wearing: {ITEM WORN}.

Negative:
studio seamless background only, staged runway pose, CGI, 3D render, doll skin, wax skin, plastic skin, over-smoothed skin, beauty filter, over-retouched, anime, illustration, painting, artificial lighting look
```

### § D · Product-Focus Template (category ∈ shoes / bag / underwear, or a single-item focus shot within a multi-category set)

Used for detail-page-level close-ups where "no face is needed and the focus is on product structure." **No face does not mean the model disappears**: the lower-body outfit / hand / wrist remain part of the identity anchor, and the colors stay coordinated with the full look.

```
Reference image identity.
Keep the same model body and outfit-context as the reference; the model's face and upper body may be out of frame or softly blurred, but the model's presence is implied through {IDENTITY HINT: lower-body clothing color and material coherent with the outfit AND identical to the bottom used in shots 3–4 of this session (same color, material, length) / hand / wrist / posture}.
Commercial catalog product-focus shot.
{FRAMING: legs_and_feet close_up / ankle top-down / hand-held detail / half_body cropped as per framing_brief}.
Camera {CAMERA ANGLE: low-angle 3/4 side (-5°~-15°) for silhouette / top-down 3/4 (down 15°~25°) for surface detail / eye-level for hand-held}.
The product ({ITEM WORN}) must occupy at least {PRODUCT DOMINANCE: 60% for legs_and_feet, 80% for ankle top-down, 50% for hand-held} of the frame, with structure, material, and hardware clearly visible.
Clean seamless backdrop (soft neutral gray / wood floor / marble / concrete) with a subtle grounding shadow; avoid busy environment that distracts from the product.
Soft directional studio lighting reveals product material (leather grain / knit texture / metal shine) without harsh highlight blowout.
Real-world commercial product photography aesthetic. Full-frame DSLR, 85mm lens equivalent.
Natural skin texture on any visible skin area (hand, wrist, calf, ankle); no over-smoothing, no beauty filter.
The model is wearing: {ITEM WORN}.

Negative:
face fully visible in frame (this is a product-focus shot), floating product without body context, disembodied product hovering, distorted toes (extra toes / fused toes / warped digits), asymmetric left-right shoes, wrong heel height compared to reference, CGI, 3D render, mannequin, doll skin, plastic material look, over-smoothed skin, beauty filter, AI-generated look, anime, illustration
```

**Suggested must_show for the shoes category (in shot_allocation order):**
1. shoe silhouette side profile, heel height, toe shape, side stitching or hardware
2. shoe upper full view, straps or laces or buckles, fit against foot arch

**bag category must_show (for the 4th hand-held close-up):**
- bag hardware close-up (clasp / logo plate / chain link), hand naturally holding, wrist visible for scale

**underwear category: this template does not apply (no product-focus close-ups for underwear, to avoid sensitive areas)**; underwear Shot 4 follows § C with an added outer layer.

---
