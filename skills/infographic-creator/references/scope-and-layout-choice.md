---
title: "Universal Content Operations Infographic Design System — Task Boundaries, Content Analysis, Layout Selection"
summary: "Infographic scope and exclusions, 7-question pre-generation analysis, fact risk tiers, structuring; read when starting to plan an infographic."
---

# Universal Content Operations Infographic Design System — Task Boundaries, Content Analysis, and Layout Selection

## 1. Task Recognition and Boundaries

### Applicable Tasks

- The user explicitly asks for an infographic, a long-image summary, a knowledge poster, a visual summary, or "understand it at a glance."
- The input contains multiple related viewpoints, steps, metrics, categories, comparison items, or modules that need clear relationships established in a single image.
- The goal is social media distribution, article illustration, product explanation, course summary, operations retrospective, or internal communication.

### Not Applicable Tasks

- Ordinary campaign posters, brand KVs, or covers centered on an atmospheric hero visual should be routed to the corresponding poster/cover capability.
- Charts that require precise axes, numeric proportions, error bars, or auditable statistical calculation should first be generated accurately by a data tool; only then decide whether to package them as an infographic.
- Requests limited to polishing Markdown, translating copy, compressing images, or editing local elements of an image should not trigger the full infographic workflow.
- When the input is only a short slogan with no organizable information relationships, do not force-expand it into an infographic.

## 2. Content Analysis Framework

Answer the following questions before generating:

1. **Core conclusion**: What single sentence should the reader remember after viewing?
2. **Target audience**: What are their level of expertise, reading motivation, and top concerns?
3. **Distribution channel**: Mobile vertical, desktop horizontal, or square social card?
4. **Information relationship**: Parallel, sequential, comparison, hierarchy, cycle, filtering, metrics, or multi-module?
5. **Evidence types**: What are the facts, numbers, quotations, cases, inferences, and recommendations respectively?
6. **Information density**: Can the core message be recognized within 3 seconds, and can the details be read within 30 seconds?
7. **Visual tone**: Educational, professional, friendly, highly shareable, lifestyle, rational data-driven, or narrative-emotional?

### Fact Risk Tiers

- **Low risk**: Titles, categories, steps, and explicit viewpoints provided by the user.
- **Medium risk**: Long sentences, complex explanations, and cases that must be condensed without changing their meaning.
- **High risk**: Numbers, rankings, absolute conclusions, medical/legal/financial advice, quotations from people, causal relationships, and source attributions.

High-risk content must retain the original qualifying conditions item by item. When a source is missing, mark it as "To be verified"; never fabricate numbers or conclusions just to complete the visual. If a missing item would appear in the image, either change it to a "To be supplied" placeholder before generation or stop generation.

## 3. Structured Content Template

Before choosing a layout, organize the input into the following structure:

```text
Topic: One sentence stating what the infographic is about
Target audience: Who will read it
Core conclusion: Fill in verbatim if present in the input; otherwise "None"
Subtitle: Fill in verbatim if present in the input; otherwise "None"
Fact risks: Content that needs verification or must retain qualifying conditions

Module 1:
- Module purpose
- Core text
- Data or evidence
- Suitable visual elements
- Labels that must be preserved verbatim

Modules 2...N: Same as above

Closing: Fill in the summary, call to action, or source note verbatim if present in the input; otherwise "None"
```

### Structuring Principles

- Each module carries only one primary communication goal.
- Titles express conclusions, not merely broad topics.
- Body copy favors short sentences and scannable labels; do not stuff whole paragraphs of an article into the image.
- Original data, proper nouns, dates, units, and qualifiers must remain consistent.
- If the content exceeds the capacity of a single image, propose splitting it into a series first; do not cram it in by shrinking the font size.

## 4. Layout Selection Rules

Choose the layout by information relationship first, then choose the style independently. A layout defines only information structure, not color palette, material, or UI language. Do not automatically generate a dark software interface just because `dashboard` was selected, and do not sacrifice content structure because of a preferred style.

| Information Relationship | Preferred Layout | Alternative Layout |
|---|---|---|
| Multiple parallel topics | bento-grid | dense-modules |
| Steps or stages | linear-progression | funnel |
| Two groups: before/after or right/wrong | binary-comparison | comparison-matrix |
| Multiple objects across multiple dimensions | comparison-matrix | dense-modules |
| One center with multiple components | hub-spoke | bento-grid |
| Categories and hierarchy | tree-branching | hub-spoke |
| Continuous cyclical mechanism | circular-flow | hub-spoke |
| Conversion, filtering, or attrition | funnel | linear-progression |
| Multiple metrics and statuses | dashboard | bento-grid |
| High-density guides and checklists | dense-modules | bento-grid |
