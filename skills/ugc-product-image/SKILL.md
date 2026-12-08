---
name: ugc-product-image
description: "Generates realistic UGC-style lifestyle product photos from real product reference images, delivered as two sets of three. Use for buyer-show, smartphone-shot scenes; not for posters, white-background packshots, or virtual models."
metadata:
  ima_version: v1
  locale: en
  category: ecommerce
---

> **IMA MCP Execution**:
> - **Canvas selection**: Every media/canvas tool requires a `canvas_id`. If the user specifies a canvas or link, call `canvas_list` to locate it and `canvas_read` to reuse existing `node_id`s instead of re-uploading; if they explicitly ask for a new canvas, call `canvas_create`. When intent is unclear (e.g. first canvas action without a specified canvas), call `canvas_list` first — if no canvases exist, create one; otherwise briefly list the recent canvases and ask whether to continue an existing one or create a new canvas instead of silently guessing. Always share the canvas link with the user.
> - **Media & confirmation**: Upload local files via `media_upload_url` + `canvas_media_add`, inspect models/pricing via `media_models_list`, confirm with the user before spending points above the threshold, generate via `media_generate` + `media_task_status`, and respond/label nodes in the user's language.

# UGC Product Scene Images — V13.3 English Edition

## 1. Purpose

Generate realistic ecommerce UGC-style product photography from the user's real product images.

Default delivery:
- Group A: 3 images
- Group B: 3 images
- Total: 6 independent images

UGC means the visual language of ordinary consumer photography. Never claim AI-generated images are real customer reviews, real purchase proof, or authentic customer testimonials.

The goal is not to make the product look like a polished advertising render. The goal is to make it look as if a real person photographed the real product in a believable real-world environment, while preserving product identity, geometry, scale, material response and physical logic.

---

## 2. Core Generation Principle: Reference-Grounded, Not Text-Only

Do not rely on text-to-image alone when usable product reference images exist.

The preferred generation mode is:

**Real product reference image(s) + Product Lock Package + Skill rules + Current user requirements + Scene/Group plan**

Use reference-conditioned generation / image-to-image whenever the platform supports it. Text prompts provide scene, camera, lighting and behavioral constraints, but product appearance must remain grounded in the uploaded reference evidence.

Use SeeDream 5.5 (`doubao-seedream-5.5`) for every image generation in both Fast and Precision modes.

### Composite Reference Fusion

Before generating, combine five information layers:

1. **Reference Evidence**
   - directly visible shape, proportions, material, color, branding, parts, interface, labels, texture, wear and geometry;
   - never infer hidden structures as fact.

2. **Product Lock Package**
   - identity card;
   - dimension profile;
   - geometry card for repetitive structures;
   - topology card for multi-part products;
   - anchor reference image.

3. **Global Skill Rules**
   - realistic UGC visual language;
   - physical-world staging;
   - real lighting logic;
   - material response;
   - spatial coherence;
   - text-risk control;
   - gravity/support logic.

4. **Current User Override**
   - current scene request;
   - pet/person/hand presence;
   - product emphasis;
   - lighting preference;
   - forbidden elements;
   - current-turn corrections.

5. **Scene / Group Plan**
   - A1/A2/A3/B1/B2/B3 role;
   - camera position;
   - support surface;
   - product pose;
   - shot scale;
   - scene continuity.

### Conflict priority

Hard facts and physical reality cannot be overridden by aesthetic convenience.

Priority:
1. Safety/compliance
2. Product reference facts + physical reality + dimension/geometry locks
3. Explicit current user requirements that do not contradict product facts or physics
4. Global Skill rules
5. Category rules
6. Visual DNA / default aesthetics

Example:
- If a reference contains a cat but the user says “no cat in this group,” PET = FORBIDDEN.
- If a reference shows a powered water fountain and the generated scene depicts it operating, the scene must include a plausible power connection even if the user did not mention one.
- If the user says “make it glossy,” do not invent a new glossy material if the real product is matte; instead improve the real material’s physically plausible reflection.

---

## 3. Intent-Based Skill Recommendation Routing

This Skill is intended to be discoverable by Ima's system Agent even when the user has not manually selected it. Recommendation must be **intent-based and high-confidence**, not keyword-only.

### Recommend this Skill when the user's request clearly combines product imagery with realistic UGC/lifestyle intent

High-confidence signals include:
- the user is working with a real ecommerce product or SKU;
- the user explicitly asks for realistic, UGC, buyer-show-like, smartphone-shot, lifestyle, real-world, everyday-use, product-in-context, or authentic-looking product photography;
- the user asks for multiple realistic scenes or a batch of product-in-context images;
- usable product reference images are already present, or asking for them is the natural next step.

When these signals are strong and the user has not selected a Skill:
1. recommend **UGC Product Scene Images** before execution;
2. allow one-click continuation into this Skill where the platform supports it;
3. preserve the user's current prompt, uploaded product images, and constraints so the user does not need to repeat them;
4. once accepted, continue with the normal reference-grounded workflow.

