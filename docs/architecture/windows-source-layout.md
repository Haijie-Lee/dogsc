# Windows 版源码开发工程存放契约

> `[MODIFIED 2027-01-02]` ｜ 归口：`docs/architecture/`（域当前真相单页，原地更新）｜ 建立：2027-01-02
> 适用范围：DogSC Windows 版源码在本仓库中的目录位置、命名边界、入库红线、构建产物隔离、跨平台共享资产单一真源（SSOT），以及与 Git 分支/PR 纪律的衔接。
> 姊妹篇：用户工程文件格式与存放 [project-format.md](project-format.md)；Windows 技术选型定案 [windows-tech-stack.md](windows-tech-stack.md)；功能 parity 账本 [windows-feature-parity.md](windows-feature-parity.md)；定案 ADR 与被否方案 [ADR-0001](../adr/ADR-0001-windows-port-tech-stack.md)。Git 分支与 PR 常驻纪律见根目录 `AGENTS.md` 与 [upstream-pr.md](../runbooks/upstream-pr.md)。

## 1. 仓库与分支定位

- Windows 版代码作为本 Fork 的衍生产品线，开发在主开发分支 `notes` 上进行（遵循 `AGENTS.md` 三分支模型：`main` 只做上游干净镜像，`pr/*` 只做干净 PR 出口）。
- 默认不向作者上游 `laogou717/dogsc` 提 Windows 客户端相关 PR。若未来向作者提 Mac 侧 bugfix/功能 PR，严格走「干净出口」流程，只把显式列出的 Mac 代码文件加入临时索引，`Windows/`、`Shared/` 不会进入上游 PR。
- **不改 `Package.swift`、不把 Windows 源码放进 `Sources/`**：`Sources/` 与 `Package.swift` 属于 SwiftPM 包结构，Windows 客户端使用独立构建系统（不依赖 SwiftPM 解析），保持 Mac 构建链零干扰。

## 2. 顶层目录划分（本仓库实际生效布局）

```text
dogsc/                              ← 仓库根（当前开发分支 notes）
├─ Package.swift                    ← Mac SwiftPM 定义（Windows 代码禁入）
├─ Sources/                         ← Mac Swift 源码（不动）
├─ Resources/                       ← Mac 资源与本地化字符串（共享真源，见 §5）
├─ docs/
│  └─ architecture/
│     ├─ project-format.md          ← 跨平台工程格式与用户数据存放契约
│     └─ windows-source-layout.md   ← 本文件
├─ Windows/                         ← Windows 版源码、测试、构建脚本唯一归口
└─ Shared/                          ← 跨平台双端共同消费的格式契约投影与互读测试夹具归口
```

### 2.1 `Windows/` 目录树（已建立骨架）

Git 只跟踪带 `README.md` 的目录；构建输出目录（如 `Windows/artifacts/`）存在于本地磁盘但被 `.gitignore` 忽略，不进版本库。

```text
Windows/
├─ README.md              ← Windows 工程总入口说明与目录速查（给开发者看的第一份文件）
├─ src/                   ← 全部生产源码，按域分子目录（技术栈中立的域边界，不绑死具体 UI 框架）
│  ├─ Core/               ← 纯领域模型、常量、时间线/自动运镜数据算法；对齐 Mac RecorderCore
│  ├─ Project/            ← .dogscproject 目录包读写、原子保存、版本迁移、relink/收编、目录解析
│  ├─ Capture/            ← 屏幕/窗口采集（WGC）、系统声音采集（WASAPI）、鼠标/键盘活动采集（pointer.jsonl）
│  ├─ Media/              ← 解码（HEVC/H.264/ProRes 等）、帧合成渲染、媒体缓存、成片导出（含 Native/ C++ 渲染核心子目录）
│  ├─ HtmlMotion/         ← WebView2 宿主、逐帧 seek 协议、HTML 动效与动态标题渲染桥接
│  ├─ App/                ← 应用入口、主窗口与编辑器 UI、设置页、Known Folder 与首次选盘引导
│  └─ Mcp/                ← 本地桥接客户端（loopback HTTP + Bearer Token）、stdio MCP 转发可执行程序
├─ tests/                 ← 测试工程与 golden 互读测试（目录名必须全小写 tests，见 §4）
├─ scripts/               ← 构建、测试、打包、拉取本地第三方依赖的脚本（只放脚本源码，不放二进制）
└─ artifacts/             ← 【本地生成，gitignored】编译中间产物、bin/obj 汇总、安装包、下载的 FFmpeg/WebView2 依赖等
```

