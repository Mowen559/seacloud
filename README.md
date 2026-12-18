<div align="center">

# SeaCloud / 墨海云笈 🌊

**中立的跨平台低代码规则执行容器与多媒体测试客户端**  
**A Neutral Cross-Platform Low-Code Rule Execution Container & Multimedia Test Client**

[![Official Website](https://img.shields.io/badge/Official%20Site-mowen.cc.cd-0ea5e9?style=flat-square&logo=googlechrome&logoColor=white)](https://mowen.cc.cd/)
[![Latest Release](https://img.shields.io/github/v/release/Mowen559/seacloud?style=flat-square&color=brightgreen&label=Release)](https://github.com/Mowen559/seacloud/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20TV%20%7C%20Windows%20%7C%20macOS%20%7C%20iOS-green?style=flat-square)]()
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue?style=flat-square)](./LICENSE)
[![Disclaimer](https://img.shields.io/badge/Disclaimer-Official-red?style=flat-square)](./DISCLAIMER.md)
[![Author](https://img.shields.io/badge/Author-Mowen559-orange?style=flat-square)](https://github.com/Mowen559)

🌐 **官方地址 / Official Website**: **[https://mowen.cc.cd/](https://mowen.cc.cd/)**

[简体中文](#zh-cn) · [English](#en)

</div>

---

<a id="zh-cn"></a>
## 🇨🇳 简体中文

> **SeaCloud（墨海云笈）** 是一款基于 Flutter 构建的高性能、现代化**跨平台低代码规则执行容器与测试客户端**，原生支持 Android 移动端、Android TV 电视盒子、Windows、macOS 与 iOS。程序深度集成动态组件渲染引擎（轮播大屏、瀑布流、双列卡片、选集矩阵等）、工业级 MPV 音视频内核、QuickJS 同构脚本沙箱、局域网设备协同与 60fps 轨道式弹幕渲染系统，专为低代码规则调试、动态界面求值与多媒体流实测而设计。

> [!IMPORTANT]
> ⚖️ **官方发版免责声明**：本软件为开源中立的通用媒体播放与规则执行沙箱，官方发行包中**坚决不内置、不提供、不分发任何受版权保护的音视频或图文内容**。下载与使用前请务必仔细阅读完整版 [《官方发版免责声明》(DISCLAIMER.md)](./DISCLAIMER.md)。

### 🌐 官方渠道

- **官方网站 / 下载中心**：[https://mowen.cc.cd/](https://mowen.cc.cd/)
- **GitHub 仓库**：[https://github.com/Mowen559/seacloud](https://github.com/Mowen559/seacloud)
- **GitHub Releases**：[https://github.com/Mowen559/seacloud/releases](https://github.com/Mowen559/seacloud/releases)
- **问题反馈 (Issues)**：[https://github.com/Mowen559/seacloud/issues](https://github.com/Mowen559/seacloud/issues)

### 🚀 核心特性

- 📱 **全平台统一响应式架构**：基于 Flutter 构建，原生支持 Android（手机/平板）、Android TV（电视/机顶盒）、Windows、macOS 与 iOS，兼顾触控交互与遥控器焦点导航。
- 🧩 **低代码动态组件与脚本沙箱**：内置 QuickJS 同构脚本沙箱与声明式页面渲染引擎，支持海阔生态规则、TVBox/CatVod 规则与动态 DSL 组件即时求值与预览。
- 🎬 **专业级多媒体播放器**：
  - 集成工业级 MPV 硬件加速解码内核，支持多种流媒体协议、倍速、画质与画面比例自适应调节；
  - 支持小屏沉浸式手势/底部控制抽屉与桌面端内联播放。
- 💬 **60fps 轨道式弹幕系统**：高帧率平滑轨道弹幕渲染，支持多通道弹幕源热备切换。
- 📡 **局域网协同与大屏投屏**：支持 DLNA 投屏、局域网节点自动发现与跨设备指令协同。
- 🔒 **纯中立本地优先 (Local-First)**：历史记录、收藏与用户导入的自定义规则仅存储于本地设备，零云端采集。

### 📦 安装包下载

推荐前往官方发布页面 **[https://mowen.cc.cd/](https://mowen.cc.cd/)** 一键匹配您的设备版本，或直接从 **[GitHub Releases (v1.1.0)](https://github.com/Mowen559/seacloud/releases/latest)** 下载：

| 平台 | 推荐安装包 | 说明 |
| :--- | :--- | :--- |
| **Android 手机 / 平板** | `MoHai-arm64-v8a-v1.1.0.apk` | 现代主流 64 位设备首选（另有 32 位 `armeabi-v7a` 与全架构 `universal` 包） |
| **Android TV / 电视盒子** | `MoHai-TV-universal-v1.1.0.apk` | 适配智能电视、当贝/Android TV 遥控器与大屏焦点导航 |
| **Windows (x64)** | `MoHai-x64-v1.1.0.exe` / `.zip` | 提供标准安装程序（`.exe`）与绿色免安装便携版（`.zip`） |
| **macOS** | `MoHai-macOS-v1.1.0.dmg` / `.zip` | 提供磁盘镜像（`.dmg`）与压缩包（`.zip`） |
| **iOS / iPadOS** | `MoHai-iOS-v1.1.0.ipa` | 适用于自签或测试环境安装 |

> 历史版本说明请参阅：[Release Notes v1.0.1](./release-notes-v1.0.1.md)。

### ⚖️ 严正开源协议与版权使用声明

本项目采用 **[GNU General Public License v3.0 (GPL-3.0)](./LICENSE)** 强互惠（Strong Copyleft）开源许可证。任何个人、组织或商业实体在获取、使用、引用、修改或分发基于本项目代码的衍生作品时，必须严格遵守以下条款：

1. **强制保留原作者署名与版权归属**：必须在最终交付物的显著位置（启动页/关于页面、文档首页、发布页及涉及源码文件头）声明使用了 Mowen559 的代码：
   ```text
   Portions of this software are derived from SeaCloud
   Copyright (C) 2026 Mowen559 (https://github.com/Mowen559/seacloud)
   Licensed under the GNU General Public License v3.0 (GPL-3.0).
   ```
2. **强传染互惠开源**：任何包含、链接或衍生自本项目代码的软件，其全部源代码必须在分发的同时以相同的 GPL-3.0 协议对外公开开源，**严禁闭源商用**。
3. **禁止移除版权元数据**：严禁删除、隐匿或篡改 `LICENSE` 文件、作者署名、Commit 历史或版权元数据。

### 🛡️ 免责声明摘要

使用前请完整阅读 [《官方发版免责声明》(DISCLAIMER.md)](./DISCLAIMER.md)：
1. **纯中立容器**：官方发行版不内置、不托管、不分发任何受版权保护的第三方音视频或图文内容；
2. **规则与数据源自治**：用户自行导入或加载的第三方规则与网络流媒体，其版权与法律责任由使用者自行承担；
3. **本地隐私安全**：播放记录与自定义规则 100% 留存在用户本地设备；
4. **侵权即时下架**：恪守避风港原则，如有权利人认为相关内容涉嫌侵权，请提交 [GitHub Issue](https://github.com/Mowen559/seacloud/issues)，我们将在 24 小时内核实处理。

---

<a id="en"></a>
## 🇺🇸 English

> **SeaCloud (墨海云笈)** is a high-performance, modern **cross-platform low-code rule execution container and test client** built with Flutter, natively supporting Android, Android TV, Windows, macOS, and iOS. It integrates a dynamic component rendering engine (carousels, waterfall grids, dual-column cards, episode matrices, etc.), an industrial-grade MPV media engine, a QuickJS isomorphic script sandbox, LAN device collaboration, and a 60fps track-based danmaku (bullet-comment) renderer—designed for low-code rule debugging, dynamic UI evaluation, and media stream testing.

> [!IMPORTANT]
> ⚖️ **Release Disclaimer**: This software is an open-source, neutral general-purpose media player and rule execution sandbox. Official releases **strictly do NOT bundle, host, provide, or distribute any copyrighted audio, video, or text content**. Please read the full [Official Release Disclaimer (DISCLAIMER.md)](./DISCLAIMER.md) before downloading or using this software.

### 🌐 Official Links

- **Official Website / Download Portal**: [https://mowen.cc.cd/](https://mowen.cc.cd/)
- **GitHub Repository**: [https://github.com/Mowen559/seacloud](https://github.com/Mowen559/seacloud)
- **GitHub Releases**: [https://github.com/Mowen559/seacloud/releases](https://github.com/Mowen559/seacloud/releases)
- **Issue Tracker**: [https://github.com/Mowen559/seacloud/issues](https://github.com/Mowen559/seacloud/issues)

### 🚀 Key Features

- 📱 **Unified Cross-Platform Architecture**: Built on Flutter for Android (phones/tablets), Android TV (TVs/set-top boxes), Windows, macOS, and iOS, supporting both touch gestures and D-pad remote navigation.
- 🧩 **Low-Code Dynamic UI & Script Sandbox**: Built-in QuickJS script sandbox and declarative page renderer for instant evaluation and preview of custom rule ecosystems and dynamic DSL components.
- 🎬 **Pro-Grade Media Player**:
  - Powered by hardware-accelerated MPV decoding with support for adaptive streaming, playback speed, aspect ratio, and quality controls;
  - Ergonomic mobile gesture/drawer controls and docked inline playback on desktop.
- 💬 **60fps Track-Based Danmaku**: High-frame-rate track-scheduled bullet comments with automatic fallback sources.
- 📡 **LAN Collaboration & Casting**: Supports DLNA casting, LAN peer discovery, and cross-device control sync.
- 🔒 **Local-First Privacy**: Watch history, favorites, and user-imported rules are stored strictly on your local device with zero cloud telemetry.

### 📦 Downloads

Visit the official portal at **[https://mowen.cc.cd/](https://mowen.cc.cd/)** to get the recommended build for your device, or download directly from **[GitHub Releases (v1.1.0)](https://github.com/Mowen559/seacloud/releases/latest)**:

| Platform | Recommended Asset | Notes |
| :--- | :--- | :--- |
| **Android (Phone / Tablet)** | `MoHai-arm64-v8a-v1.1.0.apk` | Recommended for modern 64-bit devices (`armeabi-v7a` and `universal` APKs also available) |
| **Android TV / TV Box** | `MoHai-TV-universal-v1.1.0.apk` | Optimized for smart TVs and remote-control focus navigation |
| **Windows (x64)** | `MoHai-x64-v1.1.0.exe` / `.zip` | Standard installer (`.exe`) and portable archive (`.zip`) |
| **macOS** | `MoHai-macOS-v1.1.0.dmg` / `.zip` | Disk image (`.dmg`) and archive (`.zip`) |
| **iOS / iPadOS** | `MoHai-iOS-v1.1.0.ipa` | For sideloading / testing environments |

> For earlier release notes, see [Release Notes v1.0.1](./release-notes-v1.0.1.md).

### ⚖️ License & Mandatory Attribution Policy

This project is licensed under the **[GNU General Public License v3.0 (GPL-3.0)](./LICENSE)** (Strong Copyleft). Any individual, organization, or commercial entity using, referencing, modifying, or distributing derivative works based on this project must strictly comply with the following terms:

1. **Mandatory Attribution**: Any software or derivative work built from this source code must prominently display credit to Mowen559 in visible locations (splash/about screens, documentation, release pages, and relevant source file headers):
   ```text
   Portions of this software are derived from SeaCloud
   Copyright (C) 2026 Mowen559 (https://github.com/Mowen559/seacloud)
   Licensed under the GNU General Public License v3.0 (GPL-3.0).
   ```
2. **Strict Copyleft**: Any software incorporating, linking to, or derived from this project must distribute its complete source code under the same GPL-3.0 license. **Closed-source or proprietary commercial distribution is strictly prohibited.**
3. **No Removal of Copyright Metadata**: Deleting, hiding, or altering `LICENSE`, author attributions, commit history, or copyright headers is strictly forbidden.

### 🛡️ Disclaimer Summary

Please read the full [Official Release Disclaimer (DISCLAIMER.md)](./DISCLAIMER.md) before use:
1. **Neutral Execution Container**: Official releases do not bundle, transcode, host, or distribute any copyrighted third-party media or text content.
2. **User Responsibility for Imported Rules**: Users bear sole legal responsibility for any third-party rules or media streams they choose to import or load.
3. **Local-Only Storage**: Playback history and custom rules remain 100% local on the user's device.
4. **Notice-and-Takedown**: In strict accordance with safe-harbor principles, if any rights holder believes content in this repository infringes their rights, please open a [GitHub Issue](https://github.com/Mowen559/seacloud/issues) and we will review and take action within 24 hours.

---

<div align="center">
  <strong>Author</strong>: <a href="https://github.com/Mowen559">Mowen559</a> ·
  <strong>Official Website</strong>: <a href="https://mowen.cc.cd/">mowen.cc.cd</a> ·
  <strong>License</strong>: <a href="./LICENSE">GPL-3.0</a>
</div>
