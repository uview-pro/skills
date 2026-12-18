<!-- 生成物，勿手改：由 scripts/gen-api-cards.mjs 渲染，改动会在下次再生成时丢失 -->

# ux-status-bar API

> 来源：`components/ux-status-bar`（uview-pro-x-uts v1.2.19）
> API 指纹：`sha256:939e2e6842b7a15d3df3d5dbe4a6f7e5505ab55ec9e60f36b5b98ee057627579`
> 再生成（组件库源码可读时）：`node scripts/gen-api-cards.mjs --lib <uview-pro-x-uts 路径> --only status-bar`

沉浸式状态栏适配：按系统状态栏高度自动撑起占位区，并可设置背景色

## 属性

| 属性 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `custom-style` / `customStyle` | 自定义根节点样式 | `string \| UTSJSONObject` | - |
| `custom-class` / `customClass` | 自定义根节点样式类 | `string` | `''` |
| `background` | 背景颜色 | `string` | `'transparent'` |

## 双向绑定（v-model）

该组件无双向绑定。

## 事件

无类型化自定义事件（原生事件不受影响，可直接透传监听）。

## 插槽

| 插槽名 | 说明 |
| --- | --- |
| `default` | 状态栏区域内的自定义内容 |

## 外部样式类

| 名称 | 说明 |
| --- | --- |
| `custom-class` | 自定义根节点样式类 |
