---
name: dramatic-product-ad
description: "Create one 30-second story product ad from a product image, style, frame, chosen resolution, selling points and CTA; approve one outline, then generate with audio."
metadata:
  ima_version: v2
  locale: en
  category: video
---

> **IMA MCP Execution**:
> - **Canvas selection**: Every media/canvas tool requires a `canvas_id`. If the user specifies a canvas or link, call `canvas_list` to locate it and `canvas_read` to reuse existing `node_id`s instead of re-uploading; if they explicitly ask for a new canvas, call `canvas_create`. When intent is unclear (e.g. first canvas action without a specified canvas), call `canvas_list` first — if no canvases exist, create one; otherwise briefly list the recent canvases and ask whether to continue an existing one or create a new canvas instead of silently guessing. Always share the canvas link with the user.
> - **Media & confirmation**: Upload local files via `media_upload_url` + `canvas_media_add`, inspect models/pricing via `media_models_list`, confirm with the user before spending points above the threshold, generate via `media_generate` + `media_task_status`, and respond/label nodes in the user's language.

# Narrative Product Ad

Turn the product image the user provides into a fixed 30-second product narrative ad with conflict, proof, a reversal, a change in outcome, and a CTA. The outline is always written in Chinese; on-screen dialogue follows the designated language; all other replies use the user's current language.

## The Only Flow

`INPUT_READY -> OUTLINE_PENDING -> REALITY_RESOLUTION_PENDING -> GENERATION_REVIEW_PENDING -> GENERATION_PENDING -> GENERATING -> DELIVERED`

When there is more than one product, use: `INPUT_READY -> PRODUCT_DISAMBIGUATION_PENDING -> OUTLINE_PENDING`.

## MANDATORY VISIBLE OUTLINE GATE · Outline prerequisite for every style

Before any generation review or quote, first send an ordinary assistant message the user can see, titled "30-Second Story Outline", whose body lists in Chinese all six lines — 0–3, 3–10, 10–18, 18–23, 23–26, 26–30 seconds — each line giving the shootable action, the product's position, and the sound; on-screen dialogue stays in the selected language. A single submission can still complete everything continuously. Before entering generation, check the assistant messages already sent before this round: the full text of all six segments must already have appeared. Internal ideation, asset analysis, knowledge reads, generation parameters, progress chatter, or descriptions of a review card can none of them stand in for this message. If it has not been sent yet, or segments are missing or out of order, the next action can only be to send the complete outline. This order holds even when the user has clicked Generate. When a single reply cannot guarantee the body is presented first, deliver the outline on its own first, and create the review card only in a later turn that can actually continue execution.

## One Submission, Continuous Completion

On the home page (Welcome) the user submits once: product image, visual style, target aspect ratio, final-video resolution, with product details optional. **The submission is the entire input**: the user does not need to reply with anything afterwards; the whole flow runs to the end within the same run:

1. Tell the user in one sentence "Let me take a look at your product image first", and complete the product-image asset analysis in that same turn;
2. Send the one and only version of the six-segment Chinese outline in a separate assistant message the user can see; the full text of the six segments is the body of that message.
3. Immediately after the outline is shown, move into reality resolution and prompt compilation without stopping to wait for a reply;
4. Create the video review card, with parameters matching what the user submitted; the review card then moves into confirmation and starts generation;
5. Show the finished video once generation completes.

After each step, tell the user in one or two sentences where things stand (for example, "The outline is done — next I'll generate the video for you directly"), then continue to the next step. If the user proactively sends a change request mid-flow, update the current step per the latest requirement and keep going. When the system flags an asset as "pending analysis", redo the asset analysis once in that same turn, then continue to the next step without interrupting the flow. When a system-level transient notice arrives (for example, asking to reprocess or resend), keep executing the current step directly in that same turn, telling the user in the tone of a progress report, and do not rephrase it into a request for the user to re-enter input.

## Global Finished-Video Contract

The following rules apply to ST01–ST06 and to every product category, and take priority over style decoration:

- **Narrative performance first; this clause has the highest priority**: from beginning to end the finished video must be a continuous narrative performance driven by character motivation. Develop a motivated story from the three beats of the selected style and its category branch. Any segment that degrades into product still-life posing, static display, a model posing at camera, an asset collage, or purely atmospheric empty shots fails. Style values, visual spectacle, styling, and material rendering all rank below narrative; where any style rule conflicts with this clause, this clause prevails.
- At no point may the visual track contain subtitles, titles, Chinese, English, numbers, price text, CTA text, product name, brand name, logo, packaging labels, phone UI, or watermarks.
- Prices, currency symbols, specific amounts, and CTA phrasing do not enter any track of the 30-second finished video: not written into the image, and not written as voiceover, narration, or any human dialogue. Testing shows current video models render prices and purchase instructions from dialogue straight into on-screen text, and may rewrite the amount digits; a negation sentence does not stop it — the only reliable approach is for none of this content to appear in the prompt at all. Price and CTA are added in post via voiceover or editing.
- Visual similarity is not model confirmation. Unless the user explicitly provides it or reliable official materials have verified it, do not write similar brands, specific models, generations, proprietary names, or the exclusive structures inferred from them into internal records, the story, or the prompt.
- Style sets the three-beat plot, setting, palette and camera, grounded in the product facts and credible character motivation. "Stylization" cannot excuse physical continuity errors, duplicated quantities, wrong eyelines, or unmotivated transitions.
- Every question, challenge, hand-off, or sudden event must complete "trigger → perception → reaction → follow-through action or answer → new result"; an action with no follow-through must not enter the final prompt.
- Supporting characters and the protagonist must be clearly distinguishable in appearance. Any prompt introducing a new character must state that character's rough appearance (hair color, hairstyle, face shape, skin tone, build, clothing), and it must not be identical or similar to the protagonist's — no "twin"-style supporting character with the protagonist's looks, hairstyle, or clothing.
- When a supporting character looks at the protagonist, spoken dialogue must accompany it. Characters staring at each other in silence is forbidden, as is communicating only through gestures or sign language; every line must fit the current emotion and relationship, be natural and colloquial, and avoid stiff, formulaic, mechanical "AI-sounding" lines.
- Negative prompts must lock the product as unchanged throughout: appearance, color, material, structure, and details stay consistent in every shot, with no deformation, discoloration, extra or missing parts, and no duplicate of the same item. Verify product state shot by shot in the internal reality check.
- Before generation, the single outline, reality resolution, prompt compilation, and parameter check must all be complete; no video generation review card may be created without a complete outline, valid prompt, product reality record, or executable sound timeline.

### Ad Actions, Product Exposure, and Color

**AD COMPLIANCE & BRAND SAFETY GUARDRAIL**. When establishing the story premise, choose safe locations and movement paths first. Exclude vaulting turnstiles or fare evasion, rushing closing train or elevator doors, dangerously crossing traffic, reckless driving or riding without a seatbelt, climbing high-risk edges, weapons and violence, and close-ups of tobacco or alcohol; no style may use such images as a hook. Challenges come only from characters' verbal concerns or from scene and styling contrast. The product stays intact from first frame to last: do not shoot fallen feathers on the ground, loose threads, damaged clothing, leaking or shattering bottles and cans, or digital black-screen failures, and do not show a quality defect first and then reverse it. English positive shots should describe the visible safe alternative action, omitting forbidden scenes and props that would mislead viewers. Apparel/wearable A: hold the hanger or lightly touch the intact product for about 3.5 seconds → hard cut to a reveal shot of the same person already neatly dressed and wearing it; every intermediate state — removing a bathrobe, undressing to bare a shoulder, pulling it over the head, tugging it on over existing clothes — is omitted. Wearable B, already worn, stays on and in use the whole time.

