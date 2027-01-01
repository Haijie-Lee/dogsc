# src/Core — 纯领域模型与算法层

本目录对应 Mac 端的 `Sources/RecorderCore/`，是 Windows 版唯一允许同时被 UI、采集、工程读写、导出和无头测试共同引用的底层模型层。

## 放什么
- `project.json` 对应的数据结构、枚举、默认值与字段校验（契约见 [project-format.md](../../../docs/architecture/project-format.md)，Mac 模型源码在 `Sources/RecorderCore/ProjectMediaModel.swift` 等）。
- 时间线区间映射、片段拼接/剪切、主源与附加源（`additionalSources`）关系、自动运镜与缩放镜头纯计算、归一化坐标（`NormalizedPoint`）结构。
- 纯函数式的鼠标事件流（`pointer.jsonl`）解析与过滤（不依赖具体操作系统事件结构）。

## 不放什么（硬边界）
- **禁止引用任何 OS 平台 API 或第三方 UI/媒体框架类型**：不得出现 `HWND`、WGC `GraphicsCaptureSession`、WASAPI 接口、WebView2 控件、窗口消息结构、具体渲染纹理对象。
- 禁止直接读写磁盘或弹窗；所有文件读写放在 `../Project/`，编解码放在 `../Media/`。
- 时间、UUID、枚举的 JSON 序列化形状必须与 `project-format.md` §3 一致（特别是 Swift Codable 关联值嵌套结构与 ISO8601 日期字符串）。

## 开发约束
- 本层必须支持在无窗口（headless）测试进程内直接运行单元测试。
- 遇到契约未写明的字段语义，先查 `../../../Sources/RecorderCore/` 对应源码并回填 `project-format.md`，不要凭猜测加私有字段。
