---
title: "Parameter Guide — Video Generation Mode Selection"
summary: "No reference image → text_to_video; scene must change → reference_image_to_video; scene unchanged → image_to_video."
---

# Parameter Guide — Video Generation Mode Selection

## 3. Video Mode Selection

### 3.1 Comparison of the Four Modes

| Mode | Role of the input image | When to use |
|------|-----------|---------|
| text_to_video | None | No reference image; new creation |
| **image_to_video** | **Becomes frame 1** | Make a static image "move" |
| **reference_image_to_video** | **Visual reference** | Keep the subject's look, change the scene |
| first_last_frame_to_video | Becomes the first and end frames | Connect two shots |

### 3.2 Quick Decision

```
Is there a reference image?
- No → text_to_video
- Yes → Does the scene need to change?
  - No → image_to_video (animate the image)
  - Yes → reference_image_to_video (new scene, same subject look)
```

**image_to_video**: the input image = frame 1 of the video; the scene / composition / angle **cannot change**; the video can only "move" on top of the original image.
- Use for: animating static photos, product showcase animation, shot continuation (previous shot's end frame → next shot's first frame)
- Limitation: cannot change the scene, angle, or composition

**reference_image_to_video**: the input image ≠ frame 1 of the video; it serves as a **visual reference** that preserves the subject's appearance while the scene / action **can change completely**.
- Use for: a character performing different actions, a product in different environments, IP character continuity, style consistency

### 3.3 reference_strength Tiers

| Need | Recommended value | Notes |
|------|--------|------|
| High consistency (human face) | 0.85-0.95 | Strictly preserve appearance |
| Medium consistency (product / scene) | 0.75-0.85 | Balance consistency and flexibility |
| Style reference | 0.60-0.75 | Preserve style, allow variation |

> Ranges are subject to the tool schema.

### 3.4 Common Mistakes

**❌ Misusing image_to_video**: you want to change the scene but use first-frame mode → frame 1 is the old scene while the prompt asks for a new scene, producing a contradiction. To change the scene you must use reference_image_to_video.

**❌ Extreme reference_strength**: 0.95+ is too strict to generate a new scene; 0.60 or below gives insufficient consistency. Set tiers according to the table above.
