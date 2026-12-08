---
title: "Universal Article and Feature Cover Design System — 20 Named Style Cards"
summary: "20 named style cards for article covers; when a non-auto `style_preset` is set, recall the matching card before writing the Prompt."
---

# Universal Article and Feature Cover Design System — 20 Named Style Cards

## 0.3 Exact style-card lookup index

`style_preset` is a named visual preset responsible for the visual language; `cover_type` is the composition type responsible for information organization. When the user or a structured entry point specifies a `style_preset` other than `auto`, the corresponding style-card must be recalled first, and only then may the Prompt be written; `cover_type` alone or model priors must not be used as a substitute.

### style-card: blueprint

Style slug: blueprint. Default mapping: Palette `cool`, Rendering `digital`, Mood `balanced`, Font `clean`; Type is usually `conceptual`. Required visual features: light warm-white or light-gray engineering paper, fine grid, deep navy drafting lines, boxes/cylinders/arrows/cross-sections/dimension lines expressing relationships. Forbidden visual features: dark tech background, glowing neural networks, robot hands, SaaS Dashboard, readable architecture labels, fabricated API/database text.

### style-card: editorial-infographic

Style slug: editorial-infographic. Default mapping: Palette `cool`, Rendering `digital`, Mood `balanced`, Font `serif` or `clean`; Type is usually `conceptual` or `typography + explainer`. Source-image skeleton: a bright paper surface with a strong title zone at the top, a horizontal magazine explainer graphic in the middle, 2-4 main partitions chained together by thick arrows, icons, boxes, gears or small process vignettes, and optionally an issue-number-style decorative bar at the bottom that does not fabricate a real publication. Required visual features: editorial magazine feel, explanatory diagram, clear reading order, multiple visual modules but with explicit primary/secondary hierarchy, icons/arrows/relationship lines explaining complex concepts. Information density should be medium-to-high; do not degrade into a minimal flowchart of 3-4 sparse converging nodes. In title-only mode, only the exact title is permitted as readable text; all other partition headings, labels and small text must be converted into unreadable short strokes, dot matrices, icons, color blocks and decorative pseudo-text strokes. Forbidden visual features: real KPI numbers, dashboard screenshots, neon-blue data streams, random SaaS UI cards, readable labels with no source, compressing the style into a whitespace-heavy abstract workflow.

### style-card: bold-editorial

Style slug: bold-editorial. Default mapping: Palette `vivid`, Rendering `screen-print` or `digital`, Mood `bold`, Font `display`; Type is usually `typography` or `hero`. Required visual features: an oversized headline dominating the frame, high-contrast background, 2-4 strong color blocks or spot-color geometry, the impact of a magazine cover or feature cover. Forbidden visual features: glowing brains, robot hands, fragmented process boxes, tech UI piled up with no primary/secondary hierarchy, subtitles and labels that were not authorized by the input.

### style-card: minimal

Style slug: minimal. Default mapping: Palette `mono`, Rendering `flat-vector`, Mood `subtle`, Font `clean` or `serif`; Type is usually `minimal`. Source-image skeleton: a large expanse of light-colored empty space, a single extremely small object, dot or short line near the center, a very short and quiet title, a light visual center of gravity. Required visual features: one small core element, over 70% whitespace, black/white/gray plus one low-saturation accent color, thin lines or simplified geometry, a silent rhythm. For long titles, place the title inside a clean safe zone at a small draft size and re-typeset the final title later; do not sacrifice whitespace in order to enlarge the title. Forbidden visual features: multi-branch flowcharts, dense icons, strong gradients, glowing tech, `bold` mood, text-rich layouts, retro/magazine/infographic density.

### style-card: dark-atmospheric

Style slug: dark-atmospheric. Default mapping: Palette `dark`, Rendering `digital`, Mood `balanced`, Font `serif` or `display`; Type is usually `hero` or `typography`. Required visual features: dark background, controlled light sources, a small number of highlights, cinematic layering and a clear title zone. Forbidden visual features: defaulting every technical topic to dark, a flood of neon cables, people with no source, horror or disaster implications.

### style-card: chalkboard

Style slug: chalkboard. Default mapping: Palette `dark`, Rendering `chalk`, Mood `balanced`, Font `handwritten`; Type is usually `conceptual`. Required visual features: blackboard or dark-green board surface, chalk grain, hand-drawn arrows and simplified diagrams, a classroom-explanation feel. Forbidden visual features: photorealistic 3D, glassmorphism, pixel style, formula text that is too small and unreadable board writing.