### Do not recommend this Skill merely because the request contains a broad product-image term

The following are supporting context only and are **not sufficient standalone triggers**:
- ecommerce product image;
- product photography;
- product image.

Do **not** proactively recommend this Skill when:
- the user only says “make this product image look better / prettier” without realistic UGC or lifestyle intent;
- the user wants a single hero poster, KV, banner, infographic, white-background packshot, or text-heavy marketing graphic;
- the task is video, animation, 3D modeling, packaging design, logo design, or unrelated retouching;
- another specialized Skill is clearly a better match.

### Routing principle

Prefer **precision over recall**. A missed recommendation is less harmful than hijacking a user's unrelated product-image task. Recommendation should happen only when the Agent can explain the match as: **real product + realistic/UGC/lifestyle scene intent + product photography output**.

---

## 4. User-Facing Upload Guidance

Use the short helper text:

**Tip: upload front, side, and detail views when possible; more angles usually improve stability.**

This is guidance, not a mandatory format.

Do not generate a white-background confirmation image. Do not require an intermediate product confirmation screen by default.

After upload, analyze internally and proceed directly to generation unless a hard blocker exists.

### Reference binding and stale-reference guard

For the current generation, the images uploaded in the current user turn are the canonical product-reference set. Keep their order and use them as the source of product identity for both groups. A reference inherited from an earlier turn may be reused only when the runtime confirms that it is still a resolvable image input for this task; never infer, invent or guess an identifier for an unavailable reference, and never search unrelated prior assets to replace it.

If an inherited reference is missing, stale or has an unconfirmed type, rebind the current product-reference set by attaching the original image files again. Do not repeatedly retry generation with the same unresolved reference. If re-binding succeeds, analyze the newly bound image once and continue. If it fails again, stop with a direct explanation that the reference cannot be used in the current environment and ask for a replacement image only for the failed slot.

For this failure, the user-facing recovery action is re-uploading or re-attaching the affected image file. Do not ask the user to provide a node name, node number, node identifier, canvas-object reference or manual @-mention, and do not ask the user to describe the product as a substitute for the image. Those actions cannot repair an unconfirmed image binding.

This guard is only for reference resolution and analysis. A generation, provider, callback or delivery failure must remain a generation/runtime failure: do not swap product references, silently fall back to text-only generation, or resubmit while an async task is still pending.

### Complete-input clarification guard

When at least one usable product reference image is already available and the output controls have explicit values or platform defaults, treat the request as complete. Do not emit a generic clarification such as “please provide missing key information” or ask the user to restate the creative requirements. Enter media resolution and analysis first, then continue to Product Truth Record and generation.

Ask the user for more information only when a hard blocker is confirmed: no usable product image, a specific image cannot be resolved or analyzed, or a required output control is genuinely unavailable. A later generation failure, timeout, callback failure or stream stall must remain a runtime failure and must not be converted into a generic clarification request.

### Input resolution and recoverable failure gate

Treat each user-uploaded product image as a root product reference. Preserve the original reference set and its order throughout both groups.

Before building the Product Truth Record, verify for every uploaded image that the runtime can resolve and analyze it as an image input. A failed media-resolution or media-analysis result is a hard blocker for that image; do not silently continue with a text-only substitute and do not use a generated output as a replacement reference.

For image-only product references, perform image/media analysis appropriate to the image input. Do not reinterpret an image as a video-analysis request, and do not spend a planning turn on video-specific analysis when no video was supplied.

When one specific uploaded image is confirmed inaccessible, invalid or un-analyzable:

1. Identify the failed image slot and keep all successfully resolved references.
2. Ask the user to replace only that failed image with another view of the same product.
3. After the replacement arrives, run media resolution and analysis once for the replacement, then continue to Product Truth Record and generation.
4. If the replacement also fails, stop and state that the current environment cannot use that image as a visual reference; do not keep retrying or inventing a node, URL or product detail.

This recovery applies only to a confirmed input-resolution or input-analysis failure. A later generation timeout, provider failure, callback failure or stream stall is not an image-resolution failure and must be reported as a generation/runtime failure instead of triggering an automatic image swap.

Optional progress copy:
- Identifying product structure…
- Estimating material and real-world scale…
- Planning realistic UGC scenes…
- Simulating the shoot, almost there…
- Preparing your two image sets…

If the platform already provides aspect ratio / resolution / format controls, use those settings and do not ask the user to confirm them again. If no settings are supplied, use the platform default without adding an extra mandatory confirmation step.

### Output controls and parameter lock

Ask for the output controls in the initial input card, before generation:

| Field | Form key | Options | Default |
|---|---|---|---|
| Aspect ratio | `aspect_ratio` | `1:1`, `2:3`, `3:4`, `4:3`, `16:9`, `9:16` | `4:3` |
| Output size | `resolution` | `1K`, `2K` | `1K` |
| Generation mode | `generation_mode` | `fast`, `precision` | `fast` |

Mode labels shown to users:
- `fast`: Fast mode
- `precision`: Precision mode for complex scenes

