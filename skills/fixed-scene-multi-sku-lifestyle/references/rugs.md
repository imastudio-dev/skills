---
title: "Fixed-Scene Multi-SKU Lifestyle Images — Rug Category Rules"
summary: "Rugs must lock pattern, color, motif spacing, orientation, aspect ratio, and edge construction"
---

# Rug Lifestyle Image Category Knowledge

Version: v1.1.0 | Purpose: serves as the validated rug module of the unified fixed-scene multi-category multi-SKU Skill, providing category judgment, prompt fragments, and QC rules; it does not carry the general execution state machine.

## 1. Product Identity Fields

| Dimension | What to record | Must not be inferred without authorization |
|---|---|---|
| Design | Motif structure, color relationships, element/stripe spacing, orientation | Specific details of ambiguous patterns |
| Geometry | True length and width, aspect ratio, shape, corners | Centimeter-level dimensions from a single image |
| Edges | Binding color, perceived width, thickness, fringe or special construction | Back-side construction not shown in the reference |
| Surface | Smooth / short pile / long pile / flat weave / woven, texture scale | Fiber composition from a distant shot alone |
| Physical behavior | Luster, softness, commercial flatness; four edges naturally slightly relaxed, minor local edge lift permitted | Real abrasion resistance, anti-slip, flame retardancy, or other performance |

Any commercial claim about composition, function, certification, true dimensions, or construction must come from customer information or reliable assets and must never be reverse-engineered from visual appearance.

## 2. Design Fidelity Principles

- Prefer a flat design proof: front-on, complete, correctly proportioned, color-accurate, free of shadow and perspective.
- Real product photos are acceptable as a second-best input, but should be laid as flat as possible, close to top-down, evenly lit, free of strong reflections, occlusion, and cropping.
- Motif structure, color relationships, element spacing, orientation, aspect ratio, and boundaries must be preserved; the model must not "beautify" or redesign.
- Pattern continuity outranks local texture detail; complex geometry, fine stripes, and high-contrast edges are high-risk designs.
- During batch replacement, a new SKU inherits only the approved hero image's photographic conditions, never the previous SKU's colors, patterns, or decorative elements.

## 3. Scale and Placement Knowledge

A rug's believability in an interior comes from floor footprint, orientation, center line, clearances to furniture, occlusion, and contact relationships — not merely from being "10% larger than the sofa."

Priority, highest to lowest:

1. User-annotated floor corners or placement polygon.
2. A placement reference with objects of known size or known floor dimensions.
3. True dimensions + aspect ratio + center line + orientation + clearances.
4. Relative proportion to sofa, bed, dining table, fireplace — visual aid only.

A single interior image cannot reliably recover true three-dimensional scale. Without camera calibration, segmentation, perspective, or homography control, only visual approximation can be promised; never claim "dimensionally exact reconstruction."

Common placement checks: whether it is centered or offset per the plan, whether orientation is correct, whether furniture plausibly presses on or avoids the rug, whether it collides, whether it floats, whether it is over-enlarged just to fill the frame.

### Physical Occlusion and Layering

Determine spatial depth and contact relationships first, then composite the rug. The floor is the supporting surface; the rug sits above the floor. Furniture legs, furniture bases, plant pots, objects, and architectural boundaries that intersect the rug footprint and are physically in front of or above it must occlude the rug. Covered regions must not penetrate foreground objects; pattern relationships across hidden areas must stay continuous; contact points may be slightly compressed with a soft localized shadow. Do not invent occlusion where there is no actual intersection; occlusion boundaries must show no halo, ghosting, color bleeding, or floating gap.

## 4. Material Description Model

Material must be defined by several linked fields together: `surface/pile + luster + thickness + edge construction + softness + commercial flatness + four-edge micro-relaxation + local edge-lift ceiling + contact shadow`. Writing only "realistic rug texture" or supplying only a texture reference is not enough to control the result stably.

### Validated preset: smooth velvet-feel low pile

Smooth velvet-feel low pile, not wool-like or visibly coarse weave; white binding, restrained but visible thickness. At least 95% of the visible surface stays flat, tidy, and comfortably laid; all four edges may carry an almost imperceptible natural relaxation or micro-undulation to avoid mechanical straightness, but not all four edges lifting visibly at once. Visible edge lift is capped at one or two short segments or corners, on the order of a few millimeters, never exposing the underside or becoming a focal point; contact points with furniture should be compressed flat. Shadows appear only at real occlusion, contact, and very slight edge lift, and stay soft, localized, and uneven. Prohibited: plastic sheen, fake plush, coarse wool feel, repeating texture, obvious curling, lifted flap, high bulge, deep wrinkles, melted edges, poor installation, and a flat pasted-on look.

### Presets pending validation

- Wool short pile
- Hand-woven
- Flat-weave cotton
- Jute
- Long pile
- Printed polyester

These names are currently candidate classifications only. They must not be labeled "validated preset" before being verified against real samples and generated results.

## 5. Lighting and Physical Integration

- Light direction, color temperature, exposure, and shadow behavior must come from the fixed scene's real windows and spatial structure.
- Product highlights should be broad, soft, irregular, and material-appropriate; different designs must not reuse the same highlight mask.
- Contact shadows should be localized, soft, and tied to furniture occlusion or slight edge lift; they must not form a uniform dark ring around the rug.
- When foreground objects occlude the rug, the shadow, compression, and boundary must follow the real object geometry; the rug pattern must never be painted onto foreground objects.
- Prohibited: isolated white spots, harsh glare, lens flare, global darkening, or global desaturation used to fake dimensionality.
- The product should look as if it was physically present when the photo was taken, not a 2D layer pasted onto the floor in post.

