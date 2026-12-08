---
title: "Xiaohongshu Image Cards — Color Palettes and Preset Combinations (3 Palettes + 26 Presets)"
summary: "macaron, warm and neon palettes for Xiaohongshu image cards; read when auto-recommending a combination or planning a series outline"
---

# Xiaohongshu Image Card Color System and Preset Combinations (3 Palettes + 26 Presets)

3 palettes covering the system, a preset combination quick reference, and auto-selection rules.

## Palette Override Rules

- A palette only replaces the style's colors; rendering rules (line treatment, texture, decoration, typographic character) stay unchanged.
- Priority: user-specified palette > preset's built-in palette > style frontmatter default palette (sketch-notes → macaron) > style built-in colors.
- When assembling the prompt: the palette background color replaces the style background color (keep the style's texture description); the palette's color table replaces the style palette wholesale; palette semantic constraints are appended to the style section; never render color names / hex / role labels as visible text in the image.

## macaron — Macaron Pastel

- Background warm cream #F5F0E8 (subtle paper grain); body text deep charcoal blue #2C3E50; secondary text warm gray #6B6B6B.
- Color blocks: macaron blue #A8D8EA / lavender #D5C6E0 / mint #B5E5CF / peach #F8D5C4; accent coral red #E8655A.
- Semantic constraints: soft pastels; color blocks serve as rounded-card section backgrounds; coral red used only sparingly for keyword emphasis; no saturated or neon tones.
- Best pairings: sketch-notes (a natural pair) / notion / chalkboard / warm / fresh.

## warm — Earthy Warm Tones

- Background light peach #FFECD2 (subtle texture); body text deep brown #744210; secondary text warm brown #9C6644.
- Color blocks: warm orange #ED8936 / terracotta #C05621 / golden yellow #F6AD55 / dusty rose #D4A09A; accent burnt sienna #A0522D.
- Semantic constraints: warm colors only; no cool colors such as blue, green or purple; an all-over earth palette, comfortable and trustworthy like autumn sunlight.
- Best pairings: warm / cute / retro / sketch-notes.

## neon — Dark Neon

- Background deep purple #1A1025 (deep and smooth); body text bright white #F0F0F0; secondary text pale lavender #B8B8D4.
- Color blocks: neon cyan #00F5FF / neon magenta #FF00FF / neon green #39FF14 / neon pink #FF6EC7; accent electric yellow #FFFF00.
- Semantic constraints: neon colors glow against the dark ground with a high-contrast futuristic feel; keep neon restrained — too many glowing elements turn chaotic, let the dark background breathe.
- Best pairings: bold / pop / minimal / notion.

## Preset Combination Quick Reference (shortcuts for style + layout + optional palette)

Knowledge and learning: knowledge-card=notion+dense (practical knowledge card); checklist=notion+list; concept-map=notion+mindmap; swot=notion+quadrant; tutorial=chalkboard+flow; classroom=chalkboard+balanced; study-guide=study-notes+dense; hand-drawn-edu=sketch-notes+flow+macaron; sketch-card=sketch-notes+dense+macaron; sketch-summary=sketch-notes+balanced+macaron.

Lifestyle sharing: cute-share=cute+balanced (daily recommendations); girly=cute+sparse (sweet cover); cozy-story=warm+balanced (life stories); product-review=fresh+comparison (product reviews); nature-flow=fresh+flow (wellness routines).

Opinion and impact: warning=bold+list (pitfall guides); versus=bold+comparison (pros and cons); clean-quote=minimal+sparse (quote covers); pro-summary=minimal+balanced (professional summaries).

Trends and entertainment: retro-ranking=retro+list (retro roundups); throwback=retro+balanced (nostalgia sharing); pop-facts=pop+list (fun trivia); hype=pop+sparse (explosive cover).

Poster and editorial: poster=screen-print+sparse (poster covers / film and book reviews); editorial=screen-print+balanced (opinion articles); cinematic=screen-print+comparison (film comparisons).

When the user specifies a style / layout / palette individually, it overrides that dimension of the preset.

## Content Signal → Auto Recommendation (use the first matching row; fall back to cute-share if nothing matches)

| Content signal | Style | Layout | Recommended presets |
|---------|------|------|---------|
| Beauty, fashion, cute, girly, pink | cute | sparse/balanced | cute-share, girly |
| Health, natural, fresh, organic | fresh | balanced/flow | product-review, nature-flow |
| Life, stories, emotion, warmth | warm | balanced | cozy-story |
| Warning, important, must-read, pitfalls | bold | list/comparison | warning, versus |
| Professional, business, elegant | minimal | sparse/balanced | clean-quote, pro-summary |
| Classic, retro, traditional | retro | balanced | throwback, retro-ranking |
| Fun, wow, trivia | pop | sparse/list | hype, pop-facts |
| Knowledge, concepts, efficiency, SaaS | notion | dense/list | knowledge-card, checklist |
| Education, tutorials, classroom | chalkboard | balanced/dense | tutorial, classroom |
| Notes, handwriting, study highlights | study-notes | dense/list/mindmap | study-guide |
| Film, posters, opinion, editorial | screen-print | sparse/comparison | poster, editorial, cinematic |
| Hand-drawn, diagrams, workflow | sketch-notes | flow/balanced/dense | hand-drawn-edu, sketch-card, sketch-summary |

## Narrative Strategies (three ways to break down a series outline)

| Strategy | Approach | Best for | Structure | Card count |
|------|------|------|------|------|
| A Story-driven | Personal experience as the thread, emotional resonance first | Reviews, personal sharing, transformation stories | Hook → Problem → Discovery → Experience → Conclusion | 4-6 |
| B Information-dense | Value first, efficient delivery | Tutorials, comparisons, checklists | Core conclusion → Info card → Pros and cons → Advice | 3-5 |
| C Visual-first | Visual impact at the core, very little text | High-aesthetic products, lifestyle, atmosphere | Hero visual → Details → Scene → CTA | 3-4 |

Swipe hook templates: teaser ("The first one is already powerful 👇"), numbering ("Up next, number 2 👇"), escalation ("The next one is even better 👇"), suspense ("Guess what's next 👇"), promise ("The last one is the most practical 👇"), urgency ("Here comes the most important one 👇").
