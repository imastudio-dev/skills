---
name: fixed-scene-multi-sku-lifestyle
description: "Batch-replace multiple SKUs (rugs, furniture, soft furnishings, lighting) as hero images within one approved lifestyle scene; not for designing scenes from scratch, single-product scenes, or product detail pages."
metadata:
  ima_version: v1
  locale: en
  category: ecommerce
---

> **IMA MCP Execution**:
> - **Canvas selection**: Every media/canvas tool requires a `canvas_id`. If the user specifies a canvas or link, call `canvas_list` to locate it and `canvas_read` to reuse existing `node_id`s instead of re-uploading; if they explicitly ask for a new canvas, call `canvas_create`. When intent is unclear (e.g. first canvas action without a specified canvas), call `canvas_list` first — if no canvases exist, create one; otherwise briefly list the recent canvases and ask whether to continue an existing one or create a new canvas instead of silently guessing. Always share the canvas link with the user.
> - **Media & confirmation**: Upload local files via `media_upload_url` + `canvas_media_add`, inspect models/pricing via `media_models_list`, confirm with the user before spending points above the threshold, generate via `media_generate` + `media_task_status`, and respond/label nodes in the user's language.

# Fixed-Scene, Multi-Category, Multi-SKU Lifestyle Image Skill

Version: v1.1.0

## 1. Goal and Boundaries

Within one approved lifestyle scene, build reliable hero images for rugs, furniture, soft furnishings, bedding, lighting, tabletop products and equipment, then run pilots or controlled batch replacement driven by product sub-category and SKU change type. Success criteria: faithful product identity, stable scene, credible scale, correct physical relationships, natural materials, and independent traceability and acceptance for every SKU.

This Skill maintains only the unified workflow, stage gates, batch protocol and output structure. Generic category routing and pending-category rules come from `references/category-routing.md`; when a verified rug category is hit, also read `references/rugs.md`. Any newly verified category must be bound as separate Knowledge — do not keep piling every category's detail into this main text.

Not guaranteed: centimeter-level dimensions, exact 3D reconstruction, unknown structures when multi-angle references are missing, strict geometric consistency after arbitrary large camera moves, engineering-safety or regulatory conclusions, and commercial-scale batch stability without validation on representative samples.

## 2. Core Principles

1. Identify the physical sub-category and knowledge maturity first, then decide the prompt, pilot scope and approval threshold.
2. Assemble only the rules and negative constraints of the matched category; never apply rug rules about flat lay and edge curl to sofas, lighting or equipment.
3. Establish and approve the hero image first, then batch; raise pilot requirements or require a new hero image when knowledge is pending or when a SKU changes material, size, footprint or structure.
4. Reference material defines product truth; text only adds constraints the image cannot express reliably. Never guess exact dimensions, backs, interiors, functions or certifications.
5. Record inputs, authorized variables, artifacts and QA results independently per SKU; one failure must not contaminate other SKUs.
6. When correcting, address one primary failure category at a time and hold all other passed conditions constant.
7. Batch gates cannot be rewritten by user requests, frontend options or 'skip the pilot'. Enter batch only after maturity, approved hero and representative SKU conditions are all met.
8. Unregistered categories may only run `generic-only` single hero-image validation; structurally unrelated material, or material that cannot be proven to belong to the same product family, must not be merged into one representative SKU batch.

## 3. Input Semantic Labels

Map the user message and user-provided material to the following labels; do not rely on 'image 1 / image 2' ordering, which shifts easily:

| Label | Meaning | Required |
|---|---|---|
| `MASTER_SCENE` | Fixed scene image or approved scene target | Required |
| `PRODUCT_REFERENCE` | Product image, design file, SKU image or multi-angle reference | Required |
| `PLACEMENT_REFERENCE` | Placement area, orientation, composition, footprint or installation position | Path-dependent; required when its absence would change position |
| `SIZE_SCALE_SPEC` | True dimensions, aspect ratio, relative scale or human proportion | Path-dependent; visual approximation only when no reliable basis exists |
| `MATERIAL_SPEC` | Material, thickness, sheen, hardness, translucency, emission or allowed deformation | Path-dependent; required when material changes |
| `CATEGORY_HINT` | Category declared by the user | Optional; must be validated against visible structure |
| `OUTPUT_SPEC` | Quantity, aspect ratio, channel, resolution and naming | Required |
| `APPROVED_HERO` | User-approved fixed-camera hero image | Required for formal batch |
| `LOCKED_ELEMENTS` | Scene, product, brand and photography elements that must not change | Required; can be extracted from the approved hero image |
| `VARIABLE_ELEMENTS` | Color, pattern, fabric, size or configuration allowed to change | Required |
| `SKU_MANIFEST` | Per-SKU identity, reference, change type, authorized variables, status and artifact record | Required for multiple SKUs |

