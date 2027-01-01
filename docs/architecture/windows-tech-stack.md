# Windows 版技术选型与复刻架构契约

> `[MODIFIED 2027-01-02]` ｜ 归口：`docs/architecture/`（域当前真相单页，原地更新）｜ 建立：2027-01-02
> 定案方式：经 `deep-probe` 三轮单题对齐由用户逐项选定（Q1=`1`、Q2=`1`、Q3=`1`），并经 `theory-architect` 第一轮独立审查（0 Blocker / 7 High / 8 Medium）逐条回查源码后修订。
> 蓝本基准：上游 DogSC v0.4.5，commit `648c2d7`（工程 schema `currentVersion = 28`，`minimumSupportedVersion = 23`）。
> 文档分工：本页记录**当前生效的实现参数、不变量与工程契约**（原地更新）；选型被否理由与重审条件归 [ADR-0001](../adr/ADR-0001-windows-port-tech-stack.md)；用户功能范围与降级账本归 [windows-feature-parity.md](windows-feature-parity.md)；工程文件格式细节归 [project-format.md](project-format.md)；源码目录与 CI 红线归 [windows-source-layout.md](windows-source-layout.md)。不双头维护同一规则。

---

## 1. 收口快照（`deep-probe` 五段快照）

### 1.1 目标重推
在 DogSC 个人 Fork（`Haijie-Lee/dogsc`）的 `notes` 分支上开发**独立的 Windows 版 DogSC 客户端**，以「尽可能完整复刻 Mac 版现有功能」为目标（可核销功能清单与平台降级边界见 [windows-feature-parity.md](windows-feature-parity.md)），不是阉割版或单一录屏小工具。工程文件沿用 `.dogscproject` 目录包与 `project.json` schema（v28）：**所有时间线与媒体引用均为包内相对路径的自包含工程包**在 Mac 与 Windows 间双向直接互通；含包外原地引用绝对路径的工程包跨端交付前按格式契约先打包收编（Collect）。复刻采用「里程碑推进 + 核心同名映射」，先把 Mac v0.4.5 功能面做出来，再按用户选择的里程碑跟进上游。

### 1.2 道层条款（价值排序/不可妥协项/失败的形状）
- **价值排序**：
  1. 核心画面质感与算法级复刻（自定义质感内核、屏幕 3D 透视、运动模糊、自动运镜轨迹）> 上层全栈统一编程语言；
  2. 上层 UI、交互与模型代码的开发效率、可维护性与长期可同步性 > 全代码机械照抄 Swift 写法；
  3. 完整桌面能力可用（任意路径读写、鼠标轨迹采集、本地 MCP、拉起外部 AI CLI）> 微软商店上架合规。
- **不可妥协项**：
  - 独立原生 GPU 渲染层执行翻译后的像素 shader；预览与导出共用同一渲染核心；
  - JSON 内路径一律 `/`；遵循双快照原子保存、`SaveRevision` 发布闸门与版本门控（未来版本拒绝覆盖写回）；
  - `pointer.jsonl` 不记录键盘文本；MCP 桥接只听 `127.0.0.1`、强制 Bearer Token 与 `TimelineRevision` 乐观锁；
  - 不改 `Package.swift`、Mac 版本号与发版文件；Windows 任何子目录不建 `AGENTS.md`；不引入 GPL/`libx265` 编码依赖。
- **失败的形状**：
  - 用现成滤镜拼凑导致 CRT/VHS/透视模糊等核心质感跟 Mac 一眼不同（违背 Q1）；
  - 预览与导出颜色不一致（典型根因：gamma 空间混做模糊/混合、预乘 alpha 规则不一、BT.601/BT.709 或 full/limited range YUV 矩阵错配）；
  - 2GB 显存下无约束堆叠 4K 多 pass 或在飞帧导致显存耗尽、设备丢失（device removed）或黑屏；
  - 旧 revision 的慢 autosave 晚完成覆盖新快照，或包移动后写入复活旧路径目录（持久化数据丢失）；
  - 采集用回调序号/墙钟替代原始 PTS、首帧对齐不管长期漂移，导致长录音画错位、运镜偏移或暂停拼接出错；
  - 导出用累计 Double 生成 PTS、分段跨 GOP 重排拼缝、AAC 二次编码丢尾部，导致成片帧数/时长错、拼缝花屏；
  - 机械照搬 Swift 结构把 C# 写成「翻译腔」（违背 Q3），或把编译产物、原生 DLL、`AGENTS.md`、`.dogscproject/` 提交进 Git。

### 1.3 开放决策点+方案选定记录
| 编号 | 决策域 | 选定结果（用户确认） | 明确排除项 |
|---|---|---|---|
| Q1 | 视觉质感保真 vs 渲染架构轻重 | **算法级高保真优先**：独立原生 GPU 渲染层复刻 `CIKernel` 公式、屏幕 3D 透视与运动模糊；上层 UI/交互/模型选高效易维护方案，不强求统一语言。 | 排除用现成系统/FFmpeg 滤镜拼凑导致质感像素逻辑不同。 |
| Q2 | 运行与分发形态 | **非打包（unpackaged）自包含 Win32 桌面应用优先**：本机自用为主、可小范围拷贝，不上微软商店、不套 MSIX 沙箱。 | 排除优先做 MSIX/商店沙箱；初期不强加代码签名/自动更新架构负担（预留接口）。 |
| Q3 | 与 Mac 上游的演进同步方式 | **里程碑复刻 + 同名映射可同步**：模型层、MCP 工具表、shader 与 Mac 源文件同名对应并记对齐 commit，靠上游 `git diff` 驱动里程碑同步；UI、线程、渲染宿主自由设计。 | 排除纯一次性无映射快照、全代码机械翻译腔镜像、写自动转译编译器。 |
| 环境确认 | .NET SDK | 用户确认并已核实 `.NET SDK 8.0.428` 位于 `C:\Program Files\dotnet\sdk`。 | — |

### 1.4 挂起项（带触发器）
| 挂起项 | 默认倾向 / 当前边界 | 重访触发器 |
|---|---|---|
| 界面文案 macOS 专属名词/快捷键提示的 Windows 改写 | 不改 Mac `.strings` 真源原文；由 `Windows/scripts/` 转换脚本做平台映射或生成覆盖表。 | 实现 UI 面板文案、接入本地化转换脚本时。 |
| 语音识别模型档位与下载体积（`small` vs `medium` 量化） | 默认推荐 `small` 量化模型先行，精度不足再切 `medium`。 | 核心录制→剪辑→导出打通、开始接字幕转写模块时由用户确认。 |
| 提词器实时跟读方案（WinRT 听写 vs Whisper 滑窗） | 倾向 WinRT `SpeechRecognizer` 连续听写做低延迟跟读，落稿用 Whisper 精修。 | 实现提词器模块时（先在本机 Win10 19043 实测中文 WinRT 听写可用性）。 |
| Display P3 广色域输入/输出 | 第一里程碑统一为 **linearSRGB 工作空间 + sRGB 输出（BT.709 primaries/matrix + sRGB transfer）**，P3 素材映射到 sRGB 工作空间。 | sRGB 链路三方对拍通过后，若需支持广色域录屏/输出再单独立项。 |
| Windows 11 下按进程单独录系统声 | Win10 19043 不支持按进程 loopback（降级为全系统 loopback）；代码预留接口与版本检测。 | 客户端运行环境升级到 build ≥20348 的 Windows 11 时开启分支。 |
| 导出 HEVC 选项 / ProRes 录制 / iOS 设备源 / 美颜跟踪 / Sparkle | 类别与 UI 降级提示见 [windows-feature-parity.md](windows-feature-parity.md)；编码只用 H.264（HEVC 导出只用系统 MFT，不用 `libx265`）。 | 各功能模块排期前或用户要求提升该功能 parity 类别时（升 WHAT 需用户确认）。 |

### 1.5 前提清单
- **Git 权限规则正主**：Git 提交、推送与 PR 的权限统一以根 `AGENTS.md` 为正主（日常代码与文档在 `notes` 分支正常 `git add`/`commit`；`git push`（含推送 `notes`）、`gh pr create` 与外发动作前须用户明确确认；当次用户另有明确指令时从其指令）。本文件不另加与根 `AGENTS.md` 冲突的限制。写实现代码前应先完成 §6 前置探针。
- **运行与构建环境事实（绑定当前状态，机器变更后重验）**：
  - 本机 OS：Windows 10 专业版 Build `19043`；CPU：AMD Ryzen 5 2600（6 核）；GPU：NVIDIA GTX 1050（**2GB 显存**，NVENC H.264/HEVC 8bit 编码，Pascal sm_61）；挂载向日葵与 GameViewer 虚拟显示适配器。
  - 工具链：VS 2022 BuildTools `17.14`（含 MSVC v143 `14.44`、`MSBuild.exe`，**无完整 VS IDE / XAML 设计器**）；Windows SDK `10.0.26100.0`；CMake `4.0.2`；WebView2 运行时 `159.0.4402.78`；`.NET SDK 8.0.428`（`C:\Program Files\dotnet\dotnet.exe`，旧终端会话 PATH 可能未刷新，构建脚本须显式补 PATH）。
  - 网络下载（NuGet、FFmpeg、模型）前确认网络/代理可用，并核对发布方 SHA-256。
- **许可证与合规前提**：DogSC 上游 MIT。第三方组件只用 MIT/BSD/Apache 或 **LGPL 动态链接**；FFmpeg 只用 **shared LGPL 构建**（严禁 `--enable-gpl`、`--enable-nonfree`、`libx265` 或静态链接）。
- **上游 CI 硬拒绝前提**：仓库任意层级不得跟踪 `AGENTS.md`（`notes` 已跟踪未改动的根 `AGENTS.md` 是唯一本地治理例外，绝不进 `pr/*` 或上游 PR）、`Tests/`（测试目录固定小写 `tests`）、`*.dogscproject/**`、`*.silkyproject/**`、`.env*`、密钥证书、`*.log` 等（完整清单见 [windows-source-layout.md](windows-source-layout.md) §4）。

---

## 2. 总体架构定案

### 2.1 总体路线
**C# / .NET 8 上层（WinUI 3 非打包自包含）+ 同进程 C++ Direct3D 11 原生渲染核心（`DogSC.Media.Native.dll`）+ WebView2 跑 HTML 动效/标题 + FFmpeg（仅 LGPL shared）解封装/解码/封装/AAC 编码 + 系统或硬件编码器出 H.264 MP4 + 本机 AI CLI 子进程 + `dogsc-mcp.exe` 复刻 MCP。**
被否路线与排除理由见 [ADR-0001](../adr/ADR-0001-windows-port-tech-stack.md) §3（纯 C# 一层到底、全 C++ UI、跨平台 UI 框架、D3D12 主合成后端等已被否决，不重复论证）。

### 2.2 分层结构图

```text
┌─ DogSC.exe（WinUI 3，非打包自包含 Win32 进程，C# net8.0-windows10.0.19041.0）──────────────────┐
│  App（src/App）：窗口/编辑器/时间线交互/Inspector/录制条/设置/首次选盘引导                      │
│    ↕ 强类型 C# 调用                                                                           │
│  Project（src/Project）            Media C# 管理（src/Media）        Mcp 桥接宿主（src/Mcp）   │
│  工程包/原子保存/SaveRevision 闸门  帧调度/FFmpeg解码/导出/缓存       HttpListener + Token       │
│    ↕ 读写 Core 模型                ↕ 调用原生渲染（纯 C ABI）         ↕ 内部命令派发            │
│  Core（src/Core，C# net8.0 纯类库，同名镜像 RecorderCore）                                       │
│  project.json 模型 / 时间线 / 自动运镜 / UuidCodec / 模型校验                                    │
│    ↕ LibraryImport（纯 C ABI，传整数句柄）                                                      │
│  ┌─ DogSC.Media.Native.dll（C++17，MSVC v143，同进程 DLL）──────────────────────────────────┐  │
│  │ 唯一 ID3D11Device（immediate context 单所有者线程）；图层透视绘制 + CIKernel→HLSL Pass     │  │
│  │ CICompat.hlsli + RenderDomain；纹理池槽位 fence + 三项显存预算；预览/导出共用帧合成器      │  │
│  └──────────────────────────────────────────────────────────────────────────────────────────┘  │
│  HtmlMotion（src/HtmlMotion，C# + WebView2）：离屏 WebView2 + seek 协议 + 外部预渲染帧缓存      │
└────────────────────────────────────────────────────────────────────────────────────────────────┘

独立进程：
- dogsc-mcp.exe（C# .NET 8 自包含单文件控制台）：stdio MCP ↔ 127.0.0.1 HTTP 桥接（对齐 Mac dogsc-mcp）
- 外部 AI CLI（codex / claude / agy）：由 App 拉起子进程，注入 dogsc-mcp.exe 与 Agent 提示词文档
```

---

## 3. 七项关键选型决策与不变量

