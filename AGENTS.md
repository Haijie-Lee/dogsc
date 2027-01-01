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

## Git 分支与向上游提交 PR 纪律（常驻硬规则）

> 完整操作手册与干净 PR 生成命令模板见 [docs/runbooks/upstream-pr.md](docs/runbooks/upstream-pr.md)。本节为每次会话常驻硬规则，优先于个人提交习惯。

1. **`notes` 是日常开发主分支**：日常代码与本地文档（`AGENTS.md`、`CONTEXT.md`、`docs/research/` 等）都在 `notes` 分支上正常修改、`git add` 与 commit（文档在 `notes` 上已跟踪，直接正常提交即可）；`notes` 跟踪 `origin/notes`（个人 Fork `Haijie-Lee/dogsc`），只向 `origin` 推送。
2. **`main` 与 `pr/*` 的角色**：`main` 仅作上游干净镜像（跟踪 `upstream/main`，只用来同步作者代码）；`pr/contribution` 及 `pr/<topic>` 只作为向作者提 PR 的干净出口分支（不含治理文档），不在上面做日常开发。
3. **严禁从 `notes` 或 `main` 向上游提 PR**：向 `laogou717/dogsc` 提 PR 时 `head` 只能是 `Haijie-Lee:pr/...`；严禁把 `notes` 合并进 `pr/*`；不要点击 `notes` 分支的 `pull/new/notes` 链接或 GitHub 黄色「Open pull request」提示条去提 PR。
4. **提 PR 优先走「干净出口」流程，不离开 `notes`**：由 Agent 按手册用临时 Git 索引（`upstream/main` 干净树 + 显式代码文件路径列表）生成干净 commit 并推到 `origin/pr/<slug>`，全程停留在 `notes` 分支。若手动切到 `pr/*` 分支，`AGENTS.md` 等笔记会被 Git 暂时移出工作区（切回 `notes` 自动恢复），切分支前必须先 commit 工作区改动。
5. **禁改上游发版与私有边界**：PR 中不得含 `AGENTS.md`、`CONTEXT.md`、`docs/README.md`、`docs/learnings/`、`docs/research/`、`docs/runbooks/upstream-pr.md`，不得含 `Tests/**`（上游 `release.yml` 硬拒绝）；不得改 `Resources/Info.plist` 版本号/build 号或 `.github/release-notes/`。
6. **设计与双语同步**：改 UI 遵循并同步 `docs/design-system.md`；界面文案同步更新 `Resources/zh-Hans.lproj/Localizable.strings` 与 `Resources/en.lproj/Localizable.strings`；构建与工具链差异见 `docs/research/macos-live-verification.md`。
7. **push 与外发确认**：只向 `origin` 推送，严禁 `git push upstream`（本地已设 `upstream` push URL 为 `DISABLE`）；`git push`（含 `notes`）、`gh pr create` 及 GitHub 外发动作前须先获用户明确确认；PR 推送前必跑 `git diff --stat upstream/main...<pr-commit>` 确认只含预期代码文件。