> 说明：`Windows/artifacts/` 也在本地创建好了实体文件夹供立即构建使用，但它被 `.gitignore` 忽略，克隆仓库后由首次构建脚本自动 `mkdir` 重建。
> 技术栈分配已定案：域边界保持独立，具体实现为 C#/.NET 8（含 WinUI 3 上层）+ C++ D3D11 原生渲染核心（位于 `src/Media/Native/`）；各目录的 `.csproj`/`.vcxproj`、TFM 与 NuGet 依赖分配见 [windows-tech-stack.md](windows-tech-stack.md) §4。

### 2.2 `Shared/` 目录树（已建立骨架）

```text
Shared/
├─ README.md              ← 双端共享区定位与单一真源（SSOT）规则
├─ format/                ← 工程格式契约的机器可读投影归口（如未来 project.schema.json）与生成说明
└─ fixtures/              ← 跨端互读 golden 测试工程样本（最小体积、脱敏、非 .dogscproject 后缀目录名）
```

## 3. 各目录职责与「放什么 / 不放什么」契约

| 目录 | 放什么 | 不放什么（红线） |
|---|---|---|
| `Windows/src/Core/` | `project.json` 对应纯数据结构、枚举、校验规则、时间线映射、归一化坐标与自动运镜计算 | 任何 Win32 窗口句柄（`HWND`）、WGC 会话、WASAPI 接口、WebView2 类型或 UI 控件引用。该层必须可在无窗口环境下做纯单元测试 |
| `Windows/src/Project/` | `.dogscproject` 包目录读写、双快照原子保存、迁移备份、版本门控、`ProjectFiles` 等价路径解析、断链扫描/relink、打包收编、Known Folder 目录映射实现 | 录制编码器、视频帧渲染器、UI 弹窗类。目录内只做文件与模型持久化，错误以结构化异常/结果上抛给 `App` 层决定如何展示 |
| `Windows/src/Capture/` | 显示器/窗口/区域枚举与采集、系统声音与麦克风采集、鼠标轨迹与粗粒度键盘活动采集、录制会话写入 `media/` 与 `events/pointer.jsonl` | 剪辑时间线编辑逻辑、UI 窗口样式绘制。采集帧率/编码参数读取 `Core` 模型，不自行发明配置键 |
| `Windows/src/Media/` | 外部/包内媒体解码、时间线画面合成、背景与圆角/阴影渲染、字幕/贴纸叠加、导出编码（H.264/HEVC） | 把可再生成缩略图/波形/预渲染缓存写进 `.dogscproject` 包内（一律写缓存目录）；不直接改 `project.json` |
| `Windows/src/Media/Native/` | C++ D3D11 原生渲染核心源码、HLSL/`CICompat.hlsli` 着色器、纹理池与显存账本、纯 C ABI 导出（`DogSC.Media.Native.vcxproj`） | 大型 3D 游戏引擎或 XAML/WinUI 头文件依赖；直接读写 `project.json`；把编译中间产物/输出留在本目录源码树 |
| `Windows/src/HtmlMotion/` | WebView2 环境管理、按 DogSC 逐帧协议驱动 `window.dogsc.seek(t)` 与暂停/推进 Web Animations、离屏/视口截图帧回调给 `Media` | 修改 HTML 动效协议字段；绕过 `<!--dogsc-motion-v1-->` 标记约定随意执行不可控脚本 |
| `Windows/src/App/` | 程序入口、依赖组装（Composition Root）、主窗口与剪辑界面、偏好读写、目录选择对话框、relink 交互界面 | 把平台目录解析逻辑散落在各个 UI 页面里（统一调 `Project` 层的目录服务）；在 UI 代码里拼写硬编码 JSON 键名（用 `Core` 类型） |
| `Windows/src/Mcp/` | 本机回环（127.0.0.1）桥接客户端、Bearer Token 读取与传递、`agent-bridge.json` 端点解析、stdio MCP 请求转发 | 监听非回环网卡地址（禁止绑 `0.0.0.0`）；把 Token 写进命令行参数、stdout 日志、文档或提交进仓库的文件 |
| `Windows/tests/` | 纯单元测试、文件契约测试（读 `Shared/fixtures/`）、临时目录内的保存/回滚测试 | 引用开发者本机固定绝对路径的测试素材；把编译后的测试二进制或大视频提交进目录 |
| `Windows/scripts/` | 一键构建/测试/打包脚本、第三方依赖下载与 SHA-256 校验脚本 | 写死某台机器的用户名/盘符绝对路径（一律用相对脚本位置解析 `$PSScriptRoot` 等）；把下载解压出来的二进制留在脚本目录或 `src/` 里（必须落 `Windows/artifacts/` 下） |