### 3.1 决策 1：语言分层与 C# ↔ C++ 互操作
- **定案**：上层 C#/.NET 8（纯逻辑 `Core` 用 `net8.0`；涉及 WinRT/Win32 的层用 `net8.0-windows10.0.19041.0`）；下层原生渲染核心为 C++17 独立 DLL `DogSC.Media.Native.dll`（MSVC v143；CRT 优先 `/MT` 静态链接，前提是严格只暴露纯 C ABI、不跨边界传递堆分配内存或 C++ 对象）。
- **互操作规则**：`extern "C"` 导出函数 + 不透明整数句柄 `uint64_t` + 显式错误码 + 线程局部错误消息缓冲；C# 用 `LibraryImport` 源生成绑定。所有导出函数内部 `try/catch (...)` 兜底转错误码，**C++ 异常绝不跨边界抛出**；对象通过显式 `Create/Destroy` 函数配对释放，禁止混用两语言堆分配器。
- **排除项**：不用 C++/CLI，不以 WinRT 组件作内部边界。
- **承重前提**：C++ 导出集中在单一 `native_api.h`，C# 集中在 `NativeMethods.cs` 配对声明（互相注明配对），启动 Smoke Test 校验关键入口可解析。

### 3.2 决策 2：UI 框架 —— WinUI 3（非打包自包含），WPF 为明确退路
- **定案参数**：`TargetFramework = net8.0-windows10.0.19041.0`、`UseWinUI = true`、`WindowsPackageType = None`（非打包）、`WindowsAppSDKSelfContained = true`、`SelfContained = true`（.NET 8 运行时随应用目录自带）。NuGet 引用稳定版 `Microsoft.WindowsAppSDK`（首次建工程时在 1.6/1.7 稳定线实测选定并锁定具体小版本）。
- **理由**：`SwapChainPanel` 经 `ISwapChainPanelNative` 绑定 C++ 的 `IDXGISwapChain`，D3D11 画面经 DWM 直接上屏，避免 WPF `D3DImage` 的表面拷贝开销；Fluent XAML 贴近晴空（SkyInk）设计（色 token 遵循 `docs/design-system.md`）；`net8.0-windows10.0.19041.0` 内置 WinRT 投影可直接调 WGC。代价是 BuildTools 无 GUI 设计器（手写 XAML），构建用 BuildTools `MSBuild.exe`。
- **失效退路**：探针 3 若证实命令行 WinUI 3 编译不稳定或 `SwapChainPanel` 黑屏闪烁不可解，切换为 **WPF + `HwndHost`**（内嵌原生渲染 HWND 呈现 C++ SwapChain，接受并规避 airspace 遮挡），只改 `src/App/` 外壳，`Core`/`Project`/`Native` 不动（重审条件见 ADR-0001 §4）。

### 3.3 决策 3：原生渲染核心 —— C++ D3D11 + HLSL + `CICompat.hlsli`

#### A. GPU 执行线程所有权与在飞资源契约（硬不变量）
- **immediate context 与 Present 单所有者**：同一进程只用一个 `ID3D11Device`，但 `ID3D11DeviceContext`（immediate context）非线程安全。immediate context 的全部绘制命令与 SwapChain `Present` 必须归**唯一渲染所有者线程**（或全部经同一互斥锁串行保护，第一里程碑固定采用「单一渲染所有者线程 + 工作队列投递」模型）。WGC 回调、解码、导出后台线程不得直接并发调用 immediate context；若用 deferred context 并行录制 command list，command list 只能在所有者线程提交执行。
- **句柄所有权与生命周期**：`TextureHandle` 的引用计数线程安全，API 上区分三种角色：`borrowed`（只在单次调用期间有效，不得跨帧缓存）、`owned`（调用方持有引用，C# 侧用 `SafeHandle`/`IDisposable` 保证异常路径确定性释放）与 `lease`（纹理池槽位租约，**释放租约仅提交归还申请，待绑定该槽位的 GPU 完成原语确认后槽位才转为可分配空闲状态**）。池与跨层引用计数只管理对象存活，**不代表 GPU 已完成对该纹理的读取**。
- **GPU 完成同步与纹理池复用**：每个纹理池槽位绑定 GPU 完成同步原语（`ID3D11Query` event query 或 fence），只有查询确认 GPU 已消费完毕后槽位才能回池并分配给新 Pass 覆写；未确认完成的槽位不得回池。
- **回读 staging 与有界背压队列**：回读使用固定数量的 staging 槽位（默认 3 个槽位），每槽位同样带完成状态；`Map` 使用 `D3D11_MAP_FLAG_DO_NOT_WAIT`，若返回 `DXGI_ERROR_WAS_STILL_DRAWING` 则跳过本轮延后重试，**不阻塞渲染线程**。送编码器输入队列设固定容量上限（默认 4 帧），满时对上游抓帧/解码施加背压暂停，禁止无界排队吃光内存/显存。
- **三项联合资源预算**（取代单一池预算）：① 中间渲染纹理池预算（默认上限 500 MB，探针 2 后校准）；② 全进程 GPU 驻留预算（覆盖中间池 + WGC 表面 + 解码帧缓存 + SwapChain 缓冲 + WebView2 帧 + 在飞 RT/staging，按 DXGI 纹理实际字节估算并监控）；③ 最大在飞帧数（预览、导出、编码回读分别设独立在飞帧上限）。
- **设备丢失（Device Lost）恢复**：遇到 `DXGI_ERROR_DEVICE_REMOVED` 或 `DXGI_ERROR_DEVICE_RESET` 时，立即让所有持有者失效并停止使用旧 `TextureHandle`、清空纹理池、销毁旧交换链，重建 `ID3D11Device`、新交换链与纹理池并重启 WGC 会话；在途导出任务若遇设备丢失直接标记失败并删除未完成的临时输出，绝不带着坏设备继续拼出半损坏成片。

#### B. 渲染域与 `CICompat` 坐标模型（修正「只看单 extent」缺陷）
- **原生原语**：D3D11（Feature Level 11_0，HLSL `ps_5_0`）下实现三类原语：① 图层四边形透视绘制（支持 3×3 透视投影/单应矩阵，3D 透视卡与边框遮罩按原生卡片坐标先合成后做一次 warp）；② 纹理到纹理像素后处理 Pass；③ 纹理池与显存账本。不引入大型 3D 引擎，不以 D3D12/Vulkan 作合成主后端。
- **RenderDomain 数据结构**：每个 Pass 不只有一个 `extent`，而必须显式携带以下六项：
  1. `sourceExtent`：各源图像在 CI 逻辑坐标系下的有效域（支持非零原点、负原点；来源可以是零尺寸外的任意有限矩形）；
  2. `nativeExtent`：原始录屏/素材像素所在的参考域；
  3. `canvasExtent`：当前合成画布逻辑域；
  4. `outputExtent`（即 `target`）：本次 Pass 要渲染输出的目标矩形（**允许 `minX != 0`、`minY != 0`、负原点与非整数边界 integral 化后的矩形**）；
  5. `edgeMode`：边界外采样模式（`transparent` 返回透明零值，或 `clamp` 钳制到 `sourceExtent` 边缘像素——对应 Mac 的 `.clampedToExtent()` 语义）；
  6. `sourceToTexture`：把 CI 全局逻辑坐标映射到源纹理像素坐标（UV）的完整变换矩阵（编码源 `extent` 偏移、缩放与 Y 翻转）。
- **`destCoord()` 公式（含目标原点偏移，固定无选项）**：第一里程碑所有离屏 Pass 与预览 Pass 统一使用覆盖整张目标纹理的整幅 viewport（`TopLeft = (0,0)`，不使用非零原点 viewport，因此固定 `viewportTopLeftXY = float2(0,0)`；如未来确需非零 viewport 必须显式传入 `viewportTopLeftXY` 常量参数，不得借用偏移量隐含处理）。像素着色器坐标输入**只准使用系统语义 `SV_Position`**（禁用自定义插值 `inputPos` 与之混用），`CICompat.hlsli` 固定公式为：
  - `local = svpos.xy - viewportTopLeftXY`（**固定偏移常量 `halfPixelOffset = 0`，严禁再减 `0.5`**——因为 HLSL `SV_Position` 本身已经是像素中心坐标，标准整幅 viewport 下左上角像素的 `SV_Position` 为 `(0.5, 0.5)`）；
  - `dest.x = target.minX + local.x`，`dest.y = target.maxY - local.y`（其中 `target.maxY = target.minY + target.height`）；
  - **左上角像素锁定示例**：整幅 viewport 下左上角像素 `svpos = (0.5, 0.5)` → `dest = (target.minX + 0.5, target.maxY - 0.5)`（若 `target` 从 0 开始则为 `(0.5, target.height - 0.5)`）；探针 1 用非对称已知测试图验证该公式与 Mac 对拍无整像素偏移，**测试的作用是验证公式实现无误，绝不允许把 `halfPixelOffset` 当在 0 与 0.5 之间自由调节的参数**；
  - 不使用纹理局部高度 `textureHeight` 代替 `target.maxY`（非零原点纹理如 `ContinuousCornerMask` 的 `rect.insetBy(dx:-1, dy:-1).integral` 直接依赖目标 `minY/maxY`）。
- **ROI 与无限域处理**：Mac `ScreenOpticsRenderer` 的 `roiCallback` 会扩大输入采样域。本方案**不做隐式 CoreImage ROI 图优化，但每个 Pass 必须显式计算有限输入闭包**：根据 `outputExtent` 和 shader 的采样外扩参数（如运动模糊 `cap`、模糊 sigma 半径）计算出输入需要的有限矩形域并物化为有限纹理（或取与已有源域的交集并按 `edgeMode` 处理域外像素）；**严禁把 `CIImage(color:)` 纯色等无限域图像当作「无限尺寸纹理」或直接把无限 extent 传给纹理分配器**——无限域源只能在有限 `outputExtent` 内程序化绘制或物化为有限尺寸纯色纹理。
- **原生单次透视采样不降级铁律**：低分辨率预览**只允许**降低 `canvas` 合成显示尺寸和最终输出预览 pass 的尺寸；在「原始录屏像素（`nativeExtent`）→ 原生分辨率圆角遮罩 → 最终一次透视变换（perspective pass）」这条路径上，源纹理与透视输入保持原生录制分辨率，**禁止为了省显存把原始录屏像素先压到预览画布显示尺寸再做透视**（对应 Mac `SharedFrameRenderer` 原生单次透视设计，防文字二次采样发虚）。导出在完整原生分辨率执行全链。
- **同名镜像与文件注释头**：按 `SharedFrameRenderer`、`SharedFrameBackgroundRenderer`、`SharedFrameChromeRenderer`、`SharedFrameOverlayRenderer`、`SharedFrameCursorRenderer` 图层顺序与 `ScreenOpticsRenderer` 函数建立同名 C++ 文件/渲染器，Swift 的 `CIImage` 变量映射为携带上述 RenderDomain 的纹理引用结构；每个翻译 shader 文件头注释写 `// Source: <Mac相对路径> @ <alignedCommit>`（写该文件自身对齐的 commit，来自 `source-map.json`）。

#### C. 线性工作空间、预乘 Alpha 与 DXGI 格式规则
- **对齐 Mac `CoreImageFrameColorProfile` 与 Pass 间预乘边界**：Mac 使用 `workingColorSpace = linearSRGB`、`outputColorSpace = sRGB`。工作空间固定线性 sRGB（linearSRGB）光空间，sRGB 非线性 transfer（gamma/EOTF）只发生在「输入解码边界」与「最终输出边界」，**严禁在 gamma 编码后的 8-bit sRGB 数值上直接做混合或模糊**。**alpha 预乘规则严格区分「Pass 之间」与「shader 内部」**：
  - **Pass 之间与图层间混合**：Pass 间传递的纹理与图层间 alpha 混合采用**线性光预乘 alpha（premultiplied linear alpha）**，图层混合状态固定 `SrcBlend = D3D11_BLEND_ONE`、`DestBlend = D3D11_BLEND_INV_SRC_ALPHA`；
  - **shader 内部数学（必须逐式复刻 Mac，严禁全局化简）**：Mac 的多个 `CIKernel` 在内部**显式先解预乘再计算最后重新预乘**（源码实证：`ScreenOpticsRenderer.swift` 的 `readColor`/`screenLook` 使用 `val.rgb / max(val.a, 0.0001)` 与 `orig.rgb / max(orig.a, 0.0001)` 算颜色、最后 `rgb * orig.a`；`SharedFrameRenderer.swift` 的 `lensComposite` 用 `filtered.rgb * (original.a / max(filtered.a, 0.00001))` 做 alpha 归一化）。**翻译 `CIKernel` 时必须原样保留源码里的 `/ max(a, eps)` 解预乘与乘回 alpha 步骤，严禁以「全链预乘」为由删除或化简这些运算**；
