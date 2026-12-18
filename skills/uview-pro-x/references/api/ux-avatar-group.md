<!-- 生成物，勿手改：由 scripts/gen-api-cards.mjs 渲染，改动会在下次再生成时丢失 -->

# ux-avatar-group API

> 来源：`components/ux-avatar-group`（uview-pro-x v2.1.19）
> API 指纹：`sha256:f5411d3d3e63bd6a86584c46d9ef96b3e7459afc5083ffebafb6c480e4f9d1bf`
> 再生成（组件库源码可读时）：`node scripts/gen-api-cards.mjs --lib <uview-pro-x 路径> --only avatar-group`

把多个 ux-avatar 横向叠放：统一尺寸与形状、按比例互相压盖，超过 max 时把多余头像折叠成 +N。成员需直接写在默认插槽里——子头像经组上下文继承 size / shape，并按注册顺序计算重叠与截断。

## 属性

| 属性 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `custom-style` / `customStyle` | 自定义根节点样式 | `string \| JsonObject` | - |
| `custom-class` / `customClass` | 自定义根节点样式类 | `string` | `''` |
| `max` | 最多显示几个头像，0 表示不限，超出部分折叠为 +N | `number` | `0` |
| `size` | 头像尺寸，large-大，default-中等，small-小，数值则单位为px；子头像未显式设置时继承 | `string \| number` | `'default'` |
| `shape` | 头像形状：square-小圆角 4px 方形，circle-正圆；子头像未显式设置时继承 | `circle`｜`square` | `'circle'` |
| `overlap` | 相邻头像重叠比例，取值 0~1，相对头像尺寸，0 表示不重叠 | `number` | `0.3` |
| `collapse-text` / `collapseText` | 折叠位文案，为空时显示 +N | `string` | `''` |
| `collapse-text-size` / `collapseTextSize` | 折叠位文字字号，单位px；不传按头像尺寸自动缩放 | `string \| number` | `''` |

## 类型定义

> 本卡引用的自定义类型展开定义（源自组件 types.ts / 全局 types/global.ts），对象字面量可直接赋值。

| 类型 | 定义 |
| --- | --- |
| `JsonObject` | `Record<string, any>`（普通对象，任意键值、可嵌套；全库统一对象类型，含内联样式） |

## 双向绑定（v-model）

该组件无双向绑定。

## 事件

| 事件 | 回调参数 | 说明 |
| --- | --- | --- |
| `@exceed` | `count: number` | 点击折叠位时触发，回调为被折叠的头像数量 |

## 插槽

| 插槽名 | 说明 |
| --- | --- |
| `default` | 头像列表，放 ux-avatar |

## 外部样式类

| 名称 | 说明 |
| --- | --- |
| `custom-class` | 自定义根节点样式类 |
