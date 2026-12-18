<!-- 生成物，勿手改：由 scripts/gen-api-cards.mjs 渲染，改动会在下次再生成时丢失 -->

# ux-datetime-picker API

> 来源：`components/ux-datetime-picker`（uview-pro-x-uts v1.2.19）
> API 指纹：`sha256:d2a49fb46c88ec0138ed96941ece206914fb9e44e77ca045b34bfa9e045d6684`
> 再生成（组件库源码可读时）：`node scripts/gen-api-cards.mjs --lib <uview-pro-x-uts 路径> --only datetime-picker`

由 ux-popup 从底部弹出的日期时间选择器，内部使用原生 picker-view，支持 date-年月日 / time-时分 / datetime-年月日时分三种模式；通过 v-model 绑定当前值与 v-model:show 控制显隐，startTime / endTime 限定可选范围，format 含 ss 时显示秒列；提供 header / prefix / indicator / suffix / footer 五个插槽自定义外观。

## 属性

| 属性 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `custom-style` / `customStyle` | 自定义根节点样式 | `string \| UTSJSONObject` | - |
| `custom-class` / `customClass` | 自定义根节点样式类 | `string` | `''` |
| `mode` | 选择模式：date-年月日 \| time-时分 \| datetime-年月日时分，默认 datetime | `DateTimePickerMode`（`date`｜`time`｜`datetime`） | `'datetime'` |
| `format` | 值字符串格式，空则按 mode 取默认；含 ss 时显示秒列 | `string` | `''` |
| `start-time` / `startTime` | 最小可选时间，三种模式均生效（time 模式取时分秒部分） | `string \| number` | `''` |
| `end-time` / `endTime` | 最大可选时间，三种模式均生效（time 模式取时分秒部分） | `string \| number` | `''` |
| `title` | 默认头部标题（header 插槽替换头部时不生效） | `string` | `''` |
| `cancel-text` / `cancelText` | 默认头部取消按钮文字，空则取语言包 | `string` | `''` |
| `confirm-text` / `confirmText` | 默认头部确认按钮文字，空则取语言包 | `string` | `''` |
| `cancel-color` / `cancelColor` | 默认头部取消按钮颜色，空则取内容色 | `string` | `''` |
| `confirm-color` / `confirmColor` | 默认头部确认按钮颜色，空则取主题色 | `string` | `''` |
| `show-unit` / `showUnit` | 是否在选中行数值右侧常驻显示单位（年/月/日/时/分/秒），列内数字保持纯数字不跳动；使用 indicator 插槽时不生效，默认 true | `boolean` | `true` |
| `mask-close-able` / `maskCloseAble` | 是否允许点击遮罩关闭，默认 true | `boolean` | `true` |
| `safe-area-inset-bottom` / `safeAreaInsetBottom` | 是否开启底部安全区适配，默认 true | `boolean` | `true` |
| `z-index` / `zIndex` | 弹出层级，0 回退全局 popup 层级，默认 0 | `number \| string` | `0` |

## 双向绑定（v-model）

| 写法 | 通道 | 说明 |
| --- | --- | --- |
| `v-model:show` | defineModel（组件内可直接改写） | `show` 属性，默认 `false` |
| `v-model` | defineModel（组件内可直接改写） | `modelValue` 属性，默认 - |

## 事件

| 事件 | 回调参数 | 说明 |
| --- | --- | --- |
| `@confirm` | `result: DateTimePickerResult` | 点击确认时触发，携带 { value, timestamp, year, month, day, hour, minute, second }（同时写回 v-model 并收起弹窗） |
| `@change` | `result: DateTimePickerResult` | 滚动选中变化时触发，携带 { value, timestamp, year, month, day, hour, minute, second }（不写回 v-model） |
| `@cancel` | - | 点击取消按钮时触发（不写回 v-model）；遮罩关闭只收起不触发 |

## 插槽

| 插槽名 | 说明 |
| --- | --- |
| `header` | 头部栏（作用域为当前选中结果），存在时替换默认头部 |
| `prefix` | 头部栏下方、滚轮上方的附加内容区（作用域为当前选中结果） |
| `indicator` | 选中行浮层（作用域为当前选中结果），存在时列内不再拼接单位、选中行文字由组件加蓝色加粗高亮（数值随列滚动，不在浮层重复渲染），浮层常显且透明底，用于放单位、标签等装饰内容 |
| `suffix` | 滚轮下方、底部栏上方的附加内容区（作用域为当前选中结果） |
| `footer` | 底部操作栏（作用域为当前选中结果），默认不渲染 |

## 外部样式类

| 名称 | 说明 |
| --- | --- |
| `custom-class` | 自定义根节点样式类 |

## 命令式方法（通过组件 ref 调用）

| 方法 | 说明 |
| --- | --- |
| `confirm` | - |
| `cancel` | - |
| `close` | - |
