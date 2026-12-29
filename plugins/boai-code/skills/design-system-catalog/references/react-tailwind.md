<!--
[OUTPUT]: 设计站 outline/ring 定向覆盖示例与明暗主题、正常阴影及键盘行为验收。
[OUTPUT]: 单个 shadcn 条目、紧凑画廊、项目实际档位及原生面板一致性。
[INPUT]: 项目主题作用域、Tailwind 映射与实际组件导出。
[OUTPUT]: Fumadocs 两级导航、文档组合、职责分类与依赖、真实预览、Token 与图标目录及 UTF-8 原文出口的接入方法。
[POS]: design-system-catalog 的实现参考。更新时同步 Header 与本目录 .folder.md。
-->

# React、Tailwind 与 shadcn 实现参考

这些接线点可分别采用。先从项目的 package.json、components.json、路由和主题文件确认真实入口，再决定目录放在哪里。

## 从一个语义色走到实际组件

以“主操作按钮”为例。主题维护 `--primary` 和前景色，Tailwind 将它们暴露给工具类，按钮消费这对工具类，目录直接渲染该按钮。已有 shadcn 项目优先复用它生成的映射。下面使用 Tailwind v4 语法和示例色；在使用 v3 的项目中，可沿用既有 `theme.extend` 映射。

```css
:root {
  --primary: #1759b5;
  --primary-foreground: #fff;
}
.dark {
  --primary: #95beff;
  --primary-foreground: #102648;
}
@theme inline {
  --color-primary: var(--primary);
  --color-primary-foreground: var(--primary-foreground);
}
```

在总表中将主题别名 `--color-primary`、源码变量 `--primary`、工具类 `bg-primary` 和两种主题的色块与值放在同一行。在上例中两列分别显示 `#1759b5` 和 `#95beff`。字号、间距、圆角也在表内使用各自的单位。只声明在浅色根作用域的变量，在深色作用域读取实际继承值。

