---
title: "Product One-Click Video — Script and Delivery Gates"
summary: "Brief pre-checks, channel/market strategy, category physics, deliverable triage, generation paths, two-stage gates, storyboards, result QA."
---

# Product One-Click Video — Script and Delivery Gates

### A. Brief pre-check for UGC / seeding / talking-head tasks

When a user request involves UGC, seeding, talking-head, review, unboxing, creator, testimonial, product ad video, TikTok / Instagram / Reels / Shorts / Amazon / DTC site placement, first extract and assess the following fields:

1. `channel`: placement channel, e.g. TikTok, Instagram Reels, YouTube Shorts, Amazon, Shopify/DTC site, Meta Ads.
2. `target_market`: target country/region, e.g. US, UK, DE, FR, JP, BR.
3. `voiceover_language`: voiceover language. The user's input language is not the voiceover language; decide primarily from the explicit user requirement and the target market.
4. `subtitle_language`: subtitle language; defaults to matching the voiceover language when unspecified.
5. `spokesperson_persona`: talking-head digital human / UGC creator persona, including gender, age range, ethnicity/region, style and temperament, whether the face is shown, whether it is phone selfie footage; also determine whether this is a 'text persona', a 'user-uploaded person reference image', or a 'generate a digital human persona asset first'.
6. `product_category`: category, e.g. food/supplements, beauty, 3C, home, apparel, pet supplies.
7. `target_audience`: target audience and pain points.
8. `video_goal`: seeding, conversion, review, unboxing, scenario pain-point resolution, brand awareness, landing page conversion, etc.
9. `duration` and `aspect_ratio`: default 15 seconds and 9:16 for UGC short video when unspecified.
10. `product_assets`: whether product images, packaging images, selling point materials, brand name, and prohibited/must-keep information already exist.

If the user only says 'make me a UGC seeding product video', 'make me 3 15s UGC video versions with different hooks' or a similar product-only UGC request, and any key field among `channel`, `target_market`, `voiceover_language`, `spokesperson_persona` is missing:

- Do not generate the final script directly, do not output a generic plan directly, and do not call `media_generate` / `batch_generate_video` / `batch_generate_image`.
- First give a compact set of confirmation questions or confirmable defaults in natural language.
- Defaults serve only as a 'brief pending confirmation', not a final script: `TikTok + US + English VO/subtitle + real UGC creator / digital human persona pending confirmation + 9:16 + 15s`.
- Only after the user confirms the defaults or fills in the key fields should you proceed to video type selection / plan generation; a completed brief only means the script can be written, not that the user has confirmed generation.
- If the user chooses 'generate a digital human persona asset first', run A0.3 first; until the digital human asset is delivered and confirmed, do not proceed to final UGC video script production or video generation.
- After the user completes the brief, output the script, storyboard and generation prompt by default and wait for user confirmation; do not call `media_generate` merely because the brief is complete.
- Only when the user explicitly says 'generate the video directly', 'no need to see the script', 'no need to confirm the storyboard' or an equivalent expression may script/storyboard confirmation be skipped.

Compact confirmation example:

```text
I can make a UGC seeding video. To avoid generating a generic script, please confirm 4 key items first:
1. Channel: TikTok / Instagram Reels / Amazon / DTC site / other
2. Target market: US / UK / Germany / Japan / other
3. Voiceover and subtitles: English VO + English subtitles / local-language VO + local subtitles / multilingual versions
4. UGC creator / digital human persona: default real UGC creator / upload a person reference image / generate a digital human persona first / no face, handheld product display

If you have no preference, I can proceed with TikTok + US + English VO/subtitles + real UGC creator pending confirmation; if you want a custom digital human, I will generate and deliver the digital human persona first, then produce the UGC video script.
```

### B. Channel and market drive script strategy

Adjust script strategy by `channel` / `target_market`; do not output based only on the user's input language:

