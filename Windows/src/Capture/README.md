# src/Capture — 屏幕、系统声音与指针采集层

本目录负责在 Windows 上实时采集屏幕画面、系统音频与鼠标/键盘活动事件，并把录制素材写入工程包规范位置。相关契约：[project-format.md](../../../docs/architecture/project-format.md) §4、§5。

## 放什么
- 显示器、窗口、区域枚举与目标选择（对应 Mac 的采集源选择，但使用 Windows 显示器设备名/句柄与窗口信息）。
- 屏幕/窗口采集：优先 Windows Graphics Capture（WGC）。处理 DPI 缩放、采集帧率（`captureFrameRate`）与采集矩形对齐。
- 系统声音与麦克风采集：Windows WASAPI（应用级系统声可用 Process Loopback，全系统声用 WASAPI loopback）；避免双路时钟漂移造成音画不同步（工程模型已提供 `sourceStartTime` / `sourceTimeScale` 对齐字段）。
- 录制视频编码写入 `media/`：Windows 默认 **`captureCodec = "H.264"`、`.mp4` 封装**（Mac 默认 HEVC 在 Windows 上解码与网页预览兼容性差，HEVC 只作可选项）。
- 鼠标钩子与粗粒度键盘活动采集，按 JSON Lines 写入 `events/pointer.jsonl`，并通过 `media.pointerEvents.relativePath` 关联。

## 红线（隐私与格式）
1. `pointer.jsonl` 中 `location.x/y` 必须是相对**被采集画面矩形**的 `0~1` 归一化坐标（多显示器负原点先减采集区左上角原点），不是整个桌面坐标。
2. `kind` 只用 `"move"` / `"leftClick"` / `"rightClick"`；`modifiers` 只用契约 6 值（Windows 映射：`Ctrl`→`control`，`Alt`→`option`，`Win`→`command`，`Shift`→`shift`）。
3. `keyboardActivity` **只允许记录契约规定的 10 种活动类别**（如 `typing`、`copy`、`save`）。严禁记录用户输入的具体字符、按键码、剪贴板文本或窗口标题（Mac 模型注释明确的隐私红线）。
4. `outsideCaptureClick` 等采集期内部状态不写进最终 `pointer.jsonl`；录制结束/异常中断时按 `recovery/` 语义写恢复清单，不留半截无法识别的包。

## 不放什么
- 剪辑界面控件、时间线撤销重做栈、非录制态的工程导出逻辑。
