<!-- 生成物，勿手改：由 scripts/gen-api-cards.mjs 渲染，改动会在下次再生成时丢失 -->

# ux-upload API

> 来源：`components/ux-upload`（uview-pro-x v2.1.12）
> API 指纹：`sha256:68c5b3f2a3cd8cbd9f0db71f8f859e8b6cc27514da478a13f216931ed17a087f`
> 再生成（组件库源码可读时）：`node scripts/gen-api-cards.mjs --lib <uview-pro-x 路径> --only upload`

支持图片/视频/媒体/文件选择、网格与列表两种展示、自动或手动上传、进度回显、失败重试、删除与预览；组件内不做任何提示，失败与限制均以事件回传。

## 属性

| 属性 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `custom-style` / `customStyle` | 自定义根节点样式 | `string \| JsonObject` | - |
| `custom-class` / `customClass` | 自定义根节点样式类 | `string` | `''` |
| `accept` | 选择入口：image-图片 / video-视频 / media-图片或视频 / file-文件 / all-任意文件 | `UploadAccept`（`image`｜`video`｜`media`｜`file`｜`all`） | `'image'` |
| `multiple` | 是否多选 | `boolean` | `true` |
| `max-count` / `maxCount` | 最大数量 | `number` | `9` |
| `max-size` / `maxSize` | 单文件上限，单位 byte，0 表示不限 | `number` | `0` |
| `limit-type` / `limitType` | 允许的文件后缀（大小写不敏感、可带点），为空表示不限 | `string[]` | - |
| `source-type` / `sourceType` | 图片来源：album-相册 / camera-相机 | `UploadSourceType[]` | - |
| `size-type` / `sizeType` | 图片压缩策略：original-原图 / compressed-压缩图 | `UploadSizeType[]` | - |
| `camera` | 摄像头：back-后置 / front-前置 | `back`｜`front` | `'back'` |
| `max-duration` / `maxDuration` | 视频最长秒数 | `number` | `60` |
| `mode` | 展示模式：grid-缩略图网格 / list-列表 / none-不渲染任何节点，由页面自绘 | `UploadMode`（`grid`｜`list`｜`none`） | `'grid'` |
| `width` | 展示宽度，单位 px | `string \| number` | `80` |
| `height` | 展示高度，单位 px | `string \| number` | `80` |
| `image-mode` / `imageMode` | 缩略图裁剪方式 | `ImgMode`（`aspectFit`｜`aspectFill`｜`widthFix`｜`top`｜`bottom`｜`center`｜`scaleToFill`） | `'aspectFill'` |
| `image-shape` / `imageShape` | 缩略图与添加按钮形状 | `ImageShape`（`square`｜`circle`） | `'square'` |
| `show-file-name` / `showFileName` | 列表模式是否显示文件名 | `boolean` | `true` |
| `show-file-size` / `showFileSize` | 列表模式是否显示文件大小 | `boolean` | `false` |
| `upload-text` / `uploadText` | 添加按钮文字，为空时按 accept 取语言包 | `string` | `''` |
| `show-add` / `showAdd` | 是否渲染内置添加区域，置 false 后由 add 插槽或外部按钮调用 choose() 自绘入口 | `boolean` | `true` |
| `action` | 上传地址，为空则只选择不自动上传 | `string` | `''` |
| `name` | 上传文件字段名 | `string` | `'file'` |
| `header` | 上传请求头 | `JsonObject` | - |
| `form-data` / `formData` | 上传附加表单 | `JsonObject` | - |
| `auto-upload` / `autoUpload` | 选择后是否自动上传 | `boolean` | `true` |
| `deletable` | 是否可删除 | `boolean` | `true` |
| `show-progress` / `showProgress` | 是否回显上传进度 | `boolean` | `true` |
| `disabled` | 是否禁用选择与删除 | `boolean` | `false` |
| `preview` | 点击是否预览 | `boolean` | `true` |
| `before-upload` / `beforeUpload` | 上传前钩子，返回 false 跳过该文件 | `(file: UploadFile, index: number) => boolean \| Promise<boolean>` | - |
| `before-remove` / `beforeRemove` | 删除前钩子，返回 false 取消删除 | `(file: UploadFile, index: number) => boolean \| Promise<boolean>` | - |

## 类型定义

> 本卡引用的自定义类型展开定义（源自组件 types.ts / 全局 types/global.ts），对象字面量可直接赋值。

| 类型 | 定义 |
| --- | --- |
| `ImageShape` | `'square' \| 'circle'` |
| `ImgMode` | `'aspectFit' \| 'aspectFill' \| 'widthFix' \| 'top' \| 'bottom' \| 'center' \| 'scaleToFill'` |
| `JsonObject` | `Record<string, any>`（普通对象，任意键值、可嵌套；全库统一对象类型，含内联样式） |
| `UploadAccept` | `'image' \| 'video' \| 'media' \| 'file' \| 'all'` |
| `UploadFile` | `{ url: string; name: string; size: number; type: UploadFileType; status: UploadStatus; percent: number; thumb?: string; response?: string; error?: string; }` |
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

## 事件

| 事件 | 回调参数 | 说明 |
| --- | --- | --- |
| `@change` | `files: UploadFile[]` | 增删/清空/上传状态落定后触发 |
| `@progress` | `file: UploadFile, percent: number` | 上传进度更新时触发 |
| `@success` | `file: UploadFile, index: number` | 单文件上传成功时触发 |
| `@fail` | `file: UploadFile, index: number` | 单文件上传失败时触发，file.error 为错误信息 |
| `@remove` | `file: UploadFile, index: number` | 删除完成时触发 |
| `@preview` | `file: UploadFile, index: number` | 点击预览时触发（内部预览前） |
| `@reject` | `files: UploadFile[], reason: UploadRejectReason` | 选择结果被过滤时触发，reason 为 size/type/count |
| `@chooseFail` | `message: string` | 选择器调用失败时触发（用户取消不触发） |

## 插槽

| 插槽名 | 说明 |
| --- | --- |
| `add` | 替换内置添加按钮的内容，点击仍走内部 choose() |
| `file` | 自定义每个文件项的渲染，作用域参数 item（UploadFile）与 index；启用后内置缩略图、进度、删除与重试都不再渲染，尺寸与内部布局由插槽内容决定，交互需自行调用实例方法 upload(index)/remove(index)；仅在 grid / list 下参与渲染，mode=none 时项间容器归页面，插槽不再生效 |

## 外部样式类

| 名称 | 说明 |
| --- | --- |
| `custom-class` | 自定义根节点样式类 |

## 命令式方法（通过组件 ref 调用）

| 方法 | 说明 |
| --- | --- |
| `choose` | - |
| `upload` | - |
| `uploadBatch` | - |
| `clear` | - |
| `remove` | - |
| `addFiles` | - |
