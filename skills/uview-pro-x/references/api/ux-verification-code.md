<!-- 生成物，勿手改：由 scripts/gen-api-cards.mjs 渲染，改动会在下次再生成时丢失 -->

# ux-verification-code API

> 来源：`components/ux-verification-code`（uview-pro-x v2.1.17）
> API 指纹：`sha256:6592603897224ec7e6120ded52907f1d317a4ae257198977fd415ead03434136`
> 再生成（组件库源码可读时）：`node scripts/gen-api-cards.mjs --lib <uview-pro-x 路径> --only verification-code`

考虑到用户实际发送验证码的场景，可能是一个按钮，也可能是一段文字，提示语各有不同，所以本组件不提供界面显示，只提供提示语，由用户将提示语嵌入到具体的场景

## 属性

| 属性 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `custom-style` / `customStyle` | 自定义根节点样式 | `string \| JsonObject` | - |
| `custom-class` / `customClass` | 自定义根节点样式类 | `string` | `''` |
| `seconds` | 倒计时所需的秒数，小于 1 时回退为 60 | `number \| string` | `60` |
| `start-text` / `startText` | 开始前的提示语，为空时取语言包 uVerificationCode.startText | `string` | `''` |
| `change-text` / `changeText` | 倒计时期间的提示语，优先用 {s} 占位剩余秒数，无 {s} 时回退替换首个 x/X；为空时取语言包 uVerificationCode.changeText | `string` | `''` |
| `end-text` / `endText` | 倒计时结束的提示语，为空时取语言包 uVerificationCode.endText | `string` | `''` |
| `keep-running` / `keepRunning` | 是否在 H5 刷新或各端返回再进入时继续倒计时 | `boolean` | `false` |
| `unique-key` / `uniqueKey` | 区分多个页面或多个倒计时组件本地存储的 key 前缀，仅 keepRunning 生效；多实例须传不同值 | `string` | `''` |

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
| `@change` | `text: string` | 提示语变化时触发（开始、每秒、结束、重置），回调为当前提示文本 |
| `@start` | - | 开始倒计时触发 |
| `@end` | - | 结束倒计时触发 |

## 插槽

无插槽。

## 外部样式类

| 名称 | 说明 |
| --- | --- |
| `custom-class` | 自定义根节点样式类 |

## 命令式方法（通过组件 ref 调用）

| 方法 | 说明 |
| --- | --- |
| `start` | - |
| `reset` | - |
| `canGetCode` | - |
