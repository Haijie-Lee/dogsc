# 工程文件格式与跨平台存放契约（`.dogscproject` / Windows）

> `[MODIFIED 2027-01-02]` ｜ 归口：`docs/architecture/`（域当前真相单页，原地更新）｜ 建立：2027-01-02
> 适用范围：DogSC 用户工程包（`.dogscproject`）的目录结构、`project.json` 编码与版本门控、媒体与指针文件引用、跨平台（macOS ↔ Windows）互通规则，以及 Windows 端用户数据目录映射。
> 姊妹篇：源码目录布局与 CI 入库红线 [windows-source-layout.md](windows-source-layout.md)；Windows 技术选型定案 [windows-tech-stack.md](windows-tech-stack.md)。

## 0. 阅读约定与术语分账

- 本文所有反引号内的仓库路径（如 `Sources/RecorderCore/`）均相对仓库根目录；Markdown 链接相对本文所在目录。
- 严格区分两类陈述：
  - **【Mac 已核实】**：在 commit `648c2d7`（v0.4.5，工程 schema v28）源码与 Mac 真机真实工程包中核实的行为，属于现有事实。
  - **【契约要求】**：Windows 实现及未来跨平台互改时必须遵守的规则；若与 Mac 现状存在刻意差异，会写明理由。
- 单一真源（SSOT）：`project.json` 字段的编码/解码行为以 [ProjectMediaModel.swift](../../Sources/RecorderCore/ProjectMediaModel.swift)、[ProjectModel.swift](../../Sources/RecorderCore/ProjectModel.swift) 与 [ProjectStore.swift](../../Sources/DogSCApp/Persistence/ProjectStore.swift) 为准。本文与代码冲突时以代码为准并原地修正本文（并在文首更新 `[MODIFIED 日期]`）。

## 1. 跨平台总体路线对工程格式的约束

- **路线定案**：「格式与协议统一、两端原生实现」。Windows 版不试图交叉编译 SwiftUI/AVFoundation 代码，而是原生实现录制、渲染与 UI，但直接读写同一套 `.dogscproject` 目录包格式，不发明 `.dogscwin` 之类分叉格式。Windows 端具体技术栈已定案（C#/.NET 8 + WinUI 3 上层、C++ D3D11 原生渲染核心），详见 [windows-tech-stack.md](windows-tech-stack.md)。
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
4. **统一路径分类（Path Flavor）模型**：解析器与 relink 模块内部必须把每个字符串显式归类为以下四种之一（禁止只用一个布尔 `isAbsolute` 抹平语义）：
   - `PackageRelative`：包内相对路径（不以 `/`、盘符或 UNC 开头，如 `media/screen-0001.mp4`）；
   - `WindowsDriveAbsolute`：盘符绝对路径（`^[A-Za-z]:/`，规范化后盘符大写、分隔符统一 `/`）；
   - `WindowsUNC`：网络共享路径（原始 `\\server\share\...` 或规范化表示 `//server/share/...`；内部表示必须保留 UNC 类型标签，不得与 POSIX 绝对路径混同）；
   - `PosixAbsolute`：POSIX 根路径（`/...`，非 UNC）。
   只有**本机平台原生且类型匹配的绝对路径**允许直接执行文件 I/O；遇到外来平台绝对路径（如 Windows 读 `PosixAbsolute`、Mac 读 `WindowsDriveAbsolute`）一律保留原字符串并标记离线进入 relink，**严禁猜测性映射**（例如禁止把 Mac `/Users/xxx/a.mp4` 映射成 Windows `C:/Users/xxx/a.mp4`，防误中同名无关文件）。
5. **逆向互通边界（Mac 读 Windows 写入路径的真实后果）【Mac 已核实】**：上述 Mac 源码用 `hasPrefix("/")` 判断绝对路径，因此在**「不修改上游 Mac 解析器」的既定边界下**：
   - 若 Windows 把外部素材写成 `D:/素材/a.mp4` 存进 `MediaAsset.path`，原版 Mac 打开时会把它当包内相对路径拼成 `<包根>/D:/素材/a.mp4` 查找而失败，使该外部素材显示离线（需用户在 Mac 上手动 relink）；
   - 若 Windows 把 UNC 路径以 `//server/share/...` 写进 JSON，Mac 会把它当 POSIX 绝对路径去查 `/server/share/...`，同样无法访问；
   - 因此「Windows 解析器认识盘符/UNC」只保证 Windows 本地自洽，**绝不等于原版 Mac 能直接解析 Windows 的外部绝对路径**。工程互通能力按 §6 的「自包含互通铁律」执行，不得笼统宣称带外部路径的工程包天然双向无缝互通。
6. **包内每个路径分量的可移植性（不限于包基名）**：
   - Mac 部分写入路径（如 `AssetLibrary.sanitized`）只替换 `/` 和 `:`，包内子文件夹与文件名仍可能包含 Windows 非法字符、保留名、尾随点/空格，或存在大小写敏感文件系统上才允许共存的 `A.png` 与 `a.png`；
   - Windows 端**创建或收编写入包内**时，对每个路径分量（子文件夹名、文件名）强制执行 §7.3 清洗规则（非法字符 `:/\?%*|"<> ` 全部替换为 `-`，去尾随点/空格，保留名加 `_`，单分量含扩展名限制 ≤80 个 UTF-16 码元）；
   - **大小写不敏感冲突**：同一目标目录出现大小写不同但折叠后同名的文件（或清洗后重名），给后来者插入 `-2`、`-3` 序号（放在扩展名之前），并**同步原子更新 `project.json` 中所有引用旧包内相对路径的字段**（`MediaAsset.path`、`ProjectMediaReference.relativePath`、`animationClips[].sourcePath`、`soundtrack.path` 等），确保包内自洽——**但若重命名对象属于 HTML 内部相对依赖文件/目录，必须遵循下面第 7 条，严禁只改 `project.json` 留下断链 HTML**；
   - **不静默篡改用户原包**：直接打开既有 Mac `.dogscproject` 时，若文件系统实际存在对应文件则按原名读取，不在磁盘上悄悄改名原文件；规范化改名只发生在「打包收编生成的新副本 / 另存为新工程包」内。