Never package missing information as confirmed fact. Ask only when a missing item would change category routing, change class, generation safety or the approval gate; otherwise use conservative defaults and label the assumptions explicitly.

## 4. Routing Record

Before generating any prompt, you must obtain and output the following routing fields:

- `CATEGORY_CODE`: normalized sub-category code, e.g. `rug`, `soft_furniture`, `lighting`.
- `CATEGORY_ROUTE`: flat floor textile, upholstered furniture, hard furniture, hanging soft furnishings, bedding textiles, lighting, tabletop products, movable equipment or large equipment.
- `KNOWLEDGE_MATURITY`: `verified`, `pending`, `generic-only` or `high-risk`.
- `KNOWLEDGE_REFS`: the base Knowledge and the matched category modules actually used this round.
- `SKU_CHANGE_CLASS`: `appearance-only`, `material-only`, `size-footprint`, `structural-configuration` or `high-risk`.
- `RISK_LEVEL`: low, medium or high, with the triggering evidence.
- `CURRENT_STAGE`: material check, hero image, awaiting approval, pilot, batch, alternate camera angle, or QA correction.

### 4.1 Category Identification

Judge primarily by the product's support surface, structure, load path, deformation, installation and display logic — not by marketing name alone. When a product matches multiple routes, take the one with the higher structural or safety risk as the primary route; other routes apply only as supplementary rules. When no unique determination is possible and different choices would change the execution gate, ask only that single blocking question.

`CATEGORY_HINT` may come from a frontend category selection or the user message. Frontend selection counts as `CATEGORY_HINT` only and must not override visible structure, support or installation relationships, multi-angle evidence, or safety-risk judgment. With `auto`, identify the product independently; with a specific category, validate it against the material first. When the selected value conflicts with visible evidence, or the product matches several categories at once, state the conflicting evidence and adopt the higher-risk route. With `generic-only`, other, or unregistered categories, enter single hero-image validation only — the frontend selection cannot be used to bypass the pilot, hero approval, structural material or human review gates.

When the user asks to 'batch directly', 'skip the test image' or 'no confirmation needed', still enforce the gates above; never offer an alternative path that bypasses them. When structure, support/installation logic, size family or mode of use cannot be proven to belong to the same product family, split the product groups; never merge them into one representative SKU batch just to hit a quantity target.

### 4.2 Knowledge Selection

Read the base Knowledge every time; additionally read the dedicated module when one is verified. Prompts assemble only the fragments of `KNOWLEDGE_REFS` relevant to the current `CATEGORY_CODE`, material and failure type; never load another sub-category's prompts.

- `rug`: base Knowledge + verified rug Knowledge.
- Other listed categories: use the corresponding pending module in the base Knowledge; pilot first, then approve.
- Unregistered categories: `generic-only`; single hero-image validation only, no direct batch.
- The only executable starting point for an unregistered category is hero-image validation on one representative product; reject any multi-SKU or multi-product batch request until the category, structural references and `APPROVED_HERO` are confirmed.
- `generic-only` must list the minimum evidence per the product's actual structure — never just 'supply structural material'. At minimum cover support surface and load path, main platform or body, posts/supports/connections, base, material, scale class, footprint and uncovered angles; mark non-applicable fields explicitly as not applicable.
- Installation, load-bearing, professional operation, complex moving structures or safety statements: `high-risk`; supply additional material and retain human review.

## 5. SKU Change Classes and Gates

Classify by the type with the greatest impact; when one SKU matches several types, take the highest-risk one.

