# Glean-inspired layouts

The palette and layout patterns below come from the supplied Glean conference slides. The values are sampled from screenshots and serve as presentation tokens. The starter demonstrates the layouts with a fictional support-product case study.

## Palette and type

| Token in the starter | Value | Use |
| --- | --- | --- |
| `--blue` | `#1025eb` | Full-bleed narrative pages, title emphasis, primary series, featured panels |
| `--paper` | `#f5f1e9` | Evidence-slide background |
| `--card` | `#fefefe` | Cards, chart plates, table surfaces |
| `--ink` / `--muted` | `#19191c` / `#605f54` | Content text and secondary context |
| `--lime` | `#d8fe3f` | Cover accents, key values on blue, decision outcomes with dark text |
| `--deep-blue` | `#0200a7` | Topic pills on blue, text on lavender |
| `--lavender` | `#dee0fb` | Takeaways and qualified statuses |
| `--peach` | `#ffe2d7` | Caveats and tradeoffs |
| `--green` | `#d9f2d8` | Positive status cells with dark text |
| `--baseline` | `#c1c0a0` | Comparator bars and legend swatches |

Use a geometric sans with a regular face for content titles and a bold face for narrative titles and metrics. The starter uses available system fonts, with a separate fallback chain for CJK. On the 1600 × 900 canvas, start at about 92 px for narrative titles, 55 px for content titles, and 23–28 px for readable supporting text. Use approximately 80 px side margins and 18–28 px gutters. Reserve a footer row. Use white text on cobalt and dark ink on lime. Use flat fills, 14–18 px corner radii and thin warm rules. Keep type and data marks large enough to read at projection size.

## Choose a pattern

| When the slide needs to | Use | Composition |
| --- | --- | --- |
| Introduce the talk | `.hero.cover` | Optional presenter brand at the top, lime event label, oversized white title, white subtitle, short lime rule and speaker block |
| Show a short set of steps or categories | `.card-grid` and `.takeaway` | Equal white cards, aligned content, blue indices for ordered steps and optional lime tags for recurring categories. A cobalt takeaway strip can run beneath the row. |
| Weigh alternatives | `.card-grid.comparison` | Three or four cards with the same prompts and aligned sections. Use blue for the strongest option when the evidence supports a preference. |
| Start a new section | `.hero.divider` | White section title, lime framing sentence, an optional row of deep-blue topic pills |
| Explain a staged rollout | `.steps` and `.direction` | Three to five equal-width cards with rising tops and a common baseline. Add an arrow when it conveys what progress means. Keep actual time or volume in the labels. |
| Compare a few benchmark values | `.split` and `.chart` | White plot plate on the left with a zero baseline and direct bar labels. Add a metric stack or one blue spotlight and a caveat on the right. |
| Compare longer category names | `.split` and `.chart.horizontal` | Paired horizontal bars, a consistent baseline, direct labels, and a short legend. Give the plot more width than the commentary. |
| Report exact numbers or ranges | `.table-panel` | Use an HTML table with a header row, visible grid, named units and optional emphasized row or status cell. Use `.split.wide` for a table plus spotlight. |
| Turn findings into operating rules | `.decisions` | Each row starts with a cobalt question, then an arrow and one or two labeled answer cells. Use lavender for one branch or lime for a single concrete action. |
| Close with a takeaway | `.hero.closing` | Two short lines with the final one in lime. Follow with a talk-specific next step, credit or contact if supplied. |

On content slides, split the headline at the change in meaning. Keep context in dark ink and wrap the key conclusion in `.accent` on the next line. Add `.context` below only when the audience needs a scope, population, or method before interpreting the evidence. In the footer, use a small mark on the left if supplied, a short credit in the center if useful, and the actual page number on the right.

## Plot and table checks

- Use blue for the same highlighted series throughout the deck and warm gray for its baseline. When two series appear, keep their order stable and name both in the legend. Use a distinct status label in every colored table cell.
- Set each bar's `--size` to `100 × value / axis maximum` percent and show the original measurement in its text. Use a common maximum and zero baseline in each panel. Reserve space above columns and to the right of horizontal bars for direct labels. Split a crowded chart or give it a wider panel.
- Keep the chart title, values, units, series names, and any sample sizes available as text. For narrative metrics, distinguish percent change, percentage-point change, and ratios. Place caveats beside the claim they qualify.
- Vary the evidence format with the message. Keep both context and footer clear at final fit. For Chinese content, set `lang="zh-CN"` and revisit line breaks and card width in the rendered deck.
