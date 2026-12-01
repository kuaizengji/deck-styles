# Deck Styles

**English** · [简体中文](README.zh-CN.md)

A collection of independently installable presentation styles. Each skill includes an offline HTML starter and a layout reference. The Poteto style also includes an editable PowerPoint starter.

| Style and background | Presenter and reference | Skill | Starter |
| --- | --- | --- | --- |
| [Cloudflare-inspired](https://www.cloudflare.com/about-overview/)<br>Global internet infrastructure for web performance, security, and application development. | **Michelle Chen**, group product manager for Cloudflare’s AI platform.<br>[*Cloudflare is a neolab*](https://ai.engineer/code/2026/talks/michelle-chen) | [cloudflare-html-slides](skills/cloudflare-html-slides/SKILL.md) | [11-slide example and template](skills/cloudflare-html-slides/assets/deck.html) |
| [Glean-inspired](https://www.glean.com/about)<br>Enterprise search and AI assistants that use company knowledge. | **Chinmay Goyal**, software engineer on Glean Assistant.<br>[*Beyond Generation: Fast, Structured AI Decisions with Jev at Glean*](https://ai.engineer/code/2026/talks/chinmay-goyal) | [glean-html-slides](skills/glean-html-slides/SKILL.md) | [12-slide example and template](skills/glean-html-slides/assets/deck.html) |
| [Palantir-inspired](https://www.palantir.com/about)<br>Data integration, analytics, and AI software for businesses and governments. | **Alex Karp**, Palantir co-founder and CEO, speaks on the [Q3 2026 earnings call](https://www.youtube.com/watch?v=LUjkWDaubhg). The reconstruction follows the graphics in [independent YouTube creator David Carbutt’s video](https://www.youtube.com/watch?v=ofmTLI86w6Y), which excerpts the call. | [palantir-html-slides](SKILL.md) | [Animated slide template](assets/deck.html) |
| **Poteto-inspired**<br>A personal slide style named for the presenter’s online handle, [@poteto](https://github.com/poteto). | **Lauren Tan**, principal engineer working on Grok Bot at SpaceX Super Intelligence, SpaceX’s AI division.<br>[*All Code Is Slop (Except Mine)*](https://ai.engineer/talks/O_zcc6Xl12g-all-code-is-slop-except-mine) | [poteto-html-slides](skills/poteto-html-slides/SKILL.md) | [36-slide HTML reconstruction](skills/poteto-html-slides/assets/deck.html) · [Editable PowerPoint starter](skills/poteto-html-slides/assets/starter.pptx) |

## Install and use

Copy the corresponding full folder from `skills/` into your Codex skills directory (typically `~/.codex/skills/`). Invoke it by the skill name in the table, prefixed with `$`, and include your outline, measurements, or branding. Download an HTML starter and open it in a browser to preview the style. Use the arrow keys or Space to turn pages and **F** for fullscreen.

The repository root remains the Palantir skill entry point and supports existing root-based installs. For other styles, put each skill in its own `skills/<style>-html-slides/` folder with its `SKILL.md`, assets, and references. Use repository-relative links when adding a style to the table.

An independent open-source collection inspired by public presentations.

## Poteto reference deck

[![Six slides from the Poteto talk reconstruction](examples/poteto-preview.webp)](skills/poteto-html-slides/assets/deck.html)

The [36-slide HTML example](skills/poteto-html-slides/assets/deck.html) reconstructs the supplied frames from Lauren Tan’s *All Code Is Slop (Except Mine)*. Text, charts, and hand-drawn technical diagrams use HTML and Canvas. The original artwork and documentary screen captures are embedded as images. Download the HTML and open it offline. [Official talk](https://ai.engineer/talks/O_zcc6Xl12g-all-code-is-slop-except-mine) · [Media and reconstruction notes](skills/poteto-html-slides/references/media.md)

[![Three PowerPoint layouts: a handwritten question, an annotated ticket diagram, and a queue chart](examples/poteto-powerpoint-preview.webp)](skills/poteto-html-slides/assets/starter.pptx)

For PowerPoint, download the [three-slide PPTX starter](skills/poteto-html-slides/assets/starter.pptx). It follows an original help-desk example from an opening question through a ticket diagram to an editable chart. The [PowerPoint guide](skills/poteto-html-slides/references/powerpoint.md) shows how to reuse each slide.

## Cloudflare reference deck

[![Six slides from the Cloudflare HTML reconstruction](examples/cloudflare-preview.webp)](examples/cloudflare-original.html)

[Download the 33-slide HTML reconstruction](examples/cloudflare-original.html) with GitHub’s download button and open it in a browser. It redraws the supplied screenshots of Michelle Chen’s *Cloudflare is a neolab* talk at AI Engineer Code Summit 2026 with editable text, diagrams, and charts. The source screenshots supplied two repeat captures. The reconstruction places the “Forwards.” divider before the CI demo.

The maps follow the projected visual positions. Code, figures, and pricing are as shown in the talk. The CI slide is a recorded snapshot with schematic timing segments, and the benchmark slide keeps the displayed trace values and sample medians. For new work, start with the [original image-delivery example](skills/cloudflare-html-slides/assets/deck.html), which uses fictional data.

## Palantir Q3 2026 reference deck

[![Six slides from the HTML reconstruction](examples/palantir-preview.webp)](examples/palantir-original.html)

Download [the 31-slide HTML reconstruction](examples/palantir-original.html) with GitHub’s download button and open it in a browser. The HTML example recreates the on-screen graphics in David Carbutt’s [*Palantir’s CEO Just Said the UNTHINKABLE!*](https://www.youtube.com/watch?v=ofmTLI86w6Y), which excerpts Palantir’s Q3 2026 earnings call held on November 2, 2026.

Palantir Investor Relations lists the [official earnings webcast](https://www.youtube.com/watch?v=LUjkWDaubhg) and a separate [official Business Update presentation](https://investors.palantir.com/files/Palantir%20-%20Q3%202026%20Business%20Update.pdf) on its [Q3 2026 event listing](https://investors.palantir.com/events/1000). New decks start from [the reusable template](assets/deck.html).

## Try it

Download [the two-slide example](examples/onboarding.html) and open it in a browser. Click, press Space, or use the arrow keys to navigate. Press **F** for fullscreen and **Esc** to exit.

## Make a deck

Follow [SKILL.md](SKILL.md) with a brief or speaker notes, or copy [the template](assets/deck.html) and replace the slide marker using the [layout reference](references/layout.md).

## Customize a deck

| Role | Default | Used for |
| --- | --- | --- |
| Canvas (`--paper`) | <img src="assets/swatches/canvas.svg" alt="" width="18" height="18"> `#fdfdfd` | Slide background and light text on dark UI |
| Foreground (`--ink`) | <img src="assets/swatches/foreground.svg" alt="" width="18" height="18"> `#0b0b0b` | Headings, dark capsules, window headers, and primary grid cells |
| Accent (`--accent`) | <img src="assets/swatches/accent.svg" alt="" width="18" height="18"> `#ff4800` | Keyword highlights and emphasized data marks |
| Surface (`--surface`) | <img src="assets/swatches/surface.svg" alt="" width="18" height="18"> `#e0e5ef` | Cool blue-gray panels, secondary grid cells, and tonal backgrounds |

Edit the four CSS variables in `:root`. Check contrast for text on the canvas, on the accent, and inside dark capsules and light panels.

Set `data-reveal="manual"` on `<html>` to step through builds with Right, Space, or a click. Left goes back one build. Page Up and Page Down always turn the whole page. With `data-reveal="auto"`, builds play automatically and those navigation controls turn pages.

To add a brand, put an `<img class="deck-logo" ...>` inside `<template id="deck-brand">`. Use the original logo asset as a PNG or SVG data URL to keep the file portable offline, and set a descriptive `alt`. The logo appears in the upper-right corner of every slide. Add the `bottom-right` class to move it to the lower right. Leave the template empty for an unbranded deck.

See a [custom palette, logo, and manual-reveal example](examples/branded-manual.html).

Repository source is MIT licensed. Third-party assets carry the licenses listed in their credits.
