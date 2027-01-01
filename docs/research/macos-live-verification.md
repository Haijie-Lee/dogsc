# DogSC 在 Mac mini 上的真机运行与实测验证报告

> 主题型实测记录（原地更新）｜ 首次落档日期：2027-01-01 ｜ 被测版本：官方 Release `v0.4.5` DMG（bundle `cn.laogou.dogsc`，version `0.4.5` build `30`）
> 关联调研：[project-overview.md](project-overview.md)。本报告记录实际环境探测、源码编译尝试、官方包运行验证、MCP 自动化剪辑、原生 UI 走查与录制/自动运镜闭环的实测证据和结论边界。

## 1. 测试环境画像

### 1.1 远程 Mac 环境（经 `macmini-cli` SSH 通道访问）

- **硬件与系统**：Apple M4（arm64），内存 16 GiB，macOS **15.7.3**（24G419）；物理/桌面显示器 27 英寸（标识 `27M2N3500F`，2560×1440），桌面已登录控制台 GUI 用户。根盘数据卷可用空间约 34 GiB。
- **工具链**：`/Applications/Xcode.app` 为 **Xcode 26.3（17C529）**，`xcode-select` 已指向它；`swift --version` 为 **Apple Swift 6.2.4**；macOS SDK 版本为 **26.2**。系统装有可用的个人 `Apple Development` 代码签名证书（满足 `build-app.sh` 的 40 位 SHA-1 指纹要求）。
- **媒体工具**：`/opt/homebrew/bin/ffmpeg` 已安装（精简构建，**无 `drawtext` 滤镜**，写测试脚本时不要使用 drawtext；`ffprobe` 可用）。
- **网络与代理特殊状态**（重要环境事实）：
  - 该 Mac 上 Clash Verge（`verge-mihomo`）开启 TUN Fake-IP 模式（`github.com` 解析为 `198.18.0.15`），但出站代理节点在测试当时握手即断（`SSL_ERROR_SYSCALL`），导致 Mac 直接访问 GitHub / GitHub Releases 失败（`HTTP=000`）；git 全局配置里遗留的旧代理 `127.0.0.1:7890` 端口未监听。
  - **可用方案**：Windows 工作机本机的代理 `127.0.0.1:7897` 可正常访问 GitHub（HTTP 200）。因此大件下载在 Windows 侧经该代理完成、核对官方哈希后经局域网 `scp` 传入 Mac；源码通过 `git archive HEAD` 管道传给 Mac 解开，不依赖 Mac 外网。
- **远端命令执行坑（实测踩坑，已按规范记入 macmini-cli 的 IMPROVEMENTS.md）**：
  - 通过 `mm-run.ps1`（`bash -s` stdin 喂脚本）执行含 `ffmpeg` 的脚本时，必须加 **`ffmpeg -nostdin`**，否则 ffmpeg 会抢占 bash 的 stdin 并吞掉后面的脚本行（造成 `mo-footage.mp4: command not found` 之类残片报错）。
  - `git archive | ssh 'tar -x -'` 这类 stdin 数据管道**不能**在 ssh 后加 `< /dev/null`，否则 tar 从空流解出 0 个文件却返回退出码 0（bsdtar 对空流默认不报错）。传完务必核对文件数（本次核对为 627 个 `.swift` 文件）。

### 1.2 初始 TCC 与桌面状态

- 初始 SSH（`sshd`）会话**没有**屏幕录制与辅助功能权限：现象为 `screencapture -x` 退出码为 0 但**只拍到桌面壁纸**（所有应用窗口被系统抹掉，PNG 仍有约 7MB，极易误判为有权限）；`screencapture -l <wid>` 明确报 `could not create image from window`。
- 测试中经用户在 Mac 的「系统设置 → 隐私与安全性」界面手动授权后：
  - `DogSC`（`cn.laogou.dogsc`）：屏幕录制（ScreenCapture）与辅助功能（Accessibility）均为允许（`auth_value=2`）。
  - `sshd` 屏幕录制一度授权无效：原因是 macOS 15 上 launchd 的 `system/com.openssh.sshd` 入口是 **`/usr/libexec/sshd-keygen-wrapper`**，会话子进程为拆分后的 **`/usr/libexec/sshd-session`**；只在列表添加 `/usr/sbin/sshd` 不会匹配 TCC 检查的二进制身份。用户在「屏幕与系统音频录制」与「辅助功能」中添加 `/usr/libexec/sshd-keygen-wrapper` 和 `/usr/libexec/sshd-session` 后，经 `sudo launchctl kickstart -k system/com.openssh.sshd` 重启服务（SSH 瞬断数秒自动恢复），实测 `CGPreflightScreenCaptureAccess=1`、`AXIsProcessTrusted=1`，之后全屏与按窗口 ID 截图、AX 控件遍历和 `CGEvent` 模拟鼠标键盘全部可用。