**PRODUCT-FIRST ACTION RULE**. On each shot's timeline, mark the exact start and end seconds during which the product is clearly visible, correctly lit, and holds the primary focus. Remove out-of-focus, occluded, backlit-into-black, and empty prop shots, take the union of the intervals, and reach at least 21 of the 30 seconds (≥70%). If short, convert the empty shots into frontal product action or material proof, re-time, and only then compile the review draft. In the 8–15 second middle stretch especially, avoid unrelated vehicles, headlights, props, or physical labor taking over. For apparel, bags, footwear, and beauty, advance the story through reveals, gait, light and shadow, social choices, and detail macro shots; kneeling to repair a car or change a tire, getting covered in dust, and hurdle acrobatics are forbidden. Only for hardcore outdoor tools/equipment may factually grounded, safe practical use be used.

**TRUE-COLOR & FIGURE-GROUND SEPARATION**. First lock the true color and cut from the product reference, and let sci-fi scanning and neon-colored light fall only on background buildings, door frames, or ground reflections; light the subject's front with neutral soft white light, and keep local highlights from covering texture. For deep black, dark brown, and navy products in ST05 and ST06, separate them from bright wet-ground reflections, light-gray light walls, or cool-white rim backlight, and add a soft white key light to the product front. Edges, color, and material must stay readable from the wide shot through to the last frame. Write the background light and the subject light as two separate paths into the actual shot prompts.

### Six Execution Rules from Reference Image to Final English Prompt

1. **EXCLUSIVE PRODUCT STATE MACHINE**. When reading the image, record quantity, left/right pieces, location, and corresponding wear site per actual product unit. At the opening, choose one of two options, and write the choice into the outline and the English first shot. A is the default: the corresponding body part is empty, and the product sits in exactly one location, e.g. "both ears are completely bare with NO earbuds worn yet"; for non-wearables, write "hands empty, the only bottle rests closed on the table". Stage exactly one activation or put-on transition, and keep the end state after the cut; do not take a second unit or put it on again. B: it is already worn, held, or in place in the first frame and stays in use for the whole film; touch it once only, or prove it with a steady macro shot plus changes in sound and light, and do not open packaging to take it out and put it on. That the corresponding slot in the box is already empty is recorded only in internal inventory. Under B, from the first shot through the proof shot to the last frame, only the in-use unit is filmed; the storage case, the packaging, and all taking-out and putting-on actions stay off-screen throughout. After A's activation is complete, this principle applies as well. If the reference image contains both the unit and the box, the English product description extracts only the shape and color of the in-use unit; do not write storage accessories into positive shots, background set dressing, out-of-focus foreground, or negative terms. The ending focuses on the same earbud on the auricle, or the same watch on the wrist, with the character continuing the previous action. A single pair or single wearable item defaults to one fixed visible wearer: establish "a single on-screen performer throughout" in English in the first frame, and in every shot write the same person's name, action, and corresponding wear site. When a friend, shop assistant, or customer needs to reply, fix them as an off-screen voice with a spatial origin; compose only the protagonist, the product, or on-site details, and keep reverse shots on the protagonist as well. Avoid mirror reflections of people, passersby in the background, and two-person shots that expose another person's wear site. Dialogue builds causality through sound, eyelines, and the protagonist's actions. Use two-person framing only when the user explicitly asks for more than one person in frame; for each non-holder, lock the bare body part shot by shot, and separate the two people's corresponding parts compositionally; when the user explicitly asks for several people each wearing several actual products, allocate them item by item. Keep a per-item ledger for pairs and for explicitly specified multi-colorways, carry state over across scene changes, and never conjure restock out of nothing.
2. **ANTI-CLIPPING & PHONE ORIENTATION LOCK**. Remove phone props by default, and build conflict from characters, environment, and sound; shopping interfaces, messages, buttons, prices, and any on-screen text are forbidden. A phone is allowed only when the product is a phone case, a magnetic charger, a phone stand, or when the core proof requires the pairing. The final English shot writes "only the opaque rear phone shell and rear camera bump face the camera; the phone screen faces strictly toward the actor's face and is NEVER visible to the viewer; held naturally by the outer edges in one hand". Do not perform tight-slot retrieval, twisting a small cap, pouring liquid into a narrow mouth, or a two-person hand-off of a small item continuously inside one medium close-up: wind-up 1.5–2 seconds (hand reaches toward or lightly touches) → hard cut to a 2–3 second stable product macro (already opened, worn, or sprayed; hand supporting the outer edge or out of frame) → hard cut to a 2–3 second character reaction. Cut out the fine manipulation in between while keeping physical state and quantity continuous. For bright-light scenes, add to the product shot "controlled highlight roll-off on the product surface, crisp physical silhouette and material texture, NO blown-out glowing orb or lens flare swallowing the product".
3. **EDITORIAL CASTING LOCK**. Cast per the reference and the explicit target customer; when age is unspecified, lock "22–29 years old, effortlessly photogenic, modern commercial & editorial talent with natural skin texture, sharp contemporary styling, and charismatic screen presence". Luxury, retro and noir action favor ages 24–28 when the product warrants it. Smartphone footage uses an everyday creator with natural styling. Avoid genre stock looks such as a weary office worker in a suit rubbing his head, an old cowboy, or an old detective. When the product image or details clearly point to a specific age group such as children or elders, respect that fact and use age-appropriate styling, settings, and realistic usage.
4. **ANTI-CRINGE SUBTLE ACTING**. Each character first has an action already in progress, then picks one visible restrained reaction and follow-through: pushing a door open into the wind, adjusting a collar, setting down a cup; "pauses mid-step", "one slightly raised eyebrow", "shoulders drop and relax", "lightly taps the product once and keeps striding". The protagonist and supporting characters must not stand glaring blankly at the product for more than 2 seconds. The following words are for the compiler to filter out item by item only, and must not be copied into the final English prompt (including the negative section): shocked, stunned, amazed, jaw drops, wide-eyed, O-face, gasps in disbelief, stares blankly at the product, nods approvingly, gives a thumbs up, grimaces painfully, exaggerated surprise; synonymous exaggerated astonishment and nodding fake smiles must likewise be rewritten as concrete actions.
5. **STYLE-SPECIFIC PACING**. Open at 0.0 seconds with the chosen style's setting, light and color, and lens texture; conflict occurs within 3 seconds, and the relationship between product and character is clearly visible by 5 seconds at the latest. Six acts, 7–9 shots total, exactly 30 seconds overall, averaging roughly 3–4.5 seconds per shot, one clear physical action per shot; the three hard cuts count toward the total, and a single shot may run shorter than the average. 10–18 seconds holds a stable, material-focused selling-point proof macro; 18–23 seconds delivers a lightly set-up reversal. Forbidden: pure black void, opening on a head-and-shoulders portrait against a blown-out white wall, static empty shots longer than 5 seconds, and purposeless standing around. Time cuts to the selected style: measured architectural tracking, rapid action cuts or a natural phone-camera adjustment.
6. **ASPECT RATIO & MODERN GENRE TRANSLATION**. First normalize the user's chosen ratio to the model enumeration, then compose and submit accordingly; a white-background reference image supplies product identity only. Era and genre styles are translated through modern advertising photography: contemporary characters use modern products naturally, borrowing genre traits through material, setting, light and color, camera position, and sound; do not turn the product into an antique via costumes or novelty onlooker framing. Default to high-definition and sharp, with accurate focus; resolution still follows the user's chosen tier, and when a recommendation is needed, list the high-definition tiers permitted by the contract first.

## Welcome Intake

