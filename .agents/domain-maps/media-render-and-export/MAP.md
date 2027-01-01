---
domain: media-render-and-export
status: active
---
# media-render-and-export

本领域约束「时间轴画面合成、色彩/透明度语义与帧精确导出」中的结构错误：典型问题是预览和导出各画一套合成器导致成片不一致、局部 shader 解预乘/epsilon 被错误化简、gamma 空间混做模糊、几何 warp 的地址函数与 ROI 外扩或逆焦点函数参数脱节、VFR 源采样错帧、分段编码直接拼接时间戳重排冲突、AAC 复用被二次编码多出 priming 丢尾部，以及缓存命中了过期的视觉产物。

## 条款

[M-01] 实时预览与最终导出必须由同一个帧合成实现产出，不得维护两套独立的效果或图层顺序合成器；源帧选取机制差异不得掩盖合成与源时间映射语义的一致性
  结构维度：分解方式／单一真源
  origin：repository
  validation：locally-observed
  证据：本仓 `Sources/DogSCApp/MediaEngine/SharedFrameCompositor.swift:8,22`（`composite` 调用 `SharedFrameRenderer.render`，定义于 `Sources/DogSCApp/MediaEngine/SharedFrameRenderer.swift:62-63`）以及预览侧 `Sources/DogSCApp/MediaEngine/SharedPreviewFramePipeline.swift:411` 与导出侧 `Sources/DogSCApp/Export/DirectExportPipeline.swift:897` 均调用 `SharedFrameCompositor.composite`；scope 为本仓 Mac 参考实现（`648c2d7`，`Sources` 树 `017583c`）画面合成调用关系。
  边界：适用于宣称「所见即所得」的非编剪辑工具；预览与导出允许目标输出尺寸与容器格式不同，但图层顺序、效果参数、色彩与采样参数逻辑必须同源。注意「帧合成器同源」不等于「底层源解码取帧路径自动等价」：Mac 预览对 retimed 片段依赖容器 composition 重定时，导出对 VFR 源用显式保持最后样本的读取器；若预览重定时与导出保持采样在变速/特殊 VFR 段存在差异，须以预注册的跨路径像素对拍验证而非凭架构名称假设一致。
[M-02] 图层 Pass 之间以线性预乘 alpha 传递，但各着色器内部的解预乘权重、epsilon、阈值分支与重新预乘公式必须逐 kernel 原式保留，禁止统一模板或跨 kernel 化简
  结构维度：数据契约／像素语义
  origin：repository
  validation：locally-observed
  证据：本仓 `Sources/DogSCApp/MediaEngine/ScreenOpticsRenderer.swift:40,42`（`readColor` 并非单纯 `rgb/a`，而是按 alpha 权重的部分解预乘混合：`mix(base, val.rgb / max(val.a, 0.0001), smoothstep(0.35, 0.98, val.a))`）与 `:53,61`（`screenLook` 内 `orig.rgb / max(orig.a, 0.0001)` 后出口 `* orig.a` 重预乘），以及 `Sources/DogSCApp/MediaEngine/SharedFrameRenderer.swift:642,645-646`（`lensComposite` 用另一套公式与 epsilon：`filtered.rgb * (original.a / max(filtered.a, 0.00001))` 且 `filtered.a < 0.00001` 时取 `original.rgb`）；scope 为本仓 Mac 参考实现（`648c2d7`，`Sources` 树 `017583c`）内嵌 Core Image kernel 字符串源码（本工程 kernel 内嵌于 Swift 字符串而非独立 `.metal` 文件）。
  边界：适用于移植或重写参考实现的像素滤镜与合成公式；只有源码公式本身确为纯预乘线性运算时才可按纯预乘简化，且须经同场景半透明边缘像素对拍证明，不能凭「线性预乘空间不需要除 alpha」先验删式。两个反例必须写进测试预期：把 `readColor` 的 `mix(..., smoothstep(0.35,0.98,a))` 误写为全量 `rgb/a` 会在半透明区改变颜色权重；把各 kernel 的 `0.0001` 与 `0.00001` 统一成一个 epsilon 会改变 `lensComposite` 的低 alpha 过渡。验收必须测半透明边缘带像素而非只看整图 PSNR（大面积不透明正确像素会稀释边缘误差）。