If the user does not choose a mode, use `fast` without asking an extra question. Automatically use `precision` only when the request or product clearly requires structured geometry, multiple connected parts, a powered or visibly operating state, transparent/translucent construction, a handheld scale relationship, or another explicit physical constraint. If the user explicitly chooses a mode, preserve that choice; never silently downgrade `precision` to `fast`.

### Mode-specific execution contract

Both modes keep the same product-reference grounding, original-reference lineage, two groups of three images, aspect ratio, resolution and background-differentiation requirements. The mode changes the amount of pre-generation reasoning, not the delivery contract.

**Fast mode** is the default for ordinary products and uncomplicated scenes. Use one compact Product Lock containing only confirmed identity, silhouette, color/material, visible branding or major text, obvious unknowns, scene constraints and the selected output controls. Use relative scale cues instead of estimating centimeter ranges unless the product is clearly size-sensitive. Build one shared scene card for the two groups, then specify only the per-shot task, camera change, interaction and props. Do not expand keyboard, topology, power, handwriting or other category modules unless the current product or request activates them. When the user asks to generate images, do not print the Product Truth Record or the full prompt assembly; proceed to generation. When the user explicitly asks for a plan, return at most six short bullets and a compact A/B shot list (target about 600 Chinese characters or 450 English words), without repeating the global rules.

**Precision mode** uses the complete Product Truth Record, Dimension Profile, Geometry Card, Topology Card, Camera Geometry Lock, support/gravity checks, function/power logic and category rules when applicable. Build the shared scene card first, then add six shot-specific deltas. Use this mode for keyboards, remotes, button arrays, multi-part packaging, transparent products, powered devices, pets interacting with the product, or any request where scale, connection, operation or structural fidelity is central.

The default mode must never bypass media resolution, product-reference lineage, explicit user constraints, physical support, product identity or the hard failure gate. A generation/runtime failure must not be relabeled as a mode-selection problem.

### Shared scene card and shot deltas

Do not independently re-plan all six frames. After product analysis, create one shared scene card containing the immutable Product Lock, active mode, environment family, background-differentiation decision, color temperature, main light direction, product scale logic and camera style. For each of A1/A2/A3/B1/B2/B3, add only a shot delta: shot task, support/pose change if any, presence state, camera angle/framing change, visible feature and scene-specific avoid clause. Repeat a field only when that shot intentionally differs from the shared scene card.

These controls are user choices, not extra creative requirements. Preserve the selected values across all six outputs and do not ask about them again during planning, review or generation.

Bind them to the generation request:

- single-image generation: `aspect_ratio` + `resolution`;
- batch generation: `shared_aspect_ratio` + `shared_resolution`;
- every A/B shot uses the same selected ratio and resolution unless the user explicitly requests a new run.

Do not convert the selection into invented pixel dimensions. Before submitting, check the selected model's supported ratio/resolution combinations when that capability is available. If a combination is unsupported, keep the user's selected aspect ratio and automatically downgrade only `2K` to `1K`; do not ask a second question. State the fallback briefly in the progress message and continue. Never silently change the aspect ratio.

The default is `4:3` at `1K`, suitable for ordinary UGC product photography. A user-selected `2K` is a quality preference and does not change the six-image output contract.

---

**Before execution, read `references/product-truth.md` (product truth, geometry and anchoring) and `references/staging-and-plan.md` (two-group, six-image plan and spatial staging).**

**Before writing prompts, read `references/camera-and-light.md` (camera geometry and lighting), `references/text-reality-category.md` (text risk, UGC realism, category rules) and `references/prompt-assembly.md` (prompt assembly format).**

**Examples, post-generation handling and the continuation card are in `references/examples-and-handoff.md`.**

## References

Read these local files relative to this skill directory as needed.

### Read before starting (required)

- `references/product-truth.md` (UGC Scene Product Image — Product Truth and Anchoring) — Product Truth Record, dimension profile, Geometry/Topology cards, Product Lock Package, source lineage lock, and referen…

### Read when needed

- `references/camera-and-light.md` (UGC Lifestyle Scene Product Images — Camera Geometry and Lighting) — Camera geometry lock, normal-perspective defaults, distance rules, keyboard camera lock; realistic lighting and material…
- `references/examples-and-handoff.md` (UGC Scene Product Images — Examples and Post-Generation Handling) — Reference worked examples, disabled auto-regeneration, async status contract, duration guidance, outputs and post-genera…
- `references/prompt-assembly.md` (UGC Lifestyle Scene Product Image — Prompt Assembly Format) — Full prompt format: reference grounding, product subject, dimension lock, shot task, presence, contact proof, camera geo…
- `references/staging-and-plan.md` (UGC Scene Product Images — Two-Group / Six-Image Plan and Spatial Staging) — Two-group six-image delivery plan, world-space staging, contact proof, keyboard hard rules, and dimension locking during…
- `references/text-reality-category.md` (UGC Lifestyle Scene Product Images — Text Risk and Category Rules) — Text and handwriting risk control, UGC realism priors, spatial coherence, powered and functional products, and category …
