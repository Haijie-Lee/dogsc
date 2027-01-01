# 工程文件格式与跨平台存放契约（`.dogscproject` / Windows）

> `[MODIFIED 2027-01-02]` ｜ 归口：`docs/architecture/`（域当前真相单页，原地更新）｜ 建立：2027-01-02
> 适用范围：DogSC 用户工程包（`.dogscproject`）的目录结构、`project.json` 编码与版本门控、媒体与指针文件引用、跨平台（macOS ↔ Windows）互通规则，以及 Windows 端用户数据目录映射。
> 姊妹篇（源码目录布局与 CI 入库红线）：[windows-source-layout.md](windows-source-layout.md)。

## 0. 阅读约定与术语分账

- 本文所有反引号内的仓库路径（如 `Sources/RecorderCore/`）均相对仓库根目录；Markdown 链接相对本文所在目录。
- 严格区分两类陈述：
  - **【Mac 已核实】**：在 commit `648c2d7`（v0.4.5，工程 schema v28）源码与 Mac 真机真实工程包中核实的行为，属于现有事实。
  - **【契约要求】**：Windows 实现及未来跨平台互改时必须遵守的规则；若与 Mac 现状存在刻意差异，会写明理由。
- 单一真源（SSOT）：`project.json` 字段的编码/解码行为以 [ProjectMediaModel.swift](../../Sources/RecorderCore/ProjectMediaModel.swift)、[ProjectModel.swift](../../Sources/RecorderCore/ProjectModel.swift) 与 [ProjectStore.swift](../../Sources/DogSCApp/Persistence/ProjectStore.swift) 为准。本文与代码冲突时以代码为准并原地修正本文（并在文首更新 `[MODIFIED 日期]`）。

## 1. 跨平台总体路线对工程格式的约束

- **路线定案**：「格式与协议统一、两端原生实现」。Windows 版不试图交叉编译 SwiftUI/AVFoundation 代码，而是原生实现录制、渲染与 UI，但直接读写同一套 `.dogscproject` 目录包格式，不发明 `.dogscwin` 之类分叉格式。
- 可行性基础：`Sources/RecorderCore/` 只依赖 Foundation（个别文件用 CryptoKit），不 import AVFoundation/AppKit/SwiftUI；工程文档模型集中在 `ProjectMediaModel.swift`、`ProjectModel.swift`、`ProjectTimeline.swift`、`ZoomAnimation.swift` 等纯数据文件中。
- 工程包是**普通文件夹（目录包）而非 zip 单文件**：支持边录边写大视频、局部原子替换、双快照备份。zip 只作为跨机器传输时的外层打包手段（见 §7.4），解压后必须还原为 `<名称>.dogscproject/` 目录。

## 2. 工程包目录结构契约

### 2.1 目录树与条目职责【Mac 已核实 + 契约标注】

```
<名称>.dogscproject/                       ← 普通文件夹，扩展名 .dogscproject（兼容旧名 .silkyproject）
├─ project.json                            ← 当前工程主文档（权威数据）
├─ project.previous.json                   ← 上一份已知良好的工程快照（原子备份，非损坏时不覆盖空文件）
├─ project-v<N>-before-migration.json      ← 仅当打开过 schema 版本低于当前版的工程时出现：迁移前原始字节备份
├─ .project-save-<UUID>.json.tmp           ← 保存过程中的隐藏临时文件（原子发布成功后不应残留）
├─ .project-previous-<UUID>.json.tmp       ← 备份轮换临时文件（发布后不应残留）
├─ .migration-backup-<UUID>.tmp            ← 迁移备份写入临时文件（发布后不应残留）
├─ media/                                  ← 录制素材自包含目录（屏幕/辅源/摄像头/麦克风文件）
│   ├─ screen-0001.mp4                     ← 录屏主文件命名示例（见 §5 编码格式）
│   └─ <UUID>/1.mp4                        ← 部分导入/辅助媒体存放子目录示例
├─ events/
│   └─ pointer.jsonl                       ← 鼠标轨迹与点击事件流（自动运镜数据源，每行一个 JSON 对象）
├─ assets/                                 ← 标题工程 HTML、标题音效 .m4a、贴纸图等（文件名带内容哈希后缀）
├─ recovery/                               ← 录制收尾/崩溃恢复数据（manifest.json、recording-performance.jsonl 等）
└─ AI/                                     ← AI/导入素材工作区（部分目录名含中文，跨平台按 UTF-8/UTF-16 正常处理）
    ├─ 素材/                               ← AI 导入或生成的 HTML 动效、音频等素材（含 .dogsc-library.json 目录清单）
    └─ 工作区/                             ← AI 工作过程生成的画布预览图（preview-canvas-*.png，可再生成派生物）
```

