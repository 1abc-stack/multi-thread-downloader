# 多线程下载器 · Multi-Thread Downloader

**版本 Version：v1.00.00.13**
**包名 Package：com.copilot.mtdownloader**
**平台 Platform：Android 7.0+（minSdk 24 / targetSdk 34）**
**体积 Size：约 67 KB**

---

## 中文简介

多线程下载器是一款轻量的安卓下载工具，支持把文件切成多段并发下载，最高可设置 2048 线程，并提供智能加速、资源探测、下载记录与目录管理等功能。

### 主要功能
- **多协议链接**：普通直链、QQ 闪传、百度/阿里/夸克等国内网盘、Google Drive / Dropbox / OneDrive 国外网盘、GitHub 加速线路、B站/抖音/YouTube 等视频链接
- **网页资源寻找**：输入网页地址，抓取页面中的图片/视频/音频/文件直链，列表展示后点选即下载（纯 HTTP 抓取，不依赖第三方 API）
- **多线程加速**：HTTP Range 分段并发，最高 2048 线程；智能加速按文件大小自动选线程数；失败自动续段重试
- **资源探测**：下载前探测文件大小、类型、是否支持分段
- **视频解析**：视频链接解析出直链后多线程下载；遇到站点验证码可弹窗输入后重试
- **GitHub 加速**：多条镜像线路自动切换，失败自动换线
- **下载管理**：下载记录（链接/路径/大小/时间）、下载目录浏览清理、视频音轨提取为 M4A、图片预览
- **三语界面**：中文 / English / 日本語，界面内一键切换
- **合规保护**：首次启动免责声明（阅读 5 秒后方可同意）、视频解析前风险确认

### 技术特点
- 纯 Java 平台 API，无第三方 SDK
- 每个分段独立文件句柄，RandomAccessFile 定位写入
- greenvideo 接口 RSA + AES 混合加密客户端（纯 JDK 实现）
- 固定签名，支持覆盖安装更新
- R8 代码压缩与混淆（minify 已启用）

### 使用提示
- 本站解析依赖第三方公开服务，可用性由其决定
- 请仅用于个人合法用途：有权内容备份、公开素材保存、学习研究；请勿传播侵权内容、去水印搬运或商用

---

## English Overview

Multi-Thread Downloader is a lightweight Android downloader that splits files into parallel chunks, supporting up to 2048 threads, with smart acceleration, resource probing, download history and file management.

### Key Features
- **Multiple link types**: direct links, QQ Flash Transfer, major Chinese cloud drives, Google Drive / Dropbox / OneDrive, GitHub with mirror acceleration, and video links from Bilibili / Douyin / YouTube
- **Web resource finder**: enter a web page URL to extract image/video/audio/file direct links, list them and download by tapping (pure HTTP parsing, no third-party API)
- **Multi-thread acceleration**: HTTP Range segmented concurrent download, up to 2048 threads; smart mode auto-picks thread count by file size; auto-resume on failed chunks
- **Resource probe**: inspect file size, type and range support before downloading
- **Video parsing**: resolve video links to direct URLs, then download in parallel; in-app captcha prompt when the site requests verification
- **GitHub acceleration**: multiple mirror lines with automatic fallback
- **Download management**: history (link/path/size/time), download folder browser & cleaner, video-to-M4A audio extraction, image preview
- **Trilingual UI**: Chinese / English / Japanese, switchable in-app
- **Compliance safeguards**: first-run disclaimer (5-second wait before acceptance) and risk confirmation before video parsing

### Technical Highlights
- Pure Java with platform APIs, no third-party SDKs
- Independent file handle per segment with RandomAccessFile offset writes
- RSA + AES hybrid encryption client for the greenvideo API (pure JDK implementation)
- Fixed signing key for seamless in-place upgrades
- R8 code shrinking enabled

### Notes
- Link parsing relies on third-party public services; availability depends on them
- Use only for lawful personal purposes: backing up content you own, saving public materials, study and research. Do not distribute copyrighted content, remove watermarks for reposting, or use commercially.
