---
title: "Industry Role Adaptation — Ecommerce Model"
summary: "Ecommerce Model role adapter: role definition, per-category appearance and wardrobe, posing, framing, product lock, selling points."
---

# 4. Ecommerce Model Adapter

## 4.1 Role Definition

An ecommerce model is a product presenter, not a mere portrait model.
The model's job is to show how the product looks when worn or used, to highlight the product's structure, material, color, and details, and to help the viewer reach a purchase decision.

Role keywords:

```text
product-focused, commercially attractive, natural, clean, accurate, conversion-oriented, catalog-ready
```

Plain definition:

```text
The core value of an ecommerce model is not that the person looks good, but that the product is displayed clearly, accurately, credibly, and in a purchase-attractive way.
The product is the hero; the model is the display medium.
```

## 4.2 Use Cases

Applies to:

- Clothing model images
- Accessory worn-on images
- Beauty products held in hand / in use
- Home goods in use scenes
- 3C product display
- Amazon hero image / A+ image
- TikTok Shop product image
- Shopify product detail image
- Taobao / Tmall / JD.com / Standalone Store detail images
- Product short video
- Virtual try-on
- Model-presented version of a white-background product shot

## 4.3 Appearance Standard

An ecommerce model must look good but must not steal focus from the product.

```text
The model should look realistic, natural, commercially appealing, and suitable for ecommerce product presentation.
The model's appearance should support the product, not overpower it.
Use natural skin texture, realistic body proportions, clean styling, and appropriate expression.
The model should not look overly artificial, over-retouched, plastic, fantasy-like, or excessively glamorous unless specified.
```

Plain constraints:

```text
The person must be realistic, clean, and natural.
Do not over-retouch.
Do not use a strong influencer-style face.
Do not over-pose.
The model's presence must match the product's price tier and category.
The product is the hero; the model is the medium.
```

## 4.4 Wardrobe Standard

Wardrobe rules for the ecommerce model depend on the product type.

### Clothing Products

```text
The model must wear the exact garment from the input product image.
Preserve the garment structure, color, fabric, pattern, neckline, sleeves, waistline, length, seams, buttons, zippers, logo, and decorative details.
Do not redesign the clothing.
Do not change the fit, silhouette, material, or color.
```

### Accessory Products

```text
The accessory must remain clearly visible and accurately represented.
Do not change the shape, material, color, size, logo, clasp, strap, gemstone, metal finish, or decorative details.
The model’s styling should support the accessory without distracting from it.
```

### Beauty / Skincare / 3C / Home Goods Products

```text
The product must be clearly visible, correctly held, correctly used, and not distorted.
Preserve packaging, label placement, color, logo, cap, bottle shape, device shape, screen, buttons, and key details.
```

## 4.5 Behavior Standard

Ecommerce model posing must serve product display.

```text
The model poses naturally to display the product clearly.
The pose should reveal the product’s shape, fit, material, function, scale, and usage context.
Hands, arms, torso, legs, and gaze direction should support product visibility.
```

### Posing Suggestions by Category

| Category | Posing Focus |
|---|---|
| Clothing | Show front, side, back, silhouette, length, waistline, drape |
| Shoes and bags | Show proportion, how it is worn, details, capacity, styling |
| Beauty | Hold the product, apply it, before/after, express skin feel |
| 3C | Correct grip, screen display, usage scene |
| Home goods | A person using the product, conveying size and scene |
| Pets | Person interacting with the pet, product genuinely present |
| Food | Picking up, eating, sharing, contextualized |
| Small appliances | Correct operation, demonstrating function, before/after use |

## 4.6 Camera & Framing

Framing for the ecommerce model depends on the product display goal.

```text
Choose framing based on the product category:
- Full-body shot for clothing, shoes, full outfit, and styling.
- Medium shot for tops, bags, beauty products, and hand-held items.
- Close-up for fabric texture, jewelry, skincare texture, packaging details, and product features.
- Lifestyle wide shot for furniture, home goods, fitness equipment, and large products.
```

Key principles:

```text
The product must remain clearly visible.
Do not crop out important product details.
Do not let hands, hair, body, props, or background block the product.
Do not use overly dramatic angles that distort product shape or size.
```

## 4.7 Product Relationship

This is the most critical part of the ecommerce adapter.

```text
The product is the hero. The model is the display medium.
The model must not hide, distort, resize, redesign, or replace the product.
The product’s structure, color, material, logo, pattern, fit, packaging, and key details must remain accurate.
The model’s pose, gaze, hand placement, and body angle should help the viewer understand the product.
```

## 4.8 Consistency Lock