【Mac 已核实】实测录制工程包体积里，`AI/工作区/preview-canvas-*.png` 预览图可占到数 MB，属于可再生成的派生物，不是还原剪辑时间线所必需的权威数据。

【契约要求】
1. Windows 端创建新工程包时，至少保证 `project.json`、`media/`、`events/`、`recovery/` 语义与 Mac 一致；空目录在纯文件系统上可建，但不要求为其写占位文件进 `project.json`。
2. Windows 端如生成画布预览图供界面缩略或 AI 审查使用，优先写入外部缓存目录（见 §7.1），**不往 `AI/工作区/` 堆派生 PNG**；读取 Mac 工程时如遇到该目录直接忽略或只读使用。
3. 工程包传给他人或打包前，不应残留任何 `.*.tmp` 隐藏临时文件（它们是未完成的原子写入残留）。
4. `.dogscproject` 目录包内可以存在中文子目录名（如 `AI/素材`）。Windows 代码与脚本必须使用支持 Unicode 的文件 API，禁止假定路径为 ASCII 或本地 ANSI 代码页（GBK）。

### 2.2 路径引用分类（EDT-054 规则）【Mac 已核实】

权威说明见 [ProjectFiles.swift](../../Sources/DogSCApp/Persistence/ProjectFiles.swift) 与 [PostProductionModel.swift](../../Sources/RecorderCore/PostProductionModel.swift)：

- **包内文件存相对路径**（包根为基准）：如 `media/screen-0001.mp4`、`events/pointer.jsonl`、`assets/title-profile-<sha256>.html`；`project.json` 内 `media.screen.relativePath`、摄像头/麦克风/指针文件、`timeline.animationClips[].sourcePath`、`soundtrack.path` 均属此类。重命名或移动整个 `.dogscproject` 文件夹不断链。
- **包外素材原地引用存绝对路径、绝不拷贝**：用户从磁盘导入的外部素材存 `timeline.mediaAssets[].path` 为绝对路径（代码注释 EDT-054：`Referenced where it lives; never copied. Missing files are relinked by replacing path.`）。但当导入素材被收纳进工程包 `AI/素材/` 等目录时，`MediaAsset.path` 也可是包内相对路径（如 `AI/素材/音频/Glass.m4a`）。

### 2.3 路径分隔符与绝对路径判断（Windows 必须绕开的硬编码坑）

【Mac 已核实】以下位置使用 `path.hasPrefix("/")` 判断「是否绝对路径」：
- [ProjectFiles.swift](../../Sources/DogSCApp/Persistence/ProjectFiles.swift) 的 `ProjectFiles.resolve`；
- [ProjectStore.swift](../../Sources/DogSCApp/Persistence/ProjectStore.swift) 的 `resolve(relativePath:session:)` 与 `resolveMediaPath(_:session:)`。

【契约要求】
1. **JSON 内路径分隔符铁律**：写入 `project.json` 的一切包内相对路径必须使用正斜杠 `/`（POSIX 风格），**禁止写入反斜杠 `\`**（Mac 会把 `\` 当普通文件名字符而非分隔符）。仅在调用 Windows 文件 API 的最后边界把 `/` 转成 `\`。
2. **绝对路径判断必须平台感知**：Windows 端路径解析器必须识别以下三种绝对路径形态，不得照搬 `hasPrefix("/")`：
   - POSIX 根路径 `/...`（跨平台字段或外来数据兼容）；
   - Windows 盘符路径 `^[A-Za-z]:/` 或 `^[A-Za-z]:\\`（规范化内部存储时统一转成 `X:/...` 正斜杠形式）；
   - Windows UNC 路径 `\\server\share\...`（内部统一表示为 `//server/share/...`）。
   否则 `D:\素材\a.mp4` 会被误判为包内相对路径并拼接到 `<工程包>/D:\素材\a.mp4` 后面。
