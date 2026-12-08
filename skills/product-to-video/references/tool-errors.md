---
title: "Generation Tool Errors and Plan Binding Handling"
summary: "source_from_step_ids binding, compound_generation_plan_mismatch, media_analysis_required, and confirmation-card auto-submit."
---

# Generation Tool Errors and Plan Binding Handling

## Plan Binding

If a plan tool has already been engaged in the current turn, and generation uses a directly uploaded product image as `source_node_ids`: do not write `source_from_step_ids: []` in the plan step. A directly uploaded source image is not `source_from_step_ids`; the actual source is passed only in `media_generate.source_node_ids`.

## compound_generation_plan_mismatch

- You must first correct the plan source binding. Do not resubmit the same parameters, and do not switch to `text_to_video`.
- If the message states that the plan only allows digital-human images while the current task is a product UGC video, keep the product image and rebuild the plan; do not change it to pass only the digital-human image.

## media_analysis_required

Following the returned message, analyze the corresponding `source_node_ids` once; when finished, retry generation with the original `category` / `source_node_ids` / `model_id` unchanged.

## Confirmation Card

After the user runs `/confirm` on the confirmation card, the runtime submits automatically; the LLM does not need to call the submit tool again.
