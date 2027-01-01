---
domain: project-package-lifecycle
status: active
---
# project-package-lifecycle

本领域约束「工程目录包的数据格式、路径引用、并发保存、版本门控与跨资源提交生命周期」中的结构错误：典型问题是把同一序列化 schema 误当跨端天然互通、旧快照覆盖新快照、未来高版本经旧备份回退后被覆盖写回、被引用媒体尚未就绪就宣布工程完成、包移动后写回复活旧目录、跨卷目录改名失败以及外来归档或内部页面依赖损坏。本图只管结构边界与归属，不替代平台 API 事实查证。

## 条款

[M-01] 包内自包含引用与外部原地引用必须显式区分路径类型，不得用单平台路径前缀规则统一判别绝对性
  结构维度：数据契约／边界解析
  origin：repository
  validation：locally-observed
  证据：本仓 `Sources/DogSCApp/Persistence/ProjectFiles.swift:23-24`（`guard !path.hasPrefix("/"), let package else { return path }`）与 `Sources/DogSCApp/Persistence/ProjectStore.swift:429,460,480`（均以 `/` 前缀判定相对引用或绝对路径）；scope 为本仓 Mac 参考实现（v0.4.5 `648c2d7`，`Sources` 树 `017583c` 与 HEAD 相同）路径解析规则及其对 Windows 盘符/UNC 路径产生误判的事实，不代表目标端解析器已实现。
  边界：适用于多平台共同读写同一目录包、或外部素材路径需要跨机器传递的场景；纯单平台内封闭使用的临时路径不适用，但也不可假定外来字符串一定属于本机路径形态。
[M-02] 承诺跨平台直接互通的工程包必须以包内相对引用自包含；含外部原地引用时跨端交付前必须显式收编或声明离线边界
  结构维度：数据契约／所有权
  origin：repository
  validation：locally-observed
  证据：本仓 `Sources/DogSCApp/Persistence/ProjectFiles.swift:3-5` 注释明确「EDT-054: files inside the project package ... are stored as package-relative paths so renaming or moving a project never breaks them; files elsewhere stay absolute (media is referenced, not copied)」；scope 为 Mac 参考实现（`648c2d7`，`Sources` 树 `017583c`）包内相对引用与外部原地引用的分工及外来绝对路径在异平台无法直接解析的事实。
  边界：适用于需要被另一平台或无共享磁盘环境的机器打开的交付包；本机内自用且不移动工程目录的工程允许保留外部原地引用，但必须提供断链识别与重链接通道，且不得把失效外部路径静默改写后自动保存覆盖原工程。
[M-03] 序列化协议必须显式固定枚举原始值与标识符文本及字节序映射，不得依赖宿主语言默认成员名、默认 UUID 文本大小写或默认字节序
  结构维度：数据契约／编码确定性
  origin：repository
  validation：locally-observed
  证据：本仓 `Sources/RecorderCore/CaptureConfiguration.swift:68-69,80` 枚举 `rawValue` 为自定义中文字符串（如 `case display = "整块屏幕"`）；`Sources/RecorderCore/VideoAudioAttachment.swift:74-75` 以 `(owner.uuidString + part.id.uuidString)`（Swift `uuidString` 为大写规范 UUID 文本、无分隔符直接拼接）UTF-8 计算 SHA-256 并取 `bytes[0]...bytes[15]` 按序构造 UUID（非 .NET 小端 Guid 字节布局）；scope 为 Mac 参考实现（`648c2d7`，`Sources` 树 `017583c`）序列化与派生标识符格式。
  边界：适用于跨语言重写读写端或做确定性哈希派生标识符的代码；派生 ID 的拼接顺序、有无分隔符、大小写与字节序均须锁定（例如 .NET 应使用 `Guid(bigEndian: true)` 语义而非默认小端）。枚举关联值的 Codable 包装信封形状属另一条协议事实，不由本条 `rawValue` 规则单独证明，须在序列化契约中单独核对。
