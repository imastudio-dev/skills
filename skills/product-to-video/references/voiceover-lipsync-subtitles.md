---
title: "One-Click Product Video — Voiceover, Lip-Sync, and Subtitle Contract"
summary: "Contract for voiceover pacing, lip-sync, and subtitle safe areas."
---

# One-Click Product Video — Voiceover, Lip-Sync, and Subtitle Contract

## A0.6 Voiceover / Lip-Sync / Subtitle Contract (Highest Priority)

`voiceover_required=true` must be set when any one of the following conditions is met:

- The user explicitly says "voiceover / walkthrough / narration / speaking / talking / creator talking"
- The channel is TikTok / Reels / Shorts and the user asks for a real UGC creator speaking
- The script contains spoken lines, dialogue, or creator-to-camera selling lines
- The task goal is "UGC seeding / creator recommendation / product testimonial / review"

When `voiceover_required=true`, the final Prompt must satisfy all 5 requirements:

1. Explicitly state who is speaking: `the creator speaks directly to camera`
2. Explicitly state the visible speaking action: `visible natural mouth movement synced to the spoken line`
3. Every shot that has voiceover must spell out the specific spoken line instead of writing only an abstract `Voiceover:`
4. A task that requires voiceover must not be written as a silent, mouth-less montage plus off-screen narration
5. If the current generation path cannot reliably achieve "visible person speaking + lip-sync", tell the user before generation that the current path is not suitable for a voiceover version, and ask whether to:
   - change to a visuals-only version without voiceover
   - change to the dedicated creation page and continue there

Minimum phrasing example for a voiceover task:

```text
The creator looks directly into the camera and speaks naturally with visible mouth movement synced to the line: "Okay wait, this is the one I've been using every morning."
```

Incorrect example:

```text
Voiceover: "Okay wait, this is the one..." while the creator silently smiles and never speaks on screen.
```

Subtitle contract:

- When the user explicitly requests subtitles, or Welcome selects `English voiceover + subtitles` / `Local language voiceover + subtitles` / a multilingual version, `subtitle_required=true` must be set; if `subtitle_language` is not specified separately, it follows `voiceover_language`.
- When `subtitle_required=true`, every spoken line must be paired with a subtitle sentence in the same language, and the Prompt must explicitly state the subtitle safe area and the line-by-line correspondence; English subtitles are uniformly written as `English subtitles matching each spoken line`, and "no subtitles / no extra text" must not be written at the same time.
- Before generating the script, storyboard, and Prompt, additionally retrieve `general/compliance/text_overlay_policies` for subtitle safe-area, readability, and compliance constraints; if it cannot be retrieved, this section's contract still stands and subtitles must not be silently cancelled.
- If the current generation model or tool cannot reliably produce accurate, properly formatted subtitles, you must clearly state this before creating the media task: this generation keeps the voiceover and the subtitle safe area, and accurate subtitles require a post-production pipeline; let the user choose to continue generating the voiceover base footage or to switch to a confirmed subtitle capability. Do not claim that subtitles have already been delivered.
- Only when the user explicitly chooses no subtitles is `subtitle_required=false` allowed, with "no subtitles" written in the final Prompt. "No voiceover" does not automatically mean "no subtitles".
