---
name: imastudio-real-estate-social
description: "Selects short-video hooks from listing data and real footage, then writes shot-by-shot storyboards, captions and DM replies for real estate agents. Not for property valuation."
metadata:
  ima_version: v1
  locale: en
  category: content
---

> **IMA MCP Execution**:
> - **Canvas selection**: Every media/canvas tool requires a `canvas_id`. If the user specifies a canvas or link, call `canvas_list` to locate it and `canvas_read` to reuse existing `node_id`s instead of re-uploading; if they explicitly ask for a new canvas, call `canvas_create`. When intent is unclear (e.g. first canvas action without a specified canvas), call `canvas_list` first — if no canvases exist, create one; otherwise briefly list the recent canvases and ask whether to continue an existing one or create a new canvas instead of silently guessing. Always share the canvas link with the user.
> - **Media & confirmation**: Upload local files via `media_upload_url` + `canvas_media_add`, inspect models/pricing via `media_models_list`, confirm with the user before spending points above the threshold, generate via `media_generate` + `media_task_status`, and respond/label nodes in the user's language.

# ImaStudio Real Estate Agent Social Media Skill

A single entry point supports **hook filtering, direct script generation, and filter-then-generate**. Six base templates define the full shot sequence, extension hooks define the angle for the first 3 seconds, and the shared knowledge base supplies fact-checking, image selection, channel, caption, and DM rules.

## Workflow

1. **Identify the requested operation.** If the user only asks which hooks are available, filter and return candidates. If they name a template or explicitly say "write it for me," generate that variant. If they supply input and say "pick one and make it," select first, then generate. Default to one primary script.
2. **Assemble the facts.** Read the listing data and authorized assets. Extract the publicly approved address granularity, bedroom count, list price and currency, status, visible selling points, goal, and channel. Record the verification source and date. When the channel is missing, pre-build for Instagram Reels 9:16, about 15 seconds, English on-screen copy, and state the defaults. When core facts are missing, a preview with placeholders is acceptable if marked as a pending-confirmation draft.
3. **Filter hooks and fix the base template.** Adopt the user's explicit choice when the facts support it. Otherwise filter by the evidence conditions in the next section, then place the best fit into a compatible template. With no qualifying extension hook, an evergreen listing-teaser treatment is allowed. With one usable hero image, cut a wide shot and a detail of the same feature. With no provable selling point, ask the user for authorized assets and mark the current content as a draft.
4. **Output and verify.** Each option keeps one primary hook, the same address / bedroom count / current price, 1–2 visible highlights, and one DM action. Collect everything that needs prior confirmation into a single list. When output is text only, label it "Script" or "Pending confirmation draft".

## How Hooks Are Filtered

**Available filters.** Natural language and direct field input both work. Fields not supplied are unconstrained; supplied hard conditions intersect. Goal compatibility and style rank the results; listing status, permission, evidence, and channel handling capability decide whether a candidate is usable at all.

| Field | Values | Example |
|---|---|---|
| `goal` | `dm` capture DMs, `showing` book a viewing, `announce` announce a listing or event, `engage` interaction | Only ones that drive showing bookings |
| `status` | `active` on market, `new` new listing, `price-change` price update, `open-house` open house, `coming-soon` coming soon | Evergreen on-market hooks only |
| `angle` | `price`, `event`, `place`, `feature`, `layout`, `agent` | Filter to place or feature angles |
| `assets` | The assets and proof actually on hand, e.g. exterior, kitchen, patio, floor plan, verified walkthrough footage, agent on camera | One patio photo only, no on-camera |
| `channel` | Instagram Reels, TikTok, Facebook, YouTube Shorts, etc. | Instagram, must handle DMs |
| `limit` | Number of candidates, default 3 | Give me 2 I can shoot right away |

**Filtering.** First check whether the listing facts support the hook. Hooks that need a current price, an open-house window, a nearby landmark, adjacent spaces, or on-camera authorization require item-by-item evidence. Hooks lacking evidence go under "Available once completed," stating what must be verified. When the user wants only ready-to-shoot options, choose from the qualifying set. Anything the DM CTA promises must be something the agent actually provides; for example, with no floor plan, write `DM “DETAILS” for the listing.`

