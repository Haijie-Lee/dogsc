# Shared/format — 工程格式契约投影归口

本目录用于存放跨平台工程格式的**机器可读契约投影**（例如未来的 `project.schema.json`），供 Windows（C#/C++ 等）与测试工具做字段级校验和 golden 比对。

## 当前状态

- 当前工程 schema 版本：`currentVersion = 28`，`minimumSupportedVersion = 23`（定义于 `Sources/RecorderCore/ProjectModel.swift` 的 `ProjectSchema`）。
- 当前人类可读、已逐字段核实的格式与序列化契约正主：
  - [project-format.md](../../docs/architecture/project-format.md)
  - `Sources/RecorderCore/ProjectMediaModel.swift`（`RecorderProject` 自定义 `init(from:)` 与 `encode(to:)`）
- **本目录暂不存放手工拼凑的不完整 `project.schema.json`**（残缺 schema 比没有 schema 更容易误导校验器放行坏数据）。完整 JSON Schema 应在专门任务中基于 `RecorderCore` 全部相关模型导出或完整编写，并通过下面「准入条件」验证后再放入。

## 新文件放入本目录的准入条件

1. 文件名体现契约版本或范围（如 `project.schema.v28.json`），不要覆盖旧版本文件；schema 升级时新增版本文件并更新本 README。
2. 必须写明生成方式（自动导出脚本路径，或「手工对齐 + 已通过 golden 测试验证」）。
3. 至少通过以下三类验证才能视为生效契约：
   - Mac 官方版本保存的真实最小 `.dogscproject` 工程的 `project.json` 解码后符合该 schema；
   - 本 schema 生成的实例能被 Mac `RecorderCore` 的 `RecorderProject` 解码器成功解码并重新编码（`encode` → `decode` 往返无损语义）；
   - `project-format.md` §3.2 中的特殊规则（`additionalSources` 保留主源 ID `00000000-0000-0000-0000-000000000001` 不可占用、`exportSettings`/`timeline` 必填、条件省略键）在 schema 或配套校验器中正确表达。
4. 本目录文件只放文本 JSON/JSON Schema，不放二进制样例或 `.dogscproject` 目录。

## 上游同名映射账本（`source-map.json`）

本目录同时是跨版本同步映射账本 `source-map.json` 的归口位置（文本 JSON，可正常纳入 Git 跟踪，不命中上游 CI 拒绝规则）。它在首批 `Windows/src/Core/` 模型映射建立时创建，支持逐条目 `alignedCommit` / `targetCommit` / `changeType` / `renamedFrom` 追踪（含部分模块里程碑同步、上游重命名与删除 tombstone；顶层 `baselineCommit` 仅代表上一次「全部条目均已对齐」的完整里程碑 commit），格式与同步 SOP 以 [windows-tech-stack.md](../../docs/architecture/windows-tech-stack.md) §4.2 为唯一准绳，不在本文件重复维护字段细节。