- **最终输出 RT 的 Alpha 形态契约（消除预乘 sRGB 非线性歧义）**：视频导出与常规预览最终合成**固定为「不透明最终合成（final opaque composite，对齐 Mac `DirectExportPipeline` 注释语义）」**：
  - 在输出到 `R8G8B8A8_UNORM` RT 的最后编码 pass 中，图层全部合成到**不透明背景底色**之上并**强制输出 `alpha = 1`**（此时像素 RGB 已不再依赖 alpha 预乘关系），随后执行 `rgbOut = linearToSrgb(rgbLinearOpaque)`，再写入非 sRGB 硬件转换的 `R8G8B8A8_UNORM` RT（本里程碑固定采用 shader 内显式 `linearToSrgb` 到普通 `_UNORM` RT 这唯一一种路径，不再使用 `_UNORM_SRGB` RTV 硬件自动转换）；
  - 这样只对已不透明（`alpha=1`）的像素做 transfer，`OETF(a·C)` 歧义自然消除。**若未来内部功能确需输出带透明通道的 sRGB 纹理**，契约固定其预乘 sRGB 编码公式为 `premulSrgb = (a > 0.0001 ? linearToSrgb(rgbLinear / a) : float3(0,0,0)) * a`（先除 alpha 回到非预乘线性 → 转 sRGB → 乘回 alpha），并在接口元数据显式声明 `Encoding = "premultiplied-srgb"`，禁止把直接对预乘 RGB 做 OETF 的格式冒充标准预乘 sRGB 传给其它消费者。
- **DXGI 纹理格式与视图约定（防双重 gamma）**：
  - 8-bit sRGB 编码的外部图像/导入位图上传为 `DXGI_FORMAT_R8G8B8A8_UNORM` 纹理，采样时绑定 **`_UNORM_SRGB` 的 SRV**（由 GPU 硬件自动完成 sRGB→linear 解码），**此时 shader 内不得再手写一次 sRGB→linear 公式**；若某 kernel 需要拿到非线性 sRGB 值（按 Mac 源码非线性输入语义），则绑定非 `_SRGB` 的 `_UNORM` 视图并在文件头标明该 kernel 输入色彩域，同一输入不得两边混绑；
  - 中间线性 Pass 纹理默认使用 **`DXGI_FORMAT_R16G16B16A16_FLOAT`（FP16 线性浮点）**（防 8-bit 线性空间暗部色带，显存为 FP32 一半），SRV 用普通非 sRGB 视图（采样不触发转换）；
  - 最终输出统一走上面「不透明合成 alpha=1 → shader 显式 `linearToSrgb` → `R8G8B8A8_UNORM` RT」单一路径。
- **straight-alpha 输入转线性预乘**：外部 straight-alpha 位图（若未走 `_SRGB` SRV 自动解码路径）转换公式固定为 `premulLinearRGB = srgbToLinear(straightSRGB) * alpha`（先对未乘 alpha 的 R/G/B 做 sRGB EOTF 转线性，再乘 alpha；**alpha 通道本身永不经过 sRGB gamma/EOTF 曲线**，严禁先乘非线性 RGB 再转线性的反向顺序）。预览与导出共用同一色彩转换函数。
- **承重前提与失效退路**：`CICompat` 坐标、边界模式与线性色彩在探针 1 中像素对拍达标（阈值预注册见 §6）；若个别 Pass 显存超限，优先缩减同时驻留的并发 Pass 数，**不得破坏原生单次透视源分辨率约束**。

### 3.4 决策 4：媒体解码、编码、色彩与导出拼接不变量
- **解封装与解码（FFmpeg 仅 LGPL shared）**：用 FFmpeg（`avformat`/`avcodec`/`avutil`/`swscale`/`swresample`）解码 HEVC `.mp4`、ProRes `.mov` 及常见外部素材（含原生 HEVC 解码器），不用 Windows Media Foundation 默认解码器兜底格式。
  - **构建与许可**：锁定固定版本，下载/构建 **shared、非 GPL、非 nonfree、无外部 `libx265`** 的 LGPL 包并核对 SHA-256，DLL 动态链接并随附许可证文本。
  - **C# 绑定**：自维护精简 `LibraryImport` 函数声明（约 40~60 个用到的 C API，放 `src/Media/FFmpeg/`），**不用 `FFmpeg.AutoGen`**；FFmpeg 结构体字段通过官方 accessor 或收口在单一原生/C# 兼容封装里访问，不散落结构体偏移假设。
  - **开发期与发布期加载目录分离（防小范围拷贝失效）**：下载物在开发期放 `Windows/artifacts/vendor/ffmpeg/`（gitignored）；构建/发布脚本把固定版本 DLL 与 LICENSE 复制进应用发布目录下的固定子目录（`<AppDir>/ffmpeg/`）。运行时只从 `AppContext.BaseDirectory` 下的该目录**按完整路径显式加载**（用 `LoadLibraryEx` + `LOAD_WITH_ALTERED_SEARCH_PATH` 或显式预载依赖，禁从当前工作目录搜索 DLL），不得以 `artifacts/vendor` 作为发布期运行依赖。
- **媒体色彩元数据与转换契约（防偏色）**：
  - 每个输入视频解码后必须读取并传递色彩描述：`color_primaries`、`color_trc`（transfer）、`colorspace`（YCbCr matrix，BT.601 vs BT.709）、`color_range`（limited TV 16~235 vs full PC 0~255）；解码到线性 RGB 时按实际 matrix 与 range 显式做 YUV→RGB 转换，再按 transfer 转到 linearSRGB 工作空间（SDR BT.709 视频 gamma 2.2/BT.1886 或 sRGB 曲线差异按 Mac 解码表现对拍校准，第一里程碑统一映射到 linearSRGB 工作域）。
  - 元数据缺失（unknown）时采用经 Mac 对拍确认的默认规则（初始默认：BT.709 matrix + limited range，HD 分辨率仍按 BT.709，SD 分辨率对拍确认是否 BT.601，规则写死在单一 `VideoColorDefaults` 常量表）。
  - 软件/自管 YUV→RGB 与 RGB→YUV 转换优先由我们自己的 D3D11 转换 Pass 显式完成（矩阵、range 参数全受控），**不让 MFT 编码器内部用默认未知矩阵隐式做 BGRA→YUV**（若把 RGB 喂给 MFT 编码，必须先验证该 MFT 的转换矩阵设置接口或实测输出元数据与解码颜色符合契约）。
  - **首发输出颜色规格固定**（对齐 `CoreImageFrameColorProfile.avVideoColorProperties`）：**8-bit、4:2:0、limited（TV）range，primaries = BT.709（`AVVideoColorPrimaries_ITU_R_709_2`），YCbCr matrix = BT.709（`AVVideoYCbCrMatrix_ITU_R_709_2`），transfer = sRGB（`kCVImageBufferTransferFunction_sRGB`）**。预览、导出编码前、导出文件再解码后必须颜色一致。
- **编码输出路径与默认选择门槛**：
  - 默认 **H.264 `.mp4`**；编码层定义统一接口，候选为 **Windows Media Foundation H.264 Encoder MFT** 与 **FFmpeg `h264_nvenc`**。**默认编码器不得在纸面预先锁死**：必须在 **§6 探针 6** 中对两条路径实测通过后，把胜出的默认项连同实测结果原地回填本节与 `source-map`/parity 账本。
  - 绝不集成 `libx265`（HEVC 导出见挂起项）。编码失败/硬编不可用时的回退优先用系统 Media Foundation 软件/通用编码器，**不默认引入 GPL `libx264`**（若未来确需重审 GPL 编码，先过 ADR-0001 重审条件）。
  - **喂帧路径**：第一版采用有界队列 + 多槽位（默认 3 槽）staging `DO_NOT_WAIT` 异步回读（带 §3.3 的 fence 与在飞帧上限，术语统一称「多槽异步回读」），跑通后再优化 D3D11 纹理直喂编码器零拷贝。
- **导出时间与拼接不变量（对齐 Mac `OutputFrameSchedule`、`ParallelVideoExport`、`DirectExportPipeline`、`PreparedMovieIndex`）**：
  1. **90 kHz 整数帧网格与 `frameCount` 精确公式**：`presentationTimescale = 90000`（90 kHz），`ticksPerFrame = 90000 / frameRate`（`OutputFrameRate` 当前稳定录制/导出档为 `fps30=30`、`fps60=60`，90/120 为旧工程解码兼容枚举，均整除 90000）；帧计划为 **end-exclusive**：帧 `n` 存在当且仅当 `0 <= n < frameCount`，第 `n` 帧精确呈现时间 `PTS_ticks(n) = n * ticksPerFrame`（整数运算，**严禁用累计 Double 帧间隔累加生成封装 PTS/DTS**）。`frameCount` 必须按 Mac `OutputFrameSchedule` 同名 `firstFrameIndex(atOrAfter:)` 公式计算，不得随意四舍五入：令 `scaled = duration * rate`（Double）、`nearest = roundAwayFromZero(scaled)`，若 `abs(scaled - nearest) <= 4 * max(ulp(scaled), ulp(nearest))`（仅吸收二进制浮点表示误差，不吞真实尾帧）则 `count = nearest`，否则 `count = ceil(scaled)`；例：`duration=10.5, rate=30` → `scaled=315.0` 精确整数 → `frameCount=315`（整帧边界对齐）；`duration=5.256, rate=60` → `scaled=315.36` → `frameCount=316`。
  2. **非帧对齐结尾与 authored duration**：若工程输出结束点不落在帧网格整数点上，按 Mac `DirectExportPipeline` 调用编码器会话结束接口（等价 `endSession(atSourceTime:)`）声明精确源结束时间；最终容器时长按 authored end（时间线精确结束时刻）通过封装层 edit list/样本裁剪对齐，**不能多吐出最后一整帧把成片拉长**。
  3. **分段只切全局帧网格、closed GOP 与全局 `decodeLead` 时间重基算法**（源码依据 [PreparedVideoReader.swift](../../Sources/DogSCApp/Export/PreparedVideoReader.swift) 与 [ParallelVideoExport.swift](../../Sources/DogSCApp/Export/ParallelVideoExport.swift)）：
     - 切点必须是全局整数帧号 `n`（优先选既有剪辑点）；每段独立编码、封闭 GOP 内部参考链不引用段外帧；**每段解码序的第一个样本必须是 sync/IDR 关键帧**（`notSync != true`）。
     - **合并前硬性校验（不通过整次拒绝拼接）**：各段 `span.firstFrame` 首尾严格相接无洞无重叠、最终覆盖总帧数精确等于 `schedule.frameCount`；各段文件完整可读；所有段的视频 `formatDescription` **完全相同**（`CMFormatDescriptionEqual` 等价，编码尺寸/profile/参数描述不一致禁止直接拼接）；段内样本 `decodeTimeStamp` **严格递增**；段内相对 PTS 换算 90kHz 后精确落在 `ticksPerFrame` 网格上（`localTicks % ticksPerFrame == 0`），`position = localTicks / ticksPerFrame` 在本段范围内且不重复（`seen[position]` 校验）。
     - **统一预扫描计算全片共享 `decodeLead`**（严禁逐段各自清零 DTS）：先扫描全部段的样本表（不读压缩负载），对每个样本 `frame`（按解码序从 0 递增）令段起点偏移 `offset = storedFirstFrame`、段内相对呈现时间 `pts = samplePTS - firstInSegment`、理论解码网格时间 `decode = (offset + frame) * ticksPerFrame`（90kHz timescale），更新全片唯一 **`decodeLead = max(decodeLead, decode - pts)`**，最后统一换算到 `presentationTimescale = 90000`。
     - **重基输出 PTS/DTS 后再封装**：对每段按解码序读取的第 `received` 个样本（`received` 为本段计数器，**每开始新段重置为 0**），取 `position` 与 `span.firstFrame`，重写 `outPts = (span.firstFrame + position) * ticksPerFrame`、`outDts = (span.firstFrame + received) * ticksPerFrame - decodeLead`，并强制校验 **`outDts <= outPts`**；样本时长固定 `ticksPerFrame`（90kHz）。这样所有段共享一个连续解码时钟，既保留 closed GOP 呈现顺序，又避免切点重复 DTS 或负 DTS 错位（**禁止直接拼接原始段 PTS/DTS，禁止每段把 DTS 从 0 重新起算**）。
  4. **音频 48 kHz 网格、priming 与尾部保留**：音频统一以 **48000 Hz 整数样本网格**组织（对齐 Mac `DirectExportPipeline` 把 AAC movie timescale 设为 `48000` 以保留尾部的做法），前导/内部静音与部分首 buffer 按时间线精确补齐；已缓存编码好的 AAC 段**不重新解码再编码**（避免叠加第二次 AAC priming 静音间隔和二次有损代际），通过封装层 edit list 精确裁切保留样本级尾部；成片封装时音频总时长裁切到视频/authored 结束点，避免末尾多出声画尾音。
  5. **VFR 源帧选择、保持与随机 seek 规则**（源码依据 [ExportMediaReaders.swift](../../Sources/DogSCApp/Export/ExportMediaReaders.swift) 的 `ExportTimelineVideoReader.frame`）：WGC/录屏源为 VFR（静态画面可长时间无新样本），导出在 CFR 帧网格时间点 `outputTime` 对每段 slice 取源帧时必须执行以下规则：
     - 源目标时间映射：`target = sourceStart + max(outputTime - slice.outputStart, 0) * sourceScale`；切片切换（`sliceID` 或 `sliceOutputStart` 变化）或随机 seek 时必须重新定位底层 reader 并重置 `currentBuffer`/`nextSample`/`leadingHeldBuffer`/`reachedEnd` 状态，**绝不跨 slice 或跨 `sourceID` 复用上一片段遗留帧**；
     - **解码预滚样本过滤**：从解码器读入的样本若原始 PTS `< sourceStart`（源内裁切起点之前），**不作为正式序列帧消费**，仅当它跨越裁切起点（`sampleStart + sampleDuration > sourceStart`）时把它暂存为 `leadingHeldBuffer` 与 `leadingHeldTime` 候选并继续读下一个；`sampleOutputPTS >= sourceEnd`（容差 `1e-9` 秒）的样本丢弃并标记到达源末尾（`reachedEnd`）；
     - **保持当前帧（hold last frame）**：只要 `nextSample` 的 `outputPresentationTimeStamp <= target + 1e-9` 就持续把它写入 `currentBuffer` 并预读下一个样本；当 `currentBuffer != nil`（已进入片段有效帧区），后续任何时间空档（静态画面无新 VFR 帧）一律**保持该 `currentBuffer` 返回，绝不取用晚于 `target` 的未来帧**；
     - **首帧前空档与兜底**：只有当 `currentBuffer == nil`（目标时刻在片段首个正式样本之前、尚未取到任何正式样本）且仍有预读的 `nextSample` 时，才取该紧邻首个样本作首帧预填充并前移游标；若 `currentBuffer` 为空且无 `nextSample`（如到达源尾），回落返回 `leadingHeldBuffer`（跨裁切点兜底帧），两者皆无才按空媒体占位处理（禁止输出未初始化黑纹理）；
     - **一致性不变量**：同一目标 `outputTime` 通过顺序播放取帧与通过随机 seek 后取帧，所选源样本与像素必须一致（随机 seek 定位后同样遵循上述消费规则，而不是直接取第一个 ≥ target 的帧）。
