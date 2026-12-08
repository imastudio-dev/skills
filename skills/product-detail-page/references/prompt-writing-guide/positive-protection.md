---
title: "Generation Prompt Banned Terms — Positive Protection Instructions and Self-Check Checklist"
summary: "Don't just write 'no text': forbid added overlays but fully preserve native printed packaging text (brand name, ingredients, labels)."
---

# Generation Prompt Banned Terms and Positive Protection Instructions (Positive Protection Instructions and Self-Check Checklist)

## 4. Required Positive Protection Instructions

### 4.1 Product Packaging Text Protection

> [!CAUTION]
> **When generating product images (especially for zero-text-overlay scenarios such as Google Display), the following positive instructions must be included at the same time:**

**Standard positive instruction (English):**

```
clean product shot with no added graphic text, captions, or button overlays,
BUT fully preserve all native printed text on the product packaging,
including brand name, product name, ingredients, and regulatory labels
```

**Standard positive instruction (when the prompt is written in another language):**

```
clean product shot with no added graphic text, headline, or button overlays,
but fully preserve all native printed text on the product packaging,
including brand name, product name, ingredient list, and regulatory labels
```

### 4.2 Why Positive Instructions Are Needed

| Problem | Cause | How a positive instruction solves it |
|---|---|---|
| The brand name on the product packaging gets erased | The model reads "no text" as removing **all** text | Explicitly separates "added overlay text" from "native printed packaging text" |
| Ingredient lists / labels disappear | Same as above | Explicitly enumerates the types of text that must be preserved |
| The product looks unrealistic | Packaging print information is missing | Preserving native text keeps the product believable |

### 4.3 Applicable Scenarios

| Scenario | Is this instruction needed? |
|---|---|
| Google Display product image | ✅ **Required** |
| E-commerce product white-background shot | ✅ Strongly recommended |
| Social media product close-up | ✅ Recommended |
| Lifestyle scene image (product in a supporting role) | ⚠️ Optional, depends on product visibility |
| Model / people-only image | ❌ Not needed |

## 5. Prompt Self-Check Checklist

Before submitting a generation prompt, check each item:

- [ ] **No platform names:** the prompt contains no platform name or abbreviation
- [ ] **No advertising terms:** no words such as ad, sponsored, promoted
- [ ] **No tool names:** no Canva, Figma, Midjourney, etc.
- [ ] **User content preserved:** brand names, slogans and prices specified by the user are kept verbatim
- [ ] **Positive instruction in place:** the product image prompt includes the packaging text protection instruction
- [ ] **Purely visual description:** all platform-related information has been converted into aspect ratio + style description

## Quality Requirements

1. **Zero tolerance:** any platform name appearing in the prompt is a FAIL, no exceptions
2. **Substitution completeness:** every removed platform or advertising term must have a corresponding visual description replacement
3. **Positive instruction mandatory:** any generation prompt involving a product must include the packaging text protection instruction
4. **User intent not lost:** the substitution process must not drop the visual effects and styles the user requested

## Prohibitions

- ❌ Using any platform name in the prompt, even if the user mentioned it in the requirements
- ❌ Mentioning competitor AI tool names in the prompt
- ❌ Using vague negative instructions such as "no text" without pairing them with a positive protection instruction
- ❌ Deleting a user-specified brand name or slogan because of the banned terms rule
- ❌ Implying or indirectly referencing a platform name in the substitute description
