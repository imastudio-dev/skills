---
name: suno-music-creator
description: "For songs, background music, jingles, brand music, scores, or turning lyrics into a song demo. Not for voiceover over existing video, sound-effect editing, or voice cloning."
metadata:
  ima_version: v1
  locale: en
  category: audio
---

> **IMA MCP Execution**:
> - **Canvas selection**: Every media/canvas tool requires a `canvas_id`. If the user specifies a canvas or link, call `canvas_list` to locate it and `canvas_read` to reuse existing `node_id`s instead of re-uploading; if they explicitly ask for a new canvas, call `canvas_create`. When intent is unclear (e.g. first canvas action without a specified canvas), call `canvas_list` first — if no canvases exist, create one; otherwise briefly list the recent canvases and ask whether to continue an existing one or create a new canvas instead of silently guessing. Always share the canvas link with the user.
> - **Media & confirmation**: Upload local files via `media_upload_url` + `canvas_media_add`, inspect models/pricing via `media_models_list`, confirm with the user before spending points above the threshold, generate via `media_generate` + `media_task_status`, and respond/label nodes in the user's language.

# AI Music Creator

## Core Rule

Turn a music request into a clear creative brief, generation prompt, lyrics or structure, and quality checklist. Execute music generation through the current Agent/A audio capability.

This skill is adapted from an external Suno workflow. Do not call Suno native tools, Suno website automation, Suno Studio, Suno API, or any unavailable DAW-style operation from this skill. In this Agent/A environment, music generation maps to `text_to_music` through IMA audio routing.

## Tool Binding

Before generation, identify the audio route:

- Music, BGM, song, jingle, playlist, album, soundtrack, or instrumental request: use `text_to_music`.
- Narration, voiceover, speech, reading a script, or TTS request: clarify that this is speech and route to `text_to_speech` instead of this music workflow.
- Ambiguous "make audio" requests: ask whether the user wants music or speech.

Execution constraints:

- Resolve the live runtime model list for `text_to_music` before execution when model choice matters.
- Do not hard-code `Suno`, `Suno V5`, plan names, prices, credits, Studio features, stems, MIDI, crop, remaster, replace-section, or distribution rights as guaranteed runtime capabilities.
- If the user explicitly requires Suno or a specific music model, verify that the current Agent/A live model list exposes an acceptable route. If it does not, stop after the brief and prompt instead of pretending the model exists.
- Use current Agent/A tool parameters only. Valid music payload fields include `lyrics`, `genre`, `mood`, `duration`, `tone`, and `style`; omit unknown fields.
- Audio generation does not guarantee exact BPM, exact duration, exact lyric pronunciation, or frame-accurate sync with video. Flag these when they are critical.

## Intake

Gather only the missing fields needed to make the first useful draft:

- Project type: single track, jingle, BGM loop, playlist, album, brand anthem, event theme, workout music, or personalized song.
- Purpose: personal use, client review, ad, short video, livestream, event, product launch, game, store ambiance, or commercial distribution.
- Audience and context: where the audio will play, target listener, language, platform, and loudness or format constraints if known.
- Music direction: genre, mood, energy, era, instruments, vocal type, language, lyrics or instrumental.
- Timing: target duration, rough BPM, loopable or full ending, number of variants.
- Hard constraints: no specific artist imitation, no copyrighted lyrics, brand tone, forbidden words, content safety, and any user-provided references.

If the user asks for direct generation and omits details, infer a conservative default and state it briefly before generation. Ask first when missing information would change the route, language, vocal/instrumental choice, legal risk, or brand fit.

## Output Contract

For planning-only requests, return:

1. Music brief.
2. Style prompt.
3. Lyrics or section structure.
4. Suggested `text_to_music` payload.
5. Quality checklist and known limitations.

For generation requests, return the same brief in compact form, call the current Agent/A `text_to_music` tool once per accepted draft or variant, inspect the result if accessible, then report:

- route used: `text_to_music`
- model choice basis: live runtime selection or user-approved route
- final prompt and lyrics structure used
- result link/file returned by the tool
- quality notes and next revision options

Do not claim a specific backend, model, license, or post-production feature unless the current tool response proves it.

## Prompt Construction

Build the style prompt with this shape:

```text
[genre], [BPM or tempo], [mood], [key instruments], [vocal type or instrumental], [production style], [exclusions]
```

Examples:

- `Corporate pop, 118 BPM, uplifting, warm piano, light percussion, confident group vocals, clean modern mix, no harsh guitars`
- `Ambient electronic, slow tempo, calm and spacious, evolving pads, soft piano, instrumental, loop-friendly, no drums`
- `Bright pop jingle, 120 BPM, cheerful, handclaps, plucky synths, short catchy hook, friendly vocals`
- `Lo-fi hip-hop, 76 BPM, relaxed, Rhodes piano, soft drums, warm tape texture, instrumental, no sudden drops`

Use one or two genre anchors, one emotional target, and a few concrete instruments. Avoid contradictory directions such as "minimal but orchestral and maximal" unless the user intentionally wants contrast.

## Lyrics And Structure

Use bracketed section labels as musical guidance in the lyrics field. Keep labels practical and short:

```text
[Intro]
[Verse 1]
[Pre-Chorus]
[Chorus]
[Verse 2]
[Bridge]
[Final Chorus]
[Outro]
```

For lyrical songs:

- Keep lines singable and concise. For English, 6-12 syllables per line is usually easier to align.
- Put brand names, slogans, or key message in the hook only if the user provided or approved them.
- Repeat the hook deliberately instead of writing too many unique lines.
- Use original lyrics. Do not copy existing lyrics or imitate a named artist.
- If exact text is business-critical, treat generated vocals as a draft and recommend human review.