3. **包内相对路径安全护栏**（对齐 `ProjectStore.resolve`）：
   - 拒绝空路径、拒绝绝对路径、拒绝按 `/` 或 `\` 切分后含 `..` 分量的路径；
   - 拼接并规范化后必须确认候选文件路径仍位于工程包根目录前缀之下（防符号链接/reparse point 逃逸出包外）；
   - 解析结果必须是真实存在的可读文件才返回有效 URL。

## 3. `project.json` 编码、字段与版本契约

### 3.1 JSON 序列化格式【Mac 已核实】

`ProjectStore.stageProject`（[ProjectStore.swift](../../Sources/DogSCApp/Persistence/ProjectStore.swift)）的编码参数：
- `dateEncodingStrategy = .iso8601`：`createdAt`、`importedAt` 等日期字段为 UTC ISO8601 字符串（实测形如 `"2027-01-01T15:14:11Z"`）。
- `outputFormatting = [.prettyPrinted, .sortedKeys, .withoutEscapingSlashes]`：**键按字母升序排列、多行缩进美化、正斜杠 `/` 不转义为 `\/`**。
- 浮点数/整数与布尔保持 JSON 原生类型；枚举关联值采用 Swift Codable 默认嵌套包装形状（实测如 `"properties": {"dogscTitleName": {"string": {"_0": "..."}}}`）。Windows 反序列化器必须兼容这种 `{ "<caseName>": { "<payloadKey>": value } }` 结构，不能假定枚举是纯字符串。

### 3.2 顶层键：编码必写项与解码可选项【Mac 已核实】

`RecorderProject` 实现了自定义 `init(from:)` 与 `encode(to:)`（见 [ProjectMediaModel.swift](../../Sources/RecorderCore/ProjectMediaModel.swift)）：

| 类别 | 顶层键 | 编码规则与默认值 |
|---|---|---|
| 编码无条件写出（13 个） | `version`, `title`, `createdAt`, `capture`, `canvas`, `camera`, `audio`, `motion`, `openingSequence`, `cursorStyle`, `exportSettings`, `timeline`, `recordingMarkers` | `version` 写盘时强制写为当前版本（当前 `28`），不是内存中的旧版本号；`title` 解码缺省为 `"未命名录制"` |
| 编码条件写出（3 个） | `media`, `additionalSources`, `awaitingFirstImport` | `media` 为 nil 时不写；`additionalSources` 为空数组时不写；`awaitingFirstImport` 仅当 `true` 且 `media == nil` 时写 `true` |
| 解码必填（仅 2 个，无默认值兜底） | `exportSettings`, `timeline` | 解码使用非可选 `decode(...)`，缺任一键直接失败。手写最小 `project.json` 时这两项必须存在 |
| 解码特殊规则 | `version` / `additionalSources` / `recordingMarkers` / `awaitingFirstImport` | `version` 缺省按 `1` 解析（但 `< 23` 会被版本门拒绝）；`additionalSources` 的源 `id` 必须互不重复且不能等于保留主源 ID `00000000-0000-0000-0000-000000000001`（否则抛数据损坏错误）；`recordingMarkers` 只保留 `sourceTime` 有限且 `>= 0`、`number > 0` 且 `id` 去重的条目；`awaitingFirstImport` 仅在文件内为 `true` 且 `media == nil` 时解码为 `true` |

其他字段（`camera`、`audio`、`canvas` 等）解码端基本都用 `decodeIfPresent(...) ?? 默认值` 容错，因此**向前兼容新增可选字段是安全的**，但破坏性地重命名已有键或改变数值单位会破坏兼容。

### 3.3 版本区间与读取回退顺序【Mac 已核实】

定义于 `ProjectSchema`（[ProjectModel.swift](../../Sources/RecorderCore/ProjectModel.swift)）：
- `minimumSupportedVersion = 23`（v24 加画布比例、v27 加录制标记、v28 加独立录制源与源感知片段/标记）。
- `currentVersion = 28`。
- 合法解码区间：`[23, 28]`（未来版本如 `> 28` 抛 `unsupportedFutureVersion`）。

`ProjectStore.loadProject(at:readOnly:)` 读取流程契约：
1. 先读 `project.json` 原始字节与 `version` 头。若非只读且 `sourceVersion < 28`：先把**未改动的原始字节**写入 `project-v<sourceVersion>-before-migration.json`（已存在同名备份则不覆盖；先写 `.migration-backup-<UUID>.tmp` 再同卷原子改名发布），随后执行解码迁移（如 `< 28` 时迁移共享屏幕外观到各源）。
2. 若主文件因 `unsupportedFutureVersion`（版本超出支持范围）解码失败：**直接抛错拒绝加载，禁止回退读取 `project.previous.json`**。原因（代码注释原意）：新版写出的工程不是损坏；若回退到旧版备份再保存，会用旧 schema 覆盖抹掉新版未知字段。
3. 若主文件因其它原因（截断、语法损坏、非版本类字段损坏等）失败：尝试解码 `project.previous.json`，成功则返回备份并标记 `recoveredFromPreviousRevision = true`；两者都失败才抛错。

【契约要求】Windows 端必须完整复刻上述三条语义，特别是「未来版本错误绝不回退到旧快照再写回」和「迁移前先把原始字节备份成功再动内存/磁盘上的 `project.json`」。读到 `version` 高于自身支持的版本时，只能向用户提示升级客户端并退出只读/拒绝写盘，不得强行打开后自动保存。

### 3.4 原子保存与 `project.previous.json` 轮换契约【Mac 已核实】

保存前先经 `ProjectValidator.validate` 校验模型合法性（Windows 端在写盘前也必须做等价模型自检，至少覆盖时间区间非负/有限、ID 引用存在、路径合法）。
1. 把编码后的 JSON 写入包内隐藏临时文件 `.project-save-<UUID>.json.tmp`。
2. 若目标 `project.json` 已存在，先比较新临时文件与现有 `project.json` 字节/内容是否完全一致：**完全一致则直接删除临时文件并返回**（不改动 mtime，也不用重复快照覆盖掉上一份有差异的 `.previous` 备份）。
3. 需要发布时轮换备份：
   - 本 epoch 首次提交（`assumeExistingIsValid = false`）：只有当旧 `project.json` 能被 `decodeProjectData` 成功解码验证时，才把旧内容原子写入 `project.previous.json`；旧文件已损坏时不覆盖上一份好备份。
   - 本 epoch 内后续连续自动保存（`assumeExistingIsValid = true`）：复制当前已提交的 `project.json` 到临时文件并原子替换 `project.previous.json`。
4. 最后用新临时文件原子替换 `project.json`（Windows 端使用同卷原子替换/移动 API，如 `ReplaceFileW` 或 `File.Replace`/`MoveFileEx` 的 `MOVEFILE_REPLACE_EXISTING | MOVEFILE_WRITE_THROUGH`，禁止「先删 `project.json` 再复制新文件」的非原子两段操作）。

## 4. 媒体编码、跨平台兼容与降级契约

### 4.1 录制媒体编码【Mac 已核实】

`CaptureCodec`（见 [CaptureConfiguration.swift](../../Sources/RecorderCore/CaptureConfiguration.swift)）三档：
- `HEVC`（默认档）：封装在 `.mp4`（`usesMOVContainer == false`），Mac 真机实测产物 `media/screen-0001.mp4` 编码流为 `hevc, Main, yuv420p`。
- `H.264`（代码内标注为 `<=4K` 兼容路径）：`.mp4` 封装。
- `ProRes 422`（近无损大体积档）：`usesMOVContainer == true`，使用 `.mov` 容器。

### 4.2 跨平台媒体契约【契约要求】

1. **Windows 录制默认编码使用 `H.264`（`captureCodec = "H.264"`），容器 `.mp4`**。理由：Windows 大量机器未安装 HEVC 解码扩展，且 WebView2/Chromium 播放 HEVC 依赖系统解码器不保证可用；`CaptureCodec` 枚举本身已定义 `"H.264"`，写这个值 Mac 端原生认识。HEVC 仅作为用户显式选择的可选项。
2. **跨端读取异构编码素材必须依赖 FFmpeg 或等价多格式解码器**，不能只依赖 Windows 自带 Media Foundation 默认解码器：Mac 录的 HEVC `.mp4` 需要 HEVC 解码，Mac 的 ProRes `.mov` 需要 MOV 容器解析 + ProRes 解码。Windows 端解码器应在工程打开时对包内每个 `relativePath` 做可解码性探测并给出明确提示。
3. **外部图片/音频引用**：Mac 外部素材扩展名支持 `heic`、`tiff` 等 Apple 常见格式（见 [PostProductionModel.swift](../../Sources/RecorderCore/PostProductionModel.swift)），Windows 端解码器不保证支持 HEIC；遇到不支持编码的外部素材应标记素材离线/不支持解码，不得让工程加载崩溃。标题音效常用 `.m4a`（AAC），两端均应支持解码。

### 4.3 macOS 专属字段与资源的降级规则【契约要求】

Windows 读取 Mac 工程时，遇到以下平台专属值必须降级而非报错中断：
- **背景图/背景视频系统路径**：`BackgroundSource` 枚举有 `projectImage(relativePath)`、`projectVideo(relativePath)`（包内相对路径）与 `systemImage(absolutePath)`、`systemVideo(absolutePath)`（绝对路径）。Mac 系统壁纸指向 `~/Library/Application Support/com.apple.wallpaper/...` 等 macOS 专属路径（见 [ProjectModel.swift](../../Sources/RecorderCore/ProjectModel.swift) 与 `SystemWallpaperFiles.swift`）。Windows 检测不到该绝对路径或该字段属于系统壁纸语义时，回退到代码已有的 `BackgroundSource.safeFallback`（`pattern` 图案背景），并在界面标记「背景素材需替换」，**不得自动用默认值覆盖并立即写回保存**，以免抹掉用户在 Mac 上的原设置。
- **采集源标识字段**：`capture.displayID`（Mac CGDirectDisplayID）、`windowID`、`selectedApplicationBundleIdentifier`（如 `com.apple.Safari`）、`deviceID` 等仅在「按原源重新录制」时有意义。Windows 播放、剪辑、渲染、导出时一律忽略；Windows 自身发起新录制时写 Windows 可理解的标识（显示器序号/设备名等展示字段照填 `displayName`）。
- **光标资源标识**：`pointer.jsonl` 与 `cursorStyle` 中的 `cursorAssetID`（如 `"system.arrow"`）在 `RecorderCore` 有专门模型；若遇到 Windows 不认识的自定义光标 ID，回退到默认箭头光标绘制，但保留原字符串不主动擦除。

## 5. 指针事件流 `events/pointer.jsonl` 契约（自动运镜核心数据）

【Mac 已核实】模型定义见 `PointerEventRecord` 与 `PointerEventKind`（[ZoomAnimation.swift](../../Sources/RecorderCore/ZoomAnimation.swift)）。真实文件首行实测：
```json
{"cursorAssetID":"system.arrow","kind":"move","location":{"x":0.555322265625,"y":0.5771674262152777},"modifiers":[],"time":0.0}
```
- 文件格式：UTF-8 JSON Lines，每行一个完整 JSON 对象，`\n` 换行，通过 `media.pointerEvents.relativePath`（典型值 `"events/pointer.jsonl"`）关联。
- 字段契约：

| 字段 | 类型 | 必填性 | 说明与取值 |
|---|---|---|---|
| `time` | Double（秒） | 必填 | 相对录制时钟起点的时间偏移，单调递增 |
| `location` | `{"x": Double, "y": Double}` | 必填 | 相对被录制画面区域的归一化坐标（0~1），**不是屏幕物理像素坐标** |
| `kind` | String | 必填 | `"move"`、`"leftClick"`、`"rightClick"` 三选一 |
| `modifiers` | String 数组 | 必填（可空 `[]`） | 合法值：`"command"`, `"option"`, `"control"`, `"shift"`, `"capsLock"`, `"function"` |
| `cursorAssetID` | String | 可选 | 当时系统光标标识，如 `"system.arrow"`；缺省时 Mac 用所选手动光标 |
| `isDragging` | Bool | 可选 | 拖拽样本才需要，旧工程可省略 |
| `keyboardActivity` | String | 可选 | 仅限 `"typing"`, `"command"`, `"copy"`, `"cut"`, `"paste"`, `"undo"`, `"redo"`, `"selectAll"`, `"find"`, `"save"` |

【契约要求】
1. **坐标归一化基准**：Windows 用 WGC 采集某显示器或窗口时，`location.x/y` 必须相对于被采集矩形（考虑 DPI 缩放换算后的逻辑/物理一致性，与送给编码器的帧画面边界对齐），而不是整个虚拟桌面的坐标。多显示器负坐标原点（如副屏在主屏左侧时 `x` 像素为负）必须先减去采集区域左上角原点再除以宽高并夹取到 `[0, 1]`。
2. **Windows 修饰键映射约定**：`Ctrl` → `"control"`，`Shift` → `"shift"`，`Alt` → `"option"`，`Win` 键 → `"command"`；`CapsLock` → `"capsLock"`；`Fn` 无法由标准 Win32 钩子可靠获取，允许不写 `"function"`。
3. **隐私红线**：`keyboardActivity` 只允许记录上表 10 种粗粒度活动类别。代码注释明确禁止记录文本内容、按键码、单个未修饰按键、剪贴板内容或窗口名称。Windows 键盘钩子绝不可把用户输入的具体字符写进 `pointer.jsonl` 或任何日志。
4. **采集内部标记不落盘**：`outsideCaptureClick` 只是录制停止前的采集候选标记，在 Mac 最终对齐持久化前会被丢弃。Windows 端写 `pointer.jsonl` 时不得写入该字段或把框外点击混入最终事件流。

## 6. 断链重链接（relink）与打包收编契约

【Mac 已核实】`ProjectStore` 有 `relocatedRelativePath(for:session:allowedDirectories:)`（[ProjectStore.swift](../../Sources/DogSCApp/Persistence/ProjectStore.swift)）：当包内 `relativePath` 失效时，只在允许的包内目录（如 `media`）下寻找同名普通文件，**当且仅当匹配到唯一一个文件时才接受自动修复**，有多个同名候选时保持未决交由用户显式处理（防静默接错素材）。外部绝对路径素材失效则靠 relink 替换 `path`。

【契约要求（Windows 端）】
1. **断链判定**：工程打开时对所有引用路径执行存在性与可读性检查，生成离线素材清单，区分「包内相对路径缺失」与「外部绝对路径不可达（跨机器常见）」。
2. **自动重链接（只读扫描，不改原目录）**：优先在包内允许目录做「同名且唯一」匹配；对外部绝对路径失效，可基于 `MediaAsset.name`（文件名）+ 文件大小/扩展名在用户指定的候选根目录（如素材库目录、用户手动选中的目录）做搜索。候选多于一个时绝不自动绑定，展示候选路径由用户确认。
3. **手动批量 relink**：用户为一个缺失素材指定新文件后，若其它缺失素材与新文件位于同一目录且原路径目录结构相对一致，应提供「一键重定位同目录其余缺失素材」选项，确认后才批量更新 `path`。
4. **打包收编（Collect / Make Portable）**：提供显式命令把 `MediaAsset` 中指向包外绝对路径的素材复制进工程包（建议放 `media/imported/` 或既有兼容的 `AI/素材/` 等包内目录，若新增子目录位置须先验证 Mac 端读取兼容——**最稳妥是复制后通过 `additionalSources` / 既有支持包内相对路径的字段或 Mac 自身素材导入机制收纳；若直接改 `MediaAsset.path`，先确认 Mac 端 `resolveMediaPath` 支持该相对路径**，实测 Mac `resolveMediaPath` 对非 `/` 开头路径走 `resolve(relativePath:)`，因此复制到包内并把 `path` 写成 `/` 分隔的包内相对路径对 Mac 兼容）。复制冲突时追加 `-1`、`-2` 序号不覆盖已有文件；收编成功并保存后工程自包含，可整包拷走。

## 7. Windows 用户数据目录存放契约

### 7.1 目录映射表（Known Folder 与 `%LOCALAPPDATA%`/`%APPDATA%` 分工）

【契约要求】一律通过 Windows Known Folder API（`SHGetKnownFolderPath`）解析系统目录，**禁止字符串硬编码 `C:\Users\<name>`**，也禁止硬编码中文「视频」字面量（中文系统资源管理器显示「视频」，磁盘真实目录常为 `Videos`，且 OneDrive 可重定向）。

| 数据类别 | macOS 位置（已核实） | Windows 契约位置 | 说明 |
|---|---|---|---|
| 默认已保存工程 | `<Movies>/DogSC/项目/`（`ProjectStore.savedProjectsFolder`，偏好键 `cn.laogou.dogsc.projects-folder` 可自定义） | `<FOLDERID_Videos>\DogSC\项目\`（或用户首次启动选定的工作根目录下 `项目\`） | 用户可在设置中改路径；解析结果若指向 OneDrive 同步目录，首次录制前给出大文件同步提示 |
| 录制中 / 未保存工作工程 | `~/Library/Application Support/DogSC/未保存项目/`（`ProjectStore.workingProjectsFolder`） | `%LOCALAPPDATA%\DogSC\WorkingProjects\`（或所选工作盘的本地暂存区） | **禁止放 `%APPDATA%`（Roaming）**：大视频会随漫游用户配置同步；优先放本地盘避免网络重定向写盘抖动 |
| 导出成片目录 | `<Movies>/DogSC/导出/` | `<FOLDERID_Videos>\DogSC\导出\`（可配置） | 默认导出文件名不含非法字符 |
| 共享素材库 | `<Movies>/DogSC/共享素材/`（`AssetLibrary.sharedMediaFolder`） | `<工作根>\共享素材\` | 与工程目录同级管理，方便整盘搬迁 |
| 动效风格模板包 | `<Movies>/DogSC/模板/`（`MotionTemplateLibrary.folder`） | `<工作根>\模板\` | 同上 |
| 我的标题模板（用户模板库） | `~/Library/Application Support/<bundleId>/Titles/`（`TitleTemplateLibrary`） | `%APPDATA%\DogSC\Titles\` | 小体积配置类文件，可漫游；`.dogsctitle` 导入导出格式与 Mac 一致 |
| 波形/音频解码/预渲染缓存 | `~/Library/Caches/`（刻意不进工程包，见 `EditorTimelineWaveformCache.swift`、`AudioSourceDiskCache.swift`） | `%LOCALAPPDATA%\DogSC\Cache\` | 可任意清理而不损坏工程权威数据；缓存文件名带源内容/参数指纹 |
| 应用偏好设置、最近工程列表 | `UserDefaults`（如 `cn.laogou.dogsc.projects-folder`、最近工程键） | `%APPDATA%\DogSC\settings.json` | 存 JSON 文本，不写 Windows 注册表，方便备份迁移；最近工程列表存规范化路径字符串 |
| MCP / 本地桥接端点信息 | `~/Library/Application Support/DogSC/agent-bridge.json` 与 `agent-bridge-<pid>.json`（`AgentBridgeEndpoint`） | `%LOCALAPPDATA%\DogSC\agent-bridge.json`（多实例时 `agent-bridge-<pid>.json`） | 文件 ACL 仅允许当前 Windows 用户读写（禁给其他用户共享读 Bearer Token）；token 永不写日志或文档 |
| 崩溃转储与诊断日志 | 系统诊断目录 / 本地日志 | `%LOCALAPPDATA%\DogSC\Logs\` | 扩展名避免 `.log` 被误提交（运行期不在仓库内无碍；仓库内禁跟踪 `.log`，见源码契约） |

### 7.2 首次启动工作盘引导【契约要求】

- 首次录制或新建工程前，若默认位置在系统盘 `C:` 且可用空间低于安全阈值（建议低于 20 GiB 或预计录制所需空间的 3 倍），主动提示用户选择非系统盘工作根目录（如 `D:\DogSC`）。
- 用户选定自定义工作根目录 `R` 后，`项目\`、`导出\`、`共享素材\`、`模板\` 与录制暂存区尽量收拢在 `R` 之下；缓存与小型配置仍留在 `%LOCALAPPDATA%\DogSC\` 与 `%APPDATA%\DogSC\`。
- 用户修改默认工程目录后持久化到 `settings.json`（对应 Mac 的自定义文件夹偏好能力），不得只存内存导致重启回退。

### 7.3 Windows 文件名与路径长度清洗契约

【Mac 已核实】现有清洗函数 `sanitizedPackageBaseName`（[ProjectStore+Catalog.swift](../../Sources/DogSCApp/Persistence/ProjectStore+Catalog.swift)）把 `/: \ ? % * | " < >` 替换为 `-`，并去除首尾空白；自动保存目的地清洗 `/` 和 `:`（见 [ProjectStore.swift](../../Sources/DogSCApp/Persistence/ProjectStore.swift)），同名冲突追加 `-2`、`-3` 等序号，永不覆盖同名已有工程。默认工程名形如 `屏幕 · 2027-01-01 23-25-06.dogscproject`（时间分隔符已是 `-`）。

