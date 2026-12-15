<!-- 生成物，勿手改：由 scripts/gen-api-cards.mjs 渲染，改动会在下次再生成时丢失 -->

# ux-dropdown-item API

> 来源：`components/ux-dropdown-item`（uview-pro-x v2.1.12）
> API 指纹：`sha256:95a5e05fa9e7314eef3325472bff17f3be0a2a4f3ccb8e09cf72b973656a66d0`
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
| `AlignType` | `'top' \| 'center' \| 'bottom'` |
| `BackTopShape` | `'square' \| 'circle'` |
| `BadgeSize` | `'default' \| 'mini'` |
| `BeforeChangeInterceptor` | `() => Promise<boolean> \| boolean` |
| `BorderType` | `'surround' \| 'none' \| 'bottom'` |
| `ButtonFormType` | `'' \| 'submit' \| 'reset'` |
| `ButtonOpenType` | `\| 'feedback' \| 'share' \| 'getUserInfo' \| 'contact' \| 'getPhoneNumber' \| 'launchApp' \| 'openSetting' \| 'chooseAvatar' \| 'getAuthorize' \| 'lifestyle' \| 'contactShare' \| 'openGroupProfile' \| 'openGuildProfile' \| 'openPublicProfile' \| 'shareMessageToFriend' \| 'addFriend' \| 'addColorSign' \| 'addGroupApp' \| 'addToFavorites' \| 'chooseAddress' \| 'chooseInvoiceTitle' \| 'login' \| 'subscribe' \| 'favorite' \| 'watchLater' \| 'openProfile' \| 'agreePrivacyAuthorization'` |
| `ButtonScope` | `'phoneNumber' \| 'userInfo'` |
| `ButtonShape` | `'square' \| 'round' \| 'circle'` |
| `ButtonSize` | `SizeType` |
| `ButtonType` | `'primary' \| 'info' \| 'error' \| 'warning' \| 'success' \| 'default'` |
| `CalendarMode` | `'date' \| 'range'` |
| `CellItemArrowDirection` | `'right' \| 'up' \| 'down'` |
| `ColorType` | `\| 'primary' \| 'primaryDark' \| 'primaryDisabled' \| 'primaryLight' \| 'bgColor' \| 'bgWhite' \| 'bgGrayLight' \| 'bgGrayDark' \| 'bgBlack' \| 'info' \| 'infoDark' \| 'infoDisabled' \| 'infoLight' \| 'warning' \| 'warningDark' \| 'warningDisabled' \| 'warningLight' \| 'error' \| 'errorDark' \| 'errorDisabled' \| 'errorLight' \| 'success' \| 'successDark' \| 'successDisabled' \| 'successLight' \| 'mainColor' \| 'contentColor' \| 'tipsColor' \| 'lightColor' \| 'borderColor' \| 'whiteColor' \| 'blackColor' \| 'dividerColor' \| 'maskColor' \| 'shadowColor'` |
| `DarkMode` | `'auto' \| 'light' \| 'dark'` |
| `Direction` | `'horizontal' \| 'vertical'` |
| `DropdownDirection` | `'down' \| 'up'` |
| `DropdownOption` | `{ label: string; title?: string; value: string \| number; disabled?: boolean; }; export const ThemeType: ThemeType = 'primary'; export const SizeType: SizeType = 'default'; export const ImgMode: ImgMode = 'aspectFit'; export const Direction: Direction = 'horizontal'; export const DropdownDirection: DropdownDirection = 'down'; export const Sex: Sex = 'man'; export const Shape: Shape = 'square'; export const ButtonShape: ButtonShape = 'square'; export const ImageShape: ImageShape = 'square'; export const BackTopShape: BackTopShape = 'square'; export const Effect: Effect = 'linear'; export const TextAlign: TextAlign = 'left'; export const JustifyType: JustifyType = 'start'; export const AlignType: AlignType = 'top'; export const ScrollDirection: ScrollDirection = 'row'; export const PlayState: PlayState = 'play'; export const BadgeSize: BadgeSize = 'default'; export const ButtonType: ButtonType = 'primary'; export const ButtonSize: ButtonSize = 'default'; export const ButtonFormType: ButtonFormType = ''; export const ButtonScope: ButtonScope = 'phoneNumber'; export const ButtonOpenType: ButtonOpenType = 'feedback'; export const CalendarMode: CalendarMode = 'date'; export const CellItemArrowDirection: CellItemArrowDirection = 'right'; export const FormLabelPosition: FormLabelPosition = 'left'; export const FormRules: FormRules = new Map<string, FormRule[]>(); export const InputType: InputType = 'text'; export const InputAlign: InputAlign = 'left'; export const InputConfirmType: InputConfirmType = 'send'; export const InputLabelPosition: InputLabelPosition = 'left'; export const BorderType: BorderType = 'surround'; export const FormErrorType: FormErrorType = 'message'; export const IconLabelPosition: IconLabelPosition = 'left'; export const LineDirection: LineDirection = 'row'; export const LineBorderStyle: LineBorderStyle = 'solid'; export const LoadmoreStatus: LoadmoreStatus = 'loadmore'; export const LoadmoreIconType: LoadmoreIconType = 'circle'; export const MessageInputMode: MessageInputMode = 'box'; export const NumberKeyboardMode: NumberKeyboardMode = 'number'; export const PickerMode: PickerMode = 'region'; export const PopupMode: PopupMode = 'left'; export const PopupCloseIconPos: PopupCloseIconPos = 'top-left'; export const BeforeChangeInterceptor: BeforeChangeInterceptor = (): boolean => true; export const RowJustify: RowJustify = 'start'; export const RowAlign: RowAlign = 'top'; export const SearchShape: SearchShape = 'square'; export const SelectMode: SelectMode = 'single-column'; export const StepMode: StepMode = 'dot'; export const StepDirection: StepDirection = 'row'; export const SubsectionMode: SubsectionMode = 'button'; export const SwiperMode: SwiperMode = 'round'; export const SwiperIndicatorPosition: SwiperIndicatorPosition = 'topLeft'; export const TabsSwiperAutoCenterMode: TabsSwiperAutoCenterMode = 'window'; export const TagMode: TagMode = 'light'; export const TagShape: TagShape = 'square'; export const TagSize: TagSize = 'default'; export const EmptyMode: EmptyMode = 'cart'; export const ToastPosition: ToastPosition = 'top'; export const UploadSizeType: UploadSizeType = 'original'; export const UploadSourceType: UploadSourceType = 'album'; export const UploadAccept: UploadAccept = 'image'; export const UploadMode: UploadMode = 'grid'; export const UploadFileType: UploadFileType = 'image'; export const UploadStatus: UploadStatus = 'ready'; export const UploadRejectReason: UploadRejectReason = 'size'; export const FabPosition: FabPosition = 'left-top'; export const FabDirection: FabDirection = 'top'; export const TransitionPreset: TransitionPreset = 'fade'; export const JsonObject: JsonObject = {}; export const ColorType: ColorType = 'primary'; export const DarkMode: DarkMode = 'auto'; export const UViewProXThemeOptions: Array<Theme> = new Array<Theme>(); export const PaginationDirection: PaginationDirection = 'prev'` |
| `Effect` | `'linear' \| 'ease' \| 'ease-in' \| 'ease-in-out' \| 'ease-out' \| 'step-start' \| 'step-end'` |
| `EmptyMode` | `\| 'cart' \| 'page' \| 'search' \| 'address' \| 'wifi' \| 'order' \| 'coupon' \| 'favor' \| 'permission' \| 'history' \| 'news' \| 'message' \| 'list' \| 'data'` |
| `FabDirection` | `'top' \| 'bottom' \| 'left' \| 'right'` |
| `FabPosition` | `\| 'left-top' \| 'right-top' \| 'left-bottom' \| 'right-bottom' \| 'left-center' \| 'right-center' \| 'top-center' \| 'bottom-center'` |
| `FormErrorType` | `'message' \| 'border' \| 'border-bottom' \| 'none' \| 'toast'` |
| `FormLabelPosition` | `'left' \| 'top'` |
| `FormRule` | `{ required?: boolean; message?: string; trigger?: string; min?: number; max?: number; pattern?: RegExp; validator?: (value: any \| null) => boolean \| string; }` |
| `FormRules` | `Map<string, FormRule[]>` |
| `IconLabelPosition` | `'left' \| 'top' \| 'right' \| 'bottom'` |
| `ImageShape` | `'square' \| 'circle'` |
| `ImgMode` | `'aspectFit' \| 'aspectFill' \| 'widthFix' \| 'top' \| 'bottom' \| 'center' \| 'scaleToFill'` |
| `InputAlign` | `'left' \| 'center' \| 'right'` |
| `InputConfirmType` | `'send' \| 'search' \| 'next' \| 'go' \| 'done'` |
| `InputLabelPosition` | `'left' \| 'top'` |
| `InputType` | `\| 'text' \| 'number' \| 'idcard' \| 'digit' \| 'password' \| 'textarea' \| 'phone' \| 'url' \| 'email' \| 'safe-password' \| 'name' \| 'nickname' \| 'bank-card' \| 'tel' \| 'select'` |
| `JsonObject` | `Record<string, any>`（普通对象，任意键值、可嵌套；全库统一对象类型，含内联样式） |
| `JustifyType` | `'start' \| 'end' \| 'center' \| 'around' \| 'between'` |
| `LineBorderStyle` | `'solid' \| 'dashed' \| 'dotted'` |
| `LineDirection` | `'row' \| 'column'` |
| `LoadmoreIconType` | `'circle' \| 'flower'` |
| `LoadmoreStatus` | `'loadmore' \| 'loading' \| 'nomore'` |
| `MessageInputMode` | `'box' \| 'bottomLine' \| 'middleLine'` |
| `NumberKeyboardMode` | `'number' \| 'card'` |
| `PaginationDirection` | `'prev' \| 'next'` |
| `PickerMode` | `'region' \| 'time' \| 'selector' \| 'multiSelector'` |
| `PlayState` | `'play' \| 'paused'` |
| `PopupCloseIconPos` | `'top-left' \| 'top-right' \| 'bottom-left' \| 'bottom-right'` |
| `PopupMode` | `'left' \| 'right' \| 'top' \| 'bottom' \| 'center'` |
| `RowAlign` | `'top' \| 'center' \| 'bottom'` |
| `RowJustify` | `\| 'start' \| 'flex-start' \| 'end' \| 'flex-end' \| 'center' \| 'around' \| 'space-around' \| 'between' \| 'space-between'` |
| `ScrollDirection` | `'row' \| 'column'` |
| `SearchShape` | `'square' \| 'round'` |
| `SelectMode` | `'single-column' \| 'mutil-column' \| 'mutil-column-auto'` |
| `Sex` | `'man' \| 'woman'` |
| `Shape` | `'square' \| 'round' \| 'circle'` |
| `SizeType` | `'default' \| 'small' \| 'large'` |
| `StepDirection` | `'row' \| 'column'` |
| `StepMode` | `'dot' \| 'number'` |
| `SubsectionMode` | `'button' \| 'subsection'` |
| `SwiperIndicatorPosition` | `\| 'topLeft' \| 'topCenter' \| 'topRight' \| 'bottomLeft' \| 'bottomCenter' \| 'bottomRight'` |
| `SwiperMode` | `'round' \| 'dot' \| 'rect' \| 'number' \| 'none'` |
| `TabsSwiperAutoCenterMode` | `'window'` |
| `TagMode` | `'light' \| 'dark' \| 'plain'` |
| `TagShape` | `'square' \| 'round' \| 'roundLeft' \| 'roundRight'` |
| `TagSize` | `'default' \| 'mini'` |
| `TextAlign` | `'left' \| 'center' \| 'right'` |
| `Theme` | `{ name: string; label?: string \| null; description?: string \| null; color: ThemeColor; darkColor?: ThemeColor \| null; css?: JsonObject \| null; darkCss?: JsonObject \| null; }` |
| `ThemeColor` | `{ primary?: string \| null; primaryDark?: string \| null; primaryDisabled?: string \| null; primaryLight?: string \| null; success?: string \| null; successDark?: string \| null; successDisabled?: string \| null; successLight?: string \| null; warning?: string \| null; warningDark?: string \| null; warningDisabled?: string \| null; warningLight?: string \| null; error?: string \| null; errorDark?: string \| null; errorDisabled?: string \| null; errorLight?: string \| null; info?: string \| null; infoDark?: string \| null; infoDisabled?: string \| null; infoLight?: string \| null; whiteColor?: string \| null; blackColor?: string \| null; mainColor?: string \| null; contentColor?: string \| null; tipsColor?: string \| null; lightColor?: string \| null; borderColor?: string \| null; dividerColor?: string \| null; maskColor?: string \| null; shadowColor?: string \| null; bgColor?: string \| null; bgWhite?: string \| null; bgGrayLight?: string \| null; bgGrayDark?: string \| null; bgBlack?: string \| null; }` |
| `ThemeType` | `'primary' \| 'info' \| 'error' \| 'warning' \| 'success' \| 'default'` |
| `Themes` | `{ themes: Theme[]; defaultTheme?: string; defaultDarkMode?: DarkMode; isForce?: boolean; }` |
| `ToastPosition` | `'top' \| 'center' \| 'bottom'` |
| `TransitionPreset` | `\| 'fade' \| 'slide-up' \| 'slide-down' \| 'slide-left' \| 'slide-right' \| 'zoom-in' \| 'zoom-out'` |
| `UViewProXThemeOptions` | `ThemeColor \| Theme[] \| Themes` |
| `UploadAccept` | `'image' \| 'video' \| 'media' \| 'file' \| 'all'` |
| `UploadFileType` | `'image' \| 'video' \| 'file'` |
| `UploadMode` | `'grid' \| 'list' \| 'none'` |
| `UploadRejectReason` | `'size' \| 'type' \| 'count'` |
| `UploadSizeType` | `'original' \| 'compressed'` |
| `UploadSourceType` | `'album' \| 'camera'` |
| `UploadStatus` | `'ready' \| 'uploading' \| 'success' \| 'failed'` |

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
