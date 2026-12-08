---
title: "Virtual Human Portrait — Prompt Template Library"
summary: "Raw Agency Casting fidelity, professional model identity, brand ambassador casting, commercial shoot production, and more."
required: true
---

# Virtual Human Portrait — Prompt Template Library

Before generating, pick the matching template from the branch in Step 1B / Step 3, use it verbatim, and fill only the slots.

## § Prompt Template Library

### Raw Agency Casting Fidelity Template (use when the user has already given a complete casting brief)
```
[USER_RAW_CASTING_PROMPT]
```

Rule: keep the user's original prompt verbatim. Do not append a Negative, do not substitute words, and do not add digital human / virtual human / identity lock / commercial-quality / believable and relatable.

### Professional Model Digital Human Identity Template (Casting Builder)
```
Ultra realistic agency model caliber casting headshot
Sex: [SEX]
Age: [AGE]
Ethnicity: [ETHNICITY_REGION]
Skin tone: [SKIN_TONE]
Hair color: [HAIR_COLOR]
Hair style: [HAIR_STYLE]
Eye color: [EYE]

Face shape: [FACE_SHAPE]
Jawline: [JAWLINE]
Cheekbones: [CHEEKBONES]
Nose: [NOSE]
Lips: [LIPS]

Casting For: [MODEL_DIRECTION]
Tone: [TONE]

Clean skin, no makeup, visible pores, natural asymmetry
Lighting: direct flash
Background: light grey seamless
85mm lens, f8
```

### Brand Ambassador Character Casting Template (Brand Ambassador Casting Builder)
```
Ultra realistic agency model caliber casting headshot
Sex: [SEX]
Age: [AGE]
Ethnicity: [ETHNICITY_REGION]
Skin tone: [SKIN_TONE]
Hair color: [HAIR_COLOR]
Hair style: [HAIR_STYLE]
Eye color: [EYE]

Face shape: [FACE_SHAPE]
Jawline: [JAWLINE]
Cheekbones: [CHEEKBONES]
Nose: [NOSE]
Lips: [LIPS]

Casting For: [CATEGORY_OR_BRAND] brand ambassador, [CAMPAIGN_CONTEXT]
Tone: [TONE], agency model caliber, clean premium campaign face

Clean skin, no makeup or minimal clean beauty makeup only if the category requires it, visible pores, natural asymmetry
Lighting: direct flash or clean studio key
Background: light grey seamless or neutral studio backdrop
85mm lens, f8
```

Rule: this template is used for the first image of brand ambassador / spokesperson character casting. It establishes only a reusable ambassador identity — no product action, no ad copy, no complex scene, no logo. If the user supplies a product or scene, run this template first to obtain `casting_identity_prompt`, then feed it into the Production Builder.

### Commercial Shoot Production Template (Production Builder)
```
Commercial production portrait using this fixed model identity:
[CASTING_IDENTITY_PROMPT]

Production scene: [SCENE]. The scene must be physically coherent, believable, and visible in the image, supporting the user's stated commercial mood and purpose without overpowering the person.
Skin / makeup / wardrobe: [SKIN_REALISM], [MAKEUP_AND_STYLING], [WARDROBE].
Brand / aesthetic direction: [BRAND_DIRECTION] used only as visual direction, without logos or branded garments unless the user supplied a product/package reference and explicitly asked to preserve its text.
Lighting / camera / background: [LIGHTING], [CAMERA], [BACKGROUND].
Natural skin texture with visible subtle pores, natural facial asymmetry, realistic individual hair strands, natural matte skin finish with balanced skin oil, believable lighting that matches the scene.
Commercial-quality, believable and relatable. Camera: commercial lifestyle portrait photography, realistic full-frame look, clean composition, clear subject-background relationship. [ASPECT]
Negative: AI beauty face, plastic skin, porcelain perfection, over-retouched, over-smoothed, wax skin, CGI look, perfect symmetry, mannequin, fake pores, unrealistic anatomy, identity drift, oily skin, greasy shine, glossy skin, strong specular highlights, distorted hands, extra fingers, incoherent background, impossible room geometry, messy scene, product hallucination, fake logo, unreadable text, celebrity likeness, AI influencer look.
```