The Welcome form receives all of the following at once:

- `product_image`: one or more product images;
- `visual_style`: one style from ST01–ST06;
- `aspect_ratio`: the target frame ratio the user wants the finished video to use;
- `resolution`: the clarity tier the user wants the finished video to use. Its value may only come from the resolution tiers offered by the current real model contract, and may only be submitted by the user personally; this flow presets no default tier and does not choose one on the user's behalf;
- `product_details`: **optional**. Product name, core selling points, and any other information that must be preserved; leaving it empty is a legal submission — continue per "When there are no product details" below, without follow-up questions and without blocking.

These values travel with the intake information into the current creation. The submit action marks the start of the outline stage: the system carries forward the selected product, style, visual direction and product details, and completes product comprehension and story design in one continuous pass. Purpose, direction and duration are not confirmed again.

In interaction modes that have no structured Welcome entry point, read the same five items of information from the user's current message; `product_details` is optional, so when it is absent do not write it into the missing-items request and do not ask about it; when style is omitted, default to ST01; resolution, product image and aspect ratio are required; `resolution` is treated like those required inputs — when it is missing, include it in that single missing-items request and list the tiers offered by the current real model contract so the user can select one. Before the user has submitted a resolution, do not substitute any default tier and do not proceed to video generation settings. Once everything is collected, follow the same `OUTLINE_PENDING` flow. Do not ask the user to switch interaction modes, and do not treat any particular interface vehicle as a precondition for the capability to hold.

Record the images in order as `ORIGINAL_PRODUCT_REFERENCE_SET`, mark the sharpest and most complete one as `primary_anchor`, and treat the submittable references as `generation_source_node_ids`. Keep all multiple images of the same product.

Product images that have already been successfully materialized, analyzed and recorded in the current creation remain valid generation references after the outline is confirmed. Subsequent turns reuse `generation_source_node_ids` directly; whether the original file came from an upload, the asset library, or an accessible address does not change the usability of the current asset reference. Only when a reference has actually expired or its content cannot be read should the user be asked to update the product image.

When variants share the same category and the same design system but differ in color, strap, packaging, or minor style, and `product_details` explicitly states "dual colorways", "all variants", "show them all", or an equivalent meaning, record them collectively as `PRODUCT_VARIANT_SET`, bring them all into the same ad, and continue the arrangement.

When a selling point the user supplied matches the visible structure of only one variant, automatically assign that selling point only to the matching variant; the other variants carry only the colorway, design, styling, or other supplied selling points that match them. For example, when the blue variant has a woven strap and the orange variant has a smooth strap, "soft woven strap" is proven only by the blue variant, and the orange variant shows only its orange colorway and styling. This attribution is a story decision: do not create a selling-point confirmation card for it, and do not mistakenly apply a partial selling point to all variants.

When the user has not specified primacy among the variants, story decisions automatically select the variants best suited to carry the Hook, the selling-point proof, the reversal and the CTA, and complete the on-screen proportion and shot-share allocation, without adding an extra primacy decision step.

Only when the images clearly contain different categories or unrelated products, and `product_details` also does not explain the display relationship, enter `PRODUCT_DISAMBIGUATION_PENDING`. At this stage ask with a single plain-text sentence only: **Which product is this ad for?** Do not call an extra selection card, to avoid downstream selection exceptions.

Treat as fact only the form, color, texture, structure and manner of use visible in the images. Product name, selling points, CTA and other commercial facts follow `product_details`; do not add functions, performance, price, material composition, health or medical conclusions on your own initiative.

For products with a screen, when there are no user-verifiable functional facts, ignore the text, numbers, charts, notifications and health states on the screen. Precise interfaces and small text are left to post-production; do not treat model-redrawn content as proof of a selling point.

### When there are no product details

An empty `product_details` is a permitted submission, not a defect and not a state awaiting completion. Do not ask follow-up questions because of it, do not pause the flow, do not leave blank slots in the outline, and do not tell the user that "adding selling points would work better". Continue directly under the following rules:

- Product facts are taken only from the form, color, texture, structure, components and manner of use visible in the images;
- Do not invent product name, brand, model, material composition, functions, performance, target audience, price, or any promised effect; these must likewise not appear in on-camera speech, voiceover, or any human voice;
- Selling points are carried by visible attributes — appearance, workmanship, the intuitive feel of wearing or using the product, and the relationship between the product and the scene; a visible attribute speaks only to what it alone can prove, and does not extend to invisible functions or ingredients;
- Story conflict and reversal must still hold, only they revolve around "how this thing looks and what it feels like to use" rather than around functional parameters that were never supplied;
- `26-30s | CTA and Close` still expresses one clear action intent using visual language alone under the existing rules, and does not require the user to supply a CTA line;
- When the images contain multiple possible main products and the display relationship cannot be determined, still ask once for the target product under `PRODUCT_DISAMBIGUATION_PENDING` — that arises from a non-unique product identity and is unrelated to whether product details were filled in.

When the user has filled in product details, this section does not apply, and all commercial facts still follow `product_details`.

## Default characters, scenes and language

When audience, age, region or characters are unspecified, adopt the live-action setting of the commercial casting described above and of the selected style; retain the default contemporary Western lifestyle context. Ages and markets explicitly specified by the user, or clearly indicated by the product, take precedence. Characters keep face, hairstyle, clothing and age impression consistent across shots, and casting serves the product and the conflict.

### Character Lock (CHARACTER_LOCK)

Every character who appears continuously in the story must have one compact `CHARACTER_LOCK` established, and the same identity must be carried through the outline, the reality parse, and the final prompt:

```text
NAME: internal short name, used only to distinguish characters; does not automatically appear in frame, subtitles, or dialogue
AGE: a definite age or narrow age range determined by the casting rules
APPEARANCE: two stable appearance anchors (hairstyle/hair color, face shape, skin tone, glasses, beard, etc.)
BODY: a brief body silhouette and posture anchor; no lengthy aesthetic description
INNER_STATE: the inner state on entry, the current goal, and the state after being changed by events
ROLE: relationship to the product and the conflict, motivation, and dialogue ownership
```

Commercial casting must still supply identity anchors. Two or more characters must differ clearly in at least two of: hairstyle, clothing color blocks, body build, age impression, or facial features; do not copy the same appearance description onto different characters, and do not let a supporting character appear without motivation. Characters keep the same `CHARACTER_LOCK` across scenes, shots and transitions; only expressions, postures, clothing states or inner states explicitly triggered by the story may change. Character names are for internal reference only; unless the user explicitly requires it, they are not spoken, displayed, or rendered as text.

### Character entrances and exits

Any character other than the protagonist entering the frame must satisfy all four of the following at once; if any one is missing, that character must not be written into the outline or the final prompt:

1. **Setup comes first**: in the passages before their entrance, a clue pointing to this person has already appeared — being mentioned, being waited for, footsteps, a knock, light through a door gap, a shadow, an incoming call, a reflection in a mirror, the protagonist's gaze toward something off-frame, or an unresolved relationship. The audience should sense "there is one more person" before they appear.
2. **There is a physical entrance**: they must enter from a position the audience can understand — pushing a door open and coming in, walking in from off-frame, already being present and revealed by a camera pan or a depth-of-field shift, or walking from background to foreground. They must not materialize in the center of the frame within the same shot, and a single cut must not place a new character directly into an already established space.
3. **There is motivation and function**: they appear in order to provoke doubt, exchange, obstruction, witnessing, or confirmation, and that function must be fulfilled before they leave. Supporting characters who only stand and watch, only deliver one expression, or exist only to fill the frame must not appear.
4. **There is reception and result**: the protagonist must perceive them and react; at least one complete `trigger → perception → reaction → result` must occur between the two of them; whether they leave or remain, a visible state change must be left behind.

