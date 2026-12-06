<p align="center">
  <img src="assets/icon.png" width="108" alt="MT MemoryToolkit Dark Icon" />
</p>

<h1 align="center">MT MemoryToolkit Dark · MT 内存工具 Dark</h1>

<p align="center">
  <strong>iOS 高系统免越狱动态内存分析、硬件断点调试与自动化工作台</strong>
</p>

<p align="center">
  支持通过全能签或个人证书直接安装，无需越狱与巨魔环境——<br>
  在高系统设备上开启系统级全局悬浮窗、跨进程内存读写、硬件数据与代码断点、<br>
  全引擎符号透视、独立插件合成以及 AI / MCP / Cheat Engine / H5 扩展协作。
</p>

<p align="center">
  <a href="https://github.com/susu123oss/MemoryToolkitDark-Release/releases/latest"><img alt="Latest Release" src="https://img.shields.io/github/v/release/susu123oss/MemoryToolkitDark-Release?style=flat-square&label=Latest%20Release&color=0A84FF"></a>
  <img alt="iOS 17.0-18.7.1 | 26.0-26.0.1" src="https://img.shields.io/badge/iOS-17.0--18.7.1%20%7C%2026.0--26.0.1-111827?style=flat-square&logo=apple">
  <img alt="Architecture" src="https://img.shields.io/badge/Arch-arm64e-5E5CE6?style=flat-square">
  <img alt="Install" src="https://img.shields.io/badge/Install-%E5%85%A8%E8%83%BD%E7%AD%BE%20%2F%20%E4%B8%AA%E4%BA%BA%E8%AF%81%E4%B9%A6%20%C2%B7%20%E5%85%8D%E8%B6%8A%E7%8B%B1-2563EB?style=flat-square">
  <img alt="UI Language" src="https://img.shields.io/badge/UI-English%20%7C%20%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-34C759?style=flat-square">
</p>

<p align="center">
  <a href="./README.md">English</a> · <strong>简体中文</strong>
</p>

> [!NOTE]
> **MT MemoryToolkit Dark** 是通用技术调试与动态分析工具，仅用于安全研究、逆向工程学习与已获授权的技术测试，不针对任何特定应用。

---

## 下载与安装

请前往本仓库 [**GitHub Releases**](https://github.com/susu123oss/MemoryToolkitDark-Release/releases) 下载最新安装包（历史版本归档与更新日志均在 Releases 页面查看）：

<p align="center">
  <a href="https://github.com/susu123oss/MemoryToolkitDark-Release/releases/latest"><strong>⬇ 前往下载最新版本</strong></a>
</p>

| 项目 | 说明 |
| :--- | :--- |
| **安装包格式** | `MT-MemoryToolkit Dark-*.tipa`（`arm64e` 独立应用；部分签名工具如需 `.ipa` 后缀可直接改名导入） |
| **安装方式** | 全能签等第三方签名工具或个人 / 开发者证书直接签名安装（**免越狱 · 免巨魔**） |
| **支持系统范围** | `iOS 17.0 – 18.7.1` · `iOS 26.0 – 26.0.1`（`iOS 16.x` 实验性兼容，`18.7 / 18.7.1` 请留意机型差异） |
| **暂不支持范围** | `iOS 18.7.2+` · `iOS 26.1+` · `A19 / A19 Pro / M5` 设备（硬件 MTE 限制） |

---

## 核心能力概览

| 模块 | 核心能力 |
| :--- | :--- |
| **内存搜索与查看** | 支持精确、改善、范围、模糊、差值模糊、联合、临近、多编码字符串（`UTF-8 / UTF-16`）与 XOR 搜索；大结果集磁盘 `mmap` 映射；内置内存查看器与专用多行字符串编辑器 |
| **稳定定位体系** | 高速流式 `PointerMap` 与经典多级指针链扫描、跨重启验证、自动特征码与多条件规则锚点 |
| **硬件断点与 ARM64** | 支持最多 4 个 `DBGWVR` 数据断点与 6 个 `DBGBVR` 代码断点，实时查看修改 `X0–X28 / FP / LR / SP / PC / NZCV` 寄存器、回溯调用栈并进行双向 ARM64 反汇编与汇编 |
| **全引擎符号透视与脱壳** | 跨进程零注入识别 Unity Il2Cpp、Unreal Engine（`UE4 / UE5`）、网易自研、`.NET NativeAOT`、Cocos 与原生架构，支持流式导出解密 Mach-O、`dump.cs`、`ue_sdk.h` 及通用逆向包 |
| **独立插件与流程工作台** | 手机端将指针链、特征码、规则锚点、补丁与结构化 `Flow` 流程脚本合成为独立 `.dylib` 插件，支持一键导出至系统原生「文件」App |
| **AI / MCP / Cheat Engine / H5** | 内置 AI 助手、Streamable-HTTP 与 SSE 双协议 MCP 服务、桌面 Cheat Engine 远程连接服务及 H5GG 风格悬浮脚本容器 |

> [!WARNING]
> **MCP Server** 与 **Cheat Engine Server** 属于高权限调试接口，仅建议在 USB 端口转发或可信局域网内启用。请仅在您本人拥有、开发或已获明确测试授权的设备与目标程序上使用。
