# CONTEXT.md — dogsc 领域词汇表与铁律

> 用途：术语 / 角色 / 缩写 / 铁律存疑时查这里。本文件由 caliber 插件 SessionStart hook 每会话自动注入（加载时机契约见 docs/README.md §1）。
> 维护：新术语随 docs/README.md §9 四层路由落档时顺手补一行；铁律只写「是什么」，why 一律链接到 docs/ 对应文档。
> 真值纪律：本表若与代码冲突，以代码为准并原地修正本表。
> 建立：2027-01-01 by caliber:update-docs

## 2. 术语表

| 术语 | 含义 | 权威文档 |
|---|---|---|
| DogSC Dev | 本地源码构建的开发版 App（bundle id `cn.laogou.dogsc.dev`），与正式版的偏好、权限、更新互相隔离 | `build-app.sh` |
| dogsc-mcp | 随 App 打包的无状态 stdio MCP 转发器可执行文件，把工具调用转发到本机 HTTP 桥接端点 | `Package.swift` |
| AgentBridgeServer | DogSC 进程内的工具桥接服务端，校验 Bearer Token、处理会话路由与工具分发 | `docs/research/project-overview.md` |
| 内置助手 | 剪辑台左栏「助手」接入本机 Codex / Claude Code / Antigravity CLI 的对话助手，绑定发起会话的编辑器 | `Resources/Agent/DogSC-Skill.md` |
| .dogscproject | DogSC 工程目录包（含 `project.json`、双快照 `project.previous.json`、`media/` 等），兼容旧扩展 `.silkyproject` | `README.md` |
| 主轨 | 磁吸拼接的主画面轨；剪切、删除或插入后后续片段自动跟随补位 | `README.md` |
| 叠加轨 | 承载标题、贴图、图片/视频画中画、HTML 动效等独立图层的时间线轨道 | `docs/design-system.md` |
| revision | 时间线乐观并发版本标识；写操作传入过期 `revision` 会整次拒绝以防覆盖并发编辑 | `Resources/Agent/DogSC-Skill.md` |
| planId / recordingId | `planId` 是 60 秒有效的录制准备令牌；`recordingId` 标识单次录制，用于暂停、恢复、停止核对 | `Resources/Agent/DogSC-Skill.md` |
| 自动运镜（缩放片段） | 依据录制点击/指针轨迹自动生成的缩放镜头（`automatic: true`）；焦点 `x/y` 为源画面 0~1 归一化坐标 | `docs/design-system.md` |
| 屏幕 3D | 对屏幕画面层做 3D 倾斜、旋转与透视推近的镜头片段；字幕与贴图独立合成、不随之形变 | `docs/design-system.md` |
| 画面效果与镜头质感 | 景深、暗角及 CRT / VHS / 鱼眼 / 胶片 / RGB 微距 / 棱镜质感，可作用于全片、片段、选区或单个运镜 | `README.md` |
| 场景预设 | 可保存复用的画布比例、背景、边距、圆角、阴影、样机及操作音效等外观配置 | `README.md` |
| 动态标题与「我的模板」 | 内置 4 款基础字样 + 32 款动态标题；「我的模板」存放用户或 AI 新建、改编的可复用标题设计 | `README.md` |
| .dogsctitle | DogSC 标题模板导入导出文件扩展名（对应 UTI `cn.laogou.dogsc.title-template`） | `Resources/Info.plist` |
| HTML 动效 | 离屏 WKWebView 渲染的 HTML/CSS/JS 动效片段；逐帧通过 `window.dogsc.seek(t)` 与 Web Animations API 驱动时间 | `Resources/Agent/Skill-MotionPackaging.md` |
| motionReview | `html_create` 等返回的动效审查摘要（采样帧数、动作量 `observedMotion` 等），供制作方自检画面运动 | `Resources/Agent/Skill-MotionPackaging.md` |
| 预渲染画面复用 | 后台在审片或空闲时提前编码画面段，导出时按段落指纹复用以减少重算与缩短导出时间 | `docs/editor-performance.md` |
| 晴空（SkyInk / EditorTheme） | DogSC 设计系统：白/灰/石墨承载工具、主题蓝标当前操作，把素材原色留给内容；统一颜色语义 token | `docs/design-system.md` |
| 双语字幕（secondaryText） | 每条字幕除主文本外可携带第二语言行并排显示，支持 `showsSecondary` 开关与 SRT 导入导出 | `README.md` |

## 3. 铁律

<!-- 每条一行，只写「是什么」+ 链接；示例格式：
1. mesh 帧格式改动必须双端同发——见 docs/architecture/mesh-wire.md
-->

（待工程主补充）
