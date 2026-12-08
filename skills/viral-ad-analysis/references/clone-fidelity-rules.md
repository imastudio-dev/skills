---
title: "Replication Fidelity Rules"
summary: "Qualitative fidelity spec for viral-video replication: match color tone, saturation, contrast, filter, depth of field and lighting."
---

# Replication Fidelity Rules

## Applicable Scenarios

High-fidelity replication of short videos that have already proven effective. Preserve the original video's core mechanics (hook, pacing, shot logic, conversion points) while ensuring original expression. Applies to viral-video replication tasks on platforms such as Douyin, Kuaishou, and WeChat Channels.

## Core Rules

### 1. Visual Style Fidelity

**Style-lock elements:**
- Color tone baseline: identify the original video's color temperature (cool / warm / neutral) and replicate it strictly
- Saturation level: match the original video's color intensity (high saturation / low saturation / desaturated)
- Contrast tier: maintain the same light-dark contrast as the original (high contrast / soft / flat gray)
- Filter style: replicate the original's post-processing look (film-like / fresh / retro / native)

**Texture matching:**
- Depth of field: replicate the original's blur amount and blur method
- Light quality: match the original's light source type (natural light / ambient light / staged lighting / mixed)
- Grain: if the original intentionally carries grain, retain it in the replication
- Sharpness: match the original's clarity (high sharpness / soft focus / moderate)

**Fidelity targets (qualitative):**
- Color tone should sit as close to the original's overall warmth and density as possible, with no obvious color cast
- Exposure and light-dark tiers should feel close to the original
- Overall stylistic impression should match the original

### 2. Editing Rhythm Matching

**Temporal structure replication:**
- Total duration should stay close to the original, without noticeable stretching or compression
- Opening hook: match the rhythm of the original's first 3 seconds
- Segment division: keep a similar number of segments and a similar proportion allocation as the original
- Climax position: the climax node should land at a similar relative time position as in the original

**Shot duration matching:**
- Average shot length close to the original, with the same distribution of fast and slow pacing
- Fast-cut passages keep a similar switching frequency
- Slow passages keep a similar amount of held negative space
- No single shot should run noticeably longer than its counterpart in the original

**Information density:**
- Information points per second roughly equivalent to the original
- Talking-head voiceover speed close to the original's rhythm
- Visual change frequency consistent with the original

### 3. Transition Consistency

**Transition type replication:**
- Identify every transition type used in the original (transition type enumeration: see `..._camera_vocab`)
- Use the same transition type at the same position
- Keep transition duration similar (if the original runs slow, the replication runs slow)
- Creative transitions must be reproduced in an equivalent form

**Transition rhythm rules:**
- The count and position of consecutive hard cuts match the original
- Slow transitions appear at the same emotional nodes as in the original
- Transition sound effects (swoosh, click) stay in sync with the on-screen transition
- Do not add flashy transitions the original does not have

**Camera-movement transition matching:**
- Push-in / pull-out speed matches the original
- Pan direction matches the original (left to right, or right to left)
- Complex movements such as orbit or follow shots replicate trajectory and speed

### 4. Audio Handling Rules

**Music matching:**
- Music emotion consistent with the original (rousing / soothing / tense / upbeat)
- Tempo close to the original, with a consistent overall sense of fast and slow
- Music turning points synchronized with visual turning points
- Choose a different track in the same style and emotion (to avoid copyright issues)

**Voice handling:**
- Voiceover rhythm close to the original's speaking pace
- Tone and emotion consistent with the original's corresponding segment (if the original opens excited, the replication opens excited)
- Voice sits clearly above the background, with the mix ratio referencing the original
- Pauses align with the original's key rhythmic points

**Sound design:**
- Replicate the original's sound-effect usage logic (what kind of effect goes where)
- Match the original's sound-effect layers (single layer / stacked layers)
- Effects should hit their sync points with on-screen action as closely as possible
- Do not drop any effective key sound-effect node from the original

### 5. Boundary Between Replication and Plagiarism (Core Red Line)

**Minimum variation required for compliant replication (all mandatory):**
- Original copy: rewrite the talking-head voiceover and subtitle copy sentence by sentence with original expression; do not lift the original's signature lines, and do not merely swap in synonyms
- Visual differentiation: the on-screen subject, scene, and people must be originally shot or newly generated; do not use the original footage
- Product substitution: use the replication framework to promote a different product or brand; do not replicate the same product
- Audio independence: use a different BGM, different voice talent, and different sound-effect assets

**Structures and mechanics that may be replicated (not plagiarism):**
- Narrative structure: the hook -> pain point -> solution -> proof -> CTA logic framework
- Rhythm pattern: fast-slow alternation, information-density distribution, and other pacing design techniques
- Shot language: framing combinations and camera-movement logic (not frame-by-frame copying)
- Conversion strategy: psychological mechanisms such as price anchoring, limited-time urgency, and social proof

**Elements that must never be copied (these constitute infringement):**
- Signature copy lines from the original (even with reworded phrasing, if the core creative idea is the same)
- The original's unique visual concepts (e.g., a specific creative transition, an original visual metaphor)
- Original music or original sound effects from the source video
- The original's on-screen persona, voice, likeness, or trademarks

## Quality Requirements

- Structural fidelity: the original's hook, transitions, proof, and CTA structure are fully retained
- Rhythm match: overall pacing feels close to the original
- Visual style: color tone and texture feel consistent with the original
- Originality: copy and voiceover wording are original, not transcribed verbatim
- Executability: every shot and action in the script can be shot, edited, and shipped

## Prohibitions

- Do not copy the original's voiceover copy word for word
- Do not weaken the original's proven core mechanics in the name of "originality"
- Do not change the original's hook type (if the original uses a pain-point hook, do not switch to a suspense hook)
- Do not output script content that cannot be shot or edited
- Do not ignore the original's musical beat-sync design
- Do not relocate or delete the original's effective conversion points
- Do not use a visual style or color tone clearly different from the original

## High-Fidelity Replication Script Output Spec

### Output Format

Output the replication script segment by segment along the timeline, labeling the shot and voiceover in each segment:

- **Replication target**: one sentence stating the product and platform being replicated
- **Retained mechanics**: list the 3-5 structural points locked from the original
- **Replication script**: write segment by segment in the `[time range] Shot: ... / Voiceover: ...` format, ready for shooting
- **Rhythm and shot notes**: mark the duration and editing rhythm at key transition points
- **Execution notes**: 2-3 practical reminders for shooting or editing

### Execution Points

1. Lock the structures that must be retained first: hook, transitions, proof, CTA.
2. Rewrite the expression, but do not change the underlying order or rhythmic progression.
3. Shots and actions must be shootable, editable, and shippable; no pure-text fantasy.
4. Platform-native feel must be preserved; do not replicate into a different content grammar.

### Good Output Example

- `[0-3s] Shot: handheld close-up, product lifted quickly off the desk / Voiceover: "I didn't dare buy this thing before"`
- **Execution notes**: a hand action must enter frame within the first 3 seconds; a static opening will tank completion rate.

### Bad Output Example

- `Opening: start with an eye-catching visual and pair it with a hard-hitting line of copy.`
- **Execution notes**: make sure the visuals look good and the copy is attractive.
