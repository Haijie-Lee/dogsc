# 向上游提交 PR 纪律与操作手册

> 归口：`docs/runbooks/`（可复现操作步骤）｜ 建立：2027-01-02 ｜ 常驻摘要同时记录于仓库根 `AGENTS.md` 的「向上游提交 PR 纪律（常驻硬规则）」节（两处若有出入，先核对用户最新裁定并同步两处）。

## 1. 为什么必须单独走干净分支（上游硬约束）

本仓库上游为 `https://github.com/laogou717/dogsc`，当前用户账号（`Haijie-Lee`）对上游只有只读权限，已在 GitHub 建立个人 Fork：`https://github.com/Haijie-Lee/dogsc`。

上游作者明确把 Agent 本地工作文件排除在版本库之外，且设有 CI 硬门：

- 上游 `.gitignore` 明确忽略 `/AGENTS.md` 与 `/Tests/`；
- `Package.swift` 注释说明回归测试集留在作者本地（公开 checkout 无 `Tests/` 也可构建）；
- `.github/workflows/release.yml` 在 Release 构建前执行：
  - 用 `git ls-files` 扫描 `Tests/**`、`AGENTS.md`、`.env` 等私有文件，命中即报错 `Local-only files must not be committed to a release.` 并终止发版。

因此：`AGENTS.md`、`CONTEXT.md`、`docs/README.md`、`docs/learnings/`、`docs/research/` 等本地 Agent 治理与调研文件**可以 commit 到自己 Fork 的专用存档分支，但绝不能进入发往上游的 PR**。

## 2. 三分支与「工作区常驻」模型

| 分支 | 角色 | Git 历史里是否跟踪治理文档 | 远端与推送规则 |
|---|---|---|---|
| `main` | 上游干净镜像（只用来同步作者最新代码） | 否 | 本地跟踪 `upstream/main`；不在其上开发、不直接提 PR |
| `pr/contribution`（及按需新建的 `pr/<topic>`） | **向上游提 PR 的干净工作分支** | 否 | 只 push 到 `origin`（个人 Fork）；PR 的 head 只从这里选 |
| `notes` | **个人笔记与纪律存档分支**（保存 `AGENTS.md`、调研报告等历史版本） | **是**（只含存档用途） | 需要云端备份时 `git push origin notes`；**永不用于提 PR，永不合并进 `pr/*`** |

### 为什么本地治理文件在工作区保持「未跟踪 + 本地忽略」？

1. 把 `AGENTS.md` commit 跟踪在 `main` 而不跟踪在 `pr/*` 时，`git switch pr/...` 会让 Git 把工作目录里的 `AGENTS.md` 删掉——到了准备提 PR 的分支上，Agent 反而读不到这份纪律。
2. 保持未跟踪（被忽略）的文件**不会随 `git switch` 删除或改动**，所以在 `main`、`pr/contribution` 或任何 `pr/<topic>` 分支上，Agent 每次会话都能读到同一份 `AGENTS.md` 纪律、`CONTEXT.md` 和 `docs/research/` 报告。
3. 本地忽略配置写在 `.git/info/exclude`（Git 本地私有忽略文件，不进入版本控制）以及上游 `.gitignore`（已含 `/AGENTS.md`），使得**连 `git add .` / `git add -A` 也不会暂存这些文件**。

当前 `.git/info/exclude` 已包含以下本地忽略条目（如需新增私有笔记目录照此追加）：

```gitignore
/CONTEXT.md
/docs/README.md
/docs/learnings/
/docs/research/
/docs/runbooks/upstream-pr.md
```

## 3. 标准提 PR 流程（从代码改动到 PR 交付）

### 场景 A：单个进行中的主题（用当前已建好的 `pr/contribution`）

当前工作分支已在 `pr/contribution` 上（基于 `upstream/main` 切出，不含治理文档）。直接改代码即可：

