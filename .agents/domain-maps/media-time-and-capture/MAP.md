---
domain: media-time-and-capture
status: active
---
# media-time-and-capture

本领域约束「实时采集、多源音频/画面/交互轨迹时间模型、时间轴映射与媒体容器归属」中的结构错误：典型问题是不同原点或单位的时间戳直接相减、把可变帧率硬拉成固定帧率丢帧补帧、暂停后时间轴出现空洞、预滚暂态数据错位污染主轨、时间轴输出位置被多处重复持久化产生矛盾、辅轨漂移补偿写错模型分支，以及非单调时间戳或辅轨故障拖垮整个容器写入器。它不处理具体某版操作系统 API 字段的拼写细节（须另查官方文档核实）。

## 条款

[M-01] 各采集通道的样本时间戳必须源自同一单调主机时钟域（禁用回调到达时刻或墙钟冒充事件时间）；各通道可各自以首样本为原点计算相对时间，但跨通道对齐必须通过显式主机时间→源时间映射或清单偏移字段完成，不得直接相减不同原点或单位的数值
  结构维度：时间模型／时钟域
  origin：repository
  validation：locally-observed
  证据：本仓 `Sources/DogSCApp/Capture/PointerEventRecorder.swift:545`（指针记录以 `CMClockGetTime(CMClockGetHostTimeClock())` 取得与屏幕帧相同的 Core Media host 时钟域时间作起点）与 `:166`（相对录制时间 `timestamp - startedAtUptime - accumulatedPausedDuration`）、`Sources/DogSCApp/Capture/ScreenCaptureOutput.swift:214,220,226`（以 `sessionStartRawTime` 加累计暂停偏移建立映射 `max(hostTime - offset, 0)`）、`Sources/DogSCApp/Capture/MicrophoneRecorder.swift:126,129,136,141`（麦克风从 `firstRecordedSampleSeconds` 首样本起扣暂停计算源时间，注释 PRE-SYNC-004 指明与 camera/ScreenCaptureKit 同 host 时钟）；scope 为本仓 Mac 参考实现（`648c2d7`，`Sources` 树 `017583c`）多通道时钟记录与对齐方式（Mac 各通道先以各自首样本建局部原点，跨通道经 manifest `startOffset`/`sourceStartTime` 及对齐层换算，而非所有样本先改写成同一绝对数值再减）。
  边界：适用于音视频与交互分属独立采集接口的场景。跨平台实现必须显式声明并换算每个时间戳的单位与刻度类型：例如 Windows WGC 帧 `SystemRelativeTime` 在 C# 中类型为 `System.TimeSpan`（其 `Ticks` 为 100 ns 刻度而非 QPC 原始硬件 tick），WASAPI `GetBuffer` 的 `qpcPosition` 也是 100 ns 单位，而 `QueryPerformanceCounter` 返回原始 tick（频率由 `QueryPerformanceFrequency` 给出）——把 100 ns 整数当原始 QPC tick 直接相减会立即造成数倍至数十倍时间尺度错误。禁止用 `DateTime.Now` 等墙钟或回调执行时刻替代事件原始时间戳。
[M-02] 实时采集保持原始可变帧率时间戳，不为匹配目标帧率配置而丢帧或合成补帧
  结构维度：时间模型／帧率契约
  origin：repository
  validation：locally-observed
  证据：本仓 `Sources/DogSCApp/Capture/CaptureStreamCadence.swift:5-6` 注释原文「Choose the source cadence before building the stream. Never discard or synthesize callbacks: screen capture remains VFR with original timestamps.」；另本仓 `Sources/DogSCApp/Capture/ScreenCaptureOutput.swift:446-450` 对系统交付的非完整画面 idle 状态帧（`!isCompleteScreenFrame`）只累计 `idleFrameCount` 而不写入 writer；scope 为本仓 Mac 参考实现（`648c2d7`，`Sources` 树 `017583c`）采集侧契约。
  边界：适用于屏幕录制等事件驱动可变帧率源；固定帧率帧网格只在导出编码阶段建立，`captureFrameRate` 配置不是写入采集容器的固定时间网格。区分三类「未写入」现象：① 系统静态画面 idle 非完整帧不计为新画面帧（源本身无新画面）不属于为目标帧率抽帧；② 写入器前的非单调保护丢弃或辅轨失步降级属于异常保护，须计数可观测；③ 为凑固定 fps 配置主动隔帧丢弃或合成补帧属于本条禁止项。
