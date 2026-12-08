---
title: "AI Video Generation Prompt Engineering and Character Consistency Handbook — Structure and Practice Guide"
summary: "Six-layer AI video prompt structure, banned generic aesthetic terms, and character locking across Kling, Seedance, and Veo."
---

# AI Video Generation Prompt Engineering and Character Consistency Handbook (Structure and Practice Guide)

## Key Points

- Six-layer prompt structure: input assets (@image/@video) → content description → style definition → camera language → timeline segments → post-production instructions
- Banned terms list: avoid generic aesthetic words such as "cinematic", "epic", "stunning", "masterpiece" — the model cannot render them effectively
- Action description principle: replace adjectives with physical verbs ("she spins around abruptly" > "she turns gracefully")
- Character locking techniques: Kling uses `[Character A: description]` tags; Seedance uses `@img1` references; Veo uses JSON character definitions
- Standard negative prompt: "cartoon, anime, 3D render, text, watermark, blurry, distorted face, extra limbs"
- Duration control: Seedance 2.5 / 2.5 Flash supports 4–30 seconds per clip, enough to cover a complete narrative in one take
- Camera movement description: use structured language such as "steady follow shot" and "dolly in from medium to close-up"
- Multi-shot continuity: keep lighting direction, color temperature and depth-of-field parameters consistent from shot to shot
- Seed value strategy: lock the seed for the same scene and character; change the seed when switching scenes but keep the character reference image
- Resolution choice: test at 720p to speed up iteration, then generate at 1080p/2K for the final
- Batch generation: generate 3–5 variants of the same shot and pick the best, rather than repeatedly tweaking a single prompt
- Reference image weight: set character reference strength to the mid-to-high range (too high loses motion, too low loses likeness)
- Scene continuity: repeat the base scene information (time, lighting, environment) at the start of every prompt segment
- Audio-visual sync: reserve a lip-sync post-processing step for audio-heavy segments and keep generation focused on visuals
- Model selection strategy: Kling suits dialogue scenes (native lip sync); Seedance suits fast-paced montage; Veo suits high-quality single shots

## Practice Guide

### Standard prompt template (Kling format)

```
[Character A: 25-year-old Asian woman, shoulder-length black hair, white shirt, 165 cm tall]
[Character B: 30-year-old Asian man, short hair, dark blue suit]

Scene: modern office, floor-to-ceiling windows, warm evening light entering from 45 degrees on the left

Camera: medium shot, locked-off camera, shallow depth of field f/2.8

Action: Character A rises from her seat, plants both hands on the desk, and speaks while looking straight at Character B.
Character B steps back half a pace, expression shifting from calm to surprise.

Duration: 6 seconds
Style: realistic, natural light, color temperature 5500K
```

### Seedance single-clip multi-shot timeline template (a timeline inside one video, not a splice of separate segments)

```
@img1 (character reference image) @img2 (scene reference image)

[0-3s] medium locked-off shot | the @img1 character walks in from the right side of frame and looks around
[3-6s] push in to close shot | the character spots the envelope on the desk and reaches out to pick it up
[6-9s] close-up | hands opening the envelope, the letter unfolding

Transition: hard cut
Mood: suspenseful and tense
Negative prompt: cartoon, blurry, text overlay
```

### Character consistency workflow

1. Generate character design reference images (front / 45-degree / side three-view)
2. Attach the reference image to every video generation, with strength set to the mid-to-high range
3. Manually compare facial consistency between the output and the reference image
4. If they do not match, fine-tune the facial feature description in the prompt and leave the reference image unchanged
5. Lock the seed within one episode; the seed may change across episodes as long as the reference image stays the same

### Tool comparison parameters

(For reference only; confirm current capabilities against each tool's latest official documentation)

| Tool | Optimal duration | Character locking method | Resolution | Multi-shot |
|------|---------|-------------|--------|--------|
| Kling | 5-10s | [Character] tag + reference image | 1080p | Up to 6 segments |
| Seedance 2.5 | 4-30s | @img reference | 1080p/4K | Multi-shot timeline within a single clip |
| Veo | 3-8s | JSON character definition | 1080p | Single segment |
