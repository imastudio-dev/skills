---
title: "Video Lighting and Portrait Image-Quality Constraints"
summary: "Prompt wording for clean faces, real materials and explicit lighting in product videos, plus a layer reserved for phone-shot UGC."
---

# Video Lighting and Portrait Image-Quality Constraints

RETRIEVAL KEY: `VIDEO_LIGHT_PORTRAIT_QUALITY`

Distilled from the lighting and texture rules of the "UGC Sales Video Script Director" skill, for any product-video prompt that needs to describe people, backgrounds and lighting (real-person UGC sales videos, narrative product commercials, and so on).

## Scope and Precedence

- **General layer (Sections 1–3)**: applies whenever a real person is on camera, a background is present, or lighting is described.
- **UGC live-action layer (Section 4)**: adopt only when the goal is a video that looks like a real person filming on a phone; videos whose visual style is already fixed, such as narrative commercials, do not use this layer.
- Precedence on conflict: explicit user requirements > the light, color and lens values of the chosen visual style > this document. This document only supplements wording; it does not change style, story, dialogue, product truth, duration, aspect ratio, or any already-confirmed parameter.

## 1. Faces Must Be Clean (write this into every prompt that has a person on camera)

The person is the source of trust for the whole video. The moment blotches, color patches, freckles or spots appear on the face, viewers immediately read it as fake, and the person starts to look like a different individual from shot to shot.

- Every prompt carries one positive description plus one negative constraint, kept verbatim in English: `clean, even, healthy skin tone, smooth natural face` plus `no blotches, no patches, no freckles, no spots, no discoloration, no uneven skin tone on the face`.
- Never write visible pores, skin texture, freckles or similar terms in the name of "realism", and never ask for pores, fine lines or freckles. Realism comes from lighting, setting and action, not from skin imperfections.
- Do not put any facial blemishes (freckles, moles, acne marks) into the character description; keep features and skin tone simple and consistent, which makes it easier to recognize the same person across multiple shots and multiple videos.
- When the workflow first generates a character reference image, check the face for cleanliness first; if there are blotches or freckles, have the user regenerate that image — never produce a video from an image with an unclean face.
- When the prompt hits a character limit, compress the repeated quality and style words first; these two sentences are not cut.

## 2. Real-World Backgrounds and Materials

Describe the real visual feel of the background: a specific, ordinary real-world space with specific objects, signs of use and mild clutter.

- Every object has a real material and a real response: wood grain and fine scratches, ceramic, glass, brushed metal, fabric texture, water droplets…
- Object placement obeys gravity, support and proportion; product size falls within the size range given in the product truth, and proportions against the hand, cup or tabletop are correct.
- Do not generate objects that do not exist in reality, and do not generate structures that defy common sense (floating objects, clipping, broken supports, parts appearing out of nowhere). The exception is a single deliberately designed spectacle of the chosen style — but establish the normal state first, then show the change.

## 3. Lighting Must Be Stated

Every prompt states the lighting:

- Source and direction of ambient light (window light, overhead indoor lamp); color temperature (warm-leaning or neutral); hard versus soft shadows. When a visual style has been chosen, take light color and mood from that style, but still state source and direction clearly.
- Product sheen must match the real material: brushed metal shows a streaked highlight running along the grain, glossy plastic shows controlled highlights, glass shows rim highlights and refraction, fabric and paper show diffuse reflection.
- Do not manufacture a "premium feel" by brightening everything or adding gloss.

## 4. UGC Live-Action Layer (real-person phone-shot videos only)

Visual quality, physical performance and camera work must all look like a real person filming on a phone — no AI feel, and no elderly feel.

- Do: real phone or camera texture; slight, natural handheld shake; subtle exposure variation; skin clean, even, healthy and natural, not over-smoothed, but never deliberately emphasizing pores, freckles, fine lines or other skin blemishes (the more you emphasize them, the more likely the video model generates blotches); natural action with small pauses; relaxed expression and body language; slightly imperfect framing; both the person and the setting look young, bright and alive.
- Don't: blotches, color patches, freckles, spots, dullness or uneven skin tone on the face; studio-perfect lighting, or dramatic light beams and studio spotlights; overall over-brightness, an HDR look, excessive soft focus or excessive bokeh; plastic skin; stiff or gliding camera movement; overly symmetrical advertising composition; stiff expression, broadcast-announcer delivery; dull, tired, dated color and mood.
- Do not simulate "realism" with fake noise or low resolution. Realism comes from scene physics, material response, lens logic and the small imperfections of the everyday world.

## Corresponding QC Items

- Is the person's face consistently clean and even, with no blotches, color patches, freckles or spots? Is it still the same person across shots?
- Is the background a real, everyday space — do object materials respond realistically, and are placement and proportion reasonable?
- Is the lighting stated: source, direction, hard or soft, color temperature, product sheen?