[M-03] 暂停时段必须在录制源时间轴上累计扣除保持连续，恢复后锚定新的时间基准；暂停期间到达的样本不得写入有效媒体时间轴
  结构维度：时间模型／异常恢复
  origin：repository
  validation：locally-observed
  证据：本仓 `Sources/DogSCApp/Capture/ScreenCaptureOutput.swift:772-795`（`setPaused` 在串行 `writerQueue` 中调用 `pauseClock.pause` / `pauseClock.resume`，把返回的 `accumulatedPauseDuration` 更新到累计暂停 CMTime 并设置音频恢复边界 `resumeAudioFrom = lastAppendedAudioEnd`）、`Sources/DogSCApp/Capture/ScreenRecorderRunSafety.swift:26-27,36,41,47,50`（`ContinuousRecordingClock` 累加实测暂停区间 `hostTime - start`）与 `:56`（`accepts(sampleHostTime:)` 暂停中拒绝样本）、以及 `Sources/DogSCApp/Capture/ScreenCaptureOutput.swift:461-462`（所有样本统一减去 `accumulatedPauseDuration + sessionStart`）和 `Sources/DogSCApp/Capture/ScreenRecorder.swift:891`（native 路径以恢复后首帧 host 时间 `resumedAtHostTime: firstFrame.hostTime` 传入恢复计时）；scope 为本仓 Mac 参考实现（`648c2d7`，`Sources` 树 `017583c`）暂停累计与恢复锚定语义（本条不主张 Mac 做了时钟跳变重锚）。
  边界：适用于长录制中的暂停/恢复；目标端必须保证暂停后 `t = host - origin - accumulatedPause` 连续无空洞、无负时间、无与暂停前重叠。注意参考实现同时存在两种暂停累计模型：实测暂停区间累加（`ContinuousRecordingClock`）与派生残差（`max(resumedAtHostTime - videoStartedAtHostTime - completedVideoDuration, 0)`，用于流重建后按已完成媒体时长对齐）；派生残差会把流重建启动延迟和时钟误差一并吸收且把负残差静默 clamp 到 0，若目标端采用派生模型必须把残差超过预设容差作为可观测诊断而非静默吞掉。设备拔出、时钟重同步与流 discontinuity 保护由写入器时间保护规则另行约束。
[M-04] 首帧前采集的预滚暂态数据须由显式对齐与裁切规则处理；独立音轨偏移不得写入主视频引用的持久化放置字段
  结构维度：数据契约／时间归属
  origin：repository
  validation：locally-observed
  证据：本仓 `Sources/RecorderCore/PointerTimelineAlignment.swift:5,13`（按 `shift = max(startOffset,0) - max(sourceStartTime,0)` 平移）与 `:22-27`（`time < 0` 预滚点丢弃且非键盘样本暂记为最后预滚位置，当平移后首个保留事件 `time > 0.000_001` 且前面存在该预滚样本时作 `t=0` 非点击种子）、`Sources/DogSCApp/Capture/NativeScreenRecording.swift:1181,1185-1186,1189,1194,1196`（`rawOffset = audio.startOnVideoClock - videoStartedAtHostTime`，以 `max(rawOffset,0)` 为插入点、`max(-rawOffset,0)` 为源裁切起点、`maximumDuration` 取重叠上限且非正即抛「没有重叠」，插入主容器音轨）及 `Sources/RecorderCore/TimelineMediaPlan.swift:357,361,365`（加载时按 `systemAudioRange` 现场构造系统声 placement 而不传锚点，其 `relativePath` 取 `manifest.screen.relativePath`）；scope 为本仓 Mac 参考实现（`648c2d7`，`Sources` 树 `017583c`）定稿与加载对齐行为。
  边界：适用于采集起点早于或晚于视频首帧产生的音视频/轨迹偏移；主视频持久化引用字段（`media.screen` 的偏移/倍率）与运行时派生的独立音轨放置对象必须区分，不能把系统声暂态 `rawOffset` 写进主视频引用字段导致主视频被误裁。预滚种子的精确条件包括「最后一个 `keyboardActivity == nil` 的预滚位置样本」与「首个保留事件 `time > 0.000_001`」，不得把预滚点击压入 `t=0` 制造幻影点击。
