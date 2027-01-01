# Shared/fixtures — 跨端互读 golden 测试样本归口

本目录存放用于验证「Mac 写的工程 Windows 能读、Windows 写的工程 Mac 能读」的 golden 样本工程。

## 命名铁律（防上游 CI 拒绝）

1. **严禁直接以 `.dogscproject` 或 `.silkyproject` 后缀目录提交进本目录**：上游 `release.yml` 的 `git ls-files` pathspec `'*.dogscproject/**'` 匹配任意层级同名目录内容，一旦跟踪即导致作者发版流水线失败；根 `.gitignore` 也有 `*.dogscproject/` 忽略规则。
2. **正确目录命名**：使用 `<slug>-project/`（全小写 kebab-case，后缀 `-project`），例如：
   ```text
   Shared/fixtures/
   └─ minimal-single-source-project/      ← 普通文件夹名，不以 .dogscproject 结尾
      ├─ fixture.json                     ← 记录期望时长、轨道数、断言点的元数据（可选）
      └─ package/                         ← 内部按工程包目录结构平铺存放文本文件与极小媒体
         ├─ project.json
         ├─ events/pointer.jsonl
         └─ media/...（极小合成素材）
   ```
3. **测试运行时怎么用它**：测试代码把 `<slug>-project/package/` 整体复制到系统临时目录下的 `<临时目录>/<slug>.dogscproject/`，然后把它当作真正的 `.dogscproject` 工程包打开测试。测试结束后删除临时副本。

## 样本内容准入红线

- **最小体积**：单个 fixture 目录总大小控制在 **≤ 512 KB** 以内（优先放小体积合成纯色短视频、1~2 秒提示音、小 PNG 与 JSON 文本）。严禁把 Mac 上几十 MB 的真实录屏工程直接拷进来（真实录屏可用脚本压缩/裁剪成 1 秒低分辨率合成源替代）。
- **绝对脱敏**：
  - 样本内所有包内引用一律写 POSIX `/` 相对路径；
  - 样本内若需演示「外部绝对路径引用」字段，只写明显非个人的占位路径（如 `EXTERNAL_PLACEHOLDER_DO_NOT_RESOLVE.mp4` 或平台中立的示例路径并在外层 `fixture.json` 标明该素材预期处于离线/relink 测试态），**绝不写入 `/Users/<真实用户名>/...` 或 `C:\Users\<真实用户名>\...` 真实用户路径**；
  - 不得包含个人姓名、真实邮箱、截图中的个人桌面隐私、任何 token 或设备序列号。
- **覆盖渐进扩充**：按场景加 fixture（如 `minimal-single-source-project`、`pointer-autozoom-project`、`external-relink-missing-media-project`、`future-version-refusal-project` 等），每个 fixture 职责单一，方便审查 diff。大版本升级时保留旧版本 fixture 用于向后兼容测试，另建新版本目录。
