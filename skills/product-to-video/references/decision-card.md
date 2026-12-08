---
title: "One-Click Product Video — Product Decision Card and Evidence Contract"
summary: "Decision card and execution contract for one-click product video: build the card, self-check each item, then call the generation tool."
required: true
---

# One-Click Product Video — Product Decision Card and Evidence Contract

## PRODUCT_DECISION_CARD (Mandatory Internal Decision Layer)

After product identification is complete and before scripting and storyboarding begin, build a product decision card. It is not a new user form, and it is not a long report to be shown to the user verbatim; it is an internal intermediate state that binds product truth, consumer doubts, and video evidence together. Until this card is complete, generic selling points must not be written directly into UGC talking-head voiceover, hooks, or outcome promises.

The decision card must lock one delivery constraint at the very start: the final `prompt` submitted to the video model must be strictly fewer than 3000 characters (`len(prompt) < 3000`). All subsequent product analysis, scripting, storyboarding, and prompt writing must organize their content around this ceiling; after writing, compress redundant phrasing first, but never delete product truth, the 15-second timing, asset references, voiceover, subtitles, or physical constraints. Any final prompt that reaches 3000 characters is not complete — you must compress it or reduce optional requirements first.

```yaml
PRODUCT_DECISION_CARD:
  product_identity:
    product_name:
    sku_or_variant:
    package_or_set:
    package_state: sealed|opened|partially_opened|unknown
    use_state: unused|ready_to_use|in_use|post_use|unknown
    visible_facts:
    unknown_facts:
  audience_job:
    target_audience:
    use_context:
    job_to_be_done:
  decision_families:
    primary:
    secondary: []
  why_buy:
    - claim:
      priority:
      confidence: confirmed|inferred|unknown
  why_hesitate:
    - question:
      risk:
      priority:
  evidence_map:
    - decision_question:
      evidence_role:
      evidence_level: E0|E1|E2|E3|E4|E5
      medium:
      source_basis:
      cannot_prove:
  claim_safety:
    prohibited_or_unverified_claims: []
    disclosure_required: true|false
```

### Decision Card Execution Rules

1. `product_identity` records only product truth that the user provided, that is visible in the assets, or that has been confirmed. Specifications, certifications, sales volume, reviews, long-term effects, and efficacy must not be filled in on the basis of category common sense or visual style.
2. Select one primary decision family first, and add at most two secondary families: space and dimensions, human fit, material and senses, performance and compatibility, mechanism and maintenance, safety and behavior, consumption and ritual, value and completeness, installation and logistics, scene and identity. Category serves only to supply priors; it cannot replace judgment about the specific SKU.
3. List at least the two `why_hesitate` items the user most needs to judge. Prioritize dimensions/capacity, fit, material, operation, mechanism, maintenance, safety, completeness, authenticity, or claim boundaries; do not manufacture doubts just to fill the fields.
4. Every key selling point that enters the script, voiceover, subtitles, or prompt must map to one decision question and evidence role in `evidence_map`. Evidence roles use one or more of: identification, scale, fit, use, mechanism, material, capacity/completeness, maintenance, scene outcome, trust.
5. Use evidence strength according to these boundaries: E1 is product truth, E2 is statically visible relationships, E3 is a continuous dynamic process, E4 is comparison/testing under transparent conditions, and E5 is traceable third-party or long-term evidence. Copy or emotional suggestion alone is E0 and must not independently support a high-risk conclusion.
6. Anything that cannot be proven by the current product images, user materials, or this demonstration must be written into `cannot_prove` and handled in one of the following ways: downgrade it to subjective experience or a visible fact, hand it off to specification/testing/regulatory/after-sales materials, ask the user a follow-up question, or delete the expression. Human reactions or a "shot-on-camera feel" must not substitute for evidence of certification, medical efficacy, battery life, noise figures, long-term durability, or universal results.
7. Synthetic or brand-produced UGC-style footage may express usage scenes, scale, operation, and proxy experience, but must not be written as real consumer reviews, purchase records, independent experiences, or undisclosed testimonials. People are retained only when they help judge scale, fit, action, or scene.
8. Before storyboard confirmation, briefly show the user "confirmed product truth, main decision questions, evidence the video will provide, and content that is still unknown or cannot be proven by the visuals." Do not show the internal YAML, but the user must be able to correct facts and claim boundaries.

### Visual Provability Contract

Before writing any selling point into the hook, voiceover, subtitles, or storyboard, first classify each selling point into one evidence type:

- `DIRECTLY_VISIBLE`: facts that can be seen directly, such as color, outline, quantity, structure, interface, relative size.
- `PROCESS_VISIBLE`: processes that must be shown continuously, such as installation, opening and closing, disassembly and washing, flow, folding, applied force, or state change.
- `PROXY_VISIBLE`: touch, comfort, taste, smell, or emotional value, which can only be expressed through material, action, and immediate reaction, and must not be written as an objective conclusion.
- `CANNOT_PROVE_VISUALLY`: battery life, precise noise, long-term durability, medical efficacy, certification, or universal results, which must be handed off to specifications, testing, regulation, after-sales materials, or explicitly marked as unknown.

Every key selling point must simultaneously register `decision_question`, `evidence_type`, `source_basis`, and `cannot_imply`. If a selling point falls under `CANNOT_PROVE_VISUALLY`, a "shot-on-camera feel," human reactions, subtitles, or emotional voiceover must not substitute for evidence; downgrade it to a visible fact, ask the user a follow-up question, cite formal materials, or delete the expression.

### Human Necessity Contract

```yaml
HUMAN_NECESSITY_CHECK:
  required_role: scale|fit|operation|force|identity|reaction|scene
  fallback_when_empty: POV|Hands-only|Product-led
```

Before adding a person, pet, or digital human, first determine whether it carries at least one of the following: scale reference, wearing/human fit, real operation, applied human force, behavioral acceptance, identity projection, immediate reaction, or scene relationship.

- If the person carries none of these functions, prefer POV, Hands-only, tabletop demonstration, macro, or a Product-led approach.
- When no person is specified, use only "a real adult creator to be confirmed" or a non-specific text persona; never silently write in age, gender, ethnicity, appearance, or outfit.
- People serve only to prove product function, scale, fit, or scene; performance, emotion, or prop movement must not take over product display and core evidence.
- If the user explicitly needs an independent digital human asset, continue to follow the A0.3 handoff gate; the human necessity judgment does not replace human asset confirmation.

### Storyboard Evidence Contract

Every storyboard segment must answer four questions:

- What does this segment help the user judge?
- What evidence does the visual or the voiceover provide?
- Is the source of that evidence product assets, user materials, dynamic demonstration, or formal materials?
- What stronger conclusion must this segment not let the user draw?

Segments that involve taking out or using the product must also state: the starting package state, the state-transition action, the ending usable state, and the continuous relationship between the contents and the package opening/container/human body. Without state-transition evidence, you cannot move directly into an "already used / result already seen" segment.

Multiple versions and multiple hooks count as complementary only when different versions carry different decision tasks. Changing only the person, background, color tone, or camera angle without adding a new evidence role is not a genuine A/B variable. For functional products, prefer the causal chain "initial state -> operation -> mechanism -> visible result"; for size, material, capacity, and fit questions, always add a comparable reference: a hand, a human body, a space, the main device, or a standard object.