## 2. 源码编译尝试记录（Xcode 26.3 / Swift 6.2.4）

### 2.1 Sparkle 离线接入方法（仅改 Mac 隔离测试副本）

测试源码放在 Mac 的 `~/dogsc-eval/repo/`（通过 `git archive` 精确导出 `648c2d7`）。由于 Sparkle 是 binaryTarget（官方 zip 托管在 GitHub Releases），Mac 直连 GitHub 不可用，采用以下零篡改方案：

1. 在 Windows 经代理下载官方 `Sparkle-for-Swift-Package-Manager.zip`（约 11 MB），核对官方 SHA-256 `cb6fdbdc8884f15d62a616e79face92b08322410fd2d425edc6596ccbf4ba3b0` 一致后传至 Mac，并用 macOS 原生 `ditto -x -k` 解压（保留所有可执行权限，避免 Python `zipfile` 丢失 XPC/Autoupdate 执行位）。
2. 放入测试副本的 `Vendor/Sparkle/Sparkle.xcframework`，在 `Vendor/Sparkle/Package.swift` 声明同名本地包 `Sparkle`（`.binaryTarget(name: "Sparkle", path: "Sparkle.xcframework")`）。注意：SwiftPM 对 `http://` 远程 binaryTarget 会报 `invalid URL scheme ... valid schemes are: 'https'`；本地 `path` binaryTarget 直接引用源路径、不生成 `.build/artifacts` 副本。
3. 只在测试副本中把根 `Package.swift` 的 Sparkle 依赖改为 `.package(path: "Vendor/Sparkle")`，并把测试副本 `build-app.sh` 里的 `sparkle_source` 一行指向 `$project_root/Vendor/Sparkle/Sparkle.xcframework/macos-arm64_x86_64/Sparkle.framework`（原文件备份于 `~/dogsc-eval/Package.swift.orig` 和 `build-app.sh.orig`）。`swift package resolve` 通过。

### 2.2 编译结果：19 处类型推断错误（非缺 API）

以 `DOGSC_SIGNING_IDENTITY=<本机证书指纹> bash build-app.sh` 启动 Release 编译。C 模块与 `DogSCAgentProtocol` 编译通过，进入 `RecorderCore` 和 `DogSCApp` Swift 类型检查后失败退出（`EXIT=1`）。按 `(文件, 行, 列, 错误信息)` 四元组精确去重统计日志（正则匹配 `^(/[^:]+\.swift):(\d+):(\d+): error: (.*)$`），共 **19 处真实错误，分布在 17 个 Swift 文件中，没有任何 `cannot find ... in scope` 或 SDK 符号缺失**。四类明细如下：

- **混合数值运算符歧义（8 处，8 个文件）**：`ambiguous use of operator`（`'/'` 2 处、`'-'` 3 处、`'*'` 1 处、`'+'` 2 处）。
  - 涉及文件：`Sources/DogSCApp/Agent/AgentActivityViews.swift`、`Sources/DogSCApp/Capture/RecorderSetupSurface.swift`、`Sources/DogSCApp/Capture/RecorderViews.swift`、`Sources/DogSCApp/Editor/Canvas/CanvasOverlayAlignment.swift`、`Sources/DogSCApp/Editor/Inspector/EditorInspectorMediaControls.swift`、`Sources/DogSCApp/Editor/Library/EditorMediaFolders.swift`、`Sources/DogSCApp/MediaEngine/ScreenOpticsRenderer.swift`、`Sources/DogSCApp/ProjectLibrary/ProjectTrace.swift`。