```bash
# 1. 核对当前分支是干净 PR 分支
git branch --show-current    # 应输出 pr/contribution

# 2. 改动代码后，显式添加代码文件（因为治理文件已本地忽略，git add . 也安全，但显式路径最稳）
git add Sources/... README.md
git commit -m "Fix ..."

# 3. push 前的强制自检（PR 在 GitHub 上实际会包含的内容）
git log --oneline upstream/main..HEAD
git diff --stat upstream/main...HEAD
# 人工确认：只有预期代码/文档文件，绝无 AGENTS.md / CONTEXT.md / 治理文件，无版本号改动

# 4. 推送到自己的 Fork（首次带 -u）
git push -u origin pr/contribution

# 5. 向作者仓库提 PR（gh 只认 HTTPS_PROXY 环境变量；本机代理为 127.0.0.1:7897）
HTTPS_PROXY=http://127.0.0.1:7897 gh pr create \
  --repo laogou717/dogsc --base main \
  --head Haijie-Lee:pr/contribution \
  --title "<英文标题>" \
  --body "<动机 / 改动点 / 验证方式与证据 / 未覆盖边界>"
```

作者要求修改时：保持在同一 PR 分支上继续修改、`git commit`、`git push`，GitHub 上的 PR 会自动更新，无需重新开 PR。

### 场景 B：开启另一个并行主题 / 新 PR（不混进旧 PR）

`pr/contribution` 若已有一个正在等待审核的 PR，**不要把无关新改动堆进去**（否则会把前一个 PR 的 commit 一起带进新 PR）。按主题从最新上游切新分支：

```bash
git fetch upstream
git switch -c pr/<kebab-slug> upstream/main
# 注意：从 upstream/main 切出的新分支默认 upstream 跟踪是 upstream/main，
# 首次推送务必显式带 origin 并加 -u（推到你自己的 Fork），不要直接敲裸 `git push`。
# 改代码、git add <代码路径>、git commit ...
git push -u origin pr/<kebab-slug>
HTTPS_PROXY=http://127.0.0.1:7897 gh pr create --repo laogou717/dogsc --base main --head Haijie-Lee:pr/<kebab-slug>
```

若代码改动之前在别的本地分支上已经做过 commit，且确认该 commit **只含代码不含治理文件**，可用 `git cherry-pick <commit>` 取到干净的 `pr/` 分支上；若混有文档文件，改用 `git checkout <旧分支> -- <代码路径>` 只取代码文件再重新 commit。

## 4. 内容纪律（给上游的代码与文案）

1. **不改版本与发版文件**：任何 PR 不得修改 `Resources/Info.plist` 中的 `CFBundleShortVersionString` / `CFBundleVersion`，不得新建或修改 `.github/release-notes/`（由作者发版时统一准备）。
2. **不碰 `Tests/**` 与 `AGENTS.md`**：上游发布检查硬拒绝这两类路径被跟踪。本地验证脚本放本地临时目录或 `docs/` 外已忽略目录，不进 PR。
3. **设计一致性**：改 UI 先读并遵循 `docs/design-system.md`，复用 `EditorTheme` / `SkyInk` 语义色与组件；若改变了文档定义的行为，同步更新 `docs/design-system.md` 对应契约条目。
4. **中英双语文案同步**：新增或修改界面可见字符串时，`Resources/zh-Hans.lproj/Localizable.strings` 与 `Resources/en.lproj/Localizable.strings` 必须同步更新（如需同步权限/名称提示则同步 `InfoPlist.strings`），不得只写中文硬编码。
5. **聚焦与提交风格**：一个 PR 聚焦一个目的；commit message 用英文祈使句（可带 conventional 前缀如 `fix(capture): ...`），参照上游 `git log` 风格。没有 `CONTRIBUTING.md` 和 PR 模板时，PR 正文写清「解决什么问题 → 改动要点 → 验证证据（命令结果/截图/测试） → 已知边界」。
6. **构建工具链意识**：上游当前按 Xcode 27（Swift 6.4，`xcode-27` CI runner）构建；本机 Mac mini 为 Xcode 26.3（Swift 6.2.4），当前 HEAD 有 19 处类型推断差异（详见 `../research/macos-live-verification.md`）。做功能贡献时，不要把「为迁就 Xcode 26.3 做的 19 处兼容标注」混进功能 PR——要么单独开一个兼容性 PR/先在 Issue 中确认工具链要求，要么在可用的更新工具链环境验证。

