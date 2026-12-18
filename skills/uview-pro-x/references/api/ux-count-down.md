<!-- 生成物，勿手改：由 scripts/gen-api-cards.mjs 渲染，改动会在下次再生成时丢失 -->

# ux-count-down API

> 来源：`components/ux-count-down`（uview-pro-x v2.1.19）
> API 指纹：`sha256:4797c41ead7d4ca3176a010a63ec91b7660d93383b20f1e5647880e19a03263e`
> 再生成（组件库源码可读时）：`node scripts/gen-api-cards.mjs --lib <uview-pro-x 路径> --only count-down`

用于活动截止、秒杀等场景的倒计时展示：按天、时、分、秒分段渲染，也可用格式模板输出整段文本，结束时触发回调

## 属性

| 属性 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `custom-style` / `customStyle` | 自定义根节点样式 | `string \| JsonObject` | - |
| `custom-class` / `customClass` | 自定义根节点样式类 | `string` | `''` |
| `timestamp` | 倒计时的时间，秒为单位 | `number \| string` | `0` |
| `format` | 文本模板，如 HH:mm:ss、DD HH:mm:ss；为空时按分段盒子渲染 | `string` | `''` |
| `autoplay` | 是否自动开始倒计时，false 时需手动调用 start / pause / reset 方法 | `boolean` | `true` |
| `separator` | 分隔符，colon 为英文冒号，zh 为中文 | `string` | `'colon'` |
| `separator-size` / `separatorSize` | 分隔符的字体大小，单位 px | `number \| string` | `DEFAULT_SEPARATOR_SIZE` |
| `separator-color` / `separatorColor` | 分隔符的颜色 | `string` | `''` |
| `color` | 字体颜色 | `string` | `''` |
| `font-size` / `fontSize` | 字体大小，单位 px | `number \| string` | `DEFAULT_FONT_SIZE` |
| `bg-color` / `bgColor` | 数字背景颜色 | `string` | `''` |
| `height` | 数字框高度（宽度等同此值），单位 px | `number \| string` | `'auto'` |
| `show-border` / `showBorder` | 是否显示数字框 | `boolean` | `false` |
| `border-color` / `borderColor` | 边框颜色 | `string` | `''` |
| `show-seconds` / `showSeconds` | 是否显示秒 | `boolean` | `true` |
| `show-minutes` / `showMinutes` | 是否显示分钟 | `boolean` | `true` |
| `show-hours` / `showHours` | 是否显示小时 | `boolean` | `true` |
| `show-days` / `showDays` | 是否显示“天” | `boolean` | `true` |
| `hide-zero-day` / `hideZeroDay` | 当"天"的部分为0时，不显示 | `boolean` | `false` |
| `millisecond` | 是否按毫秒粒度刷新（默认按秒） | `boolean` | `false` |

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
| `@end` | - | 倒计时结束 |
| `@change` | `value: number` | 每秒触发一次，回调为当前剩余的倒计秒数 |

## 插槽

| 插槽名 | 说明 |
| --- | --- |
| `default` | 文本模板模式下的自定义渲染，插槽参数 current 为当前剩余时间；仅在 format 非空时渲染 |

## 外部样式类

| 名称 | 说明 |
| --- | --- |
| `custom-class` | 自定义根节点样式类 |

## 命令式方法（通过组件 ref 调用）

| 方法 | 说明 |
| --- | --- |
| `start` | - |
| `pause` | - |
| `reset` | - |
| `end` | - |
