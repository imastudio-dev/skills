---
title: "Portrait / Character Prompt Engineering — Dimension Extraction, Ethnicity, Age, Lighting"
summary: "Portrait prompt dimension extraction: ethnicity, age, and lighting mapping — check when writing character appearance."
---

# Portrait / Character Prompt Engineering Guide (Dimension Extraction and Ethnicity, Age, Lighting Mapping)

## When to Use

When generating images or videos that contain people or characters, use this guide to extract dimensions and build high-quality prompts. The goal of Human Realism Knowledge Base V3.0 is to generate real people, not AI-perfect faces. It applies to e-commerce models, skincare advertising, fashion editorials, UGC creators, virtual KOLs, and lifestyle portraits.

Default strategy: unless the user explicitly requests heavy beauty retouching, anime, CG, or ad-grade retouching, portrait prompts should preserve real skin, hair, gaze, posture, and lens artifacts, and avoid plastic skin, AI smoothing, porcelain perfection, and excessive symmetry.

## 1. Core Dimension Extraction Framework

When a portrait generation request arrives, analyze user intent across the following dimensions. When the user has not specified something, fill in neutral, realistic, shootable defaults; do not proactively impose ethnic stereotypes.

| Dimension | Required / Optional | Example Values | Generation Notes |
|------|---------|--------|---------|
| Gender | Required | female, male, non-binary | Describe only information the user specified or that the semantics require |
| Age Range | Required | child, teen, young adult (18-30), adult (30-45), mature (45+) | Bind to real skin condition, facial proportions, and neck texture |
| Ethnicity / Region | Recommended | East Asian, South Asian, European, African, Latin, Southeast Asian | Prefer regional and cultural context over stereotyped facial templates |
| Occupation / Lifestyle | Recommended | skincare user, fashion buyer, UGC creator, office worker, athlete | Determines posture, setting, clothing, and skin condition |
| Personality | Optional | calm, confident, approachable, thoughtful | Express through micro-expressions; do not pile on "beautiful woman" labels |
| Facial Anatomy | Recommended | face shape, jawline, cheekbones, brow bone, eye socket, nose bridge | Use anatomical structure instead of abstract aesthetic terms |
| Skin Biology | Recommended | irregular pore size, micro skin texture, peach fuzz, natural highlight rolloff | Real skin first; keep fine pores, vellus hair, and color variation |
| Hair / Makeup / Clothing | Recommended | baby hairs, flyaway hairs, natural makeup, linen shirt | Consistent with age, setting, and cultural context |
| Emotion / Motion | Recommended | soft smile, relaxed breathing, weight shift, candid movement | Avoid mannequin pose and stiff expressions |
| Lighting | Required | window light, overcast daylight, golden hour, soft studio key | Specify direction, color temperature, and shadow depth |
| Camera Reality | Recommended | 50mm, 85mm, sensor grain, micro contrast, natural lens softness | Make the image look as if shot on a real camera |
| Negative Constraints | Recommended | no AI beauty face, no plastic skin, no excessive symmetry | Used to suppress AI faces and over-retouching |

## 2. Identity Layer

The Identity Layer covers Gender, Age, Expanded Ethnicity, Region, Occupation / Lifestyle, and Personality. When writing identity, make the person read like a real consumer or a real creator, not an abstract model.

### Expanded Ethnicity / Region Reference

| Region | Available Sub-regional Descriptors |
|------|-------------|
| Europe | Scandinavian, British, French, German, Italian Mediterranean, Spanish, Eastern European |
| East Asia | Northern Chinese, Southern Chinese, Japanese, Korean, Taiwanese |
| Southeast Asia | Thai, Vietnamese, Filipino, Indonesian, Malaysian |
| South Asia | Indian, Pakistani, Sri Lankan |
| Africa | West African, East African, African American, Afro-Caribbean |
| Latin America | Mexican, Brazilian, Colombian, Argentinian |

Usage rules:

1. Ethnicity and region serve as reasonable inference for identity, culture, clothing, life setting, and skin undertone; they do not equal a fixed set of facial features.
2. When the user says only "Asian woman" or "Western man", continue to fill in age, finer regional granularity, setting, real skin condition, and lens language.
3. Do not write discriminatory or exaggerated descriptions; do not force features such as monolids, high nose bridges, or deep skin tone onto any particular ethnic group.
4. When the user explicitly specifies concrete features, user intent takes priority; when unspecified, use neutral and reasonable defaults.

## 3. Facial Feature Generation Principles

Generate according to the user's specific description of facial features (eye shape, nose shape, skin tone, hair color, etc.); when the user has not specified, take a neutral and reasonable default consistent with the overall intent, and **do not proactively impose ethnic stereotypes**. When concrete descriptive terms are needed, consult `feature_lexicon`.

Human Realism V3.0 requires describing anatomy first, rather than beauty labels: face shape, jawline, chin, cheekbones, brow bone, eye socket, nose bridge, lip volume, neck transition, collarbone. Avoid writing only beautiful, perfect, flawless, supermodel face.

## 4. Age → Real Skin Condition and Facial Feature Mapping

| Age Range | Skin Condition | Facial Proportions / Structure | Prompt Keywords |
|--------|---------|--------------|---------------|
| Children (3-12) | Delicate and soft but retains natural ruddiness and fine vellus hair; do not write adult makeup | Round face, more prominent facial fat, larger eye proportion | youthful, innocent, rosy cheeks, soft baby skin texture |
| Teenagers (13-17) | Clear, may show mild adolescent features, small blemishes, natural shine | Face still lengthening; contours not fully mature | fresh-faced, bright eyes, natural skin texture, slight skin variation |
| Young Adult (18-30) | smooth collagen, fine pores, subtle oil distribution; do not use porcelain perfection | Mature proportions, defined contours that may still show slight asymmetry | micro skin texture, fine pores, natural highlight rolloff, soft facial asymmetry |
| Adult (30-45) | subtle smile lines, light pigmentation, realistic elasticity | Stable contours, slight dynamic lines around the eyes and mouth | subtle laugh lines, realistic elasticity, warmer cheeks, cooler under-eye |
| Mature (45+) | crow's feet, nasolabial folds, neck texture, mature glow | More visible skin laxity and neck transition | graceful aging, mature glow, neck texture, natural wrinkles |

Do not write skin color as a single shade only; a real portrait can include local variation such as warmer cheeks, cooler under-eye, pink nose edge, darker forehead, and natural lip variation.

## 5. Lighting Realism

Lighting treatments (cinematic, soft light, golden hour, neon, etc.) are general style knowledge, but the prompt must specify shootable parameters:

- light direction: front-left key light, side light, back light, window light
- color temperature: warm golden hour, neutral daylight, cool overcast daylight
- shadow depth: soft shadows, defined cheek shadow, gentle under-eye shadow
- skin response: natural highlight rolloff, subtle subsurface scattering, realistic specular highlights

Do not write only cinematic lighting; you need to state where the light comes from, what shadow it casts on the face, and whether the color temperature leans warm or cool.

## 6. Camera Reality

Portrait realism needs lens and sensor artifacts. Add as required:

- Full-frame DSLR or mirrorless camera
- 50mm / 85mm portrait lens
- eye-level angle, shallow depth of field, natural lens compression
- sensor grain, micro contrast, natural lens softness
- realistic skin detail, not over-sharpened, not waxy

Usage rules: e-commerce hero images should be crisper and more restrained; UGC and lifestyle images may retain slight sensor grain and candid movement; high-end advertising may use more precise lighting design, but should still avoid the AI influencer look.