- **预渲染与编码缓存有效性（对齐 `PreparedVideoVault` / `PreparedVideoFingerprint`）**：
  - 缓存键（指纹）必须包含：管线/指纹格式版本号 `digestVersion`、**渲染器与 shader 版本（或全部相关 shader 内容哈希）、色彩契约版本（工作空间/输出规格标识）**、输入源文件版本与内容/元数据指纹（含主素材与麦克风素材版本）、输出尺寸、帧率、时间线片段区间/缩放/位置参数、时间线编辑参数与音频增益/静音参数；
  - 缓存只发布**完整写完、经可解码与样本表/时长完整性校验通过、发布后不可变（immutable）**的文件；写入先写私有临时文件，全部成功后原子改名为正式缓存条目（对齐 `PreparedVideoVault` 只发布完成不可变缓存的原则）；**失败、取消、设备丢失中断或版本号不匹配的代际绝不发布、绝不被命中**，磁盘清理只删未发布临时项或已判定过期的不可变项。
- **承重前提与失效退路**：FFmpeg LGPL 包能解码实测 HEVC/ProRes；探针 6 至少有一条候选编码路径完整通过帧网格/GOP/色彩/音频尾部契约才能进入正式导出开发；若某段拼接校验失败，该导出任务整次失败重算对应段，不做强行拼接。

### 3.5 决策 5：屏幕、系统声与指针采集 —— 时钟、容器归属与排除浮窗
- **画面采集**：Windows Graphics Capture（WGC），通过 `.NET` WinRT 投影调用，经 `IDirect3DDxgiInterfaceAccess` 取 `ID3D11Texture2D*` 送入同一 D3D11 Device 渲染合成，**帧 Surface 的生命周期由 C++ 纹理池租约接管至 GPU 消费完成后再释放给 WGC 池**（不在回调返回时立刻释放仍被 GPU 引用的帧）。
- **统一采集时钟域（三路同钟）**：WGC 帧时间戳、WASAPI 音频设备采样位置与 `WH_MOUSE_LL` 事件时间**全部显式换算到同一个单调 QPC（`QueryPerformanceCounter`）host 时钟域**：
  - WGC 用帧自带 `SystemRelativeTime`（QPC 时钟域）作为原始 PTS，不用「回调到达时刻」代替（回调可能排队延迟）；
  - WASAPI 用 `IAudioCaptureClient::GetBuffer` 直接返回的关联时间戳参数（`devicePosition` 设备采样位置与 **`qpcPosition` 关联 QPC 时间**）作为每个音频 packet 的时间锚点——**注意 `GetBuffer` 的 `qpcPosition` 单位是 100 纳秒（100ns ticks）而非原始 QPC 硬件 tick**，换算秒必须 `seconds = qpcPosition / 10_000_000.0`（或换算成原始 QPC tick 时乘 `Frequency / 10^7`），严禁直接当 QPC tick 用；若回退用 `IAudioClock::GetPosition` 必须读取其返回的关联 QPC 值（而非另调非同时刻时钟）并处理 `S_FALSE` 低精度告警。每个 packet 的 `flags` 必须检查 `AUDCLNT_BUFFERFLAGS_DATA_DISCONTINUITY`（数据不连续：静默丢段/设备切换，记录 discontinuity 并按显式静音补齐或截断段处理，不把两段无标记直拼造成时序重叠）与 `AUDCLNT_BUFFERFLAGS_TIMESTAMP_ERROR`（时间戳不可信：标记该包时间戳无效，退回用上一有效 packet 时间按样本帧数推算并记诊断日志）；
  - 鼠标钩子**固定时间方案（删除不存在的 Raw Input 时间戳备选）**：`MSLLHOOKSTRUCT.time` 是系统消息 tick（毫秒，非 QPC），`RAWMOUSE` 结构本身**不含时间戳**（禁止引用 Raw Input 时间戳）。本契约固定采用：**以 `MSLLHOOKSTRUCT.time` 消息时间作为事件发生时刻的基准，校准到统一 QPC 域**（维护 `(tick32 → QPC)` 偏移映射：以非拥塞期 `GetMessageTime()` 与 `QueryPerformanceCounter` 配对采样求偏移，事件换算 `eventQpc ≈ eventMsgQpcBase + (uint32)(msgTick - baseMsgTick) * Frequency / 1000`，处理 32 位毫秒约 49.7 天回绕时用无符号模 2^32 差分）；同时记录钩子回调实际执行的 QPC 计算队列延迟 `queueDelay = callbackQpc - eventQpc`（仅当队列延迟超过阈值记诊断并用于质量监控，不把晚到的回调 QPC 直接当事件发生时刻）。
  - 三路均**保留原始 PTS**，严禁用回调序号 × 固定帧间隔或 `DateTime.Now` 墙钟（会跳变/步进粗）伪造时间戳。
- **首帧共同 epoch 与对齐字段写入**（对齐 Mac `ScreenRecorder` 与 `ProjectMediaReference`）：
  - 以采集到的**首个完整视频帧的 QPC host 时间**建立共同时间原点（对齐 `firstFrameStartedAtHostTime`），工程时间 `t = hostTime - firstFrameHostTime - accumulatedPauseDuration`；
  - **声画预滚（pre-roll）raw lead、定稿重叠区裁切与字段分工**：区分**采集期暂态 rawOffset** 与 **定稿容器重叠区**：
    - 采集期系统声暂录文件的起点在视频时钟上的偏移为 `rawOffset = audio.startOnVideoClock - videoStartedAtHostTime`（可正可负）。**`media.screen` 持久化引用只表达主视频/主源语义，严禁把系统声 rawOffset 或 lead 写进 `media.screen.startOffset` / `media.screen.sourceStartTime` / `sourceTimeScale`**（否则主视频被错误裁切），也不得另造 manifest 字段。
    - **定稿 MP4 重叠区裁切规则（源码依据 [NativeScreenRecording.swift](../../Sources/DogSCApp/Capture/NativeScreenRecording.swift) 的 `insertAlignedSystemAudio`）**：Mac 在最终封装 `screen.mp4` 时**并不保留首帧前多录的预滚音频，而是裁到音视频共同重叠区**——计算 `audioStartsAfterVideo = max(rawOffset, 0)`（音频晚开始的延迟）、`audioSourceStart = max(-rawOffset, 0)`（音频早开始的源内裁切起点）、`maximumDuration = min(max(videoDuration - audioStartsAfterVideo, 0), max(audioDuration - audioSourceStart, 0))`（若 `maximumDuration <= 0` 抛错：音视频时间范围无重叠）。然后从源音频 `sourceStart = audioSourceStart`（按 48,000 timescale 表示时间）截取 `maximumDuration` 秒，插入目标音轨的 `destinationStart = audioStartsAfterVideo` 处；**首帧前多录段与超出视频长度的尾段均不写入定稿 MP4 音轨**。封装时用容器音轨段起始时间与 edit list 使支持 edit list 的读取器读出的 `audioRange` 对应此插入区间（晚开始场景 `audioRange.start` 相对视频起点的关系准确体现 `destinationStart`）。
    - **placement 运行时派生规则**（源码依据 [TimelineMediaPlan.swift](../../Sources/RecorderCore/TimelineMediaPlan.swift)）：Mac 在构建系统声 placement 时现场新建内存 `ProjectMediaReference`（不读 `manifest.screen` 的上述字段）：基于定稿 MP4 读出的容器音轨范围 `audioRange` 与视频范围 `videoRange`，`sharedStart = max(audioRange.start, videoRange.start)`，系统声 placement 的 `startOffset = max(audioRange.start - videoRange.start, 0)`、`sourceStartTime = sharedStart`（携带 `sourceAvailableStart = audioRange.start`、`sourceAvailableDuration = audioRange.duration`）。Windows `TimelineMediaPlan.cs` 同名实现此派生公式；实测真机验证以「Mac `AVAsset` 与 FFmpeg 解码定稿 MP4 得到的 PCM 起点」为准（见探针 4），**禁止只靠字段公式自洽就宣称音画对齐**。
  - **时钟漂移补偿与 `sourceTimeScale` 适用边界**：`sourceTimeScale`/`sourceEndTime`/`syncAnchors` 仅用于 `ProjectMediaManifest` 中**对应的独立源引用字段**（主源视频的语义按 Mac 同名模型执行、独立 `camera`/`microphone`/`pointerEvents` 引用按各自源时钟对齐写入）；**因为系统声 placement 是新建 reference 而不吃 `media.screen.sourceTimeScale`，绝不能用改 `media.screen.sourceTimeScale` 的方式去单独补偿系统声漂移**。Windows 对系统声长期漂移的主防线放在**采集与封装端**：用 `IAudioClock` 实测声卡采样时钟速率与 QPC 墙钟的比率，在 PCM 阶段做**重采样补偿归一化到标准 48000 Hz 样本网格**（使封装进 MP4 的音轨真实时长与工程墙钟一致、首尾不累积偏移），再写准容器音轨 `timeRange`。独立麦克风轨若出现时钟漂移则按模型写入其 `microphone` 引用的 `sourceTimeScale` 或在采集端同样重采样归一化。
  - **采集保持 VFR**：保留 WGC 原始帧 PTS 与真实间隔，**不丢帧、不合成补帧回调**（对齐 `CaptureStreamCadence`），`captureFrameRate` 是目标配置而非强制 CFR 写入；导出 CFR 帧网格映射在导出阶段独立完成。
