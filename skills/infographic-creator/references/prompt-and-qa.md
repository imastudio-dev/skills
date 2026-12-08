---
title: "Universal Content Operations Infographic Design System — Prompt Assembly and Quality Checks"
summary: "Ratios, info density, final prompt assembly order, reference images, fact checks; read when writing final prompts or acceptance checks."
---

# Universal Content Operations Infographic Design System — Prompt Assembly and Quality Checks

## 9. Ratios and Density

- **9:16 or 3:4**: mobile social media, long-form knowledge cards; reduce the number of horizontal columns.
- **1:1**: single-topic social media images; 4–6 modules recommended.
- **16:9 or 4:3**: article illustrations, presentations, desktop reading; suited to process flows, comparisons and horizontal matrices.
- Custom ratios must come from an explicit user requirement or the target channel; never assume them.

Information density guidance: 1 title, 1 core conclusion, 3–7 main modules, 1–3 key points per module. When exceeding this range, split into multiple images first.

## 10. Final Prompt Assembly

The final prompt should be organized in the following order:

1. **Task**: what topic the infographic covers, who it is for, and which channel it serves.
2. **Ratio and composition**: canvas ratio, chosen layout, reading direction and main zones.
3. **Content**: title, subtitle, modules and any text that must be rendered accurately.
4. **Visual style**: write out the chosen style's background, color palette, texture, line work, shapes, icon/figure language, typographic character, borders and ornament, whitespace and negative constraints — not just the style name.
5. **Hierarchy**: the relative emphasis of title, key numbers, module titles, body copy and sources.
6. **Visual elements**: the purpose of icons, figures, arrows, connectors, legends and background.
7. **Constraints**: do not add or remove facts, do not fabricate data, do not add unrelated logos, do not obscure text, do not use tiny font sizes; the source-alignment baseline forbids dark SaaS dashboards, neon glow, realistic photography and cold, hard UI card kits.
8. **Quality goals**: clear, scannable, consistently aligned, clean text areas, readable on mobile.

Before generating an image, the final prompt must be preserved in full in the reply as a reproducible record of the turn. Do not give only a summary and then call the tool directly.

## 11. Using Reference Images

- A reference image controls only the dimensions the user explicitly names: style, color palette, composition or subject.
- If the user only wants to reference the style, do not copy the people, logos, copy or protected elements from the reference image.
- Use `image_to_image` when an input image exists whose visual characteristics must be preserved; otherwise use `text_to_image`.
- When no actual image has been received, do not claim to have read a local path or used a reference image.

## 12. Quality Checks

### Fact Checks

- First verify that every number, unit, date, comparison value and conclusion in the image and the reply traces back to the fact list; anything that cannot be traced back is a FAIL.
- Whether unsourced rankings, ratios, conclusions or quotations were added.
- Whether the graphics imply size, causal, sequential or superiority relationships that do not exist.

### Structure Checks

- Can the topic and core conclusion be seen within 3 seconds?
- Is the reading order unique, continuous and free of guesswork?
- Do modules at the same level use consistent visual encoding?
- Is there content overload, duplicated modules or irrelevant decoration?

### Style Alignment Checks

- When the user has not specified a style, or has asked for alignment with the baoyu preview, are the light cream paper, subtle texture, hand-drawn lines, organic shapes, illustrated icons and decorative borders preserved?
- Has the design drifted incorrectly into a dark navy SaaS UI because of words like "boss", "weekly report" or "Dashboard layout"?
- When the user explicitly chose a dark enterprise direction, was that choice recorded rather than silently switched?

### Text Checks

- Are the title, key numbers and module titles readable?
- Is there garbled text, wrong characters, missing glyphs, obscured text or broken line breaks?
- Do formal brand copy, regulatory copy and high-risk data need to be delivered as editable typography?

### Rework Strategy

- Change only one major variable at a time: content, layout, style, ratio or reference image responsibility.
- Describe the failure symptom first, then revise the final prompt and generate a new candidate.
- On text errors, hierarchy errors or a wrong main composition, regenerate a full candidate; do not patch text onto the bitmap with code.
- Keep the original candidate for comparison; do not use a failed image as the baseline for later references.

## 13. Formal Delivery Boundaries

Image model results can be used for visual drafts, social media candidates and direction sign-off. When brand-level text accuracy, regulatory review, print or long-term reuse is required, also deliver:

- A complete, copyable text transcript.
- A description of zones and hierarchy.
- Layout and style specifications.
- A reminder to re-typeset in Figma, Photoshop or Illustrator.

Do not claim that a generated bitmap has replaced a formal design source file.
