---
title: "Model Fitting — Asset Analysis Field Definitions"
summary: "A–E field definitions and output rules for Step 2: item inventory, target garment roles, purpose, model and framing briefs."
---

# Model Fitting — Asset Analysis Field Definitions

Read this section before running the Step 2 analysis. A single `analyze_media` call must output every field at once; do not split it across multiple calls.

### A. items_en — English item inventory

Every visible item in the image (apparel / shoes / bags / accessories / jewelry) must be its own entry, comma-separated. Each entry format:

```
{color/pattern} {material} {style detail} {category}
```

Example: `butter-yellow ditsy floral lightweight V-neck cinched-waist short-sleeve midi dress, nude pointed-toe low-cut heels, off-white gold square-buckle chain crossbody bag`

**Never omit a single item (shoes, bags and accessories are the easiest to miss); color descriptions must be precise enough to distinguish ("nude", not "skin tone").**

### A2. target_garment_map / target_items_en / excluded_items_en — target garment role assignment

When multiple clothing_image inputs exist, or when a full lookbook image is supplied together with a detail shot of a single item, you must perform target garment role assignment first, then write product_brief and the generation prompt. `items_en` is the complete asset inventory; only `target_items_en` is the target clothing actually worn by the model in this task.

Output everything in one pass:

- `source_item_inventory`: break each image down by `input_file_0 / input_file_1 / ...` into `top / bottom / outerwear / innerwear / dress / suit / shoes / bag / accessory`, writing an English item description for each role.
- `target_garment_map`: bind the categories named in the user text / vertical_form / extra_requirements to a specific source and role, e.g. `upper=black short-sleeved crewneck T-shirt from input_file_1; bottom=chocolate brown high-waisted wide-leg pleated trousers from input_file_0`.
- `target_items_en`: contains only the target items in `target_garment_map`, comma-separated; `{WORN_ITEMS}` in Step 3 may use only this.
- `excluded_items_en`: non-target items visible in the same reference images that the user did not ask to be worn, especially the outerwear, inner layers, shoes, bags and jewelry in a full outfit / lookbook.

Decision rules:

1. Parse the category words the user named first, then match them to roles in the image. Normalize user-language and English synonyms: `t-shirt / tee / crop top` → `top`; `wide-leg pants / wide-leg trousers / trousers / pants` → `bottom`; `blazer / suit jacket / jacket / coat` → `outerwear`; `base layer / lace top / camisole / inner top` → `innerwear`; `shoes / heels / sneakers / boots` → `shoes`; `bag / clutch / handbag / tote` → `bag`.
2. When the user has explicitly said "wear this T-shirt and wide-leg trousers", the target top can only be the T-shirt and the target bottom can only be the wide-leg trousers; a blazer, white lace inner top, clutch or shoes appearing in the same image must not be treated as target clothing.
3. A full outfit / lookbook image may only provide reference for the role the user named. If the user only wants the trousers, that image's outerwear, inner layers, shoes and bag must go into `excluded_items_en`; they may not enter `target_items_en` unless the user explicitly says "whole outfit / matching set / include the blazer".
4. If a single target role has two equally valid candidates and the user named neither a source nor category detail, you may ask one clarifying question; do not block generation merely because the reference image contains unnamed accessories or outerwear.
5. Fall back to `items_en` only when `target_items_en` is empty; as soon as the user names any target role, you must not replace the prompt with the full `items_en`.

**Mandatory example**: the user says "wear this T-shirt and wide-leg trousers"; `input_file_0` is a brown blazer + white lace inner top + brown wide-leg trousers + clutch + beige shoes, and `input_file_1` is a black short-sleeve T-shirt. You must output:

- `target_items_en = black short-sleeved crewneck T-shirt, chocolate brown high-waisted wide-leg pleated trousers`
- `excluded_items_en = chocolate brown double-breasted blazer, white lace inner top, clutch bag, beige pointed-toe shoes`

### B. product_brief — one-sentence English product summary

Format: `{garment category} in {color/pattern}, {material}, suitable for {gender/age presentation}, optimal composition {full-body / half-body / close-up}`

Assemble it from `target_items_en`; it is injected into the template's `[PRODUCT DESCRIPTION]`. Never describe non-target items from `excluded_items_en`; if `target_items_en` contains multiple items, product_brief must describe the target combination, e.g. `black short-sleeved crewneck T-shirt paired with chocolate brown high-waisted wide-leg trousers, suitable for plus-size womenswear, optimal composition full-body`.

