---
title: "Viral Video Replication Incremental Rules (Seedance 2.5)"
summary: "Incremental rules for replicating reference videos: one 4–30 second generation by default, no segmenting"
---

# Viral Video Replication Incremental Rules v2

Applies to reference video replication, product subject replacement, video continuation, and local fixes.

## 0. Single-Clip Generation

Seedance 2.5 / 2.5 Flash supports 4–30 seconds per clip. Complete the replication in a single generation, with the duration aligned to the reference video.

If the reference video exceeds 30 seconds, first explain the single-clip limit to the user and let the user choose which segment to keep.

## 1. Allocate a Fidelity Budget Within a Single Clip

30 seconds does not mean everything fits:

- Assign each video exactly one primary goal: subject/product identity fidelity, action intensity, or scene density (pick one of the three).
- Assign at most one secondary goal; actively simplify all other dimensions.
- For product ads, default to prioritizing product identity and geometric structure first, then preserving one core action or camera rhythm from the reference video. Crowds, weather, complex set dressing, and legible text should be simplified or left to post-production.
- Authoritative assets such as original product images and person images are responsible for stabilizing identity. Do not rely on generated output to maintain an immutable identity over time.
- When the goal exceeds what a single video can carry, compress the secondary dimensions first.

## 2. Define a Single Responsibility for Each Reference Asset

- Product image / person image: controls subject identity, appearance, clothing, product geometry, or packaging structure.
- Reference video: controls action, camera movement, rhythm, blocking, or timing. By default it does not transfer person identity, clothing, scene, Logo, or voice.
- Audio: controls rhythm, mood, or speech pace. By default it does not copy a specific voice identity or protected music.
- Give each asset only one primary responsibility, and always state both what to transfer and what to ignore. When asset responsibilities conflict, the original identity asset controls the immutable design, and the action reference controls the action/camera portions that are allowed to transfer.

## 3. Control Event Density Within a Single Clip

- A single video may contain multiple shot segments, but each segment advances only one visible event and reaches one clear end state.
- Events that have already happened must not be repeated; the current segment executes only its own action; later events are reserved for later segments.
- When multiple locations, multiple major actions, multi-turn dialogue, complex physical contact, product proof, and a final hero shot all appear together, first reduce goals or compress secondary content.
- Story background is used only to guide performance, mood, and rhythm. Every segment must have a clear physical handoff state.

## 4. Continuation Rules When Splitting Is Truly Necessary

- Only an accepted clip or an accepted end frame may serve as the basis for continuation. Rejected generation results do not enter later continuity.
- When a full clip is available, read the actual action, camera movement, character positions, prop states, and audio phase directly. When only an end frame is available, read the visible state, and supplement what the end frame cannot express: motion direction, camera movement phase, and audio phase.
- The actually observed end state takes precedence over the original plan. Subsequent prompts start from the actual end state.
- A seamless continuation within the same shot preserves motion direction, composition, lighting phase, and prop states. A cross-scene continuation is treated as an intentional cut, and identity is recalibrated using the original subject assets.

## 5. Fixes Follow the Single-Variable Rule

- Change only one item per fix: one prompt constraint, one random seed, one generation mode, or one reference asset.
- Changing the seed with the same prompt tests whether the issue was sampling chance. Keeping the same seed and changing only one constraint tests whether that constraint is effective.
- If the same problem appears twice in a row, classify it as systematic and rewrite the prompt or adjust the shot segments.
- When composition and timing are correct and only a single layer is wrong, prefer local editing. Color, subtitles, audio mixing, cropping, and a few unstable first/last frames are better handled in post-production.