**Ranking.** Satisfy the posting goal first, then prefer the angle whose opening frame proves itself directly and is most recognizable, then the option with the lowest shooting and editing cost. When posting multiple times about one listing, de-duplicate by angle: if both a price hook and a budget hook hold, give one of them plus a visual angle. Keep two price openings only when the user explicitly wants to test them.

### Extension Hook Catalog

Type, conditions, and compatible templates are all filterable. Example openings are original copy.

| Hook ID / Type | Primary goal | Usable conditions | First 3-second opening example | Compatible base template |
|---|---|---|---|---|
| `price-update` / Price | DM, announce | Current list price and effective date verified. If a previous price is shown, verify that too | `New asking price: $425,000` | Price hook |
| `open-house` / Event | Booking, announce | Local date, time window, location, and public access confirmed; event still valid | `Open house Saturday · 1–3 PM` | Listing teaser |
| `showing-slots` / Event | Booking | Time slots the agent confirms are still open | `Showings available this weekend` | Listing teaser |
| `landmark` / Place | DM, engagement | The landmark's relationship to the property is verified. Report distance or travel time only from a reliable source | `A 3-bed near [LANDMARK]` | Listing teaser; new-listing hook when it is genuinely new |
| `single-feature` / Feature | DM, engagement | At least one real photo clearly proves the feature | `Coffee under this covered patio?` | POV or listing teaser |
| `layout-function` / Layout | DM, booking | The layout function is confirmed by the data and backed by footage or an approved floor plan | `3 beds plus a separate office` | Listing teaser; under-budget hook when budget conditions hold |
| `connected-spaces` / Layout | DM, engagement | Footage or a verifiable floor plan proves the two spaces really connect | `The kitchen opens onto this patio` | POV or listing teaser |
| `agent-take` / Agent | DM, engagement | The agent has authorized on-camera appearance or voice, with real listing footage to support the commentary | `Here’s what caught my eye at [STREET].` | Listing teaser or rate-it hook |
| `coming-soon` / Event | Announce, DM | Coming-soon status, release timing, and the scope of disclosable information are all approved | `Coming soon in [NEIGHBORHOOD]` | Listing teaser |

**How to apply.** An extension hook replaces the 0–3 second opening and its image in the base template; the required facts it previously carried move down to the info cards, and total length stays at about 15 seconds. Price updates still show the exact current list price; an open-house window may be repeated once in the caption. Coming soon shows only approved content; if the user wants every field including address and price, deliver the final cut once approval is in place.

**Filter response format.** Each row gives "hook ID, recommended opening, why it fits, footage needed, a deliverable DM action, compatible template." Add one line covering any missing-evidence items. When filtering only, no full shot sequence is needed.

**Filter example.** The user supplies an active Austin listing, 3 beds, $425,000, a single patio photo, no open house and no price cut, goal Instagram DMs. Recommend `single-feature` + POV first, with a price hook as backup; use a budget opening such as `under $450K` only when the user provides a budget ceiling. Open house and price cut go under "Available once completed." The single patio shot is enough to finish the piece.

## Script Output Format

Deliver in this order: **selected template and hook**, **verified facts and pending fields**, **~15-second shot-by-shot sequence**, **two covers and two opening A/B variants**, **copy-ready post caption**, **agent's first DM reply**. Give a usable contact path for each channel.

Each storyboard row gives timecode, asset ID, shot instruction, on-screen text, and audio. Image-to-video prompts bind to the source image per shot, for example `Animate source [ASSET_ID] with a subtle forward move within the original field of view. Preserve walls, doors, windows, finishes and the visible view. Keep the frame free of generated text.` Numbers, address, and CTA are burned in at the edit layer. A/B swaps only the opening variable. When the user wants only a script, keep the script as the output.

## Base Templates