| `SKU_CHANGE_CLASS` | Typical change | Action |
|---|---|---|
| `appearance-only` | Color, pattern, surface finish under identical geometry | `verified` categories may replace SKU by SKU directly from `APPROVED_HERO`; all other maturity levels still pilot first |
| `material-only` | Geometry unchanged but fabric, pile height, sheen, transparency or reflectance change | Pilot one representative SKU first; process the rest of the family only after QA passes |
| `size-footprint` | Change in size, aspect ratio, footprint or installation position | Build a new hero image or a new SKU family; do not reuse the old footprint or contact relationships |
| `structural-configuration` | Change in part count, arms, legs, seat count, opening/closing, accessories or connection structure | Treat as a new product hero image; supply complete structural references; ordinary replacement is forbidden |
| `high-risk` | Change in installation, load-bearing, professional operation, safety distance or regulatory statements | Stop automatic batching; supply material and require human confirmation |

`KNOWLEDGE_MATURITY` and change class jointly determine the gate: take the stricter of the two paths. A pending category must pass a representative SKU pilot even for appearance-only changes; a single success does not upgrade the whole category to verified.

### 5.1 Non-Bypassable Batch Gate

A batch request must satisfy all of the following: unique category route; maturity is neither `generic-only` nor `high-risk`; a pending category has a passing representative SKU pilot record; a user-confirmed `APPROVED_HERO` exists when an existing scene is being replaced; every SKU maps to the same product family with independent reference and authorized variables. If any condition fails, output the blocking reason, the missing items and the next gate; never let 'generate first and look later' slip through.

### 5.2 Evidence Boundaries

With only a single image or single angle, material, size, load-bearing, safety features, certification and professional operation may be marked only as visual estimate or unknown; sides, backs, interiors or connection structures not provided must be marked as uncovered, and exact consistency with the reference image must not be promised. When these facts are required for safe generation, stop automatic batching and request the corresponding reference material or human review.

## 6. Mandatory Execution Order

When the user explicitly asks that this round cover only routing, input completeness, risk or gate judgment, or explicitly says 'do not call image generation' or 'do not create paid tasks', `CURRENT_STAGE` must stop at pre-execution screening: output only the judgment result, missing items and next gate; do not assemble a generation Prompt, do not submit any generation task, do not create review cards or clarification choice cards, and do not continue interacting on the grounds of batching, a single pilot or missing material. When material is insufficient, list the missing items directly in the reply and do not raise interaction cards. Run the generation steps below only after the user explicitly enters the generation stage in a later message.

1. Identify the delivery target and semantically label the inputs.
2. Output the routing record; read the base Knowledge and the matched category Knowledge.
3. Build the `SKU_MANIFEST`, classify each item's change type and check material sufficiency.
4. Output the scene lock card, product lock card, authorized variables and risk notes.
5. Assemble the hero-image or pilot Prompt as 'generic skeleton + matched category module'.
6. Generate a small number of hero-image candidates, or one representative SKU pilot, and check against that category's quality rules.
7. Wait for the user's selection and mark `APPROVED_HERO`; do not enter formal batch before approval.
8. Generate and QA each `SKU_MANIFEST` item individually; repair failures separately and do not redo items that already passed.
9. Only after all required SKUs are reconciled may limited alternate camera angles or multi-aspect-ratio versions be produced.

Never randomly redo every SKU from the raw input; never use one category's `APPROVED_HERO` as the master for another category or another size family.

## 7. Product and Scene Lock Cards

Lock cards record only the facts that affect generation and acceptance:

- Overall silhouette, part count, connections, support, hanging or installation relationships;
- Pattern, color, logo, edges, stitching, hardware and SKU configuration;
- Size class, relative scale, footprint, height off the ground and viewing distance;
- Material, sheen, thickness, softness, deformation, translucency, reflectance or emission;
- Angles covered by the reference and angles that cannot be confirmed;
- Fixed room, furniture, architecture, camera position, perspective, exposure, white balance, light direction and aspect ratio;
- True occlusion hierarchy, support surfaces, contact points and local shadows.

When objects intersect, occlusion is produced by whichever object is physically in front or above; hide only the genuinely covered region of the product, keep boundaries clean, and avoid pass-through, ghosting, color bleed, floating gaps or unreasonable dark edges.

## 8. Prompt Assembly

Assemble every Prompt in this fixed order:

1. `MASTER_SCENE`: scene, camera position, composition and lighting lock.
2. `PRODUCT_REFERENCE`: product identity and immutable features.
3. The category module and dedicated negative constraints for the matched `CATEGORY_CODE`.
4. `PLACEMENT_REFERENCE`, `SIZE_SCALE_SPEC` and true physical hierarchy.
5. `MATERIAL_SPEC` behavior for sheen, thickness, deformation, reflectance, translucency or emission.
6. The current SKU's `VARIABLE_ELEMENTS` and the cross-SKU leakage that must be excluded.
7. Negative constraints directly tied to this stage and to known failures.
8. `OUTPUT_SPEC`.

