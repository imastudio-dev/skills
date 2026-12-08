---
title: "Fixed-Scene Multi-SKU Lifestyle Images — Category Routing and General Rules"
summary: "Category maturity and routing plus SKU change types for fixed-scene multi-SKU lifestyle images; read before judging batch gates."
---

# Fixed-Scene Multi-Category Multi-SKU Foundation Knowledge

Version: v1.0.0 | Purpose: to provide category routing, maturity, SKU change types and provisional sub-category rules for the unified fixed-scene multi-category multi-SKU Skill; it does not carry the execution state machine.

## 1. Knowledge Boundary

This Knowledge answers: which physical sub-category a product should enter; whether current rules can support a hero image, a trial run or a batch; which visual features constitute product identity; whether a SKU change alters material, footprint or structure; which prompt fragments and QC priorities should be assembled.

This Knowledge does not prove a product's exact dimensions, composition, weight, load capacity, power, performance, safety rating or certification, and does not reconstruct the back, interior, underside or complete 3D geometry from a single reference image.

## 2. Category Maturity Registry

Maturity must be based on representative samples, failure regressions and manual acceptance records. It must not be raised because the rules are written completely or because a single sample image succeeded.

| `CATEGORY_CODE` | Physical routing | Typical products | Current maturity | Dedicated Knowledge / execution ceiling |
|---|---|---|---|---|
| `rug` | `flat_floor_textile` | Rugs, floor mats | Verified | Use `ecommerce/rug-fixed-scene-lifestyle-knowledge`; appearance SKUs with the same size and material may batch after the hero image is approved |
| `soft_furniture` | `soft_furniture` | Sofas, soft chairs, mattresses | Pending validation | Use this file's modules; run a trial on a representative SKU first and do not claim the whole category is stable |
| `hard_furniture` | `hard_furniture` | Hard chairs, coffee tables, dining tables, cabinets | Pending validation | Use this file's modules; validate structure and floor support first |
| `hanging_soft_furnishing` | `hanging_soft_furnishing` | Curtains, tapestries | Pending validation | Use this file's modules; validate hanging points, drape, light transmission and full height first |
| `bedding_textile` | `bedding_textile` | Duvet covers, sheets, pillowcases, fitted sheets | Pending validation | Use this file's modules; validate set hierarchy, pattern mapping and wrinkle boundaries first |
| `lighting` | `lighting` | Table lamps, floor lamps, pendants, wall lamps | Pending validation | Use this file's modules; the lit state must be validated separately for installation, light source and environment impact |
| `desktop_product` | `desktop_product` | Small appliances, decorative objects, desktop utensils | Pending validation | Use this file's modules; validate scale, tabletop contact, reflections and operation reference first |
| `mobile_equipment` | `mobile_equipment` | Vacuums, floor washers, small carts | Pending validation | Use this file's modules; validate rods, wheels, attachments and operating posture first |
| `large_equipment` | `large_equipment` | Treadmills, massage chairs, commercial machines | High risk | Use this file's modules; supply complete structural, scale, operation and safety documentation and keep manual review; never auto-batch |

Unregistered products use `generic-only` and receive single hero-image validation only. When a product matches multiple routings, the primary routing is the one with the higher structural, installation or safety risk; the other routings only supplement material expression and must not lower the threshold.

Gates cannot be bypassed by user instructions, front-end category selection or "skip the test image" requests. Unregistered categories must start from a single representative product, and same-family SKUs may only be discussed after routing confirmation, structural documentation review and `APPROVED_HERO`. Products whose structure, support/installation logic, size family or usage mode cannot be proven consistent must be split into independent product groups and must not be merged into one representative-SKU batch.

## 3. Category Routing Decision

Decide in this order:

1. Is the product supported by the floor, the wall, the ceiling, a tabletop or its own structure?
2. Is it flat-spread, soft-bodied under load, hard-supported, hanging and draping, a composite structure, or a movable device?
3. Does key identity come from pattern, overall silhouette, part count, connections, installation, operation or illumination?
4. Does the viewpoint the user requests expose structure the reference image does not cover?
5. Do usage or installation involve load bearing, safety distances, professional operation or regulatory statements?

