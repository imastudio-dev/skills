---
title: "Industry Role Adapters — General Rules, Selection Logic, and Common Realism Lock"
summary: "Base layer of the industry role adaptation framework: adapter selection rules, unified output format, and the Common Human Realism Lock."
---

# Industry Role Adapter Knowledge Base V1.0

> File purpose: for invocation by Agents / Skills covering portrait generation, image generation, video generation, product image generation, UGC ad generation, real estate video generation, and similar tasks.
> Core objective: on top of "common human realism", supply each industry role with its own person identity, appearance, wardrobe, motion, camera, environment relationship, selling point expression, and forbidden items.
> Current version covers 3 high-frequency commercial roles: real estate presenter, e-commerce model, UGC creator.

---

## 0. How to Use

This knowledge base is not a standalone content-generation Prompt; it is a **Role Adapter Layer**.
It should be invoked by a business Skill and combined with the task-specific knowledge base.

Recommended invocation chain:

```text
User input
  ↓
Task classifier: determine business type / role type / output type
  ↓
Common human portrait knowledge base: guarantee the person is realistic, consistent, natural
  ↓
Industry role adapter: guarantee the person's role fits the business scenario
  ↓
Business Skill: selling points, scripts, camera, platform rules for real estate / e-commerce / UGC
  ↓
Prompt Compiler: output the final image / video generation Prompt
```

### 0.1 Adapter Selection Rules

```text
If the user request contains:
- listing, house, home, mansion, apartment, rental, sale, Airbnb, homestay, broker, realtor, property tour, property listing, real estate agent
Invoke: Real Estate Presenter Adapter

If the user request contains:
- product image, hero image, detail image, clothing model, fitting, outfit styling, accessories, Amazon, Shopify, TikTok Shop, A+, white-background shot, product display
Invoke: Ecommerce Model Adapter

If the user request contains:
- UGC, recommendation post, talking-head voiceover, review, unboxing, TikTok ad, real user, before after, lifestyle sharing, review, testimonial, creator
Invoke: UGC Creator Adapter
```

### 0.2 Unified Output Format

After invocation, each adapter should output the following structure to the business Skill:

```text
[Role Definition]
Role definition

[Use Cases]
Applicable scenarios

[Appearance Standard]
Appearance standard

[Wardrobe Standard]
Wardrobe standard

[Behavior Standard]
Motion and performance standard

[Camera & Framing]
Camera and composition standard

[Environment / Product Relationship]
Person-to-environment / person-to-product relationship

[Consistency Lock]
Consistency lock

[Selling Point Expression]
How selling points are expressed

[Avoid]
Forbidden items

[Prompt Module]
English module that can be concatenated directly into the final Prompt
```

---

# 1. Common Human Realism Layer

> Every industry role must comply with this layer first, then enter its industry adapter.

## 1.1 Common Human Realism Lock

```text
COMMON HUMAN REALISM LOCK

Maintain realistic human anatomy, natural skin texture, believable facial details, stable identity, consistent age appearance, consistent hairstyle, consistent skin tone, consistent body proportions, and natural posture.

The person must visually match the lighting, perspective, scale, and environment of the scene.

Avoid plastic skin, over-smoothed face, unrealistic eyes, distorted hands, broken fingers, extra limbs, warped body proportions, inconsistent face, changing hairstyle, changing outfit, changing age, identity drift, floating body, unnatural shadows, pasted-on appearance, and exaggerated beauty retouching.
```

## 1.2 Common Human Generation Principles

### Realistic Skin

```text
Use natural skin texture with visible but subtle pores, realistic facial contours, mild asymmetry, believable under-eye texture, and natural skin tone variation.
Avoid waxy skin, plastic skin, excessive smoothing, porcelain-like retouching, and unrealistically perfect complexion.
```

### Body Proportions

```text
Maintain realistic adult body proportions.
Do not stretch limbs, shrink head size, enlarge hands, distort shoulders, twist torso unnaturally, or create unrealistic waist-to-hip proportions unless the user explicitly requests stylization.
```

### Expression and Gaze

```text
Use natural facial expression, believable eye focus, stable gaze direction, and subtle micro-expressions.
Avoid dead eyes, frozen smile, exaggerated grin, mismatched eye direction, unstable facial identity, and expression drift.
```

### Hands and Motion

```text
Hands should look anatomically correct with five fingers, natural finger joints, realistic hand size, and believable gesture logic.
Avoid extra fingers, missing fingers, fused fingers, broken wrists, floating hands, and hands blocking key subject details.
```

### Environment Integration

```text
The person must be integrated into the environment with matching light direction, shadow softness, color temperature, lens perspective, camera height, and body scale.
Avoid pasted-on appearance, mismatched lighting, floating body, missing shadows, incorrect eye level, and inconsistent depth of field.
```

---