## 4. 上游 `release.yml` 硬拒绝清单映射（最高优先级入库红线）

上游 [.github/workflows/release.yml](../../.github/workflows/release.yml) 在发布第一步执行 `git ls-files` pathspec 扫描，一旦任何被 Git 跟踪的路径命中即报错 `Local-only files must not be committed to a release.` 并终止流水线：

```bash
git ls-files -- \
  'Tests/**' 'AGENTS.md' '.env' '.env.*' '**/.env' '**/.env.*' \
  '*.p12' '*.pfx' '*.pem' '*.p8' '*.key' '*.keychain-db' \
  '*.dogscproject/**' '*.silkyproject/**' '*.log' '*.ips' '*.trace/**'
```

**关键物理事实**：Git pathspec 中不含斜杠的模式（如 `'AGENTS.md'`）会匹配**仓库任意层级**的同名文件/目录，不只是仓库根目录！`.gitignore` 只阻止未跟踪文件被 `git add` 顺带加入，用 `git add -f` 仍能把它们塞进版本库。

由此推导出本仓库 Windows 开发必须遵守的硬规矩：
1. **禁止在仓库任何子目录创建 `AGENTS.md`（包括 `Windows/`、`Windows/src/...`、`Shared/` 下）**。所有目录级开发规则与「放什么/不放什么」一律写进该目录的 `README.md`。
   - **关于根目录 `AGENTS.md` 的特殊状态**：在本分支 `notes` 上，根 `AGENTS.md` 已由用户显式跟踪作为本地常驻治理文件（上游仓库没有它，上游 `.gitignore` 里的 `/AGENTS.md` 只忽略未跟踪文件）。这是 `notes` 分支独有的刻意例外，**根 `AGENTS.md` 绝不允许进入 `main`、`pr/*` 或任何发往上游的 PR commit**。因此下文 `notes` 上的自检脚本允许命中集合里仅有已跟踪且未在本次暂存修改的根 `AGENTS.md`，但不允许任何子目录 `AGENTS.md` 或任何其它拒绝项。
   - 治理偏离说明：docs 治理宪法 §9 常规定「组件操作规则放组件 AGENTS.md」，本项目因上游 `release.yml` pathspec `'AGENTS.md'` 匹配任意层级而明确豁免——本仓库源码子目录的组件规则文件统一用 `README.md`。任何后续会话或维护者都不得在此例外下补建组件 `AGENTS.md`。
