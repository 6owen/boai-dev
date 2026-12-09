<!--
[INPUT]: 当前前端项目的设计系统与共享 UI。
[OUTPUT]: Spacious Layout、固定侧栏分组、文档直达入口、分层组件与设计基础页面的使用说明。
[POS]: 本技能的使用说明。变更时同步此 Header 与本目录 .folder.md。
-->

# design-system-catalog

需要给应用建立设计系统时使用。文档统一采用 Fumadocs 的 Spacious Layout，按官方要求接入 Base UI 版本及专用样式；文档结构参考 Fumadocs UI 官方示例，代码高亮、复制和通用文档控件沿用官方默认组件。概览直接呈现项目的配色、字体和组件样张。Agent 通过 Fumadocs 用一张全局表并排展示每个 CSS Token 的浅色值、深色值和实际用法，基础组件与页面组件可交互预览，项目已用图标集中在一页浏览、筛选与复制。独立的 DESIGN.md 阅读页直接渲染仓库规范。[执行指南](SKILL.md)

侧栏顶部固定放 DESIGN.md 原文和 Agent 文档（`llms.txt`）两个外链，再放组件索引入口。下方依次为“开始”（总览、开始使用）、“设计基础”（设计 Token、颜色、字号、圆角、图标库等）、“基础组件”（实际使用的 shadcn 组件）、“页面组件”（Header、Footer 及项目组合组件）。例如 Scroll Area + Scroll Fade + Card 组成的项目卡片归入页面组件，并链接其基础组件依赖。
