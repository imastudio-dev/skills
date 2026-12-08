---
title: "AI Model Fitting and Try-On Rules and Texture Control Guide"
summary: "This document standardizes image generation quality for the AI model fitting module"
---

1. Core Goals
Reject blown-out highlights, heavy skin smoothing, and stiff wigs. Pursue the authentic visual style of "straight out of an iPhone camera", preserving real minor skin flaws, pore detail, and natural, voluminous hair strands.

2. Texture Control Prompt Matrix

📷 Scene and Camera Control: iPhone native camera style (iPhone Style)
Characteristics: documentary feel, casual everyday vibe, natural direct lighting, no retouched look.

Positive prompt: shot on iPhone, unedited photo, candid street snap, natural direct sunlight, normal exposure, everyday realistic lighting, captured on phone camera

Meaning: shot on an iPhone, unedited photo, candid street snapshot, natural direct sunlight, normal exposure, everyday realistic light and shadow, captured with a phone lens.

👩 Realistic Model Skin and Facial Correction
Characteristics: eliminate rubber faces and porcelain-doll skin; retain the normal texture of human skin.

Positive prompt: real skin texture, visible pores, natural skin goosebumps, standard human proportions, soft realistic smile, looking at camera, non-perfect skin

Meaning: real skin texture, visible pores, natural skin goosebumps, standard human body proportions, soft realistic smile, looking at the camera, non-perfect skin.

💇 Natural Hair Strands and Scalp Control
Characteristics: reject the "wire hair" and rigid wig-cap look common in AI output; pursue voluminous, realistic detail with flyaway strands.

Positive prompt: natural hair texture, loose hair strands, messy hair details, soft hair lighting, realistic hairline, natural wind-blown hair

Meaning: natural hair texture, loose hair strands, casual flyaway details, soft hair highlights, realistic hairline, hair moving naturally in the wind.

3. Negative Prompt Mandatory Constraints
The following terms must be added to the negative prompt box to filter out the AI plastic look, perfect fake faces, and wig-like hair:

plastic skin, fake face, airbrushed, CGI, 3D render, cartoon, anime, illustration, extra fingers, mutated hands, poorly drawn face, blurred, oversaturated, glossy skin, flawless skin, porcelain skin, perfect skin, plastic hair, solid hair, wig-like hair, unnatural hairline

Filter targets: plastic skin, fake face, heavy skin smoothing, CGI, 3D render, oversaturation, porcelain-doll skin, flawless skin, plastic-looking hair, blocky hair, wig-like hair, unnatural hairline.

4. Fitting Control Specifications
Edge blending: the boundary where the garment meets the AI model's body (neck, wrists, waist) must transition naturally; where hair strands fall over the clothing there must be natural shadows and interpenetration, avoiding mushy edges.

Realistic wrinkles: preserve the garment's original physical folds and drape; avoid the AI "ironing flat" the clothing surface during regeneration.
