# src/Media — 解码、合成渲染与导出层

本目录负责把 `Core` 时间线模型与 `Project` 解析出的素材渲染为画面帧，并导出成片。
选型与技术边界定案见 [windows-tech-stack.md](../../../docs/architecture/windows-tech-stack.md)。本目录分两层：本层为 C# 媒体封装与任务调度（`DogSC.Media.csproj`），GPU 画面合成与自定义像素着色器核心在子目录 [Native/README.md](Native/README.md)（C++ `DogSC.Media.Native.vcxproj` → `DogSC.Media.Native.dll`）。

## 放什么
- 多格式媒体解码：必须能解码 Mac 录制的 **HEVC `.mp4`** 与 **ProRes 422 `.mov`**，以及外部导入常见音视频图片格式。使用 FFmpeg（仅 **LGPL shared 构建**，严禁 `--enable-gpl` / `libx265`），不要只依赖 Windows Media Foundation 默认解码器（HEVC 扩展在 Windows 上常缺失）。
- **FFmpeg 开发期与发布期目录分离（铁律）**：开发脚本 `../../scripts/` 只把下载/解压的第三方包放在被忽略的 `Windows/artifacts/vendor/ffmpeg/`；构建或发布脚本必须把锁定版本 DLL 与许可证文件复制到应用发布目录下的固定子目录（`<AppDir>/ffmpeg/`）。运行时**只从 `AppContext.BaseDirectory`（应用自身所在目录）下的该目录按完整路径显式加载**（显式全路径加载 DLL 并预载依赖，禁止从当前工作目录解析），绝不把 `artifacts/vendor` 当成发布期运行路径——否则拷贝给别人时 `artifacts` 不存在会导致启动失败。打包验收必须包含「将发布目录复制到无源码树、无 SDK 的干净临时目录启动并完成一次导出」。
- 不支持编码的外部素材（如部分 HEIC 图片）：标记该素材离线/不可解码并给占位提示，绝不抛未处理异常导致整个工程打不开。
- 画面合成渲染：画布比例与边距（注意 Mac `CanvasStyle.padding` 默认是点单位 100 而非比例 0.08）、圆角、背景、阴影、主轨与叠加轨合成、自动运镜缩放变换、字幕与贴纸。
- 导出编码：成片默认 `.mp4`（H.264 默认，HEVC 可选），保证帧率与时长精确（对齐 `timeline` 计算，音画同步混音）。渲染 HTML 动效帧通过 `../HtmlMotion/` 接口获取，不在本目录自建浏览器实例。

## 缓存红线（重要）
- 波形、解码后 PCM、缩略图、预渲染复用段等**一切可再生成的派生缓存**必须写入 `%LOCALAPPDATA%\DogSC\Cache\`（与 Mac 把缓存放 `Library/Caches` 而非工程包的设计一致）。
- **禁止把派生缓存写进 `.dogscproject/` 目录包**污染工程体积，也禁止写入 `%APPDATA%` 漫游目录或 `Windows/artifacts/` 构建目录。

## 不放什么
- 直接改写 `project.json` 字段（修改工程模型只能通过上层编辑会话，保证 `revision`/快照语义统一）。