7. **HTML 动效依赖目录的收编与改名边界（对齐 Mac 原生策略）【Mac 已核实 + 契约要求】**：
   - Mac 原生机制（`AssetLibrary.swift` 注释实证）：HTML 动效相对自身所在目录解析邻文件，收集时把**包含 HTML 页面与其全部本地相对依赖的最小公共目录子树**按相对布局镜像复制，使每个相对 URL 依然解析成功，且**「the page itself is never rewritten」（永不改写 HTML 页面内容本身）**；
   - 【契约要求】Windows 收编/导入 HTML 动效时，按 Mac `AssetLibrary.htmlDependencies` 同名对齐规则收集依赖并做**最小公共目录子树相对镜像**：
     - **递归依赖收集（同名对齐 `htmlDependencies(of:)`）**：以入口文件为起点，用 `visited`（记录路径含入口自身防循环回到入口）与 `found`（已收集集合去重）做递归遍历；**进入递归文本解析的扩展名限定为 6 个（不区分大小写）**：`html`、`htm`、`dmhtml`（DogSC 动效扩展名，不可漏）、`css`、`js`、`mjs`——其它类型依赖文件（如 `.png`、`.mp4` 等媒体文件）**本体仍收集保留，但不再作为文本往下解析引用**；递归总数上限 **`found.count < 200`**（与 Mac 对齐防依赖爆炸）；文件须以 UTF-8 读取文本。**【对 Mac 缝隙的显式修正】Mac `AssetLibrary.swift:489` 的 `guard found.count < 200` 在达到 200 时会静默停止收集并返回已收集子集（导致产出一个缺依赖的断链 HTML 包）——Windows 不得照抄静默截断：当遍历因 `found` 计数达到 200 上限仍有未展开依赖时，必须报明确的 repackage 错误（列出入口 HTML 与当前依赖计数）并整包拒绝清理临时产物，绝不产出缺依赖工程**；
     - **候选引用提取与过滤**：对齐 Mac 正则形状提取候选字符串（双/单引号包裹的非换行字符串，或 CSS `url(...)` 内容），跳过 `#` 开头锚点；用相对于当前文件所在目录的 URI 解析得到绝对 URL，**仅当解析结果为本地文件 URL（`file:` scheme）时接受**（由此天然排除 `http:`、`https:`、`data:` 等非本地 scheme，而非维护易漏的 scheme 黑名单），规范化路径后必须是真实存在的普通文件且不在 `visited`/`found` 中，才加入 `found` 与结果集合并递归展开。因此 `index.html → main.js → import "./util.js"` 这类嵌套 JS/MJS import 链会被完整收集。
     - **镜像复制**：把「**入口 HTML 文件本身 + 全部已收集依赖文件**」放在一起计算**最小公共父目录**（各文件所在目录路径组件的最长公共前缀），将该目录子树内这些文件**保持相对路径布局原样复制**到工程包目标位置（确保入口 HTML 一定落在镜像子树内），`sourcePath` 写入口 `.html` 的新包内相对路径；全程**不改写 HTML/JS/CSS 文件内容字节**。
   - **允许安全改名的边界**：只有**顶层入口 `.html` 文件名本身**需要清洗或避让重名时，才可直接修改顶层文件名（只要同级依赖相对路径不变，HTML 内部 `./` 相对引用不受影响），并同步把 `project.json` 的 `sourcePath` 写为新相对路径；
   - **HTML 内部相对依赖的文件名或目录名若非法/冲突**（例如 HTML 内引用了 `./a?.png`，含 `?` 在 NTFS 上根本无法创建，或 `CON.png`、依赖目录重名冲突）：在「不改写 HTML 原文」前提下自动改依赖名就会弄断引用，因此**第一里程碑固定执行「拒绝自动改名，报可操作的 repackage 错误」**——明确列出具体哪个 HTML 文件、哪一行引用了哪个含非法名/冲突的依赖，提示用户在源目录重命名依赖并同步更新 HTML 后重新导入，或先把 HTML 资源整理打包。在实现完整的 HTML/CSS/JS 依赖图重写器（覆盖嵌套目录、URL 百分号编码如 `%20`、相对 `../` 解析、大小写重定向）并配齐端到端渲染 golden 之前，**严禁自动重命名 HTML 内部依赖文件却只更新 `project.json`**。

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

**`decodeProjectData` 解码与修复的精确顺序**【Mac 已核实，定义于 [ProjectStore.swift](../../Sources/DogSCApp/Persistence/ProjectStore.swift)】：
主文件与 `project.previous.json` 走同一解码修复函数，顺序固定如下（Windows 不得跳过第 2、3 步导致可恢复的 v23~28 工程被判损坏拒开）：
1. `JSONDecoder`（`iso8601` 日期策略）解码 `RecorderProject`（`init(from:)` 内部已执行版本区间检查、`additionalSources` ID 唯一性与保留主源 ID 拒绝、markers 合法性过滤与 `<28` 屏幕外观迁移）；
2. **EDT-072 退役资源清理**：从 `timeline.animationClips` 移除 `sourcePath` 扩展名（不区分大小写）为 `riv` 或 `dmotion` 的项，并从 `timeline.mediaAssets` 移除 `path` 扩展名为 `riv` 或 `dmotion` 的项（这类退役格式会画出空盒，磁盘文件在下次保存时才更新）；
3. **悬空录制源修复**：在模型校验**之前**调用等价于 `RecordingSourceEditing.droppingMissingSources(from:)` 的修复，剔除引用已缺失录制源的无效主轨片段，返回修复后模型与被丢弃片段数 `droppedSegments`（作为 `ProjectLoadResult.droppedSourceSegments` 返回上层告知用户）；
4. **模型校验**：执行 `ProjectValidator.validate` 等价校验，通过才返回加载成功；
5. **落盘时机**：上述第 2、3 步内存修复在加载时不直接写回磁盘 `project.json`，与 Mac 一致在下次正常保存时才发布。

### 3.4 原子保存与 `project.previous.json` 轮换契约【Mac 已核实】

保存前先经 `ProjectValidator.validate` 校验模型合法性（Windows 端在写盘前也必须做等价模型自检，至少覆盖时间区间非负/有限、ID 引用存在、路径合法）。
1. 把编码后的 JSON 写入包内隐藏临时文件 `.project-save-<UUID>.json.tmp`。
2. 若目标 `project.json` 已存在，先比较新临时文件与现有 `project.json` 字节/内容是否完全一致：**完全一致则直接删除临时文件并返回**（不改动 mtime，也不用重复快照覆盖掉上一份有差异的 `.previous` 备份）。
3. 需要发布时轮换备份：
   - 本 epoch 首次提交（`assumeExistingIsValid = false`）：只有当旧 `project.json` 能被 `decodeProjectData` 成功解码验证时，才把旧内容原子写入 `project.previous.json`；旧文件已损坏时不覆盖上一份好备份。
   - 本 epoch 内后续连续自动保存（`assumeExistingIsValid = true`）：复制当前已提交的 `project.json` 到临时文件并原子替换 `project.previous.json`。
