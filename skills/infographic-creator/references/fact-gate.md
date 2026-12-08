---
title: "General Content Operations Infographic Design System — Fact Gate and Visible-Text Allowlist"
summary: "No invented history, growth or conversion rates, benchmarks or rankings; missing data means asking for real data or pending placeholders."
---

# General Content Operations Infographic Design System — Fact Gate and Visible-Text Allowlist

## 0.4 Fact Gate

- First build a fact inventory: field, value, unit, time range, measurement basis, and source.
- Historical data, growth rates, conversion rates, industry benchmarks, rankings, and conclusions that the user has not provided must never be fabricated.
- "Reasonable estimate", "fill in a set for me", and "for the sake of completeness" are not authorization to invent.
- When key numbers are missing, you may only request real data, use placeholders explicitly labeled "to be supplied", or switch to a qualitative structure diagram that contains no numbers.
- When the Fact Gate is not passed, stop numeric prompts and image generation; a disclaimer added afterwards cannot remedy the output.

## 0.5 Visible-Text Allowlist and Default Retention

- Before assembling the prompt, first build a "visible-text allowlist" that lists verbatim the titles, module names, body copy, numbers, units, and sources that the user or a reliable source has explicitly provided and permitted to appear in the image. Every piece of text in the image must match an entry on this allowlist.
- Subtitle, core conclusion, time range, footnote, source, call to action, and closing line in a structure template are all **optional fields**. When the input does not contain one, record it as "none" in the structure draft; "none" is an internal state only — it must not be drawn into the image, and copy must not be added automatically just to make the layout look complete.
- Semantic cues in the topic such as "this week", "retrospective", or "aimed at the boss" do not authorize generating a subtitle, footnote, or source note such as "Weekly Key Metrics Overview" or "Data basis: actual statistics for this week".
- Icons, borders, whitespace, and decoration are only responsible for visual organization; they are not a reason to add summaries, data bases, time labels, conclusions, or brand copy.
- The final prompt must list both "the exact text allowed to appear" and "other text that must not appear". If the allowlist does not include a subtitle, footnote, or footer, explicitly write `no subtitle, no footer, no source note, no extra visible text`.
