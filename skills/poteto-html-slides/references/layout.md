# Poteto-inspired visual system

The reference is Lauren Tan’s *All Code Is Slop (Except Mine)*. The screenshots use oversized, heavy, rounded marker lettering with an uneven baseline, lightly drawn diagrams, restrained color, and broad white space. A small rose credit often sits on the lower edge. The talk also uses occasional full-bleed illustration and sits real screenshots inside clean white slides. [AI Engineer talk and reference frames](https://ai.engineer/talks/O_zcc6Xl12g-all-code-is-slop-except-mine)

## Type

- The reconstruction embeds the Latin Shantell Sans variable webfont as an approximation of the screenshot lettering. The original font family remains unverified. Use single-storey lowercase, rounded terminals, ample counters, and a gentle bounce. Use strong contrast between short titles and small captions. [Shantell Sans and its variable axes](https://github.com/arrowtype/shantell-sans)
- Start at 130–158 px for cover and statement titles, 62–72 px for content headings, 29–35 px for diagram labels, and 21–26 px for captions on the 1600 × 900 stage. The starter uses weight 800 on large titles, 640–740 on supporting text, and modest `BNCE` and `INFM` settings. Recheck small text before increasing either axis.
- Use lowercase for informal editorial headlines when appropriate. Keep case and punctuation in code, names, acronyms, and verbatim quotes. Use a narrow monospaced stack inside code blocks. On illustrated chapter pages, use large cream serif display type with sufficient local contrast. For CJK, set the language and choose an available legible companion font.

## Color and composition

| Role | Starter color | Use |
| --- | --- | --- |
| Paper | `#fdfcfb` | Neutral slide canvas and diagram interiors |
| Ink | `#191817` | Headlines, outlines and arrows |
| Rose | `#a84f5b` | Subtitles, notes and emphasis |
| Blue | `#2879b5` | Primary series and technical grouping |
| Green | `#32835f` | Checks and accumulated coverage |
| Ochre | `#bd812b` | One contrasting path or state |
| Purple | `#815eae` | A secondary grouping |

Keep one strong visual per page. A title can sit around 75–100 px from the left or on a central line. Give diagrams a shared alignment and room to breathe. For an expandable diagram, show the base and add the extra connection or label on the next beat. For a thesis, repeat the diagram behind the sentence at a faint opacity and keep the thesis in live text.

| Page | Treatment |
| --- | --- |
| Cover or close | Large marker headline, a quiet line at the bottom, and optional generated character art in a corner |
| Text-only beat | Centered black claim and a shorter rose response, with room around both |
| Callback overlay | Fade the preceding diagram and place a single statement in front of it. The reconstruction repeats the same pyramid geometry for both callbacks. |
| Code-drawn sketch | Thin curves, rounded arrows, slightly irregular boxes, restrained semantic colors, and HTML labels on top of Canvas when used |
| Data chart | Direct labels, fine axes, and hollow or lightly filled marks. Keep a shared baseline and map the exact data to height before applying any visual treatment. |
| Evidence image | Native photograph or screenshot, title and notes typeset outside the frame, and only enough annotation to identify the relevant part |
| Illustrated chapter | Edge-to-edge raster illustration with a quiet title area and separately typeset text. Keep the image itself free of the final title. |

## Choose the layout from the idea

Ask what the audience should see first and where their eye should go next. A single question can take the whole page. Show a branching decision on one connected path. For a before-and-after comparison, align the same object or scale in both states so the change is easy to spot. For a screenshot, crop to the action and put the annotation beside the control it describes.

Scan adjacent slides in Slide Sorter or thumbnail view. Repeated picture-left, text-right splits and rows of four numbered cards can make unrelated ideas look identical. Keep a split when the two sides invite a comparison. Use numbers when the order matters. When neither carries meaning, promote the diagram, quotation, or image to the main composition. Keep the same geometry across successive slides when the audience needs to track a change.
