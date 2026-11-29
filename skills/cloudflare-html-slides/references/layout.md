# Cloudflare-inspired slide layouts

This style follows the field notes and technical diagrams in the supplied Cloudflare conference screenshots. The 1600 × 900 starter uses local monospace fonts, flat near-black surfaces, and live HTML text. Its example is a fictional image-delivery project.

## Visual grammar

| Token | Value | Use |
| --- | --- | --- |
| `--canvas` | `#040404` | Full slide and letterbox |
| `--ink` | `#f7f6f3` | Headlines, main labels, measured values |
| `--soft` | `#acaaa9` | Explanations, attributions, diagram captions |
| `--line` | `#363435` | Quiet rules, borders and arrows |
| `--orange` | `#ff6238` | Narrative emphasis, infrastructure and tool calls |
| `--blue` | `#65a8ff` | Bounded decisions or one-pass routing |
| `--green` | `#55e1a6` | Extraction, typed values or code strings |
| `--purple` | `#b78af9` | Generative steps and token sequences |

Start with a 128 px left inset and a small year in the top rail when time anchors the page. Use regular-weight type at 62–72 px for content titles and 108–145 px for short title and divider pages. Keep section labels in a low-key footer when they help the audience track its place in the talk. Use a tiny supplied mark on the upper right. For mixed scripts, tag the passage with its language and use a legible CJK sans fallback.

## Patterns in the starter

| Pattern | Composition |
| --- | --- |
| Cover, divider, close | One or two large lines in `.statement`. Orange can mark a key word or punctuation. Put a credit or one framing question on the same left rail. |
| Quote | Use `.quote` with italic text and a smaller attribution. Keep the original and translation in separate blocks when both are needed. |
| Before and after | Use `.flow-row`, outlined `.node` elements, and thin `.edge` connectors. Align the starting and ending nodes across rows when paths are comparable. Reserve dashed borders for conditional or unresolved steps. |
| Milestones | Use `.triptych` for three periods or `.timeline` for closely spaced events. Put the date above the label. Use equally spaced milestones for a sequence and proportional positions for an elapsed-time axis. |
| Network diagram | Use a dim dot field with a sparse layer of colored marks. Add distinct shapes for additional layers. Label illustrative geography and avoid implying that every background dot is a site. |
| Comparison cards | Use `.cards` and `.panel` for an aligned two-to-five column group. Pair short labels with repeated kinds of evidence. Keep fills subtle and reserve bright borders for meaningful semantic roles. |
| Benchmark | Use `.columns` or `.bar-row` and put exact values next to their marks. Use a shared zero and scale. Label units and separate measured runs, aggregated statistics, and conceptual latency diagrams. |
| Code and output | Use `.code-panel` with a real `pre` and `code` block. Show only the relevant call and returned fields. Use green strings and muted comments. Check the longest line on the actual canvas. |
| Execution trace | Use two `.trace-panel` elements with identical metric order and a shared time scale. Place the outcome below the trace. For a replay from incomplete footage, mark duration estimates or schematic timing clearly. |

Give any `[data-reveal]` element an optional `--delay` to introduce a small change in reading order. Reveal related nodes together so the audience can follow the path. The starter uses brief reveals, manual page turns, and full final states in print and reduced-motion mode.
