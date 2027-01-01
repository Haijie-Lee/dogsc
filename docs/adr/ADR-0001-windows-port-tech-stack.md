# ADR-0001：Windows 版技术栈、原生渲染边界与上游同步模型

> 归口：`docs/adr/` ｜ 建立：2027-01-02 ｜ 状态：Accepted（用户经 `deep-probe` 三轮单题逐项选定后确认落盘）
> 当前实现参数与工程契约正主（原地更新）：[windows-tech-stack.md](../architecture/windows-tech-stack.md)。本 ADR 记录**定案理由、被否方案与重审条件**，不承担日常参数微调职责（被否方案与重审条件若变更需新建后续 ADR 或在本文标明被取代关系，遵循 docs/README.md §2/§9）。

## 1. 背景与问题

DogSC Mac 版（基线 commit `648c2d7`，v0.4.5，20.3 万行 Swift）深度绑定 Apple 平台栈：SwiftUI/AppKit、ScreenCaptureKit、Core Audio Process Tap、AVFoundation、CoreImage/Metal（含内嵌 `CIKernel` 字符串着色器）与 Sparkle。用户目标是开发一个独立的 Windows 客户端，「尽可能完整复刻」Mac 版现有功能，并沿用 `.dogscproject` 工程格式互通。作者上游 `laogou717/dogsc` 不接受 `AGENTS.md`、`Tests/**` 等本地文件，且对本仓库定位而言 Windows 版属于个人 Fork `notes` 分支上的衍生产品线。

## 2. 决策内容（用户原话确认项）

1. **Q1：核心视觉质感算法级高保真优先**。引入独立原生 GPU 渲染层复刻 Mac 自定义质感公式与透视形变；上层 UI、交互、数据模型选高效易维护的通用语言，不强求全栈统一语言。
2. **Q2：非打包（unpackaged）自包含 Win32 桌面应用优先**。本机自用为主、可小范围拷贝；不上微软商店、不套 MSIX 沙箱；初期不为代码签名/自动更新强加架构负担（预留接口）。
3. **Q3：里程碑复刻 + 核心同名映射可同步**。模型层、MCP 工具表、shader 与 Mac 源文件同名对应并记录对齐 commit；UI/线程/宿主按 Windows 最佳实践自主设计；按里程碑通过上游 `git diff` 驱动同步。
4. **总语言与渲染选型**：上层 C# / .NET 8 + WinUI 3（非打包自包含）；下层同进程 C++17 + Direct3D 11（HLSL）原生渲染核心（`DogSC.Media.Native.dll`）；WebView2 承接 HTML 动效与动态标题；FFmpeg 仅取 LGPL shared 形态做解封装/解码/封装与 AAC 编码，编码输出默认 H.264 `.mp4`。

## 3. 被否方案与排除理由

| 被否方案 | 排除理由 |
|---|---|
| 纯 C# 一层到底，靠系统/FFmpeg 现成滤镜拼画面 | 无法算法级执行 Mac 的 `CIKernel` 自定义公式，导致质感「神似但像素逻辑不同」，违背 Q1。 |
| 全 C++（Qt 或裸 Win32）写全部客户端 | 对 20 万行级功能面（复杂 Inspector、时间线、模板库、MCP）的 UI 开发效率远低于 C#，并引入 Qt 授权或原生自绘控件成本。 |
| 跨平台 UI 框架（Avalonia / Flutter / Electron） | 目标仅锁定 Windows，跨平台红利无消费者；与 WGC/D3D11 直通及 WinRT 互操作多一层障碍。 |
| Direct3D 12 或 Vulkan 作合成主后端 | 本机测试显卡为 GTX 1050 2GB；WGC 原生输出即 D3D11 纹理，D3D12 需额外显存驻留手动管理与 11on12 转换，复杂度无对应收益。 |
| 优先 MSIX 打包或上 Microsoft Store | MSIX 沙箱限制全局鼠标钩子、本地 loopback MCP、任意路径工程读写与拉起外部未打包 AI CLI 子进程，违背 Q2。 |
| 一次性纯快照复刻（无映射账本） | 后续从上游搬新功能时无文件对照关系，每次都要人工重新定位两边逻辑，违背 Q3。 |
| 全代码 1:1 机械镜像（含 UI 内部结构照抄 Swift） | 产生严重「Swift 翻译腔」，牺牲 C# 可维护性，违背 Q3 中 UI 自由设计条款。 |
| 编写通用 Swift→C# 或 CIKernel→HLSL 自动转译编译器 | 工具链本身开发成本与正确性风险远超复刻任务本身；同映射文件配合上游 `git diff` 与 AI 对照改写已足够支撑同步。 |
| FFmpeg 静态链接、GPL 构建（含 `libx264`/`libx265`）或 `FFmpeg.AutoGen` 绑定包 | GPL/`libx265` 与 DogSC MIT 上游许可冲突且涉及 HEVC 编码专利授权；`FFmpeg.AutoGen` 与特定 FFmpeg 大版本结构体布局强绑定。默认只用 LGPL shared + 自维护精简 C API 声明。 |