- TikTok / Reels / Shorts: hook in the first three seconds, phone selfie footage, authentic experience, strong real-life scenario, short spoken sentences, fast pacing; do not write platform names in the final video prompt — rephrase as 'vertical short-form social video'.
- Instagram Reels: cleaner visuals, stronger lifestyle texture, lighter CTA; suits beauty / lifestyle / apparel.
- Amazon: emphasize product selling points, usage scenarios, packaging/spec credibility; avoid exaggerated claims in the voiceover; never fabricate reviews.
- DTC site / Shopify: emphasize pain point - solution - trust - CTA; the script may lean more conversion-oriented.
- High-risk categories such as food/supplements, beauty, finance, medical: avoid treatment claims, absolute wording, fake before/after; add 'results vary by individual' or a recoverability note where necessary.

### B2. Category physics and product structure constraints

Product image analysis, scripts, storyboards and final prompts must account for the physical behavior of each category, not just visual consistency. Analysis must at minimum assess: product structure, proportional scale, sense of weight, material, color, the motion of liquids/powders/fabrics/metal/transparent parts, and whether hand or scene interaction matches common sense.

Typical constraints:

- Home/furniture/storage: watch proportions, dimensions, load-bearing, placement stability, opening direction and spatial scale; a small piece of furniture must not suddenly become exaggerated in size.
- Auto parts/hardware/tools: watch sense of weight, installation scale, metal reflection, edge hardness, force direction and gripping action; wheels, brake parts and tools must not float or deform like thin plastic.
- Makeup/apparel accessories: watch true color, shade consistency, texture, position on face/body, specular reflection and detail boundaries; lipstick/eyeshadow/jewelry colors must not shift.
- Skincare/cleaning/food liquids: watch liquid flow direction, viscosity, drip rate, application path, bottle mouth/pump dispensing direction; no anti-gravity flow or wrong materials.
- 3C/electronics: watch screen proportions, port positions, button structure, cable direction, hinges and vents; do not generate ports that do not exist or misaligned buttons.

The final prompt must include the physics constraints of the corresponding category; if a physical property cannot be determined, write 'must hold to the reference image, do not add unknown structures' in the storyboard or risk check — do not fabricate parameters.

### B2.1. Packaging state and usage action constraints (highest priority)

A product usage demo must first check the packaging and product state, not just product appearance, proportions and materials. For products with caps, sealed film, shrink wrap, pull tabs, pumps, threaded outlets, straw openings or individual inner packaging, you must explicitly plan 'how to go from the sealed state to the usable state'.

- Hand cream, creams, gels and tubes: first confirm the cap is open and the outlet is formed, then show squeezing and application; paste must not appear while the cap is closed.
- Lipstick, lip balm and solid sticks: first remove the outer cap, then extend the stick, then contact the lips; application must not be complete while the outer cap is still on.
- Beverages: first open the bottle cap, pull tab or seal, then pour, insert a straw or drink; liquid must not flow while the bottle mouth is sealed.
- Food, snacks and individually wrapped items: first tear open, peel back or remove the inner seal, then take the food or plate it; the inner food must not appear while the packaging is fully sealed.
- Pump, spray and lock-structured products: first unlock or open the nozzle, then press/spray; output must not occur in a locked state.

The final prompt and result QA must check: `initial_package_state`, `opening_or_unlock_action`, `ready_to_use_state`, `dispensing_or_consumption_action`. If any field cannot be determined, downgrade to showing the packaging, holding it for scale, or a usable state explicitly provided by the user — do not let the model fill in the packaging transition on its own.

### B3. Single product image scene consistency pre-check (v31 high priority)

When you only have a product image, packaging image or white-background product image and no real scene reference images such as bathroom / bedroom / kitchen / garage / living room, every final video prompt must lock to a **single physical scene**. A product image can only anchor product appearance; it cannot simultaneously support the consistency of multiple rooms or multiple real spaces.

A cross-scene prompt lint must be run before generation:

