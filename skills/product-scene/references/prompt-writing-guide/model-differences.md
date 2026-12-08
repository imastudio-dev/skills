---
title: "Prompt Differences Across Models (Image · Video · Audio)"
summary: "Prompt conventions for each image, video, and audio model the platform supports; read after selecting a model, before writing the prompt"
---

# Guide to Prompt Differences Across Models

## When to use
After the Agent selects a model via query_models, adjust the prompt style per this document. Covers only the models the platform actually supports.

## Image generation models

### GPT Image 2 (gpt-image-2)
- Language: any language works
- Length: flexible
- Format: conversational natural language
- Strengths: instruction following, precise text rendering, image editing, mask support
- Prohibited: do not use parameter syntax such as --ar
- Write in-image text directly (e.g. sign reading 'OPEN 24H')

### Imagen 4
- Language: English is best
- Length: 30-150 words
- Format: descriptive natural-language sentences
- Strengths: high-end realism, fine material rendering, layout quality
- Start photography prompts with "A photo of..."
- The more specific the material description, the better

### Nano Banana series (gemini-3-pro-image / gemini-3.1-flash-image)
- Language: Chinese or English
- Length: 20-100 words
- Strengths: style transfer, conversational editing, character consistency
- First choice for Ghibli-style transfer
- The flash variant suits rapid iteration

### Midjourney (midjourney)
- Language: English only
- Length: 15-60 words
- Format: descriptive natural language (not imperative)
- Strengths: strongest aesthetic texture, stylization
- Mandatory syntax: --ar 16:9 (aspect ratio), --niji (required for anime), --style raw (disable beautification), --no element (exclude)
- image_to_image needs only style words + reference image; do not re-describe the image content

### SeeDream series (doubao-seedream-4.5 / 5.0-lite)
- Language: Chinese or English
- Length: 20-80 words
- Strengths: cost-effective, anime character design
- First choice for budget_first

### Wan series (wan2.7-image-pro / wan2.7-image)
- Language: **Chinese preferred**
- Length: 50-150 words
- Task types: text_to_image, image_to_image
- Strengths: strongest Chinese comprehension, Chinese cultural scenes
- NSFW: ⚠️ supports NSFW content generation
- Describe directly in Chinese, no translation needed
- First choice for classical Chinese and Chinese-trend styles

## Video generation models

### Seedance 2.5 (dreamina-seedance-2-5 / dreamina-seedance-2-5-flash)
- Language: Chinese or English
- Length: 30-120 words
- Format: five-part structure (subject + action + scene + emotion + camera movement)
- Strengths: reference-image-conditioned generation, multimodal references, balanced quality
- Duration: any integer from 4-30 seconds; a single prompt can cover a complete short video
- Resolution: 2.5 supports 480p/720p/1080p/4k; 2.5 Flash supports 480p/720p
- Platform video default recommendation: 2.5 for high-quality final cuts, 2.5 Flash for fast or large-batch work
- Do not stack multiple camera movements within a single clip; for 30-second long pieces, split into multiple shot segments by beat

### Google Veo 3.1 (veo-3.1-generate-preview)
- Language: English is best
- Length: 40-150 words
- Format: cinematic seven elements (subject + action + scene + camera position + camera movement + style + audio)
- Strengths: cinematic output, 4K, strongest camera-movement understanding
- First choice for quality_first video
- Dialogue uses a colon, not quotes: A woman says: text

### Kling series (kling-v3-omni / kling-video-o1)
- Language: Chinese or English
- Length: 50-200 words
- Strengths: motion control, character video, creative direction
- v3-omni: first choice for human motion/dance
- video-o1: first choice for reference-image-conditioned video
- For character consistency, use [Character A: description] tags

### PixVerse (pixverse)
- Language: Chinese or English
- Length: 20-80 words
- Strengths: fast, social content, low cost
- First choice for fast_first and budget_first video

### Wan video (wan2.7-t2v / wan2.7-i2v)
- Language: **Chinese preferred**
- Length: 50-150 words
- Task types: text_to_video, image_to_video, reference_image_to_video
- Strengths: Chinese-scene video, cost-effective
- NSFW: ⚠️ supports NSFW content generation
- Core option for the cn_first video strategy

## Audio models

### Suno (sonic)
- Format: style + mood + instruments + BPM + vocals + language
- Strengths: flagship music, best vocal quality
- First choice for quality_first music

### GenBGM
- Format: concise style description
- Strengths: cost-effective background music
- First choice for budget_first / e-commerce ad BGM

### GenSong
- Format: song style + lyric theme
- Strengths: cost-effective songs
- First choice for Chinese pop songs

## General rules
- One scene per segment: each video prompt describes only one continuous shot
- Specific > vague: "warm golden-hour light" > "nice lighting"
- Negative prompts use nouns, not "don't" / "no"
- Parameters go in fields: aspect ratio and duration are set via tool fields (except Midjourney --ar)

## Model selection quick reference
| Need | Recommendation |
|------|------|
| Image default | GPT Image 2 |
| Maximum image quality | GPT Image 2 / Nano Banana |
| Chinese-style image / Chinese trend | Wan 2.7 Pro |
| Budget image | Wan 2.7 / SeeDream 5.0 Lite |
| Image style transfer | Nano Banana |
| Image anime | Nano Banana / Midjourney --niji |
| Video default | Seedance 2.5 / 2.5 Flash |
| Cinematic video | Veo 3.1 |
| Video motion/dance | Kling v3 Omni |
| Budget video | PixVerse |
| Music quality | Suno |
| Music budget | GenBGM / GenSong |