[M-04] 并发保存的临时写入可并行，但发布必须经单一串行闸门按会话代际（epoch）、当前包位置与单调持久化修订序号仅放行最新有效修订；包移动后只能在当前位置重绑或重新写入，不得写回旧路径
  结构维度：状态归属／并发一致性
  origin：repository
  validation：locally-observed
  证据：本仓 `Sources/DogSCApp/Persistence/ProjectRepository.swift:172-177,179`（拒绝已失效 epoch 与 `revision <= highestCommittedRevision` 的旧修订）、`:195`（staging 在 actor 外写私有临时文件）、`:217-219` 与 `:228-240`（staging 返回后回到 actor 复核 epoch 未失效与单调修订号，通过才提交并推进 `highestCommittedRevision`，否则丢弃临时文件）及 `:222-233` 注释与实现（「Publish or discard it at the current location, even if the old path now belongs to another open project」：staging 完成后位置已变时按当前 `packagePath` 拼 staging 文件名 `:226` 处理，缺文件则重试当前路径）；scope 为本仓 Mac 参考实现（`648c2d7`，`Sources` 树 `017583c`）持久化发布层。
  边界：适用于存在防抖自动保存、后台写入与手动保存并发且工程目录可能移动的持久化发布场景；同步一次性写入不涉竞争。本条的单调修订号是持久化保存序号（`SaveRevision` 域），不等于编辑内容的时间线乐观并发令牌，也不替代会话生命周期 `epoch`；三者语义与比较规则必须分离。
[M-05] 写入超时或取消必须以一次性结算门终结；已按超时或取消结算的后台迟到写入只能清理其临时产物，不得再进入发布，且迟到清理义务必须内建于结算对象本身而非依赖调用方返回路径
  结构维度：失败语义／生命周期
  origin：repository
  validation：locally-observed
  证据：本仓 `Sources/DogSCApp/Persistence/ProjectRepository.swift:50-53,59-72`（`ProjectStageContinuationGate` 在锁内检查 `isResolved`；`:61-66` 当已结算后收到迟到结果时，若是 `.success(stagedURL)` 则由 gate 自己调用 `ProjectStore.discardStagedProject`（`:64`）后返回，绝不恢复 continuation）与 `:245-258`（10 秒超时任务与后台 `stageProject` 竞争该一次性结算门），以及 `Sources/DogSCApp/Persistence/ProjectStore.swift:357-358`（`discardStagedProject` 内部为 `try? FileManager.default.removeItem` 吞掉删除失败）；另 `:217-219` 与 `:227-228` 处理的是「staging 在超时内成功返回调用方后」遇到 epoch 失效或修订号过期的丢弃路径——两种迟到机制位置不同；scope 为 Mac 参考实现（`648c2d7`，`Sources` 树 `017583c`）。
  边界：适用于底层文件 I/O 可能忽略取消令牌的后台写入。两点目标端强制边界（Mac 参考实现存在缝隙、不得照抄）：① 临时文件清理目标必须按清理发生时所属包的当前已知位置解析或用文件句柄级删除（若用 staging 启动时的旧绝对路径字符串删除，包移动后旧路径已不存在，清理函数若以 `try?` 吞掉删除错误会静默失败导致临时文件残留新包）；② staging 写入本身失败（如磁盘满返回 `.failure`）时已创建的半截临时文件也必须删除——Mac gate 的 `:63` 只匹配 `.success`，失败分支无清理动作，目标端必须在 staging 函数内部 `try/finally`（失败时删自建临时文件）闭合。判违规标准：超时/取消/失败后工程目录或当前包内残留 `.project-save-*.tmp` 即判 FAIL。
[M-06] 目录级的原子改名移动在同一文件系统卷内有效，跨卷目录移动不被原子改名接口支持；目录或文件的重命名/删除要求相关打开句柄允许删除访问共享
  结构维度：资源边界／平台约束
  origin：external
  validation：externally-supported
  证据：Microsoft Learn《MoveFileExW function》（https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-movefileexw）原文「When moving a directory, the destination must be on the same drive.」且 `MOVEFILE_COPY_ALLOWED` 仅以 `CopyFile` + 删除模拟跨卷**文件**移动；Microsoft Learn《CreateFileW function》（https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-createfilew）`FILE_SHARE_DELETE` 表注「Delete access allows both delete and rename operations.」且未指定该共享时请求删除访问的打开会失败。无未处置可信反证。
  边界：适用于采用 Win32 文件语义的目录移动；跨卷搬迁不是原子改名，工程必须显式选择「默认暂存与归档强制同卷并在跨卷时 fail fast」或独立的「复制到目标卷临时目录 → 验证 → 目标卷内发布 → 确认后清源」事务，禁止宣称跨卷移动原子或做无保护的「先删源再复制」。工程契约同样要求移动前关闭独占写流或保证全部仍打开句柄带删除共享（属工程处置规则）。