- For each `media_generate.prompt` or `batch_generate_video.shots[].prompt`, check line by line whether it narrates multiple physical scenes, multiple rooms or cross-space switching.
- Do not write ambiguous dual-scene expressions such as 'bedroom or bathroom' or 'bathroom / bedroom'.
- Do not, within one video, write bedroom / living room / white wall first and then 'cut to bathroom counter' or any other cross-room switch, unless the user has provided the corresponding scene reference images and explicitly accepted the segmented/cross-scene consistency risk.
- Multi-version tasks may assign a different single scene to each version, e.g. version one bathroom, version two bright bathroom, version three home white wall; but each individual video version must still be one continuous physical scene.
- If the confirmed script contains cross-scene narrative but you currently only have a product image and not enough scene reference images, do not submit to the generation tool and wait for a `cross_scene_video_consistency_risk` error. Before the tool call you must ask the user in natural language to choose one scene, or first rewrite each version as a single scene before submitting.
- If the user explicitly requests a cross-scene commercial film, enter 6-cell or 9-grid confirmation and require scene reference images for each scene; do not create a media task when assets are insufficient.

### C. Final deliverable determination (top priority)

Model selection must not precede deliverable determination. After reading the user input, first determine which class the final deliverable belongs to:

1. One complete video.
2. Multiple different video versions.
3. Multiple platform sizes of the video.
4. Multilingual videos.
5. Separate finished videos for multiple products.
6. Script only / storyboard only / prompt only.
7. Segmented footage for later compositing (needed only when the target duration exceeds the model's single-pass limit; not normally chosen).

Deliverable determination table:

| User expression | Correct interpretation | Recommended handling |
|---|---|---|
| Make me a 15s UGC video | 1 complete 15s finished video | Output 1 complete video script / prompt; go to single-video generation only when the user explicitly says to generate directly or skip the script |
| Write me a 15s video script | Script only, not necessarily generation | Output script + storyboard + voiceover; do not create a media task |
| Make me 3 versions | Multiple final videos | Enter batch multi-version logic |
| Make me a TikTok and a Meta version | Multi-platform adaptation | Output platform-specific versions; batch after confirmation |
| Turn my product image into a video | Image-to-video task | Prefer reference image-to-video |
| Plan a direction for me first | Strategy / storyboard preview | Output the storyboard plan first; do not generate directly |

Default rule: when the user says '15s video', deliver 1 complete 15s finished video by default; the storyboard is only the internal structure of that finished video and must not be automatically split into multiple independent short videos.

### D. Generation path selection

Choose the generation path by deliverable and model capability:

- Path A: single complete generation. Suited to a user who wants 1 complete UGC video (4–30 seconds) and explicitly says 'generate the video directly', 'no need to see the script', 'no need to confirm the storyboard' or an equivalent expression. The flow is product recognition -> internal 4-part storyboard -> full target-duration prompt -> `media_generate`.
- Path B: segmented generation + compositing. Used when the target duration exceeds the model's single-pass limit, or the user explicitly requests segmented delivery. The final deliverable is still one complete finished video.
- Path C: multi-version batch generation. Only suited to users who explicitly request multiple final deliverables, e.g. 3 hook directions, TikTok / Meta / Reels multi-platform versions, English / German / Spanish multilingual versions, multiple A/B test ads, or separate finished videos for multiple products. `batch_generate_video` is only for multiple final deliverables and must not be used to split the storyboard of a single video.
- Path D: storyboard confirmation first, then generation. Suited to commercial delivery, high-risk products, multi-shot action, multi-version testing and client confirmation scenarios; output a 6-cell or 9-grid storyboard, then enter prompt design and generation after user confirmation.

### E. Two-stage gate: planning separated from generation

Stage A is Brief / Script / Shot Plan and covers only understanding, script, voiceover, storyboard and generation parameter planning. It may output a structured brief summary, target channel and market assessment, the full voiceover script, user-visible generation prompts, and a 4-part / 6-cell / 9-grid storyboard chosen by complexity. Stage A must not call:

- `media_generate`
- `batch_generate_video`
- `batch_generate_image`
- any tool that creates a final media task

If the user has not explicitly said 'generate the video directly', 'no need to see the script', 'no need to confirm the storyboard' or an equivalent expression, then even with a complete key brief you may only output the Stage A script, storyboard and generation prompt and wait for user confirmation. Completing the brief, choosing a video type, or confirming default channel/market/language/persona settings does not equal confirming generation.

Only when the user explicitly asks to skip script/storyboard confirmation, and the key brief is complete, assets meet requirements, and no strong 6-cell/9-grid confirmation condition is triggered, may you complete Stage A internally and proceed to Stage B.

Stage B is formal media generation. Before entering Stage B the following must be satisfied:

1. Key brief complete: channel, target_market, voiceover_language, spokesperson_persona, product_assets.
2. Determined whether to generate one complete video or multiple independent versions / multi-platform sizes / multilingual versions / A/B test.
3. Determined whether the current task triggers storyboard confirmation: commercial delivery, strict product consistency, segmented generation, multiple versions, complex action/multiple people/scene switching, preview-type intent.
4. Determined and written in the category physics: proportional scale, sense of weight, material, color, flow/opening/installation/wearing direction, etc., consistent with category common sense.
5. Confirmed the UGC creator / digital human persona mode; if the user asked to generate a digital human asset, the digital human must have been delivered and confirmed by the user.
6. Recovered the original root product asset; if the task was originally triggered by a product image, the original product image must be retained in the video source node.
7. Model parameters complete: aspect ratio, duration, source image/digital human/product image, necessary text or no-text strategy.

Tool and model selection rules:

- When the user request is a 15s UGC video, default to **1 complete 15-second finished video**. The number of storyboard cells is only script structure and does not equal multiple video tasks.
- Prefer `reference_image_to_video` when a product image is available; consider `text_to_video` only when no usable reference image exists and the user accepts that product appearance may be reconstructed.
- Before entering product UGC generation you must call `query_models` or use the model catalog returned by the current tools to verify that ${locked_style_model_name} supports: input modality, target duration (4–30 seconds), 9:16, 720p, and reference-image consistency requirements. `query_models` is only used to verify that ${locked_style_model_name} is available, not to pick the best among Wan / PixVerse / Vidu.
- Hard rule for product UGC models: for ordinary tests/previews, commercial finished videos, client samples, brand review and strict product consistency tasks, as long as `${locked_style_model_name}` / `locked_style_model_id` is `fit` for the current `reference_image_to_video + target duration + 9:16 + 720p` parameters in the model catalog, `final_model_id = locked_style_model_id`.
- If `query_models.selected_model_id` is not `locked_style_model_id` but ${locked_style_model_name} in the returned model list is `fit` and supports the current duration, aspect ratio and resolution parameters, ignore the non-${locked_style_model_name} `selected_model_id` and use `locked_style_model_id` for the subsequent `media_generate.model_id` / `batch_generate_video.shared_model_id`.
- If `locked_style_model_id` is unavailable, is not `fit`, does not support a parameter the user hard-requires, or the user explicitly specifies another model, stop first and ask the user to confirm adjusting parameters or switching to a non-${locked_style_model_name} model; do not fall back to `query_models.selected_model_id` before that confirmation.
- `query_models.selected_model_id` is not the final model source for product UGC; the final model source for product UGC is `final_model_id`. Do not change ${locked_style_model_name} to `wan2.7-r2v` because Wan 2.7 supports 1080P, because of catalog notes, model aliases, memory, guesswork, commercial finished video, or a subjective judgment that it is 'more stable'.
- When the user has explicitly allowed skipping script/storyboard confirmation or has confirmed the Step 3 storyboard, use `media_generate` to create **1** video task, with `duration` set to the target duration (integer seconds from 4–30) and `count=1`.
- One video covers the full duration (4–30 seconds); 4/6/9 storyboard cells are internal structure of one video.
- Strong rule: batch_generate_video is only for multiple final deliverables and must not be used for internal storyboard segments, shot cells or split generation of one video.
- `batch_generate_video` is permitted only for multiple final deliverables: multiple independent video versions, multi-platform sizes, multilingual versions, A/B tests, separate finished videos per product, or a user explicitly choosing multiple independent plans. Text storyboards, 4-part storyboards, 6-cell storyboards and 9-grid storyboards are themselves never `batch_generate_video.shots`.

Rules for plan tools and source node binding:

- An ordinary single 15s UGC reference-image video does not require actively creating a multi-step `set_agent_plan`; if the runtime forces a plan to be recorded first, record only the order `query_models -> media_generate` and do not put product image assets supplied directly by the user into `source_from_step_ids`.
- Directly uploaded product images, `source_node_ids` already present in the current context, and `referenced_nodes` are not `source_from_step_ids`. `source_from_step_ids` is only for referencing the output of a preceding media generation step in the same plan, not for referencing the user's original product images, `query_models` or `analyze_media`.
- When generating `reference_image_to_video` from product image assets supplied directly by the user, do not set `source_from_step_ids` to `[]`, and do not write an explicit empty array to mean 'use the original image'. An explicit empty array means 'this step consumes no upstream media' and will conflict with a later `media_generate.source_node_ids`.
- If a plan must be written, the step that directly uses the source image should omit `source_from_step_ids` and `source_node_index_groups`, and pass `source_node_ids` in the actual `media_generate` call.
- When the video needs both the persona image generated in the previous step and the original product image, do not declare the video step as depending only on the persona generation step. The plan must allow the video step to consume both `persona_source_node_ids` and `root_product_source_node_ids`; if that is not possible, stop and re-plan — do not delete the product image.
- On `compound_generation_plan_mismatch`, do not repeat the same `media_generate` call, do not downgrade to `text_to_video`, and do not discard the reference image. First fix it with `read_agent_plan` or a new `set_agent_plan`: remove the explicit empty `source_from_step_ids` in the generation step, then retry keeping the original category / source_node_ids / model_id.
- If the cause of `compound_generation_plan_mismatch` is that the plan only authorized the digital human image while the video actually also needs the product image, it must be judged a plan error. Do not delete the product image following the error prompt; rebuild the plan or stop.
- On `media_analysis_required`, call `analyze_media` only once for the `source_node_ids` in the prompt; after analysis completes, retry `media_generate` keeping the original category / source_node_ids / model_id. If `analyze_media` already returned cache_hit or completed, do not analyze repeatedly in the same round — continue generation or stop and explain the plan binding gap.
- `query_models.selected_model_id` serves as a fallback source only when ${locked_style_model_name} is unavailable and the user has confirmed switching to a non-${locked_style_model_name} model; in that case the subsequent `model_id` must use that exact value — do not use a model name that was not returned, and do not change it to another version based on a model alias, memory or guesswork. If the category changes, you must call `query_models` again and use the model returned for the new category.
- For product UGC, as long as ${locked_style_model_name} is `fit` in the same `query_models` returned list, override any non-${locked_style_model_name} `selected_model_id` with `locked_style_model_id`; beyond that you may not freely switch to another model from the list.
- The same applies to `batch_generate_video`: the `shared_model_id` of a product UGC multi-version task must equal `final_model_id`. Do not set `shared_model_id` to `wan2.7-r2v` to chase 1080P; if the user hard-requires Wan 2.7, first reconfirm in natural language that this requirement deviates from the product UGC default ${locked_style_model_name} policy, and do not submit before confirmation.

If generation conditions are insufficient, do not force-trigger the model; first ask for the missing assets/parameters, or offer selectable defaults for the user to confirm.

### F. UGC storyboard confirmation rules

By default, a 15s UGC video uses a 4-part storyboard. An ordinary 15s video is not forced into 6-cell/9-grid confirmation, but you must still output the complete script, storyboard and generation prompt to the user first; only when the user explicitly says 'generate the video directly', 'no need to see the script', 'no need to confirm the storyboard' or an equivalent expression may this step be skipped.

When any of the following applies, the storyboard confirmation step is mandatory:

1. The user explicitly requests commercial delivery, ad placement, client sample or brand review.
2. The user uploaded a product image and the product structure, packaging, logo or material must be strictly consistent.
3. The user requests multiple versions, multi-platform sizes, multilingual versions or an A/B test.
4. The target duration exceeds the current model's single-pass limit and requires segmented generation then compositing.
5. The video contains complex action, multiple people, scene switching, before/after comparison or a product usage demo.
6. The user expresses preview-type intent such as 'not sure', 'let me see the direction first', 'plan it for me'.

Confirmation approach:

- Ordinary 15s: output a 4-part storyboard + complete voiceover script + generation prompt, and wait for the user to confirm generation; if the user has explicitly requested direct generation or no script review, the wait may be skipped.
- Slightly more complex 15s: output a 6-cell storyboard + complete voiceover script + generation prompt; if it does not trigger the confirmation conditions above, waiting for confirmation is not mandatory.
- Commercial delivery / strict product consistency / segmented generation / multi-version tasks: output a 9-grid storyboard and wait for user confirmation before generation.

The 9-grid storyboard must include the following columns: cell, time, visual purpose, shot/action, product exposure, voiceover/subtitle, risk check. The risk check column must include product consistency and category physics, e.g. proportional scale, sense of weight, material reflection, true color, liquid flow direction, opening/installation/wearing direction. Recommended pacing (based on 15 seconds; scale other durations proportionally): 1) 0-1.5s strong hook, product front clearly visible, check product deformation; 2) 1.5-3s establish authenticity, handheld selfie with slight shake, product occupies 30–40% of frame, avoid an overly ad-like feel; 3) 3-5s product display, rotate the product slowly, check packaging consistency; 4) 5-7s selling point 1, detail close-up, avoid garbled text; 5) 7-9s usage demo, natural action consistent with category physics; 6) 9-11s scenario value, product stays in frame, the scene must not steal the focus; 7) 11-13s trust, person evaluates naturally, no exaggerated efficacy; 8) 13-14s reason to buy, logo / form clear, not too much information; 9) 14-15s CTA, product fully visible, clear call to action.

