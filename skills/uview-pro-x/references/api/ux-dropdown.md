<!-- 生成物，勿手改：由 scripts/gen-api-cards.mjs 渲染，改动会在下次再生成时丢失 -->

# ux-dropdown API

> 来源：`components/ux-dropdown`（uview-pro-x v2.1.19）
> API 指纹：`sha256:fc5faff9e9bc68114e19c3cbea02f37a6f20b70328e78423587a9021f53e8b54`
> 再生成（组件库源码可读时）：`node scripts/gen-api-cards.mjs --lib <uview-pro-x 路径> --only dropdown`

菜单栏标题 + 展开面板的组合控件，面板内容由 `ux-dropdown-item` 提供（内置单选列表或默认插槽）。面板从菜单边铺向屏幕另一侧，点面板外任意位置收起，也能直接切到其它标题；高度取内容自然高与可用高度中的较小值，超出在面板内滚动。默认与菜单栏等宽（panelWidth 可改），只有展开项标题为激活色；fixed 时固定在顶部，否则页面滚动即收起。

## 属性

| 属性 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `custom-style` / `customStyle` | 自定义根节点样式 | `string \| JsonObject` | - |
| `custom-class` / `customClass` | 自定义根节点样式类 | `string` | `''` |
| `direction` | 展开方向，down-向下展开，up-向上展开（默认 down） | `DropdownDirection`（`down`｜`up`） | `'down'` |
| `height` | 菜单栏高度，数字按 config.unit 解释（默认 44） | `string \| number` | `44` |
| `title-size` / `titleSize` | 标题区字号，showSelected 后的已选文案同字号（默认 15） | `string \| number` | `15` |
| `arrow-icon` / `arrowIcon` | 箭头图标名（默认 arrow-down） | `string` | `'arrow-down'` |
| `arrow-icon-size` / `arrowIconSize` | 箭头尺寸（默认 14） | `string \| number` | `14` |
| `active-color` / `activeColor` | 激活态标题与箭头色（展开项与已选值项），空值取主题色 primary | `string` | `''` |
| `inactive-color` / `inactiveColor` | 未激活标题色，空值取主题主内容色 mainColor | `string` | `''` |
| `border-bottom` / `borderBottom` | 菜单栏是否显示下边框（默认 false） | `boolean` | `false` |
| `border-radius` / `borderRadius` | 面板圆角，等宽菜单栏时只圆菜单对侧两角；自定义宽度时只圆未贴屏幕边的角（默认 8） | `string \| number` | `8` |
| `panel-border` / `panelBorder` | 面板是否显示 1px 描边，描边取主题边框色，贴菜单那一侧不描（默认 false） | `boolean` | `false` |
| `panel-width` / `panelWidth` | 面板宽度：menu-跟随菜单栏（默认）/ screen-铺满视口 / 数值按 config.unit 解释 / 百分比相对视口宽；自定义宽度时以展开的标题项居中，展开项自带 width 时以它为准 | `string \| number` | `'menu'` |
| `mask-bg-color` / `maskBgColor` | 遮罩底色，空值取主题遮罩色 maskColor，传全透明即纯点击捕获（默认空） | `string` | `''` |
| `mask-close-able` / `maskCloseAble` | 点击遮罩是否关闭面板（默认 true） | `boolean` | `true` |
| `duration` | 展开 / 收起过渡时长，单位 ms（默认 300） | `string \| number` | `300` |
| `navbar` | 页面顶部结构：default-原生导航栏 / custom-自绘导航栏 / none-全屏无导航栏 / 数值-自绘导航栏本体高度；空值读全局 componentProps['ux-dropdown'].navbar，最终回退 default | `string \| number` | `''` |
| `fixed` | 菜单栏是否固定在顶部，避让高度由 navbar 决定（默认 false）；App 端不要运行时改，确需动态切换时用 v-if 重新初始化 | `boolean` | `false` |
| `offset-top` / `offsetTop` | 在 navbar 算出的避让高度之上叠加的额外偏移，数字按 config.unit 解释（默认 0） | `string \| number` | `0` |
| `z-index` / `zIndex` | 展开层层级，空值取主题层级 $u.zIndex.dropdown | `string \| number` | `''` |

## 类型定义

> 本卡引用的自定义类型展开定义（源自组件 types.ts / 全局 types/global.ts），对象字面量可直接赋值。

| 类型 | 定义 |
| --- | --- |
| `DropdownDirection` | `'down' \| 'up'` |
| `JsonObject` | `Record<string, any>`（普通对象，任意键值、可嵌套；全库统一对象类型，含内联样式） |

## 双向绑定（v-model）

该组件无双向绑定。

## 事件

| 事件 | 回调参数 | 说明 |
| --- | --- | --- |
| `@open` | - | 展开时触发（通知型，无载荷） |
| `@close` | - | 开始收起时触发（通知型，无载荷） |
| `@change` | `name: string` | 激活项变化时触发，参数为当前激活项 name，空串表示收起 |

## 插槽

| 插槽名 | 说明 |
| --- | --- |
| `default` | 放置 ux-dropdown-item |

## 外部样式类

| 名称 | 说明 |
| --- | --- |
| `custom-class` | 自定义根节点样式类 |

## 命令式方法（通过组件 ref 调用）

| 方法 | 说明 |
| --- | --- |
| `open` | - |
| `close` | - |
| `refresh` | - |
