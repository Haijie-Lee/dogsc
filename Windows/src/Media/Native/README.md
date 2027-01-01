# src/Media/Native — C++ D3D11 原生渲染核心（`DogSC.Media.Native.dll`）

本目录存放 DogSC Windows 版的原生 GPU 合成与自定义着色器渲染核心源码，编译为 `DogSC.Media.Native.dll`，供上层 C# 封装（`../`）通过纯 C ABI 调用。

> 选型定案正主：[windows-tech-stack.md](../../../../docs/architecture/windows-tech-stack.md)（§3.1 互操作、§3.3 渲染核心）；入库与构建红线：[windows-source-layout.md](../../../../docs/architecture/windows-source-layout.md)。

## 放什么
- `DogSC.Media.Native.vcxproj`（C++17，MSVC `v143`，工具链 Windows SDK `10.0.26100.0`，平台 `x64`）与 C++ 源文件；
- `CICompat.hlsli`（`destCoord()`、`samplerTransform`/`sample` 等价采样与坐标变换公共头）与从 Mac `CIKernel` 对照翻译的同名 `.hlsl` 像素着色器；
- 图层四边形透视绘制器、像素后处理 Pass 执行器、纹理池与显存账本、预览交换链与离屏导出渲染目标管理；
- 纯 C ABI 头文件 `native_api.h`（供 C# `LibraryImport` 对照声明）。

## 硬边界与铁律
1. **异常不出边界**：所有 `extern "C"` 导出函数内部 `try/catch (...)` 兜底返回错误码；不跨边界传 C++ 容器、字符串对象或混用堆分配（Create/Destroy 配对）。
2. **唯一 `ID3D11Device` 与线程所有权**：同一进程共享同一个 D3D11 Device，但 **`ID3D11DeviceContext`（immediate context）不是线程安全的**：immediate context 的所有绘制调用与 SwapChain `Present` 必须归唯一的渲染所有者线程（或经同一串行锁保护）；工作线程不得并发直调 immediate context（需并行录制 command 时用各自的 deferred context，且 command list 只在所有者线程执行）。WGC 回调线程、导出线程不得绕过该规则直接渲染。
3. **GPU 在飞资源与租约（引用计数 ≠ GPU 已完成）**：跨语言传整数 `TextureHandle`（区分借用 `borrowed` / 持有 `owned` / 池租约 `lease`，C# 侧用 `IDisposable`/`SafeHandle` 保证异常路径确定性释放）；纹理池槽位与 staging 槽位必须关联 GPU 完成同步（如 `ID3D11Query` event / fence），**GPU 未读完前槽位不得回池复用或重写**。回读 staging 用固定数量有界槽位 + `D3D11_MAP_FLAG_DO_NOT_WAIT`（遇 `DXGI_ERROR_WAS_STILL_DRAWING` 延后处理不阻塞渲染），编码队列有界并施加背压。显存按三项联合记账：中间纹理池预算、全进程 GPU 驻留预算（含 WGC/解码/WebView2/SwapChain/在飞帧）、最大在飞帧数。
4. **设备丢失恢复**：捕获到 `DXGI_ERROR_DEVICE_REMOVED` / `DXGI_ERROR_DEVICE_RESET` 时，立即停止使用一切旧纹理句柄、清空池、重建 Device / 预览交换链 / WGC 会话；导出任务遇设备丢失应失败并清理半成品而非继续写坏帧。
5. **预乘边界、解预乘保留与线性工作空间**：工作空间为 **linearSRGB（线性光空间）**（对齐 Mac `CoreImageFrameColorProfile`）：Pass 间纹理与图层间混合使用预乘 alpha（`SrcBlend=ONE, DestBlend=INVSRCALPHA`）；但**各 `CIKernel` 内部的局部解预乘（如 `orig.rgb / max(orig.a, ...)`）与重新预乘必须逐式保留 Mac 源码，严禁删掉除 alpha 运算**（见 tech-stack §3.3 C）。8-bit sRGB 输入用 `_SRGB` SRV 硬件解码（禁 shader 二次解码），中间线性 Pass 默认 `R16G16B16A16_FLOAT`。**常规预览与导出最终输出固定为「合成到不透明背景并强制 `alpha=1` → shader 内 `linearToSrgb` → `R8G8B8A8_UNORM` RT」单一路径**（透明纹理另按标准预乘 sRGB 公式 `(linearToSrgb(rgb/a))*a` 输出）。straight→premultiplied 固定 `srgbToLinear(straightRGB) * a`（alpha 不过 gamma）。
6. **同名映射注释头**：每个翻译 shader 或对照 Mac 渲染器的 C++ 文件头部写 `// Source: <Mac仓库相对路径> @ <alignedCommit>`（该文件自身对齐的 Mac commit，见账本 `source-map.json` 对应条目），公式常量与采样结构对照保留，方便上游 `git diff` 同步；映射账本归口 `../../../../Shared/format/source-map.json`。
7. **渲染域与透视采样铁律**：中间描述携带 `sourceExtent`/`nativeExtent`/`canvasExtent`/`outputExtent`、边界模式（`transparent`/`clamp`）与 `sourceToTexture` 变换矩阵；`destCoord()` 固定使用 `SV_Position`（像素中心坐标）且 `viewportTopLeftXY=(0,0)`（整幅 viewport）、**不加减 0.5 偏移**，公式为 `local = svpos.xy`、`dest = float2(target.minX + local.x, target.maxY - local.y)`（左上像素 `svpos=(0.5,0.5)` → `dest=(target.minX+0.5, target.maxY-0.5)`，禁拿纹理局部高度代 `target.maxY`）。无限域图（纯色等）先在有限闭包内物化或程序化绘制；低分辨率预览只降允许的 canvas/输出 pass 尺寸，**不得把原生录屏像素降到显示分辨率后再做最终透视采样**。
8. **预览与导出同一核心**：导出与预览必须调用同一帧合成函数（共用同一 Device 与队列规则），仅目标输出（交换链 backbuffer 或离屏 RenderTarget）与画布输出尺寸不同，禁止另写一套导出专用简化滤镜。
9. **编译产物不入源码目录**：`IntDir`（中间目录）与 `OutDir`（输出目录）在 `.vcxproj` 中显式指向 `../../../artifacts/native/`（即 `Windows/artifacts/native/`），不在本目录留下 `.obj`、`.pdb`、`.dll` 或编译生成的头文件；HLSL 编译产物同理输出到 `artifacts/`。

## 不放什么
- 不引入大型游戏引擎或重型 3D 框架（不用 Unity/UE）；不引入 Windows App SDK / WinUI 类型（UI 绑定 `SwapChainPanel` 的桥接通过纯 COM 指针接口在边界完成，核心不依赖 XAML 头文件）。
- 不处理工程包 JSON 读写、不弹 UI 对话框、不写 Token 或日志到源码目录。