### style-card: fantasy-animation

Style slug: fantasy-animation. Default mapping: Palette `pastel`, Rendering `painterly`, Mood `balanced`, Font `handwritten`; Type is usually `metaphor` or `scene`. Required visual features: soft pastel colors, picture-book/animation background, soft-edged light and shadow, one clear dreamlike object or gentle scene. Forbidden visual features: real human faces, dark epic tone, complex tech UI, unauthorized characters and brand IP.

### style-card: intuition-machine

Style slug: intuition-machine. Default mapping: Palette `retro`, Rendering `digital`, Mood `balanced`, Font `clean`. Source-image skeleton: a horizontal retro engineering analysis board, in which old paper or blueprint texture carries a large mechanical/brain-diagram/instrument subject, with 3-5 analysis modules connected on the left and right by hoses, cables or arrows, and cross-sections, thumbnail components, coordinate lines, rulers, stamp-style ornaments and table frames distributed along the edges. Required visual features: retro technical diagram, vintage instrument/mechanical abstraction, paper or old-print texture, a sense of system cross-section, medium-to-high-density mechanism explanation, the visual rhythm of many small frames and technical annotations. In title-only mode, all annotations other than the exact title must appear as unreadable scales, short dashes, micro-frames, legend dots and decorative pseudo-text strokes; readable module names must not be generated. Forbidden visual features: modern SaaS Dashboard, neon cyber, robot hands, ordinary neural-network node diagrams, sparse flowcharts left with only a few dots and connecting lines, readable labels with no source.

### style-card: flat-doodle

Style slug: flat-doodle. Default mapping: Palette `pastel`, Rendering `flat-vector`, Mood `balanced`, Font `handwritten` or `clean`. Required visual features: flat color blocks, relaxed doodle lines, friendly icons and low-complexity scenes. Forbidden visual features: photorealistic shadows, heavy cinematic light, enterprise dashboards, over-saturated promotional feel.

### style-card: nature

Style slug: nature. Default mapping: Palette `earth`, Rendering `hand-drawn`, Mood `subtle`, Font `handwritten` or `serif`. Source-image skeleton: a horizontal decorative nature poster rather than a plain landscape painting; the title sits at the center or left-center, surrounded by hand-drawn ornament such as botanical curls, river patterns, sun, cloud lines, hills, a wooden cabin or small objects, with organic patterns forming a frame at the edges. Required visual features: natural paper surface, organic elements such as plants/terrain/sunlight, soft greens and earth tones, hand-drawn lines, gentle narrative, a layout co-formed by the decorative border and the title zone. AI/workflow topics should be translated as content production working like an organic ecosystem, a river and branches collaborating, but the poster-style decorative layer must remain; do not just paint an empty river valley. In title-only mode, keep only the exact title as readable text and convert other nature annotations into leaves, flow lines, symbols, patterns and unreadable short strokes. Forbidden visual features: eco-certification implications, medical/health-efficacy claims, hard-tech blue light, pure landscape illustration, photographic fields, metaphors pushed so far that the article-cover structure is no longer visible.

### style-card: notion

Style slug: notion. Default mapping: Palette `mono`, Rendering `digital`, Mood `subtle`, Font `clean`. Required visual features: white or light-gray background, black-and-white linear icons, a small amount of card-style structure, a document-tool feel without fabricating a product interface. Forbidden visual features: the real Notion logo, dense UI screenshots, readable menu text, brand imitation.

### style-card: pixel-art

Style slug: pixel-art. Default mapping: Palette `vivid`, Rendering `pixel`, Mood `balanced`, Font `display`. Required visual features: pixel grid, limited palette, blocky contours, retro game/8-bit visuals. Forbidden visual features: thin lettering for long titles, severely minimal business topics, anti-aliased photorealistic rendering.

### style-card: playful

Style slug: playful. Default mapping: Palette `pastel`, Rendering `hand-drawn`, Mood `balanced`, Font `handwritten`. Required visual features: relaxed hand-drawing, rounded shapes, friendly characters or objects, a low-pressure educational/creative atmosphere. Forbidden visual features: making serious topics childish, promotional stickers, character identities with no source.

### style-card: retro