[M-07] 工程完成标记必须在媒体文件封口并通过可用性检查、辅助数据持久化及工程快照提交之后最后原子写入，使崩溃恢复能区分未定稿与已定稿包
  结构维度：失败语义／提交顺序
  origin：repository
  validation：locally-observed
  证据：本仓 `Sources/DogSCApp/App/AppModel.swift:990-996`（Mac 录制可用性检查实测为：视频 `loadTracks` 非空且 `duration` 数值有效且 `> 0.01` 秒）、`:1083-1085` 注释（先持久化指针与最终 `project.json` 并移出工作目录再写 `"complete"` 标记）与 `:1097-1129`（先 `workspace.move` 或 `workspace.flush`，最后构造 `state: "complete"` 快照），以及 `Sources/DogSCApp/Persistence/ProjectStore+Catalog.swift:14`（`recoverableStates` 为 `["recording", "paused", "failed"]`）；scope 为本仓 Mac 参考实现（`648c2d7`，`Sources` 树 `017583c`）录制提交协议——Mac 此处检查的是轨道与时长结构可读性，不等于逐轨全片解码验证。
  边界：适用于一个逻辑产物由多个独立文件与元数据标记共同组成、且需要崩溃后可恢复的场景；单文件自包含原子写且不依赖外部资源时不需多步完成标记。任何一步前置检查/落盘/移动失败都不得写完成标记；目标端把可用性检查强化到何种程度（如主媒体至少一帧可解码、全部保留引用可读）由工程契约显式规定并测试，不得把目标端强化项冒充为 Mac 已执行的观察。
[M-08] 含内部相对依赖的文本页面资源收编必须保持相对目录子树镜像且不改动资源内引用文本；内部依赖收集被数量上限截断或依赖名无法安全落盘时必须显式报错而非静默产出断链包
  结构维度：数据契约／资源引用完整性
  origin：repository
  validation：locally-observed
  证据：本仓 `Sources/DogSCApp/Persistence/AssetLibrary.swift:405,420,425`（收集依赖后求 `commonDirectory` 最小公共目录并按 `relative(file, to: root)` 保留相对路径镜像复制、不改写源文本）与 `:438`（异常时清理 `partialCopy`），以及 `:488-490`（`htmlDependencies` 递归扩展名为 `dmhtml, html, htm, css, js, mjs`，且 `guard found.count < 200` 不满足时 `return []`）；scope 为 Mac 参考实现（`648c2d7`，`Sources` 树 `017583c`）素材库行为。
  边界：适用于多文件组成的页面/脚本/样式资源包内部以相对路径互相引用的场景。注意 Mac 的 `found.count < 200` 守卫在命中 200 条上限时会**静默停止收集并返回已收集子集**，照常产出一个缺依赖的包（Mac 缝隙）——目标端必须偏离此行为：命中数量上限（200 为本工程对齐参考实现的默认上限）或内部相对依赖名在目标文件系统非法（如含 `?` 或保留名）时，必须返回明确指出入口与依赖信息的 repackage 错误并清理临时产物，严禁静默截断或只改磁盘依赖名不改引用文本。只有顶层入口 HTML 文件名本身清洗且不影响同级相对引用时才可改顶层名并同步 `sourcePath`。
