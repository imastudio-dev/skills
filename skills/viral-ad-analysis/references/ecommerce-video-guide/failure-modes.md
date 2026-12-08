---
title: "Common Video Ad Failure Modes — Core Rules and Self-Audit Checklist"
summary: "Never resize one asset across platforms — compose each platform's layout independently."
---

# Common Failure Modes for Video Ads (Core Rules and Self-Audit Checklist)

## Core Rule
Prevent failures before generation by enforcing hook clarity, pacing, product continuity, safe-zone layout, and final CTA visibility.

## Scope and Use Cases

Quality assurance (QA) and self-review during the ad creative design process (general to ad creative; applies to both images and video). Go through it item by item after the creative is finished and before delivery, to avoid the most common design mistakes in the industry. It also applies to post-mortems, where it helps attribute the causes of a failure.

## 1. The Ten Most Common Failure Modes

| # | Failure Mode | Why It Happens | How to Avoid It |
|---|---|---|---|
| 1 | **The same asset is used on every platform** | The "just change the dimensions" mindset | Every platform version must be composed independently — different safe zones, tone, and text density |
| 2 | **Text appears on Google Display images** | Forgot the zero-text overlay policy | Remove only the added overlay layers (for the Google Display zero-text policy see `general/compliance/text_overlay_policies`) |
| 3 | **Product packaging text gets erased** | The model reads "no text" as removing **all** text | Preserve the packaging's native text (see `general/compliance/text_overlay_policies` and `prompt_banned_words__positive_protection`) |
| 4 | **Core content falls into the bottom 35% of Reels/Shorts** | Designed at Feed ratio, then deployed straight to Story format | Mark the safe zones before designing; core elements **must** sit inside the safe zone |
| 5 | **The TikTok ad looks like a TV commercial** | Over-produced, studio-shot | Deliberately dial down production polish; adopt UGC aesthetics — handheld feel, natural light |
| 6 | **The Pinterest ad looks like a Facebook ad** | Hard-sell language, aggressive CTA | Shift to an inspirational tone, with minimal text overlay |
| 7 | **The frame has no clear focal point** | Too many elements competing for attention | **One hero element** leads; everything else serves it |
| 8 | **Brand guidelines are ignored** | Generated with default styling without checking the Brand Kit | Check the Brand Kit **first** before designing; brand colors and fonts are hard constraints |
| 9 | **Wrong industry visual language** | Generic templates, no thought given to industry characteristics | Consult the industry visual rules and pick the rule set before designing |
| 10 | **The discount number is too small** | Discount information treated as a secondary element | In promotional ads the discount number is the **first visual element** and should carry the largest type size |

## 2. Failure-Mode Self-Audit Checklist

After design is complete, check every item below:

### Platform Fit Checks

- [ ] Is each target platform version composed independently? (Not simply cropped)
- [ ] Are the safe zones marked? Are all core elements inside them?
- [ ] Does text density comply with the target platform's limits?
- [ ] Does the visual tone match the target platform? (TikTok = UGC, LinkedIn = professional, Pinterest = inspirational)

### Content Quality Checks

- [ ] Does the frame have one and only one clear focal point?
- [ ] Is the discount/promotional information the largest type element? (Promotional ads only)
- [ ] Are Google Display images free of any text overlay?
- [ ] Is the product packaging's native text fully preserved?

### Brand Consistency Checks

- [ ] Have the Brand Kit brand colors been applied?
- [ ] Have the specified fonts been used?
- [ ] Have the industry visual rules been consulted and followed?

## 3. Failure Mode and Fix Quick Reference

Locate the problem fast and find the fix:

| Observed Symptom | Most Likely Failure Mode | Immediate Fix |
|---|---|---|
| Every size looks the same | #1 Same asset across platforms | Compose each platform independently |
| GDN review rejected | #2 Text overlay on the image | Remove all added text layers |
| The product looks fake | #3 Packaging text erased | Regenerate with a positive protection instruction |
| Story ad message is incomplete | #4 Core content outside the safe zone | Move core elements inside the safe zone |
| Nobody watches the TikTok ad | #5 Over-produced | Reduce production polish, UGC style |
| Pinterest ads underperform | #6 Too salesy | Switch to an inspirational tone |
| Users don't know where to look | #7 No focal point | Commit to one hero element |
| Low brand recognition | #8 Brand Kit ignored | Go back and apply brand colors/fonts |
| The visual style feels off | #9 Wrong industry language | Consult the industry rules and redesign |
| Low conversion on promotional ads | #10 Discount type too small | Enlarge the discount number to be the first visual element |

## Quality Requirements

1. **Independent composition principle:** Assets for each target platform must be composed independently; simple cropping is not allowed.
2. **Safe zones up front:** Safe zones must be marked **before** design starts, not checked after design is complete.
3. **Positive instructions as standard:** Any product-related image-generation prompt must include a packaging-text protection instruction (see `general/compliance/text_overlay_policies` and `prompt_banned_words__positive_protection`).
4. **Single focal point principle:** Every ad asset must have one and only one primary focal point.
5. **Brand Kit first:** Reviewing the Brand Kit must be the first step of the design process.

## Prohibitions

- ❌ Using "resize" in place of "recompose" — this is the root cause of failures #1 and #4
- ❌ Starting design without first checking the Brand Kit
- ❌ Adding text overlays to Google Display assets (for the Google Display zero-text policy see `general/compliance/text_overlay_policies`)
- ❌ Producing high-polish studio-style assets for TikTok
- ❌ Using Facebook-style hard-sell CTAs on Pinterest
- ❌ Letting multiple elements compete for attention with equal visual weight
