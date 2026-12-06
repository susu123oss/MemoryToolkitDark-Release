<p align="center">
  <img src="assets/icon.png" width="108" alt="MT MemoryToolkit Dark Icon" />
</p>

<h1 align="center">MT MemoryToolkit Dark</h1>

<p align="center">
  <strong>High-iOS Sideload ARM64e Dynamic Memory Analysis, Hardware Breakpoint &amp; Automation Workbench</strong>
</p>

<p align="center">
  Install directly via third-party or personal signing—no jailbreak and no TrollStore required.<br>
  From system-wide floating HUD, cross-process memory search, symbol inspection, and hardware breakpoints<br>
  to live ARM64 patching, standalone plugin synthesis, and AI / MCP / Cheat Engine / H5 collaboration.
</p>

<p align="center">
  <a href="https://github.com/susu123oss/MemoryToolkitDark-Release/releases/latest"><img alt="Latest Release" src="https://img.shields.io/github/v/release/susu123oss/MemoryToolkitDark-Release?style=flat-square&label=Latest%20Release&color=0A84FF"></a>
  <img alt="iOS Range" src="https://img.shields.io/badge/iOS-17.0--18.7.1%20%7C%2026.0--26.0.1-111827?style=flat-square&logo=apple">
  <img alt="Architecture" src="https://img.shields.io/badge/Arch-arm64e-5E5CE6?style=flat-square">
  <img alt="Environment" src="https://img.shields.io/badge/Install-Sideload%20%7C%20No%20JB%20%C2%B7%20No%20TrollStore-2563EB?style=flat-square">
  <img alt="UI Language" src="https://img.shields.io/badge/UI-English%20%7C%20%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-34C759?style=flat-square">
  <img alt="Co-Built with Google Gemini" src="https://img.shields.io/badge/Co--Built%20with-Google%20Gemini-4285F4?style=flat-square&logo=googlegemini&logoColor=white">
</p>

<p align="center">
  <strong>English</strong> · <a href="./README_CN.md">简体中文</a>
</p>

<p align="center">
  <a href="#download--installation">Download</a> ·
  <a href="#what-is-memorytoolkit-dark">Overview</a> ·
  <a href="#core-capabilities">Capabilities</a> ·
  <a href="#typical-analysis-workflow">Workflow</a> ·
  <a href="#ai--mcp--cheat-engine--h5">Collaboration</a> ·
  <a href="#high-ios-sideload--floating-hud">Sideload &amp; HUD</a> ·
  <a href="#compatibility--runtime-boundaries">Compatibility</a> ·
  <a href="#getting-started-path">Getting Started</a> ·
  <a href="#mt-family-ecosystem">MT Family</a>
</p>

> [!NOTE]
> **MT MemoryToolkit Dark** is the dedicated High-iOS Sideload edition of the MT dynamic analysis workbench, designed strictly for security research, reverse engineering education, and authorized technical testing on unjailbroken devices. It does not target any specific application.

---

## Download &amp; Installation