4. 最后用新临时文件原子替换 `project.json`（Windows 端使用同卷原子替换/移动 API，如 `ReplaceFileW` 或 `File.Replace`/`MoveFileEx` 的 `MOVEFILE_REPLACE_EXISTING | MOVEFILE_WRITE_THROUGH`，禁止「先删 `project.json` 再复制新文件」的非原子两段操作）。

### 3.5 保存会话顺序、epoch/revision 发布闸门与移动屏障【Mac 已核实 + 契约要求】

仅有文件原子替换不足以保证数据安全。Mac 的 `ProjectRepository`（[ProjectRepository.swift](../../Sources/DogSCApp/Persistence/ProjectRepository.swift)，Swift `actor`）负责在异步防抖保存与包移动并发时防止旧快照覆盖新快照（SAV-001）：

- **Mac 已核实机制**：
  - **epoch 隔离与路径白名单**：状态按 `ProjectSessionEpoch` 隔离，每个 `EpochState` 记录当前 `packagePath`、`knownPackagePaths`、`highestCommittedRevision` 与 `highestMovedRevision`；`invalidatedEpochs` 记录已作废 epoch。入口若 `session` 路径不在 `knownPackagePaths` 内抛 `sessionMismatch`。
  - **revision 单调门**：若 `revision <= highestCommittedRevision`，不写盘直接返回当前已提交 revision。
  - **actor 外 staging + 超时门**：校验、编码与写 `.project-save-<UUID>.json.tmp` 在 actor 外执行（actor 保持可重入，防止一次磁盘卡顿阻塞后续关闭前的最终 flush），staging 带 **10 秒超时保护**。
  - **发布前二次闸门**：staging 落盘回到 actor 后先检查 epoch 仍有效且未 `invalidate`（否则丢弃临时文件返回 nil）；再检查 `revision > highestCommittedRevision`（过期 staging 只丢弃、**绝不轮换 `.previous` 或改 `project.json`**）。
  - **包移动重定向**：若 staging 期间包路径已变（`packagePath != activePackagePath`），先在当前包路径找同名 staging 文件（移动会把包含临时文件的整个目录一起搬走）：找到则在当前路径提交；找不到（移动时尚未落盘的 staging 遗留旧目录）则丢弃旧 staging 并针对当前路径重新 `persist` 该快照。临时文件清理在 `defer` 中兜底。
  - **flush 与 `flushAndMove` 屏障**：`flush` 是关闭前同 actor 屏障；`flushAndMove`（带 `highestMovedRevision` 单调保护）在同一串行轮次内完成最后一次 flush 与目录移动；`invalidate(epoch)` 使后续该 epoch 的迟到写入全部失效。

【契约要求】Windows `src/Project/` 实现等价发布协议（可用单消费者 `Channel` 消息循环或串行 Semaphore 配合状态机实现）：
1. staging（校验、编码、写临时文件）在锁外执行并带 10 秒超时门，但必须配备等价于 Mac `ProjectStageContinuationGate` 的 **`StageCompletionGate` 一次性结算门**：用锁内 `completed` 标志保证 `timeout` / `cancel` / `success` 三个终端结果**只有一个获胜**。**超时或取消一旦已向调用方结算，后台 I/O 即使因忽略取消令牌而继续完成并最终成功，其迟到结果也只能执行「删除该临时 staging 文件并返回」，绝不进入发布临界区或发布队列——且这一迟到清理义务必须内建在 `StageCompletionGate` 结算对象内部（对齐 Mac `ProjectRepository.swift:61-66` 由 gate 在 `resolve` 中自行 `discardStagedProject` 的机制），不能只写在调用方 `await` 之后的清理路径里（超时 throw 后调用方早已离开方法体）**；同时 **staging 写入本身失败（如磁盘满/IO 异常返回 failure）时也必须删除已创建的半截临时文件**（Mac gate 只匹配 `.success` 清理、写中途失败会残留半截 `.tmp`，Windows 必须在 staging 函数内部 `try/finally` 失败分支删除自建临时文件闭合，确保任何失败路径工程目录内 0 个 `.project-save-*.tmp` 残留）；只有成功抢到首次结算权的 staging 结果，才允许进入串行发布临界区执行「检查 epoch 有效 + 检查 `revision > highestCommittedRevision` + 轮换 `.previous` + 原子替换 `project.json` + 推进 `highestCommittedRevision`」，且该整段检查与发布必须在同一个不可交错的串行临界区内完成；
2. 移动与关闭是串行屏障：`flushAndMove` 必须在同一串行轮次内完成末次提交与目录移动；若 staging 完成时目标目录已移动，按「当前路径找同名 staging → 无则按当前路径重 staging → 始终只写当前路径」规则执行，**严禁往已移动走的旧路径写回而复活一个幽灵旧目录**；关闭或会话失效（`invalidate`）后到达的迟到 staging 直接删除不发布；
3. 命名分层：持久化闸门用的 `SaveRevision`（保存 revision）与 MCP 工具用的 `TimelineRevision`（时间线乐观锁 `revision`，内容摘要型不透明字符串令牌，见 `project-package-lifecycle:M-12`）职责不同，C# 类型与命名必须区分，禁止共用同一字段或同一 C# 类型互相替代（`TimelineRevision` 为字符串摘要，`SaveRevision` 为整数序号）。
**同卷与文件共享句柄硬约束（Windows 目录移动平台前提）【契约要求】**：
- Windows `MoveFileExW` / `Directory.Move` **移动目录时目标必须在同一驱动器卷内**（跨卷目录 rename 不被系统支持）；同时 Windows 下打开文件句柄若未包含 `FILE_SHARE_DELETE`（对应 .NET `FileShare.Delete`），会阻碍对该文件/所在目录的重命名、移动或删除（Windows 目录 rename 要求目录内所有仍打开的句柄都允许 delete 共享）。
- **默认工作暂存目录强制与工程归档目录同卷**：未保存/录制中工作目录默认放在工程归档根目录的**同一卷**下（见 §7.1 更新后的映射），从源头保证 `flushAndMove` 是同卷原子移动。若目标路径与源暂存路径被判定为**跨卷**：第一里程碑对移动操作直接 **fail fast** 报清晰错误，提示使用「另存为副本」而非直接移动，**绝不直接调用 `MoveFileExW` 失败或做「先删源再复制」的非原子操作**；跨卷迁移若未来开放，只能走独立事务「复制到目标卷内 `.tmp-move-<UUID>` 临时包 → 完整校验媒体与 `project.json` 可解码 → 目标卷内原子 rename 发布 → 确认目标成功后清理源」，本文档在其落地前明确不提供跨卷直接 `flushAndMove`。
- **打开句柄共享与关闭时序**：录制暂存与 staging 期间打开的文件流，`FileShare` 至少包含 `FileShare.ReadWrite | FileShare.Delete`；凡涉及独占替换或移动包目录前，必须先将媒体写入流/不需要的读句柄关闭（`Dispose`），保证发布与目录 rename 不被占用拒绝。对超时后仍在后台运行的迟到 staging I/O：因其只允许「结算失败后删除自己的临时文件」，若该临时文件已随包一起移动到当前路径，它删除的目标路径按当前已知包路径解析（或仅删除自己仍持有的文件句柄对应文件对象，通过句柄级删除避免误删新文件），不得操作旧路径字符串去删同名新文件。
- 测试补充（并入下方第 4 条必写测试集）：⑤ 模拟源与目标跨盘符路径 → 断言 `flushAndMove` fail fast、源包完整未动；⑥ 打开带 `FileShare.Delete` 的读句柄时执行移动/清理成功，且打开未关写流时移动前关闭逻辑生效；⑦ 超时后迟到的写盘在包移动后才完成 → 断言既不往旧路径重建目录、也不覆盖当前新包内任何正式文件。

