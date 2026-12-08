---
title: "portrait_field_map Structure"
summary: "Slot-filling schema for Casting Builder / Production Builder: identity, facial anatomy, hair, skin realism, camera and constraints."
---

# portrait_field_map Structure

Used for slot filling in Casting Builder / Production Builder. Fields must preserve the user's explicit input; leave uncertain values empty and do not hard-code anything.

```json
{
  "input_route": "digital_human_only | digital_human_with_product | handoff_pure_product",
  "output_intent": "raw_agency_casting | professional_model_identity | brand_ambassador_model | product_display_portrait | scene_portrait | generic_portrait | three_view_reference | video_reference",
  "product_analysis": {
    "product_type": "",
    "risk_flags": {
      "liquid": false,
      "package_text": false,
      "reflective": false,
      "transparent": false,
      "small_object": false,
      "complex_structure": false
    },
    "display_mode": "handheld | near_face | on_table | in_use",
    "scene_fit": "",
    "product_integrity_constraints": [],
    "defaulted_fields": []
  },
  "casting_builder": {
    "identity": {
      "sex": "",
      "age": "",
      "ethnicity_region": "",
      "skin_tone": ""
    },
    "facial_anatomy": {
      "face_shape": "",
      "jawline": "",
      "cheekbones": "",
      "brow_bone": "",
      "eye_shape_or_color": "",
      "nose_bridge_or_type": "",
      "lip_volume": "",
      "chin": ""
    },
    "hair": {
      "hair_color": "",
      "hair_style": "",
      "parting": "",
      "hairline_realism": ""
    },
    "model_direction": {
      "casting_for": [],
      "endorsement_role": "",
      "category": "",
      "campaign_context": "",
      "tone": "",
      "agency_level": ""
    },
    "identity_locks": []
  },
  "production_builder": {
    "skin_realism": {
      "makeup_level": "",
      "pore_visibility": "",
      "asymmetry": "",
      "retouch_level": "",
      "oil_or_highlight_control": ""
    },
    "wardrobe": "",
    "scene": "",
    "aesthetic": {
      "industry": "",
      "brand_direction": "",
      "commercial_tone": ""
    },
    "camera": {
      "framing": "",
      "lighting": "",
      "background": "",
      "lens": "",
      "aperture": "",
      "angle": ""
    },
    "constraints": {
      "hard_locks": [],
      "brand_safety": [],
      "negative": []
    }
  }
}
```
