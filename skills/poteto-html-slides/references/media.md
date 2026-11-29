# Media sources and authoring

| Material | How to make or source it | How to place it |
| --- | --- | --- |
| Headline, diagram, chart, quote and labels | Typeset the content. Draw geometric elements with HTML/CSS or Canvas, and compute plotted coordinates from the data. | Keep text selectable. Put circles, underlines, connectors, annotation and highlights on their own layers. Quote accurately and credit the source. |
| Avatar or illustrated metaphor | Generate an original image or use an illustration provided for this purpose. Use image generation for a transparent character sticker or a textured full-bleed scene. | Import it as a separate image with alt text. For consistency, reuse the same character design or source asset across slides. Leave titles, numbers and functional diagram labels to the slide markup. |
| Photograph or product evidence | Use a real photograph, a genuine capture of the relevant product, or a source image provided for the deck. Record photographer or publisher, source, permission or license, and any edits. | Preserve the evidence's content. Overlay editable annotation when useful. Clearly identify contextual photos, illustrative diagrams, and fictional example data. |

The starter contains three image IDs in its media template. For offline use, replace the corresponding `src` with a data URL and set `data-origin` to reflect the asset source. The credit line on the photo slide travels with the photograph.

## Starter provenance

- **`raccoon`** · Original built-in ImageGen illustration. Prompt brief: a transparent, wordless charcoal-and-crayon sticker of a raccoon mechanic with a mint kerchief, gold wrench, and bicycle wheel.
- **`workshop`** · Original built-in ImageGen illustration. Prompt brief: a 16:9 pencil-and-gouache bike co-op at dusk, framed by wheels, lamps and tools, with a quiet blue-green center left empty for live text.
- **`bench-photo`** · *Bicycle repair shop - bike parts on work bench*, photographed by Alextredz for Tredz. Embedded copy is resized and encoded as WebP. [Original file and attribution](https://commons.wikimedia.org/wiki/File:Bicycle_repair_shop_-_bike_parts_on_work_bench.jpg) · [Tredz](https://www.tredz.co.uk/) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- **Shantell Sans** · The sample embeds the Latin variable webfont distributed by Google Fonts. [Font upstream](https://github.com/arrowtype/shantell-sans) · [SIL Open Font License](../assets/OFL-Shantell-Sans.txt)

The sample story and chart measurements are fictional. The supplied talk frames informed the design system. The demo illustration and photograph retain their own provenance.

<details>
<summary>ImageGen prompts used for the example</summary>

```text
Use case: illustration-story. Asset type: isolated speaker-mascot sticker for a white technical conference slide. Create an original small anthropomorphic charcoal-gray raccoon repairing a bicycle at a little workbench. It has a mint-green kerchief, round alert eyes without glasses, rolled sleeves, and a small warm yellow wrench raised in one paw. Expressive and a little pleased after finding the problem. Chest-up composition includes paws, wrench, bicycle wheel rim, and just a short fragment of the workbench. Place the character in the central 84 percent and leave real transparent space around all edges. Bold irregular charcoal pencil outlines, colored-pencil and wax-crayon grain, warm cream, graphite, muted dusty rose cheeks, mint green, and one golden accent. Homemade editorial sketch with clear silhouette and hand-drawn imperfections, suited to a casual technical talk. No words, numbers, signature, logos, product screenshot, human likeness, colored background, or human character. True alpha transparency.
```

```text
Use case: illustration-story. Asset type: panoramic chapter illustration for an informal bicycle maintenance presentation, 16:9 landscape. Draw an original crayon-and-gouache scene from inside a small neighborhood bike co-op at dusk, with an open workshop door, hanging wheels, tools, a mint bicycle, distant hedges, and amber light. Frame the active detail along the left and right edges. Keep the broad central region subdued, deep blue-green and low-detail so a large separate cream-colored heading can be typeset over it later. Color and texture should feel tactile: wax crayon, visible loose pencil strokes, warm painted lamps, pine green and inky blue-teal shadows. Wide atmospheric composition with clear forms that read from a distance. Full-bleed artwork. No lettering, no labels, no numbers, no signage, no branding, no figures resembling real people.
```

</details>
