# DogSC Windows 客户端工程目录

> 本目录存放 DogSC Windows 版的全部源码、测试与构建脚本。它是 `notes` 分支上的衍生产品线，独立于根目录的 macOS SwiftPM 包（`Package.swift` / `Sources/`）。
> 完整存放契约与入库红线正主：[windows-source-layout.md](../docs/architecture/windows-source-layout.md)；工程文件格式契约：[project-format.md](../docs/architecture/project-format.md)；技术选型定案：[windows-tech-stack.md](../docs/architecture/windows-tech-stack.md)（C#/.NET 8 + WinUI 3 上层、C++ D3D11 原生渲染核心）。

## 目录速查

| 目录 | 职责（详见各子目录 `README.md`） |
|---|---|
| `src/Core/` | 纯领域模型、`project.json` 数据结构、时间线与自动运镜纯算法（零 OS/UI 依赖） |
| `src/Project/` | `.dogscproject` 目录包读写、原子保存与备份轮换、路径解析护栏、relink 与打包收编 |
| `src/Capture/` | 屏幕/窗口采集、系统声音采集、鼠标轨迹与粗粒度键盘活动采集（生成 `pointer.jsonl`） |
| `src/Media/` | 媒体解码（含 HEVC/ProRes 兼容）、导出编码与缓存（C#），以及 `Native/` 下的 C++ D3D11 原生合成渲染核心 |
| `src/HtmlMotion/` | WebView2 宿主、逐帧 `window.dogsc.seek(t)` 协议、HTML 动效与动态标题渲染 |
| `src/App/` | 应用入口、依赖组装、窗口与编辑器 UI、偏好设置与目录引导 |
| `src/Mcp/` | 本机回环桥接客户端与 stdio MCP 转发器 |
| `tests/` | 单元测试与跨平台 golden 互读测试（必须保持小写 `tests`） |
| `scripts/` | 构建、测试、打包、拉取第三方依赖脚本（只放脚本，不放二进制） |
| `artifacts/` | **本地生成、gitignored**：编译产物、安装包、下载的 FFmpeg 等依赖统一落点（首次构建自动创建） |

## 进本目录工作前必记的 4 条红线

1. **绝不创建任何 `AGENTS.md`**（任何子目录都不行）：上游 `release.yml` 用 `git ls-files` pathspec `'AGENTS.md'` 拦截任意层级同名文件。本目录的开发规则只写各层 `README.md`。
2. **绝不提交** `.dogscproject/` 目录包、`.log`、`.env*`、证书/私钥文件、`bin/`、`obj/`、`artifacts/` 内容或编译后的 `.exe`/`.dll`。提交前跑一遍 [windows-source-layout.md](../docs/architecture/windows-source-layout.md) §7 的自检命令。
3. **不改 `Package.swift`、不改 `Resources/Info.plist` 版本号、不碰 `.github/release-notes/`**。Windows 自己的版本号配置放本目录内部。
4. **本地化与 schema 不抄双份**：中英文字符串构建时直接从 `../Resources/zh-Hans.lproj/Localizable.strings` 与 `../Resources/en.lproj/Localizable.strings` 转换生成；工程字段语义以 `docs/architecture/project-format.md` 与 `Sources/RecorderCore/` 为准。