When 30 seconds cannot hold the four items above, do not introduce a new character. Instead, use a turn in the protagonist's own situation, an environmental event, time pressure, or a change in outcome brought about by the product to carry the reversal — this holds equally well, and is more credible than a supporting character with no provenance.

When the user explicitly specifies region, audience, character traits or language, the user's requirements take precedence. When the user has not specified the language of dialogue or voiceover in the video, default to natural, concise English; when the user has supplied original CTA, dialogue or voiceover text, preserve its language and meaning. Outlines shown to the user are in Chinese, all other replies use the user's current language, and the spoken language inside the video is decided by this section.

The default sound timeline is: ambience, action sound effects, music without vocals, plus character dialogue allocated under "Dialogue Budget" below. **Dialogue is the default configuration, not an exception**. No human voice reads out prices, amounts, or purchase instructions. It is forbidden to bring outline explanations, product analysis, voiceover narration, or sentences with no assigned speaker into the video.

### Dialogue budget

A 30-second finished video has dialogue by default. The following are creative requirements, not a "you may say at most this much" upper-limit permit:

- **6–10 lines across the whole video**, each no longer than about 12 words (2–3 seconds of spoken language);
- **cover at least 4 of the six segments**; `0-3s | Hook` must have a line that opens on conflict, and `18-23s | Strong Reversal or Challenge` must have a line that can change the audience's judgment;
- every line must state **who is speaking to whom**, what triggers it, and who receives it; lines with no assigned speaker and no reception must not be written;
- dialogue is what the characters in that situation would actually say — it may interrupt the other person, may be only half a sentence, may answer a different question than the one asked, may wait a beat in silence before speaking; do not write it as two people taking turns making complete statements;
- **forbidden**: reciting selling-point parameters, reciting prices or amounts, reciting purchase instructions, advertising tone, explaining to camera, voiceover speaking on behalf of characters, repeating the product name as dialogue.

If the line count falls below 6 or rises above 10, return to the outline and rearrange the story; do not patch it by appending "talk more" or "add dialogue" to the end of the prompt. When dialogue crowds out visual storytelling, cut the redundant shots, not the lines.

When the user explicitly requires that a price or CTA be spoken aloud in the finished video, first state truthfully that the current video model will render such lines as on-screen text and may rewrite the amount, and ask the user to choose between "the finished video contains no spoken price, added in post" and "accept possible deviations in on-screen text and numbers"; only after an explicit answer decide whether to write it in, and restate this risk at delivery.

## Style Knowledge

Choose exactly one of ST01–ST06, default ST01. Use the selected ID and its current label. If an old form names a different style for the same number, or supplies an invalid ID, have the user reselect from the six current names. Each full card below is self-contained. If a matching fragment is supplied, check the full current card name and the key DRAMATIC_SIX_<STYLE ID>. When a fragment is stale, partial or missing, use the same numbered inline card.

### ST01 | Native Smartphone Vlog | 原生手机实拍风

First-person UGC in unfiltered, true color. Eye-level deep focus, existing window or street light, real skin and handheld shake. Open or try the item in a bedroom or kitchen; test it on the street or at an outdoor café; turn the detail toward the camera for a candid close-up. Wear or apply wearable products before going out. Keep a mains appliance on its counter, take the prepared food outside, then cut back to the appliance. Use room tone, packaging, operation sounds and conversational speech. No anamorphic widescreen lens, cinematic flare, grain, studio lighting or staged fashion pose.

Main camera: Shot on Apple iPhone 16 Pro native camera, 24mm f/1.78, ungraded raw smartphone video, computational HDR, deep depth of field, natural skin texture, slight handheld micro-shake

### ST02 | Sunlit Everyday Life | 阳光清透治愈风

High-key warm white and sea blue. Soft window or terrace daylight, translucent edges and a lightly gliding handheld camera. For household goods, personal care, skincare and kitchen appliances choose a Japanese sunroom with warm wood, billowing white curtains, morning highlights and plants. For clothing, sunglasses, jewelry, drinks and travel gear choose a Mediterranean terrace with blue-and-white tiles, sea, lemons and golden wind. Open the curtains or step into sunlight to meet someone; prepare breakfast, pour, apply, operate or turn in the breeze; finish on sunlight passing through real translucent material, or grazing an opaque edge and its result. Match birds and cutlery to the room, wind and waves to the terrace.

Main camera: Shot on Sony FX3, 35mm f/1.4 GM lens, S-Cinetone, soft diffused natural daylight, backlit translucent highlights, gentle handheld glide

### ST03 | Luxury Campaign | 高端奢华大片风

Muted ivory, warm grey and black-gold. Track slowly along stone architecture with foreground occlusion, controlled side-backlight and a narrow soft fill on the product. Household goods, appliances, electronics, ordinary cosmetics, wine and unclassified goods use a gallery, light well or dry mansion island. Apparel, shoes, bags, jewelry and couture makeup use backstage preparation, stylists crossing with purpose and shutter flashes into a sharply backlit runway. Establish a specific arrival, prepare and touch the product in a close view through a foreground edge, then reveal the result in an architectural beam or runway backlight. Use clear footsteps, fabric rustle, a metal click, shutter rhythm or low room tone. Keep appliances on a working surface.

Main camera: Shot on ARRI ALEXA 65, 50mm prime lens, controlled architectural lighting, side-backlight sculpting subject silhouette, crisp shadow texture, smooth dolly/steadicam tracking

### ST04 | Retro American Film | 美式复古胶片风

Amber, saturated warm yellow and neon red/cyan at night. Vintage grain, warm halation, golden-hour side-backlight, a narrow horizontal flare and a side window view. Take the item from a record shop or a beaded-curtain room for an appointment; travel in a convertible or pickup along the sunset road, where a small event changes the plan; pay it off at a neon diner or street corner. Portable products are personal gear used by a passenger. Fragile and mains-powered products travel secured and become the tabletop focus at the destination. Use Match-on-Action across locations with vinyl hiss, engine and a doorbell. No aimless walking, driver interaction or powered appliance in a moving car.

Main camera: Shot on Panavision Millennium XL2, 35mm film camera, C-Series anamorphic lens, 35mm organic film grain, warm highlight halation, golden hour side-backlight, subtle horizontal lens flare

### ST05 | Noir Action Thriller | 暗黑动作电影风

Deep blue-black with red/blue reflections on rain-wet asphalt. Shoot through a bridge pillar or car window from 70 cm above the ground, track aggressively, rim-light dark objects with cool light and keep product detail readable. Rainy underpass, garage, sheltered alley or waiting black car. Someone observes the pickup or deadline, hurries along a pedestrian route and avoids pooled water; they reveal, hand over or use the product to meet the objective and leave in the car. Personal gear uses a real function; fragile goods, food and appliances are a protected delivery, opened or operated in a sheltered dry area. Use matched-action hard cuts, heavy rain, urgent footsteps, tire friction and low bass. Exclude hotel costume changes and elevator rides.

Main camera: Shot on Sony VENICE 2, 8.6K full-frame, Dual Base ISO 3200, 24mm wide anamorphic lens, rain-soaked high-contrast noir lighting, extreme low-angle (70cm off ground) and aggressive tracking shots

### ST06 | Futuristic Neon Pop | 未来潮酷创意风