- **暂停/恢复与异常 discontinuity**：暂停时冻结工程时钟（记录暂停起点 QPC），恢复后以恢复后首个视频帧 host 时间结算本次暂停时长累加进 `accumulatedPauseDuration`，恢复后所有轨时间戳扣除累计暂停时长保持连续无空洞；音频采集暂停期样本在裁切/静音段丢弃规则上保持一致。遇到时钟回退、WASAPI 设备拔出/重连或 WGC 会话中断，记录 discontinuity 事件并截断当前连续段或重锚后续段时间戳（禁止产生负 `time`、重叠样本或反向跳变）。
- **系统声与麦克风的容器归属（跨端原生可读前提）**：严格遵循 [project-format.md](project-format.md) §4.2 第 4 条（依据 Mac `TimelineCompositionBuilder.loadRecording` 从 `screenAsset` 同时读 `.video` 与 `.audio` 音轨的事实）：**系统 loopback 声音必须作为音频轨封装进主 `media/screen-XXXX.mp4`**（H.264 视频 + AAC 48 kHz 系统声轨），**麦克风单独编码 AAC 写 `media/microphone.m4a`** 并引用 `media.microphone.relativePath`；绝不发明 `systemAudio` manifest 字段，也不把定稿系统声存成独立 WAV。
- **系统声音采集实现**：WASAPI 端点 Loopback（默认扬声器端点回环），推荐 MIT 库 **NAudio** 做设备枚举与 loopback PCM 读取。Win10 build <20348（含本机 19043）不支持按进程 loopback，按 parity 表降级为全系统 loopback 并在 UI 如实说明（挂起项见 §1.4）。
- **鼠标/键盘采集**：`WH_MOUSE_LL` 装在带 Win32 消息泵的专用线程上。坐标先扣除被采集矩形左上角再除以宽高并夹取 `[0,1]`（处理多屏负原点、DPI 缩放与虚拟显示器）。修饰键映射（`Ctrl→control`、`Alt→option`、`Win→command`、`Shift→shift`）与隐私红线（`keyboardActivity` 只记契约 10 类活动，禁记字符）按 [project-format.md](project-format.md) §5；**首帧前预滚种子规则**也严格按该文档 §5 第 5 条（同名映射文件 `PointerTimelineAlignment.cs`）实现；`outsideCaptureClick` 不落盘。
- **录制中排除自身浮窗**：首选对录制条/辅助浮窗设 `SetWindowDisplayAffinity(hwnd, WDA_EXCLUDEFROMCAPTURE)`（需 build ≥19041，本机满足），探针 4 实测 WGC 是否剔除；若 WGC 不尊重该标志，整屏采集切为 **DXGI Desktop Duplication API**（同样输出 D3D11 纹理）配合排除标志；最后兜底为录制时收起/可隐藏录制条。对外 `Capture` 接口不变。
- **失效退路**：WGC 窗口采集遇目标最小化/特定加速窗口黑帧时提示用户切整屏或区域采集，并在暂停捕获画面期间标记轨迹采集范围以源画面有效区间为准，不硬拉光标坐标到黑屏。

### 3.6 决策 6：HTML 动效/动态标题与语音转字幕
- **HTML 动效与动态标题**：WebView2（`Microsoft.Web.WebView2`）离屏宿主，复用工程包 `assets/` 与内置 HTML 资产真源；用户数据目录固定为 `%LOCALAPPDATA%\DogSC\WebView2\<实例GUID>\`（禁止默认在工作目录生成 `EBWebView`）。
- **逐帧确定性、节流抑制与预渲染缓存**：遵循 `window.dogsc.seek(t)` + 暂停 `document.getAnimations()` 设 `currentTime = t*1000`（遵守 `<!--dogsc-motion-v1-->`）。为避免 `CapturePreviewAsync` 每次编码 PNG/JPEG 拖慢导出，播放与导出统一走**外部预渲染帧缓存**：提前按帧轴 seek 并抓帧写入 `%LOCALAPPDATA%\DogSC\Cache\MotionFrames\`（缓存键含 HTML 资产哈希与参数版本、尺寸、帧率，遵守 §3.4 只发布完整不可变缓存规则，**不写进 `.dogscproject`**）。为避免 WebView2 后台页面 timer 节流导致 `seek` 后时间不一致，WebView2 环境初始化加 `--disable-background-timer-throttling --disable-renderer-backgrounding --disable-backgrounding-occluded-windows` 并在每次 seek 后等待文档字体与动画状态就绪（以探针 5 同 `t` 像素哈希一致为准）。交互拖动预览允许用最近邻缓存帧，导出严格逐帧精确。
- **语音转字幕（默认推荐，挂起项确认档位）**：`whisper.cpp`（MIT，经 C API 动态库封装）+ GGML 本地模型（首次下载至 `%LOCALAPPDATA%\DogSC\Models\` 并校验 SHA-256，不进 Git 不进工程包）。**推理后端优先 Vulkan 或 CPU 多线程，不选新版 CUDA**（CUDA 13 已放弃 Pascal sm_61，GTX 1050 强上 CUDA 会被旧工具链锁死）。输出词级时间戳映射到 `subtitleCues`（含 `secondaryText` 双语字段）。提词器实时跟读按挂起项优先实测 WinRT `SpeechRecognizer`（中文可用性须在本机实测），备选 Whisper tiny/base 滑窗。

### 3.7 决策 7：AI / MCP 桥接与内置对话助手
- **桥接服务端**：App 内用系统 `HttpListener` 只绑定 `http://127.0.0.1:<随机端口>/`（禁绑 `+`/`0.0.0.0`）；每次启动生成加密随机 Bearer Token 并校验请求头。端点 JSON 写 `%LOCALAPPDATA%\DogSC\agent-bridge.json`（多实例 `agent-bridge-<pid>.json`），ACL 限制仅当前用户可读写。
- **`dogsc-mcp.exe`**：C# 控制台，`SelfContained=true` + `PublishSingleFile=true`；stdin/stdout 跑 MCP JSON-RPC 转发到本机 HTTP 桥接；stdout 只输出协议帧，日志只进 stderr 或 `%LOCALAPPDATA%\DogSC\Logs\`。
- **同名镜像与安全护栏**：工具名（snake_case）、参数键、返回字段与 `Sources/DogSCAgentProtocol/AgentToolCatalog.swift` 一一对应（分批交付顺序见 [windows-feature-parity.md](windows-feature-parity.md) §5）；写操作强制 `TimelineRevision` 乐观锁（过期整次拒绝）、录制 `planId`/`recordingId` 核对、外部 `video_export` 强制核对 `projectPath`。
- **提示词与内置助手**：复用 `Resources/Agent/DogSC-Skill.md`、`DogSC-Guide.md`、`Skill-MotionPackaging.md` 真源（平台路径差异由转换层处理）；照搬拉起本机 `codex`/`claude`/`agy` CLI 子进程并注入 MCP 与 `--editor-session <pid> <uuid>` 会话绑定机制；CLI 探测用 `where.exe` 加常见安装路径；**编辑器关闭或退出时必须终止其派生的 CLI 子进程树**（Windows 用 Job Object `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE` 兜底防孤儿进程），Token 永不进命令行参数、URL、日志或 Git。

---

## 4. 同名映射、模型序列化与工程组织契约

### 4.1 同名映射强度、JSON/UUID/rawValue 序列化铁律

| 代码类别 | 映射强度 | 具体规则 |
|---|---|---|
| **数据模型与 schema（`src/Core`）** | **强同名** | 与 `Sources/RecorderCore/` 对应的文件名同名、公开类型名/字段名与 Swift 对齐。一个 Swift 源文件对应一个同名 `.cs` 文件（跟随原文件类型分组，不擅自把跨文件的 struct 拆散重命名）。用 `System.Text.Json` 自定义 Converter 精确实现 Swift Codable 形状 |
| **纯算法与 shader（自动运镜、时间线纯函数、`CIKernel`、图层顺序）** | **强同名** | shader 与 Mac 渲染函数组同名 `.hlsl` / 同名 C++ 文件，文件头注释 `@ <alignedCommit>` 与账本一致；公式常量与采样结构对照保留 |
| **UI、窗口宿主、线程调度、异步任务、渲染基础设施** | **自由设计** | 按 C#/WinUI/.NET 最佳实践组织（MVVM、async/await 等），不照抄 SwiftUI 视图结构，只通过稳定接口调用强同名层 |

序列化四条铁律（违反即与 Mac 解码/算法不兼容）：
1. **Swift Codable 形状**：枚举关联值写 `{ "<caseName>": { "_0": value } }` 嵌套结构；`Date` 为 ISO8601 UTC 字符串；JSON 输出键排序（`sortedKeys`）、不转义 `/`（`withoutEscapingSlashes`）；条件省略键严格按 `RecorderProject.encode`（如 `additionalSources` 空数组省略、`awaitingFirstImport` 仅 `true && media==nil` 写）；`version` 编码写当前支持版本。
2. **`String` rawValue 枚举输出原始 `rawValue` 而非英文成员名**：`RawRepresentable`（`enum X: String, Codable`）序列化的是 **Swift `rawValue` 字符串**。例如 `CaptureSource`（[CaptureConfiguration.swift](../../Sources/RecorderCore/CaptureConfiguration.swift)）的 5 个 case 序列化值是**中文** `"整块屏幕"`、`"单个窗口"`、`"自选区域"`、`"iOS 设备"`、`"仅摄像头"`（不是 `display` 或 `Window`）；其它带中文/自定义 rawValue 的枚举同样处理。C# 枚举通过显式 `RawValueMap` 字典双向映射原始字符串，反序列化遇未知值按模型容错策略报错或回退（依 Swift `init(rawValue:)` 行为）。
3. **统一 `UuidCodec`（防 C# Guid 默认格式与字节序坑）**：全项目禁止在模型/算法层直接调用 `Guid.ToString()`（默认小写）或 `new Guid(byte[])`（Windows 默认把前 3 个字段按小端解析！），统一调用 `UuidCodec`：
   - 文本形式：Swift `uuidString` canonical **大写** 8-4-4-4-12 带连字符格式（如 `00000000-0000-0000-0000-000000000001`；与实测 Mac `project.json` 中 UUID 大写一致）；JSON 编码与字符串拼接哈希一律用此大写形式；解码时兼容大小写输入；
   - 字节序：与 RFC 4122 / Swift `UUID(uuid:)` 元组字节顺序一致的网络大端字节序，在 .NET 8 用 `new Guid(span, bigEndian: true)`（或受控手工转换）构造 `Guid`，**严禁默认小端构造**；
   - 派生 UUID 算法（对齐 [VideoAudioAttachment.swift](../../Sources/RecorderCore/VideoAudioAttachment.swift)）：`SHA-256` 输入为 `UTF8(UuidCodec.ToString(ownerId) + UuidCodec.ToString(partId))`（两个大写 `uuidString` 直接首尾拼接、无分隔符），取摘要**前 16 字节**按 RFC 大端顺序逐字节组成 16 元组 `(b[0]..b[15])` 构造 UUID；
   - **必写 golden 测试向量**：固定 `ownerId` 与 `partId` 两个常量 UUID，断言 C# 算出的 SHA-256 派生 UUID 与 Swift 计算结果字符串完全一致，并覆盖 JSON 往返序列化（含小写输入解码后再编码为大写一致性断言）。
4. **路径与 ID 其他模型校验**：`additionalSources` ID 唯一且非保留主源 ID、`recordingMarkers` 过滤等模型规则按 [project-format.md](project-format.md) §3.2 在 `init` 等价工厂/反序列化器中执行。

### 4.2 映射账本 `source-map.json` 与同步 SOP（支持部分同步、重命名与删除）

**映射账本**：`Shared/format/source-map.json`（JSON 文本，纳入 Git 跟踪）。

- **顶层字段**：
  - `schemaVersion`: `1`；
  - `baselineCommit`: **仅代表最近一次「所有 active 映射条目全部 `aligned` 且 `alignedCommit` 一致」的完整里程碑 commit**（初始 `648c2d7`；若只做了局部模块同步，此字段保持上次完整里程碑值不前移）；
  - `entries`: 映射条目数组。
  - `watchPaths`: **显式同步监控目录/文件列表**（决定哪些上游文件的变化会被扫描，而不仅限于已入帐文件）。初始必须包含：`Sources/RecorderCore/`、`Sources/DogSCApp/MediaEngine/`、`Sources/DogSCApp/Capture/`、`Sources/DogSCApp/Export/`、`Sources/DogSCApp/Persistence/`、`Sources/DogSCAgentProtocol/AgentToolCatalog.swift`（只要该域承担同名映射或工具/模型契约就纳入监控；纯 SwiftUI 视图目录如不纳入，必须在 `notApplicableRoots` 列表里写明目录与排除理由）。
- **每个 entry 字段**：
  - `macPath`（当前 Mac 源文件相对路径，POSIX `/`）、`windowsPaths`（对应 C#/HLSL/C++ 文件路径数组）、`kind`（`model` / `shader` / `algorithm` / `mcp-catalog`）；
  - `status`：`aligned`（已与 `alignedCommit` 一致）/ `needs-sync`（与目标 commit 存在未同步 diff）/ `not-applicable`（确认该平台无需实现，**必须在 `reason` 字段写明理由**，如 macOS 专属平台钩子）/ `removed-tombstone`（上游已删除该 Mac 文件，Windows 侧对应清理未完成前的墓碑标记）；
  - `alignedCommit`（**该条目自身**代码当前已对齐的 Mac commit，供源文件头注释读取）、`targetCommit`（当前里程碑正在追赶的目标 commit）；
  - `changeType`（`added` / `modified` / `renamed` / `deleted` / `unchanged`）、可选 `renamedFrom`（重命名前的 Mac 路径）、可选 `reason`。
