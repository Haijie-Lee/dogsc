# src/App — 应用外壳、UI 与设置层

本目录是 Windows 客户端的用户界面与依赖组装入口（Composition Root），把 `Core`、`Project`、`Capture`、`Media`、`HtmlMotion`、`Mcp` 组合成完整应用。

## 放什么
- 程序入口、单实例/多编辑器实例协调（Mac 每个编辑器窗口用 `--editor-session <pid> <uuid>` 绑定助手会话，Windows 若做多实例桥接需保持类似会话隔离概念）。
- 剪辑台主窗口、预览画布、时间线面板、素材库、检查器、录制条与首次权限/选盘引导。
- 设置页：默认工程保存目录（对应 Mac `projects-folder` 能力，默认走 Known Folder `FOLDERID_Videos` 下的 `DogSC\项目` 或用户选定工作盘根）、导出目录、默认编码（默认 H.264）等。
- 首次启动工作盘空间检查与引导：默认盘可用空间不足时引导用户选择非系统盘工作根目录，并把选择持久化到 `%APPDATA%\DogSC\settings.json`。
- macOS 专属工程元素的界面降级展示：例如读取到 Mac `systemImage`/`systemVideo` 壁纸绝对路径失效时显示默认图案背景并提示「原背景为 macOS 系统壁纸」，但**不自动覆盖写回 `project.json`**（见 `project-format.md` §4.3）。

## 红线
- **不在各 UI 页面里手写路径拼接**：一律调用 `../Project/` 的目录服务与 Known Folder 封装；不写死 `C:\Users\...` 或中文「视频」字面量。
- **不在 UI 代码里手写 `project.json` 字段字符串**：一律使用 `../Core/` 的强类型模型与序列化器。
- 界面文案来自构建时生成的本地化资源（由 `../../scripts/` 从 `../../../Resources/zh-Hans.lproj/Localizable.strings` 和 `../../../Resources/en.lproj/Localizable.strings` 转换生成），新增界面文案必须同时维护 Mac 侧那两个 `.strings` 真源文件，不写单语言硬编码字符串。
- UI 视觉风格遵循 `../../../docs/design-system.md` 的晴空（SkyInk / EditorTheme）色彩与层级原则，Windows 原生控件封装不得改变晴空语义色定义。

## 不放什么
- 底层采集循环、视频编码器实现、文件原子替换实现（分别归 `Capture`、`Media`、`Project`）。
