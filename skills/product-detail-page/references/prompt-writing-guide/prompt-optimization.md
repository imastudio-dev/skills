---
title: "Parameter Guide — Prompt Optimization"
summary: "Edit tasks (reference image + edit request) must not rewrite the user prompt; only new generations get optimized."
---

# Parameter Guide — Prompt Optimization

## 1. Prompt Engineering

### 1.1 Task Type Identification

**Key principle**: never touch the user's prompt in edit tasks!

| Task Type | Characteristics | Prompt Handling |
|---------|------|-----------|
| **New Generation** (text-to-image) | User asks for a brand-new image/video | ✅ Optimize the prompt |
| **Edit Task** (image-to-image) | User supplies a reference image + edit instructions | ❌ **Keep as-is** |

**Why are edit tasks not optimized?**
- The user's prompt is a **precise edit instruction**
- Optimizing it without permission may distort the user's intent
- Example: "change the background to blue" → do not expand it into "deep blue ocean background, shimmering with light..."

### 1.2 Prompt Optimization Rules (new generation tasks only)

#### General Principles

**Must include**:
- Subject, background environment, composition and framing
- Style (defaults to realistic photo style when unspecified)
- Color, texture, material, lighting atmosphere
- Expression, pose, props (if applicable)
- Visible text content (if required)

**Banned terms** ⚠️:
```
hyper-realistic, very detailed, vibrant, breathtaking, stunning,
cinematic, epic, 8K, Unreal Engine, dramatic lighting, volumetric lighting
```

**Language rules**:
- Non-English → implicitly translate to English
- Text that must appear → keep in its original language

**Length tiers**: 100–300 words for routine tasks; 300–800 words for complex tasks (multi-element e-commerce posters, storyboards, high-fidelity replication, etc.), which must accommodate precise details (color values, materials, construction, layout); when exceeding 800 words, self-check and delete decorative words that carry no information — length always serves fidelity and executability

### 1.3 Video Generation Supplement (Camera Movement Language)

**Video = Image + Camera Movement**

#### Camera Movement Quick Reference

| Type | Movement | English | Emotional Effect |
|------|------|------|---------|
| **Basic** | Static | Static | Dialogue, still life |
| | Pan | Pan | Reveal the environment |
| | Dolly | Dolly In/Out | Emphasis / reveal |
| | Tracking | Tracking | Character movement |
| | Orbit | Orbit | Product showcase |
| | Crane | Crane Up/Down | Grand scenes |
| **Special** | Dolly Zoom | Dolly Zoom | Dizziness, unease |
| | First-person | FPV Drone | Speed, excitement |
| | 360 Orbit | 360 Orbit | Elegance, showcase |
| | Handheld | Handheld | Authenticity, documentary |

#### Emotion–Technique Mapping

| Target Emotion | Recommended Camera Movement |
|---------|---------|
| Fear / unease | Dolly Zoom + Dutch Angle |
| Speed / excitement | FPV Drone + Crash Zoom |
| Elegance / fashion | 360 Orbit + Arc Shot |
| Heroic / epic | Bullet Time + Crane Up |
| Chaos / loss of control | Snorricam + Handheld |
| Authentic / documentary | Handheld + Rack Focus |

#### Video Prompt Structure

```
[Scene description] + [Camera movement technique] + [Mood and atmosphere]
```

**Example**:
```
A premium smartwatch on a white pedestal, metallic silver finish,
studio lighting. Camera: 360 Orbit, slow rotation. Atmosphere:
clean, modern, luxurious.
```

> For Midjourney-specific prompt rules (`--ar` / `--niji` / Descriptive style), see
> `general/workflow/parameter_guide__prompt_optimization_midjourney`.
