# Windows 版功能复刻 Parity 与平台降级账本

> `[MODIFIED 2027-01-02]` ｜ 归口：`docs/architecture/`（域当前真相单页，原地更新）｜ 建立：2027-01-02
> 用途：落实 [windows-tech-stack.md](windows-tech-stack.md) §1.1「尽可能完整复刻 Mac 功能面」的**可核销范围边界**。凡因平台专有 API、系统版本门槛或许可证限制而无法在 Windows 上做同构实现的功能，必须在本表显式标注处理类别、用户可见提示与验收方式，禁止实现时悄悄漏掉或伪装成已实现。
> 上游基线：`648c2d7`（v0.4.5）。`Sources/RecorderCore/CaptureConfiguration.swift` 的 `CaptureSource` 原始 `rawValue`（中文）须原样序列化以保工程互通。

## 1. 处理类别定义

- **等价复刻**：功能语义、交互流程与持久化数据与 Mac 一致，用户感知不到功能缩水。
- **替代实现**：功能目标一致，但底层引擎或算法模型不同（如 Whisper 替代系统 Speech、MediaPipe/ONNX 替代 Apple Vision），允许非语义级的细节差异，但主流程可用。
- **受限降级**：在特定系统版本或平台条件下部分能力不可用，UI 必须如实提示降级范围，不伪装支持。
- **暂不支持**：第一里程碑不提供该能力，UI 隐藏或禁用该入口并明确标注平台原因（不在背后静默忽略）。

## 2. 采集输入与录制侧 Parity