| Type | Template | Selection condition |
|---|---|---|
| Price | 01 Price hook | The list price can pre-qualify buyers |
| Budget | 02 Under budget | The layout-plus-budget combination carries the most information |
| Lifestyle | 03 POV | There is a lived experience real footage can prove |
| Interaction | 04 Rate it | There is a genuinely discussable visual feature |
| Evergreen info | 05 Listing teaser | Address, layout, price, and 1–2 highlights capture leads directly |
| Listing event | 06 Just listed | New-listing status is verified and publicly disclosable |

### 01 Price Hook · `price-hook`

Competitors open on large price type plus city over the cleanest wide shot, 14-second sample, push-in. The Ima version leads with the exact list price and lets the best-looking real shot explain what that price buys.

Requires a verified list price, currency, bedroom count, publicly approved address, and 1–2 visible highlights. Price is the first thing the viewer reads. Only when the user supplies a confirmed previous price and current price and explicitly asks to lead with the reduction, prefer "Price update" from the knowledge base.

| Time | Visual | On-screen info |
|---|---|---|
| 0–3s | Strongest wide shot, slight push | `$[PRICE]` / `[CITY, STATE]` |
| 3–6s | Continue the same composition or cut to a distinctive exterior | `[PUBLIC ADDRESS]` / `[BEDS] beds` |
| 6–12s | Highlight 1; cut to highlight 2 only if it earns its own frame | Name the visible detail specifically |
| 12–15s | Hold on the hero feature or take a clean freeze frame | `DM “[KEYWORD]” for listing details.` |

#### Example (fictional listing)

`$425,000 · Austin, TX` → `18 Example Lane · 3 beds` → `Covered patio` → `DM “PATIO” for listing details.`

#### Template acceptance

The opening price matches the listing card. Delete "below market" and "cheapest in the area" when no comparable listing data exists; when the exact price cannot be made public, deliver a pending-confirmation draft.

### 02 Under Budget · `under-budget`

Competitors put the layout and the price band in one opening line, 14-second sample, slide transition. The Ima version uses the budget threshold or the layout-plus-price pairing so buyers can judge instantly whether it is worth watching.

Write `Under [BUDGET]` only when the user has stated a budget ceiling and the list price is strictly below it. If the two are exactly equal, write `At [BUDGET]` or use the exact price. With no ceiling, use `[BEDS] beds at [PRICE]`. Bathroom count is optional.

| Time | Visual | On-screen info |
|---|---|---|
| 0–3s | The main space that best evidences the layout's value | `[BEDS] beds under [BUDGET]` or `[BEDS] beds at [PRICE]` |
| 3–7s | Wide shot of the hero feature, or cut straight to a real detail | `[PUBLIC ADDRESS]` / `[EXACT PRICE]` |
| 7–12s | Reinforce the 1–2 points most worth seeing at that budget | `[VISIBLE FEATURE]` |
| 12–15s | Freeze frame on the hero feature | `DM “[KEYWORD]” for the listing.` |

#### Example (fictional listing)

Budget ceiling $450,000, list price $425,000 → `3 beds under $450K` → `18 Example Lane · $425,000` → `Covered patio` → `DM “AUSTIN” for the listing.`

#### Template acceptance

Compare exact amounts to avoid a false "under" from rounding. Reference the list price only. With no confirmed financing data, delete monthly payments, down payments, and affordability claims.

### 03 POV · `lifestyle-pov`

Competitors open on imagining yourself living there with a slow camera move, 15-second sample. The Ima version turns an abstract sense of living into one life moment the photos actually support.

Choose one action or life moment from the visible highlights. Write the emotional line so it points at a real frame before deciding whether to add a second highlight. When the photos support only one viewpoint, use a small push-in or a still frame.

| Time | Visual | On-screen info |
|---|---|---|
| 0–3s | Eye-level real shot of the hero feature | One life-image line, e.g. `Coffee out here?` |
| 3–7s | Complementary angle or detail of the same space | At most one line on a visible highlight |
| 7–12s | Cut to a second highlight if supported, otherwise hold | `[PUBLIC ADDRESS]` / `[BEDS] beds · [PRICE]` |
| 12–15s | Return to the hero feature or hold the final real shot | `DM “[KEYWORD]” to see it in person.` |

