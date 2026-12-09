---
name: landing-page
description: 在前端项目中开发或改版 Landing Page（落地页、产品官网首页、营销页）。根据受众、产品素材和主行动设计页面，用 6owen-ui 的 Header 和明暗主题切换建立页面，再选整页模板或局部组件，按需要用 React Bits 补充动效，完成路由、交互和响应式验证。
---

<!--
[INPUT]: 目标项目、页面受众、产品内容、品牌素材、已有路由和主行动。
[OUTPUT]: 复用 6owen-ui 导航与主题控件的落地页，以及组件来源与验证结果。
[POS]: boai-design 的落地页开发入口。修改工作流时同步此 Header 与本目录 .folder.md。
-->

# 开发落地页

## 从访客要做的事开始

先找到目标路由、现有布局、样式入口和可复用组件。根据需求或现有产品，确定谁会打开这一页、什么内容能帮助他们决定下一步，以及主按钮应把他们带到哪里。沿用项目的框架、包管理器和品牌语言。如果只有表单提交目的地缺失，可以先完成页面，并在交付时指出待接入的位置。

用真实产品素材决定页面顺序。例如，图像处理工具可以先展示处理前后的同一张照片，再让访客试用；有用的对比胜过一排泛泛的功能卡片。只使用有出处的客户评价、数据和价格。已有首页改版时，保留仍在使用的深链接、表单和导航行为。

## 先确定页头和明暗主题

打开 6owen-ui 安装页，查看 Header、主题切换和 Template 的实际预览。常规落地页优先复用库里的页头。普通文档滚动用 `scroll-hide-header`，让导航下滚时收起、上滚或聚焦时出现。需要固定页头并让内容独立滚动时用 `scroll-fade-header`。把项目的品牌、真实路由和主题按钮放进组件槽位。已有全站 Header 时，在共享入口接入，确保页面只有一套主导航。[安装与目录](https://6owen-ui.netlify.app/detail?doc=installation) · [Scroll Hide Header](https://6owen-ui.netlify.app/detail?t=scroll-hide-header) · [Scroll Fade Header](https://6owen-ui.netlify.app/detail?t=scroll-fade-header)

把 `view-transition-theme-toggler` 接入 Header。应用有主题 Provider 时，传入实际解析出的 `light` / `dark` 和设置函数。首次打开跟随系统，手动选择跨路由和刷新保存。初始化时就把主题应用到文档根节点。定义两套语义 Token，检查导航、正文、控件、键盘焦点与弹层的对比度；已有设计系统文档也使用同一主题状态。[主题切换预览](https://6owen-ui.netlify.app/detail?t=view-transition-theme-toggler)

## 选组件

| 需要解决的问题 | 从哪里选 | 怎样接入 |
| --- | --- | --- |
| 新页面与现成模板的内容和布局相符 | 在 6owen-ui 的 Template 分类预览整页。例如 `template-landing-page`。 | 将整页组件挂到专属路由。核对全局样式、导航和弹层，替换模板品牌、演示文案与占位按钮。图库里的预览 iframe 只用于看效果。 |
| 已有页面缺一个能说清产品的区块 | 优先查 6owen-ui 的局部组件。例如用 `image-compare` 展示前后效果，或用 `hero-film-track` 展示一组作品。 | 只安装选中的条目，传入项目自己的图片、标签和链接，保持其他区块的布局。 |
| 一个具体的动效能帮助访客理解内容 | 在 React Bits 预览文字、背景或交互动效，挑与页面节奏匹配的一项。例如用 Blur Text 引出一句短标题。 | 按项目选择 JS 或 TS、CSS 或 Tailwind 变体。减少动态效果时直接显示完整内容，装饰层应让按钮和链接能正常接收点击。 |

先看实际预览再采用。两个库都没有合适组件时，沿用项目现有组件完成该区块。6owen-ui 的在线目录与 GitHub 源码可交叉核对。若环境已提供 `6owen-ui` skill，也可用它查组件名、导出与用法。[6owen-ui 展厅](https://6owen-ui.netlify.app/) · [组件索引](https://6owen-ui.netlify.app/r/registry.json) · [源码](https://github.com/6owen/6owen-ui) · [React Bits 组件目录](https://www.reactbits.dev/get-started/index)

## 在目标项目集成

先看 `components.json`、路径别名和 CSS 配置。在配置好 shadcn 的 React 项目里，以下两条是独立的安装示例，按实际选型运行。

```sh
# 6owen-ui：用对齐的两张真实图片展示效果差异
npx shadcn@latest add https://6owen-ui.netlify.app/r/image-compare.json

# React Bits：TypeScript + Tailwind 版本的标题动效
npx shadcn@latest add @react-bits/BlurText-TS-TW
```

从组件详情页复制当前安装项与用法。6owen-ui 的安装条目可能指定写入位置，在使用 `src/` 的项目中要按 CLI 实际生成的文件核对导入路径。例如 `image-compare` 导出 `Compare`，需要保留它导入的 CSS。React Bits 的代码页列出各变体的依赖，已有项目也可手动接入所选源码。使用服务端渲染时，把依赖浏览器 API 的交互放在客户端边界内。[6owen-ui 安装指南](https://6owen-ui.netlify.app/detail.html?doc=installation) · [React Bits 安装指南](https://www.reactbits.dev/get-started/installation)

## 从真实路由验收

运行项目已有的构建或类型检查，再打开实际路由。在桌面和窄屏各走一遍“看懂产品 → 点击主按钮 → 到达目标或得到表单反馈”。检查首屏标题和主行动、窄屏导航和键盘焦点。实测 Header 的上滚与下滚、明暗切换、刷新及跨页持久化，并在减少动态效果的环境中复测。使用动画时再检查减少动态效果的表现。交付时给出路由、实际采用的组件和验证结果，注明仍使用演示行为的入口。