[M-03] 混合、模糊与滤波数学必须在线性光工作空间进行，非线性 transfer 只在输入与输出边界各做一次，且不得让纹理视图格式与 shader 手动 transfer 重复转换
  结构维度：数据契约／色彩与信号处理域
  origin：repository
  validation：locally-observed
  证据：本仓 `Sources/DogSCApp/MediaEngine/CoreImageFrameColorProfile.swift:32-33,43-44`（`workingColorSpace` 固定 `linearSRGB`、`outputColorSpace` 固定 `sRGB` 注入 `CIContext`）及 `Sources/RecorderCore/FrameScene.swift:29-30,38-40`（`FrameColorContract` 默认 linearSRGB 工作 / sRGB 输出，注释明确 Rec.709 与 sRGB 共享原色但不共享 transfer 曲线）；scope 为本仓 Mac 参考实现（`648c2d7`，`Sources` 树 `017583c`）色彩上下文契约——RTV/SRV 的 `_UNORM` 与 `_SRGB` 视图搭配规则属于目标端 D3D11 落地约束。
  边界：适用于 SDR 画面合成；alpha 通道本身不参与非线性 gamma/transfer 转换，straight 输入转线性预乘必须先做 transfer 解码再乘 alpha。在目标端自建 D3D11 管线中，线性工作空间前提通过显式格式契约保证：若输入 SRV 已用 `_SRGB` 视图由硬件自动做 sRGB→linear，则 shader 内不得再手写一次解码（反之若需非线性输入值则绑 `_UNORM` 并在文件头声明输入色彩域）；输出端若选择普通 `_UNORM` RT 由 shader 显式 `linearToSrgb`（本工程首选路径），则不得再挂 `_SRGB` RTV 触发硬件二次编码；中间线性缓冲用线性浮点格式避免 8-bit 线性量化带。任何造成二次 sRGB 转换的组合即判违规。
[M-04] 最终输出像素的 alpha 形态必须在 transfer 转换前确定并保持一致，禁止对 alpha<1 的预乘 RGB 直接当作直色施加非线性 transfer
  结构维度：数据契约／输出语义
  origin：repository
  validation：locally-observed
  证据：本仓 `Sources/DogSCApp/Export/DirectExportPipeline.swift:423-424,428` 注释与代码（「Render the final opaque composite into the encoder's format... leaving color-managed compositing itself in linear RGB」，输出到 8-bit 4:2:0 或 `32BGRA` 编码目标）及 `Sources/DogSCApp/MediaEngine/CoreImageFrameColorProfile.swift:65`（输出 transfer 为 `sRGB`）；scope 为本仓 Mac 参考实现（`648c2d7`，`Sources` 树 `017583c`）经 Core Image 输出色彩管理到不透明编码缓冲的路径——目标端自定义 HLSL 终段公式按同一数学契约实现并以解析值对拍验收。
  边界：适用于编码视频帧或普通不透明画布输出（先在线性空间完成合成并令输出 `alpha=1`，再做 `linearToSrgb` 写入普通非 sRGB 硬件转换的 RT，并断言输出像素 `alpha == 1`）；若内部接口确需输出带透明通道的 sRGB 纹理，必须显式声明 `premulSrgb = linearToSrgb(straightLinearRGB) * a`（先解预乘、再转 transfer、最后乘回 alpha）并在接口元数据声明编码形态，禁止把直接对预乘 RGB 套 OETF 的结果传给其它消费者。验收用已知线性输入点的解析公式查表断言比整图亮度均值对 gamma 错误更灵敏。
[M-05] 编码输出交付必须显式锁定色彩 matrix、原色与 transfer 附件契约，禁止依赖显示设备默认值或混淆矩阵系数与 transfer 函数
  结构维度：数据契约／色彩管理
  origin：repository
  validation：locally-observed
  证据：本仓 `Sources/DogSCApp/MediaEngine/CoreImageFrameColorProfile.swift:21`（注释要求预览与导出都必须经该 profile 构造上下文而不能回退依赖显示器的 RGB 空间）、`:62,64-66`（`avVideoColorProperties` 固定 `AVVideoColorPrimaries_ITU_R_709_2`、`AVVideoYCbCrMatrix_ITU_R_709_2` 与 `kCVImageBufferTransferFunction_sRGB`）与 `:70,85`（`applyAttachments` 向像素缓冲写入同名 CVImageBuffer 附件）；scope 为本仓 Mac 参考实现（`648c2d7`，`Sources` 树 `017583c`）**输出侧**色彩附件与工作空间锁定契约——本条不声称观察了源端 YUV 元数据手动转换（源端输入解码色彩转换由另一条独立规则约束）。
  边界：适用于最终编码或交付视频的输出色彩标记与转换目标锁定。必须区分 YCbCr matrix 与 transfer 函数：输出 `BT.709 matrix + BT.709 primaries + sRGB transfer` 是本参考实现的固定组合，不得把 transfer 改写成 BT.709 OETF 或因 matrix 是 709 就推定 transfer 也是 709；也不得让底层编码器在未经指定矩阵接口验证的情况下用默认矩阵隐式做 RGB→YUV。若输出容器/VUI 的 transfer 标记与本地解码器解释存在差异，须以目标读取链三方对拍实测确认并在契约中固定一种标记策略。
