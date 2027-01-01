---
domain: native-gpu-and-interop
status: active
---
# native-gpu-and-interop

本领域约束「原生 GPU 渲染执行、外部采集帧池与纹理资源生命周期、跨语言原生互操作边界与外部原生库加载」中的结构错误：典型问题是混淆自有纹理池与外部采集池的归还方向、把工作线程直接并发调即时命令上下文、把本设备事件查询误当跨设备完成信号、阻塞 Map 卡死渲染或无界队列吃爆内存、显存只算中间池、设备丢失后继续使用失效资源、DLL 依赖从当前目录劫持加载，以及跨边界堆释放或 C++ 异常崩溃托管进程。

## 条款

[M-01] 托管与自研原生边界不得传递 C++ 对象布局、异常或跨侧堆所有权；对象以不透明句柄引用，错误以错误码表达并可配同侧线程局部消息缓冲，数据仅按显式 C 布局的 POD/定长缓冲区传递且分配与释放归属同一侧
  结构维度：资源边界／跨语言接口
  origin：model
  validation：unverified
  证据：无（尚未取得目标端原生 DLL 压测证据；本条款是由 C ABI 设计原则推导出的工程架构规范而非自然定律——本工程契约同时允许整数错误码与同侧线程局部错误消息缓冲，调用时还需传入时间、尺寸等显式 C 布局标量/POD 参数，故不能字面理解成「函数签名里只允许句柄和错误码两种类型」）
  边界：适用于托管层（C# `LibraryImport`）调用自研原生 C++ DLL 的边界；要禁止的是未固定布局的 C++ 类对象引用、跨边界抛出的异常以及一侧分配另一侧释放的跨堆释放，不禁止 POD 结构体/基本标量/显式容量字节缓冲参数与返回错误码。本条为 `unverified` 规范，验证分两层：① ABI 压测、异常注入（含 `std::bad_alloc` 等）与 `SafeHandle` 异常路径释放配对测试核销「本实现是否满足并可靠运行该规范」（由本工程前置 C ABI 边界压测探针承担）；② 规范本身是否值得选属架构权衡，不宣称其它更宽 ABI 形式必然错误。不得仅凭条款标签判 PASS；未通过该压测前承重使用本边界的状态应为 blocked 而非 ready。
[M-02] 图形设备对象可跨线程共享使用，但即时命令上下文与 `Present` 等 DXGI 呈现/交换链调用必须归属同一执行线程
  结构维度：状态归属／并发模型
  origin：external
  validation：externally-supported
  证据：Microsoft Learn《Introduction to Multithreading in Direct3D 11》（https://learn.microsoft.com/en-us/windows/win32/direct3d11/overviews-direct3d-11-render-multi-thread-intro）官方明确：`ID3D11Device` is thread-safe 而 `ID3D11DeviceContext` is not thread-safe（多线程访问同一 context 须临界区等同步），且「Only one thread at a time should use the immediate context. However, your application should also use that same thread for Microsoft DirectX Graphics Infrastructure (DXGI) operations, especially when ... `IDXGISwapChain::Present`」，并注明「It is invalid to use an immediate context concurrently with most of the DXGI interface functions」；《Immediate and Deferred Rendering》（https://learn.microsoft.com/en-us/windows/win32/direct3d11/overviews-direct3d-11-render-multi-thread-render）说明 deferred context 录制 command list 由 immediate context 回放且不能并发回放多个 command list。无未处置官方反证。
  边界：适用于 Direct3D 11 渲染架构；工作线程可用各自 deferred context 录制 command list，但 `ExecuteCommandList` 回放、immediate context 调用（含其上的 `Map`/`Unmap`/`GetData`）与 `Present`/`ResizeBuffers` 等 DXGI 操作须由同一所有者线程执行（其它线程通过工作队列投递任务）。仅加锁保护 immediate context 而让另一线程直接调 DXGI 呈现仍违反官方「same thread」指引；若宿主交换链要求绑定特定线程，须让宿主线程与渲染所有权模型在探针中验证一致而不形成跨线程并发调用。