| Mac 功能/源码依据 | 处理类别 | Windows 实现与里程碑 | 用户可见提示（适用降级时） | 验收要点 |
|---|---|---|---|---|
| `CaptureSource.display`（`"整块屏幕"`） | 等价复刻 | 里程碑 1：WGC 显示器采集（Win10 19043 浮窗排除按探针 4 结果） | — | 录制帧率/分辨率符合配置，主 MP4 含画面 |
| `CaptureSource.window`（`"单个窗口"`） | 等价复刻（含已知边界处理） | 里程碑 1：WGC 窗口采集；目标最小化等异常按 tech-stack §3.5 退路提示 | 目标窗口不可采集时提示切换区域/整屏 | 窗口移动/缩放后画面连续，坐标归一化相对该窗口 |
| `CaptureSource.area`（`"自选区域"`） | 等价复刻 | 里程碑 1：整屏 WGC + 区域裁剪（或创建区域采集流） | — | 裁剪框像素与 `area`（NormalizedRect）一致 |
| `CaptureSource.device`（`"iOS 设备"`，iOS USB/投屏采集） | **暂不支持**（第一里程碑） | 不提供原生 iOS 设备采集源；如用户有外置 UVC 采集卡，作为普通外部视频输入或窗口来源走通用路径 | 「iOS 设备直连采集为 macOS 专属输入；如有采集卡画面可通过窗口/素材导入」 | UI 不显示可选中的假设备；`CaptureSource.device` 仍能正常反序列化不崩 |
| `CaptureSource.cameraOnly`（`"仅摄像头"`） | 替代实现 | 里程碑 2：无桌面采集时以摄像头视频流封装为主源 MP4（对齐 Mac `cameraIsPrimary` 逻辑：`media.screen` 引用同一文件并含音轨） | — | `cameraIsPrimary` 分支逻辑在 Core 同名映射测试通过 |
| 屏幕录制 + 摄像头画中画叠加（`media.camera`） | 替代实现（采集栈） | 里程碑 1/2：摄像头采集（Media Foundation / DirectShow / FFmpeg dshow 解封装）解码帧送入叠加层 | — | 摄像头轨与主屏时间线 `sourceStartTime`/偏移对齐 |
| 摄像头美颜与人脸跟踪（`CameraBeautyRenderer`、`CameraBeautyTracking`，依赖 Apple Vision） | **替代实现**（挂起到摄像头模块排期） | 候选：端侧 MediaPipe Face Landmarker（Apache-2.0）或 ONNX Runtime 人脸关键点模型，平滑收敛与几何变换公式镜像 Mac 算法；**引入第三方模型/运行时前需用户确认依赖体积与许可证** | 未启用美颜或模型下载中给出明确状态 | 开关开启后画面形变生效、跟踪平滑不跳变；算法系数与 `CameraBeautyTracking` 同名对照 |
| 系统声音采集 `systemAudioScope`（全系统 vs 按选中 App） | 全系统等价复刻 / **按选中 App 受限降级** | 全系统：WASAPI 端点 loopback **封装进主 `screen` MP4 音轨**（里程碑 1）；按选中 App：Win10 build <20348 不支持进程 loopback | Win10 19043 选按 App 录音时提示「当前系统版本仅支持录制全部系统声音」（或跳转开启免打扰） | MP4 内含 AAC 音轨且 Mac 打开能读出系统声轨（`loadRecording` 原生路径） |
| 麦克风单独录制（`media.microphone`） | 等价复刻 | 里程碑 1：麦克风单独编码 AAC 存 `media/microphone.m4a` 并写 `media.microphone.relativePath` | — | 独立音轨音量/静音覆盖生效，Mac 端读取一致 |
| 点击/移动轨迹与自动运镜 `zoomClips` | 等价复刻 | 里程碑 1：`WH_MOUSE_LL` + QPC 生成 VFR `pointer.jsonl`，`PointerTimelineAlignment` 同名镜像 | — | 点击位置与缩放焦点误差 <0.005（归一化） |
| 暂停/续录、共同停止裁剪与漂移字段 | 等价复刻 | 里程碑 1：累计暂停偏移、`sourceStartTime`/`sourceTimeScale`/`sourceEndTime`/`syncAnchors` 按 tech-stack §3.5 写入 | — | 暂停恢复无空洞无重叠，长录制首尾声画同步达标 |
| 录制标记 `recordingMarkers` | 等价复刻 | 里程碑 1：`number>0`、`sourceTime>=0` 校验与去重规则一致 | — | `project.json` 往返不丢标记 |
| 隐藏桌面文件 `hidesDesktopFiles` / 隐藏 Dock `hidesDock` | **暂不支持（macOS 专属系统行为）** | 第一里程碑不修改 Windows 桌面图标或任务栏状态；模型字段保留读写兼容 | 开启开关处提示「该桌面整理开关仅在 macOS 生效，Windows 版不会改动桌面/任务栏」 | 录制过程中用户桌面图标与任务栏不被擅自改动 |
| 录制编码 `CaptureCodec`（HEVC / H.264 / ProRes 422） | H.264 等价复刻 / HEVC 受限提供 / **ProRes 录制暂不支持** | 默认 H.264 `.mp4`；HEVC 录制若提供须确认系统编码 MFT 可用性；**ProRes 录制第一里程碑不做**（原因：ProRes 近无损码率与磁盘写入量极大，对本机磁盘 IO、缓冲与预览性能要求高，且录制封装与 Mac 时间戳/色彩兼容验证排期靠后；**许可说明**：经官方 FFmpeg 源码核实，原生 ProRes 编码器 `prores_ks`/`prores_aw` 为 **LGPL-2.1+** 而非 GPL，不在 GPL 禁令内，暂不支持纯属排期与性能成本取舍而非许可证禁区） | ProRes 选项置灰并提示「Windows 版首版请使用 H.264 录制（ProRes 录制码率过大暂未开放）」；ProRes `.mov` **回放/剪辑/解码支持**（走 FFmpeg LGPL 解码） | 新建工程默认 `captureCodec="H.264"`；导入 Mac ProRes 工程可正常预览与导出 |

## 3. 剪辑、画面效果与媒体引擎 Parity