## 4. 重审条件（Revisit Triggers）

满足以下任一条件时，才重新打开本 ADR 的对应决策（否则不擅自重开已定方向）：

- **UI 框架重审（WinUI 3 → WPF）**：前置探针 3 证实 BuildTools 命令行无法稳定编译 WinUI 3 非打包自包含应用，或 `SwapChainPanel` 在 Win10 19043 多面板/resize 下出现不可修复的黑屏闪烁。退路固定为 WPF + `HwndHost`，不改变 `Core`/`Project`/原生渲染核心。
- **编码默认路径重审**：探针 6 证实首选编码路径无法保证强制 IDR、closed GOP 拼缝、精确帧网格或 AAC 尾部契约，则在 MFT H.264 与 FFmpeg `h264_nvenc` 之间互换默认；若两者都不满足精度契约，再开新方案评审（仍优先无 GPL 方案）。
- **整屏浮窗排除重审**：探针 4 证实 WGC 不尊重 `WDA_EXCLUDEFROMCAPTURE` 时，整屏采集后端从 WGC 切换为 DXGI Desktop Duplication；仅在两者均失败时才退化为「录制时收起/手动隐藏浮窗」。
- **上游同步模式重审**：若连续两个里程碑因同名文件映射维护成本过高而无法完成 `needs-sync` 清零，再由用户裁定是否调整映射粒度（仅可缩小强同名范围，不默认引入自动转译器）。
- **分发模式重审（非打包 → 正式签名/安装包）**：仅当用户决定向广泛陌生用户公开分发 Windows 版时触发；届时单独评估代码签名、安装器与自动更新方案（不自动转向 MSIX/商店）。
- **GPL 编码组件重审（原则上不重审）**：除非用户明确接受许可证变更或分离进程隔离方案并经法律/合规评估，否则不因编码速度原因引入 `libx265` 或 GPL 静态构建。

## 5. 后果与边界

- 正面：兼顾质感算法级保真（Q1）与上层迭代效率（C# 生产力）；非沙箱下完整保留录屏钩子、本地 MCP 与外部 AI CLI 生态；同名映射 + `source-map.json` 提供长期同步可追踪性。
- 代价：仓库内同时存在 C#（`.csproj`）与 C++（`.vcxproj`）两套编译体系，统一依赖 BuildTools `MSBuild.exe`；Core 模型层需精确实现 Swift Codable 兼容（含大写 UUID、中文枚举 `rawValue`、`SHA-256` 派生 UUID 大端字节序）并靠 golden 测试守住；渲染域需显式管理 ROI/边界模式与预乘 alpha，无 CoreImage 自动图优化。
- 配套边界：平台专属或存在系统版本门槛的功能（iOS 设备采集源、按进程系统声、Vision 美颜跟踪、ProRes 录制、隐藏桌面图标/Dock、Sparkle 更新等）的处理类别与降级提示统一以 [windows-feature-parity.md](../architecture/windows-feature-parity.md) 为验收账本。
