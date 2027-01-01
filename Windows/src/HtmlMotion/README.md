# src/HtmlMotion — WebView2 动效与动态标题宿主层

本目录在 Windows 上用 WebView2（Chromium）承接 DogSC 的 HTML 动效和动态标题资产，对应 Mac 端基于 WKWebView 的 HTMLMotion 机制。

## 放什么
- WebView2 运行时检测、用户数据文件夹（UDF）放置（**必须指向 `%LOCALAPPDATA%\DogSC\WebView2\`**，绝不能用默认工作目录导致项目目录或源码目录长出 `EBWebView` 文件夹！）。
- 离屏/隐藏宿主渲染、逐帧确定性时间驱动：
  - 遵循 DogSC 自定义 HTML 标记约定（`<!--dogsc-motion-v1-->`，Mac 实现参考 `Sources/DogSCApp/MediaEngine/HTMLMotion.swift`）；
  - 对实现 `window.dogsc.seek(t)` 的页面调用 `seek(t)`（`t` 为相对片段起点的秒数）；
  - 暂停页面动画（`document.getAnimations()`）并按 `t * 1000` 毫秒设定 `currentTime`，确保同一帧多次 seek 或跨帧乱序渲染结果一致；
  - 截图输出像素帧给 `../Media/` 合成，帧像素处理与 Mac 预渲染复用指纹机制对齐。
- HTML 动态标题（工程内 `assets/title-*.html`）的加载与文本属性替换（`properties` 中的字符串字段）。

## 红线
- **不修改 HTML 资产协议本身**，不往共享 HTML 文件里注入 Windows 专用 DOM 结构写回磁盘。工程包内的 `.html` 文件视为只读输入（除非执行用户在编辑器里明确发起的属性保存）。
- 加载本地 HTML 时限制其文件访问范围（WebView2 虚拟主机映射仅映射当前工程包 `assets/` 等必要目录），禁止任意 `file://` 越权读取整个用户磁盘。
- WebView2 下载/引导脚本放 `../../scripts/`；运行时安装包不提交进 Git。

## 参考源码
- `../../../Sources/DogSCApp/MediaEngine/HTMLMotion.swift`
- `../../../docs/architecture/project-format.md`