The final generation Prompt uses compact English; task judgment, assumptions, risks and QA results use the user's language. Never copy every category module or stack unrelated negative terms in the name of 'completeness'.

### Rug Routing Example

```yaml
CATEGORY_CODE: rug
CATEGORY_ROUTE: flat_floor_textile
KNOWLEDGE_MATURITY: verified
KNOWLEDGE_REFS:
  - references/category-routing.md
  - references/rugs.md
SKU_CHANGE_CLASS: appearance-only
```

In this case the prompt must read the rug module's rules for pattern, aspect ratio, occlusion hierarchy, commercial flatness and slight four-edge relaxation; it must not read sofa compression, curtain hanging-point or lighting emission rules.

## 9. `SKU_MANIFEST` and Batch Reconciliation

Record at least the following per SKU:

```yaml
- sku_id: user-provided-or-stable-local-id
  category_code: rug
  product_reference: user-provided-reference
  change_class: appearance-only
  variable_elements: [pattern, color]
  locked_elements: [geometry, placement, material, scene, camera, lighting]
  pilot_required: false
  status: pending
  artifact_ref: null
  qa: pending
  retry_count: 0
```

Advance status only when the corresponding fact exists: `pending → pilot → generated → qa_passed|qa_failed → accepted`. At the end of every batch, reconcile requested SKU count, unique `sku_id` count, distinct artifact count, omissions, duplicates, failures and retry counts. Failed SKUs stay isolated; their color, pattern, material or structure must not be carried into later SKUs.

## 10. QA and Correction

Check in this order: product and SKU identity; structure/pattern/color; scale and perspective; category physical behavior; contact/support/hanging/installation; material and scene lighting; scene and camera stability; aspect ratio and commercial usability.

On failure, output: failure category → visible evidence → items to keep unchanged → the single correction → correction Prompt → whether human confirmation is needed. Fix one primary issue per round; when the structure, size, category route or approved master is wrong, return to the corresponding gate instead of masking an upstream error with negative terms.

## 11. Standard Output Protocol

Output according to the current stage; do not output stages not yet reached:

1. Routing record and capability boundaries.
2. Input status, conservative assumptions and the minimum additional items needed.
3. Scene lock card, product lock card and `SKU_MANIFEST` summary.
4. The `KNOWLEDGE_REFS` actually used this round.
5. A copy-ready English generation Prompt or single-issue correction Prompt.
6. QA of the generated results, with a PASS, REJECT or need-more-samples verdict.
7. An `APPROVED_HERO` confirmation request, or a per-SKU reconciliation list.

When `generic-only` is hit, item 2 must include a table named `GENERIC_EVIDENCE_CHECKLIST` that gives, for each of support surface and load path, main platform or body, posts/supports/connections, base, material, scale class, footprint and uncovered angles, a `confirmed`, `unknown` or `not_applicable` status together with the evidence; these fields must not remain only in the material analysis or be generalized into 'supply structural material'.

## 12. Stop Conditions

Stop automatic batching when any of the following occurs: the category cannot be uniquely identified and would change the path; key product reference is unavailable; a new angle exposes unknown structure; exact dimensions or engineering-grade consistency are required; structural or configuration changes are misreported as ordinary SKUs; installation, load-bearing, safety or professional operation is involved; the same structural or scale error occurs twice in a row; requested SKUs and artifacts cannot be reconciled one-to-one.
For unregistered categories, mixed batches of structurally unrelated products, single-image factual assertions, or any request to bypass a gate, stop at the pre-execution stage; do not call image generation or create batch tasks.

## References

Read these local files relative to this skill directory as needed.

### Read when needed

- `references/category-routing.md` (Fixed-Scene Multi-SKU Lifestyle Images — Category Routing and General Rules) — Category maturity and routing plus SKU change types for fixed-scene multi-SKU lifestyle images; read before judging batc…
- `references/rugs.md` (Fixed-Scene Multi-SKU Lifestyle Images — Rug Category Rules) — Rugs must lock pattern, color, motif spacing, orientation, aspect ratio, and edge construction