- **里程碑同步 SOP**：
  1. `git fetch upstream`，确定目标 commit `targetCommit`；
  2. **对全部 `watchPaths` 全集扫描再减账本**：执行 `git diff --name-status --find-renames -z <lastBaseline>..<targetCommit> -- <watchPaths...>`（`--` 后传**账本 `watchPaths` 全量路径**，不能只传已有 `entries` 的路径——否则从未入帐的新渲染器文件永远不在 diff 输出里）：
     - **`-z` token 流精确解析契约（已实测 Git 输出）**：按 NUL 字节 `\0` 切分为字符串 token 序列，每次先读 1 个**完整状态 token**（不是单字符，可能是 `M`、`A`、`D`、`T`、`R100`、`R051` 等）：**若状态 token 以 `R` 或 `C` 开头（`startsWith("R") || startsWith("C")`）则紧接着再读 2 个路径 token**（依次为 `oldPath`、`newPath`，例如 `R100\0旧\0新\0`），**其它状态只读 1 个路径 token**。严禁按「一行一条」或按单字母 `R` 解析（会把旧路径误当下一条状态错位后续全部记录）；必须配中文路径、含空格路径、`R051`/`R100`、`A`、`D`、`T` 混合的 `-z` 解析器 golden 单测；
     - **未入帐新增文件差集**：用上述解析结果中所有 `newPath`/`路径` 集合减去账本已有 `macPath` 集合，差集即新出现的源文件，全部进入第 3 步 `A` 分支建 entry 处理（保证 `MediaEngine/NewRenderer.swift` 这类从未入帐文件不漏帐，写进 SOP 测试断言）；
     - **二进制文件处理**：若 `watchPaths` 内出现二进制文件（如图像/音效资产），普通 `git diff` 只输出 `Binary files differ` 无文本 patch：此时用 `git show <commitA>:<path>` 与 `git show <commitB>:<path>` 分别取出两端完整 blob 计算 SHA-256 并对比元数据/字节变化（账本记录两端 blob hash），由人或 AI 核对二进制更新内容并落盘到 Windows 对应资产位置，绝不因「无文本 diff」而标 `unchanged`。
  3. 按变更类型逐条更新账本：`A` → 新建 entry，`status` 只能置为 `needs-sync` 或带 `reason` 的 `not-applicable`（**禁止静默忽略新增模型/shader 文件**）；`M` → 对应 entry 置 `needs-sync`、`changeType=modified`、`targetCommit` 更新；`R` → 保留同一 entry，旧路径写入 `renamedFrom`，`macPath` 改为新路径，`changeType=renamed` 并标 `needs-sync`（若改名伴随内容改动照常 diff）；`D` → `status` 置 `removed-tombstone`，Windows 对应代码清理或确认保留理由后才允许从账本移除墓碑；
  4. 逐项查看该文件自身真实差异并同步修改 `windowsPaths`，按变更类型选择正确的 diff 命令（避免重命名后 diff 退化成「全新增全文」漏掉同步修改）：
     - 普通 `modified`：执行 `git diff <entry.alignedCommit>..<targetCommit> -- <entry.macPath>`；
     - **`renamed`（`changeType == renamed`）**：必须**同时把旧路径与新路径一起作为 pathspec 传入**并开启重命名检测：`git diff --find-renames <entry.alignedCommit>..<targetCommit> -- <entry.renamedFrom> <entry.macPath>`（因为旧 commit 下 `renamedFrom` 才存在，两个路径一起给 Git 才会生成 rename pair 相似度与实际内容 patch；若只传新 `macPath` 会只显示新增全文）；核对 patch 内的内容增删行同步到 Windows 文件；
     - `added`：直接读取 `<macPath>` 新文件全文按映射规则新建对应 Windows 实现；`deleted`：清理 Windows 对应项（或说明保留理由）；
     修改完成并跑通对应测试（模型跑 golden 序列化与反序列化测试，shader 跑像素对拍，算法跑数值测试）后，把该 entry 的 `alignedCommit` 更新为 `targetCommit`、`status` 置 `aligned`、`changeType` 置 `unchanged`，并**将 `renamedFrom` 清空为 `null`**（`renamedFrom` 仅在未闭合的重命名 backlog 期间保留供反复重算 diff）；
  5. **仅当**所有非 `not-applicable` 条目均为 `aligned` 且 `alignedCommit` 一致时，才把顶层 `baselineCommit` 更新为该 `targetCommit`；允许部分模块先对齐（各用各的 `alignedCommit` 记文件头），其余模块留在 `needs-sync` backlog 不丢账。

### 4.3 解决方案与项目清单（TFM 严格匹配引用方向）

未来创建工程文件时按表落位（纯 `net8.0` 项目**不能**引用 Windows TFM 项目）：

| 目录 | 项目文件 | 类型 / TFM | 核心依赖与说明 |
|---|---|---|---|
| `Windows/` 根 | `DogSC.Windows.sln`、`Directory.Build.props` | 解决方案与共享编译配置 | 统一 `x64`；中间/输出目录重定向到 `Windows/artifacts/` |
| `src/Core/` | `DogSC.Core.csproj` | C# 类库，`net8.0` | 零外部 NuGet（内置 `System.Text.Json`）；零 Win32/WGC/UI 引用；含 `UuidCodec` 与 `RawValueMap` |
| `src/Project/` | `DogSC.Project.csproj` | C# 类库，`net8.0-windows10.0.19041.0` | 引用 `Core`；原子保存、`SaveRevision` 闸门与屏障、relink/收编、Known Folder |
| `src/Capture/` | `DogSC.Capture.csproj` | C# 类库，`net8.0-windows10.0.19041.0` | 引用 `Core`；WGC WinRT 封装、鼠标钩子、`NAudio` WASAPI loopback |
| `src/Media/`（C#） | `DogSC.Media.csproj` | C# 类库，`net8.0-windows10.0.19041.0` | 引用 `Core`；FFmpeg 精简绑定、YUV/色彩转换参数封装、MFT/NVENC 编码抽象、导出帧网格与拼接校验、不可变缓存 |
| `src/Media/Native/` | `DogSC.Media.Native.vcxproj` | C++ DLL，`v143`，SDK 10.0.26100，`x64` | D3D11/DXGI/HLSL；纯 C ABI；`IntDir`/`OutDir` 指向 `Windows/artifacts/native/`；不依赖 XAML |
| `src/HtmlMotion/` | `DogSC.HtmlMotion.csproj` | C# 类库，`net8.0-windows10.0.19041.0` | 引用 `Core`、`Microsoft.Web.WebView2`；UDF 指向 `%LOCALAPPDATA%`；外部帧缓存接口 |
| `src/Mcp/Bridge/` | `DogSC.Mcp.Bridge.csproj` | C# 类库，`net8.0` | `HttpListener` 桥接宿主、Token/ACL/端点 JSON（只用纯 .NET API，不引 UI） |
| `src/Mcp/Cli/` | `dogsc-mcp.csproj`（程序集名 `dogsc-mcp`） | C# 控制台 exe，`net8.0` 自包含单文件 | stdio MCP 转发；发布到 `artifacts/mcp/` 随主程序打包 |
| `src/App/` | `DogSC.App.csproj` | WinUI 3 应用，`net8.0-windows10.0.19041.0` | `WindowsPackageType=None`、`WindowsAppSDKSelfContained=true`、`SelfContained=true`；引用全部业务模块；内置桥接宿主在编辑器进程启动 |
| `tests/CoreTests/` | `DogSC.Core.Tests.csproj` | xUnit，`net8.0` | **只引用 `Core`**（以及同为纯 `net8.0` 的 `DogSC.Mcp.Bridge` 纯协议部分），用 `dotnet test` 跑 |
| `tests/ProjectTests/` | `DogSC.Project.Tests.csproj` | xUnit，`net8.0-windows10.0.19041.0` | 引用 `Core`、`Project`（及非 UI 捕获模型测试），测原子保存、乱序/移动屏障、收编与路径 golden |
| `tests/RenderExportTests/`（探针/对拍阶段建） | `DogSC.RenderExport.Tests.csproj` | xUnit，`net8.0-windows10.0.19041.0` | 引用 `Core`/`Media` 并调原生 DLL，跑像素对拍、并发压力、编码拼接与色彩三方复检 |

### 4.4 第三方依赖白名单与许可证

| 依赖 | 许可证 | 用途 | 约束 |
|---|---|---|---|
| `Microsoft.WindowsAppSDK` | MIT | WinUI 3 框架 | NuGet 锁定实测版本，自包含随包 |
| `Microsoft.Web.WebView2` | Microsoft 许可（允许再分发） | HTML 渲染 | 系统常青运行时已在；随包带 loader DLL |
| `NAudio` | MIT | WASAPI loopback、音频设备/PCM | NuGet 引入 `Capture` |
| `CommunityToolkit.Mvvm` | MIT | MVVM 辅助（推荐） | 仅 `App`，禁入 `Core` |
| `xunit` | Apache-2.0 | 单元测试 | 仅 `tests/` |
| FFmpeg shared DLLs | LGPL-2.1+ | 解码/封装/解封装/AAC | 禁 GPL/`libx265`/静态链接；发布期复制进 `<AppDir>/ffmpeg/` 附 LICENSE |
| `whisper.cpp`（挂起项确认后引入） | MIT | 语音转字幕 | 届时脚本下载动态库；优先 Vulkan 或 CPU 构建 |
| 人脸关键点模型/运行时（美颜 parity 项，未启用前不引入） | 届时核查（候选 Apache-2.0） | 摄像头美颜替代 Apple Vision | 属 parity 表替代实现挂起项，引入前须经用户确认体积与许可证 |

---

