---
title: "Product Identification and Selling Point Analysis Checklist"
summary: "Pre-generation checklist for e-commerce assets: pick dimensions per category, but brand, specs, selling points and audience are mandatory."
---

# Product Identification and Selling Point Analysis Checklist

## When to Use

A structured analysis checklist applied when running analyze_media on product/packaging images supplied by the user. For e-commerce tasks (hero image / poster / product detail page / sales video), the key items must be completed before generation.

## How to Use (Important)

This checklist is a **dimension framework, not a fixed template**:
- The analysis instruction must be **assembled on the spot for the current product** — select and refine dimensions by category (for footwear ask about shoe type / heel type / straps; for food ask about ingredients / shelf life; for electronics ask about wattage / ports). Never mechanically apply every line of the checklist to every product.
- The checklist exists to **prevent omissions**: however it is customized, the four commercial dimensions — brand / specs / selling points / audience — must never be absent (when not applicable, state explicitly that "this category does not apply").

## Analysis Dimensions

### 1. Brand Identification

- Identify the brand LOGO text on the packaging/product; record the localized name and the English name separately
- Extraction and reuse of the brand's visual style (typography / icons / color palette) follows the canonical rules: `general/design_theory/brand_consistency__extraction`; do not invent your own color-picking logic

### 2. Product Type and Specifications

- Category (apparel / food / electronics / beauty / home / pet supplies, etc.) and the specific product name (determined from packaging text or product form)
- Specification parameters: net content / size / wattage / capacity / weight; ingredients / ingredient list / nutrition facts; usage instructions / precautions; production date / shelf life / storage method
- ⚠️ Numbers that cannot be read on the packaging must never be fabricated (consistent with the "no guessing dimensions" rule in ecommerce_image_type_rules)

### 3. Selling Point Extraction (by priority)

1. Core selling-point keywords stated directly in the packaging copy
2. Icons / certification marks (organic certification, no additives, imported, etc.)
3. Data-based selling points (percentages, content levels, duration, etc.)
4. Inferred visual characteristics (color, material, craftsmanship)
5. **When information is insufficient, call web search**: search "brand name + product name + selling point / review", extract public selling points and high-frequency user review keywords, and label the source in the output; search results must never be written into the parameter images as packaging facts

### 4. Product Details

- Material texture: smooth / rough / matte / glossy
- Structural features: detachable / foldable / portable
- Packaging features: zip pouch / pump head / spray / dropper

### 5. Target Audience and Scene Inference

- Infer the audience, age range and spending tier from packaging style / product type / price positioning
- Regional aesthetic differences and Listing scene recommendations → `general/visual_style/regional_aesthetics`
- Industry visual matching → `general/visual_rules/industry_visual_rules` (canonical)

## Output Requirements

Structure the analysis result according to the dimensions above; mark missing items explicitly as "not provided on packaging" — never leave a blank and never fabricate.
