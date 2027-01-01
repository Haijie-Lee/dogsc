# Windows/scripts — 构建与依赖脚本目录

本目录只存放文本脚本源码（如 PowerShell `.ps1`、Python、CMake 脚本），**不存放任何二进制可执行文件或解压缓存**。

## 放什么
- 一键构建/测试/打包脚本（如未来的 `build.ps1`、`test.ps1`、`package.ps1`、`clean.ps1`）；
- 第三方依赖拉取脚本（如拉取 FFmpeg 预编译包）：必须写死版本号并**校验官方 SHA-256**，解压到 `../artifacts/vendor/<组件名>/`（位于被 `.gitignore` 忽略的 `artifacts/` 内）；
- 本地化转换脚本：读取仓库根 `../../Resources/zh-Hans.lproj/Localizable.strings` 与 `../../Resources/en.lproj/Localizable.strings`，转换成 Windows 应用可消费的资源文件。

## 路径与清理契约
1. **以脚本自身位置定位仓库根**：使用 `$PSScriptRoot`（PowerShell）或脚本文件绝对路径推导根目录，**不依赖调用者当前工作目录**，也不写死 `E:\WorkSpaces\...` 或某位开发者的个人目录。
2. **编码规范**：脚本文件以 UTF-8（PowerShell 5.1 兼容脚本如需中文注释可带 BOM，避免 Win PowerShell 5.1 按 ANSI 误读；推荐纯英文脚本输出信息减少编码坑），文本换行 LF。
3. **清理脚本安全边界**：`clean` 脚本只允许删除明确解析后的 `../artifacts/`、`../out/`、`../publish/` 与各模块 `bin/`、`obj/` 目录（删除前校验解析后的绝对路径确实以 `Windows\` 根目录开头），严禁 `rm -rf` 或 `Remove-Item` 模糊匹配整个源码目录。
4. 脚本执行超 30 秒的下载/编译流程应支持非交互运行（不弹 GUI 对话框、不阻塞等待按键输入），失败时返回非零退出码并打印可定位的错误摘要。