Style slug: retro. Default mapping: Palette `retro`, Rendering `digital` or `screen-print`, Mood `subtle` or `balanced`, Font `serif` or `display`. Source-image skeleton: a horizontal nostalgic feature poster, with a large retro serif/display title on cream aged paper, surrounded by scattered retro objects, vehicles, microphones/cameras/machines, silhouette-style figure illustrations or decorative badges, forming a collage border that reads as a look back over a journey. Required visual features: cream paper, retro color blocks, old-print texture, unevenly weighted decorative rules, a large title at the center or left-center, a nostalgic feature feel composed of many small illustrations/crests/borders. AI/content-production topics may be translated as a retro retrospective from the old editorial desk/printing press to the agent orchestration pipeline, but do not just paint a few modern geometric color blocks. In title-only mode, no readable years, institutions, issue numbers or badge text may appear beyond the exact title; replace them with unreadable ticket rules, seal outlines, decorative bars and small icons. Forbidden visual features: fabricating archival authenticity, years/institutions/badges with no source, modern minimal geometric posters, SaaS flowcharts, neon tech.

### style-card: sketch-notes

Style slug: sketch-notes. Default mapping: Palette `warm`, Rendering `hand-drawn`, Mood `balanced`, Font `handwritten`. Required visual features: hand-drawn notes, arrows, sticky notes, paper texture, a few emphasis marks. Forbidden visual features: dense long-form text, imitation of formal publication typesetting, small text inside complex processes.

### style-card: vector-illustration

Style slug: vector-illustration. Default mapping: Palette `retro`, Rendering `flat-vector`, Mood `balanced`, Font `clean`. Required visual features: clean vector contours, flat color blocks, clear hierarchy, modern editorial illustration. Forbidden visual features: photorealistic photos, complex materials, UI screenshots and neon tech.

### style-card: vintage

Style slug: vintage. Default mapping: Palette `retro`, Rendering `hand-drawn`, Mood `subtle`, Font `serif`. Required visual features: aged paper, hand-drawn lines, warm retro colors, a sense of magazine/poster history. Forbidden visual features: fabricated historical figures, institutional endorsements, years and archive numbers.

### style-card: warm

Style slug: warm. Default mapping: Palette `warm`, Rendering `hand-drawn`, Mood `subtle` or `balanced`, Font `handwritten`. Required visual features: warm beige, terracotta/golden-yellow accents, organic lines, a sense of human story or community. Forbidden visual features: holiday promotions, excessive orange cast, character identities with no source.

### style-card: watercolor

Style slug: watercolor. Default mapping: Palette `earth`, Rendering `painterly`, Mood `subtle`, Font `serif` or `handwritten`. Required visual features: watercolor washes, soft edges, paper grain, an airy feel and a lifestyle/travel atmosphere. Forbidden visual features: precise architecture diagrams, hard-edged UI, pixel style and high-density information.

### style-card: elegant

Style slug: elegant. Default mapping: Palette `elegant`, Rendering `hand-drawn`, Mood `subtle`, Font `serif`. Required visual features: warm beige, dusty pink/gray-teal/a touch of copper-gold, thin-line illustration, restrained editorial feel. Forbidden visual features: luxury logos, gold award badges, excessive gold, authority endorsements with no source.

### Default style cards for technology and AI topics

Abstract topics such as technology, AI, systems, APIs and content workflows do not use black-background neon tech by default. Priority:

1. Explaining a system, architecture or engineering relationship: `blueprint` or `editorial-infographic`.
2. Opinion, trend, launch or strong reach: `bold-editorial`, but glowing brains, glowing neural networks and robot hands remain forbidden.
3. High-level opinion, philosophy or low-text features: `minimal`.

The regression style cards for 'How AI Agents Are Changing Content Production' are fixed to `editorial-infographic`, `bold-editorial`, `minimal`; a full-style coverage test should also use each style-card's source-image skeleton separately, and must not flatten every style into clean abstract workflow geometry. When the generation Prompt permits only the exact title as visible text, all module names, feature names, interface names, process labels and result labels must be rewritten as text-free geometry, icons, direction, negative space, hierarchy or unreadable decorative strokes. `minimal` may keep large whitespace; high-layout styles such as `editorial-infographic`, `intuition-machine` and `retro` must retain medium-to-high information density; `nature` must retain the decorative poster frame rather than only a landscape metaphor.