#### Example (fictional listing)

`Coffee out here?` → real shot of the covered patio → `18 Example Lane · 3 beds · $425,000` → `DM “PATIO” to see it in person.`

#### Template acceptance

Do not invent sunrise direction, views, or quietness. Generated shots must not travel beyond what the source image shows, and never manufacture immersion with altered views.

### 04 Rate It · `rate-it`

Competitors open on a direct question, 14-second sample, push-in. The Ima version gives enough visuals for a real judgment: the question holds attention, the ending earns the DM.

Anchor one specific, easy-to-answer question on a single feature. Use an A/B choice only when both options have reliable footage. Include a comment prompt at most once, in the caption; the video ends with the DM ask only.

| Time | Visual | On-screen info |
|---|---|---|
| 0–3s | Open on the most distinctive frame of the subject space | `Would you keep this [FEATURE]?` or `[A] or [B]?` |
| 3–7s | Detail of the same feature, or cut to a second genuinely comparable point | Name the options shown on screen |
| 7–12s | Chosen feature shot with breathing room, plus listing info | `[PUBLIC ADDRESS]` / `[BEDS] beds · [PRICE]` |
| 12–15s | End on one photogenic spot | `DM “[KEYWORD]” for the full listing.` |

#### Example (fictional listing)

`Fireplace or covered patio?` → show both in sequence → `18 Example Lane · 3 beds · $425,000` → `DM “DETAILS” for the full listing.`

#### Template acceptance

The opening question must be answerable from the frames shown. When the footage cannot support A/B, use a single-feature rating. Use comment count to read topic interest, and track qualified DMs separately.

### 05 Listing Teaser · `listing-teaser`

This competitor format opens with a location introduction, 20-second sample, walking through the space in order. The Ima version distills the location opening into a roughly 15-second facts-plus-highlights teaser, ordered by the best visuals.

Make address plus bedroom count the first-screen quick read, with price immediately after. Choose 1–2 of the most photogenic independent selling points; a single selling point may be shown with both a wide shot and a detail of the same space. Prefer crops and slight slides, keeping enough reading time. 

| Time | Visual | On-screen info |
|---|---|---|
| 0–3s | The exterior or hero feature that most identifies the property | `[SHORT PUBLIC ADDRESS]` / `[BEDS] beds` |
| 3–6s | Steady composition, continuing the geographic or spatial anchor | `[PRICE]`; a long address can finish displaying here |
| 6–12s | Evidence for the main feature, then decide whether to add a second | `[FEATURE 1]` / optional `[FEATURE 2]` |
| 12–15s | Freeze on the strongest image, keeping text legible | `DM “[KEYWORD]” for [DETAILS / SHOWING TIMES].` |

#### Example (fictional listing)

`18 Example Lane · 3 beds` → `$425,000` → `Covered patio` → `Brick fireplace` → `DM “PATIO” for showing times.`

#### Template acceptance

Check second by second that address, bedroom count, and exact price are all readable. Keep only 1–2 independent selling points in the whole piece, and make sure the DM promise can be delivered.

### 06 Just Listed · `just-listed`

Competitors open with a new-listing badge plus key facts, 15-second sample, with an agent end card. The Ima version puts status and location first so the freshness carries the hook.

Verify listing_status, public permission, listing date, and the timing wording the agent wants to use. If the status is unconfirmed or stale, switch to the listing teaser. Leave agent name, logo, and headshot blank unless authorized.

| Time | Visual | On-screen info |
|---|---|---|
| 0–3s | Exterior or the most recognizable real photo | `JUST LISTED` / `[CITY OR NEIGHBORHOOD]` |
| 3–7s | Main living space or a steady exterior frame | `[PUBLIC ADDRESS]` / `[BEDS] beds · [PRICE]` |
| 7–12s | Choose 1–2 real highlights | Name them by visible feature |
| 12–15s | Still listing footage, with authorized attribution overlaid | `DM “[KEYWORD]” for listing details.` |