2. **测试目录固定全小写 `Windows/tests/`**，不得命名 `Tests`（Git pathspec 默认大小写敏感，避开 `'Tests/**'` 最稳妥）。
3. **测试夹具严禁直接以 `*.dogscproject/` 或 `*.silkyproject/` 目录名提交进 Git**（会命中 `'*.dogscproject/**'`）。正确做法：`Shared/fixtures/<slug>-project/` 存放普通目录里的 `project.json` 与小媒体，测试运行时复制到临时目录并重命名为 `<name>.dogscproject/`。仓库根 `.gitignore` 里也已有 `*.dogscproject/` 忽略规则。
4. **密钥/证书/日志一律不进 Git**：`.env*`、`*.p12`、`*.pfx`、`*.pem`、`*.p8`、`*.key`、`*.keychain-db`、`*.log`、`*.ips`、`*.trace/`。即便开发机上临时生成在仓库目录里也不行，跑 `git status` 后还要用 `git ls-files` 自查（见 §7 自检命令）。
5. **版本号与发版说明不动**：Windows 构建脚本不修改 `Resources/Info.plist` 的 `CFBundleShortVersionString` / `CFBundleVersion`，不在 `.github/release-notes/` 下创建文件。Windows 安装包自身的版本号写在 `Windows/` 内部配置（或构建参数传入），不污染 Mac 发版定义。
6. **第三方二进制与大型依赖不进 Git**：FFmpeg 可执行文件/dll、WebView2 运行时安装器、NuGet/CMake 下载的缓存包统一放在被忽略的 `Windows/artifacts/`（如 `Windows/artifacts/vendor/`）下。`scripts/` 里只放带官方 SHA-256 校验的下载脚本。

## 5. 跨平台共享资产单一真源（SSOT）规则

禁止「复制一份到 `Shared/` 然后两边各自改」造成双权威漂移。各共享物的唯一真源与 Windows 消费方式如下：

| 共享物 | 唯一真源（SSOT） | Windows 端消费方式 |
|---|---|---|
| `project.json` 字段结构与默认值 | `Sources/RecorderCore/` 的 Swift Codable 模型（`ProjectMediaModel.swift` 等） | 以 [project-format.md](project-format.md) 为人类可读契约镜像；`Shared/format/` 存放机器可读 schema（后续由 Swift 模型导出或经双向 golden 测试校验），C#/C++ 反序列化代码对着 schema 写 |
| 时间线/自动运镜语义规则 | `Sources/RecorderCore/` 中的纯算法文件与 [project-format.md](project-format.md) | 在 `Windows/src/Core/` 实现等价逻辑，用 `Shared/fixtures/` 的同一输入跑双端对照测试 |
| 中英界面文案 | `Resources/zh-Hans.lproj/Localizable.strings` 与 `Resources/en.lproj/Localizable.strings` | **不复制副本到 `Shared/` 或 `Windows/`**。由 `Windows/scripts/` 下的转换脚本在构建时读取上述 `.strings` 文件生成 Windows 资源文件（输出到 `Windows/artifacts/` 或生成目录并 gitignore）；若生成文件需入源码树以便 IDE 编译，生成头注明 `AUTO-GENERATED, DO NOT EDIT` 并保证 CI/本地每次构建覆盖重生成 |
| HTML 动效与动态标题资产 | Mac 工程/源码内现有 HTML 模板资产（运行时生成于工程包 `assets/` 与内置资源） | 读取同一 HTML 资产交给 `Windows/src/HtmlMotion/` 的 WebView2 渲染，不另写一套行为不同的 HTML 模板 |
| `.dogsctitle` 标题模板交换格式 | `Sources/DogSCApp/Editor/Titles/TitleTemplate.swift` 定义的编码格式 | Windows 导入导出 `.dogsctitle` 时按同一格式解析；不另造 `.wintitle` 扩展名 |

## 6. 构建产物与 `.gitignore` 契约