4. **必写自动化并发测试**（落 `Windows/tests/`）：① 人为阻塞 revision=10 的 staging 使其晚于 revision=11 完成 → 断言最终 `project.json` 为 revision=11 内容且 `.previous` 未被旧 staging 覆盖；② `flushAndMove` 与在途 autosave 并发 → 断言旧路径未被重建、最新内容在当前路径；③ close/invalidate 后释放迟到 staging → 断言无写盘；④ **超时门测试**：人为挂起写盘使第 10 秒先返回 timeout 给调用方，随后释放被阻塞的写盘让其成功 → 断言 `StageCompletionGate` 拦截迟到成功，包内 `project.json` 未被写入/替换、`.previous` 未轮换、迟到临时 staging 文件已被清理；⑤⑥⑦ 执行上方同卷与句柄共享测试。

### 3.6 录制完成发布协议（媒体、工程快照与 recovery 状态机）【Mac 已核实 + 契约要求】

`project.json` 的原子替换只保证 JSON 文件本身完整，**不保证它引用的 MP4/M4A/`pointer.jsonl` 已封口可解码**。Mac 在录制收尾时有明确的跨资源提交顺序（源码依据 [AppModel.swift](../../Sources/DogSCApp/App/AppModel.swift) 录制归档段与 [ProjectStore+Catalog.swift](../../Sources/DogSCApp/Persistence/ProjectStore+Catalog.swift) 的 `RecoveryManifest`：`state` 字符串中可恢复状态集 `recoverableStates = ["recording", "paused", "failed"]`，定稿完成标记为 `"complete"`）。Mac 原则是：**录制完成的工程在编辑器出现前必须已是持久化完好的工程；任何失败或崩溃都必须让该次录制在下次启动时可恢复，因此最后一步才写 `"complete"`**。

【契约要求】Windows 录制会话必须实现以下持久化状态机，严格按顺序推进、不可跳步：
1. **`recording` / `paused`（录制进行中）**：工作工程包内允许先写初始 `project.json`（含当前 manifest 指向正在写入的媒体文件），但 `recovery/manifest.json` 的 `state` 必须保持 `"recording"`（暂停时为 `"paused"`），**严禁提前写 `"complete"`**；
2. **所有已启动采集轨 finalize 封口**：停止录制后，对屏幕视频、系统声、麦克风、摄像头等**所有已启动的轨道**执行 finalize 封口并关闭文件写入句柄；若系统声单独暂录，按 [windows-tech-stack.md](windows-tech-stack.md) §3.5 的重叠区裁切规则合并进主 `screen` MP4；
3. **媒体可用性验证与辅轨/指针持久化**：验证主录屏文件存在、非空、可打开解码且时长有效（`duration > 0` 且至少有一帧可解码画面），并验证定稿后**保留在 manifest 中的全部媒体引用（含主 MP4 音轨与 `microphone` `.m4a` 若保留）均可读可解码**（【Windows 契约强化说明】Mac `AppModel` 此处实测只检查主视频轨非空且 `duration > 0.01`，未逐轨解码——Windows 为防「损坏麦克风轨仍写 complete 逃过崩溃恢复」主动加严，不把加严项说成 Mac 已执行检查）；把 `manifest` 中缺失或录制失败的辅轨引用清理干净（防止悬空引用触发工程加载校验失败），并将最终鼠标事件流写入 `events/pointer.jsonl`（完成首帧前预滚对齐与坐标裁剪）；
4. **工程快照 flush 与归档移动**：通过 §3.5 持久化通道对最终工程快照执行带 `SaveRevision` 闸门的 `flush`；若仍在工作暂存目录，按 `flushAndMove`（遵循同卷规则）安全移动/归档到默认工程目录（如 `<工程根>/项目/`），并确保更新后的 `project.json` 在新位置已落盘、引用的 `relativePath` 均可解析；
5. **最后写入 recovery `complete` 标记**：上述 1～4 步**全部成功后**，才把 `recovery/manifest.json` 的 `state` 通过「写临时文件 + 原子替换」更新为 `"complete"`。此标记代表「该次录制已完整定稿归档，无需再进入未恢复录制列表」；
6. **失败、取消与崩溃语义**：第 2～5 步任一步发生错误、用户取消或进程崩溃，**严禁写入 `state = "complete"`**。下次启动的恢复扫描只针对 `state ∈ {"recording", "paused", "failed"}`（即可恢复状态集）的工作包执行恢复/修复流程（或交用户确认恢复/丢弃）；已经是 `"complete"` 的包不再重复进入崩溃恢复流程。