[M-05] 多路录制声音在容器中的物理归属必须与工程加载读取器的轨道查找路径一致，不得发明模型外的平行字段
  结构维度：状态归属／容器边界
  origin：repository
  validation：locally-observed
  证据：本仓 `Sources/DogSCApp/MediaEngine/TimelineCompositionBuilder.swift:767-768,776`（`loadRecording` 从主录屏 `screenAsset` 同时加载 `.video` 主轨与 `.audio`「系统声音」轨）与 `:775,779`（麦克风从独立 `microphoneURL` 加载），以及 `:290-291`（分别按 `sources.compactMapValues(\.systemAudio)` 与 `\.microphone` 建轨）、`Sources/RecorderCore/TimelineMediaPlan.swift:361`（系统声 placement 引用 `manifest.screen.relativePath`）；scope 为本仓 Mac 参考实现（`648c2d7`，`Sources` 树 `017583c`）清单模型与读取器映射。
  边界：适用于参考读取器按固定清单字段寻找媒体音轨的工程格式；系统声进主录屏 MP4 音轨、麦克风进独立 `.m4a` 引用；若新增独立音轨类型而清单模型没有对应字段，必须修改协议版本模型与双端读取器，不能只往包里塞文件或自造 `systemAudio` 平行 manifest 字段。
[M-06] 具备同步或时钟锚点的独立源引用，其相对主时间轴的时变偏移在参考模型中由运行时锚点曲线修正并折算为切片源时间伸缩比，不改写持久化引用偏移；该映射须保持源区间合法与伸缩处理隔离
  结构维度：时间模型／漂移补偿
  origin：repository
  validation：locally-observed
  证据：本仓 `Sources/RecorderCore/TimelineMediaPlan.swift:388,393,414-415`（仅 `auxiliaryPlan` 从 `ProjectMediaReference` 取 `syncAnchorsForPlayback` 与 `clockAnchors` 传给 `auxiliary` 初始化器，用于 camera/microphone 等独立源）与对照 `:97,357,365`（`guard !syncAnchors.isEmpty || !clockAnchors.isEmpty else` 决定无锚点走恒速分支；`:357-365` 系统声 placement **不传** `syncAnchors`/`clockAnchors`，故系统声在参考模型中走无锚点分支）；有锚点时 `:143-144,149` 用 `MediaSyncAnchorCurve` 偏移叠加修正（曲线插值见 `Sources/RecorderCore/MediaTimeline.swift:64,106-107`），`:194,202-203,210-211` 计算 `correctedDuration = correctedEnd - correctedStart`（要求 `> 0.000_001`）并令切片 `duration` 为输出时长、`sourceTimeScale = correctedDuration / duration`；下游 `Sources/DogSCApp/MediaEngine/TimelineCompositionBuilder.swift:504,514,516`（源区间长 `slice.duration * slice.sourceTimeScale`，超出 `loaded.timeRange` 抛 `sliceOutsideSource`）、`:520,530-532`（插入源区间后 `scaleTimeRange` 拉伸到目标时长）与 `:47-48,261,285,449`（按 `abs(sourceTimeScale - 1) > 0.000_001` 分流 `retimed` 音轨，注释「Keep normal speech off the time-pitch processor so a fast or slow interval cannot delay the normal samples after it」，只对 `lane.retimed` 设置 `audioTimePitchAlgorithm`）；scope 为本仓 Mac 参考实现（`648c2d7`，`Sources` 树 `017583c`）。
  边界：本条款只适用于**消费锚点的独立源引用**（模型中经 `auxiliaryPlan` 传入锚点的源）；由容器 `audioRange` 现场派生 placement 且不传锚点的系统声**不适用本条锚点曲线**（对系统声套用锚点曲线会与参考读取器分叉），其漂移处理由独立的音频采样时钟补偿规则与容器 `timeRange` 承担。运行时修正必须满足：每片 `correctedDuration > 0`、伸缩比有限且为正、修正后源区间落在素材可用时间范围内（越界须显式报错或在计划层判无效，不得静默丢片留洞）；凡改变 `sourceTimeScale` 的音频切片必须与 1x 常速音频物理分轨处理，防止变速器的算法延迟污染相邻常速语音。锚点曲线是实现机制之一，其它显式分段映射若能通过相同目标时间采样 golden 证明等价的源时间结果，可替代曲线实现，但不得改写持久化偏移掩盖映射错误。