[M-03] GPU 资源对象引用计数存活不等于 GPU 已完成读取；CPU 覆写映射、池槽位归还重分配与跨上下文或跨设备共享访问必须匹配对应作用域的显式同步机制，不得把单设备事件查询或引用计数当作跨设备完成信号
  结构维度：生命周期／同步
  origin：external
  validation：externally-supported
  证据：Microsoft Learn《ID3D11DeviceContext::Map》（https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11devicecontext-map）说明 `Map` 会拒绝 GPU 访问该子资源且 GPU 未完成时 `D3D11_MAP_FLAG_DO_NOT_WAIT` 返回 `DXGI_ERROR_WAS_STILL_DRAWING`；Microsoft Learn《Immediate and Deferred Rendering》（https://learn.microsoft.com/en-us/windows/win32/direct3d11/overviews-direct3d-11-render-multi-thread-render）与《Introduction to a Device in Direct3D 11》（https://learn.microsoft.com/en-us/windows/win32/direct3d11/overviews-direct3d-11-devices-intro）说明命令经 immediate context 排队执行、`GetData` 只能在 immediate context 读取且须先 `ExecuteCommandList` 提交后才由 GPU 处理；Microsoft Learn《IDXGIKeyedMutex》（https://learn.microsoft.com/en-us/windows/win32/api/dxgi/nn-dxgi-idxgikeyedmutex）官方定义其为「exclusive access to a shared resource that is used by multiple devices」并提供 `AcquireSync`/`ReleaseSync`（资源须以 `D3D11_RESOURCE_MISC_SHARED_KEYEDMUTEX` 创建）；《ID3D11Device5::CreateFence》（https://learn.microsoft.com/en-us/windows/win32/api/d3d11_4/nf-d3d11_4-id3d11device5-createfence）定义了 `ID3D11Fence` 同步对象的创建接口。无未处置官方反证。
  边界：必须按作用域区分三种情形：① **同一 immediate context 上后一 Pass 按提交序直接读取前一 Pass 刚渲染的目标纹理**由 GPU 命令流顺序天然保证，无需为此插 fence——但这**不等于**「池槽位可以立即回池再分配」：只要纹理槽位归还给池并允许被后续任意任务覆写（或跨帧被重写），就必须先确认 GPU 已完成消费（如同上下文完成查询）才能重新分配空闲槽位；② **CPU 端 `Map` 覆写**仍被 GPU 读取的存储必须等待或安全 discard/错峰，且 `GetData`/`Map` 本身属于 immediate context 调用、须由 immediate context 所有者线程执行；③ **跨 device / 跨进程共享纹理**（如独立 device 解码器或其它进程产出的共享表面）：本 device 上的 event query 只反映本 device/context 命令流完成，**绝不能证明另一 device 或进程已写完/读完**，必须使用 `IDXGIKeyedMutex`（`AcquireSync`/`ReleaseSync`）或共享 fence 等跨设备原语；跨进程句柄打开与共享同步原语的具体配对用法在首次跨 device 施工前按官方页核对实现并实测。
