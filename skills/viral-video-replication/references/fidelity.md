---
title: "Viral Video Recreation Fidelity Rules"
summary: "Match the original's style, duration, segment ratios, shot rhythm, transitions, and audio as closely as possible."
required: true
---

# Recreation Fidelity Rules

## Applicable Scenarios

High-fidelity recreation of short videos that have already proven effective. Preserve the original video's core mechanisms (Hook, rhythm, shot logic, conversion moments) while ensuring the expression is original. Applies to viral-video recreation tasks on platforms such as Douyin, Kuaishou, and WeChat Channels.

## Core Rules

### 1. Visual Style Fidelity

**Style Lock Elements:**
- Color temperature baseline: identify the original video's color temperature (cool / warm / neutral) and replicate it strictly
- Saturation level: match the original's color intensity (high saturation / low saturation / desaturated)
- Contrast tier: keep light-dark contrast consistent with the original (high contrast / soft / flat gray)
- Filter style: replicate the original's post-processing look (film-like / fresh / retro / natural)

**Texture Matching:**
- Depth of field: replicate the original's degree and style of blur
- Light quality: match the original's light source type (natural light / ambient light / staged lighting / mixed)
- Grain: if the original has intentional grain, keep it in the recreation
- Sharpness level: match the original's clarity (high sharpness / soft focus / moderate)

**Fidelity Targets (qualitative):**
- Color temperature should stay close to the original's overall warmth and density, with no obvious color cast
- Exposure and light-dark tiers should be close to the original's look
- Overall style should read the same as the original

### 2. Editing Rhythm Matching

**Time Structure Recreation:**
- Total duration should stay close to the original, without obvious lengthening or shortening
- Opening Hook: match the pacing of the original's first 3 seconds
- Segment division: keep a similar number of segments and a similar allocation of proportions
- Climax position: the climax should land at roughly the same relative time position as in the original

**Shot Duration Matching:**
- Average shot length close to the original, with the same fast/slow distribution
- Keep switching frequency in fast-cut passages similar
- Keep hold time in slow passages similar
- Do not let any single shot run noticeably longer than the corresponding shot in the original

**Information Density:**
- Information points per second roughly equal to the original
- Talking-head delivery speed close to the original's rhythm
- Visual change frequency consistent with the original

### 3. Transition Consistency

**Transition Type Recreation:**
- Identify every transition type used in the original (see the transition type enumeration in `..._camera_vocab`)
- Use the same transition type at the same position
- Keep transition duration similar (if the original is slow, the recreation is slow too)
- Creative transitions must be reproduced by equivalent means

**Transition Rhythm Rules:**
- The number and position of consecutive hard cuts match the original
- Slow transitions appear at the same emotional beats as in the original
- Transition sound effects (swoosh, click) stay in sync with the visual transition
- Do not add flashy transitions the original does not have

**Camera Movement Transition Matching:**
- Push-in / pull-out speed matches the original
- Pan direction matches the original (left to right, or right to left)
- Complex moves such as orbit / tracking shots replicate the trajectory and speed

### 4. Audio Handling Rules

**Music Matching:**
- Music emotion consistent with the original (rousing / calm / tense / upbeat)
- Tempo close to the original, with the same overall fast/slow feel
- Music turning points synced to visual turning points
- Choose a different track in the same style and emotion (to avoid copyright issues)

**Voice Handling:**
- Talking-head pacing close to the original's speech rate
- Tone and emotion match the corresponding segment (e.g. if the original opens excited, the recreation opens excited too)
- Voice sits clearly above the background, with the mix ratio following the original
- Pauses aligned with the original's key rhythm points

**Sound Design:**
- Replicate the original's sound-effect logic (what type of effect goes where)
- Sound-effect layering matches the original (single layer / stacked layers)
- Sound effects synced to on-screen action as closely as possible
- Do not omit effective key sound-effect moments from the original

### 5. Boundary Between Recreation and Plagiarism (Core Red Line)

**Minimum Variation for Compliant Recreation (all required):**
- Original copy: rewrite the talking-head / subtitle script sentence by sentence in your own expression: do not lift the original's signature lines, and do not just swap synonyms
- Visual differentiation: the visual subject / scene / people must be originally shot or newly generated; do not use the original footage
- Product substitution: apply the recreation framework to a different product / brand; do not recreate the same product
- Independent audio: use a different BGM, different voice talent, and different sound-effect assets

**Structures and Mechanisms That May Be Recreated (not plagiarism):**
- Narrative structure: the Hook -> pain point -> solution -> proof -> CTA logic frame
- Rhythm pattern: fast-slow alternation, information-density distribution, and other pacing techniques
- Shot language: framing combinations, camera-movement logic (not frame-by-frame copying)
- Conversion strategy: psychological mechanisms such as price anchoring, time-limited urgency, and social proof

**Elements That Must Never Be Copied (constitute infringement):**
- Original signature lines from the source video (even when reworded, if the core idea is the same)
- The source video's distinctive visual ideas (e.g. a specific creative transition, an original visual metaphor)
- Original music / original sound effects from the source video
- On-screen people's likeness / voice / portrait rights / trademarks from the source video

## Quality Requirements

- Structural fidelity: the original's Hook, transitions, proof, and CTA structure are fully retained
- Rhythm match: the overall pace reads close to the original
- Visual style: color and texture read the same as the original
- Originality: copy and voiceover wording are original, not transcribed word for word
- Executability: every shot and action in the script can be shot, edited, and put into production

## Prohibitions

- Do not copy the original's talking-head script word for word
- Do not weaken the original's proven core mechanisms in the name of "originality"
- Do not change the original's Hook type (e.g. if the original uses a pain-point Hook, do not switch to a suspense Hook)
- Do not output script content that cannot be shot or edited
- Do not ignore the original's musical beat-sync design
- Do not relocate or delete the original's effective conversion moments
- Do not use a visual style or color grade clearly different from the original

## High-Fidelity Recreation Script Output Spec

### Output Format

Output the recreation script segment by segment along the timeline, labeling the shot and voiceover in each:

- **Recreation goal**: one sentence stating the product and platform being recreated
- **Retained mechanisms**: list the 3-5 structural points locked from the original
- **Recreation script**: write segment by segment in the format `[time range] Shot: ... / Voiceover: ...`, ready to use for shooting
- **Rhythm and shot notes**: note the duration and editing rhythm at key transition points
- **Execution notes**: 2-3 practical reminders for shooting or editing

### Execution Essentials

1. First lock the structure that must be retained: Hook, transitions, proof, CTA.
2. Rewrite the expression; do not change the underlying order or rhythmic progression.
3. Shots and actions must be shootable, editable, and executable; no pure-text fantasy.
4. Platform-native feel must be preserved; do not recreate it into another content grammar.

### Good Output Example

- `[0-3s] Shot: handheld close-up, product quickly picked up from the desk / Voiceover: "I didn't dare buy this thing before"`
- **Execution notes**: a hand action must enter frame within the first 3 seconds; a static opening will tank completion rate.

### Bad Output Example

- `Opening: open with an eye-catching shot and pair it with a punchy line of copy.`
- **Execution notes**: make sure the visuals look good and the copy is engaging.