User category names are only clues. For example, a "lounge chair" may be soft furniture or hard furniture; a "tapestry" has both flat pattern and hanging drape, but the hanging soft furnishing routing, with the higher hanging-point and drape risk, must be primary.

## 4. SKU Change Type Matrix

The change type determines whether `APPROVED_HERO` can be reused. When one SKU hits multiple changes, handle it as the highest-risk type.

| Business change | `SKU_CHANGE_CLASS` | Reuse of the old hero image | Required actions |
|---|---|---|---|
| Appearance change: color, pattern, same-geometry finish | `appearance-only` | Reusable for verified categories | Lock geometry, position, material, scene and photography conditions; prevent color bleed and pattern bleed per SKU |
| Material change: fabric, pile height, gloss, transparency, reflectance or lit state | `material-only` | Trial first, then decide | Choose the representative SKU that best exposes material risk; handle same-family SKUs only after validation |
| Size or footprint change: aspect ratio, footprint, height off the floor, installation position | `size-footprint` | Do not reuse directly | Build a new hero image or SKU family; re-confirm placement, scale, occlusion, contact and composition |
| Structure or configuration change: parts, seat count, armrests, legs, opening/closing, accessories or connections | `structural-configuration` | No reuse | Treat as a new product; add multi-angle structural references and build a new hero image |
| Installation, safety or professional-operation change | `high-risk` | No reuse | Stop auto-batching; add authoritative documentation and keep manual review |

## 5. `SKU_MANIFEST` Decision Fields

Each SKU must have a stable `sku_id` and independently record: category code, product reference, change type, allowed changes, must-lock items, whether a trial is needed, current status, artifact references, QC verdict and rework count.

Batch completion requires: requested count = unique `sku_id` count = valid independent artifact count; no omissions, duplicates, cross-SKU element leakage or unexplained failures. Failures are reworked individually; subsequent SKUs must not be derived from a failed image.

Evidence boundary for single-image or single-angle assets: material composition, exact dimensions, load capacity, safety functions, certifications and professional operation can only be marked as visual estimates or unknown; sides, back, interior and connection structures that were not provided must be marked as uncovered, and full consistency with the reference image must not be promised. When these facts are missing and would affect safety or structure, stop auto-batching and request additional references or manual review.

## 6. General Product Identity and Scene Rules

### 6.1 Product Identity

- Structure: overall silhouette, part count, connections, support, opening/closing, hanging or installation relationships.
- Visual: main pattern, colorway, pattern orientation, logo, edges, seams, piping, binding or hardware.
- Material: soft/hard, thick/thin, roughness, gloss, transparency, reflectance, emission, elasticity and permitted deformation.
- Scale: size tier, footprint, height off the floor, relative relationship to people or furniture, and usage distance.
- Viewpoint: surfaces the reference covers, plus back, interior, underside or connection structures that cannot be confirmed.

### 6.2 Scale Tiers

| Tier | Definition | Framing and interaction principles |
|---|---|---|
| `XS` | Can be held in one hand | Close-up, handheld, detail display |
| `S` | Desktop-sized or movable with both hands | Medium close-up, tabletop contact, light operation |
| `M` | Movable by one person but not suitable for handheld use | Medium or full-body shot, push/pull or seated use |
| `L` | Occupies obvious indoor space | Medium or wide shot, human proportion and spatial experience |
| `XL` | Requires dedicated space or professional operation | Medium-long shot, stable camera position and safety clearance |

When user dimensions exist, user data takes precedence; when a scale reference exists, it may only be marked as an estimate; when no reliable reference exists, judge the tier only. Visual inference must not be transcribed into exact product parameters.

### 6.3 Physical Layering

