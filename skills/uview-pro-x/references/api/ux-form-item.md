<!-- 生成物，勿手改：由 scripts/gen-api-cards.mjs 渲染，改动会在下次再生成时丢失 -->

# ux-form-item API

> 来源：`components/ux-form-item`（uview-pro-x v2.1.12）
> API 指纹：`sha256:38d2055466b9e557bc354c06916ee25628d73f356acd2b7a2223a15b6017a1c7`
> 再生成（组件库源码可读时）：`node scripts/gen-api-cards.mjs --lib <uview-pro-x 路径> --only form-item`

此组件一般用于表单场景，可以配置Input输入框，Select弹出框，进行表单验证等。

## 属性

| 属性 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `custom-style` / `customStyle` | 自定义根节点样式 | `string \| JsonObject` | - |
| `custom-class` / `customClass` | 自定义根节点样式类 | `string` | `''` |
| `label` | input 的 label 提示语 | `string` | `''` |
| `prop` | 表单域 model 对象的属性名，validate、resetFields 依赖该字段 | `string` | `''` |
| `border-bottom` / `borderBottom` | 是否显示表单域的下划线边框 | `string \| boolean` | `''` |
| `label-position` / `labelPosition` | label 的位置，left-左边，top-上边 | `string` | `''` |
| `label-width` / `labelWidth` | label 的宽度，单位px | `string \| number` | `''` |
| `label-style` / `labelStyle` | label 的样式，对象形式 | `JsonObject` | - |
| `label-align` / `labelAlign` | label 字体的对齐方式 | `string` | `''` |
| `right-icon` / `rightIcon` | 右侧图标 | `string` | `''` |
| `left-icon` / `leftIcon` | 左侧图标 | `string` | `''` |
| `left-icon-prefix` / `leftIconPrefix` | 左侧图标的图标库前缀（前缀即 font-family 名；空串为内置图标库） | `string` | `''` |
| `right-icon-prefix` / `rightIconPrefix` | 右侧图标的图标库前缀（前缀即 font-family 名；空串为内置图标库） | `string` | `''` |
| `left-icon-style` / `leftIconStyle` | 左侧图标的样式 | `JsonObject` | - |
| `right-icon-style` / `rightIconStyle` | 右侧图标的样式 | `JsonObject` | - |
| `required` | 是否显示左边的必填星号，只作显示用，具体校验必填的逻辑，请在 rules 中配置（默认false） | `boolean` | `false` |
| `size` | 表单内组件的大小，仅支持预设值 default/small/large | `string` | `''` |

## 类型定义

> 本卡引用的自定义类型展开定义（源自组件 types.ts / 全局 types/global.ts），对象字面量可直接赋值。

| 类型 | 定义 |
| --- | --- |
| `JsonObject` | `Record<string, any>`（普通对象，任意键值、可嵌套；全库统一对象类型，含内联样式） |

## 双向绑定（v-model）

该组件无双向绑定。

## 事件

无类型化自定义事件（原生事件不受影响，可直接透传监听）。

## 插槽

| 插槽名 | 说明 |
| --- | --- |
| `leftIcon` | 自定义左侧图标 |
| `label` | 自定义 label 内容 |
| `default` | 表单项内容，放置输入类组件（如 ux-input） |
| `rightIcon` | 自定义右侧图标 |
| `right` | 自定义右侧内容 |

## 外部样式类

| 名称 | 说明 |
| --- | --- |
| `custom-class` | 自定义根节点样式类 |

## 命令式方法（通过组件 ref 调用）

| 方法 | 说明 |
| --- | --- |
| `validation` | - |
| `resetField` | - |
| `onFieldBlur` | - |
| `onFieldChange` | - |