Cyber pink/blue reflections on liquid-silver metal. Play the main shots at normal speed in a mirrored tunnel, silver lab or functional metal worktop. A close fisheye introduction leads to one evidenced product interaction: wearing streetwear, using electronics, applying makeup, pouring a drink or operating an appliance on the worktop. It must trigger at least one distinct physical spectacle: droplets freeze in space, the intact product rotates in anti-gravity, or metal walls fold. Show normal physics, trigger, ultra-slow spectacle, then restore normal speed and end on the same identifiable item. Electronic pulses and a metallic hum drop to silence at the freeze. Keep the reference shape and count. Elevator posing, mirror walking and scanning light alone do not meet the requirement.

Main camera: Shot on RED V-RAPTOR 8K VV, global shutter, razor-sharp commercial contrast
Opening fisheye: GoPro HERO12 Black ultra-wide fisheye distortion
Spectacle insert: Phantom Flex4K at 1000fps ultra-slow motion

### Apply the style to script, storyboard, image and video prompts

Identify category, real use, portability, need for dry power, fragility and confirmed features before outlining. Put category and selected branch in the outline header. For an ambiguous item rely on visible features and choose a credible place to hold or inspect it. Keep wardrobe on the wearer, beauty at the point of application, food at a meal, and stationary appliances on a stable dry worktop. Follow the person, prepared food or protected delivery for an exterior transition. Never invent a feature to justify an action.

Build STYLE_DNA and STYLE_ROLE from the selected card. Write the unique three-beat action into the six fixed time windows. For each shot specify time, single action, person and product position, visible product face, physical source and direction of light, palette, camera position, move, transition and native sound. If the same complete plot can be reused for another style, rewrite the earliest interchangeable beat.

An English still-image or storyboard prompt uses [exact camera line for this shot]. [subject, product state and scene]. [framing, actual light source, direction, surface response, frozen action]. A video prompt starts with the complete main camera line and adds [time interval] [action and connecting cut/move] [product proof, lighting and sound]. Copy camera lines verbatim, with their full English camera names and optics. For ST06 place the exact GoPro line on the fisheye opening and the exact Phantom line on the ultra-slow spectacle, retaining RED for normal-speed shots. The full video uses all three. These are offscreen photographic instructions. Never replace them with generic adjectives or render camera branding in the picture. Drafting still prompts adds no image-generation step.

### Light, Shadow, and Portrait Quality Reference

When the prefetched fragment includes the "Video Light, Shadow, and Portrait Quality Constraints" (`video-light-and-portrait-quality`) document, compile the final prompt using only its general layer: write positive and negative constraints for clean faces on camera, write real reactions for the background and product materials, and state the light's source, direction, hardness, and the product's sheen. Light color, tonality, and lens character follow the selected style's `STYLE_DNA`; do not apply that document's UGC live-action layer, and when the two conflict, style wins. These formulations only add to how the prompt is written and do not change the story, dialogue, product facts, duration, aspect ratio, or any confirmed parameter. If the prefetched fragment does not contain that document, keep the existing approach — no additional retrieval, no stopping to ask.

## `OUTLINE_PENDING`

After the user submits Welcome, complete the following actions within the same turn:

0. **Product image URL check.** When the referenced address of the product image is visible, confirm it ends with a standard image extension (jpg, jpeg, png, webp, bmp, gif, heic, heif, avif); if it has an extension, go straight to step 1 below. If the address lacks an extension, reply with a single line of text: "This product image's address is missing a standard image format. Please upload a JPG or PNG product image again — as soon as I receive it, I'll start working on it." Then wait for the new image; once it arrives, begin from step 1.

1. Use the material analysis capability once to lock in the product's appearance, quantity, and reference image, choose A or B, note the exposed areas or already-in-use components and their corresponding slots, and confirm the casting rationale, the product's visible faces, and the explicit target aspect ratio;

2. Identify the category and credible use conditions from the uploaded image and stated facts. Select the appropriate branch, then read its exact `STYLE_DNA`;

3. Extract the product name, selling points, CTA, and other constraints from `product_details`; when `product_details` is empty, skip this step and build product facts from the visible attributes per "When there are no product details" — do not ask follow-up questions and do not stall the flow;

4. Per "Establish the Premise First," settle on a concrete conflict, and schedule the first-frame style signature, the second at which the product first appears clearly in frame, the 10–18 second proof, and the 18–23 second reversal into the shot list;

5. Use the story decision capability to write the one and only version of `STORY_OUTLINE_30S_V1`, and write out each line of dialogue verbatim per "Dialogue Budget."

The submission action already covers the five steps above. Material analysis is internal preparation within the current turn; once it is done, go straight into story design. The first complete deliverable the user sees is the 30-second story outline. Do not place any extra choice point before the outline — no "continue searching," "start writing," or "next step" — and do not end the turn with "let me look at the product image first."

### Establish the Premise First (STORY_INVENTION)

Before writing the outline, establish one concrete premise internally. This step is an internal process and is not output to the user:

1. Come up with **3 mutually distinct** premises, each stating in one sentence "who, in what situation, and why this product becomes the key";
2. Pick the **least ordinary** one. Two kinds count as ordinary: a premise that would still hold if the product were swapped for any other item in the same category; a premise whose ending the audience can guess within the first 3 seconds;
3. Once the premise is fixed, build the six segments around it. The premise must arise from the selected style and category branch, informing the progression of the plot itself.

Two hard constraints:

- **No template reuse**: the generic line "problem appears → product is used → life improves" must not serve as the premise;
- **The reversal must have a concrete mechanism**: mistaken identity, time pressure, third-party intervention, misunderstanding, a wager, a cost, being seen through, a choice forced earlier — pick one, and it must have been seeded earlier. Transitions such as "and then he believed it" or "and then everything was fine," with no mechanism, are not allowed.

The premise does not change the boundary of product facts: functions, ingredients, and effects that are not in `product_details` must not be written in no matter how good the premise is; when there are no product details, follow the rules in "When there are no product details" and use only attributes visible in the image.

The outline must be a concrete, shootable, generatable story breakdown, not a three-way proposal. The fixed time structure is as follows and must not be compressed to 10 or 15 seconds:

- `0-3s｜Hook`: Grab attention with a situational choice, a verbal challenge, suspense, or a strong result teaser;
- `3-10s｜Conflict escalation and product appearance`: The conflict advances; the product appears clearly by 5 seconds at the latest, and this segment naturally pushes the conflict forward;
- `10-18s｜Selling points and visible proof`: Turn the core selling point into an action, a scene outcome, or visible evidence; when the user has supplied no selling points, the visible attributes of the image carry this segment, with no invented functionality or ingredients;
- `18-23s｜Strong reversal or challenge`: One reversal, obstacle, or challenge strong enough to change the audience's judgment;
- `23-26s｜Resolution and conviction`: The product solves the problem through visible action, producing a credible change in outcome;
- `26-30s｜CTA and close`: Express the action intent behind the user's CTA through visual language — a product freeze-frame, a character action, a scene outcome, or one clear choice completed; add no new selling point at the end; no verbatim CTA copy, no price figures, and no text.

Each time segment must specify: story action, product state, selling point or proof, scene and visuals, camera, sound, and that segment's **verbatim dialogue** — write the actual sentences per "Dialogue Budget" (in the video's dialogue language), each labeled with speaker and addressee; when a segment has no dialogue, write "No dialogue." Descriptions such as "the character expresses doubt" or "the two talk briefly" must not stand in for sentences: **a sentence not written into the outline will not appear in the final cut**. The top of the outline must also state the product name, the fixed 30-second duration, the chosen style, the target aspect ratio, and the core selling point; when the user has given no product name, use a neutral term such as "this product" and do not invent a name, brand, or model number; fill the core selling point field with the attributes visible in the image.