【必写崩溃注入测试】在第 2、3、4 步刚结束、第 5 步未执行时分别模拟进程被强制终止（kill 测试子进程）并重启恢复扫描，断言：① `recovery/manifest.json` 均非 `"complete"` 且能被恢复列表发现；② 补完第 5 步后，`state="complete"` 生效且工程引用的全部媒体与指针文件均可解码读取。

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
4. **录制音轨在媒体容器中的归属（决定 Mac 能否原生读出声音）**【Mac 已核实 + 契约要求】：
   - 源码依据 `TimelineCompositionBuilder.loadRecording`（[TimelineCompositionBuilder.swift](../../Sources/DogSCApp/MediaEngine/TimelineCompositionBuilder.swift)）：Mac 加载录制时用 `screenAsset = AVURLAsset(url: screenURL)`，**主画面 `screen` 取 `screenAsset` 的 `.video` 轨，系统声音 `systemAudio` 也取同一个 `screenAsset` 的 `.audio` 音轨**；麦克风则从 `manifest.microphone.relativePath` 指向的独立 `microphoneURL` 取 `.audio` 轨。`ProjectMediaManifest` 只有 `screen`、`camera`、`microphone`、`pointerEvents` 四个字段，**没有独立的 `systemAudio` manifest 字段**。
   - 因此 Windows 录制定稿写包必须遵守：
     - **系统 loopback 声音定稿必须作为主 `media/screen-XXXX.mp4` 的音轨**（H.264 视频轨 + 系统声 AAC 48 kHz 音轨）。**定稿音轨采用「共同重叠区裁切」而非保留首帧前全部预录样本**（对齐 Mac `NativeScreenRecording.insertAlignedSystemAudio`：源裁切起点 `max(-rawOffset, 0)`、目标放置点 `max(rawOffset, 0)`、插入时长取音视频共同重叠长度；`rawOffset` 定义与探针验收见 [windows-tech-stack.md](windows-tech-stack.md) §3.5）。晚开始的前导空白通过容器音轨 `timeRange`/edit list 表达使读取器得到正确的 `audioRange.start`；首帧前预录段与超出视频的尾部**不写入定稿音轨**。禁止另造 `systemAudio` manifest 字段；
     - **麦克风单独编码 AAC 写 `media/microphone.m4a`** 并填入 `media.microphone.relativePath`（未录麦克风则省略 `media.microphone`）；
     - 摄像头画中画写入 `media.camera.relativePath`（`.mp4` 容器）；仅摄像头模式（`cameraOnly`）按 Mac `cameraIsPrimary` 语义让摄像头视频承担 `media.screen` 视频轨；
     - WAV/PCM 只允许作为录制中 `recovery/` 或工作区的临时缓冲，发布前必须转封进上述标准位置。若坚持任何特殊场景用 WAV 作最终持久文件，必须先过 Mac 真机 `AVURLAsset` 读取 golden 验证并明确写入对应既有 `relativePath` 字段。
5. **VFR 与录制引用对齐字段语义**【Mac 已核实】：
   - `CaptureStreamCadence`（[CaptureStreamCadence.swift](../../Sources/DogSCApp/Capture/CaptureStreamCadence.swift)）明确规定屏幕采集保持 **VFR 原始呈现时间戳、不丢帧、不合成补帧回调**。`capture.captureFrameRate` 是采集目标帧率配置而非强制 CFR 网格；导出阶段映射到 `OutputFrameSchedule` 的 90 kHz CFR 帧网格时，**源帧选取/保持/裁切起点 spanning 帧处理/随机 seek 规则必须遵循 [windows-tech-stack.md](windows-tech-stack.md) §3.4「VFR 源帧选择」契约**（不得直接逐帧同步抽样取未来帧或在静态长帧空档输出黑帧）。
   - `ProjectMediaReference`（[ProjectMediaModel.swift](../../Sources/RecorderCore/ProjectMediaModel.swift)）完整对齐字段：`relativePath`、`startOffset`（时间线放置偏移，非负）、`sourceStartTime`（源内前导裁切秒数，非负）、`sourceTimeScale`（可选，有限且 `>0` 才保留否则归一化为 nil，表示每单位工程时间消耗的源内秒数，用于补偿独立设备时钟率漂移）、`sourceEndTime`（可选，有限且 `>=0`，源内共同停止边界）与 `syncAnchors`（`[MediaSyncAnchor]`）。
   - `MediaSyncAnchor` 含 `id: UUID`、`sourceTime: TimeInterval`、`offset: TimeInterval` 三个字段（`MediaSyncAnchorCurve` 按 `sourceTime` 升序、同值按 `id.uuidString` 排序做局部偏移插值，处理非线性分段漂移）；`syncAnchorsRelativeToClock` 为模型内部偏移基准标记（读取时按模型计算属性 `syncAnchorsForPlayback` 语义使用，不重复手算双重偏移）。
   - **【防误裁警示】**`media.screen` 引用字段服务于**主录屏视频**；`TimelineMediaPlan` 构建系统声 placement 时并不读 `media.screen` 的 `startOffset`/`sourceStartTime`/`sourceTimeScale`，而是用容器内音轨 `timeRange` 与视频 `timeRange` 现场重建（见 [windows-tech-stack.md](windows-tech-stack.md) §3.5 公式）。因此**严禁把系统声 lead 写进 `media.screen` 的上述字段**（否则主视频会被裁错）；系统声的声画对齐权威是容器内音轨 `timeRange` 与采集端音频重采样校时钟（详见 tech-stack §3.5）。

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
1. **坐标归一化基准**：Windows 用 WGC 采集某显示器或窗口时，`location.x/y` 必须相对于被采集矩形（考虑 DPI 缩放换算后的逻辑/物理一致性，与送给编码器的帧画面边界对齐），而不是整个虚拟桌面的坐标。多显示器负坐标原点（如副屏在主屏左侧时 `x` 像素为负）必须先减去采集区域左上角原点再除以宽高。**框内（含边界 `[minX, maxX]`、`[minY, maxY]`）样本经公式归一化并做 `[0, 1]` 浮点边界夹取；框外点处理严格对齐 `PointerEventRecorder.swift:334-345`：框外 `.move` 样本不写位置轨迹（光标位置停在最后框内点），框外点击只生成临时 `outsideCaptureClick` 标记并在持久化前按下方第 4 条剔除**（不是把框外 `.move` 坐标夹到画面边缘）。另注意 Y 轴方向约定：Mac 因 AppKit 坐标 Y 向上而做 `1 - y` 转换，Windows 的 Win32 鼠标与 WGC/D3D 纹理 UV 同为左上原点 Y 向下，**直接 `y = (cursorY - rect.top) / rect.height`，严禁照搬 `1 - y` 造成上下镜像**。
2. **Windows 修饰键映射约定**：`Ctrl` → `"control"`，`Shift` → `"shift"`，`Alt` → `"option"`，`Win` 键 → `"command"`；`CapsLock` → `"capsLock"`；`Fn` 无法由标准 Win32 钩子可靠获取，允许不写 `"function"`。
3. **隐私红线**：`keyboardActivity` 只允许记录上表 10 种粗粒度活动类别。代码注释明确禁止记录文本内容、按键码、单个未修饰按键、剪贴板内容或窗口名称。Windows 键盘钩子绝不可把用户输入的具体字符写进 `pointer.jsonl` 或任何日志。
4. **采集内部标记不落盘**：`outsideCaptureClick` 只是录制停止前的采集候选标记，在 Mac 最终对齐持久化前会被丢弃。Windows 端写 `pointer.jsonl` 时不得写入该字段或把框外点击混入最终事件流。
5. **首帧前预滚（pre-roll）种子规则**【Mac 已核实，见 `PointerTimelineAlignment`（[PointerTimelineAlignment.swift](../../Sources/RecorderCore/PointerTimelineAlignment.swift)）】：以 `shift = max(startOffset, 0) - max(sourceStartTime, 0)` 平移原始事件时间（原始录制事件以独立 host 时钟为起点记录时，先用相对采集启动偏移存原始秒数，落盘前对齐到工程时间轴）：平移后 `time < 0` 的事件不写入负时间；但若第一个保留事件 `time > 0.000_001` 且之前存在预滚位置样本，则取**最后一个 `keyboardActivity == nil` 的预滚样本**在 `time = 0` 处插入一条 `kind: "move"`、`location` 等于该预滚位置、沿用其 `modifiers`/`cursorAssetID`/`isDragging` 的非点击种子。严禁把整条轨迹后移留出空白，严禁把预滚内的点击压入 `t=0` 制造「幻影点击」缩放；输出序列按 `time` 保持单调有序。

