---
title: "Parameter Optimization Guide — Aspect Ratio Selection"
summary: "Satisfy the aspect ratio first, then exact size: convert pixels to a ratio and pick the closest option"
---

# Parameter Guide — Parameter Optimization Guide (Aspect Ratio Selection)

## 2. Aspect Ratio Selection

### 2.1 Core Strategy

```
User request
  ↓
1. Exact pixel dimensions → calculate aspect ratio → select closest size
2. Specified aspect ratio → use directly (if the model supports it)
3. Neither supported → calculate the closest ratio
4. Model does not support it → recommend switching models
```

**Key point**: Satisfy the aspect ratio first; exact dimensions come second.

### 2.2 Model Support

| Model | Aspect Ratios | Implementation |
|------|--------|---------|
| SeeDream 4.5 | 1:1, 16:9, 9:16, 4:3, 3:4, 2:3, 3:2, 21:9 | API parameter |
| Nano Banana | 1:1, 16:9, 9:16, 4:3, 3:4 | API parameter |
| Midjourney | 1:1, 16:9, 9:16, 4:3, 3:4, 2:3, 3:2, 21:9, etc. | **Prompt parameter `--ar`** ⚠️ |

> Model names and supported ratios are determined by the actual return value of `query_models`.

**Midjourney specifics**:
- Does not use the API parameter `aspect_ratio`
- `--ar 16:9` must be appended to the end of the prompt
- If the user selects Midjourney and specifies an aspect ratio → automatically append `--ar` to the end of the prompt

### 2.3 Decision Examples

**Scenario 1**: User requests 1920×1080
- Calculated ratio: 16:9
- SeeDream 4.5 supports 16:9 → select 2560×1440 (2k, 16:9)
- Inform the user: "Generating 2560×1440 (16:9), the closest match to your request"

**Scenario 2**: User requests 16:9 landscape
- SeeDream 4.5 → `aspect_ratio="16:9"`
- Midjourney → append `--ar 16:9` to the end of the prompt

**Scenario 3**: User requests 7:3 (2.33)
- Closest ratio: 21:9 (2.33) is an exact match
- Select 21:9

**Scenario 4**: User requests 21:9 but is using Nano Banana (not supported)
- Option A: Recommend switching to SeeDream 4.5 or Midjourney
- Option B: Use the closest supported ratio, 16:9 (1.78)

### 2.4 Common Ratio Quick Reference

| Use Case | Ratio | Size |
|------|------|------|
| Social media avatar | 1:1 | 1024×1024 |
| Landscape video | 16:9 | 1920×1080 |
| Portrait video | 9:16 | 1080×1920 |
| Cinematic ultrawide | 21:9 | 2560×1097 |
| Standard photo | 4:3, 3:2 | 2048×1536 |