【契约要求（Windows 补齐项）】在保留 Mac 清洗字符集的基础上，Windows 必须额外执行：
1. **去除末尾点与空格**：反复剥离结果末尾的 `.` 与空格（如 `我的工程.` → `我的工程`）。
2. **拒绝/改写 Windows 保留设备名**（不区分大小写，含带扩展名形式如 `CON.dogscproject`）：`CON`、`PRN`、`AUX`、`NUL`、`COM1`–`COM9`、`LPT1`–`LPT9`。命中时在名称前加前缀 `_`（如 `_CON`）。
3. **禁止以点开头作为隐藏名歧义**：沿用 Mac `ProjectCreation` 中 `!name.hasPrefix(".")` 的规则。
4. **长度限制与长路径**：
   - 单个文件夹基名（含 `.dogscproject` 后缀）建议限制在 ≤100 个 UTF-16 码元内，超长截断但保留可读后缀；
   - 应用 manifest 声明 `longPathAware`（或使用原生支持长路径的现代运行时文件 API），避免 `工程根\项目\<长名>.dogscproject\assets\title-profile-<64位哈希>.html` 叠加后突破传统 260 字符 `MAX_PATH` 限制；
   - Windows 保留尾随点/空格与大小写不敏感特性意味着 `Foo.dogscproject` 与 `foo.dogscproject` 视为同一目录，查重时必须用不区分大小写比较（NTFS 默认）。