采集主题值时复用主题声明。对于只匹配 `:root.dark` 的规则，普通子元素的 `.dark` 类无法命中。可以让浅色与深色的测量节点匹配同一份实际主题 CSS（包括别名依赖），或在独立的主题文档根节点测量。避免为取色临时切换用户正在浏览的主题。可视 Token 表只从项目主题源头枚举变量。Tailwind 内置色阶、默认标尺和组件局部声明留在工程索引；映射别名仅作为项目变量同一行的用法，不能重复计数。复制 CSS、JSON 与 Markdown 导出共用这份项目主题变量集合。[Tailwind 主题变量](https://tailwindcss.com/docs/theme#referencing-other-variables) · [shadcn/ui 主题](https://ui.shadcn.com/docs/theming)

## 把交互和索引分开维护

一份小注册表就能驱动列表、详情和深链。下例假设项目已导出使用主色且支持 `size="sm"` 的 Button；根据本地组件签名调整。示例放在 TSX 模块，点击操作在预览内生效。

```tsx
import { useState, type ComponentType } from 'react'
import { Button } from '@/components/ui/button'

type ComponentEntry = {
  id: string
  label: string
  source: string
  layer: '基础组件' | '页面组件'
  dependencies: string[] // 实际基础组件或组合条目的稳定 ID
  Preview?: ComponentType // 缺失时明确标注仅索引
}

function ButtonPreview() {
  const [pinned, setPinned] = useState(false)
  return (
    <Button type="button" size="sm" aria-pressed={pinned}
      onClick={() => setPinned(value => !value)}>
      {pinned ? '已固定' : '固定'}
    </Button>
  )
}

export const components: ComponentEntry[] = [
  { id: 'button', label: '按钮', source: 'src/components/ui/button.tsx', layer: '基础组件', dependencies: [], Preview: ButtonPreview },
]
```

侧栏一级菜单、分类页筛选和原始索引共用组件的 `layer` 字段。源码目录和包名只记录来源；共享包中的业务组合仍归页面组件。用稳定的 `id` 读取 URL 查询参数，基础组件与页面组件总览都用 Fumadocs Cards 直接渲染 `<entry.Preview />`，提供详情入口；详情继续复用同一示例。无预览时标明仅索引，不用源码条目替代总览样例。每个 shadcn 组件有自己的条目和示例，不按功能把多个组件塞进同一页面；Tabs 的子部件归 Tabs，但 Tabs 与 Breadcrumb 必须分开。项目封装和组合放在页面组件。总览约 140–180px 高、桌面 3–4 列，详情使用完整示例；菜单、弹窗等提供可操作的触发器。布局条目指向共享布局导出；涉及路由、断点、滚动或浮层定位时，可在独立预览路由或 iframe 中挂载同一个布局。为依赖会话或后端的页面传入代表性数据，明确预览所用状态。

页面少时在条目中登记实际用例，或复用路由元数据；有多处消费者时，再从构建期模块图派生。按导入符号解析路径别名和重导出，排除类型导入，不把整个 barrel 或 CSS 工具类记作组件依赖；区分多个路由共用一个壳与某个视图确实使用该组件。对难以静态解析的动态分支允许显式登记。源码查看可先提供仓库相对路径；Vite 内需要显示源码时，可用限定在前端组件目录的懒加载 `import.meta.glob` 与 `?raw`。其他构建器使用静态导入或构建前清单。[Vite Glob Import](https://vite.dev/guide/features.html#glob-import)

## 用 Fumadocs 页面树生成两级菜单

按[侧栏约定](catalog.md#侧栏固定入口与分组)把「设计基础」「基础组件」「页面组件」分别生成为 `type: 'folder'` 节点。将该分类的二级页面按顺序放入 `children`，每个条目使用 `type: 'page'` 和原有 URL。组件总览放在对应菜单的第一项，一级节点不设 `index`，让整行都能展开和收起。使用 Spacious 自带的折叠、键盘导航和当前路径匹配。

「总览」与「开始使用」是根级直达页面。`separator` 只用于分区，不能代替可折叠的一级菜单。若面包屑包含分区标题，在开始区后用空分隔符结束该分区，避免组件页带上「开始」前缀。

## 字体与形状尺度

直接从项目主题映射读取 text-xs/sm/base/lg、rounded-sm/md/lg、shadow-sm/md/lg 等档位，渲染相同文字或同尺寸形状并标明名称和实际值。内联指定项目源值或在隔离文档内使用工具类，避免受 Fumadocs 刻度影响。圆角、阴影不混入 Separator；它是独立基础组件。尺度样张无需强制套预览/源码 Tabs。

## 使用官方文档组件承载预览

文档展示使用 Fumadocs，样例内部使用项目组件。下面的 `source` 是上文受限源码导入得到的字符串，`ButtonPreview` 是实际共享组件示例；不手写标签切换或代码块外壳。

```tsx
import { Tabs, Tab } from 'fumadocs-ui/components/tabs'
import { DynamicCodeBlock } from 'fumadocs-ui/components/dynamic-codeblock'

<Tabs items={['预览', '源码']}>
  <Tab value="预览"><ButtonPreview /></Tab>
  <Tab value="源码">
    <DynamicCodeBlock lang="tsx" code={source}
      codeblock={{ title: 'button-example.tsx' }} />
  </Tab>
</Tabs>
```

预览和源码均保留原生 TabsContent 的默认 padding、背景和圆角，不对预览单独覆盖 p-0。检查 iframe 不遮住圆角，并实际切换验证。

MDX 从 `fumadocs-ui/mdx` 默认映射开始，保留原生表格、代码、链接和标题，按需增加官方 Cards、Accordions 等组件。项目 CSS 的 `@theme` 或全局规则可能覆盖 Fumadocs 的通用字号、圆角与阴影；核对计算样式，保留文档默认刻度，让真实样例使用自己的语义变量或独立文档作用域。

使用 iframe 时，按内容实际高度更新外层容器，避免固定大高度；限制消息为当前源与目标窗口，拒绝非有限数值，并在卸载时移除监听。弹窗、菜单和浮层样例需要足够的可操作区域，不能因压缩高度裁掉内容。

## 设计站的焦点样式覆盖

仅在项目已确认关闭焦点框时采用；BOAI 已有此约定。先查站点自定义的 `:focus-visible` 和局部卡片规则、共享组件样式与 Fumadocs 的 ring 来源，删除重复的站点描边。在独立设计站的 CSS 入口中可集中覆盖：

```css
/* 仅用于设计站及其独立预览文档。 */
:is(:focus, :focus-visible, :focus-within) {
  outline: 0 !important;
  outline-offset: 0 !important;
  --tw-ring-shadow: 0 0 #0000 !important;
  --tw-ring-offset-shadow: 0 0 #0000 !important;
  --tw-inset-ring-shadow: 0 0 #0000 !important;
}
```

这些 ring 变量对应 BOAI 当前 Tailwind 实现；在其他版本中先核对实际生成的 CSS。保留 `--tw-shadow` 和普通 `box-shadow`，避免消除 Dialog、Card、Button 本身的阴影。不修改产品 Token 或共享组件；同页嵌入业务应用时添加目录作用域，并覆盖实际 Portal 容器。独立 iframe 需主动导入该样式，父页面规则不能穿透文档。

在明暗主题中实际聚焦搜索输入框、按钮、Tabs、代码滚动区、图标卡片及 iframe 表单，核对 outline 为 0、ring 透明，原有边框和阴影保持。检查容器的 `focus-within` / `:has(input:focus-visible)`，防止子输入框消除描边后父容器仍显示焦点框。用 Tab、方向键、Enter、Esc 验证导航、选择、激活及关闭后焦点恢复，并查看稳定状态截图。桌面产品未改动时使用后台浏览器验证设计站，无需启动整个 Electron 应用。

## 原始文档的编码与路由

从仓库规范生成 `/DESIGN.md`，从公开条目清单生成 `/llms.txt` 和完整组件索引（例如 `/inventory.json`），按部署前缀调整路径。三个顶部入口均以外链在新标签页显示原始文件，同源也如此；不进入 MDX 页面树或站内全文搜索，已有 `/design`、`/inventory` 渲染路由跳转到各自原始文件。基础组件与页面组件的详情文档继续保留。原文文件内容为 UTF-8，实际提供资源的服务返回：

```http
Content-Type: text/plain; charset=utf-8
```

静态预览和部署也要配置该响应头，不能依赖开发服务器的设置。浏览器实测中文正文、最终地址和响应头；不存在的文件返回 404，不回退为 SPA 页面。JSON 保持 `application/json; charset=utf-8`。发布链接时核对 Markdown 相对链接的文件基准，只输出一个规范文件名。

## 图标和长期维护

已有 Lucide、Iconify 或私有 SVG 图标时，目录复用项目的导入方式。若选 Iconify，可约定 Carbon 等图集，区分可搜索的 `carbon:search` 标识和项目实际支持的导入写法。从同一份已用图标清单生成卡片网格与搜索项，按图标标识去重，兼容名仍可搜索。每张卡片只显示居中的真实图形和完整标识，点击或键盘激活整卡复制调用；不堆叠独立复制按钮、导出名或代码折叠区。搜索命中定位到网格中的锚点。

将 DESIGN.md 保存在仓库原有规范位置，按上节发布原文。变更组件规则时同步规范、目录条目与 Agent 索引，确认生产产物中的原文链接可达。

可以用“给共享按钮增加一种大小”检查维护流程。修改共享组件的尺寸定义，在按钮预览中展示新尺寸，业务页按需使用同一属性；规范说明适用场景。验收时从深链打开按钮示例，通过键盘操作并查看源码入口，再到实际使用页核对同一尺寸和焦点状态。
