<!-- 生成物，勿手改：由 scripts/gen-api-cards.mjs 渲染，改动会在下次再生成时丢失 -->

# ux-datetime-picker API

> 来源：`components/ux-datetime-picker`（uview-pro-x v2.1.17）
> API 指纹：`sha256:6ec80a01ea3251c13b8f15dcca38fe3d2965db523abe742dcda5eec5a5348832`
> 再生成（组件库源码可读时）：`node scripts/gen-api-cards.mjs --lib <uview-pro-x 路径> --only datetime-picker`

由 ux-popup 从底部弹出的日期时间选择器，内部使用原生 picker-view，支持 date-年月日 / time-时分 / datetime-年月日时分三种模式；通过 v-model 绑定当前值与 v-model:show 控制显隐，startTime / endTime 限定可选范围，format 含 ss 时显示秒列；提供 header / prefix / indicator / suffix / footer 五个插槽自定义外观。

## 属性

| 属性 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `custom-style` / `customStyle` | 自定义根节点样式 | `string \| JsonObject` | - |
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
| `DateTimePickerMode` | `'date' \| 'time' \| 'datetime'` |
| `DateTimePickerResult` | `{ value: string; timestamp: number; year: number; month: number; day: number; hour: number; minute: number; second: number; }; export const ThemeType: ThemeType = 'primary'; export const SizeType: SizeType = 'default'; export const ImgMode: ImgMode = 'aspectFit'; export const Direction: Direction = 'horizontal'; export const DropdownDirection: DropdownDirection = 'down'; export const Sex: Sex = 'man'; export const Shape: Shape = 'square'; export const ButtonShape: ButtonShape = 'square'; export const ImageShape: ImageShape = 'square'; export const BackTopShape: BackTopShape = 'square'; export const Effect: Effect = 'linear'; export const TextAlign: TextAlign = 'left'; export const JustifyType: JustifyType = 'start'; export const AlignType: AlignType = 'top'; export const ScrollDirection: ScrollDirection = 'row'; export const PlayState: PlayState = 'play'; export const BadgeSize: BadgeSize = 'default'; export const ButtonType: ButtonType = 'primary'; export const ButtonSize: ButtonSize = 'default'; export const ButtonFormType: ButtonFormType = ''; export const ButtonScope: ButtonScope = 'phoneNumber'; export const ButtonOpenType: ButtonOpenType = 'feedback'; export const CalendarMode: CalendarMode = 'date'; export const CellItemArrowDirection: CellItemArrowDirection = 'right'; export const FormLabelPosition: FormLabelPosition = 'left'; export const FormRules: FormRules = new Map<string, FormRule[]>(); export const InputType: InputType = 'text'; export const InputAlign: InputAlign = 'left'; export const InputConfirmType: InputConfirmType = 'send'; export const InputLabelPosition: InputLabelPosition = 'left'; export const BorderType: BorderType = 'surround'; export const InputShape: InputShape = 'square'; export const FormErrorType: FormErrorType = 'message'; export const IconLabelPosition: IconLabelPosition = 'left'; export const LineDirection: LineDirection = 'row'; export const LineBorderStyle: LineBorderStyle = 'solid'; export const LoadmoreStatus: LoadmoreStatus = 'loadmore'; export const LoadmoreIconType: LoadmoreIconType = 'circle'; export const MessageInputMode: MessageInputMode = 'box'; export const NumberKeyboardMode: NumberKeyboardMode = 'number'; export const PickerMode: PickerMode = 'region'; export const PopupMode: PopupMode = 'left'; export const PopupCloseIconPos: PopupCloseIconPos = 'top-left'; export const BeforeChangeInterceptor: BeforeChangeInterceptor = (): boolean => true; export const RowJustify: RowJustify = 'start'; export const RowAlign: RowAlign = 'top'; export const SearchShape: SearchShape = 'square'; export const SelectMode: SelectMode = 'single-column'; export const StepMode: StepMode = 'dot'; export const StepDirection: StepDirection = 'row'; export const SubsectionMode: SubsectionMode = 'button'; export const SwiperMode: SwiperMode = 'round'; export const SwiperIndicatorPosition: SwiperIndicatorPosition = 'topLeft'; export const TabsSwiperAutoCenterMode: TabsSwiperAutoCenterMode = 'window'; export const TagMode: TagMode = 'light'; export const TagShape: TagShape = 'square'; export const TagSize: TagSize = 'default'; export const EmptyMode: EmptyMode = 'cart'; export const ToastPosition: ToastPosition = 'top'; export const UploadSizeType: UploadSizeType = 'original'; export const UploadSourceType: UploadSourceType = 'album'; export const UploadAccept: UploadAccept = 'image'; export const UploadMode: UploadMode = 'grid'; export const UploadFileType: UploadFileType = 'image'; export const UploadStatus: UploadStatus = 'ready'; export const UploadRejectReason: UploadRejectReason = 'size'; export const FabPosition: FabPosition = 'left-top'; export const FabDirection: FabDirection = 'top'; export const TransitionPreset: TransitionPreset = 'fade'; export const JsonObject: JsonObject = {}; export const ColorType: ColorType = 'primary'; export const DarkMode: DarkMode = 'auto'; export const UViewProXThemeOptions: Array<Theme> = new Array<Theme>(); export const PaginationDirection: PaginationDirection = 'prev'; export const DateTimePickerMode: DateTimePickerMode = 'datetime'; export const DateTimePickerValue: DateTimePickerValue = ''` |
| `DateTimePickerValue` | `string \| number` |
| `Direction` | `'horizontal' \| 'vertical'` |
| `DropdownDirection` | `'down' \| 'up'` |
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
| `InputShape` | `'square' \| 'round'` |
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