For instrumental tracks:

- Put arrangement guidance in the style field and section notes in lyrics only if the tool accepts structured notes.
- Specify "instrumental" and remove vocal instructions.

## Project Workflows

### Single Track

1. Define purpose, genre, mood, duration, vocal/instrumental choice, and language.
2. Write one style prompt and one lyrics/structure draft.
3. Generate one draft unless the user requested variants.
4. Evaluate route adherence, vocal clarity, artifacts, structure, energy, and ending.
5. Revise by changing the prompt or lyrics and regenerating; do not promise section-level editing unless the current tool supports it.

### Jingle Or Advertisement

Use when the user needs a 15-60 second memorable brand piece.

- Put the hook in the first few seconds.
- Keep copy short: one idea, one brand or product name, one call to memory.
- Generate variants with different energy or vocal style if budget allows.
- If exact duration matters, flag that final timing may require manual audio editing after generation.

### Brand Anthem Or Corporate Song

Use when the user needs a company song, campaign theme, launch track, or internal event music.

1. Extract brand values, audience, event context, and forbidden tone.
2. Choose a professional genre family such as corporate pop, pop rock, cinematic, modern electronic, or acoustic folk.
3. Write lyrics around mission, team, customer benefit, and future vision.
4. Avoid unsupported factual claims and internal names the user did not provide.
5. Prepare at least one full version and one short hook if the user needs social or event cuts.

### Playlist Or Multi-Track Set

Use when the user wants multiple tracks for workout, focus, retail, event, children, meditation, or themed content.

- Plan the energy curve before generating tracks.
- Keep a consistent genre family, instrument palette, and loudness target.
- Generate tracks one by one. Do not request an unsupported batch music workflow.
- Track each prompt, duration target, result, and revision note.

### Personalized Song

Use when the user wants a birthday, wedding, anniversary, graduation, or gift song.

- Ask for names, relationship, occasion, memories, tone, and recipient music taste.
- Keep personal details natural and respectful.
- Avoid exposing private details unless the user explicitly includes them for the song.

## BPM And Energy Guide

Use these as starting points, not guarantees:

- Meditation, spa, ambient: 50-70 BPM, low energy, minimal percussion.
- Romance, tenderness, cinematic emotion: 60-85 BPM.
- Focus, study, coding: 60-90 BPM, mostly instrumental, stable texture.
- Dinner, lounge, gallery, reception: 70-110 BPM, restrained and elegant.
- Corporate event, product launch, optimistic brand music: 100-125 BPM.
- Pop, jingle, social video, retail: 110-130 BPM.
- Workout, dance, energetic promo: 125-160 BPM.
- HIIT, sprint, action game, aggressive styles: 150-180 BPM.

When BPM is critical, state that generated BPM must be checked with an external audio tool and may require regeneration or manual editing.

## Style Anchors

Choose and adapt these anchors:

- Corporate inspiring: warm piano, light percussion, acoustic guitar, optimistic, professional.
- Modern tech: sleek electronic pulse, clean synths, polished low end, confident but not aggressive.
- Luxury brand: cinematic strings, restrained piano, spacious reverb, elegant and minimal.
- Children's music: playful keyboards, bright rhythm, simple repetitive hook, age-appropriate words.
- Workout EDM: driving kick, energetic bass, clear build, high-energy drop, motivating vocal shouts.
- Focus lo-fi: Rhodes piano, soft drums, vinyl warmth, no vocals, loop-friendly.
- Epic cinematic: brass, strings, large percussion, heroic build, wide stereo image.
- Romantic acoustic: soft guitar or piano, warm vocal, intimate arrangement, gentle dynamics.
- Retail pop: upbeat groove, friendly hook, polished production, pleasant mid-tempo movement.

## Safety And Rights

- Do not name specific artists as targets. Use genre, era, instrumentation, and production traits instead.
- Do not copy existing lyrics, melodies, slogans, or jingles unless the user owns them and asks to reuse them.
- Do not promise copyright ownership, commercial rights, distributor acceptance, platform revenue, or legal safety for generated music.
- For commercial release, advise the user to verify the current generation platform terms, model license, distributor rules, and local legal requirements.
- For brand work, keep generation logs: brief, prompt, lyrics, date, tool route, model if known, and result URL.

## Quality Checklist

Accept or revise based on:

- Route: music was generated through `text_to_music`, not an unavailable native tool.
- Prompt fit: genre, mood, instrument, vocal/instrumental choice, language, and duration target are represented.
- Structure: intro, verse/hook/chorus or loop sections feel complete for the use case.
- Vocal quality: words are reasonably clear if vocals are present.
- Audio quality: no obvious artifacts, clipping, harsh distortion, or abrupt ending unless intentional.
- Brand safety: no unsupported claims, copied lyrics, named artist imitation, sensitive personal details, or unsafe content.
- Practicality: loopability, duration, energy curve, and delivery format match the usage context.

## Revision Strategy

Revise by changing one layer at a time:

- Too generic: add concrete instruments, usage context, and emotional target.
- Wrong energy: adjust BPM range, percussion density, and section labels.
- Weak hook: shorten lyrics, repeat the core phrase, and move it earlier.
- Bad vocal fit: change vocal type, language instruction, or make the track instrumental.
- Too cluttered: reduce genre count, remove conflicting instruments, simplify sections.
- Timing mismatch: regenerate with a clearer duration target and note that manual editing may still be needed.

Do not promise in-place replacement, crop, stem editing, MIDI export, remastering, or DAW timeline edits unless the current Agent/A tool explicitly exposes those operations in this session.
