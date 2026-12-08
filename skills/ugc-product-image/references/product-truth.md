---
title: "UGC Scene Product Image — Product Truth and Anchoring"
summary: "Product Truth Record, dimension profile, Geometry/Topology cards, Product Lock Package, source lineage lock, and reference isolation rules."
required: true
---

# UGC Scene Product Image — Product Truth and Anchoring

## 5. Product Truth Record

Analyze all uploaded product references before image generation.

For each product, create one persistent Product Truth Record shared across all six outputs.

Record:
- overall silhouette;
- length/width/height ratio;
- thickness and corner radius;
- material and surface finish;
- primary/secondary color;
- logo and major readable text;
- buttons, ports, lids, clips, stands, handles, spouts, windows and seams;
- repeating patterns, grids, key rows and holes;
- visible wear, scratches, fingerprints, creases and aging;
- transparent/translucent regions;
- unknown or occluded structures.

Each item is tagged:
- `confirmed`: directly visible in references;
- `inferred`: supported by multiple views or reliable scale cues;
- `unknown`: insufficient evidence.

Never turn `unknown` into an invented feature.

### Dimension Profile

Estimate real-world dimensions before generation.

Priority:
1. user-provided official or measured dimensions;
2. dimensions visible on packaging/manual;
3. reliable standard object reference;
4. hand, phone, port, keyboard, desk, floor tile, outlet or other real-world scale cue;
5. estimated range with reduced confidence.

The Dimension Profile must contain numeric ranges whenever enough evidence exists:
- width / length;
- depth;
- height / body thickness;
- diameter or capacity when relevant;
- confidence level;
- evidence used to infer each value.

Never present an inferred value as an official dimension. If confidence is low, use a wider range and mark it clearly.

Use the Dimension Profile twice:
1. **before generation** to constrain scene scale relative to hands, laptops, desks, cups, pets and other real-world objects;
2. **inside the prompt** as a Numeric Dimension Lock so the model does not re-guess product size from the new background.

For structured products such as keyboards, power banks, remotes, cases and compact electronics, the Numeric Dimension Lock is mandatory whenever a credible range can be inferred.

Use the Dimension Profile to prevent the generated object from becoming too large, too small, stretched, compressed, thickened or deformed.

---

## 6. Geometry Card and Topology Card

### Geometry Card

Required for repetitive or structured products such as:
- keyboards;
- remotes;
- calculators;
- control panels;
- button arrays;
- grids;
- ports;
- vent patterns.

Record:
- total aspect ratio;
- border thickness;
- row/column count when visible;
- zone layout;
- spacing;
- key/button size relationships;
- special-size components;
- perspective direction.

Never treat a keyboard layout as a free texture.

### Topology Card

Required for multi-part products such as:
- pens;
- bottles;
- cups;
- pet fountains;
- phone accessories;
- hinged or modular products.

Record:
- which part connects to which;
- which part sits inside/outside another;
- contact surfaces;
- load-bearing surfaces;
- visible boundaries;
- parts that must never intersect or fuse.

---

## 7. Product Anchor and Product Lock Package

Select one reference image as the primary product anchor, preferably:
- front view;
- slight top-down view;
- complete silhouette;
- minimal occlusion;
- clearly visible repetitive structure.

Build one Product Lock Package containing:
- anchor reference;
- identity record;
- dimension profile;
- geometry card;
- topology card;
- material baseline;
- major text/logo baseline.

All six images reuse the same Product Lock Package.

Do not reinterpret the product from scratch for each scene.

### Source Lineage Lock — mandatory for two-group generation

Keep three source classes separate for the entire run:

- `ORIGINAL_REFERENCE_SET`: the user's uploaded product images, in their original order. This is the only source of product identity truth.
- `GROUP_A_OUTPUTS`: images generated for A1/A2/A3. These are outputs, not replacement product references.
- `GROUP_B_OUTPUTS`: images generated for B1/B2/B3. These are outputs, not replacement product references.

Analyze `ORIGINAL_REFERENCE_SET` once and create one Product Truth Record and one Product Lock Package before generating either group. Reuse that
record and package for Group A and Group B. Do not re-analyze Group A outputs to reconstruct the product truth before starting Group B.

For every group-generation request, bind the original reference set explicitly and keep the group label separate from the reference identity:

- product identity source: `ORIGINAL_REFERENCE_SET`;
- scene source: the current group's A1/A2/A3 or B1/B2/B3 plan;
- prior outputs: optional review context only, never a product-reference substitute.

Before submitting each group, verify that every product-reference slot still points to `ORIGINAL_REFERENCE_SET`, that the group label is correct,
and that no generated output has been inserted into the product-reference list. If lineage is ambiguous, rebind the request to the original reference
set and continue. Stop only when the original reference set cannot be resolved; do not silently guess, swap in a generated output, or restart analysis
against an output image.

---

## 8. Reference Element Isolation

Reference images may include non-product elements.

Classify them as `CONTEXT_ONLY` unless explicitly required:
- people;
- hands;
- pets;
- desks;
- rooms;
- notebooks;
- cups;
- plants;
- other products;
- background props.

A cat appearing in a cat-bed reference does not mean every generated image must include the same cat.

A desk appearing in the keyboard reference does not mean the same desk must be copied.

The reference grounds the product first; the Skill separately plans the new scene.

### Background Differentiation Lock — mandatory

Do not reuse, reconstruct, or closely imitate the user's original reference background in newly generated images. Product identity may be grounded tightly in the reference, but the environment must be newly staged.

You may preserve the same **scene category** or **lifestyle mood** (for example: office, bathroom, bedroom, kitchen, home desk, café-like workspace), but the generated image must use a clearly different real-world environment.

The new background must differ in several concrete ways, such as:
- spatial layout and room geometry;
- furniture and support surfaces;
- wall, floor, desk, cabinet or countertop materials;
- windows, doors, outlets and architectural features;
- props and their placement;
- clutter pattern and object spacing;
- primary lighting direction and ambient-light relationship.

Changing only the camera angle, crop, lens position, or one small prop is **not sufficient**. The result must not look like the product was cut out from the original image and photographed again in the same room.

Target outcome:

**same real product, photographed in another contextually appropriate but obviously different real location.**

For a two-group output, avoid making both groups copies of the reference environment. If Group A remains near the original scene category, Group B should normally move to a distinctly different but product-appropriate environment.

### Group A subject-only reference rule — mandatory

For every Group A prompt, explicitly state that the uploaded reference images are used to preserve the product subject only: silhouette, geometry,
color, material, branding, visible parts and scale cues. The uploaded room, floor, wall, furniture, props, people, pets, lighting direction,
camera framing and background composition are `CONTEXT_ONLY` and must not be copied.

Group A must be staged in a newly selected environment. Do not repeat any distinctive reference-background combination, including the same room
layout, support surface, door, cabinet, floor pattern, wall treatment, prop arrangement or light direction. Changing only the crop, camera angle or
one prop is insufficient. The Group A prompt must contain a short negative clause equivalent to: "preserve the product subject, replace the entire
reference background; do not recreate the uploaded room or scene."

---