## 5. 推送与远程安全边界

- 本地 remote 约定：
  - `origin` = `https://github.com/Haijie-Lee/dogsc.git`（个人 Fork，可读写）；
  - `upstream` = `https://github.com/laogou717/dogsc`（作者上游；本地已将其 push URL 设为 `DISABLE` 作为防误推双保险）。
- 任何情况下不执行 `git push upstream`，也不执行指向 `laogou717` 的裸 `git push`。
- **外发确认纪律**：`git push`（首次推送新分支）、`gh pr create`、在 GitHub 上评论/关闭 Issue 等**外发动作**，执行前必须获得用户明确确认（用户已明确说「推送」或「提 PR」当次有效）。
- 误把文档 commit 进了 PR 分支且尚未 push：用 `git reset --soft upstream/main` 把分支退回上游起点（改动保留在工作区），重新只 add 代码文件 commit。
- 误推已发到 Fork、PR 已开：整理 commit 后对自己的 Fork 功能分支执行 `git push --force-with-lease origin <分支名>`，GitHub 上的 PR 会自动更新（该操作仅作用于自己的 Fork 分支）。

## 6. 笔记与文档的存档更新方法（commit 到 `notes` 分支，不动工作区）

工作区的治理文件保持未跟踪。当文档更新后想把最新内容 commit 保存到 `notes` 分支（或 push 备份到个人 Fork），**不要执行 `git checkout notes`**（会因分支间跟踪状态不同报错或覆盖文件），用下面这段「临时索引直写」命令即可在不切换分支、不碰工作区文件的前提下完成提交：

```bash
# 在 Git Bash 中执行：把当前工作区的笔记文件作为一个新 commit 写到 notes 分支
if git show-ref --verify --quiet refs/heads/notes; then
  BASE=$(git rev-parse refs/heads/notes)
else
  BASE=$(git rev-parse refs/remotes/upstream/main)
fi
TMPIDX="$(pwd)/.git/notes-index.tmp"
rm -f "$TMPIDX"
GIT_INDEX_FILE="$TMPIDX" git read-tree "$BASE"
GIT_INDEX_FILE="$TMPIDX" git add -f AGENTS.md CONTEXT.md docs/README.md docs/learnings docs/research docs/runbooks/upstream-pr.md
TREE=$(GIT_INDEX_FILE="$TMPIDX" git write-tree)
COMMIT=$(git commit-tree "$TREE" -p "$BASE" -m "docs: update local agent workspace and research notes")
git update-ref refs/heads/notes "$COMMIT"
rm -f "$TMPIDX"
echo "notes branch updated -> $(git log -1 --oneline notes)"

# 需要推送到个人 Fork 做云端备份时（经用户确认后执行）：
# git push origin notes
```

存档完成后可切回你的工作分支（`git switch pr/contribution` 或 `git switch main`），工作区里的 `AGENTS.md` 和笔记文件全程都不会变、也不会丢。

## 7. PR 合并后的收尾同步

作者合并 PR（尤其是 squash merge）后：

```bash
git fetch upstream
# 同步干净 main 到作者最新状态（仅当本地 main 无私有提交时直接快进）
git switch main
git pull --ff-only upstream main

# 已合并的旧 PR 分支可以删除本地引用（确认无误后）
git branch -D pr/<已合并分支>
```