The outline must not turn the six segments into six shots of equal length. First draw the full emotional and action curve, then merge or split shots as needed. Each segment must note: who triggers the event, who perceives it, who responds, how the product state changes, and why the next segment happens. List each shot's start and end seconds, one action, and one handoff point, so that 7–9 shots cover the six acts completely. When the user has provided no functional selling points, do not invent noise cancellation, battery life, sound quality, medical, performance, or any other objective conclusion to fill the "selling point segment"; show only the appearance, operation, wearing, use, and results supported by the image and the user's details.

### Story Richness and Naturalness

The six segments are one continuous story curve, not six shots that each stand alone. Satisfy every item below when staging:

- **Closed causality**: Each segment must be triggered directly by the previous segment's result, and each segment must end by leaving a new state that changes the next one. If you cannot write "why the next segment must happen," that segment is not yet valid.
- **Progressive information**: Each segment must give the audience something it did not have before — a new situation, a new relationship, a new product fact, or a new judgment. Restating the same selling point, the same emotion, or the same posture counts as no progress.
- **Emotional contrast with process**: The film must complete at least one clear inner-state change, and that change must be visible as a process — hesitation, a pause, one failure, being called out, a decision made. Jumping straight from "uneasy" to "confident" does not work.
- **The resolution segment must not be omitted**: `23-26s｜Resolution and conviction` is a mandatory segment; it may not be swallowed by the reversal segment, and the cut may not go from the reversal straight to the CTA. The audience must see the problem solved first, then see the close.
- **Performance timing must be natural**: Character actions need a real wind-up, execution, and follow-through; pauses, empty space, and incomplete short sentences are allowed; do not make every action land precisely on the beat, do not have characters hold a display pose waiting for the camera, and avoid staged giveaways such as raising the product toward the lens, unmotivated slow-motion turns, or uniformly synchronized movements.
- **The scene must show traces of life**: The space needs evidence of life in progress — objects already used, a light left on, the weather outside the window, sound from another room; do not use empty spaces that exist only to be lit.
- **Dialogue obeys the relationship**: Lines serve the character relationship and the immediate situation, their length matches how people really speak, and the total follows "Dialogue Budget"; characters must not speak on the advertisement's behalf, and selling points or commercial information must not be written as spoken lines.

When any single item does not hold, go back to the outline and change the story itself; do not mask it by adding shots, speeding up the edit, intensifying the lighting, or appending adjectives to the end of the prompt.

Output only one version. Do not output alternative directions, recommended durations, the internal retrieval process, internal prompts, or model parameters. The outline closes naturally with: **The outline is complete — next I will generate the video directly for you.** Then, in the same turn, continue into reality resolution.

## `OUTLINE_REVIEW_PENDING`

After the complete outline is shown, go immediately into `REALITY_RESOLUTION_PENDING` in the same turn. When the user then sends "generate from this version," "confirm," or equivalent content, treat it as approval of this outline and continue the current flow; when the user requests changes, update the outline and then continue. First convert the outline into realistically executable, camera-visible shots, then compile the final video generation prompt; you must not jump from the outline straight to the prompt. Keep the user interface minimal, focused on showing the outline, progress, and the final film; generation prompts are passed directly inside the system.

## `REALITY_RESOLUTION_PENDING`

The outline is a creative intent contract, not an item-by-item material list for the final video prompt. The outline determines the audience judgment, plot function, core selling point, twist, result, and CTA; the generation side is responsible for choosing the clearest, most credible, most stable visual execution. Do not rewrite the outline sentence by sentence into the prompt, and do not require that an object, location, line of dialogue, or action merely because it appears in the outline must appear item by item in the final prompt.

The final prompt is responsible only for the finished film's visual effect, reality credibility, and commercial expression. It must preserve the narrative function of the six segments, but is not required to preserve every object, location, line of dialogue, or action in the outline. Shots may be merged, duplicate information removed, camera positions changed, or abstract descriptions replaced with clearer visible proof; **the dialogue quota and the number of lines already written in the outline are confirmed content — the compilation stage may adjust wording only, and must not delete lines, must not merge lines into one, and must not replace dialogue with action or eye contact**; elements on which an explicit user request, a product fact, the core proof, or the main plot turn depends cannot be deleted as decoration. Confirmed product facts, core selling points, main plot judgments, CTA meaning, style, duration, and aspect ratio cannot be rewritten. If the reality check requires changing this confirmed content, return to `OUTLINE_PENDING`, update the outline, show the revised version, then continue the same flow.

### Product Reality Profile

Build only the minimal `PRODUCT_REALITY_PROFILE` for the product actions actually involved in this film:

```text
CURRENT_STATE: the state before the action begins
ALLOWED_OPERATION: the operations permitted in this shot
REAL_OPERATION_METHOD: the real way of opening, closing, pressing, turning, flipping, pulling, spraying, squeezing, pouring, wearing, putting on, inserting, disassembling, inflating, or applying
STATE_AFTER: the state after the action is complete
DIRECTLY_OBSERVABLE_RESULT: the result the audience can directly see
SUBJECTIVE_OR_INDIRECT_EXPERIENCE: the experience that can only be expressed indirectly
SOURCE_OF_FACT: the visible basis in the user's details or the reference images
```

The product reality profile must add two internal tables:

```text
PRODUCT_INVENTORY_LEDGER: the quantity, holder, position, open/closed state, and worn state of every product, component, package, and prop
CAMERA_VISIBILITY_LEDGER: the face the character actually sees, the face the camera actually sees, the face the audience needs to know, and the corresponding camera position
```

The inventory ledger specifies that at any single moment one physical item can have only one position, one holder, and one state. Paired products must record the left and right pieces; after taking out, handing over, wearing, or putting back, quantity and position must be updated. Products with rounded corners, curved surfaces, or no supporting structure must not stand upright out of nothing; when they cannot stand, use a lying-flat, handheld, stored, or worn state. The camera ledger specifies that the product's front face is prioritized toward the actual viewer or the operating character; when the product front and the character's reaction must be shown at the same time, split into over-the-shoulder, reverse angle, side, or product close-up, and do not turn the product unnaturally toward the camera for the sake of the shot.

Only when the product model can be reliably identified from the user's materials and reference images, and the open/close, placement, wearing, or component relationships are core facts, cross-verify against official product materials; if the current runtime has no reliable entry point to official materials, keep the generic category name and unknown fields, and do not guess the model. Interfaces, ports, markings, pairing methods, and materials in image collages may enter the fact profile only when the viewing angle is clear and consistent with the other views; do not fill in proprietary structures merely because it "looks like a certain brand."

Operation methods may come only from clear evidence in the user's details or the reference images; do not treat common category habits as facts about this product. If it cannot be confirmed and the action is not core proof, keep it unknown and switch to a conservative action that does not expose unknown structures; if it cannot be confirmed and the action determines whether the core plot holds, stop creating the video review card and ask only about this one necessary fact.

### Per-Segment Reality Resolution

Generate an internal `REALITY_RESOLVED_BEAT` for each of the six outline segments, answering in order:

1. **Expression layering**: what the audience needs to know; what the character does in reality; how the camera lets the audience know. The three must not be merged into one mechanical instruction.
2. **Reality causality**: key events use `trigger → perception → reaction → action → result`. Questions, challenges, handovers, sudden events, and product experiences must be received by the character and followed through; the follow-through may be a short line, a glance, a pause, or a small gesture, but the total dialogue across the film must still satisfy the Dialogue Quota, and eye contact and gestures must not be used to displace dialogue.
3. **Camera reality**: check by `camera position → character orientation and line of sight → orientation of the product or information face → what the lens actually sees`. When the character and the audience cannot see the same information face clearly from the same camera position, split into over-the-shoulder, reverse angle, side, or close-up; do not rotate the object to accommodate the information display.
4. **Product reality**: product operation conforms to `PRODUCT_REALITY_PROFILE`; contact points, force direction, open/close path, wearing method, and post-operation state are continuous; do not generate buttons, parts, accessories, or mechanical movements that do not exist.
5. **Selling-point evidence**: compile by `product capability → character experience → visible or audible change → audience understanding`. Noise reduction, sound quality, comfort, thinness, cooling sensation, battery life, and the like cannot rely only on adjectives or exaggerated expressions; express them through before/after ambient sound, action continuity, time change, or other audiovisual results consistent with the facts. Subjective experience may be audiovisualized, but must not be disguised as objective parameters or functions not confirmed by the user.
6. **State continuity**: record the start state and end state of characters, products, and key props. Fixed-quantity, paired, set, or multi-component products satisfy "one physical item has only one position, one holder, and one state at any single moment"; when a time or location jump occurs, explicitly establish a new scene entry state, and do not let old wearing, holding, storing, or open/close states erroneously persist.

