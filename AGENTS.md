# AGENTS.md — dogsc

<!-- caliber:docs-map -->
## 文档地图（docs 治理体系；宪法 = docs/README.md）

### 加载时机契约

> 本表与 docs/README.md §1 同源，以 §1 为正主——此处是指针级复述，修订先改 §1。

| 层 | 何时读 | 预算 |
|---|---|---|
| AGENTS.md（本文件） | 每会话自动 | ≤400 行 |
| 组件 AGENTS.md | 进入对应目录工作前（手动读，非自动注入） | 各 ≤80 行 |
| CONTEXT.md | 每会话自动（caliber 插件 hook 注入） | ≤120 行 |
| docs/README.md | 术语/文档位置存疑时 | ≤120 行 |
| docs/architecture/ docs/runbooks/ docs/adr/ | 任务涉及对应域时 | 按需 |
| docs/learnings/ | 追溯 why / 写新 learnings 前查重（先扫 docs/learnings/INDEX.md） | 按需 |

### 目录树

```
AGENTS.md / CONTEXT.md
docs/
  README.md       治理宪法（分类/命名/生命周期/引用纪律/delete-zone/§9 四层路由）
  learnings/      事故复盘全文 + INDEX.md（日期|文件|何时需要）
  architecture/   域当前真相单页（原地更新 + [MODIFIED 日期]）
  runbooks/       可复现操作步骤
  adr/            定案（含被否方案与重审条件）
  plans/          plan 账本（ML/L 级任务 plan 文档落盘处）
  research/       调研与真机实测研究报告（主题型 <topic>.md）
```

### 开工三问（动手前先答）

动哪些目录？→ 读对应组件 AGENTS.md（无则跳过）。动哪些机制（数据格式/协议/配置/启动顺序）？→ 查 docs/architecture/ 对应单页（无则跳过）。涉及长流程/外部系统？→ 读 docs/runbooks/ 对应本（无则跳过）。**三问全有答案才动手**；目录尚空的层答「无」即合法。

### 约定

- 组件 AGENTS.md：≤80 行/份，进目录工作前读；只写「进该目录就会踩」的操作规则。
- docs/plans/：ML/L 级任务 plan 文档归口（YYYY-MM-DD-<主题>-plan.md）。
- 维护节奏：见 docs/README.md §9（会话收尾四层路由，caliber Stop hook 机械提醒）。
- 历史名注：本层曾名「组件 CLAUDE.md」（≤1.2.0 模板），已改名「组件 AGENTS.md」；已播种项目不回改。
<!-- /caliber:docs-map -->

## 向上游提交 PR 纪律（常驻硬规则）

> 完整操作手册、命令模板与存档备份脚本见 [docs/runbooks/upstream-pr.md](docs/runbooks/upstream-pr.md)。本节为每次会话常驻硬规则，优先于个人提交习惯。

1. **三分支分工**：`main` 仅作上游干净镜像（跟踪 `upstream/main`）；`pr/contribution` 或 `pr/<topic>` 是向上游提 PR 的干净分支；`notes` 是本地笔记与 `AGENTS.md` 存档分支（永不用于提 PR，永不合并进 `pr/*`）。
2. **治理文件不入 PR**：`AGENTS.md`、`CONTEXT.md`、`docs/README.md`、`docs/learnings/`、`docs/research/` 及本手册 `docs/runbooks/upstream-pr.md` 在工作区保持未跟踪（本地 `.git/info/exclude` / 上游 `.gitignore` 忽略，切分支不丢失）；不得 commit 到 `main` 或 `pr/*`，不得在 `main` 或 `pr/*` 对它们 `git add -f`。需要存档备份时只提交到 `notes` 分支。
3. **干净独立切分支**：提 PR 的分支从最新 `upstream/main` 切出（`pr/contribution` 承接单一进行中的主题；不同并行主题另建 `pr/<kebab-slug>`，不堆进已有开放 PR 的分支，也不从含私有笔记 commit 的分支切）。
4. **禁改上游发版边界**：任何 PR 不得修改 `Resources/Info.plist` 的版本号/build 号，不得新建或修改 `.github/release-notes/`；不得提交 `Tests/**` 或 `AGENTS.md`（上游 `release.yml` 会拒绝发版）。
5. **设计与本地化同步**：改 UI 遵循并同步 `docs/design-system.md`；新增/修改界面文案必须同步 `Resources/zh-Hans.lproj/Localizable.strings` 与 `Resources/en.lproj/Localizable.strings`；工具链差异与构建验证方式见 `docs/research/macos-live-verification.md`。
6. **push 前必过差异自检**：必须先运行 `git diff --stat upstream/main...HEAD` 和 `git log --oneline upstream/main..HEAD`，确认变更只含预期代码文件、无私有笔记混入，才允许推送。
7. **推送与外发确认**：只向 `origin`（个人 Fork `Haijie-Lee/dogsc`）推送，严禁 `git push upstream`（本地已设 `upstream` push URL 为 `DISABLE`）；`git push`、`gh pr create` 及任何 GitHub 外发动作前须先获用户明确确认。

