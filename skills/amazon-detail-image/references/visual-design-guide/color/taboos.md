---
title: "Core Color Specification — Prohibited Color Zones"
summary: "No exceptions: high-saturation complementary colors must never sit directly adjacent to each other"
---

# Core Color Specification and Color System (Prohibited Color Zones)

## 4. Prohibited Color Zones

### 4.1 Absolute Prohibitions

The following rules hold **without exception**; any generated result that violates them is a FAIL:

| ID | Prohibited practice | Reason | Correct approach |
|---|---|---|---|
| X-01 | ❌ High-saturation complementary colors placed directly adjacent (e.g. red `#FF0000` touching green `#00FF00`) | Chromatic vibration, visual discomfort, an accessibility disaster | Insert a neutral color as a buffer, or lower the saturation of one of the two colors |
| X-02 | ❌ Same-temperature low-contrast colors used for text + background (e.g. light pink `#FFCDD2` background + light orange `#FFE0B2` text) | Text is unreadable | Create a clear separation in hue or lightness between text color and background color |
| X-03 | ❌ Using pure black `#000000` as a large-area background | Too harsh, breaks realism, reads as an e-ink display | Use `#1A1A1A` (recommended) or `#121212` (Material Dark) |
| X-04 | ❌ Too many primary colors (not counting black, white and gray neutrals) | Visual noise, professionalism drops | Converge on a small set: 1 primary + 1 secondary + 1 accent |
| X-05 | ❌ CTA button color drawn from the same color family as the background | The CTA visually disappears; conversion rate drops to zero | Create a clear separation in hue or lightness between CTA color and background color |
| X-06 | ❌ Using pure white `#FFFFFF` as a large-area reading background | Harsh on the eyes after prolonged viewing | Use a slightly warm white `#FFFDF7` or a slightly cool white `#F8F9FA` |

### 4.2 Conditional Recommendations

- **Food products**: avoid blue and purple as the primary color (they suppress appetite); the exception is when the product itself is blue or purple (blueberries, grapes, taro, etc.).
- **Children's products**: neither too dark nor oversaturated; keep the overall palette bright and soft.
- **Large outdoor screens**: lean toward high saturation and larger type to guarantee legibility at a distance.
- **Dark-mode apps**: keep backgrounds deep and avoid over-saturated primary colors (glaring in dark mode).

### 4.3 Examples of Common Color Mistakes

| Incorrect color scheme | Diagnosis | Fix |
|---|---|---|
| Background `#FF6B6B` + text `#4CAF50` | X-01: red and green complements placed directly adjacent | Change text to `#FFFFFF`, or desaturate the background to `#FFCDD2` |
| Background `#E3F2FD` + CTA `#90CAF9` | X-05: CTA in the same color family as the background, contrast far too low | Change CTA to `#FF6B35` (complementary warm color); contrast opens up clearly |
| Background `#000000` + text `#FFFFFF` | X-03: pure black background is harsh | Change background to `#1A1A1A` and text to `#F5F5F5` |
| Five high-saturation colors used at once | X-04: too many colors | Keep 3 colors; convert the rest to grayscale or drop them to S < 15% |
| Background `#FFF3E0` + text `#FFE0B2` | X-02: same temperature, low contrast | Change text to `#5D4037` (dark brown); contrast becomes sufficient |

---
