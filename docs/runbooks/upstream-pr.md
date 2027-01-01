# Git 分支与向上游提交 PR 纪律手册

> 归口：`docs/runbooks/` ｜ 建立：2027-01-02 ｜ 当前生效模型：**`notes` 为日常开发主分支，`pr/*` 为干净 PR 出口分支**（用户 2027-01-02 明确裁定）。常驻摘要见根目录 `AGENTS.md`「Git 分支与向上游提交 PR 纪律（常驻硬规则）」节。

## 1. 上游硬约束（为什么不能把私有文档直接提 PR）

- 上游作者仓库：`https://github.com/laogou717/dogsc`（本机 remote `upstream`，只有拉权限；本地已将 `upstream` 的 push URL 设为 `DISABLE` 防误推）。
- 你的个人 Fork：`https://github.com/Haijie-Lee/dogsc.git`（本机 remote `origin`，可读写；已推送 `main`、`notes`、`pr/contribution` 三条分支）。
- 上游明确拒绝本地工作文件进入版本库：
  - `.gitignore` 忽略 `/AGENTS.md` 和 `/Tests/`；
  - `Package.swift` 注释说明回归测试留在作者本地；
  - `.github/workflows/release.yml` 发布第一步用 `git ls-files` 扫描 `Tests/**`、`AGENTS.md`、`.env` 等，命中即报 `Local-only files must not be committed to a release.` 并终止发版。

结论：你的文档和纪律都可以自由 commit 到**你自己的 Fork**（`notes` 分支），**但发往 `laogou717/dogsc` 的 PR 分支里不能带它们**。

## 2. 当前生效的分支角色（三分支模型）

| 分支 | 角色 | Git 是否跟踪 `AGENTS.md` / 调研笔记 | 远端与跟踪配置 |
|---|---|---|---|
| **`notes`**（当前所在分支） | **日常开发主分支**：写代码、改文档、记笔记都在这条分支 | **是**（已跟踪，正常 `git add` / `git commit` 即可） | 推送到 `origin/notes`（个人 Fork）；**永不直接用它向作者提 PR** |
| `main` | 上游干净镜像（同步作者代码用） | 否 | 跟踪 `upstream/main`；用 `git pull upstream main` 拉最新上游 |
| `pr/contribution`、`pr/<topic>` | **干净 PR 出口分支**（只含给上游看的代码改动） | 否 | 推送目标 `origin/pr/...`；只有这里面的分支能作为 PR 的 `head` |

### 关键物理事实（切分支时会发生什么）

- 因为 `notes` 跟踪了 `AGENTS.md` 和调研文档，而 `pr/*` 分支不跟踪它们：
  - 从 `notes` 手动 `git switch` 到 `pr/contribution` 时，Git 会把这些文件**从工作目录中移走**（它们已安全保存在 `notes` 的 commit 里，不会丢）；
  - 切回 `notes` 时它们**又会原样回到磁盘上**。
- 因此在手动切分支前，必须保证 `notes` 上的工作区改动已经 commit 或 stash，否则 Git 会拒绝切换或带来冲突。
- **推荐日常不来回切分支**：提 PR 时用下面第 3 节的「干净出口」命令，直接在当前 `notes` 工作区上生成干净提交推到 `origin/pr/...`，`AGENTS.md` 始终留在手边。

## 3. 标准提 PR 流程

### 方式一（推荐，Agent 默认执行）：不离开 `notes` 的「干净出口」流程

适用场景：你平时在 `notes` 上改代码（甚至代码和笔记混在同一个 commit 里也没关系），想向作者提一个干净 PR。下面脚本**只在 `.git/` 下用临时 index 操作**，不切分支、不动工作区、不影响 `notes` 分支指针，构建出的新 commit 的父提交就是干净的 `upstream/main`：

```bash
# 在 Git Bash 中执行。先修改这里：只列要提给上游的代码/文档路径（严禁包含任何私有笔记文件）
FILES=(
  "Sources/路径/到/你的代码.swift"
  # "Resources/zh-Hans.lproj/Localizable.strings"
  # "Resources/en.lproj/Localizable.strings"
)

git fetch upstream   # 先拉最新上游基线

BASE=$(git rev-parse refs/remotes/upstream/main)
TMPIDX="$(pwd)/.git/pr-export-index.tmp"
rm -f "$TMPIDX"
GIT_INDEX_FILE="$TMPIDX" git read-tree "$BASE"
GIT_INDEX_FILE="$TMPIDX" git add -- "${FILES[@]}"
TREE=$(GIT_INDEX_FILE="$TMPIDX" git write-tree)
PR_COMMIT=$(git commit-tree "$TREE" -p "$BASE" -m "fix: describe your change in English imperative")
rm -f "$TMPIDX"

echo "generated clean commit: $PR_COMMIT"

# 强制自检：输出这个 PR 相对上游会包含的全部文件和差异统计（确认无私有笔记文件）
git diff --stat "$BASE" "$PR_COMMIT"

# 确认输出只含预期代码文件后，推到你自己的 Fork 分支并提 PR（外发前需用户确认）
SLUG="my-topic"   # 改成本次 PR 的英文短横线主题名
git push -u origin "$PR_COMMIT:refs/heads/pr/$SLUG"
HTTPS_PROXY=http://127.0.0.1:7897 gh pr create \
  --repo laogou717/dogsc --base main \
  --head "Haijie-Lee:pr/$SLUG" \
  --title "Fix ..." \
  --body "Why / What changed / How verified (commands, screenshots, results) / Known limits"
```

