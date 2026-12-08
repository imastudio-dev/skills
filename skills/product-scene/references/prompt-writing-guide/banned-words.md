---
title: "Generation Prompt Banned Terms — Banned Term List and Substitutions"
summary: "Prompts must never contain platform names (Instagram, TikTok, Douyin), ad UI terms, or tool names — use pure visual descriptions instead."
required: true
---

# Generation Prompt Banned Terms and Positive Protection Instructions (Banned Term List and Substitutions)

## When to Use

Use this when writing prompts for AI image generation models. Ensure the prompt contains no platform names, advertising UI terminology, or other words that would cause UI-element artifacts in the generated result, while using positive instructions to protect native printed text on product packaging from being wrongly removed.

## 1. Exemption Rule for User-Supplied Content

> [!IMPORTANT]
> **The following content, when actively supplied by the user, is not subject to the banned-term rules:**
> - Brand Name
> - Slogan
> - CTA Text (Call-to-Action Text)
> - Price/Discount
>
> This content must be carried into the prompt faithfully, exactly as the user wrote it.

## 2. Banned Term List

### 2.1 Platform Names (Strictly Prohibited)

The following platform names and their abbreviations **must never** appear in a generation prompt:

| Banned term | Notes |
|---|---|
| Instagram, IG | Including abbreviations such as Insta |
| Facebook, FB | Including Meta (when it refers to the platform) |
| TikTok | Including Douyin |
| YouTube, YT | — |
| LinkedIn | — |
| Pinterest | — |
| Google Display | Including GDN |
| X, Twitter | — |
| RedNote, Xiaohongshu | — |
| Snapchat | — |
| WeChat | — |

**Why these are banned:** The image generation model may interpret a platform name as a request to render that platform's UI, which produces artifacts such as buttons and navigation bars in the output.

### 2.2 Advertising UI Terminology (Prohibited)

| Banned term | Replacement description |
|---|---|
| ad, advertisement | promotional image / visual |
| sponsored | — (no replacement needed) |
| promoted | — (no replacement needed) |
| feed ad | product image in vertical format |
| story ad | full-screen vertical visual |
| like button | — (should not appear in the prompt) |
| share button | — (should not appear in the prompt) |
| ad manager | — (should not appear in the prompt) |
| boost post | — (should not appear in the prompt) |
| banner ad | horizontal product banner |
| carousel ad | multi-frame product visual |

### 2.3 Brand / Tool Names (Prohibited)

| Banned term | Note |
|---|---|
| Meta | Prohibited when it refers to the advertising platform |
| Google Ads | — |
| Canva | — |
| Figma | — |
| Photoshop, Adobe | — |
| Midjourney, DALL·E, Stable Diffusion | Do not mention other AI tools in the prompt |

### 2.4 Director / Artist Names (Do Not Write Directly)

When the user names a director or artist: fold that person's visual characteristics (color grading, composition, lighting, texture) into the prompt, but **do not write the director's name directly**, and **do not generate a portrait of that director**. The name serves only as a style reference.

## 3. Correct Substitutions

Replace platform and advertising terminology with **purely visual description**:

| ❌ Banned wording | ✅ Correct wording | Substitution logic |
|---|---|---|
| Instagram Feed Ad | Product promotion image, vertical 4:5 | Replace with aspect ratio + content description |
| Instagram Story creative | Full-screen vertical visual, 9:16, immersive | Replace with dimensions + visual style |
| TikTok ad in UGC style | Vertical 9:16, casual handheld phone aesthetic, natural lighting | Replace with shooting style + lighting description |
| Facebook carousel ad | Multi-frame horizontal product showcase, 1:1 per frame | Replace with layout + content description |
| Google Display banner ad | Product-focused banner, horizontal 1.91:1, no text overlay | Replace with ratio + constraint conditions |
| LinkedIn sponsored post | Professional product visual, 1.91:1, corporate tone | Replace with tone + ratio |
| Pinterest pin | Vertical inspirational image, 2:3, editorial aesthetic | Replace with style + ratio |
| YouTube thumbnail | Horizontal 16:9, high-contrast hero image with bold focal point | Replace with visual characteristics |
