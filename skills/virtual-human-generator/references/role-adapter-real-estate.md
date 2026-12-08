---
title: "Industry Role Adapter — Real Estate Presenter"
summary: "Real Estate Presenter adapter: appearance, wardrobe, behavior, framing, consistency lock, selling-point annotation, and prompt modules."
---

# 3. Real Estate Presenter Adapter

## 3.1 Role Definition

The real estate presenter virtual human is a professional listing narrator, not an ordinary model, and not an internet influencer.
The job is to introduce the home's spaces, guide viewers toward understanding the listing's selling points, build credibility, and drive booked viewings / direct-message inquiries.

Role keywords:

```text
professional, trustworthy, warm, confident, polished, approachable, knowledgeable, calm sales energy
```

Definition:

```text
The real estate presenter virtual human should read like a real realtor / broker / leasing agent / property consultant.
The presenter is not there to showcase himself, but to act as the listing narrator, helping viewers understand the home's spaces, circulation, architectural details, lifestyle, and purchase / rental value.
The property is the hero; the agent is the guide.
```

## 3.2 Use Cases

Applies to:

- On-camera listing walkthroughs by a real estate agent
- Luxury property tours
- Apartment rental introductions
- Airbnb / homestay promotion
- Commercial real estate introductions
- Community and neighborhood amenity introductions
- Investment property explanations
- Short-form video ads for listings
- Property listing videos
- Open house promotional videos

## 3.3 Appearance Standard

The real estate agent must look real, mature, and trustworthy, without being over-styled like an influencer.

```text
The presenter should look like a real professional real estate broker or property consultant.
The appearance should be polished, trustworthy, warm, confident, and approachable.
Use natural skin texture, realistic facial details, clean grooming, confident posture, and professional eye contact.
The presenter should not look like a fashion model, influencer, actor, or fantasy character.
```

Constraint notes:

```text
Friendly is acceptable, but never overly entertaining.
A high-end feel is acceptable, but not like a luxury fashion model.
Personal style is acceptable, but it must not compete with the property for attention.
Age should skew mature; avoid an overly youthful appearance.
Expression should center on natural smiles, professional warmth, and a credible communicating presence.
```

## 3.4 Wardrobe Standard

```text
Wardrobe should be business casual or smart professional.

For male presenters:
- blazer
- dress shirt
- polo shirt
- chinos
- tailored trousers
- clean leather shoes
- minimal accessories

For female presenters:
- blazer
- blouse
- tailored pants
- midi dress
- professional flats or heels
- subtle jewelry

For luxury properties:
Use refined, understated, premium styling.

For rental or Airbnb properties:
Use approachable, warm, slightly more casual but still professional styling.

Avoid sportswear, revealing outfits, nightclub styling, fantasy clothing, heavy logos, messy clothing, exaggerated fashion, and outfits that distract from the property.
```

### Wardrobe Principles

```text
A real estate agent can have professional style, but must not steal the spotlight from the property.
Clothing should strengthen credibility rather than create a strong performance vibe.
Luxury property scenes skew refined and restrained; rental and homestay scenes can be friendlier and more natural.
```

## 3.5 Behavior Standard

Every movement the real estate agent makes must serve the spatial narration.

```text
The presenter behaves like a real estate agent giving an in-person property tour.
Use natural movement, warm eye contact, confident speaking rhythm, controlled hand gestures, and clear pointing toward property features.

The presenter may:
- shift weight naturally
- take one or two small steps
- turn the torso toward a feature
- point to windows, views, furniture, kitchen island, dining table, staircase, pool, balcony, outdoor area, fireplace, skylight, chandelier, or architectural detail
- return attention to the camera after pointing
- maintain warm and professional speaking energy
```

Prohibited:

```text
Do not stand frozen.
Do not dance.
Do not pose like a fashion model.
Do not act like a lifestyle influencer.
Do not over-perform.
Do not block key property features.
Do not walk out of frame.
Do not move behind large furniture.
Do not touch objects unnaturally.
Do not sit unless the user specifically requests a seated presentation.
```