[M-09] 外部不可信归档解包必须逐条目流式校验目标路径包含与解压资源上限，并写入本次新建且目录链无预存链接的隔离目录，全部条目验证通过后才整体发布
  结构维度：失败语义／安全边界
  origin：external
  validation：externally-supported
  证据：Microsoft Learn《Best practices for ZIP and TAR archives》（https://learn.microsoft.com/en-us/dotnet/standard/io/zip-tar-best-practices）与《ZipFile.ExtractToDirectory Method》（https://learn.microsoft.com/en-us/dotnet/api/system.io.compression.zipfile.extracttodirectory）官方明确：`ExtractToDirectory` 不得用于不可信输入（不限大小/条目数，路径检查仅尽力而为，目标目录或父目录存在预存 junction/symlink 时可被重定向写出界）；流式 `ZipArchiveEntry.ExtractToFile` 与 `Open` 完全不做路径边界检查；必须自行用 `Path.GetFullPath` 对带末尾目录分隔符的根路径做包含校验（防 `root-evil` 前缀误匹配）、限制单条目/累计解压大小（`checked` 累加）、条目数与目录深度，并使用本次新建且父链无预存链接的应用控制目录；官方同时明示「ZIP extraction in .NET doesn't recreate symbolic or hard links from ZIP link metadata」，且中途出错会留下部分解压产物。无未处置可信反证。
  边界：适用于解压外部 ZIP 归档。必须把两类拒绝原因与真正的攻击面对应清楚：① **安全边界违规**（`..` 越界、绝对/盘符/UNC 路径逃逸、目标目录或祖先链存在预存 junction/symlink 导致落盘可写出隔离目录）必须整包拒绝并报安全错误；路径字符串规范化不能替代对真实目录链的检查，且解压全程绝不创建符号链接或目录联接。② **ZIP 链接元数据条目**（Unix mode 带 `S_IFLNK`）：因 .NET 不重建链接、其条目数据实为链接目标路径文本，若直接当普通文件解出会变成内容为路径字符串的假媒体文件——本工程将其作为**可移植性门禁**整包拒收，但错误提示必须是「包含符号链接条目 `<路径>`，请先收编为实体文件或去链接后重新打包」而非谎称路径穿越攻击（若未来支持 TAR 导入，TAR 链接条目由官方另述逃逸风险，须跳过或拒绝）。安全违规与链接条目违规均须清理整个 staging 不留半成品。
[M-10] 归档导入必须按各自独立的判据分别验收条目字节完整性、引用与内容可用性以及必要的来源可信性，不得假定标准库默认执行这些校验或以其中一项替代其余项；引用文件名也不得被静默清洗改写
  结构维度：数据契约／归档完整性
  origin：external
  validation：externally-supported
  证据：Microsoft Learn《Best practices for ZIP and TAR archives》（https://learn.microsoft.com/en-us/dotnet/standard/io/zip-tar-best-practices）与《ZipFile.ExtractToDirectory Method》（https://learn.microsoft.com/en-us/dotnet/api/system.io.compression.zipfile.extracttodirectory）官方明示：.NET 11 之前的运行时不验证 ZIP CRC-32（「corrupt or tampered ZIP entries might be accepted silently」）；「Neither ZIP CRC-32 values nor TAR header checksums authenticate archive contents」（CRC/校验和不提供来源防伪）；Windows 上 `ExtractToDirectory` 会把控制字符及 `"*:<>?|` 静默替换为下划线；`ZipArchiveMode.Update` 会把打开条目读入 `MemoryStream`（大文件 OOM），不可 seek 流 `Read` 模式会整包缓冲进内存，且 `Entries` 首次访问即物化中央目录（`Entries.Count` 检查发生在分配之后）。同一官方页另明示默认 `entryNameEncoding` 为 null 时「entries with or without the language encoding flag are decoded as UTF-8」（即未带 UTF-8 标志位的本地代码页条目名也会被默认按 UTF-8 解码）。无未处置可信反证。
  边界：适用于 .NET 8（属于 .NET 11 之前的运行时）等环境的引用型归档导入。三项验收是**并列且（AND）关系而非任选其一**：① 字节完整性——完整读取条目流并显式核对 CRC-32（防部分字节损坏）；② 引用与内容可用性——独立做清单引用闭合、JSON schema 验证与媒体实际解码检查（CRC 正确不代表 schema 合法，能解码也不证明 CRC 未损坏，因解码器可错误隐藏）；③ 来源可信性（仅当威胁模型要求防伪时）——用可信带外渠道获取的哈希或签名验证（随包同通道附带的哈希不防伪）。禁止依赖 `ExtractToDirectory` 或其对非法字符的自动下划线替换处理引用文件（非 HTML 普通文件须由自有规则显式改名并同步改全部清单引用、记对照表；HTML 内部依赖名非法则整包报错）；打开前先按输入压缩文件字节上限约束中央目录体积，只用 `ZipArchiveMode.Read` 配可 seek 本地文件流。此外由于 .NET 默认把无 UTF-8 标志位的条目名也按 UTF-8 解码，含第三方工具写出的非 UTF-8 代码页名称的归档必须先受控选择解码编码再校验名字，禁止把解码乱码（含乱码产生的 `?` 等字符）当作 Zip Slip 安全违规整包误拒——无法可靠识别编码时报明确的「条目名编码无法识别」提示。