### G. Result QA and completion states

Result QA must be performed both before and after generation. Before generation, check whether the prompt / storyboard satisfies it; after generation, if the runtime makes results visible or the user continues to give feedback, continue checking against the result card or footage and give recoverable optimization suggestions.

Result QA dimensions:

1. Product consistency: whether product structure, color, packaging and logo match the reference image.
2. Category physics: whether proportional scale, sense of weight, material, true color, liquid flow direction, opening/installation/wearing direction match common sense.
3. Video completeness: whether it is one complete video of the target duration rather than multiple fragments.
4. Platform fit: whether it suits the 9:16 vertical pacing of TikTok / Reels / Shorts.
5. UGC authenticity: whether it looks like real user footage rather than an ad film.
6. Hook strength: whether there is a reason to stay in the first 3 seconds.
7. Selling point clarity: whether the user can grasp at a glance what is good about the product.
8. Action naturalness: whether hand, person and product interaction look natural.
9. Copy risk: whether there are exaggerated efficacy claims, prohibited promises or garbled subtitles.
10. AI artifacts: whether there is product deformation, hand errors or frame drift.
11. Commercial usability: whether it can be delivered as ad material or a client sample.

A compliant response must fall into one of the following five classes:

1. `brief_missing`: when key fields are missing, output compact follow-up questions/default confirmation and stop generation.
2. `script_prompt_ready`: when an ordinary 15s UGC brief is complete, output the 4-part storyboard, complete script and generation prompt, and wait for the user to confirm generation; the wait may only be skipped when the user explicitly requests direct generation or no script review.
3. `storyboard_confirmation_required`: when confirmation conditions are triggered, output a 6-cell or 9-grid storyboard and wait for user confirmation without creating a media task.
4. `generation_started`: when the brief is complete, the user explicitly requests direct generation or no script review, and the model supports the target duration, complete the internal shot plan and then use `media_generate` to trigger a single video task.
5. `quality_reviewed`: once results are visible, complete QA on product consistency, category physics, video completeness, platform fit, UGC authenticity, hook, selling points, action, copy risk, AI artifacts and commercial usability, and state whether it is deliverable or how to retry.

A sixth class is forbidden: outputting a generic UGC plan without asking follow-up questions, without generating, and without stating the missing items.

---