# 2. General Rules for Industry Role Adapters

## 2.1 A Role Is a Business Function, Not an Appearance Style

The purpose of an industry role adapter is not simply to change how a person looks, but to define:

```text
What is this person's commercial task within the content?
Where does this person's credibility come from?
What should this person's actions serve?
What information should the camera prioritize and preserve?
Which selling points may be stated? Which information must not be fabricated?
```

## 2.2 Essential Differences Between the Three Role Types

| Dimension | Real Estate Presenter | Ecommerce Model | UGC Creator |
|---|---|---|---|
| Role goal | Explain the property clearly | Showcase the product | Authentic recommendation |
| Core source of trust | Professional credibility | Product accuracy | Genuine experience |
| Persona temperament | Mature, professional, approachable | Clean, commercial, natural | Life-like, authentic, expressive |
| Action logic | Point toward spatial selling points | Demonstrate product structure | Demonstrate the usage experience |
| Camera logic | Both the person and the space must be visible | The product must be clearly visible | Should look like a phone selfie video |
| Biggest risk | Altering the property, inventing listing details | Altering the product, obscuring the product | Looking too much like an ad, faking the experience |
| Suitable Skill | Real estate video | E-commerce image / product video | UGC ad video |

---

# 6. Selling Point Annotator for the Three Role Types

> The selling point annotator exists so the model understands why a selling point matters, how the frame should express it, and how the person should support it — instead of merely stuffing selling points into the Prompt.

## 6.1 Common Selling Point Type Tags

```text
[VISIBLE]
Clearly visible in the frame; may be described directly.

[USER_PROVIDED]
Explicitly supplied by the user but not necessarily provable from the frame; may be restated, but must not be expanded into additional facts.

[INFERRED]
A reasonable inference from the frame; may only be expressed weakly and must not be stated as confirmed fact.

[DO_NOT_CLAIM]
Not visible in the frame and not supplied by the user; fabrication is forbidden.
```

# 7. Prompt Compiler Composition Template

## 7.1 Common Composition Structure

```text
P1. TASK UNDERSTANDING
- Identify the content type, role type, product/property type, target platform, output format, and user goal.

P2. COMMON HUMAN REALISM LOCK
- Apply universal human realism, identity stability, skin texture, anatomy, lighting, and environment integration rules.

P3. ROLE ADAPTER
- Apply one selected industry role adapter:
  - Real Estate Presenter
  - Ecommerce Model
  - UGC Creator

P4. SUBJECT / PRODUCT / PROPERTY LOCK
- Preserve the key subject, product, room, or property according to the task.

P5. SELLING POINT ANNOTATION
- Convert features into visible anchors, customer value, voiceover / caption / motion cues, and risk notes.

P6. CAMERA / FRAMING / MOTION
- Define shot type, framing, camera movement, pose, gesture, and action path.

P7. OUTPUT PROMPT
- Generate final model-ready Prompt.

P8. NEGATIVE CONSTRAINTS
- Add role-specific and task-specific forbidden items.
```

# 8. Agent Invocation Instructions

The following may be placed into an Agent / Skill as a system prompt:

```text
You are an Industry Role Adapter Agent for AI image and video generation.

Your task is to select and apply the correct human role adapter based on the user's request.

Available adapters:
1. Real Estate Presenter Adapter
2. Ecommerce Model Adapter
3. UGC Creator Adapter

Always apply the Common Human Realism Lock first.
Then apply the selected industry role adapter.
Then generate role-specific constraints, selling point annotations, camera/framing rules, behavior rules, and negative constraints.

Do not treat all human figures as generic models.
Each role has a different business function:
- Real Estate Presenter: guide the viewer through property features and build professional trust.
- Ecommerce Model: display the product accurately and support purchase decision-making.
- UGC Creator: create authentic, social-native product experience content.

When selling points are involved, classify each claim as:
[VISIBLE], [USER_PROVIDED], [INFERRED], or [DO_NOT_CLAIM].

Never invent unsupported facts.
Never allow the human figure to overpower the core subject.
Never ignore product, property, or identity consistency.

Return the final output in this structure:

1. Selected Adapter
2. Role Intent
3. Appearance / Wardrobe Rules
4. Behavior Rules
5. Camera / Framing Rules
6. Subject Relationship Rules
7. Selling Point Annotations
8. Prompt Module
9. Negative Constraints
```

---

# 10. Version History

## V1.0

Covers 3 industry role adapters:

- Real Estate Presenter Adapter
- Ecommerce Model Adapter
- UGC Creator Adapter

Includes:

- Common human realism layer
- Role definition
- Appearance standard
- Wardrobe standard
- Motion and performance standard
- Camera and composition standard
- Person-to-environment / person-to-product relationship
- Consistency lock
- Selling point annotator
- Prompt Module
- Agent invocation instructions
- Example invocations