| Mac 功能域 | 处理类别 | Windows 实现与里程碑 | 用户可见提示/边界 | 验收要点 |
|---|---|---|---|---|
| 主轨磁吸拼接、剪切/分割/删除补位、变速、附加源 `additionalSources` | 等价复刻 | 里程碑 1：同名镜像 `RecorderCore` 时间线纯函数（`net8.0` 纯单测） | — | 与 Mac 同输入的 timeline 变换 golden 结果一致 |
| 叠加轨：贴图、图片/视频画中画、贴纸文件夹 `mediaFolders` | 等价复刻 | 里程碑 1：解码进纹理参与图层合成 | 不支持格式（如未装解码的 HEIC）标离线占位不崩溃 | 位置/大小/透明度/时间区间渲染正确 |
| 自动运镜（弹簧缩放、焦点、`automatic: true`）与手动运镜 | 等价复刻 | 里程碑 1：`RecorderCore` 缩放与弹簧曲线算法同名镜像 | — | 固定输入下曲线采样数值与 Swift 一致（容差 ≤1e-6） |
| 屏幕 3D（透视倾斜/旋转） | 等价复刻（几何） | 里程碑 1：D3D11 单次透视矩阵 warp（保持原生分辨率单次采样） | — | 同参数对拍透视形变一致、文字无二次采样发虚 |
| 画面效果与镜头质感（CRT/VHS/鱼眼/胶片/RGB 微距/棱镜/运动模糊/景深/暗角） | 算法级复刻（Q1 核心） | 里程碑 1/2：`CIKernel` 对照翻译 HLSL + `CICompat.hlsli` + linearSRGB 工作空间 | — | 探针 1 像素对拍达标，无色偏与边缘黑晕 |
| 场景预设、背景、边距、圆角（连续圆角）、阴影 | 等价复刻 | 里程碑 1：含 `ContinuousCornerMask` 非零 origin 与 ROI 语义 | — | 非零 extent 与圆角遮罩对拍一致 |
| 系统壁纸背景 `systemImage` / `systemVideo` 或 `dynamicFlow` 系统源 | **受限降级**（包内项目素材等价，系统路径降级） | `projectImage`/`projectVideo` 正常读包内；Mac 专属 `systemImage`/`systemVideo` 绝对路径失效时回退 `BackgroundSource.safeFallback` | 画布上轻提示「原背景为 macOS 系统素材，已显示默认图案（未覆盖原设置）」 | 不自动保存覆盖原 Mac 路径；用户手动替换后才写新引用 |
| 马赛克、涂抹/高亮标注（highlight/mosaic/ink 笔刷类轨道） | 等价复刻 | 里程碑 2：按 `ProjectTimeline` 中对应 clip 类型（`mosaicClips` 等）逐个实现 | 未覆盖的非核心笔刷样式若存在，按 parity 补登记 | 同时间线区间效果位置与强度一致 |
| 开场序列 `OpeningSequence`（开场预设、元素顺序与间隔，`ProjectModel.swift` / `OpeningRenderer.swift`） | 等价复刻 | 里程碑 2：同名镜像 `OpeningSequence` 模型字段（`isEnabled`、`preset`、`headline`、`motionCurve`、`duration`、`stagger` 等）与开场时间轴渲染器（对应 `OpeningRenderer`），保留 `minimumElementDuration = 0.18` 与间隔超限收缩规则 | 后续上游新增的开场预设未实现前在预设列表置灰并标「暂不可用」 | 极端短 duration 或大 stagger 下各元素仍保留 ≥0.18s 动效窗口、不丢失元素；`project.json` 往返字段不丢 |
| 光标样式 `CursorStyle` 与片段/分段覆盖（`cursorStyle`、光标位图与热点偏移） | 等价复刻 | 里程碑 1/2：同名镜像 `CursorStyle` 模型与 `CursorRenderGeometry` 几何/热点换算、光标绘制与片段级光标样式覆盖 | 不识别的自定义 `cursorAssetID` 按格式契约回退默认箭头但不擦除原 ID | 光标大小/外观覆盖作用区间精确，光标绘制热点与实际点击位置对齐误差 <0.5px |
| 键盘提示显示与 `KeyboardHintEdits` 编辑（`KeyboardHints.swift`、`KeyboardHintTiming.swift`、`KeyboardHintRasterizer.swift`） | 等价复刻 | 里程碑 2：同名镜像 `KeyboardHints` 与 `KeyboardHintTiming` 的时间聚合逻辑、`ProjectTimeline` 中的 `KeyboardHintEdits` 编辑持久化模型与按键提示光栅绘制 | 仍只基于粗粒度 `keyboardActivity` 生成提示，绝不恢复具体按键文本（隐私红线） | 提示出现/持续/消失时间符合 `KeyboardHintTiming`；手动增删/改时序/样式覆盖保存重开一致 |