[M-06] 空间采样与几何变换的目标逻辑坐标必须正确处理目标域原点偏移；透视源采样不得加入未经等价性验证的有损中间降采样（本工程首版固定采用原生分辨率单次采样）
  结构维度：数据契约／采样域边界
  origin：repository
  validation：locally-observed
  证据：本仓 `Sources/DogSCApp/MediaEngine/ContinuousCornerMask.swift:27-30`（`center = rect.xy + rect.zw * 0.5`、`abs(destCoord() - center)` 相对目标 `rect` 原点计算，非零原点成立）及 `Sources/DogSCApp/MediaEngine/SharedFrameRenderer.swift:956`（`canvasToNative = sourceToCanvas.inverted()` 在原生坐标先裁圆角）、`:980,982` 与 `:992,998`（注释「the recorded pixels travel from their native crop straight to the final 3D quad ... the screen texture itself must be sampled once」）；scope 为本仓 Mac 参考实现（`648c2d7`，`Sources` 树 `017583c`）坐标域与透视采样实现。
  边界：适用于非零或负原点裁剪域、圆角遮罩外扩及透视变换；手写 HLSL 用 `SV_Position` 时必须明确 `SV_Position` **本身已是像素中心坐标**（整幅 viewport 左上角像素为 `(0.5, 0.5)`，**不得再额外加减 `0.5`**），只按目标域公式映射 `local = svpos.xy - viewportTopLeftXY` 到 `target.minX` / `target.maxY` 域。关于透视预滤波：Mac 用原生单次采样证明了「先缩到预览画布尺寸再投影」会造成文字与一像素 UI 边缘二次采样发虚，因此本工程第一里程碑在工程契约中固定采用原生分辨率单次采样；若未来提出替代性预滤波方案，只有在预注册的半透明/文字边缘像素对拍（梯度与色边指标）证明与原生单次采样等效后才可采用，不得暗中以显存为由降级最终成像语义。
[M-07] 可变帧率源映射到输出帧网格时，默认保持最后一个不晚于目标的有效样本；无当前样本时先取切片首个正式样本填头部空隙、仍无才回退跨切点预滚帧，且切换切片或 seek 必须重置全部游标与兜底状态
  结构维度：时间模型／采样规则
  origin：repository
  validation：locally-observed
  证据：本仓 `Sources/DogSCApp/Export/ExportMediaReaders.swift:205,250`（slice 标识或 `outputStart` 变化时重新 `open`，`close` 清空游标，`:255` `nextSample = nil` 等）与 `:218,222-224`（源裁切起点前 preroll 样本仅当 `end = sampleStart + sampleDuration` 满足 `end > sourceStart` 真正跨越切点时暂存 `leadingHeldBuffer`）；核心优先级 `:236-237`（消费所有 `outputPresentationTimeStamp <= target + 1e-9` 的样本更新 `currentBuffer`）、`:241`（仅当 `currentBuffer == nil` 且存在预读 `nextSample` 时取该紧邻首个正式样本）、`:246-247`（`currentBuffer` 仍空时才返回 `leadingHeldBuffer`）；scope 为本仓 Mac 参考实现（`648c2d7`，`Sources` 树 `017583c`）导出读取器分支顺序。
  边界：适用于静态画面长间隔不发帧或帧间隔不均匀的源。三级优先顺序**不可颠倒**：① 最后不晚于 `target + 1e-9` 的当前有效帧 `currentBuffer` → ② 切片首个有效正式样本（仅 `currentBuffer` 为空时用于首帧前头部空隙，取后游标前移）→ ③ 跨切点 `leadingHeldBuffer`（最后兜底）；严禁把③排在②前导致切点头部吐上一段画面。进入有效区持有 `currentBuffer` 后绝不消费晚于 `target` 的未来帧；随机 seek 后也必须执行同一消费规则，使同一 `outputTime` 顺序与随机 seek 所选源帧像素完全一致。