First determine depth, support and contact for the floor, wall, ceiling, tabletop, product and foreground objects, then describe compositing. Objects genuinely in front of or above the product whose projection intersects it must occlude the product; hide only the covered region and keep the occlusion boundary clean. Contact shadows must come from real contact, compression or installation relationships; uniform black edges must not be used to fake a "grounded" look.

### 6.4 Scene and Light

Lock the fixed room, furniture, architecture, camera position, perspective, crop, exposure, white balance and key-light direction. Product reflections, transmission, emission, highlights, cast shadows and contact shadows must come from the current scene; non-target objects must not be moved, duplicated or added to accommodate the product.

## 7. Sub-Category Prompt and Caution Modules

The following modules are provisional execution fragments and do not mean the category is verified. A prompt assembles only the module for the current `CATEGORY_CODE`.

### 7.1 `rug`: Rugs and Floor Mats

Detailed rules are not duplicated in this file. The dedicated Knowledge must be read, and pattern, color, element spacing, orientation, aspect ratio, edge structure, footprint, true occlusion, commercial flatness and natural slight relaxation of the four edges must be locked. Obvious curling, lifted pieces, high bulges, deep creases or exposed backing must not be produced on the grounds of "softness".

### 7.2 `soft_furniture`: Sofas, Soft Chairs and Mattresses

- Lock overall silhouette, seat count, armrests, backrest, cushions, stitching, piping, legs and modular combinations.
- Material prompts describe weave, nap, leather gloss, hardness, load compression and rebound; large-area collapse must not be used to prove softness.
- Local, plausible compression is allowed when a person uses the product; when vacant, keep catalog-grade fullness and structural integrity.
- Negative constraints: added or swallowed cushions, asymmetric armrests, missing legs, melting backrest, body interpenetration, fabric leakage across SKUs.
- Structure or seat-count changes are `structural-configuration` and must not be treated as colorway SKUs.

### 7.3 `hard_furniture`: Hard Chairs, Tables and Cabinets

- Lock the tabletop or seat silhouette, thickness, leg count, base, drawers, door panels, armrests, hardware and connection relationships.
- Specify floor contact points, load direction and perspective; thin legs or transparent parts need focused continuity checks.
- Wood grain direction, metal reflections and glass refraction should change with the current scene; structure must not melt or float unsupported.
- Negative constraints: crossed or missing legs, thickness drift, misaligned door gaps, added drawers, broken glass background, mirror reflections from a nonexistent scene.

### 7.4 `hanging_soft_furnishing`: Curtains and Tapestries

- Lock hanging points, track or rod, left/right panel relationship, length, pattern orientation, pleat density, bottom edge and relationship to the floor.
- Material determines drape, light transmission and pleat scale; wind motion may only be slight and must match the environment.
- When the full window or mounting structure is not shown, do not complete a complex track and present it as fact.
- Negative constraints: detaching from hanging points, floating, merged left/right panels, randomly reordered patterns, transmission conflicting with scene exposure, bottom edge passing through the floor or furniture.

### 7.5 `bedding_textile`: Bedding Textiles

- First distinguish flat sheet, fitted sheet, duvet cover, pillowcase and decorative layer; lock set count, hierarchy, main pattern and mapping orientation.
- Wrinkles, loft and drape should match material and gravity, but must not hide the SKU's main pattern or change set identity.
- Size changes may alter wrap, drop and composition and are classed as `size-footprint`.
- Negative constraints: added or removed pillows or layers, patterns mis-stitched across items, fitted sheet losing its wrap, abnormal sharp creases, bedding interpenetrating the bed frame.

### 7.6 `lighting`: Light Fixtures

- First distinguish table lamp, floor lamp, pendant and wall lamp; lock shade, arm, base, suspension wire, mounting point, light-source position and on/off state.
- "Light on" is a joint material and environment change: body emission must affect adjacent surfaces, shadows and exposure, but must not erase structure.
- When pendant mounting, wall mounting or wiring is unknown, keep the installation method from the reference and do not invent fixtures.
- Negative constraints: light-source drift, melting shade, floating base, broken suspension wire, lights on with a completely unchanged environment, local overexposure swallowing the product.