后续作者要求修改：仍在 `notes` 上改代码，再次跑上面脚本（同一个 `SLUG` 会推新 commit；若因基线变动非快进被拒且确认是自己的 PR 分支，用 `git push --force-with-lease origin "$PR_COMMIT:refs/heads/pr/$SLUG"`），GitHub 上的 PR 会自动更新。

### 方式二（手动切分支，传统方式）

1. 先在 `notes` 上把当前改动全部 `git commit`（确保 `git status` 干净）；
2. `git switch pr/contribution`（或 `git switch -c pr/<topic> upstream/main`；新分支首次推送务必显式 `git push -u origin pr/<slug>`，别敲裸 `git push`）；
3. 只把代码改动挑过来：`git cherry-pick <纯代码commit>`，或 `git checkout notes -- <代码文件路径>` 后 `git add` + `git commit`（`git checkout notes -- <代码路径>` 只取指定代码文件，不会带笔记）；
4. 自检 `git log --oneline upstream/main..HEAD` 与 `git diff --stat upstream/main...HEAD`；
5. `git push -u origin pr/<slug>` → `gh pr create`；
6. 完事后 `git switch notes` 切回日常开发分支（`AGENTS.md` 自动回到工作区）。

## 4. 内容纪律（提交给上游的改动）

1. **不改版本与发版文件**：不碰 `Resources/Info.plist` 的 `CFBundleShortVersionString` / `CFBundleVersion`；不新建或修改 `.github/release-notes/`。
2. **不提交上游私有路径**：绝不提交 `AGENTS.md`、`Tests/**`（CI 硬拒绝），也不把 `CONTEXT.md`、`docs/README.md`、`docs/learnings/`、`docs/research/`、本手册混入 PR。
3. **设计一致性**：UI 改动遵循 `docs/design-system.md` 的 `EditorTheme` / `SkyInk` 语义色与组件规范；改变文档定义的行为时同步更新 `docs/design-system.md`。
4. **中英双语同步**：界面可见文案同步更新 `Resources/zh-Hans.lproj/Localizable.strings` 与 `Resources/en.lproj/Localizable.strings`（必要时含 `InfoPlist.strings`），不写单语言硬编码。
5. **聚焦与风格**：一个 PR 一个目的；commit 用英文祈使句（可带 conventional 前缀），PR 正文写清「动机 → 改动点 → 验证证据（截图/命令/结果） → 已知边界」。
6. **工具链差异**：上游用 Xcode 27（Swift 6.4）；本机 Mac mini 是 Xcode 26.3（Swift 6.2.4），当前 HEAD 有 19 处类型推断差异（见 `../research/macos-live-verification.md`）。不要把为迁就 Xcode 26.3 做的兼容标注混进功能 PR（分开提或先开 Issue 确认工具链要求）。

## 5. 同步上游代码回 `notes`（日常更新）

作者仓库更新了、你想在自己的 `notes` 分支上拿到最新代码时（笔记文件保留）：

```bash
# 确保当前 notes 工作区干净（已 commit 改动）
git switch notes
git fetch upstream
git merge upstream/main
# 如有冲突正常解决后 git commit；笔记文件上游没有，不会被删

# 想同步到 GitHub 你的 Fork 备份时（经确认后）：
git push origin notes
```

## 6. 安全与误操作恢复

- **推送范围**：永远只 push 到 `origin`（`Haijie-Lee/dogsc`）。即使 push 了 `notes` 到你自己的 Fork，**只要不用它向 `laogou717/dogsc` 发 PR**，作者仓库就完全不受影响（外人能在你公开 Fork 的分支列表里看到 `notes` 属正常现象，但上游仓库的代码、PR 和 CI 完全无感）。
- **网页防误点**：在你的 Fork 网页切到 `notes` 分支时，GitHub 可能显示黄色横幅「This branch is N commits ahead of laogou717:main → Contribute → Open pull request」，或推送日志里给 `.../pull/new/notes` 链接——**不要点**。
- **PR 里误带了文档怎么办**：若已在 `pr/*` 分支误 commit 文档，用 `git reset --soft upstream/main` 退回后重新只 add 代码文件 commit，再 `git push --force-with-lease origin <分支名>`（只覆盖自己的 Fork PR 分支，PR 会自动更新干净）。