## 6. 断链重链接（relink）与打包收编契约

【Mac 已核实】`ProjectStore` 有 `relocatedRelativePath(for:session:allowedDirectories:)`（[ProjectStore.swift](../../Sources/DogSCApp/Persistence/ProjectStore.swift)）：当包内 `relativePath` 失效时，只在允许的包内目录（如 `media`）下寻找同名普通文件，**当且仅当匹配到唯一一个文件时才接受自动修复**，有多个同名候选时保持未决交由用户显式处理（防静默接错素材）。外部绝对路径素材失效则靠 relink 替换 `path`。

【契约要求（Windows 端）】
1. **断链判定**：工程打开时对所有引用路径执行存在性与可读性检查，生成离线素材清单，区分「包内相对路径缺失」与「外部绝对路径不可达（跨机器常见）」；外来平台的绝对路径（按 §2.3 Path Flavor 判定为非本机原生绝对路径）**直接归入外部离线清单，绝不进入包内路径拼接或盘符猜测映射**。
2. **自动重链接（只读扫描，不改原目录）**：优先在包内允许目录做「同名且唯一」匹配；对外部绝对路径失效，可基于 `MediaAsset.name`（文件名）+ 文件大小/扩展名在用户指定的候选根目录（如素材库目录、用户手动选中的目录）做搜索。候选多于一个时绝不自动绑定，展示候选路径由用户确认。
3. **手动批量 relink**：用户为一个缺失素材指定新文件后，若其它缺失素材与新文件位于同一目录且原路径目录结构相对一致，应提供「一键重定位同目录其余缺失素材」选项，确认后才批量更新 `path`。
4. **打包收编（Collect / Make Portable）**：提供显式命令把 `MediaAsset` 中指向包外绝对路径的素材复制进工程包（建议放 `media/imported/` 或既有兼容的 `AI/素材/` 等包内目录，若新增子目录位置须先验证 Mac 端读取兼容——**最稳妥是复制后通过 `additionalSources` / 既有支持包内相对路径的字段或 Mac 自身素材导入机制收纳；若直接改 `MediaAsset.path`，先确认 Mac 端 `resolveMediaPath` 支持该相对路径**，实测 Mac `resolveMediaPath` 对非 `/` 开头路径走 `resolve(relativePath:)`，因此复制到包内并把 `path` 写成 `/` 分隔的包内相对路径对 Mac 兼容）。复制时执行 §2.3 第 6 条的路径分量清洗与大小写不敏感冲突改名，并同步改写全部引用字段；文件名冲突追加 `-1`、`-2` 序号不覆盖已有文件；收编成功并保存后工程自包含，可整包拷走。收编过程中源文件本身不可读导致未能收编的素材，必须生成「未收编外部素材清单」向用户明示，不得静默跳过却宣称工程已自包含。

**自包含互通铁律**：Mac 与 Windows 双向直接互通的承诺**仅对「所有时间线与媒体引用均为包内 `PackageRelative` 的自包含工程包」成立**。任何含外部原地引用绝对路径的工程包在跨端交付前，默认必须先执行打包收编；只有用户显式确认「保留外部引用不打包」时才允许直接发出，并必须告知对方打开后将出现离线素材、需手动 relink。

## 7. Windows 用户数据目录存放契约

### 7.1 目录映射表（Known Folder 与 `%LOCALAPPDATA%`/`%APPDATA%` 分工）

【契约要求】一律通过 Windows Known Folder API（`SHGetKnownFolderPath`）解析系统目录，**禁止字符串硬编码 `C:\Users\<name>`**，也禁止硬编码中文「视频」字面量（中文系统资源管理器显示「视频」，磁盘真实目录常为 `Videos`，且 OneDrive 可重定向）。