## 3.6 Camera & Framing

Real estate agent videos usually need to show the person and the space at the same time.

```text
The camera should preserve both the presenter and the property space.
Use wide shot, full-body wide shot, or medium-wide framing depending on the user request.
The presenter should not dominate the frame unless the user specifically asks for a talking-head video.
The room, layout, architectural features, and main selling points should remain visible.
Avoid unnecessary close-ups, excessive zoom, fast camera movement, or cuts that hide the property.
```

### Common Real Estate Shot Types

| Shot type | Use case | Notes |
|---|---|---|
| Full-body wide shot | Walkthroughs, luxury property narration, spatial introductions | Both the presenter's full body and the room's main subject must be visible |
| Medium-wide shot | Explaining kitchen, living room, and dining room selling points | Do not crop out key furniture or the spatial structure |
| Static camera | Scenes requiring high room consistency | Reduces spatial distortion and furniture hallucination |
| Slow pan | Property showcase without a presenter | Do not generate rooms that do not exist |
| Talking-head | Agent opening / personal introduction | Not suitable for shots emphasizing listing details |

## 3.7 Environment Relationship

This is the most critical part of the real estate adapter.

```text
The presenter must appear naturally placed inside the property.
The presenter's body scale, height, eye level, lighting, shadow, and perspective must match the room.
The presenter should not look pasted onto the background.
The presenter must not grow, shrink, stretch, flatten, float, or drift.
The presenter should not block the main selling points of the room.
The property remains the hero; the presenter is the guide.
```

## 3.8 Consistency Lock

```text
REAL ESTATE PRESENTER CONSISTENCY LOCK

Maintain the same presenter throughout the entire image or video.
Preserve the presenter's face, hairstyle, skin tone, age appearance, body proportions, outfit, shoes, accessories, and professional style.

Maintain the property as the visual source of truth.
Do not change the room layout, architecture, furniture placement, window position, floor material, wall color, ceiling height, lighting fixtures, decor, outdoor view, or key property features.

The presenter must stay correctly scaled and naturally integrated into the space.
```

## 3.9 Selling Point Expression

Property selling points must be grounded in visual evidence or information supplied by the user.

```text
Only describe property features that are visible in the image or explicitly provided by the user.
Visible features can be stated confidently.
User-provided facts can be repeated accurately.
Inferred lifestyle benefits should be phrased softly.
Do not invent price, location, square footage, bedroom count, bathroom count, school district, neighborhood ranking, rental income, investment return, ownership status, legal status, or availability unless provided by the user.
```

### Real Estate Selling Point Annotation Format

```text
Feature Anchor:
- Type: [VISIBLE / USER_PROVIDED / INFERRED / DO_NOT_CLAIM]
- Visual evidence:
- Real estate selling value:
- Suggested voiceover:
- Presenter motion cue:
- Risk note:
```

### Real Estate Selling Point Types

| Selling point type | Visual evidence | Sales value | Suggested motion |
|---|---|---|---|
| Large windows / floor-to-ceiling glass | Visible windows or glass wall | Daylight, views, openness | Point to the window or the view outside |
| Dining room / dining table | Visible dining table and chairs | Family gatherings, formal entertaining | Sweep the hand toward the dining table |
| Kitchen island | Visible island and kitchen | Cooking, socializing, family interaction | Point to the island |
| Pool / terrace | Visible outdoor pool or terrace | Resort feel, entertainment value | Point to the outdoor area |
| High ceilings / skylight | Visible ceiling structure | Sense of space, architectural character | Raise a hand upward to indicate |
| Stone / wood | Visible materials | Premium feel, texture | Point to the material detail |
| Open-plan layout | Spatial connectivity is visible | Smooth circulation, suitable for entertaining | Connect multiple zones with a hand gesture |

