# Deck Styles

[English](README.md) · **简体中文**

一组可独立安装的幻灯片风格技能。每个技能都附带可离线使用的 HTML 起始模板和版式参考。Poteto 风格还提供可编辑的 PowerPoint 模板。

| 风格与背景 | 演讲者与参考来源 | 技能 | 示例与模板 |
| --- | --- | --- | --- |
| [Cloudflare 风格](https://www.cloudflare.com/about-overview/)<br>Cloudflare 提供全球互联网基础设施，服务涵盖网站加速、安全防护和应用开发。 | **Michelle Chen**，Cloudflare AI 平台的产品经理（Group Product Manager）。<br>[《Cloudflare is a neolab》](https://ai.engineer/code/2026/talks/michelle-chen) | [cloudflare-html-slides](skills/cloudflare-html-slides/SKILL.md) | [11 页示例与模板](skills/cloudflare-html-slides/assets/deck.html) |
| [Glean 风格](https://www.glean.com/about)<br>Glean 提供企业搜索和基于公司内部知识的 AI 助手。 | **Chinmay Goyal**，参与开发 Glean Assistant 的软件工程师。<br>[《Beyond Generation: Fast, Structured AI Decisions with Jev at Glean》](https://ai.engineer/code/2026/talks/chinmay-goyal) | [glean-html-slides](skills/glean-html-slides/SKILL.md) | [12 页示例与模板](skills/glean-html-slides/assets/deck.html) |
| [Palantir 风格](https://www.palantir.com/about)<br>Palantir 为企业和政府机构提供数据集成、分析和 AI 软件。 | **Alex Karp** 是 Palantir 联合创始人兼 CEO，在 [2026 年第三季度财报电话会](https://www.youtube.com/watch?v=LUjkWDaubhg)上发言。还原版参考了[独立 YouTube 创作者 David Carbutt 的视频](https://www.youtube.com/watch?v=ofmTLI86w6Y)中的图形画面。该视频引用了电话会片段。 | [palantir-html-slides](SKILL.md) | [动画幻灯片模板](assets/deck.html) |
| **Poteto 风格**<br>这套个人演讲风格以演讲者的网名 [@poteto](https://github.com/poteto) 命名。 | **Lauren Tan**，SpaceX 的 AI 部门 SpaceX Super Intelligence 的首席工程师，从事 Grok Bot 开发。<br>[《All Code Is Slop (Except Mine)》](https://ai.engineer/talks/O_zcc6Xl12g-all-code-is-slop-except-mine) | [poteto-html-slides](skills/poteto-html-slides/SKILL.md) | [36 页 HTML 还原版](skills/poteto-html-slides/assets/deck.html) · [可编辑的 PowerPoint 模板](skills/poteto-html-slides/assets/starter.pptx) |

## 安装与使用

将 `skills/` 下对应的完整文件夹复制到 Codex 的技能目录，通常为 `~/.codex/skills/`。调用时，在表中的技能名前加 `$`，并提供你的提纲、测量数据或品牌素材。下载 HTML 模板后，在浏览器中打开即可预览。用方向键或空格键翻页，按 **F** 进入全屏。

仓库根目录是 Palantir 技能的入口，也支持已有的根目录安装方式。其他风格各自放在 `skills/<style>-html-slides/` 下，包含 `SKILL.md`、素材和参考文档。向表格添加新风格时，使用相对于仓库的链接。

这是一个以公开演示为灵感的独立开源项目。

## Poteto 参考演示

[![Poteto 演讲还原版中的六页幻灯片](examples/poteto-preview.webp)](skills/poteto-html-slides/assets/deck.html)

[36 页 HTML 示例](skills/poteto-html-slides/assets/deck.html)根据提供的画面还原了 Lauren Tan 的演讲《All Code Is Slop (Except Mine)》。文字、图表和手绘风格的技术示意图用 HTML 和 Canvas 实现，原始插画与实录截图以图片形式嵌入。下载 HTML 后即可离线打开。[原演讲](https://ai.engineer/talks/O_zcc6Xl12g-all-code-is-slop-except-mine) · [素材与还原说明](skills/poteto-html-slides/references/media.md)

[![三种 PowerPoint 版式：手写问题、带批注的工单示意图和队列图表](examples/poteto-powerpoint-preview.webp)](skills/poteto-html-slides/assets/starter.pptx)

如果使用 PowerPoint，可以下载[三页 PPTX 模板](skills/poteto-html-slides/assets/starter.pptx)。它以一个原创的服务台案例串起开场问题、工单示意图和可编辑的图表。[PowerPoint 使用指南](skills/poteto-html-slides/references/powerpoint.md)说明了每一页的复用方式。

## Cloudflare 参考演示

[![Cloudflare HTML 还原版中的六页幻灯片](examples/cloudflare-preview.webp)](examples/cloudflare-original.html)

用 GitHub 的下载按钮获取 [33 页 HTML 还原版](examples/cloudflare-original.html)，然后在浏览器中打开。它根据 Michelle Chen 在 AI Engineer Code Summit 2026 的演讲《Cloudflare is a neolab》截图重绘，文字、示意图和图表均可编辑。还原时去掉了两张重复截图，并把“Forwards.”过渡页放在 CI 演示之前。

地图元素按原投影画面中的位置绘制，代码、数据和定价沿用演讲中的内容。CI 页呈现当时记录的结果，时间条仅作示意。基准测试页保留了原画面中的追踪数值和样本中位数。制作新演示时，可以从使用虚构数据的[原创图片分发示例](skills/cloudflare-html-slides/assets/deck.html)开始。

## Palantir 2026 年第三季度参考演示

[![Palantir HTML 还原版中的六页幻灯片](examples/palantir-preview.webp)](examples/palantir-original.html)

用 GitHub 的下载按钮获取 [31 页 HTML 还原版](examples/palantir-original.html)，然后在浏览器中打开。它重现了 David Carbutt 的视频 [《Palantir’s CEO Just Said the UNTHINKABLE!》](https://www.youtube.com/watch?v=ofmTLI86w6Y)中的图形画面。该视频引用了 Palantir 于 2026 年 11 月 2 日举行的第三季度财报电话会片段。

Palantir 投资者关系网站的[第三季度活动页](https://investors.palantir.com/events/1000)列出了[官方财报直播回放](https://www.youtube.com/watch?v=LUjkWDaubhg)和单独发布的[官方业务更新演示文稿](https://investors.palantir.com/files/Palantir%20-%20Q3%202026%20Business%20Update.pdf)。制作新演示时，可以从[可复用模板](assets/deck.html)开始。

## 试用

下载[两页示例](examples/onboarding.html)并在浏览器中打开。点击页面、按空格键或用方向键即可翻页。按 **F** 进入全屏，按 **Esc** 退出。

## 制作幻灯片

根据 [SKILL.md](SKILL.md) 的说明，提供演示需求或讲稿。也可以复制[模板](assets/deck.html)，按照[版式参考](references/layout.md)替换插入幻灯片的占位标记。

## 自定义幻灯片

| 用途 | 默认值 | 使用位置 |
| --- | --- | --- |
| 画布（`--paper`） | <img src="assets/swatches/canvas.svg" alt="" width="18" height="18"> `#fdfdfd` | 幻灯片背景、深色界面上的浅色文字 |
| 前景（`--ink`） | <img src="assets/swatches/foreground.svg" alt="" width="18" height="18"> `#0b0b0b` | 标题、深色胶囊形标签、窗口标题栏和主要网格单元 |
| 强调色（`--accent`） | <img src="assets/swatches/accent.svg" alt="" width="18" height="18"> `#ff4800` | 关键词高亮和需要突出的数据标记 |
| 面板底色（`--surface`） | <img src="assets/swatches/surface.svg" alt="" width="18" height="18"> `#e0e5ef` | 冷蓝灰色面板、次要网格单元和色块背景 |

修改 `:root` 中的四个 CSS 变量后，检查画布、强调色背景、深色胶囊形标签和浅色面板中的文字对比度。

在 `<html>` 上设置 `data-reveal="manual"` 后，按右方向键、空格键或点击，可以逐步显示内容。按左方向键回退一步。Page Up 和 Page Down 始终按整页翻页。设置为 `data-reveal="auto"` 时，内容会自动依次显示，方向键、空格键和点击用于翻页。

如需加入品牌标志，在 `<template id="deck-brand">` 内放入 `<img class="deck-logo" ...>`。将原标志保存为 PNG 或 SVG 的数据 URL，确保幻灯片可以离线使用，并为图片填写有描述性的 `alt`。标志默认显示在每页右上角。加上 `bottom-right` 类可移到右下角。模板留空即可生成无品牌标志的幻灯片。

参见[自定义配色、标志和手动逐步显示的示例](examples/branded-manual.html)。

仓库源码采用 MIT 许可证。第三方素材遵循各自在署名处列明的许可证。