[M-08] 输出帧数与呈现时间戳必须来自固定时间刻度的整数帧网格公式而非浮点累加，非整帧结束通过会话结束时间或封装裁切表达
  结构维度：时间模型／帧网格
  origin：repository
  validation：locally-observed
  证据：本仓 `Sources/RecorderCore/OutputFrameSchedule.swift:5,7`（end-exclusive 定义与整数 tick 网格）、`:28-29`（`presentationTimescale = 90_000`，可被 30/60/90/120 整除（源码注释仅列 60/90/120））、`:44`（`ticksPerFrame = timescale / rate`）与 `:68-69,74-75`（`firstFrameIndex(atOrAfter:frameRate:)` 中令 `scaled = time * Double(frameRate)`、`nearest = scaled.rounded()` 四舍五入到最近整数，若 `abs(scaled - nearest) <= 4 * max(scaled.ulp, nearest.ulp)` 取 `nearest`，否则取 `scaled.rounded(.up)` 向上取整）及 `Sources/DogSCApp/Export/DirectExportPipeline.swift:589`（`writer.endSession(atSourceTime: ...)`）；scope 为本仓 Mac 参考实现（`648c2d7`，`Sources` 树 `017583c`）输出调度与封装。C# 注意 `.NET Math.Round` 默认银行家舍入与 Swift `.rounded()` 默认 `.toNearestOrAwayFromZero` 的差异，实现须显式指定 MidpointRounding.AwayFromZero 对齐。
  边界：适用于要求帧数精确且非整帧时长可控的视频导出；禁止累计浮点帧间隔生成时间戳，也禁止多输出一整帧把成片拉长。整数刻度须能整除目标帧率集合（如 90 kHz 对 30/60/90/120）；测试必须用表驱动边界向量（精确整帧、非整帧尾、`n/60*60` 往返 ulp 噪声、极小非零尾）验证整数 `PTS(n) = n * ticksPerFrame` 零容差与 end-exclusive 边界。
[M-09] 独立编码分段合并前必须校验样本表与编码格式一致，并用全片统一的解码超前量重写呈现与解码时间戳
  结构维度：时间模型／拼接一致性
  origin：repository
  validation：locally-observed
  证据：本仓 `Sources/DogSCApp/Export/PreparedVideoReader.swift:40`（`file.span.firstFrame == nextFrame` 段帧区间连续校验）、`:58,60`（每段恰一个 formatDescription 且与首段 `CMFormatDescriptionEqual` 相等）、`:73,78-79,81,98`（令段偏移 `offset = storedFirstFrame`、段内第 `frame` 个解码序样本的相对呈现时间 `pts = samplePTS - firstInSegment`、理论解码网格时间 `decode = (offset + frame) * ticksPerFrame`，全片共享 `decodeLead = max(decodeLead, decode - pts)` 并统一换算 timescale）及 `:146,150,156-159`（校验 `position = localTicks / ticksPerFrame` 落在网格内不重复、源 DTS 严格递增，重写 `outPts = (span.firstFrame + position) * ticksPerFrame`、`outDts = (span.firstFrame + received) * ticksPerFrame - decodeLead` 并强制 `dts <= pts`）；scope 为本仓 Mac 参考实现（`648c2d7`，`Sources` 树 `017583c`）预渲染段合并。
  边界：适用于各自独立编码可能含 B 帧重排的分段合并；每段边界需具备独立可解码起点（工程契约要求解码序首样本为 IDR/sync 关键帧——`PreparedVideoReader` 内未显式检查 keyframe 标志，属编码生成侧的输入义务，必须在编码与拼接测试里断言），禁止直接拼接原始 DTS 或每段从 0 重起解码时间戳（`received` 段内计数器每段清零但公式锚定全局 `span.firstFrame` 再减全片统一 `decodeLead`）。