#### Example (fictional listing)

Status verified → `Just listed · Austin, TX` → `18 Example Lane · 3 beds · $425,000` → `Brick fireplace` → `DM “AUSTIN” for listing details.`

#### Template acceptance

Reconfirm listing status at publish time. Avoid "first time on market" when the property has listing history, and avoid claims such as `Won’t last` or `Exclusive` without verification.

## Shared Knowledge Base

### Agent Input and Listing Sourcing

| Field | Minimum requirement and handling |
|---|---|
| Channel, dimensions, language | Ask first or read from the brief. When omitted, pre-build Instagram Reels, 9:16, English. Confirm before publishing the final cut. With multiple channels, adjust covers and DM paths separately |
| Address | Full street address preferred; long addresses can split across two screens. When only the neighborhood or street may be public, use the approved granularity in both visuals and caption |
| Bedroom count | Follow the agent or verified listing data. Write Studio for a studio; keep additions such as a separate office under their own name |
| Price | Confirm list price, currency, and timing. Distinguish sale from rental, and add `/mo` for monthly rent. Use the exact figure in the caption and in suitable on-screen positions |
| Listing status | Record source and verification date. Use the matching evidence for listed, price cut, coming soon, and open house. Re-verify anything time-sensitive before publishing |
| 1–2 selling points | Note the asset ID, what the frame supports, and whether it still reads clearly in a vertical crop. Pick the strongest one, then decide whether the second adds new information |
| Contact path | Agent account, DM keyword, what the DM can send, whether showings can be booked. Avoid exposing personal phone numbers or collecting sensitive data in the video |
| Agent branding | Use only authorized agent, brokerage attribution, or logos, placed per the local disclosure requirements the responsible brokerage confirms |

**Selecting selling points.** Judge by "visible at a glance, clearly differentiated, easy to explain." For example, a fireplace wide shot plus a detail count as one selling point; a covered patio and a brick fireplace can count as two. Standard white hallway shots usually belong in the full listing materials. Show the image most directly tied to the post's claim. For missing assets, inconsistent addresses, questionable prices, or unconfirmed publishing permission, keep explicit placeholders and internal status, and flag them as pending verification in the output.

**Frame handling.** Subtitles and prices are composited in the edit. Image-to-video uses low-amplitude motion within the source frame. Check door and window counts, ceiling height, hallway relationships, fixtures, the view outside, flooring, and spatial scale. If distortion appears, fall back to a crop of the original image. When concept imagery or virtual staging is needed, label live footage and concept assets separately and apply the appropriate disclosure after the brokerage team approves.

### Post Production Standards

1. **Give a reason to stay in the first 0–3 seconds.** Each post uses one opening logic only. On-screen text leads with price, address, subject, or a life moment, and the first frame opens directly on the real hero shot.
2. **Deliver facts and evidence from about 3–12 seconds.** Make sure viewers can find the address granularity, bedroom count, and list price. If all three are too long for one screen, split across two. Use at most two highlights, each with at least one clearly identifiable frame.
3. **End on one deliverable DM action.** For example `DM “PATIO” for the listing.` Use `for the floor plan` only if a floor plan can be delivered, and `for showing times` only if bookable slots exist.
4. **The cover is for browsing; the caption is for sharing and search.** Cover: 1–2 lines, with a role-clear hook on the first line. Caption: pick up the hook, then one line with address, bedroom count, and price, one or two clear lines on visual highlights, and the CTA. Use 0–3 relevant geographic or real estate tags as needed.
5. **Draw music and visuals from assets actually available.** Keep music levels controlled and add captions for spoken audio when needed. Preview per channel, keeping subtitles clear of the bottom info bar and side buttons. With no actual publishing task, deliver the storyboard, per-shot prompts, and publishing copy only.

#### Full 15-Second Example

Fictional input: 18 Example Lane, Austin, TX · 3 beds · $425,000; photos A01 exterior, A02 covered patio, A03 brick fireplace; the account can DM the full listing link and confirmed showing times.