[M-07] 指针轨迹坐标必须相对被采集画面有效矩形按显式原点与 Y 轴方向约定归一化到 [0,1]；框外移动样本与框外点击临时标记的处理规则必须显式一致，不得相对整个虚拟桌面坐标系混算
  结构维度：数据契约／坐标空间
  origin：repository
  validation：locally-observed
  证据：本仓 `Sources/DogSCApp/Capture/PointerEventRecorder.swift:63,70`（注释说明 Quartz 左上原点与 AppKit 左下原点混用会静默镜像 Y，故先做 `mainDisplayHeight - point.y` 翻转）与 `:73,79-80,81-83`（`normalized(point:in:)` 要求点在 `frame` 的 `[minX,maxX]×[minY,maxY]` 内，框外返回 `nil`，框内 `(point.x - frame.minX)/frame.width` 等公式加 `[0,1]` 边界夹取）以及 `:334,337-338,342,345`（框外 `normalized == nil` 时：`kind != .move` 的点击才临时记入带 `outsideCaptureClick = true` 的内部候选标记后返回，`.move` 样本直接丢弃不落记录）；scope 为本仓 Mac 参考实现（`648c2d7`，`Sources` 树 `017583c`）指针坐标映射与框外事件处理。
  边界：适用于窗口、自选区域或存在多显示器负坐标原点时的采集；目标平台必须显式声明捕获像素、指针事件与纹理 UV 三者各自的原点与 Y 轴方向约定（Win32 鼠标坐标与 D3D 纹理 UV 同为左上原点、Y 向下时绝不可照搬 Mac AppKit 的 `1 - y` 公式，否则画面镜像），分母为被采集区域宽高而非虚拟桌面宽高。按参考实现语义：框外 `.move` 不写位置样本（光标位置停在最后框内点），框外点击的临时 `outsideCaptureClick` 标记只用于内部停止前顺序保护、**持久化时剔除**（不落进 `pointer.jsonl`，也不混入最终轨迹）。
[M-08] 输入活动持久化只允许记录粗粒度活动类别，严禁持久化按键文本、键码序列、单键明细或剪贴板内容
  结构维度：资源边界／隐私边界
  origin：repository
  validation：locally-observed
  证据：本仓 `Sources/RecorderCore/ZoomAnimation.swift:46-48` 注释原文「The only keyboard information a recording can contain. No text, key codes, individual unmodified keys, clipboard values or window names.」，对应 `public enum KeyboardActivity: String, Codable` 枚举定义与 `PointerEventRecord.keyboardActivity` 字段（本工程该枚举实测为 10 个 case：`typing, command, copy, cut, paste, undo, redo, selectAll, find, save`）；scope 为本仓 Mac 参考实现（`648c2d7`，`Sources` 树 `017583c`）数据模型契约。
  边界：适用于所有录制轨迹、遥测与键盘提示持久化；即使上层 UI 想展示快捷键提示，也只能从粗粒度活动枚举映射固定符号，不可回读原始输入字符或窗口名称。
[M-09] 时间轴编辑只持久化源区间、播放率与顺序等创作事实，输出位置及源时间↔输出时间映射由唯一有序计划派生，预览、导出与自动化工具不得各自维护第二套持久化输出起点或切点映射
  结构维度：时间模型／单一真源
  origin：repository
  validation：locally-observed
  证据：本仓 `Sources/RecorderCore/ProjectTimeline.swift:98-100` 注释明确（片段顺序即输出顺序，编辑器刻意不持久化第二个 `outputStart`，它由累加时长派生，使裁切或磁吸删除不会留下两个互相矛盾的时间轴位置）、`:105-106,113`（`playbackRate` 为源秒/输出秒，本工程持久化界为 `1...100`）与 `:159-160`（`outputDuration = sourceDuration / playbackRate`）；`Sources/RecorderCore/TimelineMediaPlan.swift:54-56` 注释（「Final-time media placement generated from the one authoritative `TimelineMap`. No preview/export implementation is allowed to invent its own offset or cut mapping after this point.」）与 `:39,50`（`sourceTime(atOutputTime:)` 用 `sourceStart + max(time - outputStart, 0) * sourceTimeScale` 做统一片内正映射）；scope 为本仓 Mac 参考实现（`648c2d7`，`Sources` 树 `017583c`）时间轴模型与媒体计划。
  边界：适用于裁切、磁吸删除/插入（ripple）、变速及辅轨随动的时间轴模型。片间输出区间采用统一的半开区间归属规则（切点只属于一侧，另配同一浮点边界比较容差函数避免 ulp 空洞）；每片输出时长与源时间伸缩比必须有限且为正；主时间轴播放率正域（如 1...100）内映射单调递增。当前模型只覆盖正向播放（`minimumPlaybackRate = 1`），倒放或非单调源映射不在本条已验证范围，未来支持必须显式扩展模型而非塞进 `playbackRate` 负值绕过校验。同一 `outputTime` 在预览、导出与工具查询中得到不同源区间即判违规。