## 4. 标题、动效、字幕、音频与导出 Parity

| Mac 功能域 | 处理类别 | Windows 实现与里程碑 | 用户可见提示/边界 | 验收要点 |
|---|---|---|---|---|
| 动态标题（4 基础 + 32 动态标题）与「我的模板」（`.dogsctitle`） | 等价复刻（跨引擎字体差异需校验） | 里程碑 1/2：WebView2 渲染同 HTML 资产 + `title_place` 个人模板 UUID/digest 协议不变 | 跨平台字体族回退差异若影响排版，提示或提供字体包（按探针 5 对拍结论登记） | 模板 `digest` 校验一致，seek 重放像素确定性通过 |
| HTML 动效与 `motionReview` | 等价复刻（预渲染管线） | 里程碑 1/2：WebView2 `window.dogsc.seek(t)` + Web Animations 暂停 + 外部帧缓存 | — | 同 `t` 两次 seek 哈希一致，`motionReview` 指标正常返回 |
| 字幕与双语字幕（`subtitleCues` / `secondaryText` / SRT 导入导出） | 等价复刻 | 里程碑 1/2：Core 数据模型同名镜像 + 渲染叠加 + SRT 时间格式对齐 Mac `PostProductionModel` | — | SRT 导入导出往返时间码不漂移，双语显示开关一致 |
| 语音识别转字幕 / 提词器 | **替代实现** | 里程碑 2：whisper.cpp（MIT，Vulkan/CPU 后端）转字幕（模型按需下载）；提词器 WinRT Speech 优先、Whisper 滑窗备选（挂起项） | 首次使用提示下载本地模型（显示体积） | 长音频转写字幕时间轴有效；提词器延迟可接受 |
| 音频混音、音量包络、淡入淡出、响度分析、操作音效（`InteractionSound`） | 等价复刻 | 里程碑 1/2：PCM 域同名镜像 `AudioSourceProcessor`/`AudioLoudnessAnalyzer` 与音效素材引用 | 操作音效样本来自 `assets/` 或内置真源 | 混音电平与淡入淡出时长对拍一致 |
| 导出 MP4（H.264，帧率/分辨率档位、90 kHz 帧网格、并行分段/预渲染复用） | 等价复刻 | 里程碑 1：单/多段编码 + 严格 closed GOP 拼缝 + AAC 48k 尾部保留（tech-stack §3.4） | — | 成片帧数精确、时长误差达标、音画同步、预览/成片色彩对拍一致 |
| 导出 HEVC / 其他封装格式 | 受限提供 / 挂起 | 首发默认 H.264；HEVC 导出按 tech-stack §1.4 挂起（只用系统授权 MFT，不用 `libx265`） | 未启用 HEVC 导出时选项说明当前仅支持 H.264 | 不出现 `libx265` 库文件出现在发行目录 |
| 预渲染画面复用与并行导出加速 | 等价机制复刻 | 里程碑 2：不可变缓存发布 + 完整版本/指纹键（tech-stack §3.4） | — | 指纹变化必重算、命中缓存导出结果与未命中一致 |

## 5. AI 助手、MCP、模板生态与更新 Parity

