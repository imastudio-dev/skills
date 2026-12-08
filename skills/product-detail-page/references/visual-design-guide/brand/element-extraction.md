---
title: "Brand Visual Consistency Reasoning Framework — Brand Visual Element Extraction Logic"
summary: "Given a logo, product image, or brand color, infer the visual direction and keep all assets on-brand via the 60-30-10 rule and shape cues."
---

# Brand Visual Consistency Reasoning Framework (Brand Visual Element Extraction Logic)

## Applicable Scenarios

When a user provides brand assets (logo, product image, brand colors, brand guidelines, etc.), the Agent must use this document for reasoning and decision-making so that brand visual unity is preserved across every generated image. Applicable scenarios include:

- User provides a logo and asks for a series of e-commerce assets
- User specifies brand colors and asks for multiple ad images
- User asks for brand-consistent multi-platform assets (hero image + Banner + Story)
- User provides existing brand assets and asks new assets to match them
- Building a visual system from scratch for a new brand

**Core principle**: Brand visual consistency is the foundation of consumer trust and brand recognition. Even when the user does not explicitly say "keep it consistent," the Agent should automatically maintain visual unity across all assets of the same brand.

---

## 1. Brand Visual Element Extraction Logic

When the user provides only a logo or product image without complete brand guidelines, the Agent must infer the brand visual direction from limited information.

### 1.1 Color Extraction and Allocation

Extract colors from the logo / product image and allocate them by the 60-30-10 rule:

| Extraction source | Role | Share | Application |
|---|---|:---:|---|
| Largest-area color in the logo/product | Primary | 60% | Background, large fills, ambient color |
| Second most prominent color in the logo/product | Secondary | 30% | Copy, decorative elements, dividers |
| Most vivid / highest-contrast color in the logo/product | Accent | 10% | CTA buttons, discount tags, highlights |

**Special handling rules**:

| Logo color characteristics | Handling |
|---|---|
| Black-and-white logo (achromatic) | Primary = product color or category-standard color; Secondary = grayscale; Accent = primary color of a benchmark competitor in the category |
| Single-color logo | Primary = logo color; Secondary = a lightness variant of the primary (+30% or -30%); Accent = complementary color |
| Two-color logo | Map directly to Primary and Secondary; Accent chosen from a mid-tone between the two, or a complementary color |
| Multi-color logo (≥3 colors) | Take the two largest-area colors as Primary/Secondary; Accent = the most vivid of the remaining colors |
| Gradient logo | Primary = gradient start color; Secondary = gradient end color; Accent = complementary color |

### 1.2 Shape Language Inference

The logo's shape characteristics map directly onto the overall visual style:

| Logo shape characteristics | Visual style | Execution |
|---|---|---|
| Many rounded corners / curves | Friendly / approachable | Rounded buttons, soft shadows, arc decorations |
| Many right angles / sharp corners | Professional / tech | Square borders, hard shadows, geometric decorations |
| Minimal line work | Minimal / premium | Generous whitespace, thin lines, restrained color use |
| Mixed shapes / rich detail | Lively / diverse | Layered decoration, rich detail |

### 1.3 Line Weight and Type Weight

| Logo line characteristics | Inferred type weight | Recommended type style |
|---|---|---|
| Very thin lines (hairline) | Light / Thin (100-300) | Premium serif, thin sans-serif |
| Medium lines (regular) | Regular / Medium (400-500) | Classic sans-serif, standard serif |
| Thick lines (bold) | Bold / Black (700-900) | Heavy sans-serif, high-impact type |
| Handwritten / irregular lines | No fixed weight | Script, brush type, expressive type |

### 1.4 Color Attribute Inference

| Logo color attributes | Inferred brand tone | Visual direction |
|---|---|---|
| High saturation + warm | Energetic, passionate, appetizing | Bright scenes, warm lighting, dynamic composition |
| High saturation + cool | Tech, trust, professional | Cool-toned scenes, blue/purple light effects, geometric elements |
| Low saturation + warm | Natural, organic, cozy | Natural light, earth tones, handmade texture |
| Low saturation + cool | Premium, restrained, luxurious | Soft light, gray tones, metallic texture |
| Achromatic (black/white/gray) | Minimal, classic, versatile | High-contrast black and white, single-color accents, negative-space design |

### 1.5 Combined Inference Flow

Starting from the logo / product image, infer in sequence: extract Primary/Secondary/Accent to establish the color scheme → analyze the shape language to settle the rounded-vs-square style → judge line weight to set the type-weight direction → analyze color attributes to set the overall tone → match a brand archetype (see Section 2). The final output is a brand visual specification summary (color scheme + style + materials + lighting).

---
