---
title: "E-commerce Image Type Rules — General Rules and Core Image Types"
summary: "No watermarks, garbled text, or platform UI; keep key content inside the outer 5% margin; one purpose per image"
---

# E-commerce Image Type Rules (General Rules and Core Image Types)

This file is used in the final generation stage: constructing prompts, confirming aspect ratio, adding visual detail, and avoiding errors. In the earlier stage, the Skill only needs to know the scene summary and does not need to read this file in full.

## General Hard Rules

- Product appearance, color, material, structure, Logo, and packaging must be consistent with the user's assets or the confirmed hero image.
- Images containing text must be legible on mobile: titles are recommended to be >=40pt, captions/labels >=30pt.
- Each image expresses only one primary purpose; do not merge a hero image, a poster, an infographic, and a product detail page into one image.
- Keep key content out of the outer 5% safe margin of the frame.
- Watermarks, garbled text, placeholder text, platform UI, technical parameter metadata, and unrelated Logos are prohibited.

## Hero Image / Product First Image

Required:

- Clean background; the Amazon hero image must use a pure white background, RGB(255,255,255).
- The product occupies the core position of the frame; in the Amazon hero image the product fills >=85% of the frame, and a general hero image is recommended at 75%-85%.
- Show only real product photos or a real product rendering based on the user's product image.
- Shortest side >=1000px; 2000×2000px is recommended to support zoom.
- The product is fully visible, with no key structure cropped off.
- Even lighting, accurate color, no messy shadows.
- Product silhouette, proportions, material, packaging, and Logo match the reference image.

Prohibited:

- Text, prices, promotional copy, labels, badges, selling-point bubbles.
- Watermarks, borders, decorative graphics, color blocks, sticker-like elements.
- Accessories, gifts, or unrelated props not included in the packaging.
- Hands, people, or complex scene backgrounds; apparel is handled separately according to platform rules.
- Multiple unrelated products mixed into a single hero image.

Generation notes:

- Prefer a front view or 45-degree angle with a centered composition.
- Use soft studio lighting; a very slight natural contact shadow is allowed.
- If the user uploads a product photo that is not a hero image, you may generate a hero image based on the original, but this must not be forced; only do it when the user needs a hero image or a baseline for the image set.

## Selling Point Image / Infographic

Required:

- One image covers only one core theme.
- Keep the number of selling points at 3-5; never more than 6.
- The product remains the main subject, recommended to occupy 50%-70% of the frame.
- Title, icons, callout lines, and caption text have a clear hierarchy.
- Callout lines must point to features that are actually visible.
- For general truthfulness and "no fabrication" rules, see `product_integrity_rules`.

Prohibited:

- Long explanatory paragraphs, stacked small text, complex tables.
- Using advertising-poster promotional slogans as the main body of an infographic.
- Text covering key product structure.

Generation notes:

- Suited to feature lists, material descriptions, structural callouts, parameter descriptions, and benefit summaries.
- Background recommended to be light-colored, low-distraction, a clean grid or a subtle gradient.
- Keep icon style consistent; use lines and arrows sparingly.
- If text generation is unstable, generate a clean layout first and add the text afterwards in post-production or on the canvas.

## Lifestyle Scene Image

Required:

- The scene matches the product's real use.
- The product appears naturally in an explainable position, such as a countertop, in hand, on a desk, in a bathroom, kitchen, or office.
- The product is readable and not swallowed by the environment; recommended to occupy 30%-60% of the frame.
- Light direction, shadows, perspective, and reflections are consistent with the scene.
- The scene serves a selling point or target audience; do not make an unrelated mood image.

Prohibited:

- Floating products, distorted proportions, unnatural contact relationships.
- Overly cinematic, too dark, or too blurred, making the product hard to see.
- Scenes that conflict with the product's use.
- Before/after scenes that imply false efficacy.

Generation notes:

- Beauty and skincare: bathroom countertop, vanity table, clean natural light, textured close-up.
- Food and beverage: kitchen, dining table, eating scene, warm natural light.
- 3C and digital: desk, office, gaming, commute, a tech feel while keeping the product clear.
- Home furnishings: real domestic spaces, natural size relationships, a warm lived-in feel.
- Tools and home appliances: workbench, kitchen, garage, with the usage process clearly shown.

## Detail Image

Required:

- Focus on only one detail: material, texture, port, button, stitching, bottle mouth, brush head, clasp, packaging seal, etc.
- The detail must genuinely exist on the product or in the user's description.
- The close-up is sharp, edges are clean, and lighting emphasizes the texture.
- A magnified inset or short callouts may be used, but the text must be accurate and legible.

Prohibited:

- Exaggerating the real material, such as making ordinary plastic look like metal or glass.
- Inventing ports, craftsmanship, or structures the user did not provide.
- Cramming multiple details into one image so that nothing is clear.

## Multi-angle Image

Required:

- Every angle shows the same product, with consistent color, material, proportions, Logo, and packaging.
- Each angle must add information; do not generate random variations.
- Background, lighting, product size, and layout must be consistent.
- Invisible back, bottom, ports, and labels must not be invented out of thin air.

Recommended combinations:

- Three views: front + 45 degrees + side.
- Five views: front + left and right 45 degrees + side + back.
- Full angles: front, left and right 45 degrees, left and right sides, back, top view, top 45 degrees.
