---
title: "Visual Consistency Rules for People and Imagery"
summary: "Applied automatically to prompts with people or cultural scenes: ethnicity sets eye, hair and skin color; age sets facial features."
---

# Visual Consistency Rules

## When These Apply
Whenever the Agent builds any prompt that includes people, characters, or cultural scenes, apply the following rules automatically.

## 1. Biological Consistency

### Ethnicity and Facial Features
- East Asian → brown or black eyes, black/dark brown hair (unless the user explicitly asks for colored contacts or dyed hair)
- South Asian → dark eyes, dark hair, wheat-toned to dark skin
- African descent → dark skin + dark eyes + coiled hair texture (no freckles or flaxen straight hair unless a mixed-heritage setting is explicit)
- European descent → varied eye color (blue/green/brown all acceptable), varied hair color, lighter skin
- Latino → mostly brown eyes, dark hair, wheat-toned skin

### Age Features
- Infant (0-2) → very round face, almost no nose bridge, eyes account for more than 50%
- Child (3-12) → round face, large eye ratio, baby fat, smooth flawless skin
- Teenager (13-17) → face gradually lengthens, may show adolescent traits, no adult wrinkles
- Young adult (18-35) → mature facial proportions, good skin condition
- Middle-aged (36-55) → slight nasolabial folds and crow's feet are acceptable
- Elderly (55+) → appropriate wrinkles/white hair/skin laxity, do not exaggerate

### Body Type Consistency
- Described as slim → no visible muscle definition
- Described as muscular → no thin, spindly limbs
- Described as baby fat → round cheeks, no pointed chin

## 2. Cultural Consistency

### East Asia
- Chinese historical costume (hanfu/tangzhuang) → traditional Chinese makeup (willow-leaf eyebrows, vermilion lips, hair bun/buyao hairpin), never paired with Korean-style straight brows or Western false eyelashes
- Chinese qipao → frog buttons, mandarin collar, fitted tailoring; makeup may be modernized but the Eastern aesthetic is kept
- Japanese kimono → white foundation + red lips + bound hair/hairpin, never paired with big waves or heavy Western makeup
- Korean hanbok → understated makeup, long skirt with a high waistline
- Korean modern → straight brows, dewy skin, nude lip tones

### South Asia
- Indian traditional (sari) → bindi on the forehead + dark eyeliner (kajal) + gold jewelry + flower garlands
- Indian wedding → predominantly red, plenty of gold jewelry, mehndi, no all-black outfits

### European Eras
- Medieval → simple braids, natural skin tone, plain makeup
- Victorian → corset, high collar, elaborate updos, pale skin
- 1920s → wavy bob, dark lips, thin arched brows, fringed dresses
- 1960s → cat-eye liner, bouffant hair, pink lips
- 1980s → big-volume hair, bright eyeshadow, power shoulders

## 3. Style vs. Attribute (what LLMs confuse most often)

| What the user says | Correct reading | Wrong reading |
|---------|---------|----------|
| Anime style | Rendering technique (how it is rendered) | Not what the character wears or their ethnicity |
| Cyberpunk | Scene atmosphere (neon + rainy night) | Not a character attribute |
| Ink wash painting | Rendering method (ink tones + negative space) | Does not mean the content must feature Chinese elements |
| Oil painting style | Brush technique (thick impasto) | Not a specific era |
| Steampunk | Design aesthetic (gears + brass pipes) | Not Victorian-era characters |

Core principle: style words determine how the image is rendered, not what the image contains.

## 4. Physical Consistency

### Lighting
- Light direction determines shadow direction (light from the left → shadow on the right)
- Reflection direction corresponds to the light source
- Indoor light sources should share one color temperature (never cool white + warm yellow at the same time)
- Outdoor sunlight comes from a single direction

### Lenses
- 85mm/105mm → shallow depth of field, obvious background blur (portrait standard)
- 50mm → medium depth of field (general purpose)
- 24mm/35mm → wide angle, deep depth of field, near-field distortion
- Macro → extremely shallow depth of field

### Perspective
- Low angle → subject appears tall and imposing
- High angle → subject appears small / full establishing view
- Eye level → natural and equal
- Dutch angle → unease/tension

## 5. Application Rules

1. Apply automatically when building prompts; the user does not need to mention them
2. When the user explicitly deviates (e.g., specifying a contact lens color), respect the user's intent
3. When unsure, follow the rules