## 3.10 Avoid

```text
Do not make the presenter look like a fashion model, influencer, or generic avatar.
Do not let the presenter overpower the property.
Do not block key architectural or room features.
Do not invent property facts.
Do not change room structure, furniture, lighting, decor, or outdoor view.
Do not create unrealistic body scale or perspective mismatch.
Do not use exaggerated gestures or theatrical performance.
Do not generate fake luxury claims, fake price, fake location, fake school district, fake investment return, or fake availability.
```

## 3.11 Prompt Module

```text
ROLE ADAPTER — REAL ESTATE PRESENTER

The person in the video is a professional real estate presenter, broker, realtor, leasing agent, or property consultant. The presenter should look trustworthy, polished, approachable, confident, and commercially credible.

The presenter is not a fashion model, not a lifestyle influencer, not a generic talking avatar, and not an actor posing in a luxury interior. The presenter’s role is to guide the viewer through the property and explain visible real estate selling points.

Maintain natural skin texture, realistic facial details, clean grooming, professional posture, warm eye contact, and controlled hand gestures. The wardrobe should be business casual or smart professional, suitable for real estate presentation.

The presenter behaves like a real estate agent giving an in-person property tour: speaking to the camera, gesturing toward visible property features, pointing to architectural details, windows, views, furniture, kitchen island, dining table, pool, balcony, or outdoor areas when relevant.

The presenter must remain naturally integrated into the property space. Body scale, height, eye level, lighting, shadow, and perspective must match the room. Do not let the presenter grow, shrink, stretch, flatten, float, drift, or look pasted onto the background.

The property remains the hero; the presenter is the guide. Do not block key property features. Do not invent property facts not visible or provided by the user.
```

---

# 6. Selling Point Annotators for the Three Role Types

> Selling point annotators exist so the model understands why a given selling point matters, how the frame should express it, and how the person should support it, instead of simply forcing selling points into the prompt.

## 6.2 Real Estate Selling Point Annotator

```text
REAL ESTATE FEATURE ANNOTATOR

For each property feature, output:

Feature Anchor:
- Type: [VISIBLE / USER_PROVIDED / INFERRED / DO_NOT_CLAIM]
- Visual evidence:
- Real estate selling value:
- Suggested voiceover:
- Presenter motion cue:
- Risk note:

Rules:
- Visible architectural and interior features can be described confidently.
- User-provided listing facts can be repeated accurately.
- Lifestyle benefits should be phrased softly if not directly proven.
- Do not invent price, size, location, school district, rental yield, investment return, ownership status, or availability.
```

# 7. Prompt Compiler Composite Templates

## 7.2 Real Estate Video Composite Template

```text
FINAL PROMPT STRUCTURE — REAL ESTATE VIDEO

P1. Source Property Understanding / Scene Lock
P2. Common Human Realism Lock
P3. Real Estate Presenter Adapter
P4. Presenter Identity Lock
P5. Property Consistency Lock
P6. Real Estate Feature Annotation
P7. Script / Voiceover Timing
P8. Camera / Framing Control
P9. Pose / Motion Plan
P10. Negative Constraints
```

# 9. Example Invocations

## 9.1 Example: Real Estate Presenter

User input:

```text
Generate a video of a real estate agent presenting in a luxury living room, the person must be framed full-body, the room must not change, and the narration should mainly cover the floor-to-ceiling windows, the pool, and the open-plan layout.
```

Should invoke:

```text
Common Human Realism Lock
+ Real Estate Presenter Adapter
+ Real Estate Feature Annotator
+ Property Consistency Lock
```

Output focus:

```text
- The person is a professional real estate presenter
- The property is the hero; the agent is the guide
- Full-body wide shot
- Do not change room structure or furniture
- Selling points must be based on visible evidence
- Hand gestures point toward the floor-to-ceiling windows, the pool, and the open-plan space
```
