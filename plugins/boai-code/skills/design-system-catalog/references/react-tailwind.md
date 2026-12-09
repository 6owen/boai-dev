<!--
[INPUT]: 项目主题作用域、Tailwind 映射与实际组件导出。
[OUTPUT]: Token 总表、图标总览与规范阅读页的接入方法。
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

采集主题值时复用主题声明。对于只匹配 `:root.dark` 的规则，普通子元素的 `.dark` 类无法命中。可以让浅色与深色的测量节点匹配同一份实际主题 CSS（包括别名依赖），或在独立的主题文档根节点测量。避免为取色临时切换用户正在浏览的主题。从主题源头枚举新增变量，框架自带标尺与应用定义的变量可按来源分组。[Tailwind 主题变量](https://tailwindcss.com/docs/theme#referencing-other-variables) · [shadcn/ui 主题](https://ui.shadcn.com/docs/theming)

## 把交互和索引分开维护

一份小注册表就能驱动列表、详情和深链。下例假设项目已导出使用主色且支持 `size="sm"` 的 Button；根据本地组件签名调整。示例放在 TSX 模块，点击操作在预览内生效。

```tsx
import { useState, type ComponentType } from 'react'
import { Button } from '@/components/ui/button'

type ComponentEntry = {
  id: string
  label: string
  source: string
  Preview: ComponentType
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
  { id: 'button', label: '按钮', source: 'src/components/ui/button.tsx', Preview: ButtonPreview },
]
```

用稳定的 `id` 读取 URL 查询参数，详情中直接渲染 `<entry.Preview />`。按功能分组；菜单、弹窗等示例提供实际可操作的触发器。布局条目指向共享布局导出；涉及路由、断点、滚动或浮层定位时，可在独立预览路由或 iframe 中挂载同一个布局。为依赖会话或后端的页面传入代表性数据，明确预览所用状态。

页面少时在条目中登记实际用例，或复用路由元数据；有多处消费者时，再从构建期模块图派生。解析路径别名和重导出，区分多个路由共用一个壳与某个视图确实使用该组件。对难以静态解析的动态分支允许显式登记。源码查看可先提供仓库相对路径；Vite 内需要显示源码时，可用限定在前端组件目录的懒加载 `import.meta.glob` 与 `?raw`。其他构建器使用静态导入或构建前清单。[Vite Glob Import](https://vite.dev/guide/features.html#glob-import)

## 图标和长期维护

已有 Lucide、Iconify 或私有 SVG 图标时，目录复用项目的导入方式。若选 Iconify，可约定 Carbon 等图集，区分可搜索的 `carbon:search` 标识和项目实际支持的导入写法。从同一份已用图标清单生成网格与搜索项，在每个图标旁显示完整标识和可复制的实际调用。搜索命中定位到网格中的锚点。

将仓库的 DESIGN.md 接入项目现有的 Markdown 或 MDX 渲染链，在独立 DocsPage 中呈现。保留相对资源链接的文件基准，检查生产构建中的表格、站内导航和文件链接。

可以用“给共享按钮增加一种大小”检查维护流程。修改共享组件的尺寸定义，在按钮预览中展示新尺寸，业务页按需使用同一属性；规范说明适用场景。验收时从深链打开按钮示例，通过键盘操作并查看源码入口，再到实际使用页核对同一尺寸和焦点状态。