[M-04] 实时管线的 GPU 到 CPU 回读与编码喂帧必须采用有界暂存槽位、非阻塞映射及有界下游队列背压，防止慢消费者拖死渲染或队列无界耗尽内存与显存
  结构维度：资源边界／背压
  origin：model
  validation：unverified
  证据：无（尚未取得「有界槽位 + 有界背压队列」整体结构规范在目标端压测达标的证据。机制参考——仅支持底层 API 机制存在，不代表官方规定了本结构规范或槽位数值：Microsoft Learn《ID3D11DeviceContext::Map》 https://learn.microsoft.com/en-us/windows/win32/api/d3d11/nf-d3d11-id3d11devicecontext-map 提供 `D3D11_MAP_FLAG_DO_NOT_WAIT` 与 `DXGI_ERROR_WAS_STILL_DRAWING` 非阻塞机制，并明确 deferred context 的 `Map` 只支持 `D3D11_MAP_WRITE_DISCARD` 与 `D3D11_MAP_WRITE_NO_OVERWRITE`（不支持 `D3D11_MAP_READ` 回读）；《Immediate and Deferred Rendering》 https://learn.microsoft.com/en-us/windows/win32/direct3d11/overviews-direct3d-11-render-multi-thread-render 同样规定 deferred context 的 Map 类型限制）
  边界：适用于预览帧回读与导出编码喂帧；固定槽位数与队列容量是本工程配置参数（如首版默认 3 staging 槽、4 帧编码队列）而非外部文档规定常数，本条整体作为 `model/unverified` 结构规范待压测核销。关键执行约束：① CPU `Map(D3D11_MAP_READ)` 必须在 immediate context 上、且由 **immediate context 唯一所有者线程**执行（其它线程把回读需求投递给所有者线程；不存在所谓轻量的「第二回读上下文」——D3D11 每设备只有一个 immediate context，若另建第二 device 回读就立即变成跨 device 共享纹理并承担跨设备同步义务）；② 映射期间不得对该 staging 槽位发起新 GPU 写，数据必须在 `Unmap` 前拷入编码侧缓冲；③ 实时预览遇 `DXGI_ERROR_WAS_STILL_DRAWING` 延后处理不用无 flag 阻塞 Map 卡死渲染，离线导出则可在有界超时、可取消且不持锁等待的前提下做受控有界等待；④ 队列满必须对上游施加背压或显式失败，绝不无界增长。判 PASS 只能依据慢消费者注入压测（队列长度始终不超上限、无 OOM、预览无死锁），不能凭本条标签自证。
[M-05] 显存与在飞资源预算必须同时覆盖中间纹理池、全链路驻留（含采集/解码/交换链/子进程）与最大在飞帧数，并区分预算估算值与外部实测值
  结构维度：资源边界／容量规划
  origin：model
  validation：unverified
  证据：无（尚未取得整机显存压力实测校准数据；「只限制中间池字节上限不足以保证整机显存安全」是容量模型结构推断，且单池字节估算不等于含驱动对齐/共享缓冲/子进程在内的实测驻留，具体阈值须在目标硬件实测校准）
  边界：适用于小显存显卡与高分辨率多图层叠加场景，只承诺本应用及可归因子进程的驻留加预留的外部系统余量，不承诺控制整台机器其它无关进程占用。测量口径必须区分层级：进程级 GPU 用量可用 DXGI `IDXGIAdapter3::QueryVideoMemoryInfo`（本进程 local/non-local），但**它给不出全进程群之和或整卡总量**——多进程合计与整卡占用须用系统级工具接口（如随显卡驱动提供的 NVML 接口）采集，严禁用系统内存接口（如 `GlobalMemoryStatusEx`）或进程私有工作集冒充显存。预算模型本身为估算上界，实测与估算偏差显著（例如超过 20%）说明预算模型漏项，须回改预算维度。关于阈值使用：`unverified` 是指「不能凭领域条款标签宣称阈值已被证明安全」，并不禁止把前置探针预注册的数值阈值写死为探针 PASS/FAIL 断言去实测校准——探针按预注册阈值判定通过与未校准阈值不得冒充领域已证事实两者并行不悖。本条由前置显存压力探针配齐测量仪器后核销。
[M-06] 图形设备移除或重置后，旧图形设备、交换链与依赖资源引用全部失效，必须释放旧引用并重建图形设备与资源后才能恢复渲染
  结构维度：失败语义／恢复
  origin：external
  validation：externally-supported
  证据：Microsoft Learn《Handle device removed scenarios in Direct3D 11》（https://learn.microsoft.com/en-us/windows/uwp/gaming/handling-device-lost-scenarios；标题属 UWP 示例但正文为 Direct3D 11 通用 DXGI 设备链重建流程）官方说明：`Present` 或 `ResizeBuffers` 返回 `DXGI_ERROR_DEVICE_REMOVED` / `DXGI_ERROR_DEVICE_RESET` 时「must reinitialize the Direct3D device and recreate any device-dependent resources. Release any references to graphics device resources created with the previous Direct3D device; those resources are now invalid, and all references to the swap chain must be released」，且释放旧 device 前可调 `GetDeviceRemovedReason()` 查因（`DEVICE_HUNG`/`INVALID_CALL` 反复出现提示应用发送了无效命令）。无未处置官方反证。
  边界：适用于可能遭遇驱动重置、显卡切换、外接显示器断开或远程会话切换的图形应用；除 `Present`/`ResizeBuffers` 外，渲染与资源创建/映射返回的设备丢失类 HRESULT 同样必须进入失效路径。进行中的交互预览可在全量重建后恢复（并联动重建依赖同一设备的采集会话）；本工程另加的契约强化（属工程事务规则而非该页逐字规定）是：正在编码输出的导出任务遇设备丢失必须中止并删除未完成临时输出文件，禁止带着失效设备或旧资源句柄继续拼出半损坏成片。