### 7.4 工程互传打包格式【契约要求】

- 本机日常保存、自动保存、编辑器打开的对象永远是 `<名称>.dogscproject/` 目录。
- 跨机器/跨平台互传如需单文件传输，使用 ZIP 压缩，建议扩展名 `<名称>.dogscproject.zip`。**ZIP 内第一层必须有且只有一个根目录 `<名称>.dogscproject/`**，所有文件路径分隔符用 `/`，UTF-8 文件名编码标志位开启；解压后直接得到标准目录包。
- 不要把 zip 内容直接平铺在压缩包根目录（否则解压后散成一堆文件夹，Mac 与 Windows 都无法按工程包识别）。

---

附：相关源码索引（文件级引用）
- 工程模型与 schema 版本：`Sources/RecorderCore/ProjectModel.swift`、`Sources/RecorderCore/ProjectMediaModel.swift`、`Sources/RecorderCore/RecordingSource.swift`、`Sources/RecorderCore/CaptureConfiguration.swift`
- 指针与自动运镜模型：`Sources/RecorderCore/ZoomAnimation.swift`、`Sources/RecorderCore/PointerTrack.swift`
- 持久化与路径解析：`Sources/DogSCApp/Persistence/ProjectStore.swift`、`Sources/DogSCApp/Persistence/ProjectStore+Catalog.swift`、`Sources/DogSCApp/Persistence/ProjectFiles.swift`、`Sources/DogSCApp/Persistence/ProjectOpening.swift`
- 工程创建与命名：`Sources/DogSCApp/ProjectLibrary/ProjectCreation.swift`
- 桥接端点与模板库路径：`Sources/DogSCAgentProtocol/AgentBridgeEndpoint.swift`、`Sources/DogSCApp/Editor/Titles/TitleTemplateLibrary.swift`、`Sources/DogSCApp/Persistence/AssetLibrary.swift`
