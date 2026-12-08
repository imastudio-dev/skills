---
title: "Core Color Specification — Prompt Color Descriptor Glossary"
summary: "Formula for color in prompts: modifier + color name + HEX + finish + placement, plus lightness, saturation and material modifier tables…"
---

# Core Color Specification and Palette System (Prompt Color Descriptor Glossary)

## 5. Prompt Color Description Specification

### 5.1 Color Description Formula

Every color description inside a prompt must follow this structure:

```
[color modifier] + [color name] + [(HEX value)] + [material/finish modifier] + [application placement]
```

**Examples**:
- `soft blush pink (#F5E6E0) matte finish background`
- `deep terracotta (#C8553D) glossy accent button area`
- `warm matte gold (#D4A574) metallic text elements`

### 5.2 Color Modifier Reference Tables

| Lightness level | Modifier (EN) | Approximate lightness | Example HEX |
|---|---|---|---|
| Very deep | deep, dark, rich | Very deep | `#1A1A2E` `#263238` |
| Dark | dark, muted dark | On the dark side | `#37474F` `#5D4037` |
| Medium | medium, muted, dusty | Medium | `#78909C` `#8D6E63` |
| Light | soft, light, gentle | On the light side | `#FFAB91` `#A8D5BA` |
| Very light | pale, pastel, whisper | Very light | `#F5E6E0` `#E8F5E9` |
| Near-white | near-white, off-white | Close to white | `#FFF9F0` `#F8F9FA` |

| Saturation level | Modifier (EN) | Approximate saturation |
|---|---|---|
| Low saturation | muted, desaturated, greyed | Low |
| Medium saturation | natural, balanced | Medium |
| High saturation | vivid, vibrant, saturated | High |
| Very high saturation | electric, neon, fluorescent | Very high |

### 5.3 Material / Finish Modifiers

| Modifier | Visual effect | Applicable scenarios |
|---|---|---|
| matte | Non-reflective, soft | Skincare, minimalist design, artistic and editorial styles |
| glossy | High gloss, reflective | Digital products, automobiles, cosmetics |
| metallic | Metallic texture | Gold/silver elements, luxury goods |
| frosted | Frosted, semi-transparent | Glassware, tech-forward interfaces |
| gradient | Gradient transition | Modern design, tech style, sportswear brands |
| flat | Flat solid fill | Illustration style, minimalist UI |

### 5.4 Quick Safe Color Pairing Table

The Agent can consult this table directly when building a prompt, to choose safe background-and-text color combinations.

| Background color range | Background HEX examples | Safe body text color | Safe headline color | Safe CTA button color | CTA button text |
|---|---|---|---|---|---|
| **Light** | `#FFFFFF` `#F5F5F5` `#FFF3E0` `#F0F4F8` | `#1A1A1A` ~ `#333333` | `#000000` ~ `#1A1A1A` | `#D32F2F` `#E65100` `#1565C0` | `#FFFFFF` |
| **Dark** | `#1A1A2E` `#121212` `#0D1117` `#263238` | `#F5F5F5` ~ `#FFFFFF` | `#FFFFFF` | `#FF6B35` `#00E676` `#FFD740` | `#000000` ~ `#1A1A1A` |
| **Mid-tone** | `#78909C` `#9E9E9E` `#8D6E63` | ⚠️ Contrast danger zone | ⚠️ Contrast danger zone | ⚠️ Contrast danger zone | — |

Mid-tone backgrounds are a contrast danger zone: use mid-tones only as accent colors and never as a background that carries text. For the background, switch to a darker or lighter version of the same hue family instead; or overlay a light or dark semi-transparent block and place the text on top of it.