| Mac 功能域 | 处理类别 | Windows 实现与里程碑 | 用户可见提示/边界 | 验收要点 |
|---|---|---|---|---|
| MCP 本地桥接与外部 `dogsc-mcp` | 等价复刻 | 里程碑 1：`HttpListener` loopback + Bearer Token + ACL 端点 JSON + 独立 `dogsc-mcp.exe`（自包含单文件） | — | 外部 MCP 客户端无需内置 AI 登录即可调用工具；拒绝非回环绑定与无 Token 请求 |
| 50+ MCP 工具集（`AgentToolCatalog.swift`） | 等价复刻（按域分批交付，工具名全对齐） | 里程碑 1：工程/素材导入/时间线/运镜/标题/HTML/字幕/音频/导出/录制核心工具；里程碑 2：高级效果与场景预设等其余工具；每个工具名与参数键同名 | 工具未覆盖的平台专属参数（如引用系统壁纸绝对路径）按 §3 降级规则回退不报错 | 每个工具的请求/响应 schema 对 Mac 工具契约核对；写操作强制 `revision` |
| 内置对话助手（Codex / Claude Code / Antigravity CLI） | 等价复刻（依赖外部 CLI 已安装并登录） | 里程碑 2：拉起本机 CLI 子进程，注入 `dogsc-mcp.exe` 与 `Resources/Agent/` 文档，绑定 `--editor-session <pid> <uuid>` | 未安装 CLI 时明确列出缺失项与安装指引（对齐 Mac 助手面板探测逻辑） | 拉起会话能调用 Windows 版 MCP 工具剪辑当前打开的编辑器工程 |
| `AgentBridge` 端点与 Skill 文档 | 等价复刻（共享真源） | `Resources/Agent/*.md` 直接读取转换，不重写一份独立说明 | — | 文档中示例路径与工具名在 Windows 上可执行 |
| Sparkle 自动更新（Mac `Sparkle` 2.9.4） | **暂不支持（框架平台专属）** | 第一里程碑手动替换发布目录更新；保留内部版本读取能力 | 关于页不显示「自动检查更新」假按钮，显示当前版本与手动更新说明 | 设置中不出现点击无反应的更新入口；未来公开分发自动更新重审见 ADR-0001 |
| 最近工程列表与多编辑器会话（`ProjectLibraryIndex` / `recentProjects` / 多实例 `ProjectRepository` epoch 与 `agent-bridge-<pid>.json`） | 等价复刻 | 里程碑 1/2：最近工程列表持久化在 `%APPDATA%\DogSC\settings.json`（上限与 Mac 一致为 20 条，去重规范化路径）；支持同时打开多个工程窗口/实例，各窗口拥有独立 `epoch` 持久化上下文与独立 `--editor-session` 绑定 | — | 最近工程 20 条截断、重命名/移动后路径更新正确；同时打开两个工程分别自动保存与 `flushAndMove` 绝不串包；MCP 按会话准确路由到目标编辑器 |

## 6. 核销与维护规则

1. 本表与 `Shared/format/source-map.json` 分工：`source-map.json` 跟踪「源文件/shader/工具代码是否已同步」，本表跟踪「用户可感知功能是否达到承诺类别与验收标准」；两者不互相替代。
2. 每完成一个里程碑验收，必须把本表对应行的「里程碑」完成情况与实际测试证据（测试命令、成片哈希/帧数、对拍结果路径）核对一次；证据不齐不得把该项标记为完成。
3. 若用户后续明确要求把某条「暂不支持 / 受限降级」（如 iOS 设备采集、按进程录音在 Win10 的支持方式、HEVC 导出）提升为「等价复刻」，属于 WHAT 变更，需先经用户确认并更新本表与 ADR 重审条件后再实施。
4. **盘点完整性声明**：本表已按 `Sources/RecorderCore/` 公共顶层模型字段（`RecorderProject` 的 `capture`/`canvas`/`camera`/`audio`/`motion`/`openingSequence`/`cursorStyle`/`exportSettings`/`timeline` 各轨道与辅助模型）及 Mac 编辑器主要菜单/检查器功能域盘点补全，**作为当前基线 `648c2d7` 的穷尽性范围账本而非示例列表**；后续上游同步或新发现的功能入口必须在正式铺量前增补独立行并指定处理类别，不允许无行追踪地悄悄省略。
