# Shared — macOS 与 Windows 双端共享契约区

本目录只放 **macOS 与 Windows 两端共同消费**的格式契约投影和互读测试夹具，不放任何单平台的业务源码。

## 目录结构

| 子目录 | 用途 | 边界 |
|---|---|---|
| `format/` | 工程格式契约的机器可读投影（如未来的 `project.schema.json`）与生成/核对说明 | 人类可读正主在 `docs/architecture/project-format.md`；字段行为真源在 `Sources/RecorderCore/`。禁止在此手抄一份无人核对的字段说明后不再同步 |
| `fixtures/` | 跨端互读 golden 测试样本工程（最小体积、脱敏） | 严禁以 `.dogscproject/` 目录名提交；严禁放大体积录制原片（见 `fixtures/README.md`） |

## 单一真源（SSOT）原则（防双份漂移）

1. **不在 `Shared/` 复制界面翻译文件**：`.strings` 唯一真源仍在 `Resources/zh-Hans.lproj/Localizable.strings` 与 `Resources/en.lproj/Localizable.strings`，由 `Windows/scripts/` 在构建时读取转换。
2. **不在这里存放 Mac 或 Windows 专有代码**：Swift 源码仍归 `Sources/`，Windows 源码归 `Windows/src/`。如果两端未来都用 Swift（例如 Windows 侧也评估 Swift for Windows 纯模型层），也只能通过显式只读引用或契约 schema 对接，不要破坏 `Package.swift` 的 Mac 构建。
3. 本目录内容在 `notes` 分支正常跟踪与 commit；默认不向作者上游提 PR。任何提交前都要通过 `docs/architecture/windows-source-layout.md` §7 的 `git ls-files` 拒绝清单自检。
