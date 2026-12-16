<div align="center">

<img src="OpenBurningSuite/icon.png" width="128px">

# Open Burning Suite (简体中文版)

[![.NET 8.0](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet)](https://dotnet.microsoft.com/)
[![License: BSD-2-Clause](https://img.shields.io/badge/License-BSD_2--Clause-orange.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-blue)]()
[![Localization](https://img.shields.io/badge/Localization-Simplified_Chinese-green)]()
[![GitHub release (latest by date)](https://img.shields.io/github/v/release/Mr-Fu382/OpenBurningSuite-Chinese?color=blue&label=Release)](https://github.com/Mr-Fu382/OpenBurningSuite-Chinese/releases)

**基于上游 OpenBurningSuite v1.0.0 源码制作 (Based on upstream OpenBurningSuite v1.0.0)**

👉 **[点击这里访问原作者官方仓库 (Original Repository)](https://github.com/marcelofrau/OpenBurningSuite)**

<img src="/Screenshots/Home.png" width="75%">

</div>

---

## 📥 极速下载 (Download Now)

**本简体中文版由 Mr. Fu 维护并编译。**

### 主下载渠道 (GitHub Releases)
👉 **[前往 Releases 页面下载](https://github.com/Mr-Fu382/OpenBurningSuite-Chinese/releases/tag/v1.0.0)**

### 发行包 (Assets)

GitHub Release 中的附件采用标准命名：

| 类型 | 下载 | 运行要求 |
| :--- | :--- | :--- |
| 免安装绿色版（独立版） | [OpenBurningSuite-Chinese-win-x64.zip](https://github.com/Mr-Fu382/OpenBurningSuite-Chinese/releases/download/v1.0.0/OpenBurningSuite-Chinese-win-x64.zip) | 自带 .NET 8，解压即用 |
| 安装程序版（独立版） | [OpenBurningSuite-Chinese-win-x64-Installer.exe](https://github.com/Mr-Fu382/OpenBurningSuite-Chinese/releases/download/v1.0.0/OpenBurningSuite-Chinese-win-x64-Installer.exe) | 自带 .NET 8 |
| 免安装绿色版（依赖版） | [OpenBurningSuite-Chinese-win-x64-framework-dependent.zip](https://github.com/Mr-Fu382/OpenBurningSuite-Chinese/releases/download/v1.0.0/OpenBurningSuite-Chinese-win-x64-framework-dependent.zip) | 需自备 .NET 8 Desktop Runtime |
| 安装程序版（依赖版） | [OpenBurningSuite-Chinese-win-x64-framework-dependent-Installer.exe](https://github.com/Mr-Fu382/OpenBurningSuite-Chinese/releases/download/v1.0.0/OpenBurningSuite-Chinese-win-x64-framework-dependent-Installer.exe) | 需自备 .NET 8 Desktop Runtime |

> **⚠️ 运行提示：** 如果你下载的版本提示缺少 `.NET`，请前往微软官网下载安装 [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/zh-cn/download/dotnet/8.0)。

### 校验下载 (Integrity)

发布页提供 `SHA256SUMS.txt`，下载后可在 Windows 中校验：

```powershell
certutil -hashfile OpenBurningSuite-Chinese-win-x64.zip SHA256
```

其他平台可使用 `sha256sum -c SHA256SUMS.txt`。

> 当前 Release 仅提供 **Windows x64** 构建；Linux/macOS 构建尚未提供。

---

## 🔗 开源关联与致谢 (Credits & Relation)

- **原始仓库 (Original Repo)**: [marcelofrau/OpenBurningSuite](https://github.com/marcelofrau/OpenBurningSuite) *(Active Fork)*
- **最初作者 (Original Creator)**: [SvenGDK/OpenBurningSuite](https://github.com/SvenGDK/OpenBurningSuite)
- **汉化与维护 (Localization)**: Mr. Fu

**本项目是基于上述官方开源代码的衍生汉化分支 (Derivative Fork)。** 我们严格遵循原项目的开源精神，仅对用户界面（UI）进行了简体中文本地化，并进行了深度测试。若您想查阅最新功能开发或提交底层代码 Issue，请前往上述**原作者的官方仓库**。

> 当前中文版基于上游 **v1.0.0** 源码；上游最新发布为 **v1.1.0**，后续将按兼容性推进同步。

---

## 📖 关于原软件 (About)

**Open Burning Suite** 是一款适用于 **Windows**、**Linux** 和 **macOS** 的免费开源光盘刻录应用程序。你可以通过一个应用完成 CD、DVD、HD DVD 和蓝光光盘的刻录、复制、创建与校验。针对音频、视频、数据和游戏光盘，它提供了分步向导，方便新手快速上手；同时，高级选项也为经验丰富的用户提供了全面的控制权。

在底层，Open Burning Suite 使用原生 **SCSI/MMC 命令**直接与你的光驱通信，因此无需安装任何外部工具。它基于 **.NET 8** 和 **Avalonia UI** 构建，在每个平台上都能提供现代感十足的观感。

---

## ✨ 功能 (Features)

| | 功能 | 亮点 |
|:--:|:--------|:-----------|
| 🔥 | **刻录 (Burn)** | CD-R/RW, DVD±R/RW, DVD-RAM, HD DVD, BD-R/RE, BDXL, M-DISC · TAO/SAO/DAO/RAW 写入模式 · 动态构建 · 多份刻录 · 模拟刻录 · 超刻 · CUE 索引表 |
| 💿 | **读取 (Read)** | 输出 ISO, BIN/CUE, CCD/IMG/SUB, TOC/BIN, NRG, MDF/MDS, IMG, CDI · 原生 2352 字节扇区 · 子通道提取 · 精确音频抓取 · 游戏预设 |
| 🏗 | **构建 (Build)** | ISO 9660, Joliet, UDF, Rock Ridge, HFS+ 文件系统 · El Torito 引导光盘 · VCD/SVCD/XSVCD |
| 🎵 | **音频 (Audio)** | 制作带 CD-TEXT 的音频 CD · 将音频 CD 抓取为 WAV 或 BIN/CUE · 将音乐文件刻录到光盘 · 导入 M3U, PLS, WPL, ASX 播放列表 |
| 🎬 | **视频 (Video)** | DVD-Video 创作 (VIDEO_TS) · 蓝光 BDMV · BDAV 刻录格式 · 蓝光 3D (MVC/SBS/TAB) · 基于 FFmpeg 的转码 |
| ✅ | **校验 (Verify)** | 逐扇区完整性校验 · 光盘与镜像比对 · CRC32, MD5, SHA-1, SHA-256, SHA-512 校验和 |
| 🎮 | **游戏 (Gaming)** | PlayStation 1–5, PSP · GameCube, Wii, Wii U · Dreamcast, Saturn, Mega CD · Xbox, Xbox 360, Xbox One/Series · Neo Geo CD, 3DO, CD-i, PC Engine, Amiga CD32/CDTV, Atari Jaguar CD · LibCrypt, 全区及引导扇区补丁 |
| ⚙️ | **高级 (Advanced)** | 光盘擦除与格式化 (快速/完整) · 弹出/加载托盘 · 封盘 · M-DISC 归档 · 实时光盘可视化 |
| 🔒 | **加密 (Encryption)** | 采用 AES-256-CBC 光盘镜像加密，带密码保护 (.obse 格式) · PS3 光盘解密 (IRD/dkey/hex) |
| 🧙 | **向导 (Wizards)** | 针对音频、视频、数据、游戏、复制和空白/擦除光盘的分步快速入门向导 |

---

## 💽 支持的介质 (Supported Media)

- **CD：** CD-R/RW (74, 80, 90, 99 分钟)
- **DVD：** DVD±R/RW, DVD-R DL, DVD+R DL, DVD-RAM
- **HD DVD：** HD DVD-R/RW/RAM (单层/双层)
- **蓝光：** BD-R/RE (25–128 GB, BDXL)
- **UHD 蓝光：** UHD BD-66, UHD BD-100
- **M-DISC：** DVD, BD-R (单层/双层/三层)

---

## 🛠 从源码构建 (Build from Source)

需要 **.NET 8 SDK**：

```powershell
dotnet build OpenBurningSuite/OpenBurningSuite.csproj -c Release
```

发布 Windows x64 自包含版本：

```powershell
dotnet publish OpenBurningSuite/OpenBurningSuite.csproj -c Release -r win-x64 --self-contained true -o publish
```

---

## 📄 许可证与修改声明 (License & Modifications)

- 本项目基于上游 **OpenBurningSuite** 的源码制作，原版权归 **SvenGDK** 所有，按 **BSD 2-Clause License** 分发。完整条款见 [`LICENSE`](LICENSE)。
- 本仓库的界面中文翻译、排版调整及打包配置同样按 **BSD 2-Clause License** 分发。
- 再分发源码或二进制文件时，请保留 `LICENSE` 与原版权声明，并在文档中注明修改内容。
- 遇到翻译遗漏、乱码或界面布局问题，欢迎通过 [GitHub Issues](https://github.com/Mr-Fu382/OpenBurningSuite-Chinese/issues) 反馈。
