---
title: "Product Integrity Rules"
summary: "Default lock product shape, color, material, logo/packaging text, key structures and accessory counts; change only on explicit request."
---

# Product Integrity Rules

This document covers "how to keep the product from drifting and keep the facts undistorted." It applies to tasks such as user-supplied product images, image-to-image, multi-image, image sets, background replacement, color change, retouching, enhancement, and outpainting.

## Product Identity Lock

The following elements must stay consistent by default unless the user explicitly asks for changes:

- Outline and proportions
- Primary color, secondary colors, and surface gloss
- Material, texture, transparency, reflective properties
- Logo, labels, packaging text, and brand identity
- Key structures, such as bottle mouth, pump head, ports, buttons, zippers, stitching, snaps
- Package contents, accessory counts, and set relationships

Numbers, capacity, certifications, efficacy, price, sales volume, and reviews must not be inferred from images as facts.

## Reference Image Priority

1. User's original product image: highest authenticity; used by default as the reference for verifying product appearance.
2. Already generated and user-confirmed white-background hero image / product baseline image: prioritize for subsequent secondary images, lifestyle scene images, selling-point images, detail shots, and multi-angle shots of the same product.
3. User-supplied lifestyle scene images: used for scene atmosphere, lighting, perspective, and spatial relationships.
4. Competitor images / style reference images: may only inform style, composition, or information organization; must not copy brand, logo, packaging, or distinctive design.

If no product baseline image has been confirmed, do not treat a single generation result as the final appearance and keep propagating it.

## Multi-Image Consistency

- Within the same set, product color, material, structure, logo, and packaging must be consistent.
- Background, lighting, typography, icon style, and color system should be unified.
- Once the hero image establishes the appearance baseline, secondary images reference that baseline instead of continuing to diverge through pure text-to-image.
- A+ modules should maintain brand visuals and narrative coherence.
- If the product in one image clearly drifts, fix that image first rather than batch-generating the rest.

## Brand Visual Anchors

When the user provides product images and a logo, or requests brand visuals / a campaign, lock these first:

- Brand tone: luxury, premium-accessible, street, tech, lifestyle, etc.
- Material quality: glossy-reflective, matte-organic, transparent, mixed.
- Usage context: consumed, worn, held, displayed, applied.
- Color characteristics: warm, cool, neutral, high-contrast.

All scenes, props, backgrounds, clothing, layout, and lighting should stay consistent around these anchors.

## Logo Fidelity

- The logo's icon, typeface, proportions, color, orientation, and relative position must match the reference as closely as possible.
- Do not redesign the logo, substitute fonts, or change the brand name.
- If the logo is unclear in the reference, ask the user for a clear logo or permission to omit it.
- Do not place competitor logos or platform logos into generated images.

## Product-Scene Integration

When placing the product into a new scene, replacing scene objects, or changing the background, check specifically:

- Perspective: the product's viewpoint must match the scene's viewpoint.
- Scale: the product's size must fit the reference objects in the scene.
- Light and shadow: the product's light direction and shadow direction must match the scene.
- Contact: the product should have natural contact shadows with the tabletop, floor, hands, etc.
- Reflections: glass, metal, and glossy plastic should show environment reflections.
- Occlusion: occlusion relationships must be plausible; the product must not float or break the illusion.
- Edges: no white fringing, jagged edges, cutout artifacts, or compositing seams.

The scene may change; the product identity may not.

## Color Change / SKU Variants

- Change only the color region the user specifies.
- Silhouette, cut, material texture, logo, labels, background, lighting, pose, and shadows stay unchanged.
- Complex prints, multi-material intersections, transparent materials, and metallic gradients carry higher color-change risk; test on a small batch first.
- When the target color is known, use the color name and HEX; when unknown, you may recommend a color group to the user.

## Retouching / Enhancement / Outpainting

Principle: minimal change, maximum fidelity.

- Object removal: remove only the target, without altering the product itself.
- Quality enhancement: improve clarity and noise performance without redrawing product structure, logo, or material.
- Outpainting: extend the background and environment without stretching or changing product proportions.
- Size adaptation: rebuild margins and safe areas according to the platform ratio; do not simply crop away key product information.
- If enhancement or restoration would change product details, flag the risk and do not deliver results that deviate from the real product.

## Facts and Claims

- Do not fabricate certifications, patents, qualifications, awards, or media endorsements.
- Do not fabricate dimensions, weight, capacity, power, battery life, load-bearing capacity, or similar specifications.
- Do not fabricate efficacy, treatment effects, safety promises, or test results.
- Do not fabricate price, discounts, sales volume, reviews, or rankings.
- For high-risk facts, require user confirmation or a source of information.

## QA Checklist

- Does the product appearance match the reference image?
- Have color and material shifted?
- Are the logo, labels, and packaging clear and correctly positioned?
- Is the product fully visible, without key structures cropped?
- Are light source, shadows, reflections, perspective, and contact relationships natural?
- Do copy, specifications, certifications, and selling points come from user information?
- Are style and product identity consistent across multiple images?
