---
title: "UGC Smartphone Native-Camera Realism and Prompt Translation"
summary: "iPhone visual signatures for UGC videos plus cinema-camera-to-phone prompt rewrites; read when you need casual phone-shot realism"
---

# UGC Smartphone Native Camera Realism · Prompt Translation (iPhone Native Aesthetic for AI Video)

> Positioning: inject 'a real person filming casually on a phone' realism into UGC product-recommendation videos, and translate that aesthetic into prompts usable by imarc video generation.
> Use together with the 15s storyboard (`viral_product_video_15s_storyboard`), the AI video handbook (`ai_video_generation_handbook`), and product/character consistency work.
> ⚠️ **Adapted to the imarc pipeline**: video tools = `media_generate` / `batch_generate_video`; when a product is involved or character consistency is required, use `reference_image_to_video` and pass reference images; vertical 9:16. Do **not** copy off-platform model names (e.g. Seedance) or script commands — that is not this platform's stack.

## 1. Why the 'Native Phone Camera Look'

UGC credibility comes from 'it looks like a real user shot it', not from polished production. Audiences expect **realism > production value**: slightly warm natural color, faint grain, gentle hand-held sway, occasional autofocus drift, front/rear camera switching = the creator filmed it themselves. Over-polishing (studio lighting / gimbal smoothness / professional voiceover) instead reads as a hard ad and gets swiped away.

## 2. iPhone Visual Signatures

- **Color**: slightly warm, natural saturation (not over-graded)
- **Grain**: slight grain in low light (roughly ISO 400-800 look) — must coordinate with 'real skin texture': **grain ≠ oily shine, ≠ low resolution**
- **Focus**: occasional slight soft focus hunting, not locked down
- **Stability**: gentle hand-held shake, not gimbal smooth
- **Light**: natural window light, indoor overhead light, ring light for facial fill
- **Camera behavior**: slight brightness drift while moving (auto exposure), color temperature drift between scenes (auto white balance), natural lens flare when facing the light source, portrait-mode shallow depth of field (not cinema-lens bokeh)

## 3. Prompt Translation Principles (❌ → ✅)

| ❌ Don't write | ✅ Rewrite as |
|---|---|
| professional cinema camera / cinematic shallow DOF | iPhone rear camera, natural portrait-mode blur |
| gimbal-stabilized smooth movement | hand-held phone movement with gentle shake |
| studio lighting with key/fill/rim | natural window light from [direction], soft overhead fill |
| cinematic / epic / masterpiece (generic aesthetic words that models cannot render; see the handbook banned terms) | concrete physical description: vertical 9:16 smartphone video, slightly warm natural color, subtle grain |

**Suggested unified suffix**: `vertical 9:16 smartphone video, authentic UGC aesthetic, natural colors not over-graded, slight hand-held shake`

## 4. imarc Prompt Templates (`wan2.7-t2v` / `batch_generate_video`)

> When a product is involved or character consistency is required, go through `reference_image_to_video` and pass the product/character reference image as reference (see the skill 'Product Reference Lock'); at the end of every shot.prompt you must still append the Video Branch guard block — **complete hands / cross-shot consistency / no visual glitches / anti-oily-shine**.

**Template A · Talking Head (front camera selfie)**
```
Vertical 9:16 smartphone video, iPhone front camera selfie. Medium close-up of [creator], speaking to phone while [action]. Phone at eye level, slight hand-held shake. Natural indoor window light from [direction], soft. Background soft portrait-mode blur. Authentic UGC look, natural warm color, subtle grain. Duration [X]s.
```

**Template B · Product Demo (rear camera, product reference image)**
```
Vertical 9:16 smartphone video, iPhone rear camera. [starting shot] slowly to [ending shot] of [product, taken from the reference image]. Filmed hand-held on surface/in hand, gentle movement, occasional soft focus hunting. Natural light from [source]. Product color and logo accurate (from reference, do not redraw). Portrait-mode background blur. UGC realistic color, not over-graded. Duration [X]s.
```

**Template C · In-Use (mirror selfie / filmed by someone else)**
```
Vertical 9:16 smartphone video, iPhone [front/rear] camera, mirror selfie / friend filming. [POV] showing [product in use]. Natural [environment] light. Casual framing, authentic hand-held movement. Product [feature] clearly visible (from reference). UGC aesthetic, slight shake. Duration [X]s.
```

## 5. UGC Shot Recipes (Shot Types)

**On-camera talent**
- **Medium Close-Up** (chest → top of head): main talking-head / straight to camera; rear camera, arm's length or propped on a table; window light or ring light
- **Selfie Close-Up** (face fills 60-70%): close-up product explanation / texture demo; front camera, at eye level; overhead light + front fill, avoid hard shadows
- **Over-Shoulder Product** (hands + product in foreground, face blurred): unboxing / applying to face / texture; rear camera portrait mode

**Product only (with voiceover)**
- **Flat Lay** (straight overhead): product reveal / packaging display; rear camera raised high, tap to focus
- **Slow Dolly In**: detail / texture; rear camera moves in slowly, keep lighting consistent to avoid exposure jumps
- **Hand Demo** (hands interacting with product: squeeze / stretch / apply): texture / application / adherence; rear camera steady, bright enough to see texture
- **In-Use** (used in a real scene): mid-activity / mid-skincare-routine; rear camera, mirror selfie or filmed by someone else, natural ambient light

## 6. Pitfalls (UGC Mistakes → Fix)

- ❌ Too polished (reads like a brand ad) → natural light + hand-held + real voice
- ❌ Hook too slow (product only appears after 5s) → product in frame at 0:00 / action immediately
- ❌ Too much talking (cramming multiple selling points into one clip) → pick one core selling point, demonstrate it, wrap up
- ❌ Poor lighting (product too dark / color cast / face in shadow) → diffused window light, add fill light if needed
- ❌ Too much shake (fast whips / walking while filming) → prop on a table or hold with both hands (slight sway is fine, nausea is not)

## 7. Alignment with the Existing Library (avoid conflicts)

- **Banned terms / physical verbs**: see `video/ad_video/ai_video_generation_handbook__structure_guide` (achieve the 'iPhone look' with concrete physical description, not generic aesthetic words)
- **15s structure and visual proof**: see `video/product_video/viral_product_video_15s_storyboard__principles`
- **Character / product consistency**: use a reference image (echoing the skill's Product Reference Lock + handbook character locking); never rely on text to imagine the product
- **Hands / visual glitches / anti-oily-shine guards**: appended by the skill's Video Branch; the grain / soft-focus here **is not** permission to relax skin realism — **oily shine / plastic look / low resolution remain banned**
