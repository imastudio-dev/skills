---
title: "E-commerce Image Type Rules — Extended Image Types and A+ Modules"
summary: "Per-type rules for spec, unboxing, comparison, poster, brand and A+ images: numbers, accessories and promo claims must come from the user."
---

# E-commerce Image Type Rules (Extended Image Types and A+ Modules)

General authenticity and "no fabrication" rules (certifications, specifications, prices, sales volume, competitor data, etc.) are covered in `product_integrity_rules`; this file lists only the type-specific constraints.

## Spec / Dimension Image

Required:

- Figures for dimensions, weight, capacity, power, battery life, and similar must be provided by the user.
- Units must be correct, with no confusing mix of unit systems or abbreviations.
- Show only one set of main dimensions or a small number of key specifications.
- When exact figures are unavailable, provide only a visual size reference and do not label any specific numbers.

Prohibited:

- Guessing dimensions, weight, capacity, power, or battery life.
- Dense tables of small-print specifications.
- Using objects of unclear scale as a size reference.

## Package Contents Image / Unboxing Image

Required:

- Show what is actually included: the box, the product itself, accessories, manuals, and so on.
- Quantities, accessories, and bundle relationships must come from user-supplied information.
- Arrange items clearly so the user can see at a glance "what's included".

Prohibited:

- Fabricating free gifts, accessories, certification cards, manuals, or package contents.
- Letting the packaging or props steal focus from the product.

## Comparison Image

Required:

- Comparison dimensions must be explicit, e.g. material, capacity, structure, before/after usage flow, conventional design vs improved design.
- Comparison content must be verifiable or come from user information.
- Limit each image to 3-5 comparison points.

Prohibited:

- Disparaging competitors or making absolute claims that cannot be proven.
- Dense tables and excessive small print.

## Marketing Poster / Ad Creative

Required:

- One core hook or campaign benefit.
- The product must be clearly visible and not drowned out by text and decoration.
- Headlines short, strong, and readable.
- Platform, campaign, discount, price, countdown, and sales volume must be provided by the user.

Prohibited:

- Fake promotions, fake stock levels, fake countdowns.
- Too many badges, stickers, or burst labels.
- Long copy and complex layouts.

Generation notes:

- Feed ads: the product and the benefit must still be identifiable at thumbnail size.
- On Chinese-language e-commerce platforms, a stronger promotional feel may be acceptable.
- DTC and overseas platforms should be more restrained, leaning toward branding and lifestyle.

## Brand Visual Image / Campaign Image

Applies when the user requests brand visuals, a marketing campaign, a poster series, or key brand imagery.

Optional image types:

- Studio product photography: clean, geometric, premium — establishes the visual baseline.
- Lifestyle photography: the product placed in a real usage environment, emphasizing the target audience and usage context.
- Editorial poster: product + brand typography + tagline, suited to promotion and brand expression.
- Out-of-home advertising image: billboards, storefront displays, collateral extensions — shows the brand in applied contexts.
- Packaging lifestyle image: shows the packaging system — bags, boxes, labels, stickers — as brand touchpoints.
- In-use action image: shows the product being made, used, or experienced.

Generation notes:

- First extract the brand tone, material quality, usage context, and color characteristics from the product and logo.
- The logo must keep consistent proportions, colors, icons, and typography — never reinterpret it.
- Anchor prop, background, clothing, and surface colors to the brand's primary and secondary colors.
- A fixed set of 8 images is not mandatory; let the number depend on whether the user wants a complete campaign.

## A+ Module Images

A+ is brand-enhanced content below the product detail page on Amazon; it is not the same as the listing's main or secondary images.

| # | Module | Content | Size / Ratio |
|---|------|------|-------------|
| 1 | Brand banner | Brand story, visual impact, emotional connection | 2388×1024 / 21:9 |
| 2 | Pain points / scenarios | User pain points and usage scenarios | 1536×1024 / 3:2 |
| 3 | Selling points / feature matrix | 3-6 core functions | 1536×1024 / 3:2 |
| 4 | Ingredients / technology | Materials, craftsmanship, technical differences | 1536×1024 / 3:2 |
| 5 | Data / comparison | User-supplied data, comparisons, results | 1536×1024 / 3:2 |
| 6 | How to use | Steps, scenarios, precautions | 1536×1024 / 3:2 |
| 7 | Variants / product line | Colors, sizes, series display | 1536×1024 / 3:2 |
| 8 | Brand endorsement | Credentials, commitments, brand trust | 2388×1024 / 21:9 |

Generation notes:

- Each module covers exactly one thing and does not repeat the listing's secondary images.
- Embedded text: headlines ≥40pt, body copy ≥30pt (see `image/ecommerce/ecommerce_image_type_rules__types_core`).
- Keep key content out of the outer 5% margin.
- Maintain continuity of brand color, typography, icons, and narrative across modules.

### A+ Content Strategy: Three-Layer Selling Points

A+ module content is organized around three layers of selling points, with each module carrying only one layer:

1. **Layer 1 | Direct perception**: what the user can see or feel within 3 seconds (appearance, texture, specifications)
2. **Layer 2 | Reasons to buy**: 3 core functional selling points, each paired with one piece of visual evidence
3. **Layer 3 | Differentiation**: the key differences from similar products (comparisons/certifications/data) that drive the purchase decision

Layout still follows the A+ module specs above (size / font size / safe area / one thing per module).