## 6. Scene and Camera Knowledge

The fixed scene should be as clean as possible, with usable floor, stable architectural lines, clear light direction, and prior client approval. Backgrounds generated entirely ad hoc by AI easily cause furniture drift, room structure changes, and cross-SKU inconsistency.

A single scene image does not contain complete 3D information. Newly appearing walls, furniture backs, and occluded regions in an alternate camera angle all have to be synthesized, so only small shifts are appropriate. Natural interior photography may reference a 28–35mm field of view, keeping architectural lines straight and avoiding fisheye, extreme wide angle, and overly strong top-down angles.

## 7. Failure Modes and Handling Knowledge

| Failure symptom | Common cause | Preferred handling |
|---|---|---|
| Pattern altered, simplified, or rearranged | Weak product identity constraint; poor design proof quality | Return to the design proof; fix design fidelity only |
| Colors turned gray, warm, or globally darkened | Scene lighting overriding product color | Keep everything else; restore color relationships and brightness only |
| Aspect ratio stretched, edges bowed | Auto-deformation to fit the space | Lock aspect ratio and four corners; correct the footprint separately |
| Rug too large or too small | Described only via vague furniture proportion | Add polygon, center line, clearances, or scale anchors |
| Wrong occlusion layering or pattern bleeding through furniture | Spatial depth and contact relationships not resolved first | Restore true front-to-back layering; hide only the intersecting rug region |
| Plastic, coarse wool, or pasted-on look | Insufficient or conflicting material fields | Use the full material model; fix the physical surface only |
| All four edges lifted or bulging too strongly | Deformation treated as a visual selling point | Restore at least 95% commercial flatness; keep only unobtrusive four-edge micro-relaxation |
| Floating or uniform dark border | Contact shadow not matching local contact | Restrict to localized soft contact shadows |
| Furniture moved, duplicated, or added | Weak scene lock or background regenerated | Return to the fixed master scene; lock object identity and position |
| Repeated highlights or isolated white spots | Model copying a lighting template | Re-derive light from windows and spatial geometry |
| Alternate camera angle structurally impossible | Single image lacks unseen spatial information | Reduce camera change; reject or flag as composite |

## 8. Knowledge Usage Red Lines

- Do not write visual speculation as product truth.
- Do not write relative furniture proportion as exact dimensions.
- Do not describe an alternate camera angle as a real re-shoot or an exact 3D reconstruction.
- Do not change product design, color, proportion, or edge construction out of aesthetic preference.
- Do not force obvious curling, bulging, lifted flaps, or a poorly installed look in order to prove softness.
- Do not market unvalidated material templates as a stable capability.

## 9. Rug Category Prompt Fragment

Assemble this section only when the unified Skill has `CATEGORY_CODE=rug`. Variable names come from the unified Skill's semantic input; if the user has not supplied the corresponding fact, handle it through the unified Skill's gating first and do not fabricate it in the Prompt.

```text
Use MASTER_SCENE as the fixed base image. Preserve its room, camera angle, framing, furniture, architecture, flooring, lighting direction, exposure, white balance, perspective, image quality, and aspect ratio.
Place the exact rug from PRODUCT_REFERENCE naturally within the approved floor area. Preserve its exact pattern, colors, motif spacing, proportions, aspect ratio, rectangular geometry, edge construction, and orientation. Do not reinterpret, simplify, stretch, crop, blur, recolor, desaturate, or globally darken it.
Follow PLACEMENT_REFERENCE and SIZE_SCALE_SPEC for footprint, center line, orientation, clearances, and visual scale. Preserve the original aspect ratio and do not enlarge the rug merely to fill the frame.
Resolve physical depth before rendering: the floor supports the rug, and every furniture leg, furniture base, plant pot, object, or architectural boundary physically above or in front of the rug must correctly occlude it. Keep foreground objects intact, hide only the covered rug area, preserve pattern continuity across hidden areas, lightly compress the rug at real contact points, and use clean occlusion boundaries without halos, bleeding, or floating gaps.
Render the rug according to MATERIAL_SPEC. Keep at least 95% of the visible rug professionally flat and comfortably laid. Give all four edges only a barely perceptible natural relaxation or micro-undulation rather than mechanical straightness; allow at most one or two short localized edge segments to lift by only a few millimeters, without exposing the underside or creating a focal point. If the deformation looks untidy, damaged, folded, or distracting, flatten it.
Derive lighting from the real windows and room geometry. Use broad, soft, physically plausible highlights and delicate localized shadows that match real occlusion, contact, compression, and minor edge relaxation. The result must look as if the rug was physically present during the original room photography.
Do not move, replace, duplicate, add, or remove room elements. No incorrect layer order, pattern painted over foreground objects, floating product, plastic surface, pasted-on appearance, excessive wrinkles, prominent curling, raised flap, visible underside, peaked bulge, deep fold, melted edges, incorrect perspective, repeated highlight mask, harsh glare, reframing, or aspect-ratio change.
```

Batch `appearance-only` SKUs replace only the pattern or color of the current `SKU_MANIFEST` entry; they keep the approved hero image's scene, camera angle, footprint, size family, material, and lighting. When material, size footprint, or edge construction changes, return to the unified Skill's corresponding trial-run or new-hero-image gate.
