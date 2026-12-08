---
title: "E-commerce Product Image Specs — Chinese Platforms"
summary: "Taobao/Tmall, JD.com, Pinduoduo, Douyin hero images: 1:1, 1200×1200 recommended"
---

# Chinese E-commerce Platform Product Image Specs (2024-2025)

## When to Use

When an AI Agent generates e-commerce product images, it must pick the correct technical parameters and content rules for the target platform. Covers the latest requirements of four major platforms: Taobao/Tmall, JD.com, Pinduoduo, and Douyin Mall.

## Key Points

1. Every platform requires a 1:1 square hero image, minimum 800×800 px, with 1200×1200 px recommended to earn the high-definition badge
2. Taobao/Tmall: the 5th hero image must be a pure white-background shot (RGB 255,255,255), otherwise the product cannot enter the "Guess You Like" recommendation feed pool
3. JD.com requires pure white backgrounds for SKU hero images, product occupying ≥70% of the frame, with no text, watermark, or logo overlay of any kind
4. Pinduoduo: text coverage ≤10% (far below Taobao's 20%); violations cause a direct ranking penalty
5. Douyin Mall hero images must serve both the "shelf e-commerce" and "content-driven e-commerce" display contexts; prepare one lifestyle version and one white-background version for the first image
6. All platforms ban promo sticker clutter (large-area promotional overlays) on hero images; enforcement has been stricter since 2024
7. Prefer JPG (small file size, fast loading); use PNG where a transparent channel is needed; WebP is gradually gaining support across platforms
8. Per-file size limits: Taobao ≤3MB, JD.com ≤1MB, Pinduoduo ≤1MB, Douyin ≤5MB
9. Product detail page long images: 750px width recommended (full-screen on mobile); keep each image ≤1500px in height to avoid slow loading
10. Platform trend: Tmall brand flagship stores are adding "3D rotating image" or "short-video hero image" formats to the first image slot
11. Pinduoduo's "Ten Billion Subsidy" channel requires originals with no trace of post-processing; AI-generated images must be highly photorealistic
12. All platforms use sRGB color space to avoid mobile color shift caused by wide-gamut profiles
13. Product images should stay close to the real item and avoid obvious color deviation, or the platform may rule it false advertising
14. Platform trend: Douyin Mall factors image sharpness, composition, and aesthetics into product exposure evaluation
15. Hero video (replacing the first hero image frame with a 6-15 second clip) earns a traffic boost on every platform; prioritize configuring it

## Practical Guide

### Platform Technical Parameters Quick-Reference Table

For reference only; the latest rules in each platform's seller backend always prevail.

| Parameter | Taobao/Tmall | JD.com | Pinduoduo | Douyin Mall |
|------|-----------|------|--------|----------|
| Hero image aspect ratio | 1:1 | 1:1 | 1:1 | 1:1 |
| Minimum size | 800×800 | 800×800 | 750×750 | 800×800 |
| Recommended size | 1200×1200 | 1200×1200 | 1200×1200 | 1200×1200 |
| File size | ≤3MB | ≤1MB | ≤1MB | ≤5MB |
| Format | JPG/PNG | JPG/PNG | JPG/PNG | JPG/PNG/WebP |
| Hero image count | 5 images + 1 video | 5-8 images | 10 images | 5 images + 1 video |
| White-background shot requirement | Mandatory as the 5th image | All SKU images | Not mandatory | 1 recommended |
| Text coverage cap | ≤20% | No text allowed | ≤10% | ≤20% |
| Color space | sRGB | sRGB | sRGB | sRGB |

### Generation Parameter Templates (for AI Agent calls)

```
White-background shot parameters:
- Background color: #FFFFFF (pure white)
- Product area coverage: 65%-80%
- Margins: ≥5% of frame width on each side
- Shadow: none, or a natural bottom shadow
- Lighting: natural light feel
- Output resolution: 1200×1200px
- Output format: JPG, quality 85-92%
- File size: within platform limits

Lifestyle scene image parameters:
- Background: usage scene associated with the category
- Depth of field: moderate
- Product area coverage: 40%-60%
- Light source simulation: 45-degree side-top light, softbox effect
- Color: close to the real item (slightly more vivid is fine, but not distorted)
- Prop count: 1-3 items, each smaller than 50% of the subject
- Output resolution: 1200×1200px
```

### First-Image Strategy Formula by Category

```
Apparel = model on-body shot (first image) + flat-lay detail + fabric close-up + styled scene + white-background shot
3C / Digital = 45-degree product shot (first image) + front view + port close-up + usage scene + white-background shot
Beauty & Skincare = ambience scene image (first image) + texture close-up + packaging front + ingredient visualization + white-background shot
Food = plated scene image (first image) + packaging front + contents close-up + eating scene + white-background shot
Home = spatial scene image (first image) + full product view + material close-up + dimension callouts + white-background shot
```

### Quality Self-Check List

1. Resolution ≥800px and output is sharp with no blur
2. File size within platform limits
3. Pure white background RGB values within (250,250,250)-(255,255,255)
4. Product not cropped, not distorted, no unnatural AI artifacts
5. Product color close to the real item, no obvious color deviation
6. No platform-banned text or promo sticker clutter