- **可选值未解包推断差异（3 处，2 个文件）**：`value of optional type 'CGFloat?' / 'Double?' must be unwrapped`。
  - 涉及文件：`Sources/DogSCApp/Editor/Library/EditorLibraryPanel.swift`（同一行 2 个列位置各报 1 次）、`Sources/DogSCApp/Editor/Timeline/EditorKeyboardTimeline.swift`（1 处）。
- **返回元组/字典 Values 类型转换不匹配（3 处，2 个文件）**：`cannot convert` 错误——元组 `(Contour, Double)` 无法直接推断为 `(key: Contour, width: CGFloat)`；`[String]` 与 `Dictionary<String, String>.Values` 双向转换不匹配。
  - 涉及文件：`Sources/DogSCApp/Editor/Timeline/EditorTimelineOverlayTracks.swift`（1 处）、`Sources/DogSCApp/Editor/Titles/TitleDesign.swift`（同一行 2 个方向转换各报 1 次）。
- **SwiftUI 复杂表达式类型检查超时（5 处，5 个文件）**：`the compiler is unable to type-check this expression in reasonable time`。
  - 涉及文件：`Sources/DogSCApp/DesignSystem/EditorActionMenu.swift`、`Sources/DogSCApp/Editor/Library/EditorTitleSceneShelf.swift`、`Sources/DogSCApp/Editor/Shell/EditorView.swift`、`Sources/DogSCApp/Editor/Timeline/EditorTimelineView.swift`、`Sources/DogSCApp/Export/ParallelVideoExport.swift`。

**根因判定**：当前 v0.4.5 源码按 **Swift 6.4（Xcode 27，`xcode-27` CI runner）** 编译器行为编写——`Package.swift` 内含 `compiler(>=6.4)` 专属 flag 分支，作者本机工具链高于 README 所写的「Xcode 26+」。Xcode 26.3（Swift 6.2.4）在 CoreGraphics 混合数值重载、`??` 可选提升和 ViewBuilder 类型推导速度上与 6.4 存在差异。若要在此机编出 `DogSC Dev`，需仅在测试副本中对上述 19 处加显式类型标注/拆分子表达式（纯兼容标注，不改行为），或将功能 PR 与编译器适配分开。本次未修改源码语义、未强行推进 Dev 编译，转而运行官方发布包做全功能实测。

## 3. 官方 v0.4.5 DMG 核验与启动

- **完整性与签名核验**：`DogSC-v0.4.5-macOS.dmg`（约 52 MB）下载后 SHA-256 为 `e1bcf5da106c085c09603c6aaf8a8ebb9d925cfde6cc51e32ee3b4c41e4531d5`，与 GitHub Release API 返回的官方 `digest` 完全一致。挂载后 `ditto` 拷贝到独立测试目录 `~/dogsc-eval/official/DogSC.app`（未放入 `/Applications`）。
  - `codesign` 信息：`Identifier=cn.laogou.dogsc`、`flags=0x10000(runtime)`、签名链 `Apple Development: laogou717@icloud.com` → `Apple Worldwide Developer Relations` → `Apple Root CA`。
  - `spctl -a -vv` 输出 `rejected`（未公证）。对已核对官方哈希的这一测试副本执行 `xattr -dr com.apple.quarantine` 后正常启动运行（未关闭系统 Gatekeeper）。
- **首次启动权限引导门**：即便后来在系统 TCC 中给 DogSC 授予了屏幕录制和辅助功能，DogSC 重启后仍停在 874×520 的权限引导窗口，录制条 `visible: false`（`recording_status` 返回 `needsSetup` 与 `Show the DogSC recording bar and complete permissions in DogSC`）。原因是应用本地引导标记 `permissions.required-onboarding-completed` 未写入（`AppModel.swift` 中的 `showsRequiredPermissionGate` 同时检查本地完成标记与实时权限）。
  - 处理：在系统两项权限已确认为允许的前提下，通过 `defaults write cn.laogou.dogsc permissions.required-onboarding-completed -bool true` 写入该应用内偏好并用正常退出 + 重启 App 使其重新初始化，随后录制条 `visible: true`、识别到显示器列表，进入可选目标状态。用户随后也在屏幕上手动配合完成了界面确认。

## 4. 外部 MCP 工具链路实测（`dogsc-mcp`）

