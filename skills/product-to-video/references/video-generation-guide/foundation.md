---
title: "Video Foundation Core Rules v1.0"
summary: "Determine image-to-video vs text-to-video, single-shot vs multi-shot, moving subject vs moving camera, and keep one primary motion."
---

# Video Foundation Core Rules v1.0

## Purpose

Universal rules applied to every image-to-video task.

## Rule 1 --- Understand the task first

- Identify: image-to-video or text-to-video.
- Identify: single-shot or multi-shot.
- Identify: moving subject or moving camera.
- Keep only one primary motion.

## Rule 2 --- Lock the reference

Always preserve: - identity - geometry - proportions - materials - colors - logos - text - relative spatial layout

## Rule 3 --- Prefer camera movement

If the product is static: - move camera - keep subject still

Avoid unnecessary object motion.

## Rule 4 --- Keep prompts modular

Output order: 1. Style 2. Reference Lock 3. Scene 4. Camera 5. Subject Action 6. Lighting 7. Constraints

## Rule 5 --- Continuity

Maintain: - scale - perspective - lighting - reflections - composition - timing

## Rule 6 --- Negative defaults

- No hallucination
- No duplicated objects
- No logo mutation
- No geometry deformation
- No random zoom
- No flicker
- No unwanted cuts
