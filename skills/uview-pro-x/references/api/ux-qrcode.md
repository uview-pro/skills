<!-- 生成物，勿手改：由 scripts/gen-api-cards.mjs 渲染，改动会在下次再生成时丢失 -->

# ux-qrcode API

> 来源：`components/ux-qrcode`（uview-pro-x v2.1.17）
> API 指纹：`sha256:4ab6bef109b1a7bf9e8b7f8a061bc3c9a233e363769518d70ab22ff0322e3584`
> 再生成（组件库源码可读时）：`node scripts/gen-api-cards.mjs --lib <uview-pro-x 路径> --only qrcode`

基于 canvas 2D 的二维码，支持自定义颜色、定位符与数据点形状、中心 logo、静区宽度与状态覆盖层；颜色固定走 prop 默认黑白（不跟随主题与暗黑，反色会显著降低可扫性），导出为 png 的 base64 dataURL

## 属性

| 属性 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `text` | 要编码的内容（必填，缺省按空串处理） | `string` | `''` |
| `size` | 组件边长（px），含静区 | `string \| number` | `160` |
| `color` | 数据点与定位符颜色 | `string` | `'#000000'` |
| `bg-color` / `bgColor` | 背景与静区颜色（同时是导出图底色） | `string` | `'#ffffff'` |
| `error-level` / `errorLevel` | 纠错等级 | `L`｜`M`｜`Q`｜`H` | `'M'` |
| `logo` | 中心 logo 图片地址 | `string` | `''` |
| `logo-width` / `logoWidth` | 中心 logo 宽（px） | `string \| number` | `30` |
| `logo-height` / `logoHeight` | 中心 logo 高（px） | `string \| number` | `30` |
| `padding` | 静区宽度（px），计入 size | `string \| number` | `0` |
| `eye-shape` / `eyeShape` | 定位符形状 | `square`｜`circle`｜`round` | `'square'` |
| `dot-shape` / `dotShape` | 数据点形状 | `square`｜`circle` | `'square'` |
| `show-status` / `showStatus` | 是否渲染状态层 | `boolean` | `false` |
| `custom-class` / `customClass` | 根节点自定义类 | `string` | `''` |
| `custom-style` / `customStyle` | 根节点自定义样式 | `string \| JsonObject` | - |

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
| `@complete` | `image: string` | 首次绘制成功后触发一次，回传 png 的 base64 dataURL |
| `@error` | `errMsg: string` | 内容为空、超出容量或画布不可用时触发，回传错误文案 |

## 插槽

| 插槽名 | 说明 |
| --- | --- |
| `status` | 状态覆盖层内容，仅在 showStatus 为 true 时渲染 |

## 外部样式类

| 名称 | 说明 |
| --- | --- |
| `custom-class` | 自定义根节点样式类 |

## 命令式方法（通过组件 ref 调用）

| 方法 | 说明 |
| --- | --- |
| `toDataURL` | - |
| `refresh` | - |