Download the latest signed-installable package from [**GitHub Releases**](https://github.com/susu123oss/MemoryToolkitDark-Release/releases) (where full version history and bilingual release notes are maintained):

<p align="center">
  <a href="https://github.com/susu123oss/MemoryToolkitDark-Release/releases/latest"><strong>⬇ Download Latest Release</strong></a>
</p>

| Environment Type | Package &amp; Scheme | Supported iOS Range | Signing &amp; Installation Tools | Characteristics &amp; Selection Notes |
| :--- | :--- | :--- | :--- | :--- |
| **High-iOS Sideload**<br>*(No Jailbreak · No TrollStore)* | `MT-MemoryToolkit Dark-*.tipa`<br>`arm64e` Standalone App *(IPA-compatible)* | `iOS 17.0 – 18.7.1`<br>`iOS 26.0 – 26.0.1`<br>*(iOS 16.x experimental)* | • Third-party signers (**Feather**, **ESign**, **Sideloadly**, **AltStore**, etc.)<br>• Personal Apple ID or Developer certificates | Installs as a standard sideloaded app without jailbreak, TrollStore, or `.deb` package managers. Rename `.tipa` to `.ipa` if your signing utility filters by file extension. |
| **TrollStore / Jailbreak**<br>*(Standard Edition)* | See [**MemoryToolkit-Release**](https://github.com/susu123oss/MemoryToolkit-Release/releases/latest)<br>`TIPA` + `Rootless / RootHide / Rootful DEB` | `iOS 14.0+` | • **TrollStore / TrollStore 2**<br>• **Dopamine / palera1n / RootHide / Taurine** | If your device already runs TrollStore or a jailbreak environment, choose the standard [**MT MemoryToolkit**](https://github.com/susu123oss/MemoryToolkit-Release) edition instead. |

> [!IMPORTANT]
> - **Quick Selection Rule**: Unjailbroken high-iOS `arm64e` devices (`iOS 17.0–18.7.1` or `iOS 26.0–26.0.1`) without TrollStore → install **MT MemoryToolkit Dark** via your signing tool. Devices with TrollStore or Jailbreak (`iOS 14.0+`) → install standard [**MT MemoryToolkit**](https://github.com/susu123oss/MemoryToolkit-Release).
> - **Unsupported Systems &amp; Chips**: **`iOS 18.7.2+`**, **`iOS 26.1+`**, and **`A19 / A19 Pro / M5`** devices (due to hardware MTE enforcement) are **not supported**. Dark does not publish `.deb` jailbreak packages.

---

## What Is MemoryToolkit Dark

High-iOS devices without TrollStore or a jailbreak have traditionally been cut off from cross-process runtime inspection. **MT MemoryToolkit Dark** brings the complete 6-stage dynamic analysis closed loop to sideloaded `arm64e` environments:

| Stage | Objective | How MemoryToolkit Dark Solves It |
| :--- | :--- | :--- |
| **1. Discover Data** | Locate candidate addresses | Exact, Refine, Range, Fuzzy, Delta Fuzzy, Group/Union, Nearby, Multi-Encoding String, and XOR scans |
| **2. Anchor &amp; Map Symbols** | Survive restarts &amp; understand types | Streaming `PointerMap`, multi-level pointer chains, Auto Signatures, Rule Anchors, 6-Engine Symbol Tree, `Il2Cpp` Inspector, and `Unreal` Auto-SDK |
| **3. Explain Behavior** | Catch accessing instructions | On-demand `DBGWVR` data watchpoints, `DBGBVR` code breakpoints, live register diffs, call stacks, and ARM64 disassembly |
| **4. Validate Changes** | Test hypotheses safely | Direct writes, high-frequency freezing, live register edits, `NOP`, and reversible ARM64 patches |
| **5. Solidify Results** | Package reusable workflows | Synthesize pointers, signatures, rule anchors, patches, and `Flow` scripts into standalone `.dylib` plugins exported via iOS **Files** |
| **6. Collaborate** | Connect desktop &amp; AI tools | Expose live runtime capabilities through built-in AI Agent, MCP Server (`53` tools), Cheat Engine Server, and H5 Bridge |

Viewed across the full workflow, **MemoryToolkit Dark** turns a standard sideloaded iPhone or iPad into a self-contained **ARM64e Dynamic Memory Analysis &amp; Reverse Engineering Workbench**.

---

## Core Capabilities

### 1. Memory Search &amp; Large-Scale Result Management

| Dimension | Supported Scope |
| :--- | :--- |
| **Data Types** | `I8 / I16 / I32 / I64` · `U8 / U16 / U32 / U64` · `F32 / F64` · `UTF-8 / UTF-16LE / UTF-16BE` Strings · Raw `Hex` Bytes |
| **Scan Modes** | Exact · Refine · Range · Fuzzy (`Increased`, `Decreased`, `Changed`, `Unchanged`, `Equal`) · Delta Fuzzy · Group &amp; Mixed-Type Union · Nearby · String · XOR · Multi-Step Undo |
| **Result Actions** | Batch Edit · Incremental Write · Freeze / Unfreeze · Address Offset Calculation · Favorites · Per-Type Filtering · Batch Delete |
| **Large Result Sets** | Disk-backed `mmap` result store and fuzzy baseline paging keep memory overhead bounded under multi-million hit scans |

### 2. Memory Viewer, Multi-Encoding String Editor &amp; Module Dumper

- **Flexible Navigation**: Jump by absolute address or `Module + Offset`, preserving full jump history for instant back-navigation.
- **Live Context Inspection**: Synchronized typed value / Hex view, in-place refresh, and streaming `Str` page browsing.
- **Standalone String Editor**: Dedicated `UTF-8 / UTF-16LE / UTF-16BE` string inspector and safe boundary write-back editor.
- **On-Device Module Dumper**: Dump loaded Mach-O modules directly from live process memory for offline static inspection in IDA, Ghidra, or Binary Ninja.

### 3. Universal Symbol Tree, Il2Cpp Inspector &amp; Unreal Auto-SDK

Bridge raw hex addresses with high-level engine semantics directly inside the floating HUD:

| Engine / Module | Capabilities |
| :--- | :--- |
| **Universal Symbol Tree** | Unified hierarchical symbol browser supporting **Unity (`Il2Cpp`)**, **Unreal Engine**, **Cocos**, **Flutter**, **Swift**, and **Objective-C / Mach-O** images |
| **Unity Il2Cpp Inspector** | Live runtime assembly, namespace, class, field offset, static instance, and method browser with direct jump to Memory Viewer / Disassembler and method verification |
| **Unreal Engine Auto-SDK** | Automatic runtime discovery of `GNames`, `GObjects / GUObjectArray`, `GWorld`, class inheritance, `UProperty / FProperty` layouts, and on-device SDK header export |

### 4. PointerMap &amp; Multi-Level Pointer Chains

Convert volatile heap addresses into stable module-relative chains that survive app restarts:

- **Dual Scan Engines**: High-speed streaming **PointerMap** snapshot + reverse BFS alongside classic Legacy pointer scanning.
- **ARM64e Precision**: Automatic PAC pointer stripping, positive/negative offsets, cycle filtering, and disk-bucketed large chain sets.
- **Cross-Restart Self-Healing**: Batch verify saved pointer files across restarts; when minor struct drift occurs, nearby offset probing and block rescue help recover valid chains.

### 5. Auto Signatures &amp; Rule Anchors

| Approach | Capabilities &amp; Best Fit |
| :--- | :--- |
| **Auto Signature** | Upward, downward, or bidirectional byte sampling · Dual-snapshot diffing · Lossless width-aware feature extraction · Quality scoring · Live match testing · Plugin export |
| **Rule Anchor** | Anchor search value &amp; type · Min/Max address bounds · Multi-offset validation rules · Coordinated multi-offset writes |

### 6. Data Hardware Watchpoints (`DBGWVR`)

Trace *which instruction* reads or writes a target address without full jailbreak hooks:

- **Watch Modes &amp; Widths**: `Read`, `Write`, and `Read / Write` across `1 / 2 / 4 / 8`-byte widths (up to 4 concurrent ARM64 hardware watchpoint slots).
- **Hit Telemetry**: Hit count, old vs. new value diff, access type resolution, caller `PC` filtering, hit-site disassembly, unwound call stack, and full register snapshot.

### 7. Code Hardware Breakpoints (`DBGBVR`) &amp; Live Registers

- **Execution Control**: Up to 6 concurrent `DBGBVR` hardware code breakpoint slots with `LR` caller filtering, non-pausing hit tracing, or live thread pause + register modification before `Resume`.
- **Thread Context**: Inspect `X0–X28` (**Current vs. Previous** hit diff), `FP (X29)`, `LR (X30)`, `SP`, `PC`, `PSTATE / NZCV` flags, stack preview, `Module + Offset`, IDA-rebased address, and `FP` Call Stack.

### 8. ARM64 Disassembler, Assembler &amp; Live Patching

- **Disassembly**: Single-instruction, continuous stream, and `LC_FUNCTION_STARTS` function-level disassembly with branch target resolution and bilingual (`EN / 中文`) instruction semantics.
- **Assembly &amp; Trampolines**: Bidirectional `ARM64 ⇄ Machine Code` conversion, PC-relative fixups, and automatic far conditional branch trampoline expansion.
- **Reversible Patching**: One-tap `NOP`, custom `Patch`, and `Restore` with original-byte preservation and conflict checks.

### 9. Standalone Plugin Composer, Flow Automation &amp; Native Files Export

Synthesize standalone `.dylib` plugins directly on device—combining **Pointer**, **Patch**, **Signature**, **Rule Anchor**, and structured **Flow** automation graphs (*Search → Filter → Condition → Loop/Offset Write* with automatic reverse-order rollback).

- **Sideload-Friendly Export**: Built plugins are stored cleanly inside the app sandbox and exported via the native iOS **Files** document picker—ready to inject into decrypted IPAs for sideload repackaging without needing Filza or root filesystem managers.

---

## Typical Analysis Workflow

```mermaid
flowchart LR
    A["Prepare Kernel & Attach"] --> B["Memory Search / Symbol Tree"]
    B --> C1["PointerMap / Chains"]
    B --> C2["Signature / Rule Anchor"]
    B --> D["Il2Cpp / UE / Memory Viewer"]
    C1 --> E["Cross-Restart Verify"]
    C2 --> E
    D --> F["Data / Code Breakpoints"]
    E --> F
    F --> G["Registers / Stack / ARM64"]
    G --> H["Write / Freeze / NOP / Patch"]
    H --> I["Plugin / Flow -> Export via Files"]
    I --> J["AI Agent / MCP / CE / H5"]
```

A complete investigation on an unjailbroken high-iOS device typically follows this path:

```text
Initialize Kernel Service & Attach Target Process
  ↓  Memory Search or Universal Symbol Tree / Il2Cpp / UE Inspection
  ↓  Stable Localization (Pointer Chain / Auto Signature / Rule Anchor)
  ↓  Data Hardware Watchpoint (DBGWVR) to catch the accessing instruction
  ↓  Code Hardware Breakpoint (DBGBVR) + Registers + Call Stack
  ↓  ARM64 Disassembly & Live Patch / Register Validation
  ↓  Compile Standalone .dylib Plugin & Export via iOS Files
```

Finding a transient address is only the opening step—turning it into a verified explanation and reusable artifact completes the engineering loop.

---

## AI / MCP / Cheat Engine / H5

### Built-in AI Agent
Reads live runtime state—including attached process modules, memory regions, search results, symbol trees, non-pausing breakpoint hits, registers, call stacks, and ARM64 disassembly—to formulate verifiable analysis and patch plans. Supports OpenAI- and Anthropic-compatible endpoints with configurable model and Thinking depth.

### MCP Server (`53` Live Runtime Tools)
Built-in **Model Context Protocol** server supporting **Streamable HTTP / Session** (`/mcp`, with automatic stale-session recovery) alongside **SSE** (`/sse`). Exposes **53** structured runtime tools—spanning memory search, pointer chains, watchpoints/breakpoints, ARM64 disassembly/patching, universal symbol trees, `Il2Cpp`, `Unreal` SDK, module dumping, and plugin synthesis—to desktop AI clients or on-device [**MT Agent**](https://github.com/susu123oss/MT-Agent).

### Cheat Engine Server
Built-in `ceserver` service allowing desktop **Cheat Engine** (`CE 7.5+` supported, `CE 7.6` recommended) to connect over USB/`iproxy` or trusted Wi-Fi for remote scanning and memory inspection.

### H5 Bridge
Floating WebView container compatible with common **H5GG-style** JavaScript APIs for lightweight custom UI panels, scanning, module lookup, and memory writes.

> [!WARNING]
> **MCP Server** and **Cheat Engine Server** grant live cross-process debugging control. Enable them only over USB port forwarding or trusted private networks—never expose them to untrusted public networks.

---

## High-iOS Sideload &amp; Floating HUD

Purpose-built for single-device analysis under unjailbroken sideload constraints:

- **Zero-Jailbreak Kernel Readiness**: Launches from a standard sideloaded app container, prepares the kernel R/W channel in app, and attaches to user processes without requiring TrollStore or jailbreak daemons.
- **System-Wide Floating HUD**: Follows the active foreground app across `Portrait`, `LandscapeLeft`, and `LandscapeRight`, remembering per-orientation coordinates and safely tearing down/rebuilding across screen lock.
- **120Hz Precision Editing &amp; Zero-Switch Clipboard**: Smooth high-frame-rate teardrop selection carets, 6 accent themes (`Light / Dark / System`), instant `English / 简体中文` switching, and background cross-app copy/paste without leaving the floating window.
- **Built-in Debug Keyboard**: Integrated Pinyin &amp; dual-page symbol keyboard with hex/debug quick keys (`0x`, `_`, `/`, `=`, `:`), cursor arrows, and H5 input bridging.

---

## Compatibility &amp; Runtime Boundaries

| Item | Current Scope &amp; Behavior |
| :--- | :--- |
| **Supported iOS** | `iOS 17.0 – 18.7.1` · `iOS 26.0 – 26.0.1` (`iOS 16.x` experimental; `18.7 / 18.7.1` may vary by device) |
| **Unsupported iOS** | `iOS 18.7.2+` · `iOS 26.1+` |
| **Unsupported Chips** | `A19 / A19 Pro / M5` devices (unsupported due to hardware MTE enforcement) |
| **Architecture &amp; Format** | `arm64e` standalone `.tipa` / `.ipa` (no `.deb` packages) |
| **Installation** | Third-party signing utilities or personal / developer Apple certificates |
| **Hardware Breakpoints** | Up to 4 `DBGWVR` watchpoints &amp; 6 `DBGBVR` code breakpoints via on-demand kernel invocation |
| **Plugin Export** | Saved in app sandbox &amp; exported via native iOS **Files** picker for IPA injection |
| **MCP / CE / AI** | `53`-tool MCP Server (`Streamable HTTP` + `SSE`), `CE 7.5+` (`7.6` recommended), OpenAI / Anthropic APIs |

> [!TIP]
> On `iOS 18.7 / 18.7.1` and `iOS 16.x`, kernel service initialization behavior can vary across hardware revisions. Wait for the home dashboard status badge to confirm **Kernel Service Ready** before attaching to a target process or arming hardware watchpoints.

---

## Getting Started Path

1. Install `MT-MemoryToolkit Dark-*.tipa` (or renamed `.ipa`) with your preferred signing tool, launch the app, and wait for **Kernel Service Ready**.
2. Enable the **Floating HUD**, open your authorized test app, and attach to the target process.
3. Start with **Memory Search + Memory Viewer**, or browse structured classes via **Symbol Tree / Il2Cpp / Unreal SDK**.
4. Use **PointerMap / Auto Signatures / Rule Anchors** to make volatile addresses survive app restarts.
5. Arm **Data Watchpoints (`DBGWVR`)** and **Code Breakpoints (`DBGBVR`)** to inspect live registers, stacks, and **ARM64 Disassembly**.
6. Validate patches live, then package reusable logic with **Plugin Composer** and export the `.dylib` via iOS **Files**—or connect **MT Agent / MCP / Cheat Engine** for collaborative workflows.

---

## MT Family Ecosystem

**MT MemoryToolkit Dark** is part of the **MT Family**—four specialized iOS engineering tools sharing unified design craft and cross-tool workflows:

| Product | Positioning | Target Environment | Public Releases |
| :--- | :--- | :--- | :--- |
| [**MT MemoryToolkit**](https://github.com/susu123oss/MemoryToolkit-Release) | iOS ARM64 Dynamic Memory Analysis, Hardware Breakpoint &amp; Automation Workbench | `TrollStore` · `Rootless` · `RootHide` · `Rootful` (`iOS 14.0+`) | [Releases](https://github.com/susu123oss/MemoryToolkit-Release/releases/latest) |
| **MT MemoryToolkit Dark** *(Current)* | High-iOS Sideload `arm64e` Dynamic Memory Analysis &amp; Hardware Breakpoint Workbench | **Sideload `.tipa / .ipa` · No JB · No TrollStore** (`iOS 17.0–18.7.1` · `26.0–26.0.1`) | [**Releases**](https://github.com/susu123oss/MemoryToolkitDark-Release/releases/latest) |
| [**MT Agent**](https://github.com/susu123oss/MT-Agent) | Native iOS/iPadOS AI Engineering Workstation (Codex, Runtimes, Git, ReverseTools &amp; Live MT MCP) | `TrollStore` · `Rootless` · `RootHide` · `Rootful` (`iOS 15.0+`) | [Releases](https://github.com/susu123oss/MT-Agent/releases/latest) |
| [**MT AutoClicker**](https://github.com/susu123oss/MT-Auto-clicker) | Persistent Visual Recognition (`PP-OCRv6` / Image / Color / Node) &amp; Touch Automation Runtime | `TrollStore` · `Rootless` · `RootHide` · `Rootful` (`iOS 14.0+`) | [Releases](https://github.com/susu123oss/MT-Auto-clicker/releases/latest) |

---

## Responsible Use &amp; Safety

- Use **only** on devices, binaries, and environments you own, develop, or hold explicit authorization to test.
- Do not use for unauthorized access, data exfiltration, undermining online service fairness, or any unlawful purpose.
- Cross-process memory writes, kernel invocations, hardware breakpoints, register edits, and ARM64 patches can crash target processes or corrupt state—always maintain a rollback plan.
- Always verify AI suggestions, MCP operations, and automated flows against live memory, register, and disassembly facts.

---

## A Final Word

Bringing full-featured floating HUD interaction, restart-proof pointer chains, symbol inspection, and hardware breakpoints onto unjailbroken high-iOS devices meant rethinking every boundary with patience and real-device discipline.

Guided by uncompromising attention to mobile interaction craft, co-engineered alongside **Google Gemini** to tackle deep systems engineering challenges cleanly, and shaped by honest feedback from practitioners, **MT MemoryToolkit Dark** is built for engineers who want clarity on every device in their hands. Thank you for your trust—may it serve you reliably in every technical investigation.

---

<p align="center">
  <strong>MT MemoryToolkit Dark</strong><br>
  No jailbreak, no TrollStore—full-loop ARM64e dynamic analysis on modern iOS.<br>
  <sub>Co-engineered &amp; built together with <strong>Google Gemini</strong></sub>
</p>