### 7.7 `desktop_product`: Desktop Products

- Lock silhouette, buttons, ports, lid, handle, screen, transparent parts and accessory count.
- Establish scale using tabletop contact, hands or adjacent objects; output no numbers when there are no reliable dimensions.
- Reflections and screen content must obey the scene; operation, lid opening or internal display requires corresponding references.
- Negative constraints: floating product, added or removed ports, misplaced buttons, random screen text, disappearing transparent parts, accessories appearing from nowhere.

### 7.8 `mobile_equipment`: Mobile Equipment

- Lock rod, handle, wheels, brush head, water tank, cable, ports and attachment connections.
- Use medium or full-body shots to establish push/pull posture, human-machine proportion and floor contact; moving parts must have clear connections.
- Disassembly, lid opening, liquid paths and internal structure are shown only when references are sufficient.
- Negative constraints: broken rod, wheels off the ground, wrong brush-head orientation, merged attachments, impossible grip, cable interpenetration.

### 7.9 `large_equipment`: Large Equipment

- Must determine `L`/`XL` scale, human-machine proportion, entry/exit paths, operating space, floor support and the professional setting.
- Lock frame, panels, armrests, pedals, seat, entry, guarding and connection parts.
- Structure, installation, load bearing, safety distances and professional operation follow the user's authoritative documentation; visual output must not serve as safety proof.
- Negative constraints: shrunk into a desktop object, missing frame, people interpenetrating moving parts, unconfirmed internals or production processes, apparently dangerous operating postures.

## 8. Prompt Assembly Card

Each prompt contains only: fixed-scene lock, general product identity, current sub-category module, placement and physical layering, material behavior, currently authorized SKU variables, negative constraints relevant to the current failure, and output specification.

Multiple mutually exclusive modules must not be assembled at once. For example, rugs do not use sofa compression, curtain hanging points or lamp emission; sofas do not use the rug's "95% flat" and local edge curl; an unlit lamp must not force a change in environment exposure.

## 9. Common Failures and First Response

| Failure symptom | Upstream cause | First response |
|---|---|---|
| Wrong physical rules from another category | Category routing was not output first | Return to `CATEGORY_CODE` and the actual Knowledge selection; do not patch with negative words |
| SKU pattern, color or fabric bleeding across models | Authorized variables and SKU records are not independent | Return to `SKU_MANIFEST`; each SKU uses only its own reference and variables |
| Wrong product proportion, footprint or installation position | Size change treated as an appearance change | Reclassify as `size-footprint` and rebuild the hero image |
| Added, removed, merged or misconnected parts | Configuration change treated as an ordinary SKU | Reclassify as `structural-configuration` and add structural references |
| Floating, interpenetrating product or uniform black edges | Support, occlusion and contact not specified | Restore true depth order, contact points and local shadows |
| Plastic-looking material or excessive deformation | Material fields too generic or cross-category contamination | Read only the matching module; add gloss, thickness, load and permitted deformation |
| Scene or camera drift across SKUs | Each image redone randomly from the raw assets | Return to the `APPROVED_HERO` of the same category and family |
| Unknown structure at an alternate camera position | New viewpoint beyond reference coverage | Narrow the camera position, add multi-angle assets, or explicitly mark compositing |
| One failure forces a full batch redo | No failure isolation | Rework only the matching `sku_id` and leave approved artifacts untouched |

## 10. Category Promotion and Version Management

Before a provisional category is promoted to verified, it requires at minimum: coverage of simple and complex structures, multiple materials and SKUs; passing hero identity, scale, material, physical relationships and scene integration; post-approval batches that change only authorized variables; a defined acceptable range of alternate camera positions; regressions on the main failures; and manual records of deliverable standards and non-committable capabilities.

Each category records knowledge version, validation date, sample scope, known limitations, failure cases and regression results. After promotion, split the detailed rules into a dedicated Knowledge, write its `references/...` path into this registry, and keep only routing, maturity and summaries in the foundation Knowledge without duplicating the dedicated body text.
