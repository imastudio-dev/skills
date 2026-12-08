---
title: "Product Integrity — Category-Specific Immutable Attributes and Video Continuity"
summary: "Immutable attributes and common AI errors for 13 categories: structure/ports for electronics and tools, color for beauty and food, plus video QA."
---

# Product Integrity · By Category + Video Lock Library (Product Integrity — By Category & Video)

> Purpose: When generating e-commerce AI **images and videos**, lock the product's identity / structure / commercial accuracy. **Structure, logo, text, color, material, and function must not be changed by default unless the user explicitly requests it.**
> **Complements** `image/ecommerce/product_integrity_rules` (universal identity lock + reference image priority + scene blending + multi-image consistency): read that document for the universal lock; this document adds **category-specific immutable attributes + frame-by-frame video continuity + common AI errors + QA scoring**.
> ⚠️ The root cause of product structure drift in video is often "the model did not use the reference image" — this library must be used together with an **image-to-video category model + a product reference image** (see skill Video Branch).

## Core Principles
- **Product First / Brand First / Commercial First**: The product is the protagonist; brand and commercial accuracy must not be sacrificed.
- Unless the user explicitly requests it, **never alter**: geometry, structure, logo, text, color, material, function.

## Universal Integrity Locks
Geometry · Structure · Material · Color · Texture · Logo · Text · Dimensions · Function · **Motion Continuity (frame-by-frame video consistency)**

## Immutable Attributes / Video Constraints / Common Errors by Category

| Category | Immutable Attributes | Video Constraints | Most Common AI Errors |
|---|---|---|---|
| **Makeup/Beauty** | Bottle shape, packaging, cream/liquid texture, **product color**, applicator | Keep structure/material/color/function consistent in every frame | Bottle deformation, **wrong texture/color** |
| **Fashion** | Silhouette, fabric, pattern, stitching, color | Same as above | Fabric drift, print drift |
| **Jewelry** | Gem shape, cut, metal, chain | Same as above | Gemstone changes |
| **Shoes** | Toe shape, sole, heel, logo | Same as above | Sole deformation |
| **Bags** | Bag shape, zipper, handle, leather | Same as above | Bag shape drift |
| **Watches** | Dial, hands, bezel, strap | Same as above | Dial changes |
| **Eyewear** | Frame, lenses, nose bridge | Same as above | Lens color shift |
| **Electronics (3C)** | **Ports, buttons, screen, logo** | Same as above | Missing ports / wrong structure |
| **Furniture & Home** | Dimensions, wood grain, upholstery | Same as above | Wrong proportions/scale |
| **Healthcare & Dental** | Medical devices, uniforms | Same as above | Devices drawn incorrectly |
| **Food & Beverage** | **Food color, texture**, packaging | Same as above | Fake-looking food |
| **Automotive & Tools** | Body/housing, grille/structure, wheels, lights/ports | Same as above | **Body/housing geometry drift** |
| **Service** | Professional identity, environment | Same as above | Low credibility |

> Category emphasis reminder: **Tools/electronics = structure and ports must never be wrong; makeup/food = color must never be wrong.**

## Universal QA Checklist (verify item by item after generation)
- Structure unchanged · Logo correct · Text legible · Material preserved · Color preserved · No extra/missing parts · Physically plausible · **Video continuity maintained**

## Integrity Output Schema (for QA review)
```yaml
integrity_check:
  geometry: Pass/Fail
  structure: Pass/Fail
  material: Pass/Fail
  color: Pass/Fail
  texture: Pass/Fail
  logo: Pass/Fail
  text: Pass/Fail
  function: Pass/Fail
  motion: Pass/Fail        # Video only: whether drift occurs frame by frame
  overall_integrity_score: /100
  verdict: PASS / REGENERATE   # Any critical dimension Fail (especially the category's core item) → REGENERATE
```