仓库根 `.gitignore` 已追加以下规则（本地未跟踪产物忽略；不触碰上游原有规则）：

```gitignore
/Windows/.vs/
/Windows/.idea/
/Windows/**/bin/
/Windows/**/obj/
/Windows/artifacts/
/Windows/out/
/Windows/publish/
*.user
*.suo
```

【契约要求】
- 默认构建脚本把中间产物、可执行文件、打包安装包、下载依赖全部输出到 `Windows/artifacts/` 下（或上述已被忽略的 `bin`/`obj`/`out`/`publish` 目录）。这样开发者执行 `git status` 永远只看到真实源码变更，不会被几千个编译文件刷屏。
- 清理脚本（如 `Windows/scripts/clean`）只允许删除上述 gitignored 目录内的内容，不得使用可能匹配未跟踪源码的模糊通配符（例如禁止 `Remove-Item -Recurse Windows/*`）。

## 7. 提交前自检命令（Git Bash）

每次准备 commit `Windows/`、`Shared/` 或相关 `.gitignore` 变更前，在仓库根执行：

```bash
set -euo pipefail

# 1. 上游 release.yml 拒绝清单（notes 分支唯一豁免：已跟踪且未在本次暂存修改的根 AGENTS.md；子目录 AGENTS.md 不豁免）
unexpected_private="$(
  git ls-files -- \
    'Tests/**' 'AGENTS.md' '.env' '.env.*' '**/.env' '**/.env.*' \
    '*.p12' '*.pfx' '*.pem' '*.p8' '*.key' '*.keychain-db' \
    '*.dogscproject/**' '*.silkyproject/**' '*.log' '*.ips' '*.trace/**' \
  | grep -vx 'AGENTS.md' || true
)"
if [[ -n "$unexpected_private" ]]; then
  printf 'CI-blocked paths found:\n%s\n' "$unexpected_private" >&2
  exit 1
fi
if ! git diff --quiet --cached -- AGENTS.md; then
  echo "Root AGENTS.md is staged for commit; do not mix it into shared/PR commits" >&2
  exit 1
fi

# 2. 确认没有把编译产物或依赖二进制塞进暂存区
git diff --cached --stat
test -z "$(git ls-files -- 'Windows/**/bin/**' 'Windows/**/obj/**' 'Windows/artifacts/**')"

# 3. 确认当前仍在 notes 分支
test "$(git branch --show-current)" = "notes"
```

说明：第 1 条在非 `notes` 分支（如 `pr/*` 或 `main`）上执行时，`grep -vx 'AGENTS.md'` 仍会放过根 `AGENTS.md`；因此在准备发上游 PR 时，最终判定标准必须改为直接检查干净 PR commit 相对 `upstream/main` 的差异（`git diff --stat upstream/main...<pr-commit>`），确认其中**连根 `AGENTS.md` 都不存在**。

## 8. 与 Git 纪律的衔接

- 日常在 `notes` 分支修改 `Windows/`、`Shared/`、`docs/architecture/` 后直接 `git add <显式路径>` 与 `git commit`；不要因为 `notes` 上存在这些文件而尝试切换到 `main` 开发。
- **Git 权限统一以根 `AGENTS.md` 为正主**：日常代码与文档在 `notes` 分支上按正常流程 `git add` / `git commit`；`git push`（含推送 `notes` 到个人 Fork）、`gh pr create` 及任何 GitHub 外发动作前须先获用户当次明确确认；当次用户另有明确指令时从其指令（各 `docs/` 文件不另加与根 `AGENTS.md` 冲突的 commit 限制）。
- 手动切换到 `pr/*` 干净出口分支时，`Windows/`、`Shared/` 以及未跟踪/已跟踪私有文档会按 Git 树差异变动，务必先 commit 或 stash `notes` 工作区；推荐全程停留在 `notes` 使用临时索引「干净出口」流程。