所有 MCP 调用均通过官方包自带的 `~/dogsc-eval/official/DogSC.app/Contents/MacOS/dogsc-mcp` 发送标准 JSON-RPC `tools/call` 请求（单行 stdin，读取匹配 `id` 的 stdout 响应）。`InstalledApplication` 严格按可执行文件所在 `.app` 路径与 bundle id 匹配运行实例，因此天然绑定官方版而非其他副本。

- **基础与项目操作**：`app_status` 返回 `bundleID: cn.laogou.dogsc, version: 0.4.5, running: true`；`project_create` 传 `title`、`aspectRatio: "16:9"`、`frameRate: 30` 和本地视频绝对路径 `paths`，成功创建工程（默认保存到 `~/Movies/DogSC/项目/<标题>.dogscproject`）、复制媒体进 `media/`、铺入主轨并打开到编辑器（返回 `editorReady: true`）。
- **剪切口误（ripple）**：对主轨 10.0s 片段执行 `timeline_cut`（`ranges: [{start: 3.5, end: 4.5}]` + 最新 `revision`），返回 `appliedRanges`、`removed: 1`、`removedSeconds: 1`，随后主轨变为两段连续区间 `[0, 3.5]` 与 `[3.5, 9]`，`outputDuration` 精确为 **9s**。
- **画面外观与双语字幕**：`settings_set`（JSON patch，与 `settings_get` 同构）写入动态流体背景 `{"kind": "dynamicFlow", "dynamicPreset": "极光流体星云"}` 与正确的点单位参数（`padding: 96, cornerRadius: 28, borderWidth: 2.5, borderHex: "#FFFFFF", shadowStrength: 0.45`）全部生效。`subtitles_set` 写入 3 句含 `secondary` 的第二语言字幕，`subtitles_style` 设置 `fontScale`（画布高度比例）、`bottomMargin`、`backgroundOpacity`、`showsSecondary: true` 后双语并排渲染清晰。
- **运镜、3D 与光影**：`zoom_add`（指定 `start/end/x/y/scale/transition`）生成手动缩放，实测 1.6× 焦点缩放推进到目标弹窗区域；`motion3d_add`（`rotationX/rotationY/scale`）产生明显梯形透视切边，且字幕与贴图保持平面独立不被拉伸；`highlight_add` 的 `blur` 毛玻璃模糊块位置与 `x/y/w/h` 参数精确一致（边界伪影见第 7 节）。
- **标题模板机制（关键参数约束）**：
  - `title_list` 返回 32 款内置标题（带 `id` 如 `opening`、`typewriter`、`profile`、`bars`、`insolent`、`holdThree` 等、`name`、`category`、`duration`、`placement`），**内置 id 不是 UUID，不能直接传给 `title_place`**；`title_place` 要求个人模板的精确 `id`（UUID）和 `digest`。
  - 正确流程：`title_create` 传 `baseID` 为内置场景 id（如 `"profile"`）+ `fields` 改字 → 自动保存为个人模板并返回新 `id` + `digest` → 再调 `title_place(id, digest, start, placement, revision)` 放入时间线。实测改编内置人物名条（字段键名 `姓名`、`身份`，受字数限制）与从零 `layers` 创建蓝色圆角条+文字标题均成功，个人模板数在 UI「我的模板」中显示为 2（与放置互不影响，模板 `placed` 状态独立于已放片段）。
  - **踩坑参数约束**（由源码 `AgentTitleTools.swift` 与 `TitleDesign.swift` 验证）：
    - `title_create` 如果传了 `muted` 或 `volume`，则强制要求 `motion.clip.soundtrack` 非空。因此空白模板若不要声音，应只传 **`sound: "none"`，且不要同时传 `muted` 或 `volume`**，否则报「请选择可读取的短音效文件」。
    - 图层 `radius` 是 **0~0.5 的归一化圆角比例**（默认 `0.18`），不是点像素；传 `16` 会被 `check()` 拒绝并报「无法读取标题模板，请检查文件是否完整」。`weight` 合法范围 100~900，`width/height` 范围 0.002~1。