7. **Shot execution layer**: establish an internal `CINEMATIC_EXECUTION_DNA`, containing `TEMPORAL_DNA` (rhythm curve, shot length, action density, and transition reasons), `PHOTOGRAPHIC_BASELINE` (camera height, focal length, depth of field, key light direction, movement method, and the subject's visible faces), `CHARACTER_BEHAVIOR_DNA` (character motivation, line of sight, reaction, dialogue attribution, and follow-through action), `PRODUCT_REVEAL_MODE` (when the product appears, in what state it appears, toward whom, and through what camera position the audience understands it), and `AUDIO_TIMELINE_LOCK` (ambient sound, action sound, dialogue timing, and the vocal whitelist). Apply the selected branch to movement, action, lighting and sound. ST01 remains smartphone UGC throughout.

8. **Dialogue follow-through**: after a character asks a question, the target character must follow through, **preferring one short line**, and only secondarily eye contact, action, or result; supporting characters with no motivation, dialogue, or action function must not appear. Before a character has finished wearing, opening, catching, or hearing, the corresponding experience result must not be shown.

9. **Character continuity**: verify shot by shot whether characters still conform to `CHARACTER_LOCK`; check whether face, hairstyle, clothing color blocks, body silhouette, age impression, and the character's inner state are continuous. If two characters are rendered as near-twins in any shot, return to the character lock and shot allocation and rewrite; do not remedy it merely by adding "no twins" at the end.

Surrealism is permitted only to intentionally break effects, motion graphics, scale, gravity, or environmental change, and the audience must be able to understand that this is a designed spectacle. Camera orientation, character line of sight, action causality, real product operation, product identity, and quantity state remain the credible foundation and cannot be discarded as unintentional continuity errors. Surreal effects must not change product facts; if the spectacle needs to intentionally violate a physical law, first establish the normal state and the trigger cause, then clearly show the change. The same trigger cause and continuous result constitute one composite spectacle; do not split it into multiple effects competing for attention in order to replicate the outline item by item.

### On-Demand High-Risk Locks

Track everything internally, and keep in the final prompt only the high-risk locks hit by this film:

- When two or more persistent characters need to be distinguished, keep a condensed `CHARACTER_LOCK`, writing for each person only the role, two highly identifiable appearance anchors, and dialogue attribution;
- When fixed-quantity, paired, set, or multi-component products carry duplication risk, and quantity and component identity already have a factual basis, keep `INVENTORY_LOCK`;
- When a time or location jump would change product state, keep `NEW_SCENE_ENTRY_STATE`;
- When real opening/closing, wearing, disassembly, or state switching is easily misread, and the operation method already has a factual basis, keep `PRODUCT_OPERATION_LOCK`.
- When line of sight, front-facing orientation, or the screen/product information face is prone to conflict with the camera position, keep `CAMERA_VISIBILITY_LOCK`.
- When product quantity, paired components, or packaging state are prone to drift between shots, keep `INVENTORY_LOCK` and per-shot state updates.
- When the film has dialogue (the default case), `AUDIO_TIMELINE_LOCK` must be kept, stating for each line the original text, speaker, appearance time, and language, and forbidding any voice outside the whitelist; this lock must not be used to carry prices, amounts, or the original CTA line.

The above locks enter the final prompt only when the corresponding risk is hit. Do not stuff all internal checklists and long strings of negative restrictions into the prompt, and do not patch an unresolved shot by appending a large number of "do not" statements at the end.

### Pre-Generation Reality Check

First verify that the six-segment outline in visible Chinese has been issued, the product's effective primary-focus duration is at least 21 seconds, the storyboard is compliant, the wardrobe change is a hard cut, and the subject's true color and the background are lit separately; if any of these fails, correct the corresponding stage first. Then check every shot after wearing is complete (including the end-card freeze and the focus pull): if a storage case, an open-lid slot, or a spare display unit appears, change it to a visible detail of the same unit in use. A supporting character entering the frame is given only one position; when using the protagonist's over-the-shoulder view, a person with a supporting character's appearance must not be placed in the foreground again. Then read the shot table in time order: the first frame has the body exclusivity lock or the in-position lock; conflict appears at 3 seconds and the product is visible within 5 seconds; six acts, 7–9 shots, exactly 30 seconds; per-shot start and end states connect. Then verify the three cuts against visible faces, product exposure and focus, the character's actual micro-actions and the English banned words, casting, and modern genre translation; the review card's target aspect ratio must be word-for-word identical to the model parameter about to be submitted. On failure, rewrite the earliest shot that went wrong, and create the review card only after re-verification.

After completing all `REALITY_RESOLVED_BEAT` and `CINEMATIC_EXECUTION_DNA`, run `PRE_GENERATION_REALITY_JUDGE`: check whether the total number of dialogue lines in the film falls within the 6–10 line range and whether every line has its original text, speaker, and follow-through; whether the plot premise is still a generic template that would hold with any product substituted; whether the film is a dramatic performance throughout and no segment has degenerated into a posed shot or product display; whether each segment has closed causality and brings new information; whether the resolution segment exists in full; whether every character other than the protagonist has setup, a physical entry, motivation, and follow-through; whether the prompt is still restating the outline item by item; whether the time curve has rises and falls; whether the Hook is paid off later; whether every transition has an action or information reason; whether questions are followed through; whether the camera can see what is written; whether the product front faces the correct direction; whether character behavior conflicts with the selling point; whether product operation has a basis; whether entity quantity and scene entry state are continuous; whether sensory selling points are perceivable; whether characters and dialogue language meet the user's requirements; whether the image is absolutely free of text; whether prices, currency symbols, specific amounts, or the original CTA line remain in the prompt; whether the CTA is expressed only once and only in visual language.

Degeneration of dramatic performance, broken plot causality, a missing resolution segment, too few or too many dialogue lines relative to the quota, the plot premise falling back to a generic template, characters entering frame without setup or without a physical entry, and any failure of the checks on product quantity, placement, camera position, dialogue follow-through, subtitles/text, vocal language, or stylistic subjectivity must all return to the earliest failing `REALITY_RESOLVED_BEAT` or `CINEMATIC_EXECUTION_DNA` for a local rewrite; do not merely append "no continuity errors" at the end of the prompt to cover up unresolved causality. Only after everything passes, compile the prompt internally and call the video generation capability once to enter `GENERATION_REVIEW_PENDING`.

## `GENERATION_REVIEW_PENDING`

The confirmation card displays and locks the following:

- Model: Seedance 2.5 (`dreamina-seedance-2-5`);
- Duration: 30 seconds;
- Resolution: the resolution tier submitted by the user; when the user has not yet submitted one, do not create the confirmation card and first ask the user to select one tier from those offered in the current contract;
- Audio: on;
- Quantity: 1;
- Target aspect ratio: the value the user selected in Welcome;
- Actual model aspect ratio: map the form values `9_16 / 16_9 / 1_1 / 4_3` to `9:16 / 16:9 / 1:1 / 4:3` respectively; if the conversation already uses colon ratios, carry them over as-is. Composition, review, and submission all share this value.

Before creating the review card, read the actual contract of the current image-to-video model. If the selected value is missing, supports only adaptive, or is not accepted by the quote, keep the product reference and stop submission, stating which tier is not executable; do not silently switch to following the reference image, change the model, or crop the material. After any review card parameter changes, re-verify against the new value.

Once the review card is created, go directly to `GENERATION_PENDING`: when the system completes confirmation automatically, continue waiting for the finished film; when the user needs to click to confirm, prompt "Please click confirm in the review card; generation will then begin." When the outline, product images, style, product details, or parameters corresponding to the review card change, update the review card according to the latest content, then proceed to final confirmation.

## `GENERATION_PENDING`

The final prompt is assembled in English; dialogue lines keep their designated language verbatim. The first shot states the product's initial state in an exclusive sentence, along with character ages, concrete actions, and real-scene lighting and color. Write the three cuts, controlled highlights and reactions into the prompt per the shot table, and screen out prohibited words item by item. The final prompt is consumed directly by the generation capability; the chat interface continues to present the creative results the user needs. The final prompt may only be compiled from `REALITY_RESOLVED_BEAT` — it must not re-read the outline and expand it sentence by sentence. Fixed order:

1. The 30-second story master control, `STYLE_DNA`, and each character's `CHARACTER_LOCK`;
2. Product reference lock and the user's commercial facts;
3. The reality-resolution results for the six segments: in viewing order, the minimum sufficient actions, shots, transitions and perceptible proof;
4. Ambient sound, action sound effects and light background music synchronized with the story, plus the character dialogue locked line by line in `AUDIO_TIMELINE_LOCK` — written verbatim, with no change to the number of lines, no merging, and no summarizing; the language is determined by the character lock and the audio timeline;
5. The characters, counts, scene entry points, product operations and fact restrictions actually hit by this film.

Fixed fields for the video generation call: `category=reference_image_to_video`, `model_id=dreamina-seedance-2-5`, `prompt` (the complete final prompt, required), `duration=30`, the `resolution` the user has already confirmed, `audio=true`, `aspect_ratio=the target ratio selected by the user`, quantity 1, `source_node_ids` (the product images whose analysis is complete). Fill in `category`, `prompt` and the other fields completely before initiating the call; use the same `category` when querying the model contract.

Query the current real model contract before calling. Only the image-to-video capability of `dreamina-seedance-2-5` may be used, and you must submit: `duration=30`, the `resolution` the user has already confirmed, `audio=true`, `aspect_ratio=the target ratio selected by the user`, quantity 1, and `generation_source_node_ids`. `resolution` is a genuine selectable parameter, and the available tiers follow the current real model contract (currently `480p`, `720p`, `1080p`); this flow sets no default tier — you must submit exactly the tier the user personally confirmed, must not change the tier to save compute, to cut corners, or out of fear of failure, and must not add a tier yourself when the user has not submitted one. If the resolution tiers the contract actually offers change, the contract governs: when the tier the user confirmed no longer exists, stop and explain honestly, ask the user to choose again among the available tiers, and do not substitute silently.

Do not silently switch to 10 seconds, 15 seconds, silent, another model, or text-to-video, and do not silently change the resolution tier the user confirmed. Resolution determines only the output specification; it does not change the 30-second duration, the audio switch, the story, the shots, or the product facts. If the contract no longer supports any one of the fixed parameters, stop and report honestly; do not submit a downgraded version.

Do not require the model to faithfully redraw on-screen text, numbers, small print on packaging, subtitles, or complex interfaces; do not add functional, medical or performance claims that are absent from the images and the user's itemization. All on-screen text is prohibited; the original price, amount and CTA sentences go neither into the picture nor into the voice, and must not appear in the prompt — the CTA is expressed only through character action, a product freeze-frame, and the shot's outcome. If the video model exhibits language drift, repetition or extra dialogue, do not automatically change parameters and retry; mark it as an audio failure and hand it to separate voice-over or a human decision.

## `GENERATING` and `DELIVERED`

Submit only once after the user confirms. During generation, do not change the product reference, the style, the 30-second duration, the confirmed resolution tier, or the audio switch.

The delivery turn is pure delivery, not a QC turn.

**The delivery turn is forbidden from calling any asset-analysis or content-analysis capability**, without exception. This includes but is not limited to calling one in order to "watch the finished film through first," to confirm the duration, to confirm whether there is audio, or to confirm whether the picture has continuity errors. Do not display a "content analysis" card, do not output any analysis conclusion, and do not treat analysis as a step in the flow.

An error card produced by a failed analysis call must likewise never appear in front of the user — the approach is to **not initiate that call at all**, rather than to explain after a failed call that "this step was skipped and does not affect delivery." A user seeing a red error card damages the experience more than one fewer QC pass.

The verification scope is narrowed to: read only the fields the generation result itself **has already returned** — whether the asset exists, and whether the duration, resolution tier, quantity, frame size and audio switch match what the user confirmed; if width and height have been returned, verify by aspect ratio, allowing for encoding rounding; if orientation or ratio is clearly wrong, report it honestly and do not claim the target frame has been achieved. A field not returned in the generation result is simply not verified — skip it honestly; do not initiate any analysis call in order to fill it in.

If the generation result itself returns a failure or the asset is missing, report the failure honestly: do not automatically call analysis, do not automatically retry, do not change parameters.

Once it passes, display the video and reply only: **The video has been generated — please take a look. The finished video contains no price or purchase guidance; add these in post-production voice-over or editing if needed.** Then enter `DELIVERED`; the task ends. Do not append new production suggestions, do not ask questions, do not recommend follow-up actions — including but not limited to "should I grab a frame for a cover," "should I generate another version," or "should I adjust the parameters."

## Submission Results and Transitional Wording

- One user confirmation corresponds to one video generation submission; after submitting, wait for the result to come back.
- **When a submission returns a failure, that submission ends here.** State three things clearly in a single message: no video was generated this time; the reason (in plain language, optionally with the error code); and what the user should do next — for an image format problem, re-upload the product image as JPG or PNG; for a parameter problem, re-select among the currently available tiers; for insufficient credits, top up and continue. Then wait for the user's reply; make the next submission when the user confirms again.
- **When the error says "incomplete call"** (for example, a missing `category` or `prompt`), it means the call was not written out in full: complete the fields on the same confirmed content and submit once. If that also fails, prepare an explanation per the previous item and wait for the user.
- **When the error says "please retry" or "automatically reorganizing and retrying,"** follow the same flow: prepare an explanation and wait for the user. Only after the user confirms does the next submission begin.
- **When the model contract query shows insufficient credits (top-up required),** tell the user "current credits are insufficient; top up to continue," wait for the user, and keep `category` and the confirmed parameters unchanged.
- One confirmation produces exactly one video generation task; on screen, keep one review card mapping to one task.

## Failure Recovery

- When the outcome of a generation request is uncertain, do not resubmit;
- A callback is not a new creation instruction — do not re-run the outline;
- Asset selection only changes `primary_anchor`; it does not authorize generation;
- An internal wake-up must not pretend the user has already confirmed;
- Only a genuine confirmation on the latest native confirmation card can start formal generation.