[M-07] 预览呈现与编码输出应直接把帧渲染进 GPU 可绘制目标或编码器兼容像素缓冲，避免每帧生成 CPU 侧位图再上传的合成往返
  结构维度：资源边界／数据通路
  origin：repository
  validation：locally-observed
  证据：本仓 `Sources/DogSCApp/MediaEngine/CoreImageFrameColorProfile.swift:48,50,52,55` 注释（「Building the context against that exact device lets Core Image encode directly into the drawable instead of creating a CPU-backed CGImage every tick」）与 `CIContext(mtlCommandQueue: commandQueue, ...)` 实现；以及 `Sources/DogSCApp/Export/DirectExportPipeline.swift:423-424,428`（直接渲染进编码器 8-bit 4:2:0 或 `32BGRA` 像素格式缓冲）与 `:287`（导出走 `MTLCreateSystemDefaultDevice()?.makeCommandQueue()` 自建 Metal 命令队列）；scope 为本仓 Mac 参考实现（`648c2d7`，`Sources` 树 `017583c`）GPU 直写免 CPU `CGImage` 往返路径——**本证据只支持直写输出目标避免 CPU 位图往返，不支持「实时采集与导出/预览必须共享同一物理图形设备实例」**（Mac 导出自建队列即为反证）。
  边界：适用于追求低延迟与低 CPU 开销的实时渲染和导出链路；若因排障或硬件兼容确需临时回退 CPU 中转路径，须显式开关、记录性能成本且不得用于宣称零拷贝性能指标达标。至于采集输入纹理与合成器是否共享同一个 GPU device 句柄直传，属另一条目标端互操作假设，不混入本条观察。