- **贴图与配乐**：`sticker_list`（query 支持中英文）返回贴纸 `stickerID` 与 motion 参数；`timeline_add_sticker` 用 `stickerID: "ink.arrow.sketch"` 放置手绘箭头成功，画面呈现自然手绘弧度与笔触。`timeline_add_audio` 传本地音频绝对路径、`kind: "music"`、`volume`、`fadeIn/fadeOut` 成功放入独立音乐轨（按素材自身时长铺入）。`marker_add` 加范围/点标记成功（`hasNote: true`），时间线标尺显示空心书签，且不写入导出成片。
- **HTML 动效实测**：`html_create` 传完整 HTML（含 `<!--dogsc-motion-v1-->` 和 `window.dogsc.seek(t)`）放在 `placement: "overlay"` 上。DogSC 返回的 `motionReview` 显示 `samples: 21, observedMotion: 0.8`（动效审查器采样 21 帧判定有真实位移）。在成片时刻 `t=8.4s`（对应片段本地时间 `1.5s`）抓 `canvas_snapshot`，画面中进度百分比显示 **83%**，与 JS 公式 `(1.5-0.25)/1.5 = 83.33%` 精确一致，证明逐帧时间注入精确可靠。用 `timeline_update`（参数 `changes: [{id, patch}]`，patch 形状同 `timeline_inspect` 的 `value`，如 `position`、`width`）调整位置后生效。

## 5. 原生 UI 走查与截图发现

授权 `sshd` 屏幕录制与辅助功能后，通过 `AXUIElement` 遍历（无参数读取即可拿到全部按钮的 `AXTitle`/`AXDescription`/位置尺寸）+ `CGEvent` 模拟真实鼠标点击坐标，完成了原生界面走查并逐张保存高清窗口截图（2560×1330，存于 Windows 交付目录 `E:\WorkSpaces\DogSC\dogsc-eval-output\`，见第 8 节）：

1. **剪辑台主界面与多轨时间线**：深色主题（面板近 `#141414`）。左侧竖排依次为「素材 / 标题 / 字幕 / 贴图 / 配乐 / 助手」，底部有录制圆环（悬停显示「隐藏录制条」提示）、最近项目入口和网格/列表切换。右栏「画布」检查器按「背景、布局、样机 / 光标、运镜、画面效果」行式分组，选中片段时顶部标「第 1 段 0:00.00 – 00:03.50 · 继承全片」及运镜汇总「缩放 1 处 · 3D 1 处」。时间线上我们添加的所有轨道类型分层显示正常：手绘贴图条、两段标题条、HTML 动效条、字幕条、被剪开的两段画面（标「第 1 段 3.5s」「第 2 段 5.5s」带波形与切缝）、`1.6x` 运镜曲线块、`Glass` 音乐波形轨以及标尺上的书签。
2. **标题库面板**：四款基础字样卡片（`STUDIO`、`片名`、`01 / 开场`、`尾声`）+「我的模板（2）」+ 7 个内置分类（数量合计 32），与 `title_list` 数量一致。
3. **字幕面板**：逐句列表显示起始时间与文字（如 `00:00.20 看这里，点击即可自动放大`），顶部有「+ 在播放头添加」与「全部字幕的样式」入口。
4. **贴图面板**：常用标注快捷行 + 8 类目录（指示箭头、鼠标指针、重点标记、划线强调、步骤编号、标注气泡、演示效果、我的贴图），行内并排展示三种风格预览。
5. **配乐与音效面板**：内置原创配乐「低空飞行（00:48）」「夜间电台（00:48）」、短音效「玻璃和弦」「轻扫」均带真实波形和 `+` 插入按钮，下方列出「时间线上的音频」。
6. **AI 助手面板（内置 vs 外部差异实证）**：
   - 面板标题「连接剪辑助手」，实时探测本机状态：**Codex「未安装」**（按钮「安装」）、**Claude Code「未登录 v2.1.158」**（按钮「登录」，准确识别出 `~/.local/bin/claude` 版本号 `2.1.158` 但登录态未就绪）、**Antigravity CLI「未安装」**（按钮「下载」）。
   - 底部「从其他应用编辑 DogSC」下有「复制接入说明」按钮。
   - 结论：在 DogSC 左栏内置「助手」里直接对话剪辑，需要先登录本机的 Claude Code 或安装/登录 Codex；而通过外部 `dogsc-mcp`（本报告全部 MCP 操作的方式）由外部已登录助手或脚本驱动，**完全不依赖内置助手的登录状态**。
