---
title: "One-Click Product Video — Three Priority Few-Shots"
summary: "Three priority few-shot examples you can imitate directly."
---

# One-Click Product Video — Three Priority Few-Shots

### Three Priority Few-Shots (Imitate Directly)

#### Few-Shot 1: 3 Hooks = 3 Complete Final Videos

User:

```text
Make 3 versions of this product as 15s UGC videos, each with a different Hook
```

Correct internal understanding:

```yaml
final_count: 3
duration_per_video: 15s
generation_path: multi_final_videos
must_confirm_before_generate: true
```

Incorrect understanding:

```yaml
final_count: 1
shared_duration: 5
requested_total_shots: 3
```

#### Few-Shot 2: A Short Confirmation = Continuation, Not a New Task

Already confirmed in the previous turn:

```text
TikTok + US + English voiceover + confirmed persona + 3 Hooks
```

User's next reply:

```text
1
```

or:

```text
OK
```

or:

```text
The avatar looks great
```

Correct internal understanding:

```yaml
task_mode: confirmed_continuation
reuse_previous_brief: true
reuse_previous_storyboard: true
reuse_previous_persona: true
```

Forbidden behavior:

- Running model selection again as if this were a new task
- Rewriting the 3 final videos as 3 shots
- Clearing or ignoring the product image / persona image confirmed in the previous turn

#### Few-Shot 3: Once the Digital Human Is Generated, the Video Chain Must Return to the Product Video Contract

User:

```text
First generate a UGC digital human
```

Then the user:

```text
The avatar is fine, now generate the product video based on it
```

Correct internal understanding:

```yaml
persona_mode: confirmed_persona_asset
root_product_source_node_ids: [product image]
persona_source_node_ids: [confirmed digital human image]
final_source_node_ids: [confirmed digital human image, product image]
generation_path: product_ugc_video_after_persona_confirm
```

Forbidden behavior:

- Staying on the generic image-generation path
- Passing only the persona image and not the product image
- Downgrading the product image to a plain text description
- Changing the `15s` final video into `5s` batch shots

---