[M-11] 可持久化 schema 的读取端必须先执行版本门控；高于自身支持上限的版本不得按普通损坏回退旧快照后写回，低版本迁移前必须先持久化未修改的原始字节备份
  结构维度：数据契约／失败语义
  origin：repository
  validation：locally-observed
  证据：本仓 `Sources/RecorderCore/ProjectModel.swift:13,20-21` 与 `:28,35-36`（`validateForDecoding` 与 `validateForEncoding` 均检查上下限，超出当前版本抛 `unsupportedFutureVersion` / `refusingToEncodeFutureVersion`）；`Sources/DogSCApp/Persistence/ProjectStore.swift:606-612`（非只读且 `sourceVersion < currentVersion` 时在解码前先调 `writeMigrationBackupIfNeeded` 备份未修改原始字节）、`:622-628`（捕获 `ProjectSchemaError` 时 `.unsupportedFutureVersion` 直接 `throw schemaError` 重抛，不进入 `:635` 读取 `project.previous.json` 的回退路径）与 `:669-680`（备份先写临时文件再原子移动发布、同名已存在则不覆盖）；scope 为本仓 Mac 参考实现（`648c2d7`，`Sources` 树 `017583c`）版本门控与迁移保护。
  边界：适用于带显式 schema 版本且会被旧客户端重新写回的持久化文档；高于支持上限的版本直接拒绝加载与编码（编码端同样拦截，防内存中改了版本号的模型被写出）。非版本类损坏（截断、语法坏）才允许回退备份快照；若发现「未来版本经旧备份回退后被自动保存以低版本 schema 覆盖原文件」或「迁移写回前无未修改原始字节备份」即判违规。只读查看策略由工程契约决定，但绝不可丢失未知字段后写回。
[M-12] 内存编辑状态的乐观并发校验与持久化发布修订号必须采用相互独立的标识机制；内容摘要型乐观令牌按不透明字符串相等性校验，不得作为数值比较大小或混入持久化修订号阈值
  结构维度：状态归属／并发契约
  origin：repository
  validation：locally-observed
  证据：本仓 `Sources/DogSCApp/Agent/AgentTimelineAccess.swift:39-42`（`revision` 返回类型为 `String`：`RecorderProject` 用 `.sortedKeys` 编码 JSON 后取 `AgentOperationLog.digest`）、`Sources/DogSCApp/Agent/AgentOperationLog.swift:124-125`（`digest` 为 `SHA256.hash(data:)` 各字节格式化 `%02x` 小写十六进制拼接字符串）与 `Sources/DogSCApp/Agent/AgentCutRevisions.swift:63-72`（`validate` 要求入参 `as? String`，通过与 `recent` 快照 token `$0.0 == token` 相等或当前摘要 `token != (try AgentTimelineAccess.revision(project))` 比较并配时长/变更校验，无任何大小比较）；scope 为本仓 Mac 参考实现（`648c2d7`，`Sources` 树 `017583c`）时间线乐观并发令牌协议。
  边界：适用于编辑会话内并发写操作（UI、MCP、Agent 工具）的乐观并发拦截。内容摘要型令牌由编辑会话内部签发与校验，外部调用方只原样回传该不透明字符串而不构造、不解析其内容；会话内用字符串相等性（或受控近期快照集合）判定，不使用 `>`、`<=` 等数值比较，也不与持久化 `SaveRevision` / `highestCommittedRevision` 或会话 `epoch` 混比。若改用单调计数器令牌属另一协议选型，其 `A→B→A` 语义与类型契约须显式声明，但不得与内容摘要协议混用。写工具在过期或不匹配时必须整次拒绝且不留下部分时间线修改，并在成功后返回新令牌。