| 数据类别 | macOS 位置（已核实） | Windows 契约位置 | 说明 |
|---|---|---|---|
| 默认已保存工程 | `<Movies>/DogSC/项目/`（`ProjectStore.savedProjectsFolder`，偏好键 `cn.laogou.dogsc.projects-folder` 可自定义） | `<FOLDERID_Videos>\DogSC\项目\`（或用户首次启动选定的工作根目录下 `项目\`） | 用户可在设置中改路径；解析结果若指向 OneDrive 同步目录，首次录制前给出大文件同步提示 |
| 录制中 / 未保存工作工程 | `~/Library/Application Support/DogSC/未保存项目/`（`ProjectStore.workingProjectsFolder`） | **默认与工程归档目录同卷**：取归档根目录的同级暂存目录（如归档目录为 `<盘>:\...\DogSC\项目\` 时，工作暂存放 `<盘>:\...\DogSC\未保存项目\`；归档在默认 `<FOLDERID_Videos>` 下时对应 `<FOLDERID_Videos>\DogSC\未保存项目\`），保证 `flushAndMove` 同卷移动 | **必须与归档目录同卷**（Windows 不支持跨卷目录原子 rename）；**禁止放 `%APPDATA%`（Roaming）**（防漫游同步大文件），也不要跨盘默认放 `%LOCALAPPDATA%`（C 盘）再移到 D 盘；禁与归档目录不同卷默认绑定 |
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
- **跨端 ZIP 默认只接受自包含包**：打包用于发送给对方平台/机器时，打包器先按 Path Flavor 扫描所有绝对路径引用；存在包外引用时默认动作是「先打包收编再生成 ZIP」，只有用户显式选择保留外部引用才直接压缩并明确警告对方需 relink。
- **解压前 Zip Slip 与符号链接硬防护（任何条目落盘前强制执行，优先级高于任何改名清洗）**：为防条目形如 `<名称>.dogscproject/../../outside.bin` 穿过单层根目录检查写到解压根之外，解压必须遵守以下铁律：
  1. 先解压到本次新建的专用**空临时 staging 目录**，全部条目安全校验通过后再把完整 `<名称>.dogscproject/` 目录整体移动到目标位置；任何一条安全校验失败即清理整个 staging 目录，**不在目标位置留下解了一半的工程包**；
  2. 遇到以下任一**安全边界违规**情况，**直接判定整个 ZIP 不安全并整包拒绝**（报错列出具体违规条目路径，**严禁用改名清洗把非法路径变成合法路径继续写**）：条目名为空；以 `/` 或 `\` 开头的 rooted/绝对路径；含盘符冒号（如 `C:`）；UNC 或 Windows 设备路径（以 `\\` 开头，或含 `\\?\`、`\\.\` 形态）；按 `/` 或 `\` 切分后存在等于 `..` 的分量；路径含 NUL 或 Windows 保留设备名/大小写冲突导致目录链无法安全落盘的结构异常（普通文件可改名情形按下方非安全类文件名规则处理）；含符号链接模式位（`S_IFLNK`）或其它 reparse point 属性的条目按下方「链接条目可移植性门禁」单独归类整包拒收。无论哪类拒收，**解压全程绝不创建任何符号链接、硬链接或目录联接**（reparse point）；
  3. 每个条目计算的完整目标路径 `Path.GetFullPath` 必须严格以 staging 根目录的完整路径**加末尾路径分隔符**为前缀（防同级 `root2` 误命中前缀 `root`），且顶层必须恰好只有一个 `<名称>.dogscproject/` 根目录；
  4. 必写 Zip Slip 安全 golden 测试：构造含 `<root>/../evil`、`<root>/a/../../evil`、绝对路径、`C:/...`、UNC 路径及伪造 symlink mode 的内存 ZIP，断言全部整包拒绝、staging 清理干净、系统临时目录外 0 文件落盘。
- **链接条目的可移植性门禁（与安全攻击区分文案与处理）**：微软官方《Best practices for ZIP and TAR archives》明确 **.NET 解压 ZIP 不会从 ZIP 链接元数据重建符号链接或硬链接**（链接逃逸大段警告针对 TAR 的链接条目），真正的 ZIP 路径逃逸攻击面是 `..` 路径分量与目标目录或父链**预存**的 junction/symlink（故上方第 1 条的「本次新建空 staging 目录」必须保证其本身与全部祖先目录链都不含可被外部写入者放置的链接/reparse point）。但带 Unix `S_IFLNK` 模式位的条目其负载字节是**链接目标路径字符串**而非文件内容，若当普通文件解出会生成内容为路径文本的假媒体文件——因此本工程对带 `S_IFLNK`（或 reparse point 属性）的条目执行**整包拒收（可移植性门禁）**：同样清理全部 staging、0 文件外泄，但错误码与提示明确区分于 Zip Slip 安全攻击，文案为「压缩包含符号链接条目 `<完整路径>`，Windows 工程包不支持链接条目。请先将链接收编为实体文件或去除链接后重新打包」，禁止错误提示谎称用户遭受路径穿越攻击。（上方第 2 条中的 `S_IFLNK` 项按本条口径归入可移植性拒收，其它路径逃逸项归安全拒收。）
- **解压资源上限、.NET 8 完整性与条目名编码陷阱（契约硬约束，依据 Microsoft Learn《Best practices for ZIP and TAR archives》与 `ZipFile.ExtractToDirectory` 官方页核实）**：
  1. **防 Zip Bomb 与中央目录内存**：`ZipArchive` 与 `ExtractToDirectory` 均不限制解压大小、条目数与目录深度，必须用流式 `ZipArchive`（只用 `Read` 模式配**可 seek 本地文件流**，禁 `Update` 模式——会把条目读入 `MemoryStream` 致 OOM，禁不可 seek 网络流直接 `Read` 打开——会整包缓冲进内存）逐条按 `entry.Length` 与 `checked` 累加做「单条目上限 + 累计解压总字节上限 + 条目数上限 + 目录深度上限」校验，任一超限整包拒绝并清理 staging；首次访问 `Entries` 即物化中央目录元数据（`Count` 检查发生在分配之后），故打开前必须先限制输入 ZIP 压缩文件本身的字节上限。严禁对不可信 ZIP 使用 `ExtractToDirectory`（官方明确不可用于不可信输入），`ExtractToFile`/`Open` 本身不做路径检查，必须先过上述路径与资源门禁再写盘。
  2. **.NET 8 不校验 CRC-32，且字节完整性 / 可用性 / 来源可信性是三个独立维度（不可「或」替代）**：.NET 11 之前的运行时读 ZIP 不自动核对 CRC-32，且官方明确 CRC-32 **不认证来源真实性**。因此导入验收必须同时做：① **字节完整性**：流式完整读取每条目并显式计算 CRC-32 与条目头声明值核对（检测字节损坏/篡改导致的 CRC 失配）→ ② **引用与内容可用性**：独立做 JSON schema 校验、清单引用闭合检查与保留媒体轨道的实际可解码检查（CRC 正确不证明 JSON/媒体语义合法，能部分解码也不证明字节 CRC 未坏——解码器有错误隐藏）→ ③ 仅当需要防伪时另做**可信带外哈希/签名**验证（与 ZIP 同通道传来的哈希只能辅助对账，不能防恶意重算）。**严禁用「CRC 过了就不查解码」或「能解码就不查 CRC」替代任何一项**。
  3. **禁依赖 Windows 自动下划线改名**：`ExtractToDirectory` 在 Windows 会把控制字符与 `"*:<>?|` 静默替换为 `_` 而不同步 `project.json`，故解包只走逐条目自建写盘与 §2.3 第 6/7 条显式规则（非 HTML 引用文件改名同步改全部引用，HTML 内部依赖非法名直接报错），绝不调用 `ExtractToDirectory` 代劳。
  4. **ZIP 条目名编码显式处理（防中文包名乱码误报安全违规）**：官方明确 `entryNameEncoding` 为默认 null 时「带或不带 UTF-8 language encoding flag 的条目都按 UTF-8 解码」，而 7-Zip/旧工具可能写出无 flag 的 GBK/CP936 中文名 → 默认按 UTF-8 解码成乱码（含 `?` 替代符）后被误判为非法文件名甚至 Zip Slip 整包拒收。本工程处理规则：先按 UTF-8 规则解码检查无 UTF-8 flag 且含非 ASCII 原始字节的条目名是否含 Unicode 替换符（`U+FFFD`）或控制/非法字符——若疑似非 UTF-8 编码，在**重新打开一个 `ZipArchive` 实例**时指定受控代码页编码（如 `entryNameEncoding: Encoding.GetEncoding(936)`，需先 `Encoding.RegisterProvider(CodePagesEncodingProvider.Instance)`）重读条目名并复验合法性（注意 `entryNameEncoding` 对整个 `ZipArchive` 实例生效而非逐条目参数，故按整包重开切换编码，且混编码包无法统一解码时报编码错误）；两条受控编码都失败时报**「ZIP 条目名编码无法识别，请使用 UTF-8 文件名重新打包」**的专属可操作错误，**绝不报「ZIP 路径不安全」**。我方打包器输出仍按上方契约始终写 UTF-8 文件名并置 UTF-8 标志位。