[M-08] 动态加载外部原生库时，必须用受控的加载搜索标志或进程级默认搜索配置把其子依赖解析限制在指定目录集合内，不得依赖当前工作目录或未受控标准搜索路径
  结构维度：资源边界／部署边界
  origin：external
  validation：externally-supported
  证据：Microsoft Learn《LoadLibraryExW function》（https://learn.microsoft.com/en-us/windows/win32/api/libloaderapi/nf-libloaderapi-loadlibraryexw）与《Dynamic-link library search order》（https://learn.microsoft.com/en-us/windows/win32/dlls/dynamic-link-library-search-order）官方明确：① 即便首个 DLL 指定完整路径，其子依赖仍默认按模块名参与搜索；② `LOAD_LIBRARY_SEARCH_DLL_LOAD_DIR` 把被加载 DLL 所在目录临时加在子依赖搜索列表最前（单独用时「Directories in the standard search path are not searched」，要求 `lpFileName` 全路径），`LOAD_LIBRARY_SEARCH_DEFAULT_DIRS` 组合 `APPLICATION_DIR | SYSTEM32 | USER_DIRS` 且同样不搜标准路径/CWD；③ `LOAD_WITH_ALTERED_SEARCH_PATH` 官方明确「This value cannot be combined with any `LOAD_LIBRARY_SEARCH` flag」，且其 alternate search order 仍包含 current folder 与 `PATH`，因此单独使用它不能保证子依赖脱离当前目录；④ 安全警告明确当前目录可被攻击者放置恶意同名 DLL；⑤ `SetDefaultDllDirectories` 设定的进程级默认路径在未传 `LOAD_LIBRARY_SEARCH_*` 的后续 `LoadLibraryEx` 中同样生效；⑥ Windows 7 等旧系统需 KB2533623，本工程目标 Windows 10 内置支持；⑦ 若应用存在 `.local` 重定向文件且应用目录含同名模块，`LoadLibraryEx` 会忽略指定路径改从应用目录加载。无未处置官方反证。
  边界：适用于随应用分发第三方多 DLL 依赖库（如 FFmpeg 多个相互依赖的 DLL）。工程落地须同时满足四点：① 顶层加载用全路径 + `LOAD_LIBRARY_SEARCH_DLL_LOAD_DIR | LOAD_LIBRARY_SEARCH_DEFAULT_DIRS`（**严禁**与 `LOAD_WITH_ALTERED_SEARCH_PATH` 混用或拿它当等价替代；`DLL_LOAD_DIR` 单独用连 System32 都不搜，必须配 `DEFAULT_DIRS` 使系统依赖 DLL 可解析）——.NET 8 可用 `NativeLibrary.Load` 对应 flags 组合（`UseDllDirectoryForDependencies | SafeDirectories`）或 P/Invoke `LoadLibraryExW` 并配 `SafeHandle`；② 因被加载 DLL 内部自行调 `LoadLibrary` 加载可选插件依赖时不吃顶层 `dwFlags`，须在应用启动极早期（任何原生插件/WebView2 加载前）设置进程级 `SetDefaultDllDirectories(LOAD_LIBRARY_SEARCH_DEFAULT_DIRS)` 配合 `AddDllDirectory(受控目录)`，并评估其对全进程（含 WebView2 loader）的影响；③ 受控目录放在应用安装目录固定子目录而非开发缓存目录；④ 必须做负向安全测试：受控目录中**故意拿掉**一个非系统依赖 DLL、同时在当前工作目录放同名伪造 DLL，断言加载**失败**（未从 CWD 补齐），且整个目录复制到任意干净路径后仍加载正常。
