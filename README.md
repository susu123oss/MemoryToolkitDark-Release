<p align="center">
  <img src="assets/icon.png" width="108" alt="MT MemoryToolkit Dark Icon" />
</p>

<h1 align="center">MT MemoryToolkit Dark</h1>

<p align="center">
  <strong>High-iOS Sideload Dynamic Memory Analysis, Hardware Breakpoint Debugging &amp; Automation Workbench</strong>
</p>

<p align="center">
  Install directly via third-party or personal signing without jailbreak or TrollStore—<br>
  bringing system-wide floating HUD, cross-process memory R/W, hardware watchpoints &amp; breakpoints,<br>
  multi-engine symbol inspection, standalone plugin synthesis, and AI / MCP / Cheat Engine / H5 collaboration to high-iOS devices.
</p>

<p align="center">
  <a href="https://github.com/susu123oss/MemoryToolkitDark-Release/releases/latest"><img alt="Latest Release" src="https://img.shields.io/github/v/release/susu123oss/MemoryToolkitDark-Release?style=flat-square&label=Latest%20Release&color=0A84FF"></a>
  <img alt="iOS 17.0-18.7.1 | 26.0-26.0.1" src="https://img.shields.io/badge/iOS-17.0--18.7.1%20%7C%2026.0--26.0.1-111827?style=flat-square&logo=apple">
  <img alt="Architecture" src="https://img.shields.io/badge/Arch-arm64e-5E5CE6?style=flat-square">
  <img alt="Install" src="https://img.shields.io/badge/Install-Sideload%20(.tipa%20%2F%20.ipa)%20%C2%B7%20No%20JB-2563EB?style=flat-square">
  <img alt="UI Language" src="https://img.shields.io/badge/UI-English%20%7C%20%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-34C759?style=flat-square">
</p>

<p align="center">
  <strong>English</strong> · <a href="./README_CN.md">简体中文</a>
</p>

> [!NOTE]
> **MT MemoryToolkit Dark** is a general-purpose runtime debugging and dynamic analysis workbench designed strictly for security research, reverse engineering education, and authorized technical testing. It does not target any specific application.

---

## Download &amp; Installation

Download the latest standalone `arm64e` package from [**GitHub Releases**](https://github.com/susu123oss/MemoryToolkitDark-Release/releases):

<p align="center">
  <a href="https://github.com/susu123oss/MemoryToolkitDark-Release/releases/latest"><strong>⬇ Download Latest Release</strong></a>
</p>

| Item | Details |
| :--- | :--- |
| **Package Format** | `MT-MemoryToolkit Dark-*.tipa` (`arm64e` standalone app; rename `.tipa` to `.ipa` if required by your signing utility) |
| **Installation Method** | Third-party signing utilities or personal / developer certificates (**No Jailbreak · No TrollStore required**) |
| **Supported iOS Range** | `iOS 17.0 – 18.7.1` · `iOS 26.0 – 26.0.1` (`iOS 16.x` experimental; `18.7 / 18.7.1` compatibility may vary by device) |
| **Unsupported Environments** | `iOS 18.7.2+` · `iOS 26.1+` · `A19 / A19 Pro / M5` devices with hardware MTE |

---

## Core Capabilities

| Module | Capabilities |
| :--- | :--- |
| **Memory Search &amp; Viewer** | Exact, Refine, Range, Fuzzy, Delta, Group/Union, Nearby, Multi-Encoding String (`UTF-8 / UTF-16`), and XOR scans; disk-backed `mmap` large result sets; Memory Viewer and dedicated multi-line String Editor |
| **Stable Localization** | High-speed streaming `PointerMap` + Legacy multi-level pointer chains, cross-restart verification, Auto Signatures, and Rule Anchors |
| **Hardware Breakpoints &amp; ARM64** | Up to 4 `DBGWVR` data watchpoints and 6 `DBGBVR` code breakpoints with live `X0–X28 / FP / LR / SP / PC / NZCV` registers, call stacks, and bidirectional ARM64 Disassembler / Assembler |
| **Multi-Engine Symbol Tree &amp; Dumper** | Out-of-process zero-injection symbol inspection across Unity Il2Cpp, Unreal Engine (`UE4 / UE5`), NetEase, `.NET NativeAOT`, Cocos, and Native binaries; decrypted Mach-O, `dump.cs`, `ue_sdk.h`, and universal reverse pack export |
| **Plugin Composer &amp; Flow Scripts** | On-device `.dylib` plugin synthesis combining Pointer, Signature, Rule Anchor, Patch, and structured Flow automation scripts with direct export to the native iOS `Files` app |
| **AI / MCP / Cheat Engine / H5** | Built-in AI Agent, Streamable-HTTP &amp; SSE MCP Server, desktop Cheat Engine (`ceserver`) protocol bridge, and H5GG-compatible WebView runtime |

> [!WARNING]
> **MCP Server** and **Cheat Engine Server** expose high-privilege debugging interfaces. Enable them only over USB port forwarding or trusted private networks. Use **only** on devices, binaries, and data you own or hold explicit permission to test.