- **非安全类文件名的解包端规范化与 HTML 例外**：通过上述 Zip Slip 安全门禁后，对于不含安全风险的纯文件名问题（如普通图片文件名含 `%` 或 `*`、尾随空格或同目录大小写冲突），解压器对**新解压出的副本**按 §2.3 第 6 条做安全改名并同步更新新副本 `project.json` 全部对应引用（保留改名对照记录供核对），绝不静默丢弃文件或覆盖同名文件；**若检测到 HTML 内部相对依赖名本身无法在 NTFS 落盘（如依赖名含 `?`）或涉及 HTML 依赖目录冲突，不在磁盘盲改，按 §2.3 第 7 条在 staging 阶段报 repackage 错误并整包清理，不产出断链工程**。

### 7.5 跨路径可移植性 golden 测试要求【契约要求】
`Windows/tests/` 至少内置以下文本级 golden 用例（可用最小 `project.json` 夹具）：
- `D:/素材/a.mp4`（WindowsDriveAbsolute）与 `//nas/share/a.mp4` / `\\nas\share\a.mp4`（WindowsUNC）在 Windows 解析为外部绝对路径，在模拟 Mac 规则（仅 `hasPrefix("/")`）下被证明不是有效包内引用，从而验证 Collect 收编能消除这类路径；
- `/Users/example/Videos/a.mp4`（PosixAbsolute）在 Windows 解析为外来 `PosixAbsolute` 并直接标离线（**绝不映射成 `C:/Users/...`**）；
- 包内含 `CON.mp4`、`a?.png`、`note.`、`A.png` 与 `a.png` 同目录的**普通非 HTML 依赖素材**在收编后全部被规范化为 Windows 安全名，且 `project.json` 所有引用同步更新、重开无离线；
- **HTML 依赖 golden**：① 含合法 `./img/a.png`、`../css/s.css` 的 HTML 包收编后目录相对结构不变、HTML 文件字节未改动、页面正常渲染无断链；② **嵌套 JS 递归依赖 golden**：构造 `index.html → scripts/main.js → import "./util.js"`（另含一个 `.dmhtml` 或 `.mjs` 嵌套引用分支）样例，断言入口 HTML、`main.js`、`util.js`（及嵌套文件）全部被收编进包且相对目录不变、HTML/JS 字节未被改写、最小公共目录包含入口文件，并用 WebView2 加载确认脚本执行无 404；③ 含 `./a?.png`（或 JS 内 `import "./a?.js"`）非法依赖名的收编时返回明确指出入口 HTML 与依赖名的 repackage 错误且不产出断链工程；
- **ZIP 安全与可移植性 golden**：① 含 `<root>/../x`、`<root>/a/../../x`、盘符/UNC 绝对路径的 ZIP 按安全违规整包拒绝、staging 清空且断言隔离目录外 0 文件；② 含 `S_IFLNK` 伪造 symlink mode 条目的 ZIP 整包拒收且断言 0 链接创建、错误信息为「含符号链接请先收编/去链接」提示而非谎报 Zip Slip，同时用预置 junction/symlink 的父链场景验证解包目标拒绝落入链接目录；③ Zip Bomb 夹具（单条目超限、累计超限、条目数超限、目录深度超限）全部整包拒绝；④ **双条件独立验收 golden**：构造 (a) CRC-32 字段与负载不匹配但媒体流可被容错解码的 ZIP → 断言被显式 CRC-32 检查拦截，(b) CRC-32 完全正确但 `project.json` 含断链引用或 schema 非法字段的 ZIP → 断言被可用性检查独立拦截；⑤ 普通素材含 `*` 的名称要么经显式规则改名并同步 `project.json` 引用要么报错，绝不产生未经引用同步的自动下划线文件；⑥ **无 UTF-8 flag 的 CP936 中文条目名 ZIP**（含 `AI/素材/` 等中文路径）→ 断言经受控编码回退成功还原名字并导入（或报专属「条目名编码无法识别」错误），断言不返回 Zip Slip 安全错误；⑦ HTML 依赖构造 **201 个不同依赖文件**的入口 HTML → 断言命中 200 上限时报 repackage 错误且不产出缺依赖的断链工程（验证对 Mac 静默截断缝隙的修正生效）。

---

附：相关源码索引（文件级引用）
- 工程模型与 schema 版本：`Sources/RecorderCore/ProjectModel.swift`、`Sources/RecorderCore/ProjectMediaModel.swift`、`Sources/RecorderCore/RecordingSource.swift`、`Sources/RecorderCore/CaptureConfiguration.swift`
- 指针与自动运镜模型：`Sources/RecorderCore/ZoomAnimation.swift`、`Sources/RecorderCore/PointerTrack.swift`
- 持久化与路径解析：`Sources/DogSCApp/Persistence/ProjectStore.swift`、`Sources/DogSCApp/Persistence/ProjectStore+Catalog.swift`、`Sources/DogSCApp/Persistence/ProjectFiles.swift`、`Sources/DogSCApp/Persistence/ProjectOpening.swift`
- 工程创建与命名：`Sources/DogSCApp/ProjectLibrary/ProjectCreation.swift`
- 桥接端点与模板库路径：`Sources/DogSCAgentProtocol/AgentBridgeEndpoint.swift`、`Sources/DogSCApp/Editor/Titles/TitleTemplateLibrary.swift`、`Sources/DogSCApp/Persistence/AssetLibrary.swift`
