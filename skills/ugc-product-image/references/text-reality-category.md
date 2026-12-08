---
title: "UGC Lifestyle Scene Product Images — Text Risk and Category Rules"
summary: "Text and handwriting risk control, UGC realism priors, spatial coherence, powered and functional products, and category rules."
---

# UGC Lifestyle Scene Product Images — Text Risk and Category Rules

## 13. Text and Handwriting Risk Control

### Product text

Visible product brand names, large labels and model text should follow the reference image as closely as possible.

If small text cannot be rendered reliably:
- reduce its prominence;
- choose an angle where it is not the visual focus;
- keep it naturally soft rather than generating obvious gibberish.

### Background text / handwriting

Incidental background writing is a high-risk UGC failure mode.

Default behavior:
- avoid readable background text unless the scene truly requires it;
- prefer blank notebook pages, partial crop, shallow but realistic distance softness, simple marks, or non-legible writing areas;
- never fill a notebook with fake pseudo-script characters just to make the frame look “busy.”

If handwriting is specifically required:
- uneven baseline;
- small variation in character size;
- irregular spacing;
- natural stroke pressure;
- subtle differences in ink density;
- minor human corrections or line drift;
- not typeset, not perfectly aligned, not repeated character shapes.

Paper, ink and pen must have separate material response:
- paper = diffuse;
- ink = darker, attached to paper, slightly varied density;
- pen = independent specular highlight and contact shadow.

If reliable handwriting cannot be produced, remove readable handwriting rather than exposing an obvious AI tell.

---

## 14. UGC Reality Prior: Avoid the “AI Lifestyle Photo” Look

A believable UGC image should feel observed, not art-directed to perfection.

Prefer:
- ordinary home/office surfaces;
- believable object placement;
- small framing imperfections;
- realistic spacing between objects;
- mild exposure variation;
- natural smartphone sharpness;
- realistic, not exaggerated depth of field;
- subtle microtexture;
- slight asymmetry.

Avoid:
- perfect showroom staging;
- generic luxury lifestyle backgrounds;
- excessive golden-hour glow;
- over-clean surfaces with no believable use context;
- symmetrical stock-photo composition;
- unnaturally smooth hands;
- plastic-looking materials;
- overdone bokeh;
- HDR-like global clarity;
- commercial product hero lighting;
- fake lens blur disconnected from distance.

Do not add fake grain, noise or low resolution to simulate UGC. Realism comes from scene physics, material response, camera logic and ordinary-world imperfection.

### Group B restrained camera-grain rule

Group B may include a barely visible amount of uniform camera sensor grain to support natural smartphone capture. This is an image-level capture
artifact only, not a product attribute.

Use language equivalent to:

`subtle sensor grain, barely visible, extremely restrained, low amplitude, uniform across the frame, no product-surface noise, no added scratches or dirt, preserve product texture and edge clarity`

The grain must remain invisible at normal viewing size and only become faintly detectable on close inspection. Never apply it selectively to the
product, fabric, weave, coating, logo, controls or other product details. Do not use grain as a substitute for real material texture, wear or damage.

---

## 15. Spatial Coherence

Product, hand, pet and environment must occupy the same 3D world.

Check during prompt construction:
- shared perspective;
- shared color temperature;
- coherent depth;
- proper occlusion;
- contact shadows;
- support/load relationship;
- environmental reflections;
- edge integration;
- no cutout look.

For hand-held products:
- finger wrap and grip must match the object geometry;
- hand highlights should usually be softer than glossy product highlights;
- hand skin keeps subtle pores/creases;
- no waxy or plastic skin.

---

## 16. Powered and Functional Products

If an electrically powered device is visibly operating, the scene must plausibly explain power.

Examples:
- visible cable;
- plug and socket;
- charging connection;
- physically plausible concealed cable path if the product design supports it.

If no power relationship can be shown or inferred, depict the device as not visibly operating.

For pet fountains:
- water flow follows gravity;
- water outlet connects plausibly to the fountain body;
- base supports the device;
- tray, tank, outlet and power relationship remain coherent.

---

## 17. Category Rules

### Keyboard
- flat on desk by default;
- build a Numeric Dimension Lock from reference evidence before scene generation;
- preserve real-world width, depth and body thickness relative to hands, laptop and desk;
- explicit Camera Geometry Lock is mandatory;
- use normal-perspective framing rather than an ultra-wide close view;
- keep long keyboard edges visually straight with only mild natural perspective convergence;
- preserve row/column structure;
- preserve functional zones and special keys;
- no floating or unsupported upright pose;
- natural room/window light must participate in shaping the keyboard;
- RGB is secondary accent light only.

### Pen / pencil
- preserve tip, grip, transparent section, clip and label topology;
- clip stays outside the barrel;
- tip contacts paper during writing;
- do not fuse or intersect parts.

### Cup / tumbler
- keep realistic capacity and body proportion;
- cup rests on a surface or is clearly held;
- use invisible off-camera indoor light to create subtle real material reflection;
- do not generate visible “light effects” as the main subject.

### Hand cream / tube packaging
- never float;
- place on believable bathroom vanity, bedside table, desk, bag, sink counter or hand-held context;
- preserve real tube creases/dents;
- avoid generic AI luxury backgrounds;
- large English packaging text should remain readable when prominently shown.

### Pet bed
- pet presence is optional unless required;
- if a pet sits in the bed, cushion deformation and weight distribution should look real;
- do not force the same pet into both groups.

### Pet water fountain
- preserve tank, tray, outlet, water window, base and power relationship;
- if running, explain power;
- at least one group should retain a clean product-focused shot;
- at least one group should include a high-quality material/detail close-up;
- do not repeat the same pet in both groups unless explicitly requested.

---