7. **项目库独立窗口**：尺寸 1000×640，「文件夹」区带贴纸插画引导卡；「最近打开」列出工程封面缩略图（含 `00:09` 时长角标和相对时间），首行自动展开**轨迹预览条**（蓝条、切点刻度与下方运镜曲线），右侧显示「从 00:02 继续」（验证重开工程记住上次播放头位置），另一行显示「继续剪辑」。
8. **录制条**：358×56 pt 圆角黑色胶囊。实测图标状态与后端轨道完全同步：「屏幕 ⇅」来源切换、麦克风图标带斜杠（`microphone: false`）、摄像头带斜杠（`camera: false`）、扬声器无斜杠（`systemAudio: true`）、`···` 更多菜单、右侧蓝色录制圆环；下方紧贴快捷条「项目库 | 隐藏录制条」（与 `design-system.md` 一致）。
9. **上下文 UI 引导细节**：生成自动运镜后，时间线左上方自动浮现蓝色小气泡「**AI · 查看鼠标轨迹**」，右栏「运镜」显示「缩放 5 处」。

## 6. 真录屏、暂停续录与自动运镜闭环

### 6.1 录制准备与状态机

- `app_launch(showRecorder: true)` 显示录制条后，`recording_status` 给出可用显示器列表（本次仅 1 台显示器：`id: 3`，2560×1440，名称 `27M2N3500F`）。
- `recording_prepare(source: "display", targetId: 3)` 返回 `state: "ready"`、`canStart: true` 及 60 秒有效的 `planId`；输入状态为 `frameRate: 60`、`microphone: false`（默认关麦克风，安全无环境人声录入）、`camera: false`、`systemAudio: true`（scope `all`）。
- `recording_start(planId)` 返回 `recordingId` 和初始 `state: "preparing"`，需轮询 `recording_status(recordingId)` 至 `state == "recording"` 后再执行演示动作（遵循 Skill 文档契约）。
- 停止用 `recording_control(recordingId, action: "stop")`（经 `finishing` 到 `completed`），`canEdit: true` 后用 `action: "edit"` 进入编辑器，等 `app_status.editorReady == true` 后即可读时间线或抓画布。

### 6.2 暂停续录精度实测

- 一次录制墙钟约 12.5 秒，中途执行一次 `pause`（经 `transitioning` 到 `paused`）并在暂停期间打开一个访达主目录窗口（让屏幕状态发生改变），约 2.9 秒后执行 `resume` 再回到 `recording`，随后 `stop`。
- 结果：工程自动命名为 `屏幕 · 2027-01-01 23-25-06.dogscproject`，主轨为**单一连续片段** `[0, 9.8317]`（暂停的约 2.9 秒被干净剪掉，未留空隙也未拆成需要手动合并的多段主轨）。暂停期间打开的访达窗口在恢复后画面里出现，暂停动作本身画面未入片。
- 排除规则实测修正：录制画面排除了录制条和控制浮窗，但**未最小化/不在屏外的 DogSC 主编辑窗口会被正常录进全屏画面**（后续自动运镜录制中出现了「屏幕里套 DogSC 编辑器界面」的画面）。无鼠标点击的录制自动生成 `zooms` 数量为 **0**（不乱加镜头）。

### 6.3 真实点击 → 自动运镜（AutoZoomPlanner）实证

- 通过 `CGEventPost` 模拟鼠标平滑移动（`glide` 插值）与 **6 次间隔约 2.5 秒的真实左键点击**，录制约 17 秒并进入剪辑台（工程 `屏幕 · 2027-01-01 23-38-19.dogscproject`，`outputDuration = 17.065`）。
- `pointer_events` 返回 **6 条 `kind: "click"` 事件**，归一化坐标与点击像素/屏幕尺寸换算误差 **< 0.001**（例如 `(550,350)` → `(0.215, 0.243)`，`1780,880` → `(0.695, 0.611)`）。
- `timeline_get` 自动生成 **5 段 `automatic: true` 的缩放镜头**（第 6 次点击在靠近末尾的位置未单独成镜）：每段 `scale: 1.6`、`easing: "弹簧"`、`enterDuration: 0.7`、`exitDuration: 0.7`；前 5 段镜头的焦点 `(x, y)` 逐段精确等于前 5 次点击位置；`zoomJoins` 显示相邻镜头间自动保留约 `0.67s` 的 1× 原景间隔（`fullFrameHold`），推近起点略早于点击时刻。
- 抓取的缩放时刻 `canvas_snapshot` 确认画面真实推进放大；原生 UI 时间线运镜轨出现 5 个 `1.6x` 镜头块。

