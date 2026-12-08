---
title: "UGC Lifestyle Scene Product Image — Prompt Assembly Format"
summary: "Full prompt format: reference grounding, product subject, dimension lock, shot task, presence, contact proof, camera geometry, realism, AVOID."
---

# UGC Lifestyle Scene Product Image — Prompt Assembly Format

## 18. Full Prompt Assembly Format

When constructing each generation prompt, prefer the following full structure. This format is intentionally explicit because tests show it produces more stable reference-grounded outputs than short text-only prompts.

### [REFERENCE GROUNDING]
State that the uploaded product images are the primary visual source of truth. Describe which reference view anchors shape, structure, material and text.

### [PRODUCT SUBJECT]
Describe confirmed product identity, geometry, color, material, logo, major text, structure and immutable features.

### [NUMERIC DIMENSION LOCK]
State official or estimated real-world dimensions/ranges, confidence, and scale references. The same size lock must carry into the new scene so background objects cannot cause the model to re-guess the product size.

### [SHOT TASK]
Define whether this frame is main display, interaction, scale proof, material detail, feature detail or lifestyle view.

### [PRESENCE CONTROL]
Explicitly set PERSON / HAND / PET / ACCESSORY to REQUIRED / OPTIONAL / FORBIDDEN.

### [SUPPORT + GRAVITY]
State what physically supports the product, how it rests, where it contacts the surface and how gravity acts.

### [CONTACT PROOF]
State the observable load path: exact contact zone, continuous contact/occlusion edge, material compression when relevant, and a contact shadow attached to that edge with zero visible air gap. For lying or standing products, state the shared support plane explicitly. “Angled” means rotation within that plane unless a visible load-bearing support intentionally raises the product.

### [FUNCTION / POWER LOGIC]
For operating devices, state the plausible functional relationship: power cable, plug, water flow, hinge, stand, support, etc.

### [REAL SCENE]
Describe a believable ordinary real-world environment. Avoid advertising sets and fake lifestyle backgrounds.

### [CAMERA GEOMETRY LOCK]
Specify camera position, height, direction, downward/upward angle, subject distance, framing, shot scale and normal-perspective behavior. Explicitly reject fisheye, barrel distortion, ultra-wide close-up exaggeration and geometry warping when the product has straight edges or size-sensitive proportions.

### [PRODUCT VISIBILITY]
State which product features should be visible only after support, dimensions and camera geometry are fixed. Never distort product geometry or move the camera unrealistically close just to reveal more features.

### [SUBJECT SHARPNESS]
Product is the focal priority. Background remains believable and naturally slightly softer when distance justifies it, but never sharper or materially stronger than the product.

### [MAIN LIGHT SOURCE]
Specify one real, off-camera main light source and how it reaches the product. The light itself is not the visual subject.

### [MATERIAL RESPONSE]
Describe physically plausible reflection/refraction/roughness by material.

### [TEXT RISK CONTROL]
Preserve major product text. Avoid readable incidental background text unless necessary. If handwriting is required, make it naturally irregular; otherwise remove it.

### [SPATIAL COHERENCE]
Explicitly require consistent perspective, contact shadows, occlusion, depth, reflection and color temperature.

### [UGC REALISM]
Natural smartphone exposure, ordinary-world staging, slight imperfection, no ad-render polish.

### [PRODUCT LOCK]
List immutable product facts that must not change.

### [AVOID]
List scene-specific failure modes: floating, unsupported product, detached shadow, visible air gap, balancing on a cap edge, unexplained upward tilt, fake handwriting, structural drift, incorrect power state, AI background, over-bokeh, wrong text, over-gloss, product softer than background, fisheye distortion, barrel distortion, ultra-wide close-up exaggeration, near-side scale inflation, dimension drift, and geometry warped for feature visibility.

---
