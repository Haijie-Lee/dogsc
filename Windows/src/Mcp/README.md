# src/Mcp — 本地桥接与 MCP 转发层

本目录对齐 Mac 端的 `dogsc-mcp` 与 `AgentBridgeServer` 架构：让外部 AI 工具（Claude Code、Codex 等）通过标准 MCP 协议驱动本机正在运行的 DogSC Windows 客户端。参考 `../../../docs/architecture/project-format.md` §7.1 目录映射。

## 放什么
- **App 内侧的桥接服务宿主**（若与主进程同程序集可在此实现服务核心）：仅监听 IPv4 回环 `127.0.0.1`（禁止监听 `0.0.0.0` 或对外网卡开放端口）；每次启动生成随机 Bearer Token 并校验请求头 `Authorization: Bearer ...`。
- **端点发现文件**：写入 `%LOCALAPPDATA%\DogSC\agent-bridge.json` 或 `agent-bridge-<pid>.json`（字段语义对齐 `../../../Sources/DogSCAgentProtocol/AgentBridgeEndpoint.swift`，含端口、token、pid、编辑器会话 id 等；如字段有平台差异需在该文件补充跨平台契约说明）。
  - 端点 JSON 文件 ACL 必须限制为仅当前 Windows 用户可读（移除继承的 `Users`/`Everyone` 读权限）。
- **独立 stdio MCP 转发可执行文件**（对标 Mac 的 `dogsc-mcp`）：作为外部 AI CLI 的子进程以 stdin/stdout 跑 JSON-RPC，读取端点 JSON 后把请求转发到 `http://127.0.0.1:<port>/rpc`，把工具结果（含文本和图片 base64）原样返回给 AI CLI。stdout **只能输出 MCP 协议帧**，任何调试日志只能写 stderr 或 `%LOCALAPPDATA%\DogSC\Logs\`。

## 安全红线
1. **Token 永不进**：Git 仓库、命令行参数（容易被进程列表看到）、URL query 参数、stdout/stderr 调试日志、文档或截图。
2. 外部工具发起的写工程操作必须遵守乐观锁 `revision` 语义（过期 `revision` 整次拒绝而非覆盖用户手改）；涉及导出文件时强制核对目标工程路径（对齐 Mac `video_export` 强制核对 `projectPath` 的护栏）。
3. 工具命名与参数语义尽量对齐 Mac 现有 52+ MCP 工具目录（参考 `../../../Sources/DogSCAgentProtocol/AgentToolCatalog.swift`），这样 Mac 上现有的 AI Skill 提示词和 MCP 工作流可以迁移复用。

## 不放什么
- 具体剪辑业务实现本体（桥接收到调用后派发回 App 内对应命令处理层执行，不在转发器里复制一份剪辑逻辑）。