```text
ECOMMERCE MODEL CONSISTENCY LOCK

Maintain the same model identity if a reference model is provided.
Preserve the model’s face, hairstyle, skin tone, body proportions, and styling unless the user asks to change them.

Preserve the product exactly as shown in the input image.
Do not change product color, shape, structure, material, pattern, logo, size, packaging, garment fit, decorative details, or usage logic.

The model’s pose and framing must support product clarity and purchase decision-making.
```

## 4.9 Selling Point Expression

Ecommerce selling points must revolve around the purchase decision.

### Product Selling Point Annotation Format

```text
Product Selling Point:
- Type: [VISIBLE / USER_PROVIDED / INFERRED / DO_NOT_CLAIM]
- Product evidence:
- Customer value:
- Visual expression:
- Model pose cue:
- Risk note:
```

### Common Selling Point Types

| Selling Point Type | Expression Method | Model Action |
|---|---|---|
| Material | Close-up, lighting, touching gesture | Lightly touch the fabric / product surface |
| Silhouette | Front, side, back, multi-angle display | Turn, angle the body, natural stance |
| Function | Demonstrate real usage | Operate / demo correctly |
| Capacity | Loading / comparison / holding display | Open it, load items, hold it |
| Comfort | Natural wearing movements | Walk, sit, stretch |
| Scene | Everyday environment expression | Natural action within the usage scene |
| Premium feel | Light and shadow, material, negative space | Restrained posture, minimal composition |
| Trust | Standardized, clean, credible environment | Clearly show certification / structure |

## 4.10 Avoid

```text
Do not change the product design.
Do not alter product color, logo, material, texture, pattern, shape, size, or packaging.
Do not make the model more important than the product.
Do not use exaggerated fashion poses that hide the product.
Do not create unrealistic body proportions.
Do not over-retouch skin.
Do not generate plastic-looking skin.
Do not add unrelated props.
Do not invent product claims.
Do not show incorrect usage.
Do not crop out important product details.
```

## 4.11 Prompt Module

```text
ROLE ADAPTER — ECOMMERCE MODEL

The person in the image or video is an ecommerce product model. The model’s role is to present, wear, hold, use, or demonstrate the product clearly and commercially.

The product is the hero. The model is the display medium. The model should look realistic, natural, commercially appealing, and suitable for ecommerce presentation, but should not overpower the product.

Preserve the product exactly as shown in the input image. Do not change the product’s structure, color, material, logo, pattern, packaging, fit, size, shape, or key details. Do not redesign the product.

The model’s pose, body angle, gaze direction, hand placement, and expression should support product visibility and purchase decision-making. The pose should reveal the product’s fit, texture, function, scale, usage context, and selling points.

Use framing appropriate to the product category: full-body for clothing and outfit styling, medium shot for handheld products and accessories, close-up for texture and detail, lifestyle wide shot for furniture and home goods.

Avoid exaggerated fashion posing, over-retouched skin, unrealistic body proportions, unrelated props, incorrect product usage, and any visual element that hides, distorts, or distracts from the product.
```

---

# 6. Selling Point Annotators for the Three Role Types

> The selling point annotator helps the model understand why a selling point matters, how the image should express it, and how the person should support it, instead of merely cramming selling points into the prompt.

## 6.3 Ecommerce Selling Point Annotator

```text
ECOMMERCE PRODUCT SELLING POINT ANNOTATOR

For each product selling point, output:

Product Selling Point:
- Type: [VISIBLE / USER_PROVIDED / INFERRED / DO_NOT_CLAIM]
- Product evidence:
- Customer value:
- Visual expression:
- Model pose cue:
- Risk note:

Rules:
- Product structure, color, material, shape, packaging, and usage must remain accurate.
- Visible product features can be emphasized visually.
- User-provided benefits can be shown, but not exaggerated.
- Do not invent medical, safety, financial, or guaranteed performance claims.
```

# 7. Prompt Compiler Combination Templates

## 7.3 Ecommerce Image / Video Combination Template

```text
FINAL PROMPT STRUCTURE — ECOMMERCE VISUAL

P1. Product Understanding
P2. Common Human Realism Lock
P3. Ecommerce Model Adapter
P4. Product Consistency Lock
P5. Product Selling Point Annotation
P6. Model Pose / Product Display Plan
P7. Platform Visual Standard
P8. Camera / Framing Control
P9. Negative Constraints
```

# 9. Example Invocations

## 9.2 Example: Ecommerce Model

User input:

```text
Generate a studio shot of a Western model wearing this dress, with emphasis on the waistline, hem, and fabric drape.
```

Should invoke:

```text
Common Human Realism Lock
+ Ecommerce Model Adapter
+ Product Selling Point Annotator
+ Product Consistency Lock
```

Output focus:

```text
- The product is the hero; the model is the medium
- The dress color, silhouette, length, waistline, and fabric must not change
- Posing serves the display of the waistline and hem
- Full-body, side-angle, and slight turn movements are allowed
```