## 7. 导出验证与 highlight 伪影边界分析

### 7.1 MP4 导出实测

- 外部 MCP 调 `video_export` **必须带 `projectPath`**（即使 Schema 的 `required` 只列了 `revision`），否则返回错误 `Pass the current projectPath from app_status.`；这是作者防止外部助手在用户切换工程后误导出的安全设计。带上从 `app_status` 核对的 `projectPath` 后，用 `timeline_get` 最新 `revision` 提交导出并轮询 `video_export_status`（`waitSeconds: 10`）均一次完成：
  - 包装剪辑工程（9.0s）：导出到 `~/Movies/DogSC/导出/DogSC-MCP-Demo-Final.mp4`，`ffprobe` 检测为 **duration `9.000000`、1920×1080、30/1 fps、精确 270 帧、H.264 + AAC（2 声道、48000 Hz）**，大小约 9.28 MB（约 8.25 Mbps），音频 `volumedetect` 均值 **−18.4 dB**、峰值 **−4.9 dB**（配乐与原声真实混音）。抽帧核对确认标题、人物名条、双语字幕、HTML 动效全部编码进成片，与预览一致。
  - 自动运镜录屏工程（17.065s）：同样一次轮询即完成，导出为 `DogSC-AutoZoom-Demo.mp4`（保持原始画质设置，文件约 38 MB），画面包含 5 段自动缩放运镜。

### 7.2 `highlight_add` 底部伪影的精确边界（对照实验）

- **初次观察现象**：在「通过 `project_create(paths:)` 导入 ffmpeg 合成视频（图片 zoompan 生成）后转成录屏源」的工程里，加上 `highlight_add`（`blur` 或 `spotlight`）后，除模糊块本体位置正确外，画布底部出现了额外的一排浅色小矩形块或一块白色圆角矩形。
- **对照实验**：
  - 同工程 `view: "source"` 未合成原片视图（`t=7.5`、`t=8.4`）无异常 → 排除源素材画面自带；
  - 用 `timeline_remove` 移除两个 highlight 后，同一时间点的 `canvas` 画面底部立即恢复干净 → 确认伪影由 highlight 效果层产生；
  - **换到原生 ScreenCaptureKit 真录屏工程**重测同样类型的 `blur`（`x=0.25, y=0.3, w=0.2, h=0.2`）和 `spotlight`：模糊块位置精确、**底部完全干净无白块**；聚光 `spotlight` 四周压暗、中心提亮也完全正常（测试后已清理这两个测试效果恢复工程）。
- **结论边界**：highlight 功能本身在原生录屏主路径上表现正常；底部浅色块伪影**仅在外部视频导入转换的录屏源路径下复现**，疑似该路径下 highlight 遮罩/模糊层在画布边缘的采样或区域合成处理问题。若要向上游反馈/修 PR，建议先用最小外部导入视频复现并附上两组对比截图（见第 8 节本地证据）。

## 8. 证据文件与保留现场索引

### 8.1 Windows 工作机交付目录（可直接查看）

