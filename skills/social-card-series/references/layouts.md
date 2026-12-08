---
title: "Xiaohongshu Image Cards — Layout and Canvas (8 Layouts)"
summary: "Canvas ratios, safe zones, strict 16:9 sizing, and 8 image-card layouts (3 density, 5 structural). Read when planning a series."
---

# Xiaohongshu Image Card Layout and Canvas System (8 Layouts)

Canvas specs, 8 layouts, and the style compatibility matrix. When planning a series and assembling prompts, use this document to choose layouts and to write density / whitespace / structure descriptions.

## Canvas and Safe Zones

| Ratio | Pixels | Notes |
|------|------|------|
| 3:4 portrait (default) | 1242×1660 | Highest traffic on Xiaohongshu; use by default |
| 16:9 landscape | 1280×720 | For homepage carousels, video covers, landscape A/B comparison, and PPT / presentation scenarios; must output exactly this physical size |
| 1:1 square | 1242×1242 | Secondary choice |
| 2:3 portrait | 1242×1863 | Taller and slimmer |

Safe zones: keep key information out of the bottom 10% (mobile title bar overlay), the top-right corner (like and share buttons), and the bottom-right corner (watermark area).

## Strict Size Contract

- `aspect_ratio=16:9` must be written into the final prompt as `strict 1280x720 horizontal canvas, exact 16:9 physical output`.
- Never accept 1376×768, 1152×648, 1024×576, or any approximate size that merely "looks landscape".
- 16:9 landscape still keeps the hand-drawn image-card information hierarchy: title no longer than 1 line, 2-4 short points per content card, and about 5% safe margin on each of the left and right edges.
- When 16:9 is used for a homepage carousel or video cover, the cover image must not push core text against the four edges; the video's first frame must work as a standalone cover.

## Density Layouts (3 types)

| Layout | Density | Whitespace | Points per card | Use for |
|------|------|------|-----------|------|
| sparse | Low | 60-70% | 1-2 | Covers, pull quotes, impact statements; single centered focal point, breathing room on all sides, symmetrical composition |
| balanced | Medium | 40-50% | 3-4 | Standard content, tutorials; title at the top, evenly distributed content, clear hierarchy |
| dense | High | 20-30% | 5-8 | Knowledge cards, quick-reference sheets; grid structure, clear section boundaries, compact but readable |

## Structural Layouts (5 types)

| Layout | Structure | Item count | Use for |
|------|------|--------|------|
| list | Vertical enumeration, left-aligned with numbered / icon hierarchy | 4-7 | Rankings, checklists, steps |
| comparison | Left-right symmetrical split screen with a center divider | 2 zones | Before/after, pros and cons |
| flow | Directed nodes plus arrows (top to bottom or left to right) | 3-6 steps | Processes, timelines |
| mindmap | Central topic plus radiating branches with organic curved connectors | 4-8 branches | Concept maps, topic overviews |
| quadrant | 2×2 four quadrants plus axis labels (a radial variant may be used to express cycles) | 4 zones | SWOT, priority matrix, classification |

## Card Position → Layout Recommendation

| Position | Recommended layout | Reason |
|------|---------|------|
| Cover | sparse | Maximum visual impact plus a clear title |
| Setup | balanced | Establishes context without overload |
| Core | balanced / dense / list | Choose by content density |
| Payoff | balanced / list | Clear, actionable takeaways |
| Ending | sparse | Clean CTA, memorable close |

## Style × Layout Compatibility Matrix (✓✓ strongly recommended, ✓ usable, ✗ avoid)

|  | sparse | balanced | dense | list | comparison | flow | mindmap | quadrant |
|--|--|--|--|--|--|--|--|--|
| cute | ✓✓ | ✓✓ | ✓ | ✓✓ | ✓ | ✓ | ✓ | ✓ |
| fresh | ✓✓ | ✓✓ | ✓ | ✓ | ✓ | ✓✓ | ✓ | ✓ |
| warm | ✓✓ | ✓✓ | ✓ | ✓ | ✓✓ | ✓ | ✓ | ✓ |
| bold | ✓✓ | ✓ | ✓ | ✓✓ | ✓✓ | ✓ | ✓ | ✓✓ |
| minimal | ✓✓ | ✓✓ | ✓✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| retro | ✓✓ | ✓✓ | ✓ | ✓✓ | ✓ | ✓ | ✓ | ✓ |
| pop | ✓✓ | ✓✓ | ✓ | ✓✓ | ✓✓ | ✓ | ✓ | ✓ |
| notion | ✓✓ | ✓✓ | ✓✓ | ✓✓ | ✓✓ | ✓✓ | ✓✓ | ✓✓ |
| chalkboard | ✓✓ | ✓✓ | ✓✓ | ✓✓ | ✓ | ✓✓ | ✓✓ | ✓ |
| study-notes | ✗ | ✓ | ✓✓ | ✓✓ | ✓ | ✓ | ✓✓ | ✓ |
| screen-print | ✓✓ | ✓✓ | ✗ | ✓ | ✓✓ | ✓ | ✗ | ✓✓ |
| sketch-notes | ✓ | ✓✓ | ✓✓ | ✓✓ | ✓ | ✓✓ | ✓✓ | ✓ |

If the user picks a ✗ combination, first flag why it does not match and offer an alternative; if the user insists, follow through.

## Text Hierarchy and Decorative Vocabulary (for prompt assembly)

- Hierarchy: main title 100% (bold display lettering) > section heading 70-80% > subsection 50-60% > body 40-50% > annotation 30-35%.
- Display lettering effects: gradient / stroke-text / shadow-3d / highlight / neon / handwritten / bubble / brush.
- Label containers: white text on black, black text on white, speech bubble, arrow indicator, ribbon banner, stamp, capsule.
- Emphasis marks: red arrow, circle markup, underline, starburst, check mark, cross, exclamation mark, circled numbers, brackets.
- Background treatment: high-saturation solid color / pastel solid color / linear gradient / radial gradient / frosted glass / paper texture / chalkboard / grid / polka dots.
- Borders: Polaroid, film strip, phone screenshot, torn paper edge, rounded rectangle, washi tape corners, perforated stamp edge.
- CJK typesetting: use full-width punctuation marks; no spacing between characters; line height 1.5-1.8×.
