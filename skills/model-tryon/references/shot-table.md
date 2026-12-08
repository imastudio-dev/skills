---
title: "Model Fitting — Shot Table and Camera Coverage Rules"
summary: "Shot table built by image_purpose and first N rows per quantity, plus category-aware shot allocation overrides and full-body framing rules."
---

# Model Fitting — Shot Table and Camera Coverage Rules

Read this section before planning shots (Step 3): select rows by image_purpose and take the first N rows per quantity.

### Shot Table (select rows by image_purpose, take the first N per quantity)

| Shot | amazon_main | studio_three | lifestyle |
|------|-------------|--------------|-----------|
| 1 | § A · catalog front | § B.1 · studio front | § C · natural scene 1 |
| 2 | § A · catalog 3/4 side | § B.2 · studio side | § C · natural scene 2 |
| 3 | § A · catalog detail medium shot | § B.3 · studio back | § C · natural scene 3 |
| 4 | § A · catalog side | § B.1 · studio front (different pose) | § C · natural scene 4 |

### Shot Table Coverage Rules (category-aware takes priority)

**When the category determined in Step 2 · E is ∈ {shoes, bag, underwear, swimwear}**, ignore the static image_purpose allocation in the table above and instead select templates from the category's shot_allocation:

| category | Shot 1 | Shot 2 | Shot 3 | Shot 4 |
|----------|--------|--------|--------|--------|
| shoes | § D · product_focus (legs_and_feet close-up, low-angle 3/4, face not shown) | § D · product_focus (ankle top-down 3/4, face not shown) | § C · walking scene (face shown, full_body dynamic) | § C · seated scene (face shown, half-to-knee, foot naturally resting on a step / legs crossed) |
| bag | § B.1 · studio front (full_body carrying, front view) | § B.2 · studio side (full_body 3/4 side carry) | § B.3 · studio back (full_body, back carry) | § D · product_focus (handheld close-up, half_body, hands included, no standalone bag) |
| underwear | § B.1 · studio front (restrained half_body) | § B.2 · studio side (restrained half_body, no low-angle) | § B.3 · studio back (restrained half_body) | § C · scene (with an added layer: robe / oversized shirt / cardigan, 3/4 or full_body) |
| swimwear | § C · scene (must include pool / beach / resort setting, full_body front) | § C · scene (3/4 side full_body, same setting) | § C · scene (back full_body, same setting) | § C · scene (walking motion or a cover-up: sheer cover-up / straw hat / sunglasses) |
| lower_body_combo | § D · product_focus (legs_and_feet close-up: bottom hem + shoe side profile in the same frame, feet occupy 50% of the frame, face optional) | § C · walking scene (full_body walking motion: leg swing + the instant the shoe lands, face shown) | § B.2 · studio side (full_body side 3/4: trouser shape + shoe side in the same frame) | § B.1 · studio front (half_body focused on the top, briefly establishing overall coordination) |
| upper_body_combo | § B.1 · studio front (half_body focused on the top, including every layer) | § B.2 · studio side (half_body 45° side: sleeve length / shoulder line / outerwear side seam) | § B.3 · studio back (half_body back: back print / back cut) | § C · scene (full_body full outfit, simple bottoms to establish coordination as a fallback) |
| cross_layer_combo | § B.1 · studio front (full_body) | § B.2 · studio side (full_body) | § B.3 · studio back (full_body) | § C · walking or scene (full_body) |
| hero_item | Exactly the single-item row for `hero_item.category`, Shot 1 | Single-item row, Shot 2 | Single-item row, Shot 3 | Single-item row, Shot 4 |

**When category is ∈ {top, bottom, outerwear, dress, suit}**: the Shot table follows image_purpose per the table above; framing_brief is only responsible for injecting `framing_default / camera_angles / forbid` into each shot's template placeholders (no template swap). Specifically:
- outerwear / dress / suit: even if image_purpose = studio_three, Shot 1/2 must still be full_body (overriding the medium-shot wording that § B.1/B.2 may default to; use "full body head-to-toe, entire garment silhouette visible" for `{POSE DETAIL}` in the Prompt).
- suit: Shot 3/4 correspond respectively to half_body focused on the top and three_quarter focused on the bottoms.

**When category is ∈ {lower_body_combo, upper_body_combo, hero_item}**: the coverage rules above force the corresponding shot templates and ignore image_purpose; **cross_layer_combo**, because it defaults to full body, may continue to honor the amazon_main / studio_three / lifestyle branches of image_purpose (the table above provides only a generic fallback).
