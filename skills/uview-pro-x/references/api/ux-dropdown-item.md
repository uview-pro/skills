<!-- 生成物，勿手改：由 scripts/gen-api-cards.mjs 渲染，改动会在下次再生成时丢失 -->

# ux-dropdown-item API

> 来源：`components/ux-dropdown-item`（uview-pro-x v2.1.17）
> API 指纹：`sha256:177f2626dfd4a60093de03520eff6486c9796020560a9dcbbfddf936620fbf15`
> 再生成（组件库源码可读时）：`node scripts/gen-api-cards.mjs --lib <uview-pro-x 路径> --only dropdown-item`

配合 `ux-dropdown` 的菜单项：向父级登记标题、禁用与可见性，菜单栏与展开层由父级统一渲染。展开时默认渲染内置单选列表，提供默认插槽则改用插槽；选中后收起并回写 v-model，标题可换成所选文案。

## 属性

| 属性 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `custom-style` / `customStyle` | 自定义面板根节点样式 | `string \| JsonObject` | - |
| `custom-class` / `customClass` | 自定义面板根节点样式类 | `string` | `''` |
| `name` | 菜单项标识，空值按注册顺序生成；用于父组件 open(name) 与 v-for 稳定 | `string \| number` | `''` |
| `title` | 菜单栏标题 | `string` | `''` |
| `options` | 内置单选列表 | `DropdownOption[]` | - |
| `label-name` / `labelName` | 选项文案字段名（默认 label） | `string` | `'label'` |
| `value-name` / `valueName` | 选项值字段名（默认 value） | `string` | `'value'` |
| `title-name` / `titleName` | 选项标题字段名：选中后菜单栏取这个字段，留空回退 label（默认 title） | `string` | `'title'` |
| `show-selected` / `showSelected` | 标题显示所选文案而非 title（默认 true）；匹配不到时回退 title | `boolean` | `true` |
| `highlight-selected` / `highlightSelected` | 选中后标题是否保持激活色：默认 false（只在展开时高亮，收起后靠文案变化体现已选） | `boolean` | `false` |
| `disabled` | 是否禁用：标题置灰且点击无效（默认 false） | `boolean` | `false` |
| `show` | 是否进入菜单栏，false 时不占位（默认 true） | `boolean` | `true` |
| `max-height` / `maxHeight` | 面板内容限高，留空按内容自然高；有值时超出滚动 | `string \| number` | `''` |
| `panel-width` / `panelWidth` | 这一项展开时的面板宽度：设置后覆盖父级 panel-width，留空跟随父级；它不改菜单栏标题格的宽度，标题格始终等分菜单栏；同样接受 menu / screen，数值按 config.unit 解释，百分比相对视口宽 | `string \| number` | `''` |

## 类型定义

> 本卡引用的自定义类型展开定义（源自组件 types.ts / 全局 types/global.ts），对象字面量可直接赋值。

| 类型 | 定义 |
| --- | --- |
| `DropdownOption` | `{ label: string; title?: string; value: string \| number; disabled?: boolean; }` |
| `JsonObject` | `Record<string, any>`（普通对象，任意键值、可嵌套；全库统一对象类型，含内联样式） |

## 双向绑定（v-model）

| 写法 | 通道 | 说明 |
| --- | --- | --- |
| `v-model` | defineModel（组件内可直接改写） | `modelValue` 属性，默认 - |

> ⚠️ `show` 为单向属性（无 `update:show` 事件），**不支持** `v-model:show`。

## 事件

| 事件 | 回调参数 | 说明 |
| --- | --- | --- |
| `@change` | `value: string \| number` | 选中某个选项时触发，参数为选中值 |

## 插槽

| 插槽名 | 说明 |
| --- | --- |
| `default` | 自定义面板内容（存在时不渲染内置列表） |

## 外部样式类

| 名称 | 说明 |
| --- | --- |
| `custom-class` | 自定义根节点样式类 |

## 命令式方法（通过组件 ref 调用）

| 方法 | 说明 |
| --- | --- |
| `isActive` | - |
| `itemName` | - |
