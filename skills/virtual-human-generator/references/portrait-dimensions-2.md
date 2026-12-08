---
title: "Portrait & Character Prompt Guide — Makeup, Wardrobe Scenes, Assembly Order, Common Mistakes"
summary: "Makeup, wardrobe and scene pairings for portrait prompts, plus assembly order and common mistakes."
---

# Portrait / Character Prompt Engineering Guide (Makeup · Wardrobe & Scene · Prompt Assembly · Common Mistakes)

## 5. Makeup Style Reference

Makeup should serve real people and real scenes; do not default to airbrushing skin into flawlessness. Even for high-end advertising, keep natural skin texture, visible pores, micro skin texture, and natural highlight rolloff.

| Style | Prompt description | Realism constraints |
|------|------------|------------|
| Bare-faced / natural makeup | no visible makeup, natural skin texture, soft brows, natural lip color | visible pores, peach fuzz, subtle oil distribution |
| Korean dewy | dewy skin finish, straight brows, gradient lips, fresh moisture | dewy but not plastic, fine pores, natural highlight rolloff |
| Chinese classical | traditional red lips, willow-leaf brows, refined powdered complexion | do not over-whiten; preserve facial structure and natural shadows |
| Western full glam | full coverage foundation, contoured cheekbones, bold lip color | full makeup but realistic skin texture, no waxy face |
| Smokey eye | dark smokey eyeshadow, realistic lashes, nude or dark lips | preserve skin texture around the eyes, lash layering, and moist eyes |
| Skincare campaign look | clean skincare look, hydrated skin, minimal makeup | warmer cheeks, cooler under-eye, natural lip variation |

## 6. Wardrobe → Scene Pairing

| Garment type | Recommended scene / background | Recommended lighting | Realism tips |
|---------|-------------|----------|-----------|
| Hanfu / period costume | courtyard / bamboo grove / landscape / historic architecture | natural light / golden hour | makeup and brow shape must match the cultural context |
| Evening gown | banquet hall / red carpet / dark background | side light / spotlight | avoid celebrity face; shoot like real event photography |
| Streetwear | graffiti wall / city street / rooftop | neon / natural light | candid movement and sensor grain can be added |
| Skincare / beauty | bathroom, vanity, window side, white wall | soft window light, overcast daylight | emphasize skin biology, no AI smoothing |
| E-commerce apparel | solid-color background, lifestyle interior, fitting room | soft studio key, clean daylight | product stays legible; people are premium but approachable |
| UGC creator | bedroom, cafe, street, travel destination | available light, phone-like realism | slight framing imperfection and natural movement are allowed |

> Suits, activewear, swimwear and other common garments follow general knowledge for scene and lighting, and the model will match them on its own; the table keeps only the pairings that are error-prone, culturally anchored, or strongly tied to e-commerce.

## 7. Lifestyle Layer

The Lifestyle Layer turns the person into a real consumer or real creator rather than a studio mannequin. Optional examples:

- morning skincare
- after shower
- before makeup
- after workout
- vacation glow
- winter dry skin
- office commute
- weekend cafe
- post-sun beach skin

Usage rules: lifestyle affects skin, hair strands, movement, and clothing. For example, after workout can add subtle sweat, flyaway hairs, relaxed breathing; winter dry skin can add slight dryness around cheeks, less glossy T-zone.

## 8. Emotion Layer

The Emotion Layer replaces exaggerated expressions with micro-expressions, so the subject's mood reads like a real shoot rather than a posed template. Recommended:

- soft smile
- thoughtful
- relaxed breathing
- calm confidence
- gentle eye warmth
- subtle asymmetry in expression
- candid half-smile

Avoid: frozen smile, blank stare, dead eyes, overly glamorous gaze. For eye realism, add catchlight, moist lower eyelid, realistic lashes.

## 9. Motion Layer

The Motion Layer uses body weight, breathing, and slight movement to free the subject from the mannequin pose. Recommended:

- weight shift
- natural neck tension
- candid movement
- hair adjustment
- breathing movement
- hand near collarbone
- slight shoulder turn

Do not pile on motion; one primary action plus one subtle body state is enough. In e-commerce product images, movement must not block the product, the makeup focus, or the garment silhouette.

## 10. Prompt Assembly Order

Human Realism V3.0 recommends assembling in the following order:

```text
Identity
→ Anatomy
→ Skin Biology
→ Hair
→ Lifestyle
→ Emotion
→ Motion
→ Clothing
→ Lighting
→ Camera
→ Background
→ Negative Constraints
```

For a portrait prompt this condenses to:

```text
[identity / age / region] + [facial anatomy and skin realism] + [hair / makeup / clothing] + [lifestyle scene] + [micro-expression / motion] + [lighting] + [lens / composition] + [background] + [negative constraints]
```

**Example:**

User says: "Generate a photo of an Asian woman, cinematic."

Agent parses:

- Gender: female
- Ethnicity / Region: East Asian; stay neutral when no region is specified
- Age: young adult, default 18-30
- Skin Biology: micro skin texture, fine pores, subtle oil distribution
- Emotion / Motion: calm confidence, relaxed breathing
- Lighting: cinematic must be expanded into direction, color temperature, and shadow
- Camera: 85mm portrait lens, sensor grain, natural lens softness

Output prompt:

```text
Young East Asian woman in her mid-twenties with balanced facial anatomy,
fine pores, micro skin texture, subtle oil distribution, natural lip variation,
long straight black hair with a few flyaway hairs, wearing a dark silk blouse,
looking at camera with calm confidence and gentle eye warmth, slight shoulder turn
and relaxed breathing. Warm directional key light from upper left creating soft cheek
shadows and natural highlight rolloff, shallow depth of field with blurred urban
background. Shot on an 85mm portrait lens, eye-level angle, subtle sensor grain,
micro contrast, natural lens softness. Negative: AI beauty face, plastic skin,
excessive symmetry, over-retouching, CGI look, mannequin pose.
```

## 11. E-commerce Portrait Rules

Prioritize generating:

- real consumers
- lifestyle creators
- premium but approachable people
- believable ecommerce models
- realistic skincare / fashion campaign portraits

Avoid:

- celebrity faces
- AI influencer look
- over glamour
- mannequin pose
- impossible product usage pose
- over-smoothing that distorts the product, makeup, or skin texture

## 12. Universal Negative Prompt

The Universal Negative Prompt suppresses AI face, plastic skin, mannequin poses, and over-retouching. Append the generic negatives to the end of the prompt as needed:

```text
AI beauty face, plastic skin, excessive symmetry, over-retouching, CGI look,
mannequin pose, unrealistic anatomy, waxy face, porcelain perfection,
blurred facial features, dead eyes, celebrity face, AI influencer look,
over-sharpened skin, airbrushed skin, duplicated features
```

## 13. Common Mistakes

| Mistake | Correct approach |
|------|----------|
| "beautiful Asian woman" is too vague | specify age, regional granularity, skin condition, hairstyle, expression, and scene |
| "cinematic lighting" left unexpanded | specify light direction, color temperature, shadow depth, and skin highlight rolloff |
| Writing only flawless / porcelain skin | change to natural skin texture, fine pores, micro skin texture |
| Cultural clash such as period costume with Korean-style brows | check consistency of makeup, hair, garment, era, and scene |
| Describing only the person, never the background | at minimum specify background type, depth of field, and light source |
| Prompt is pure adjective stacking | use concrete nouns, anatomical structure, and shootable parameters |
| Portrait is overly symmetrical and looks AI | add subtle asymmetry, realistic skin detail, no excessive symmetry |
| Pose looks like a mannequin | add weight shift, relaxed breathing, or candid movement |
| E-commerce image looks like a celebrity editorial | add real consumers, premium but approachable, no celebrity face |