| Time | Asset and edit | English on-screen text |
|---|---|---|
| 0–3s | A01 exterior, slight push | 18 Example Lane / 3 beds |
| 3–6s | A01 held steady | Austin, TX / $425,000 |
| 6–9s | A02 patio wide shot | Covered patio |
| 9–12s | A03 fireplace | Brick fireplace |
| 12–15s | A02 freeze frame | DM “PATIO” for showing times. |

**Cover** 18 Example Lane / 3 beds · $425,000

**Caption**

> A covered patio worth a closer look in Austin.  
> 18 Example Lane, Austin, TX · 3 beds · $425,000  
> Step outside to the covered patio or take a closer look at the brick fireplace.  
> DM “PATIO” for the listing and showing times.

#### Channel Adaptation

| Channel | Video and caption | Ending and handoff |
|---|---|---|
| Instagram Reels | Default 9:16. Lead line gives the location or the price buyers care about; preview the cover separately for the profile crop | `DM “PATIO” for the listing.` Confirm the account can receive messages first |
| TikTok | Default 9:16. Conversational questions work better; put the local name on the second line | Confirm the account can receive DMs before writing one. If restricted, point to a confirmed contact method on the profile |
| Facebook Reels / Feed | Reels use 9:16. Feed can get a separate 4:5 preview cut. Caption adds the listing facts and open-house details, if any | When the agent page has Messenger enabled, use `Message me “PATIO” for details.` |
| YouTube Shorts | 9:16. Title carries location plus layout or strongest feature | Use a verified channel profile link to point to a DM-capable channel. URLs in Shorts captions and comments are not clickable. With no handoff path, mark as pending |

Channel dimensions are production defaults. For the YouTube link mechanism, see [YouTube Help](https://support.google.com/youtube/answer/13748639).

### DM Handling and Performance Tracking

| Situation | Reply template, adjustable to brand voice |
|---|---|
| User sends the keyword | `Thanks for asking about [PUBLIC ADDRESS]. Here’s the listing: [APPROVED LINK]. Would you like the floor plan or available showing times?` Offer only the two options you can actually provide |
| User wants a showing | `Happy to help. Which works better for you: [VERIFIED SLOT A] or [VERIFIED SLOT B]?` Record the time zone and booking status |
| User asks the price or whether it is available | `The current asking price is [PRICE] as of [DATE]. I’m happy to confirm availability and send the listing.` Send only after verifying status |
| User wants similar listings | `What price range and area should I look at for you?` Match objective criteria to the request |
| Listing status has changed | State the verified current status; with consent, send available listings in the same area and price band |

Log every post by platform, post ID, publish date, template, hook, and keyword. When testing openings, keep the same listing and highlights and change only the first screen. Record the retention and completion rate the platform offers, saves, comments, de-duplicated DMs, qualified DMs asking about that specific listing, and confirmed bookings. Compare with "qualified DMs per thousand views" and "qualified DM to confirmed booking rate." Count one person once across repeat DMs on the same lead. Platform view definitions differ, so compare within the same channel. Use question posts to read topic reaction and qualified DMs to read listing intent.

### Pre-Publish Checklist

- Price, bedroom count, address, and status match across the video, caption, and DM. Long addresses are readable in full. Verify the data source and last check time.
- Every highlight is actually visible. Generated shots add or change no property facts. The agent confirms rights to the assets, music, attribution, and publishing.
- Describe the property's space, amenities, and location objectively. U.S. real estate advertising follows applicable fair housing rules; avoid expressing preference or limitation based on protected characteristics. Confirm state and local rules, agent attribution, and MLS wording with the responsible brokerage team. See [HUD guidance on advertising through digital platforms](https://archives.hud.gov/news/2024/FHEO_Guidance_on_Advertising_through_Digital_Platforms.pdf).
- Once, check subtitle placement, mute readability, whether the end screen can be read in full, that private information such as phone numbers has not slipped into frame, and that the DM path is real and working.
