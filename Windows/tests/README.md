# Windows/tests — 测试工程与跨端互读测试

本目录存放 DogSC Windows 版的单元测试、集成测试与 golden 互读测试。

## 命名红线（为什么目录名是小写 `tests`）
上游 `.github/workflows/release.yml` 用 `git ls-files -- 'Tests/**' ...` 拦截大写 `Tests/` 目录下任何被 Git 跟踪的文件，命中即终止作者发版。因此本目录**必须始终保持全小写 `tests`**，且子目录中也不得再建名为 `Tests` 的文件夹。

## 放什么
- `Core` 纯算法单元测试（无窗口环境可跑）；
- `Project` 读写契约测试：原子保存、内容不变不轮换 `.previous`、旧文件损坏不污染好备份、未来 `version` 拒绝加载且不回退 `.previous`、迁移前字节备份、路径穿越（`..`）与 symlink 逃逸拦截、Windows 盘符/UNC/正斜杠解析；
- golden 跨端互读测试：读取 `../../Shared/fixtures/` 下的样本工程，在**系统临时目录**中复制并改名为 `<测试名>.dogscproject` 后测试解析与保存，再与 Mac 端基准结果做语义对照。

## 禁放内容
- **严禁直接提交 `<name>.dogscproject/` 目录**：上游 `release.yml` 的 `'*.dogscproject/**'` 和根 `.gitignore` 都会拦截。
- **严禁提交真实录屏原片或大体积 MP4/WAV**：golden 样本用合成纯色/短时长极小媒体（几 KB～几百 KB），且不包含真实用户路径、用户名或隐私内容。
- 测试产物（测试输出视频、截图、覆盖率报告）写入 `../artifacts/tests-output/`（已被 `.gitignore` 忽略）或系统临时目录，不写回本目录源码树。