目录：`E:\WorkSpaces\DogSC\dogsc-eval-output\`（位于本仓库外层，不污染 git 工作区）

- 成片视频：
  - `DogSC-MCP-Demo-Final.mp4`（9s 多轨包装剪辑成片）
  - `DogSC-AutoZoom-Demo.mp4`（17.065s 含 5 段自动运镜的真录屏成片）
- 原生 UI 高清实拍（2560×1330 PNG，除注明外）：
  - `ui-01-editor-main-timeline.png`（剪辑台主界面与多轨时间线）
  - `ui-02-titles-library.png`（标题库：4 基础 + 我的模板 + 7 分类）
  - `ui-03-subtitles-panel.png`（字幕逐句校对）
  - `ui-04-stickers-panel.png`（贴图分类面板）
  - `ui-05-music-sound-panel.png`（配乐与音效面板）
  - `ui-06-ai-assistants-panel.png`（AI 助手探测状态：Codex 未安装 / Claude Code v2.1.158 未登录 / Antigravity 未安装）
  - `ui-07-project-library.png`（项目库窗口，含轨迹预览与「从 00:02 继续」）
  - `ui-08-recorder-bar-closeup.png`（录制条 358×56 特写 + 快捷条）
  - `ui-09-editor-with-recorder-bar.png`（录制条悬浮在剪辑台上的全景）
  - `ui-10-auto-zoom-generated.png`（自动生成 5 个 1.6x 镜头块与「AI · 查看鼠标轨迹」提示气泡）
- 内部合成画布图（`canvas_snapshot` 输出 JPEG）与问题对照：
  - `canvas-01-chapter-title.jpg`（流体背景+圆角卡片+章节蓝条+双语字幕）
  - `canvas-02-zoom-arrow.jpg`（缩放中手绘红箭头保持独立锐利）
  - `canvas-03-profile-title.jpg`（人物名条「老狗 / DogSC 创作者」与字幕错层）
  - `canvas-04-3d-perspective.jpg`（3D 透视下字幕保持平面）
  - `canvas-05-html-motion-before-fix.jpg`、`canvas-06-html-after-fix.jpg`（HTML 动效 83% 精确驱动及位置微调前后）
  - `canvas-07-zoom-plain.jpg`、`canvas-08-blur-artifact.jpg`（外部导入源下 blur 底边白块伪影示例）
  - `autozoom-canvas-focus.jpg`（自动缩放镜头焦点时刻画面）
- 本地临时目录中另存有 highlight 对照实验过程图（`C:\Users\Administrator\AppData\Local\Temp\dogsc-mm\probe\` 与 `...\hlreal\`，如系统清理临时目录可能被删，重要结论已在本文件记录数值与现象）。如需长期保存给上游提 issue/PR，建议先把关键对照图拷入一个专门的证据文件夹，不要直接提交临时大截图进 git 仓库。

### 8.2 Mac mini 上保留的现场（用户可继续操作）

- 正在运行的官方测试 App：`~/dogsc-eval/official/DogSC.app`（独立目录，未安装到 `/Applications`）。
- 测试工程（保留在 DogSC 默认目录，未删除）：
  - `~/Movies/DogSC/项目/DogSC-MCP-Test.dogscproject`（含完整标题/字幕/贴图/HTML/配乐包装）
  - `~/Movies/DogSC/项目/屏幕 · 2027-01-01 23-25-06.dogscproject`（暂停续录工程，已恢复干净效果）
  - `~/Movies/DogSC/项目/屏幕 · 2027-01-01 23-38-19.dogscproject`（自动运镜工程，当前编辑器打开中）
- 导出视频：`~/Movies/DogSC/导出/DogSC-MCP-Demo-Final.mp4`、`DogSC-AutoZoom-Demo.mp4`。
- 个人模板：「我的模板」中保留了 `演示-人物名条` 和 `演示-章节蓝条` 两个测试模板。
- 源码测试副本：`~/dogsc-eval/repo`（`Package.swift` 与 `build-app.sh` 仅有 Sparkle 离线测试路径改动，原备份在 `~/dogsc-eval/*.orig`，内含 `Vendor/Sparkle` 与约 127MB 未完成的 `.build` 缓存，可直接用于后续 19 处兼容适配实验）。

## 9. 本机权限与偏好改动备忘（恢复方法）

- **系统 TCC**：测试新增了 `DogSC` 的屏幕录制与辅助功能权限，以及 `sshd-keygen-wrapper`、`sshd-session` 的屏幕录制与辅助功能权限。若要收回 SSH 会话的截屏/模拟鼠标能力，在 Mac 系统设置的对应列表关闭这些 `sshd-*` 开关即可（DogSC 的权限不影响录制工具本身以外的安全，按需保留或收回）。
- **DogSC 偏好**：曾写入 `permissions.required-onboarding-completed = true` 跳过本地首次权限引导门。若需重现首次引导流程，执行 `defaults delete cn.laogou.dogsc "permissions.required-onboarding-completed"` 后重启 DogSC。
