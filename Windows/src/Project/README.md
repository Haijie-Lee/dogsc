# src/Project — `.dogscproject` 工程包读写与目录服务层

本目录负责 DogSC 工程包在磁盘上的全部持久化、恢复、路径解析与用户数据目录定位。契约正主：[project-format.md](../../../docs/architecture/project-format.md)。

## 放什么
- `.dogscproject` 目录包创建、读取、`version` 门控（当前支持区间 `23...28`）、迁移前原始字节备份（`project-v<N>-before-migration.json`）。
- 原子保存与双快照轮换（`project.json` ↔ `project.previous.json`；临时文件 `.project-save-<UUID>.json.tmp`；内容无变化不轮换；旧文件验证可解码才覆盖好备份；未来版本拒绝加载且不回退旧快照写回）。
- 包内相对路径解析（POSIX `/`、拒绝 `..`、防 reparse point/symlink 逃逸出包根）与 Windows 绝对路径（盘符 `X:/`、UNC `//server/share`）识别。
- 断链重链接（包内同名唯一匹配 `relocatedRelativePath` 等价逻辑、外部素材候选搜索与手动 relink）与「打包收编（Collect to Package）」。
- Known Folder 目录解析服务：默认工程目录 `项目`、未保存工作工程（**默认与工程归档目录同卷**的同级暂存目录 `<归档根>/../未保存项目/`，保证 `flushAndMove` 同卷原子移动，禁止默认跨盘放 `%LOCALAPPDATA%` 再移去 D 盘）、导出 `导出`、共享素材、模板等目录统一由本层解析，不散落在 UI 页面里。目录移动另须遵守 `project-format.md` §3.5 的同卷限制与 `FileShare.Delete` 句柄共享约束。
- 文件名清洗（Mac 字符集 + Windows 尾随点/空格 + `CON`/`COM1` 等保留名处理 + 大小写不敏感查重 + 长度截断）。

## 不放什么
- 视频编解码、画面渲染、WebView2 控件、UI 对话框控件。读取失败返回结构化错误/结果对象，由 `../App/` 决定弹窗还是后台恢复提示。

## 测试要求
- 原子写入与备份回滚测试必须在系统临时目录（`Path.GetTempPath()` 下新建 GUID 目录）中跑，绝不读写用户真实的 `项目` 目录；测试结束清理临时目录。