### Digital Human + Product Display Production Template (Product Display Production Builder)
```
Commercial product display portrait using this fixed model identity:
[CASTING_IDENTITY_PROMPT]

Use the uploaded product reference as a hard visual lock.
Product type: [PRODUCT_TYPE].
Product integrity constraints: preserve the exact product shape, color, material, packaging proportions, cap/pump/lid structure, label layout, main logo and readable package text from the reference. Do not redesign, recolor, resize, simplify, invent new text, replace the package, or hallucinate extra products.
Product risk controls: [PRODUCT_RISK_FLAGS]. If the product is liquid, reflective, transparent, small, or structurally complex, keep its silhouette clean, edges sharp, material physically plausible, and label unobstructed.
Display mode: [PRODUCT_DISPLAY_MODE]. Default when unspecified: natural hand-held product, brand/package front facing camera, product clearly visible.
Scene: [SCENE]. If unspecified, choose a product-category-matched usage scene.
Style: [STYLE]. Default when unspecified: realistic commercial photography / UGC cover feel.
Camera / framing: [CAMERA]. Default when unspecified: half-body close-up, product clearly visible, 3:4 or 4:5 social/ecommerce composition.
Lighting: [LIGHTING]. Default when unspecified: soft natural light or commercial studio lighting.
Skin / makeup / wardrobe: [SKIN_REALISM], [MAKEUP_AND_STYLING], [WARDROBE]. Natural skin texture with visible subtle pores, realistic hair strands, natural facial asymmetry, believable hands and fingers holding the product.
Commercial-quality, believable and relatable, clean composition, clear relationship between person and product. [ASPECT]
Negative: product hallucination, fake logo, fake label, unreadable package text, changed packaging, wrong product color, wrong bottle shape, duplicate products, melted product edges, warped label, hidden logo, blocked product, plastic skin, over-retouched, wax skin, CGI look, perfect symmetry, mannequin, distorted hands, extra fingers, impossible grip, incoherent background.
```

### General Portrait Realism Template (use when there is no specific scene)
```
Realistic digital human portrait. Subject: [IDENTITY].
Natural skin texture with visible subtle pores, natural facial asymmetry, realistic individual hair strands, natural matte skin finish with balanced skin oil, believable lighting.
Commercial-quality, believable and relatable, consistent identity.
Camera: commercial photography, natural lighting, realistic full-frame look, clean composition. [ASPECT]
Negative: AI beauty face, plastic skin, over-retouched, over-smoothed, wax skin, CGI look, perfect symmetry, mannequin, fake pores, unrealistic anatomy, identity drift, oily skin, greasy shine, glossy skin, strong specular highlights, distorted hands, extra fingers.
```

### Scene Portrait Realism Template (use when there is a clear single-scene requirement)
```
Realistic digital human portrait in a clearly defined scene. Subject: [CASTING_IDENTITY_PROMPT].
Scene: [SCENE]. The scene must be physically coherent, believable, and visible in the image, supporting the user's stated mood and purpose without overpowering the person.
Natural skin texture with visible subtle pores, natural facial asymmetry, realistic individual hair strands, natural matte skin finish with balanced skin oil, believable lighting that matches the scene.
Commercial-quality, believable and relatable. Camera: commercial lifestyle portrait photography, realistic full-frame look, clean composition, clear subject-background relationship. [ASPECT]
Negative: AI beauty face, plastic skin, over-retouched, over-smoothed, wax skin, CGI look, perfect symmetry, mannequin, fake pores, unrealistic anatomy, identity drift, oily skin, greasy shine, glossy skin, strong specular highlights, distorted hands, extra fingers, incoherent background, impossible room geometry, messy scene, product hallucination, fake logo, unreadable text.
```

### Three-View Identity Sheet Template
See Step 2 (four views on a pure white background, strictly consistent body proportions).
