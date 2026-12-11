# 多线程下载器 · Multi-Thread Downloader

**版本 Version：v1.00.02.74**
**包名 Package：com.copilot.mtdownloader**
**平台 Platform：Android 7.0+（minSdk 24 / targetSdk 35）**
**体积 Size：约 291 KB**
**开源协议 License：个人使用**

---

## 中文简介

一款轻量但功能完整的安卓下载工具。把文件切成多段并发下载，支持 Wi-Fi + 移动网络**双链路聚合**、断点续传、下载限速与后台下载；内置网页资源嗅探、网盘/视频解析与多个实用工具，界面采用液态玻璃风格。

### ✨ 核心亮点

- ⚡ **多路径传输（Multipath）**：同时走 Wi-Fi + 蜂窝两条链路分流聚合带宽，一条链路断开自动迁移分片续传，不会因切换网络而下载失败（可在设置中开关）
- 🚀 **多线程加速**：HTTP Range 分段并发，最高 2048 线程；智能模式按文件大小自动选线程；单线程失败自动续段重试
- 💪 **断点续传**：中断/失败/杀进程/重启后，凭 `.part` 元信息从已下载部分继续，绝不从头再来
- 🔋 **后台下载**：前台服务 + 常驻进度通知，退出界面/锁屏仍持续下载
- 🎨 **液态玻璃界面**：渐变底色 + 半透明玻璃卡片 + 高光描边；底部悬浮导航栏，透明度可调

### 主要功能

**下载相关**
- **多协议链接**：普通直链、QQ 闪传、百度/阿里/夸克/115/迅雷等国内网盘、Google Drive / Dropbox / OneDrive 国外网盘、GitHub 加速线路、B站/抖音/YouTube 等视频链接
- **网页资源寻找**：输入网页地址，抓取页面中的图片/视频/音频/文件直链，列表展示后点选即下载
- **资源探测**：下载前探测文件大小、类型、是否支持分段
- **下载限速**：不限 / 512KB / 1M / 2M / 5M / 10M 每秒，单线程多线程均生效
- **下载前预览**：开始前确认链接/线程/路径信息（可关）
- **下载队列**：批量加入顺序下载，杀进程重启后自动恢复未完成任务
- **校验码**：下载完成自动计算 MD5 / SHA-1 / SHA-256，记录可查
- **下载统计**：总下载数/大小/成功率/文件数，历史记录与文件管理
- **下载管理**：历史记录（链接/路径/大小/时间/校验码）、下载目录浏览/打开/分享/重命名/清理、视频音轨提取 M4A、图片预览

**内置工具箱**（底部「工具」tab 内切换，App 内独立宫格页面）
- 📦 **APK 解析工具**：选任意 APK 查看应用名/版本/权限/组件/签名指纹（MD5/SHA1/SHA256）
- 🌐 **局域网文件互传**：把设备变成 HTTP 服务器，同 WiFi 下电脑浏览器免数据线传文件
- 🔒 **应用锁**：给指定应用加 4 位密码（基于系统无障碍服务，需手动授权）
- 🔍 **网络诊断箱**：Ping / DNS 查询 / 端口探测 / 网速测试
- 🕵 **网页资源寻找**、📊 **下载统计**

**其他**
- **三语界面**：中文 / English / 日本語，一键切换
- **自定义保存目录**：设置页选择下载保存位置
- **WiFi 优先**：仅 WiFi 下载开关，避免流量下载
- **合规保护**：首次启动免责声明（阅读 5 秒后方可同意）、视频解析前风险确认、网盘/多线程功能需手动开启并阅读免责提示

### 使用提示
- 本站解析依赖第三方公开服务，可用性由其决定
- 网盘 / 多线程下载需在「设置」中开启相应开关后才可用，否则仅支持直链单线程
- 多路径传输会同时消耗 Wi-Fi 与移动流量，请留意流量套餐
- 请仅用于个人合法用途：有权内容备份、公开素材保存、学习研究；请勿传播侵权内容、去水印搬运或商用

### 安装
从 [Releases](https://github.com/1abc-stack/multi-thread-downloader/releases) 下载最新 APK，直接在安卓设备安装即可（需允许安装未知来源应用）。

---

## English Overview

A lightweight yet full-featured Android downloader. Splits files into parallel chunks, supports **Wi-Fi + cellular multipath aggregation**, resume, speed limiting and background downloading; bundles a web resource sniffer, cloud/video parsing and several utilities, with a liquid-glass UI.

### Key Highlights

- ⚡ **Multipath transfer**: uses Wi-Fi and cellular links simultaneously to aggregate bandwidth; auto-migrates chunks when a link drops (toggleable in settings)
- 🚀 **Multi-thread acceleration**: HTTP Range segmented download, up to 2048 threads; smart auto thread count; auto-resume failed chunks
- 💪 **Resume support**: resumes from `.part` metadata after interruption, failure, process kill or reboot
- 🔋 **Background download**: foreground service + persistent progress notification
- 🎨 **Liquid-glass UI**: gradient backdrop, translucent glass cards, highlight strokes, floating bottom nav with adjustable transparency

### Key Features

- **Multiple link types**: direct links, QQ Flash Transfer, Chinese cloud drives, Google Drive / Dropbox / OneDrive, GitHub mirror acceleration, video links
- **Web resource finder**: extract media/file direct links from any web page
- **Resource probe**, **speed limit**, **download preview**, **persistent queue**, **MD5/SHA-1/SHA-256 checksums**, **download statistics**
- **Toolbox**: APK inspector, LAN file transfer, app lock, network toolkit, web sniffer, statistics
- **Trilingual UI**: Chinese / English / Japanese
- **Custom save directory**, **WiFi-only mode**, compliance safeguards

### Notes
- Link parsing relies on third-party public services; availability depends on them
- Cloud / multi-thread downloads must be enabled in Settings first
- Multipath consumes both Wi-Fi and mobile data — mind your data plan
- Use only for lawful personal purposes. Do not distribute copyrighted content or use commercially.

### Install
Download the latest APK from [Releases](https://github.com/1abc-stack/multi-thread-downloader/releases) and install directly on Android (allow install from unknown sources).