## 5. 构建链与测试执行约定
- **统一解决方案构建工具**：`DogSC.Windows.sln` 含 `.vcxproj` 与 WinUI 3 XAML 项目，统一用 **VS BuildTools 的 `MSBuild.exe`** 构建（`dotnet build` 不用于构建整个解决方案）。
- **定位 MSBuild（不硬编码个人路径）**：脚本用 `vswhere.exe -products * -requires Microsoft.Component.MSBuild -find 'MSBuild\**\Bin\MSBuild.exe'` 解析路径（`vswhere` 位于 `${env:ProgramFiles(x86)}\Microsoft Visual Studio\Installer\`）。
- **测试命令分层**：本机运行单元测试用 `dotnet test`（先显式把 `C:\Program Files\dotnet` 加入子进程 PATH 最前）分别执行 `tests/CoreTests`（`net8.0`）与 `tests/ProjectTests`（`net8.0-windows10.0.19041.0`，Windows TFM 测试同样支持 `dotnet test`）；**禁止只跑纯 `net8.0` 测试就宣称持久化与并发契约已验证**。
- **输出目录统一**：C# `OutputPath`/中间目录与 C++ `IntDir`/`OutDir` 全部指向 `Windows/artifacts/` 下对应子目录（双保险：默认 `bin`/`obj` 也已在 `.gitignore` 中忽略）。

---

## 6. 前置验证探针（正式铺量门禁；阈值预注册、测错层不算 PASS）

### 门禁顺序与预注册铁律
- **执行顺序**：**批次 A（并行先做）**：探针 1（渲染域与色彩 shader 对拍）、探针 3（UI 外壳与 `SwapChainPanel` 链路）→ **批次 B**：探针 2（显存/性能/并发压力初筛）、探针 4（采集时钟、VFR 与浮窗）、探针 5（HTML 跨引擎对拍）→ **批次 C**：探针 6（真实编码、B 帧拼接与三方色彩复检）与探针 7（Mac 真实 HEVC/ProRes 解码与双向整包互通验收）→ **默认编码器选定并回填后复测探针 2 达标** → 全部 PASS 后才进入正式全功能铺量。
- **阈值预注册规则**：下表写出的数值阈值是**执行前就必须写死在测试断言中的标准**（**严禁看到 Windows 失败结果后放宽阈值再判 PASS**）。任何探针 FAIL 先触发对应决策的失效退路或修底层，不得带着未通过的探针宣称选型成立。
- **Mac 参考物 manifest 与 mask 预冻结规则（防事后改口径作弊）**：凡需要 Mac 参考结果的探针（探针 1、5、6、7），在跑第一次 Windows 测试之前必须先执行参考物生成步骤（生成脚本归入 `Windows/scripts/` 下的参考生成脚本，通过 SSH 在 Mac mini 上调用官方 v0.4.5 DogSC / `AVAsset` 渲染生成），产出 **`reference-manifest.json`**（连同参考素材文件放在 `Windows/artifacts/reference-media/`，该目录 gitignored，**绝不因参考视频体积大而放宽 `Shared/fixtures/` 的 512 KB 入库上限**）。`reference-manifest.json` 必须记录：Mac App 版本与 commit（v0.4.5 / `648c2d7`）、macOS 系统版本、生成命令或 MCP 参数、输入 HTML/图像/参数内容的 SHA-256、字体环境与系统 DPI/缩放、采样时间数组 `t`、色彩 profile、输出参考文件路径清单与**每个文件的 SHA-256**。探针 5 的字体差异排除区域（mask）以具体像素矩形数组形式在 `reference-manifest.json` 中**于首次生成任何 Windows 截图之前根据 Mac 布局/文本 bounds 元数据生成并冻结**；首次 Windows 结果产生后任何对 mask 的扩大/修改均使该次测试作废。

### 探针 1：CIKernel → HLSL + `CICompat` 坐标域与线性色彩对拍
- **覆盖范围**：① `ScreenOpticsRenderer` 的 `screenShutter`；② **`ScreenOpticsRenderer.screenLook`（含 `orig.rgb / max(orig.a, ...)` 局部解预乘）与 `SharedFrameRenderer.lensComposite`（含 alpha 归一化公式）**在半透明彩色测试图上的对拍（专门验证 shader 内部解预乘未被删改）；③ `ContinuousCornerMask` 在非零/负原点 `rect` 与外扩 `extent` 下的遮罩；④ `clamp` 与 `transparent` 两种 `edgeMode` 对比；⑤ 4K 原生文字位图单次透视 vs 先缩小再透视（使用同一预栅格化文字位图输入排除字体差异）；⑥ 最终输出色彩在 `alpha` 输入分别为 `0`、`0.5`、`1` 的白/黑/彩色前景下，经「强制不透明合成（alpha=1）→ `linearToSrgb`」输出路径的结果，以及（若测内部透明纹理接口）标准预乘 sRGB 公式 `(linearToSrgb(rgb/a))*a` 的结果。
- **通过标准（预注册）**：
  - 非对称棋盘格/斜线测试图的 `destCoord()` 位移误差 **< 0.5 像素**，非零原点 `target.minX` 场景无整体平移误差；
  - 非透视与 `screenLook`/`lensComposite` 对拍 PSNR **≥ 35 dB**（相同线性输入渲染），预乘/半透明彩色边缘无发黑光晕或去预乘错误（与 Mac 参考图边缘区域平均色通道差 **≤ 3/255**）；
  - 不透明输出路径所有像素 alpha 恒等于 `255`，不存在对 `alpha=0.5` 预乘值直接套 OETF 导致的偏暗误差；
  - 4K 原生文字单次透视路径相对「先降采样再透视」的边缘梯度方差更高，且与 Mac 原生单次透视参考图 PSNR **≥ 30 dB**。

### 探针 2：2GB 显存下的多层合成、4K 全分辨率离屏导出与并发压力
- **覆盖范围（两个子场景都必须跑）**：
  - **场景 A（多路并发压力，含真实 WebView2 负载）**：GTX 1050 上同时跑 WGC 真实屏幕采集（或注入解码帧流）+ UI 预览画布渲染（宽 1920 预览尺寸）+ **真实离屏 `WebView2` HTML 动效预渲染帧生产**（按 20fps 产帧喂入合成）+ 后台 **1080p 导出**离屏渲染，连续运行 **≥ 5 分钟**，记录预览帧耗时分布（p50/p95/p99）、导出吞吐与显存（记录 **DogSC 相关全部进程**——主进程 + WebView2 各子进程——专用显存之和，以及**整张显卡专用显存占用总量**）；
  - **场景 B（4K 全分辨率离屏导出压力，直接针对 §1.2 的 4K 失败形状）**：**3840×2160 原生输入 → 原生单次透视 + 多层质感 FP16 中间 Pass → 3840×2160 离屏 RenderTarget → 多槽 staging 回读 → 编码队列**连续导出 ≥30 秒（按 30fps 计划帧网格产出 ≥900 帧），同时记录 4K 吞吐、整卡显存、各在飞槽位数与输出解码帧数（预览若同时开着，只按预览显示尺寸运行）。所有显存与吞吐阈值在执行前冻结写死。
- **通过标准（预注册，场景 A 与 B 全部达标，且默认编码器锁定后复测通过才算 PASS）**：
  - 场景 A：预览 **p95 帧间隔 ≤ 50 ms**、平均 ≥30fps，1080p 导出吞吐 ≥ 15 fps；
  - 场景 B：**3840×2160 全分辨率离屏导出**吞吐 **≥ 8 fps**（执行前预注册下限，不得看到结果后降成 1080p 判 PASS；首次若不达标只可按 §3.3 收紧在飞槽位数或纹理池复用策略重测，不改阈值本身），输出文件解码帧数与计划帧数一致；
  - 两个场景**单主进程渲染相关驻留 < 1700 MB**，且**包含 WebView2/编码器相关子进程在内的全进程群专用显存之和与整卡总占用峰值均 < 1800 MB**（为系统 DWM 留出余量不触顶 2GB），中间池驻留 ≤ 设定预算上限；全程 0 次因纹理提前回池导致的帧花屏/串色，0 次未处理的 device lost；
  - **编码器路径一致性规则**：探针 2 在批次 B 可用任一已实现候选编码路径做初筛（若尚无编码输出实现，允许以定长帧率 null-sink 帧消耗器替代并明确标注「未测编码器」）；但**探针 6 锁定默认编码器后，必须用该默认编码器完整重跑探针 2 且结果仍满足以上指标**，否则探针 2 不算最终闭合。

### 探针 3：BuildTools + WinUI 3 非打包自包含 + `SwapChainPanel` 稳定性
- **覆盖范围**：`WindowsPackageType=None`、`WindowsAppSDKSelfContained=true`、`SelfContained=true` 的最小 WinUI 3 应用用 BuildTools `MSBuild.exe` 编译，在 `SwapChainPanel` 绑定 C++ D3D11 交换链；测试多面板并列、频繁窗口 resize、系统 DPI 缩放切换（100%↔150%）及多显示器（含虚拟显示器）拖动。
- **通过标准（预注册，黑屏测量口径明确可判定）**：一条命令行编译退出码 0；把编译输出发布目录**复制到无源码树、无 .NET SDK 环境变量指向的干净临时目录**后启动成功；连续运行 3 分钟并执行 ≥50 次 resize/DPI/面板布局变更。
  - **黑屏判定口径**：测试画面固定渲染**持续移动的高对比度非黑图案**（青/橙棋盘格 + 每帧移动的纯白方块，保证「画面正常但内容静止」可被区分）；用独立外部截屏按 **固定 20 Hz（每 50 ms）采样窗口客户区**，并在每次 resize/DPI 事件后额外连续采样 **20 帧 Present 序号**。「黑屏样本」定义为该帧**≥99% 像素满足 R≤5 且 G≤5 且 B≤5**；
  - **瞬态豁免上限**：每次单个 resize/DPI 变更事件后最多豁免**前 3 个黑屏采样帧（或 ≤150 ms 窗口，以先达到者为准）**；超出豁免窗口后：**任一非豁免采样帧为黑屏即记一次非豁免黑帧**，非豁免采样总数中的黑屏占比须 **< 1%**，且**任何连续黑屏不得超过 3 个采样帧（>150 ms）**；
  - **陈旧帧与崩溃独立判 FAIL**：因测试图白块每帧移动，若**连续 ≥4 次（≥200 ms）采样图像素哈希完全不变**（窗口未最小化遮挡、仍在前台活跃时）判为「陈旧未呈现」，直接 FAIL；任何 `AccessViolation` / 进程异常退出 / D3D 未恢复错误直接 FAIL。不通过即触发 WPF + `HwndHost` 退路。

### 探针 4：WGC 浮窗排除、三路时钟同步、VFR 选帧与鼠标时间残差
- **覆盖范围**：
  - **长时组（≥ 15 分钟连续录制）**：录屏幕（含**至少连续 10 秒完全静止不动的静态画面段**以制造长间隔 VFR 无新帧）+ WASAPI loopback + 鼠标轨迹，包含首帧前预滚点击、至少 2 次暂停/恢复（各停 ≥5 秒）、人为制造画面掉帧与负载尖峰；
  - **系统声正负偏移组**：构造/注入 `rawOffset = -250 ms`（音频比视频早 250ms）与 `rawOffset = +250 ms`（音频比视频晚 250ms）两组带**尖锐脉冲起始边界**（如 2kHz 短促蜂鸣起始沿）的系统声输入，走真实定稿封装成 `screen.mp4`；
  - **VFR 源帧选择专项**：构造已知精确 PTS 的非均匀间隔 VFR 视频源（含跨裁切起点的 spanning 长帧、首帧前目标时间、长静态保持段、两个相邻 slice 切换），导出 CFR 时间轴并测试随机乱序 seek 取帧；
  - **短异常组**：模拟 `AUDCLNT_BUFFERFLAGS_DATA_DISCONTINUITY` 与 `AUDCLNT_BUFFERFLAGS_TIMESTAMP_ERROR` 标志出现场景，检验 discontinuity 处理不生成负时间或重叠时间戳；同时对带 `WDA_EXCLUDEFROMCAPTURE` 的浮窗抽帧。
- **通过标准（预注册）**：
  - 浮窗不出现在录制画面内（或被替换的背景内容覆盖而非黑块/浮窗残影；若 WGC 不剔除则验证 Desktop Duplication 退路达标）；
  - **系统声重叠区真实 PCM 验收（不靠字段公式自证）**：对 `rawOffset = ±250 ms` 两组定稿 `screen.mp4`，分别用 **Mac `AVAsset`（把 MP4 传到 Mac 读取解码）与 FFmpeg（启用 edit list）** 解码音轨 PCM，测量脉冲起始沿相对视频首帧时间的实际可听位置：① 必须与按 `insertAlignedSystemAudio` 重叠区公式（`rawOffset<0` 时源裁切 `0.25s`、从 0 起播；`rawOffset>0` 时 0~0.25s 无系统声脉冲、脉冲从 `0.25s` 起）推导的理论可听起点一致，误差 **≤ 20 ms**；② `media.screen` 的 `sourceStartTime` 只反映主视频语义未被篡改；③ 长时组首帧与尾帧音画同步偏差 ≤ 1 个导出帧间隔、修正后累计漂移残差 ≤ 1 帧间隔；
  - **VFR 源帧选择断言**：静态 ≥10 秒段导出 CFR 无黑帧/未初始化帧；跨裁切点长帧按 `leadingHeldBuffer` 规则处理；不消费 `sourceEnd` 之外的样本；**随机乱序 seek 到 50 个目标时间点取出的帧，与顺序导出到相同 `outputTime` 所选源帧的像素 SHA-256 完全一致**；切换 slice 后首帧绝不串用上一 slice 的画面；
  - **鼠标时间残差门禁（点击时刻 vs 屏幕响应帧）**：在被录屏幕区域注入已知脚本触发时刻的视觉闪光测试（外部程序收到/注入点击后在画面局部立即绘制高亮响应帧，测量录制流中该响应帧 `PTS` 与 `pointer.jsonl` 记录的点击 `time` 之差，扣掉已知的渲染注入管线固定延迟基线——基线通过「事件注入时刻到屏幕合成」对照测量预先标定并写进测试参数）：分别在**正常空闲负载**和**CPU 满载尖峰负载**下各执行 ≥100 次点击，预注册残差标准：**空闲 p95 ≤ 25 ms 且 p99 ≤ 40 ms；负载尖峰 p95 ≤ 40 ms 且 p99 ≤ 60 ms**；暂停恢复后与首帧前事件不出现负偏移/乱序；坐标误差仍要求 `< 0.005`；
  - `DATA_DISCONTINUITY` 注入段无重叠时间戳、无未标记负时间；`TIMESTAMP_ERROR` packet 时间按上一有效样本外推不跳变；
  - `screen.mp4` 至少确认含 1 路 H.264 视频流与 1 路 AAC 48kHz 音轨（ffprobe 仅作辅助记录）；**是否被 Mac 工程与 `AVAsset` 真正接受不做本地替代豁免，统一由下方探针 7 的 Mac 真机门禁强制验收**。

### 探针 5：WebView2 逐帧确定性、跨引擎对拍与预注册吞吐
- **覆盖范围**：取 Mac 真实动态标题 HTML（如「演示-人物名条」与一款含 CSS 动画的标题），在 WebView2 按固定 `t` 序列正序、倒序、随机序各 seek 并抓帧 100 帧；同时与 **Mac 官方 v0.4.5 对同一 HTML、同一时间点参数导出的参考帧**做对比；记录预渲染 100 帧墙钟耗时。
- **通过标准（预注册）**：同一 `t` 在不同 seek 顺序下的输出像素 **SHA-256 哈希完全一致**（0 字节差异，证明动画暂停与后台节流抑制生效）；1080p 尺寸下预渲染 **100 帧总耗时 ≤ 30 秒**（若因 PNG/JPEG 编码不达标，必须在探针内改用备选抓帧通道重测达标，不得放宽标准）；与 Mac 参考帧在 **`reference-manifest.json` 中已预冻结的字体 mask 矩形集合之外的像素区域**做 PSNR **≥ 28 dB**（mask 在首次 Windows 抓帧前冻结，严禁根据失败结果扩大），字体排版差异单独输出逐字 bounding-box 偏移报告（中文字体回退偏差若导致文字宽度差 >10% 必须在 parity 账本登记并给出字体打包/映射方案）。

### 探针 6：真实编码器（MFT H.264 与 `h264_nvenc`）、分段拼接、edit-list 时长与色彩复检
- **精确帧网格用例参数（按 Mac `OutputFrameSchedule` 公式预计算，禁止拍脑袋）**：选用 `OutputFrameRate.fps60 = 60`（`ticksPerFrame = 90000/60 = 1500`），`duration = 5.256` 秒（**真正非整帧用例**：`scaled = 5.256 × 60 = 315.36`，距整数 `315` 差 `0.36` 远大于 4 ulp，按 `firstFrameIndex` 上取整得 **`frameCount = 316`**，帧索引 `0..315`）。最后一帧（`n=315`）`PTS = 315 × 1500 = 472500` ticks（5.25 秒），其起点距 authored end（5.256s）还差 **6 ms** 非帧对齐尾部，下一帧（`n=316`）起点 `5.26667s` 超出 authored end 不得存在——专门检验导出管线能否把 `5.25s` 处的帧保留并精确裁掉尾部到 `5.256s`，而不是少吐一帧（315 帧）或多吐整帧（拉到 5.2667s）。
- **覆盖范围与并行拓扑（两段真实拓扑为基础门禁，三段为超集压力）**：分别用 MFT H.264 与 `h264_nvenc` 编码同一测试时间线。说明：Mac `ParallelVideoExport.init` 真实生成的是 **`left` / `right` 两段**（`spans = [left, right]`，各段 `audio: nil`、连续音频另行准备）——以下严格区分：
  1. **基础门禁 A（严格对齐 Mac 两段拓扑）**：切 **2 个纯视频分段**（`left` 取 `[0, 150)` 共 150 帧，`right` 取 `[150, 316)` 共 166 帧，`150 + 166 = 316`），各段 `audio: nil` 独立编码、强制 IDR 起始、closed GOP；合并两段视频样本表并**按 §3.4 第 3 条全局 `decodeLead` 重写 PTS/DTS**，再与一条独立连续混音的 48 kHz AAC 音轨最终封装。
  2. **超集压力 B（比 Mac 默认段数更多的拼接压力）**：切 **3 个不等长纯视频分段** `[0, 100)`、`[100, 250)`、`[250, 316)`（共 316 帧）重复同一合并流程，验证更多切点下的拼接健壮性（**标注为超集压力用例，不得称「Mac 默认三段拓扑」**）。两个用例都必须 PASS。
  3. **含 B 帧重排编码参数测试**：编码器配置允许输出 B 帧（若硬件/编码器配置支持 B 帧则开启；若某编码器被配置为 0 B 帧需显式说明并另在软件解码器构造含重排 PTS/DTS 的样本表测试重基函数），验证首段负 DTS/非零 composition offset 下重基不冲突。
  4. **独立 AAC remux 复用用例**：单独构造一段已编码 AAC 媒体素材放进时间线剪切使用，检验复用不重编码与 edit list 尾部保留。
  5. 视频内容包含 BT.709 limited 色条、BT.601 limited/full 测试片段及半透明叠加图形。
- **edit-list-aware 测量口径（防错读误判 PASS/FAIL）**：
  - **时长口径**：以**应用 MP4 edit list 后的有效播放时间范围**为准；raw packet duration（未应用 edit list 的包时长累加）可同时记录供排查，但**禁止**用 raw packet duration 替代有效时长判 PASS 或判 FAIL。必须分别从两条独立读取路径核验：① **Mac `AVAsset` 读取路径**（将导出的 MP4 传到 Mac 端，用 `AVURLAsset`/`AVAssetTrack` 读取应用 edit list 后的 `timeRange`/`duration`）；② **FFmpeg 默认启用 edit list 的解封装与解码路径**（`avformat` 默认行为，ffprobe/ffmpeg 解码到帧与 PCM，不关闭 edit list 选项）。
  - **AAC 偏移口径**：以**应用 edit list 后解码输出的 PCM 样本序列**为测量对象（按 48000 Hz 采样率定位首尾静音边界与 440 Hz 正弦包络起点，样本差 / 48000 换算秒），**禁止用原始 AAC packet 的 PTS 直接当可听起点**（AAC 1024 样本/帧 ≈ 21.333 ms 粒度，原始 packet 必然含 priming 偏差，而 edit list 的播放段时长可表达毫秒级精度）；额外断言容器 `elst`（edit list atom）中声明的媒体起始偏移与实际编码器 priming 样本数一致。
- **通过标准（预注册，两个候选编码器各自判定，两段基础与三段压力两组均须满足）**：
  - 合并后视频流完整解码帧数**精确等于 `316`**（0 丢帧、0 多帧），无跨段重复帧/黑帧/花屏；所有视频帧解码重排后呈现顺序严格单调，切点处无跨段参考错误；**检查样本表确认每段解码序第一个样本带 IDR/sync 标记（非 `notSync`）**；合并后全片样本按解码序检查 DTS **严格递增、无重复 DTS**，且每个样本满足重基后 **`outDts <= outPts`**（含开启 B 帧重排时的负局部 DTS 场景）；
  - **edit-list-aware 有效播放时长与 `5.256` 秒误差 ≤ 1 ms**（在 AVAsset 与 FFmpeg 两条读取路径上均成立，不因 AAC 1024 样本粒度而放宽，由 edit list 表达非整帧尾部）；
  - AAC 采样率 48000 Hz，**应用 edit list 后 PCM 首尾正弦起止点偏移误差均 ≤ 20 ms**（证明 priming 被正确标注裁剪、无双重 priming），基础与压力用例的音画同步偏差 ≤ 1 个 60fps 帧间隔（16.67 ms）；**独立 AAC remux 用例以「压缩包字节不变」证明未重编码**：从源 AAC 文件与 remux 后容器分别提取原始 AAC access-unit（AU，纯压缩负载字节序列，剥掉容器封装头），逐 AU 计算 SHA-256，断言**前后 AU 数量完全相等、顺序完全一致、每个 AU 的 SHA-256 逐字节相同**（只允许容器时间戳/edit list 变化；任何压缩 payload 字节不同即判发生了重编码 FAIL——编码参数相同不能作为未重编码证据）；
  - 导出文件色彩元数据（容器/码流 VUI）为 **BT.709 primaries + BT.709 matrix + limited range（4:2:0）**（transfer 按 sRGB 标记规则核对），并完成**「Mac 参考解码帧 vs Windows 预览帧 vs Windows 导出 MP4 再解码帧」三方画面对拍**：色彩块平均通道差 ≤ 5/255、无 gamma 双重转换导致的整体亮度偏移（平均亮度差 ≤ 3%）。
- **默认编码器锁定规则**：两个候选都 PASS 时优先选择 **帧数/时长精度更稳且导出速度更快** 的一个写入 §3.4 作为默认；只有一个 PASS 则锁定该一个；**两者都 FAIL 时禁止进入正式导出铺量**，回到编码层排查（或按 ADR-0001 重审条件走退路）。锁定默认编码器后须按 §6 规则复测探针 2。

### 探针 7：Mac 官方真实媒体解码与 Mac ↔ Windows 双向整包互通门禁
- **目的**：本方案最关键输入是 Mac 官方 App 真实录制的 HEVC `.mp4` 与 ProRes 422 `.mov`，最关键跨端承诺是 `.dogscproject` 整包互通——这些主张必须由**真实 Mac 官方编解码产物与 Mac 真实工程读取链**验证，合成色条或 ffprobe 不能替代。
- **大文件与参考物管理**：本探针用到的 Mac 官方录屏/导出样本（各 ≥5 秒）与解码参考帧统一放在 `Windows/artifacts/reference-media/`（已被 `.gitignore` 忽略，**绝不放进 `Shared/fixtures/` 以免突破其 512 KB 入库上限或触发 CI**），并在该目录的 `reference-manifest.json` 中登记生成器参数、色彩/像素格式元数据与每个文件的 SHA-256。
- **子门禁 A（Mac → Windows 真实 HEVC 与 ProRes 解码对拍）**：
  - 用 Mac 官方 v0.4.5 生成两段真实素材：① 默认录制的 **HEVC `.mp4`**（含音轨）工程源文件；② **ProRes 422 `.mov`**（含透明通道或 10-bit 4:2:2 色彩信息的短片素材）；
  - 预先记录其精确 `codec_name`、**`pix_fmt`（实测如 `yuv420p` 或 `yuv422p10le`）**、`color_range`、`colorspace`（matrix）、`color_primaries`/`color_trc`、精确 PTS 序列与总帧数；
  - Windows 端用锁定版本的 FFmpeg 解码为 RGB 帧送入我们的线性转换管线，与 Mac `AVAsset` 解码参考帧逐帧对拍。
  - **通过标准（预注册）**：全部帧解码数量一致、PTS 序列一一对应；HEVC 8-bit 对拍 PSNR **≥ 40 dB**、色块平均通道差 **≤ 2/255**；ProRes 422 10-bit（或含 alpha）转换后对拍 PSNR **≥ 40 dB**、色块平均通道差 **≤ 2/255**（色度 4:2:2 抽样位置与 10→8 bit 量化偏差不产生可见色带或边缘色偏）。
- **子门禁 B（Windows → Mac 真实工程读取链整包验收，不可由 ffprobe 替代）**：在 Windows 端通过真实录制/组装生成一个自包含 `.dogscproject` 工程包（`media/screen-XXXX.mp4` 内含 H.264 视频轨 + AAC 48kHz 系统声音轨、`media/microphone.m4a`、一个 HTML 动态标题与个人模板/内置标题实例、`events/pointer.jsonl`），打包传到 Mac mini 后**在 Mac 上完成以下真实链路验证（全部必须成功）**：
  1. 调用与 Mac 同版本对应的 **`ProjectStore.loadProject` / `RecorderProject` 解码链**（可直接驱动 Mac 官方 DogSC App 的 MCP `project_open` / 打开工程或等价工程加载入口，或 Mac 侧 Swift 测试宿主调用同一持久化读取函数）成功加载，无 schema/字段/UUID/枚举 `rawValue` 解码错误；
  2. Mac **`AVURLAsset`** 读取包内 `screen` MP4：能读出 `.video` 视频轨（帧数与时长符合预期）与 `.audio` 系统声音轨（非空，`timeRange` 有效），并读出 `microphone` `.m4a` 音轨；
  3. Mac 官方 DogSC **实际打开该工程并在编辑器画布渲染若干时间点**，通过 `canvas_snapshot` / 画布导出抽取画面，确认画面正常显示、无断链缺图、系统声与麦克风音轨在时间线音频计划（`TimelineMediaPlan`）中正确挂载且音量/时长合理；
  - **判定红线**：`ffprobe` 只能辅助打印流信息作记录，**任何情况下都不能替代上述 Mac 官方 `AVAsset` + 工程模型 + 渲染链验收**。
- **子门禁 C（双向整包 golden 各至少一次）**：除子门禁 B 外，还必须完成一次反向 **`Mac 官方录制工程 → Windows 版（或 Windows 工程读取器）完整打开 → 执行片段剪辑 → 导出一段 ≥3 秒 MP4`** 的端到端测试，断言导出帧数与时长误差满足 §3.4 契约、内容与 Mac 原工程对应区间一致。三组子门禁全部 PASS 才算探针 7 通过。

---

## 7. 相关源码索引（文件级引用，SSOT 追溯）
- 持久化与加载修复：`Sources/DogSCApp/Persistence/ProjectRepository.swift`、`Sources/DogSCApp/Persistence/ProjectStore.swift`、`ProjectFiles.swift`、`ProjectOpening.swift`、`Sources/DogSCApp/Persistence/ProjectSessionPersistenceController.swift`
- 工程模型与时间线：`Sources/RecorderCore/ProjectModel.swift`、`ProjectMediaModel.swift`、`MediaTimeline.swift`、`RecordingSource.swift`、`CaptureConfiguration.swift`、`OutputFrameSchedule.swift`、`VideoAudioAttachment.swift`
- 指针、VFR 与采集时钟：`Sources/RecorderCore/ZoomAnimation.swift`、`PointerTimelineAlignment.swift`、`Sources/DogSCApp/Capture/CaptureStreamCadence.swift`、`ScreenRecorder.swift`
- 渲染、质感、色彩与 HTML：`Sources/DogSCApp/MediaEngine/SharedFrameRenderer.swift`、`ScreenOpticsRenderer.swift`、`ContinuousCornerMask.swift`、`CoreImageFrameColorProfile.swift`、`TimelineCompositionBuilder.swift`、`HTMLMotion.swift`
- 导出与缓存：`Sources/DogSCApp/Export/ParallelVideoExport.swift`、`DirectExportPipeline.swift`、`PreparedMovieIndex.swift`、`PreparedVideoVault.swift`、`PreparedVideoFingerprint.swift`
- 设计系统、Agent 与本地化：`docs/design-system.md`、`Sources/DogSCAgentProtocol/AgentToolCatalog.swift`、`Sources/DogSCApp/Agent/AgentCLI.swift`、`Resources/Agent/`、`Resources/zh-Hans.lproj/Localizable.strings`、`Resources/en.lproj/Localizable.strings`