[M-09] 从外部固定容量帧池签出的捕获帧必须在 backing surface 被安全消费或拷出后及时归还池中，归还后不得再引用帧或其 surface，且在飞持有帧数必须严格小于池容量以防池耗尽停顿
  结构维度：资源边界／外部池生命周期
  origin：external
  validation：externally-supported
  证据：Microsoft Learn《Screen capture》（https://learn.microsoft.com/en-us/windows/apps/develop/media-authoring-processing/screen-capture）官方原文：① 「Each frame from the `Direct3D11CaptureFramePool` is checked out when calling `TryGetNextFrame`, and checked back in according to the lifetime of the `Direct3D11CaptureFrame` object... disposing the frame returns the buffer to the pool」且池以固定 `numberOfBuffers` 创建；② 「Applications should not save references to `Direct3D11CaptureFrame` objects, nor should they save references to the underlying Direct3D surface after the frame has been checked back in」；③ surface 尺寸恒等于创建池时的尺寸，「If the content is smaller than the frame, then the rest of the frame contains undefined data」，官方建议用 `ContentSize` 拷出子矩形；④ 调用 `Recreate` 时「all existing frames are discarded」，官方建议先处理完 pending 帧再调用；⑤ 开启 Windows HD color 时内容像素格式未必是 `DXGI_FORMAT_B8G8R8A8_UNORM`，HDR 内容用 8-bit 格式可能过曝裁切，需按整链格式或 tone mapping 处理。无未处置官方反证。
  边界：适用于 Windows Graphics Capture 等「按 frame 对象生命周期向外部固定池归还缓冲」的采集接口。注意它与自有 GPU 纹理池「未确认 GPU 完成不得重分配」的义务方向相反、不可互相替代，必须同时满足两侧安全：① **逐帧先拷出、确认本帧 GPU 拷贝完成后才归还（GPU copy 完成确认是该帧 `Dispose` 的必要前置条件）**：在 immediate context 所有者线程上把 `frame.Surface` 按 `frame.ContentSize` 子矩形拷入自有纹理池槽位（不整面盲拷把 `ContentSize` 外的未定义垃圾像素编码进成片），记录 GPU 拷贝命令提交事件 `copySubmitted`；随后在提交该拷贝的同一 immediate context 上用 event query 或 fence 做非阻塞完成查询，**只有该帧自身的 GPU 拷贝完成已被观测到完成（记 `copyCompleted`）之后，才允许对该帧调用 `Dispose`（记 `frameDisposed`）**，即每一帧都满足 `copySubmitted < copyCompleted <= frameDisposed`（以递增生命周期事件序号记录时严格为 `seqSubmitted < seqCompleted < seqDisposed`，对应 QPC 时间戳满足 `tCopySubmitted <= tCopyCompleted <= tFrameDisposed`；严禁在未观测到本帧 `copyCompleted` 前 `Dispose`，也严禁用固定 sleep 或经验延迟猜测代替完成查询）；② **在飞持有数上限只是防池枯竭背压，绝不充当拷贝完成或防覆写证明**：同时在飞未 `Dispose` 的 `Direct3D11CaptureFrame` 持有数设**严格小于池 buffer 数**的硬上限（例如池 4 缓冲时最多持有 2 帧），达到上限时立即暂停 `TryGetNextFrame` 拉取新帧、优先非阻塞轮询并归还已确认完成拷贝的旧帧——该计数上限的唯一作用是防止长期扣帧耗尽外部采集池造成供帧停顿，**已归还 surface 不被池覆写只由该帧满足 `copyCompleted` 先于 `frameDisposed` 保证，与同时在飞持有其它帧的数量无关**，同时不得借上限无界拖延已完成拷贝帧的归还；③ `Dispose` 之后绝不保存或再解引用 `frame` 或 `frame.Surface` 指针，后续多层合成只引用自有纹理池槽位；④ 帧尺寸变化/设备变更走 `Recreate` 前先处理或排空在飞持有帧（`Recreate` 会丢弃全部现存帧，对应未完成样本显式丢弃并记诊断，绝不访问已失效 surface）；⑤ 首版 SDR 采集池固定 `B8G8R8A8_UNORM`，检测到 Windows HD color/HDR 开启时按工程 parity 挂起契约显式提示降级与色彩偏差风险，不静默当普通 SDR 编码；⑥ `SystemRelativeTime` 用于时间戳时按 `TimeSpan` 100 ns 单位正确换算。验收 oracle 必须同时包含逐帧时序断言（100% 帧满足 `copySubmitted < copyCompleted <= frameDisposed`、完成事件序号严格小于 `Dispose` 事件序号，无一例在 `copyCompleted` 前 `Dispose`）、在飞持有数严格 `< 池容量` 且达上限暂停拉新期间无池耗尽停顿，以及窗口缩小后编码帧边缘无未定义像素检查。
[M-10] 同一进程内的实时采集与原生合成优先共享同一个图形设备实例并以句柄/Surface 直接传递纹理，避免跨设备或 CPU 中间拷贝；若共享路径正确性或性能不达标，必须有受控拷贝退路
  结构维度：资源边界／数据通路选型
  origin：model
  validation：unverified
  证据：无（尚未取得 Windows 端 WGC 采集与自研合成共享同一 `ID3D11Device` 的实测证据；Mac 参考实现仅证明了渲染直写目标缓冲避免 CPU 位图往返，且其预览与导出不共享单一 device，因此「采集与合成共享同一 device 实例」是 Windows 端为减少跨设备拷贝提出的目标架构假设，不是 Mac 观察事实）
  边界：适用于目标端 WGC 与 D3D11 合成同进程互操作路径（WGC 帧经图形接口互操作接口在同设备上访问或拷出）。共享同一 device 虽减少跨 device 同步需求，但**仍受外部帧池归还生命周期约束**（不能为共享而长期扣住 `Direct3D11CaptureFrame` 不还池）；若共享设备路径出现同步/色彩/生命周期错误，或实测吞吐/p95 帧耗时劣于受控「拷贝到自有纹理池」基线路径，可回退到受控拷贝方案但须显式记录拷贝与同步开销并经探针验收。本条款为 `unverified`，须由采集-合成链路的共享直传 vs 受控拷贝对照探针（在采集/渲染压力与显存探针中实测）核销，不得凭标签判 PASS。