[M-10] 独立声卡音频时钟与主机时钟存在采样速率漂移时，封装前的音频样本归一化必须使音轨在工程时间轴上的真实播放时长与标称样本网格一致，不能仅靠改写容器时间标签而不调整样本数量
  结构维度：时间模型／采样率补偿
  origin：model
  validation：unverified
  证据：无（尚未取得本结构规范在目标端实测成立的证据；候选方案为按实测声卡时钟与 QPC 比率在 PCM 阶段重采样归一化到标称采样率，API 时钟读取机制本身属外部平台接口，但其补偿伪影、延迟与残差效果在本工程尚未实测验证）
  边界：适用于独立音频设备采样时钟长期漂移（如 WASAPI loopback/麦克风与系统 QPC 速率偏差累积）导致的声画渐变错位，且属于采集/封装侧补偿——因为参考实现中系统声 placement 由容器 `audioRange` 派生且不吃持久化 `sourceTimeScale`，在容器外标签上做文章不改变已写入样本的物理时长。本条为 `unverified` 模型假设，核销必须靠前置长时实测（如 ≥15 分钟录制首尾脉冲 PCM 对齐探针，测修正后首尾残差与重采样伪影/额外延迟）；若实测重采样伪影不可接受或残差仍超一帧容差，必须改用显式分段时钟锚点同步映射模型修正，不得凭本条标签判 PASS。
[M-11] 样本交给容器写入器之前必须保证时间戳非回退；辅轨时钟相对主轨失步超过阈值或辅轨编码失败/格式变化时必须降级停用该辅轨以保全主轨录制，且恢复边界产生的正向时间空隙须显式保持以防编码器压缩吞没
  结构维度：失败语义／写入器保护
  origin：repository
  validation：locally-observed
  证据：本仓 `Sources/DogSCApp/Capture/ScreenCaptureOutput.swift:467-474`（视频 `presentationTime < lastReceivedVideoTime` 时丢弃该帧并计 `writerDroppedFrameCount`）、`:658-662`（音频 PTS 回退同样丢弃并计 `audioNonMonotonicTimestampDrops`）、`:666-674` 注释与实现（`audioLag = lastReceivedVideoTime - audioTime`，当 `audioLag > 2.0` 秒时令 `audioDegraded = true` 降级系统音频——注释说明 AVAssetWriter 媒体排序器会因音画时间错乱 failed `-16341`，故写入前拦截）、`:192-194` 注释（音轨失败或格式变化后持续丢弃后续系统声样本继续写视频：「the audio track is auxiliary and must never take the whole recording down」）以及 `:695,702,706`（恢复边界 `resumeAudioFrom` 检查 `audioTime >= resumeAudioFrom` 并用 `audioResumeSample` 构造显式保持正向空隙的样本，注释指出内嵌 AAC 编码器会压缩正向时间空隙，构造失败时也降级系统声而不中断视频）；scope 为本仓 Mac 参考实现（`648c2d7`，`Sources` 树 `017583c`）容器写入前的运行时保护实现。
  边界：适用于多轨实时采集写入同一容器或并行封装器的场景（自研 FFmpeg/MFT 写入器同样会因非单调 DTS/PTS 或媒体排序错乱失败）。2.0 秒为 Mac 失步阈值实例，目标端具体阈值与恢复后是否尝试重新启用辅轨由工程契约规定并记录诊断；对于采集接口显式报告的 `DATA_DISCONTINUITY` 静音丢段，工程契约若选择 PCM 层按样本数补静音保持采样时钟，则补齐后的包时间戳仍必须严格单调，严禁产生负时间或重叠时间戳，也严禁未经标记把两段墙钟直接硬接。