[M-10] 派生预渲染或编码缓存键必须覆盖所有影响输出的参数与内容版本，且只发布完整校验通过的不可变产物，并用所有者代次令牌拒绝过期写入
  结构维度：资源边界／缓存有效性
  origin：repository
  validation：locally-observed
  证据：本仓 `Sources/DogSCApp/Export/PreparedVideoFingerprint.swift:134-136,140`（SHA-256 前缀哈希纳入字面格式标签 `"picture-v3"`、应用 `CFBundleVersion` 与 `CFBundleShortVersionString` 及输出 `dimensions`）与 `:361`（纳入源文件版本集合）、`:374-375`（存在 `legacyCatalogs` 兼容匹配分支：仅在满足兼容子集条件且命中旧指纹时才返回旧指纹）以及 `Sources/DogSCApp/Export/PreparedVideoVault.swift:42` 注释「Only finished, immutable video is published here.」与 `:137,141`（按 owner 校验 `generation` token 拒绝旧代次写入）；scope 为本仓 Mac 参考实现（`648c2d7`，`Sources` 树 `017583c`）缓存指纹与发布机制——Mac 代码此处依赖字面 `picture-v3` 与应用版本号代表渲染/色彩管线变化，并未逐文件计算 shader 内容哈希或单列色彩契约哈希。
  边界：适用于跨编辑会话复用昂贵渲染或编码中间结果。因参考实现主要依赖 App 版本与固定标签间接失效，**若只 bump 人工标签而开发者改了 shader 或色彩公式忘改标签，旧缓存仍会命中（脏缓存）**；目标端缓存键必须覆盖输入源版本、渲染器/shader 版本或内容哈希、色彩契约版本、尺寸、帧率、时间线区间/缩放/编辑参数与音频参数，并必须用自动化检查强制约束（如 CI 检测 `.hlsl`/色彩契约源文件变更而渲染版本常量未 bump 即构建失败，或直接哈希全部 shader 源内容免去人为 bump 遗忘）。失败、取消、设备丢失半成品绝不发布或命中，发布后只读不可变。本条术语中的「所有者代次」指缓存 owner 的 `generation` 计数，与会话 `epoch` 区分。
[M-11] 已编码压缩音频段在复用与拼接时必须保持原始编码包不变并显式传递 priming/尾部裁切映射，容器时间刻度不得把播放映射向下取整截尾；仅在格式改变或必须重混时重编码并重新计算裁切
  结构维度：时间模型／封装完整性
  origin：repository
  validation：locally-observed
  证据：本仓 `Sources/DogSCApp/Export/DirectExportPipeline.swift:452-457`（已编码音轨分支把 `writer.movieTimeScale` 设为 `48_000`——注释指出默认 movie clock 600 Hz 会在 remux 时把缓存 AAC edit list 向下取整，故用 48 kHz 保住样本级尾部）与 `:458-469`（注释「Keep the original AAC packets and both trim attachments. Decoding and re-encoding would introduce a second priming interval and another lossy generation」，断言单一格式为 AAC、`mSampleRate == 48_000`、双声道、起点为 0 且时长差 `<= 0.002` 秒后用 `outputSettings: nil` 原样复用；不满足即抛「预处理音轨与当前成片不匹配」）及 `:471,484-485`（未编码输入才设 AAC outputSettings 并从源 `timeRange` 解码编码）；scope 为本仓 Mac 参考实现（`648c2d7`，`Sources` 树 `017583c`）导出音频 passthrough/重编码分流。48 kHz、双声道与 2 ms 容差为 Mac 实例参数而非跨平台普适常数。
  边界：适用于已编码 AAC 段的 passthrough/remux 与分段导出。禁止把可复用的已编码音频统一解码成 PCM 再编码（会叠加第二段 priming 静音并产生二次有损代际，且因原始 packet 含 priming 使未应用 edit list 的 raw PTS 不等于可听起点）；封装容器与 edit list 的时间刻度必须足够细以整数或受控舍入表达媒体 trim（算术机理：一帧 AAC 为 1024 个音频样本，在 48000 Hz 媒体刻度下恰为整数 `1024` tick，而在默认 600 Hz 容器刻度下为 `1024 * 600 / 48000 = 12.8` tick，非整 tick 的 edit list 时长或偏移在 600 Hz 刻度下会被向下取整到整数 tick（如一帧 AAC 的 `12.8` tick 被截成 `12` tick），单次 trim 量化即损失 `0.8` tick（约 64 个 48 kHz 样本；单 tick 量化上界为 1 tick 即 80 样本），该损失发生在每处 edit list trim 而非逐帧连续累计，多段拼接时各段 trim 误差再叠加，故 Mac 选用 48000 使每个音频样本都是整数刻度）。端点验收必须以**应用 edit list/播放映射后的解码 PCM 样本序列**为准，不能以 raw packet 时长或 PTS 自证；验证「未重编码」须比对源与封装后原始 AAC access-unit（AU）数量、顺序与逐 AU SHA-256 完全一致。确需重混或换格式重编码时必须按编码器实测 priming 重新标注裁切，不得沿用旧 edit list。