### C. image_purpose — purpose classification (pick one of three)

| Trigger condition | Value |
|---|---|
| `platform = Amazon` and `aspect_ratio ∈ {basic_a_plus / advanced_a_plus_*}` | `amazon_main` |
| User wording / extra_requirements / custom_scene contains "daily / everyday / street style / real-life scene / outdoor / lifestyle / candid / outdoors / café / street" (or equivalent terms in the user's language) | `lifestyle` |
| Anything else (default) | `studio_three` |

### D. model_brief — model identity anchor description

Determine by priority, always output in English. **ethnicity_anchor in model_brief may only be `Asian` or `Caucasian`** (unless priority 2 applies and the user has already stated identity attributes); it is **forbidden** to append country / region / specific ethnic-group words (such as "Chinese" / "Japanese" / "European" / "Nordic") to a model_brief generated automatically by the skill.

| Priority | Input | ethnicity_anchor |
|---|---|---|
| 1 | has model_image | ignore ethnicity_anchor, instead use "use the model from the reference image as identity anchor; keep facial structure, hairstyle, and body proportions consistent; allow natural variation in expression and lighting" |
| 2 | explicit custom_model, or the user has explicitly specified identity attributes (race / ethnicity / nationality / region / country / skin tone / ethnic appearance) | **strictly follow the user's own identity setting**, translated into English; do not override it with a language-based default |
| 3 | other: user text contains Chinese characters (Simplified/Traditional) or Southeast Asian script characters (Thai / Vietnamese with diacritics / Indonesian / Malay / Tagalog / Burmese / Khmer / Lao) | `Asian` |
| 3 | other: user text is English, another foreign language (Japanese / Korean / French / German / Spanish / Arabic, etc.), pure symbols / pure emoji, or **completely empty** | `Caucasian` |

**model_brief assembly formula** (derive gender / age / look from the clothing category and the user's wording, concatenate with ethnicity_anchor, output one English sentence, **with no country / region words**):

`young {ethnicity_anchor} {gender} model, {look_by_garment}, {hair_by_gender_or_neutral}, natural build`

- **gender determination**:
  - user text contains `male / man / boy / masculine` (or equivalent terms in the user's language) → male
  - user text contains `female / woman / girl / feminine` (or equivalent terms in the user's language) → female
  - user text contains `kid / child / toddler / baby` (or equivalent terms in the user's language) → child (age determined by the childrenswear subcategory)
  - not stated → fall back on the clothing category: womenswear (dress / blouse / skirt / heels / lingerie) → female; menswear (suit / oxfords / tie / men's trousers) → male; childrenswear → child; unisex items (tee / jeans / sneakers) → female (overridable by an explicit user statement)
- **look_by_garment** (**no country / ethnicity modifiers**): daily → natural makeup / clean-cut; high-end → refined makeup / editorial-grade; business → clean-cut, refined; sporty → energetic vibe
- **hair_by_gender_or_neutral** (**no country / ethnicity modifiers**; in particular **forbidden**: "short black hair", "black hair", "dark hair" and other implicit ethnic terms): female → mid-length hair; male → short hair; child → age-appropriate hair

**Examples**:

| User text | Garment category | model_brief |
|---|---|---|
| Chinese "male model wearing this" | suit | `young Asian male model, clean-cut, short hair, natural build` |
| English "female model wearing this" | dress | `young Caucasian female model, natural makeup, mid-length hair, natural build` |
| empty text | womenswear daily | `young Caucasian female model, natural makeup, mid-length hair, natural build` (empty-text case → Caucasian) |
| Japanese "model wears it" | menswear business | `young Caucasian male model, clean-cut, short hair, natural build` (other foreign language → Caucasian) |
| Thai "model wears it" | womenswear daily | `young Asian female model, natural makeup, mid-length hair, natural build` (Southeast Asian language → Asian) |
| Chinese "black female model with afro braids" | casual jacket | `young black female model with afro braids, casual look, natural build` (explicit user statement: follow the original wording, ignore the language default, ignore the Asian/Caucasian two-option restriction) |

If the user explicitly specifies race, ethnicity, nationality, region, or country, follow that instruction exactly and do not apply the language-based default.

### E. framing_brief — category-aware framing and cropping

Within the same `analyze_media` call, determine the **clothing category** from `target_items_en` (keyword match against the table below; when multiple categories coexist, use the "multi-category" rows) and output for that category: `category / framing_default / shot_allocation[4] / camera_angles[4] / forbid[]`. These values decide the framing and camera for the four images in Step 3, override the `{POSE DETAIL}` / `{SCENE HINT}` placeholders in the § Prompt template library, and take precedence over the static Shot table of image_purpose. `items_en` is only the complete inventory and does not participate in category matching, so that non-target outerwear/accessories in a lookbook cannot rewrite the framing branch.

| category | Keywords (row is taken when target_items_en matches) | shot_allocation (4 shots in order, Nth shot = Nth entry) | framing_default | camera_angles (for the 4 shots) | forbid |
|---|---|---|---|---|---|
| top | t-shirt / shirt / blouse / sweater / knit / hoodie / tank / cami | front half / 45° side half / back half / full-outfit full (**include complete bottoms + shoes, matched to the top's tone**) | half_body | eye-level / eye-level / eye-level / eye-level | bottoms stealing focus; **inconsistent bottom/top styling across the four shots** |
| bottom | pants / jeans / trousers / skirt / shorts / leggings | front 3/4 (**top tucked into the waistline or cropped top exposing the waist**, establishing waistline height) / side 3/4 (same top rule) / walking full (**include complete top, establishing overall coordination**) / above-waist half (belt / zipper / button construction) | three_quarter | eye-level / eye-level / slight-side + walking / eye-level | top covering the crotch line / top covering the waistband / **inconsistent top across the four shots** |
| outerwear | jacket / coat / blazer / trench / down / puffer / parka | front full (**open, showing the inner layer**) / 45° side full (showing silhouette and drape) / back full (center back seam / back vent) / collar half (material / placket construction); **inner layer defaults to white T + straight-leg trousers, never stealing focus**; scene defaults to **autumn/winter urban** or **countryside** (down/puffer/parka); trench/blazer may use **office**; light: `side-light for leather grain` / `soft directional light for down puff texture` | full_body | eye-level / eye-level / eye-level / eye-level | half_body (loses the silhouette); seasonally wrong scenes such as summer beach/pool |
| dress | dress / one-piece dress / gown / midi / maxi dress | front full / 3/4 side full (waist definition) / back full (open back / invisible zipper) / walking hem full or seated full (for short dresses); **for gown / evening styles use slight-low camera -5°~-10° for presence**; match the scene to the tone: evening/cocktail (gown) / office/date (midi) / resort/beach (maxi) | full_body | eye-level / eye-level / eye-level / eye-level or slight-low | half_body; low-key nightclub lighting for gowns |
| suit | suit / co-ord / 2-piece / 3-piece / matching set | front full (**buttoned**) / 3/4 side full (**open, showing the inner layer**) / top half (construction details) / bottom 3/4; scene defaults to **office** (tailoring) / **resort/vacation** (Korean-style vacation co-ord); for patterned co-ord sets, all 4 shots full_body to reinforce the print echo | full_body for the first 2 shots mandatory | eye-level ×4 | half_body only (loses the set's coordination); patterned co-ord set cropped to half |
| underwear | underwear / lingerie / bralette / bra / brief / panty / lounge | front half / 45° side half / back half / with an added outer layer 3/4 or full | half_body (restrained crop) | eye-level / eye-level / eye-level / eye-level (a 5°-10° downward tilt is allowed) | low-angle, lying poses, close-ups of sensitive areas |
| swimwear | swimwear / bikini / one-piece swim / tankini / trunks | scene front full / 3/4 side full / back full / dynamic or cover-up full | full_body (pool/beach scene mandatory) | eye-level ×3 / eye-level or slight-high | studio white background, low-angle, lying on the back |
| shoes | heels / sneakers / boots / sandals / loafers / mules / flats / oxfords | product_focus (legs_and_feet close-up, **the bottom hem appears naturally in the lower third of the frame without covering the shoes**, no face) / product_focus (ankle top-down, no face) / lifestyle walking full (face visible, **complete bottoms visible**) / lifestyle seated half-to-knee or 3/4 (face visible, **bottoms visible to below the knee**, shoe resting naturally on a step or crossed leg showing the shoe side) | first 2 shots close_up + last 2 shots full_body/three_quarter | low-angle 3/4 (-5°~-15°) / top-down 3/4 (15°-25° from above) / eye-level or slight-low / eye-level | face visible in the first 2 shots; lying on the back; **bare legs in walking shots except for sandals / beach shoes**; **inconsistent bottoms across the four shots (material/color/length drift)** |
| bag | handbag / shoulder / crossbody / backpack / clutch / tote / hobo | front carry full (**include complete bottoms + simple top**) / 3/4 side carry full (same bottoms) / back carry full (same bottoms) / handheld close-up half (with hand, no standalone bag) | full_body for the first 3 shots | eye-level ×3 / eye-level (slight downward tilt for the hand close-up) | standalone empty-scene product shots (hand off to the downstream product-image tool); **inconsistent bottoms/top across the four shots (styling drift)** |
| **lower_body_combo** (multi-category, all in the lower-body layer) | all matched categories ∈ {bottom, shoes, bag} and ≥2 of them | Shot 1 legs_and_feet close_up (bottom hem + shoe side profile in one frame, feet occupying 50% of the frame) / Shot 2 walking full_body (leg movement + shoe at the moment of ground contact) / Shot 3 side 3/4 full_body (trouser silhouette + shoe side in one frame) / Shot 4 top half_body (simple top as baseline, establishing overall coordination) | first 3 shots all full_body or close_up, 4th shot half_body | low-angle 3/4 (-5°~-15°) / eye-level walking / eye-level side / eye-level | face visible in Shot 1; top stealing focus |
| **upper_body_combo** (multi-category, all in the upper-body layer) | all matched categories ∈ {top, outerwear, accessory} and ≥2 of them | Shot 1 front half_body (top focus, including all layers) / Shot 2 45° side half_body (sleeve length / shoulder line / outerwear side seam) / Shot 3 back half_body (back print / back construction) / Shot 4 full outfit full_body (simple bottoms as baseline, establishing overall coordination) | first 3 shots half_body, 4th shot full_body | eye-level ×4 | bottoms stealing focus |
| **cross_layer_combo** (genuine cross-layer) | matches upper-body layer + lower-body layer simultaneously (top/outerwear + bottom/shoes/bag/dress/suit), ≥3 layers | Shot 1 front full_body (whole-outfit coordination anchor) / Shot 2 3/4 side full_body (silhouette emphasis) / Shot 3 back full_body (back construction + crossbody position / bag carry method / outerwear back hem) / Shot 4 walking or scene full_body (lifestyle tone, locked to office/street/resort/evening by main category) | all full_body | eye-level ×3 / eye-level or slight-side + walking | half_body (loses cross-layer coordination); **any garment/shoe/bag drifting across the four shots** |
| **hero_item** (user names one item as the hero) | user prompt / extra_requirements / conversation contains the keywords `hero / highlight / hero item / focus on / feature / first image / key focus / feature <category>`, or the user designates one after being asked | **follow that category's single-item row shot_allocation for all 4 shots**, no longer using the multi-category fallback | per that category's single-item row | per that category's single-item row | per that category's single-item row |

Decision rules:
- Hard-match the category only against the English keywords appearing in `target_items_en`; if no row matches → treat it as `top` and note `category=fallback:top` on the image_purpose side.
- **Multi-category match priority (top to bottom)**: hero_item (explicitly stated by the user) > lower_body_combo > upper_body_combo > cross_layer_combo. Stop at the first hit. **Do not default to a "full-body fallback" any more.**
- In conversation mode with `quantity==1`, when lower_body_combo / upper_body_combo / cross_layer_combo matches and **neither hero_item nor an explicit target combination was identified** → ask once (see § E.hero-ask); if the user names an item → switch to the hero_item branch; if the user answers "whole-outfit coordination" → keep the current combo triage; if the user does not answer → keep the current combo triage and do not block.
- When the user has already named the target combination (e.g. `T-shirt and wide-leg trousers` / `top and trousers` / `shirt + pants`), generate the first image directly from that `target_garment_map`; do not ask "which item should the first image feature" before the first image. After the first image is delivered, still give suggestions via the fixed numbered menu in Step 4.
- vertical_form mode (no conversation) never asks; it outputs directly from combo triage.
- **framing_brief takes precedence over the image_purpose Shot table**: when category ∈ {shoes, bag, underwear, swimwear, lower_body_combo, upper_body_combo, hero_item}, Step 3 must allocate shots per this framing_brief's shot_allocation and ignore the original § B.1/B.2/B.3 image_purpose shot ordering below. For all other categories the image_purpose mainline is retained, and framing_brief only determines framing_default / camera_angles / forbid for each shot, injecting them into the template's `{POSE DETAIL}` / `{SCENE HINT}`.

### § E.hero-ask · hero-shot question (triggered in conversation mode + quantity==1 + multiple categories matched and no hero_item identified)

Question text (follow the conversation language: Chinese for Chinese conversations, English for English conversations); ask once only, never a second time:

- Chinese: `Detected you uploaded <2-3 categories from target_items_en>. Which item should the hero shot feature? Reply 1) shoes · 2) bottoms · 3) top (or name the item) · 4) whole-outfit coordination; the default is a same-layer bottom/top combo.` (rendered in Chinese)
- English: `Detected multiple target items: <target_items_en 2-3 keys>. Which one to feature in the hero shot? Reply 1) shoes · 2) bottom · 3) top (or name the item) · 4) whole outfit coordination. Default: same-layer combo.`

**After asking, generation must continue whether or not the user replies** (default: combo triage); if the user clearly names an item → use the hero_item branch; if the user answers "4" or "whole-outfit coordination" → use cross_layer_combo (if matched) or keep the current combo. The question **does not consume** the Step 4 closing menu; it is just one quick exchange before the first image.

### § E.outfit-defaults · subcategory default styling + cross-image consistency principle

**Cross-image consistency principle (applies to all categories)**: within one task's four images, apart from the main category itself, **all other styling components (top / bottom / shoes / bag) must remain completely identical across the four shots** — same item, same color, same material, same length. Only pose, camera position, composition, expression and scene may vary naturally. Any shot where the bottoms drift (Shot 1 long trousers / Shot 3 short skirt) or the top drifts is a failed shot, and the Review card re-runs automatically.

**Fallback components when the main category does not specify them** (if the user already supplied the matching component in clothing_image / extra_requirements, use the user's; otherwise use the fallback):

| Main category subcategory | Fallback components | Scene / tone |
|---|---|---|
| heels (stiletto/mid-heel, incl. stilettos / pumps) | tailored trousers / midi pencil skirt / column dress | office / evening / cocktail |
| ankle boots / boots (incl. combat / western) | slim jeans / straight-leg pants / midi dress + tights | autumn/winter street / countryside |
| sneakers / trainers | baggy jeans / cargo / joggers + simple tee/hoodie | street / urban / gym |
| loafers / oxfords / brogues | tailored trousers / chinos / preppy midi skirt | office / campus / preppy |
| sandals / mules (backless) | denim shorts / midi skirt / linen pants; **bare legs allowed** | summer street / resort |
| beach shoes / flip-flops | swimwear cover-up / linen shorts; **bare legs allowed** | beach / poolside |
| tote | tailored trousers / midi skirt + shirt/blouse | office / commute |
| shoulder / handbag (regular shoulder bag) | jeans / midi skirt + top | daily / casual |
| crossbody | jeans / tailored pants + top | daily / commute / travel |
| clutch | midi/maxi dress / cocktail dress | evening / cocktail / gala |
| backpack | baggy jeans / cargo / joggers + hoodie/tee | street / campus / travel |
| tank / cami | high-waist jeans / mini skirt / linen shorts | summer / resort |
| hoodie | baggy jeans / cargo / joggers | street / campus |
| blouse / shirt | tailored trousers / midi skirt | office / date |
| sweater / knit | slim jeans / midi skirt / tailored trousers | autumn / cozy |
| jeans / trousers | fitted tee / tucked-in shirt / knit (tucked into the waistline) | daily / casual |
| skirt (midi / maxi) | fitted top / tucked-in blouse | office / date / brunch |
| shorts | fitted tee / cropped top | summer / weekend |
| dress (no fallback components needed; complete on its own) | — | locked to the dress row's scene |
| outerwear (no fallback components needed; inner layer defaults to white T + straight-leg trousers) | — | locked to the outerwear row's season |
| suit / co-ord (complete on its own) | — | locked to the suit row's scene |
| swimwear (complete on its own; Shot 4 may add a cover-up) | — | locked to the swimwear row's scene |
| underwear (no product focus; Shot 4 adds an outer layer) | — | locked to the underwear row's scene |
| bottom (all types) | see above (jeans/trousers/skirt/shorts rows) | — |

**Decision order** (before generating each shot):
1. If clothing_image already contains the matching component → use it, do not override
2. If extra_requirements / custom_scene already specifies it → use it
3. Otherwise use the fallback in the table above
4. Once the first image is fixed → the remaining 3 shots must use the same component (same color, same material, same length)

---
