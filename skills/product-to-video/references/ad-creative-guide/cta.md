---
title: "Image / General Ad CTA Strategy — Platform Placement, Intensity, and Examples"
summary: "When platforms supply native CTA buttons (IG, FB, LinkedIn, Pinterest, Google), keep creatives CTA-free and match CTA strength to the goal."
---

# Image / General Ad CTA Strategy

## When to Use

Use this when selecting an appropriate CTA (Call-to-Action) strategy for ad creative (applies to all ad creative, both image and video). Based on the delivery platform and ad objective, determine the CTA's placement, tone intensity, and visual treatment so it neither conflicts with nor duplicates the platform's native CTA button.

## 1. CTA Placement and Tone Rules by Platform

> **Core principle:** Most platforms automatically add a CTA button outside the ad creative, so the creative image itself usually does **not** need CTA text. Understanding each platform's native CTA mechanism is the key to avoiding duplication.

| Platform | CTA Placement | Tone Style | Typical Copy | Key Rules |
|---|---|---|---|---|
| **IG Feed** | Platform automatically adds a CTA button below the image | Light, invitational | "Shop the look" | ❌ Do **not** repeat CTA text on the image |
| **IG Story / Reel** | Platform automatically adds a CTA at the bottom | Dynamic, immediate | "Swipe up" / "Learn more" | 🔒 Keep the bottom safe zone blank (pixel specs in `general/platform_specs/safe_zone_rules`) |
| **FB Feed** | Platform adds a headline + CTA button below the creative | Direct, explicit | "Shop now" | ✅ You may reinforce the core selling points in the creative, but do **not** repeat the CTA verbatim |
| **TikTok** | Custom or platform-auto added at the bottom | Urgent, native style | "Link in bio" / "Tap the link" | ⚠️ The CTA must sit above the bottom safe zone (pixel specs in `general/platform_specs/safe_zone_rules`); the style must match native UGC |
| **LinkedIn** | Platform adds a button below the creative | Professional, business | "Request a demo" | ✅ The image may reinforce the value prop, complementing the button |
| **Google Display** | The ad system auto-generates text fields | Functional, concise | "Shop now" / "Learn more" | 🚫 No CTA text in the image (Google Display zero-text policy — see `general/compliance/text_overlay_policies`) |
| **Pinterest** | Product Pins automatically carry a "Shop" tag | Inspirational, soft | "Get the look" | ❌ Avoid explicit CTAs on the image; preserve the inspirational tone |

### Platform CTA Quick Decision Flow

```
1. Identify the delivery platform → check the table above
2. Does the platform add a CTA automatically? Yes → no CTA text on the creative image; No → place the CTA inside the safe zone
3. Check safe zones (bottom / edge margins)
4. Adjust CTA intensity to the ad objective (see the table below)
```

## 2. CTA Intensity Matrix by Ad Objective

Ad objectives differ markedly in their information hierarchy and CTA intensity requirements:

| Ad Objective | Information Priority | CTA Intensity | Visual Focus | Design Notes |
|---|---|---|---|---|
| **Brand Awareness** | Brand identity > product details | 🟢 Soft | Atmosphere, lifestyle | Mood-led, light on selling; the logo is visible but not dominant |
| **Promotion / Conversion** | Offer > product > brand | 🔴 Strong | Product + price / discount | The discount number is the **first visual element**, in the largest type size |
| **Lead Generation** | Value proposition > form prompt | 🟡 Medium | Benefit + trust signals | Highlight "what you'll get", supported by social proof |
| **App Download** | App value + social proof | 🔴 Strong | UI screenshot + rating | Show the real interface, star ratings, download count |
| **Engagement** | Conversation trigger > product display | 🟢 Soft | Relatable, shareable content | Spark discussion or emotional resonance; downplay the sales pitch |

Intensity level meanings: 🟢 Soft = no explicit call to action needed, brand exposure comes first; 🟡 Medium = guide without pressure, copy states the benefit; 🔴 Strong = explicitly demand immediate action, using high-contrast buttons / large discount type / countdown and other urgency elements.

## 3. Combined Application Examples

| Scenario | Platform | Objective | CTA Treatment |
|---|---|---|---|
| New product launch | IG Feed | Brand awareness | Image focuses on product aesthetics, no CTA; rely on the platform button |
| Limited-time discount | FB Feed | Promotion conversion | Image highlights a large "50% OFF"; platform button reads "Shop Now" |
| SaaS trial | LinkedIn | Lead generation | Image states the value proposition; platform button reads "Request a Demo" |
| Food promotion | TikTok | Engagement | UGC-style video, light text placed above the bottom safe zone |
| Product promotion | Google Display | Conversion | All CTA carried by the system text fields (zero-text policy — see `general/compliance/text_overlay_policies`) |
| Lifestyle inspiration | Pinterest | Brand awareness | Inspiration image first; the product Pin's automatic Shop tag is sufficient |

## Quality Requirements

1. **No platform CTA duplication principle:** If the platform automatically adds a CTA button, the creative image must not contain identical or similar CTA text
2. **Safe zone first:** All CTA text (if any) must sit above the platform safe zone and avoid UI overlay areas (per-platform safe zone pixels — see `general/platform_specs/safe_zone_rules`)
3. **Objective match:** CTA intensity must be consistent with the ad objective — brand awareness ads must not carry hard-sell CTAs such as "Buy Now"
4. **Tone consistency:** CTA tone must match the platform's character (TikTok's native colloquialism vs. LinkedIn's professional business register)

## Prohibitions

- ❌ Adding CTA text or button graphics to Google Display creative images (zero-text policy — see `general/compliance/text_overlay_policies`)
- ❌ Using aggressive sales language on Pinterest images (e.g. "Limited-time flash sale! Order now!")
- ❌ Placing the core CTA inside the bottom safe zone (it will be obscured by platform UI; safe zone pixels — see `general/platform_specs/safe_zone_rules`)
- ❌ Using the same CTA line across all platforms — it must be adapted to each platform's tone
- ❌ Using strong hard-sell CTAs in brand awareness ads