[M-12] 外部输入视频解码时必须显式读取并按源帧色彩元数据（matrix、range、primaries、transfer）转换到统一工作空间，未知元数据采用受控默认规则并记录，不得交由底层组件以隐式默认值转换后不核对
  结构维度：数据契约／输入色彩转换
  origin：model
  validation：unverified
  证据：无（尚未取得目标端 FFmpeg 解码输入色彩转换在本工程 Mac 参考样本上验证通过的直接证据；Mac 参考实现的输出侧契约见本图输出色彩条款，Mac 输入转换由 Core Image 色彩管理承担而未提供手写矩阵代码，本规则是针对目标端自管 FFmpeg 解码链路提出的承重工程契约假设，待前置真实素材对拍探针核销）
  边界：适用于来源混杂（BT.601 vs BT.709 matrix、limited 16~235 vs full 0~255 range、不同 transfer）的外部或异平台录制素材；未知/缺失元数据采用固定默认表（默认值的确定须经 Mac 对拍确认并集中在一处常量表，不能散落在各调用点）并记录诊断。本条 `unverified` 的核销证据为真实多矩阵/多 range 样本经 FFmpeg 解码到工作空间后与 Mac 参考帧的像素对拍（PSNR、色块平均差、暗部/高光不裁切）以及未知元数据回退测试（本工程由探针 6 与探针 7 承担）；对拍未达标前不得把本条当作已验证事实写入 ready 前提或凭标签判 PASS。
[M-13] 几何 warp 滤镜的着色器地址函数、输入域外扩（ROI）计算与 CPU 侧逆坐标函数必须使用同一组几何常数与收敛参数；禁止只翻译 shader 而给焦点或边界另写一套不一致的近似
  结构维度：数据契约／跨层坐标一致性
  origin：repository
  validation：locally-observed
  证据：本仓 `Sources/DogSCApp/MediaEngine/ScreenOpticsRenderer.swift:38,51`（kernel 构造函数允许传入非默认 `coordinates` 字符串，默认 `"destCoord()"` 在 `:38`，`:51` 使用插值参数而非裸 `destCoord()`——证明并非所有 kernel 消费裸 `destCoord()`）、`:69-71`（`curvature = 0.0575` 与参数化地址函数 `tubeAddress = destCoord() + (destCoord() - 0.5 * size) * (curvature * power * (...))`）、`:84-86`（`crtMask` 为独立的 `CIWarpKernel`，输出 `tubeAddress` 作坐标映射）、`:92-94,97-99,105-107`（`tubeRegion` 按 `k = 0.5 * curvature * amount` 计算 `insetBy(dx: -ceil(k * width + 1), dy: -ceil(k * height + 1))` 外扩输入域，用于 `samplingBounds` 与 `roiCallback`）与 `:110,115,118,120,122`（CPU `focus(_:extent:screen:)` 用同一 `curvature` 构造多项式参数 `k = curvature * amount` 并做固定 **4 次牛顿迭代** 求逆）；scope 为本仓 Mac 参考实现（`648c2d7`，`Sources` 树 `017583c`）CRT 质感跨 shader/warp/ROI/CPU 四路径实现（本机仓内未观测到其它独立 `CIWarpKernel` 类型，其它带 `roiCallback` 的 kernel 只扩域未自定义 warp 映射）。
  边界：适用于存在非恒等空间地址映射（桶形畸变、镜头形变等）且 UI 焦点/运镜/ROI 需与变换后像素对齐的效果。三处耦合参数（曲率系数、尺度参数、逆函数迭代次数）必须来自同一份翻译自源文件的几何常量定义：只翻译 shader 漏掉 ROI 外扩会在放大卡圆角处产生边缘裁切伪影；CPU 逆函数常数或迭代次数与 shader 不一致会使焦点偏离目标；假设所有 kernel 都只用裸 `destCoord()` 会漏掉 `CIWarpKernel` 专用输出坐标语义与参数化 `coordinates` kernel。验收 oracle 包括已知 focus 点经正变换后与 CPU 逆映射结果重合（误差 < 0.5 像素）、四条画布边中点保持不动与外扩边界像素覆盖核对。
