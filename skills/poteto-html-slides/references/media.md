# Media sources and authoring

| Material | How to make or source it | How to place it |
| --- | --- | --- |
| Headline, diagram, chart, quote and labels | Typeset the content. Draw geometric elements in HTML/CSS or Canvas, and compute plotted coordinates from the data. | Keep text selectable. Place circles, underlines, connectors, annotations and highlights on separate layers. Quote accurately and credit the source. |
| Avatar or illustrated metaphor | For a new talk, generate an original image or use artwork supplied for that purpose. For a reconstruction, extract the original illustration from the supplied frame or use the original file. | Import it as a separate image with alt text. Use the same character asset across related slides. Set live titles separately. Keep lettering already integral to a source illustration with the illustration. |
| Photograph or product evidence | Use a genuine photo, a genuine capture of the relevant product, or a source image provided for the deck. Record photographer or publisher, source, permission or license, and any edits. | Preserve the evidence and any source redactions. Overlay editable annotation when useful. Label contextual or illustrative material so its role is clear. |

The media template holds image IDs and data URLs. Set each `data-origin` to reflect its source. The reconstruction uses `illustration`, `documentary`, and `source-mark`. Keep any applicable credits with the asset when adapting the deck.

## Reconstruction notes

- The example covers all 36 supplied frames in attachment order, including the build states and the closing callback. Slides are manually navigable. [AI Engineer talk and reference frames](https://ai.engineer/talks/O_zcc6Xl12g-all-code-is-slop-except-mine)
- Poteto’s avatar and the other source illustrations are raster crops from the provided frames. The evidence on the property-testing, statechart, and outer-loop slides uses screen captures. The statechart’s center was schematically redrawn under a live heading because the capture includes the original heading over the diagram.
- The readable values and labels in the talk charts are transcribed from the screenshots. Unlabelled stack segments on the contributor chart use approximate widths or heights from the image. The trust curve is conceptual.
- The title, quote text, callouts, technical diagrams, charts, and annotations are editable HTML and Canvas geometry. The document embeds the Latin Shantell Sans variable webfont as an approximation. [Font upstream](https://github.com/arrowtype/shantell-sans) · [SIL Open Font License](../assets/OFL-Shantell-Sans.txt)
