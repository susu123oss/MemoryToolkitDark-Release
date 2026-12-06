<p align="center">
  <img src="assets/icon.png" width="108" alt="MT MemoryToolkit Dark Icon" />
</p>

<h1 align="center">MT MemoryToolkit Dark · MT 内存工具 Dark</h1>

<p align="center">
  <strong>面向高系统免越狱环境的 iOS ARM64e 动态内存分析、硬件断点调试与自动化工作台</strong>
</p>

<p align="center">
  支持全能签与个人证书直接安装，免越狱、免巨魔开启系统级全局悬浮调试。<br>
  从跨进程内存搜索、稳定定位、引擎符号解析、硬件断点与 ARM64 现场分析，<br>
  到补丁验证、独立插件固化，以及 AI / MCP / Cheat Engine / H5 扩展协作。
</p>

<p align="center">
  <a href="https://github.com/susu123oss/MemoryToolkitDark-Release/releases/latest"><img alt="Latest Release" src="https://img.shields.io/github/v/release/susu123oss/MemoryToolkitDark-Release?style=flat-square&label=Latest%20Release&color=0A84FF"></a>
  <img alt="iOS Range" src="https://img.shields.io/badge/iOS-17.0--18.7.1%20%7C%2026.0--26.0.1-111827?style=flat-square&logo=apple">
  <img alt="Architecture" src="https://img.shields.io/badge/Arch-arm64e-5E5CE6?style=flat-square">
  <img alt="Environment" src="https://img.shields.io/badge/Install-Sideload%20%7C%20No%20JB%20%C2%B7%20No%20TrollStore-2563EB?style=flat-square">
  <img alt="UI Language" src="https://img.shields.io/badge/UI-English%20%7C%20%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-34C759?style=flat-square">
  <img alt="与 Google Gemini 联合开发" src="https://img.shields.io/badge/Co--Built%20with-Google%20Gemini-4285F4?style=flat-square&logo=googlegemini&logoColor=white">
</p>

<p align="center">
  <a href="./README.md">English</a> · <strong>简体中文</strong>
</p>

<p align="center">
  <a href="#下载与安装">下载安装</a> ·
  <a href="#memorytoolkit-dark-是什么">产品定位</a> ·
  <a href="#核心能力详解">核心能力</a> ·
  <a href="#典型分析工作流">典型工作流</a> ·
  <a href="#ai--mcp--cheat-engine--h5">扩展协作</a> ·
  <a href="#高系统免越狱运行与系统悬浮交互">免越狱与悬浮交互</a> ·
  <a href="#兼容性与运行边界">兼容性</a> ·
  <a href="#循序渐进使用建议">使用建议</a> ·
  <a href="#mt-家族工具生态">家族生态</a>
</p>

> [!NOTE]
> **MT MemoryToolkit Dark** 是面向高系统免越狱环境的通用动态分析与运行时调试工作台，仅用于安全研究、逆向工程学习与已获授权的技术测试，不针对任何特定应用。

---

## 下载与安装

请从本仓库 [**GitHub Releases**](https://github.com/susu123oss/MemoryToolkitDark-Release/releases) 下载最新正式安装包（往期版本归档与中英双语更新日志均在 Releases 页面维护）：

<p align="center">
  <a href="https://github.com/susu123oss/MemoryToolkitDark-Release/releases/latest"><strong>⬇ 前往下载最新版本</strong></a>
</p>

| 环境类型 | 对应安装包 / 架构标识 | 支持系统范围 | 代表签名与安装工具 | 环境特点与选包说明 |
| :--- | :--- | :--- | :--- | :--- |
| **高系统免越狱签名直装**<br>（免越狱 · 免巨魔） | `MT-MemoryToolkit Dark-*.tipa`<br>`arm64e` 独立应用（兼容 `.ipa`） | `iOS 17.0 – 18.7.1`<br>`iOS 26.0 – 26.0.1`<br>（`iOS 16.x` 实验性兼容） | • **全能签** / **Feather** / **ESign**<br>• **Sideloadly** / **AltStore**<br>• 个人 Apple ID 或开发者证书 | 无需越狱、无需 TrollStore，直接通过常规第三方签名工具或个人证书安装；若签名工具仅识别 `.ipa` 后缀，将 `.tipa` 直接改名为 `.ipa` 即可导入签名。 |
| **巨魔 / 越狱环境**<br>（标准正式版） | 前往 [**MemoryToolkit-Release**](https://github.com/susu123oss/MemoryToolkit-Release/releases/latest)<br>`TIPA` + `Rootless / RootHide / Rootful DEB` | `iOS 14.0` 及以上 | • **TrollStore / TrollStore 2**<br>• **Dopamine / palera1n / RootHide / Taurine** | 若设备已安装巨魔或处于越狱环境，请直接前往标准版仓库安装对应格式软件包。 |

> [!IMPORTANT]
> - **快速选版对照**：未越狱且无法安装巨魔的高系统 `arm64e` 设备（`iOS 17.0–18.7.1` 或 `iOS 26.0–26.0.1`）选本仓库 **MT MemoryToolkit Dark** 签名直装；已装巨魔或已越狱设备（`iOS 14.0+`）选标准版 [**MT MemoryToolkit**](https://github.com/susu123oss/MemoryToolkit-Release)。
> - **明确不支持范围**：**`iOS 18.7.2+`**、**`iOS 26.1+`**，以及搭载硬件 MTE 限制的 **`A19 / A19 Pro / M5`** 设备**暂不支持**；`iOS 18.7 / 18.7.1` 不同机型可能存在兼容差异。本专版不提供 `.deb` 越狱包。

---

## MemoryToolkit Dark 是什么

以往在没有巨魔与越狱的高版本 iOS 设备上，跨进程动态分析往往难以开展。**MT MemoryToolkit Dark** 在普通证书签名环境下打通了完整的六阶段动态分析闭环：

| 阶段 | 核心目标 | Dark 专版提供的技术手段 |
| :--- | :--- | :--- |
| **1. 发现数据** | 定位候选地址 | 精确、改善、范围、模糊、差值模糊、联合、临近、多编码字符串与 XOR 搜索 |
| **2. 稳定定位与符号映射** | 抵抗地址漂移并还原结构 | `PointerMap`、多级指针链、自动特征码、规则锚点、六引擎通用符号树、`Il2Cpp` 解析器与 `Unreal` 自动 SDK |
| **3. 解释变化** | 查清哪条指令在读写 | 按需调度的 `DBGWVR` 数据硬件断点、`DBGBVR` 代码断点、寄存器对比、调用栈与 ARM64 反汇编 |
| **4. 修改验证** | 安全验证分析假设 | 数值写入、高频冻结、实时改寄存器、`NOP` 与保留原字节还原的 ARM64 Patch |
| **5. 固化成果** | 沉淀为可注入插件 | 将指针、特征码、规则锚点、补丁与 `Flow` 自动化流程合成为独立 `.dylib` 插件，直存沙盒并通过系统「文件」导出 |
| **6. 扩展协作** | 接入桌面与 AI 工具链 | 通过内置 AI Agent、MCP Server（`53` 个实时工具）、Cheat Engine Server 与 H5 Bridge 共享分析现场 |

单看某一项能力，它覆盖了常规内存读写；连看整条链路，它把一台仅靠证书签名的 iPhone 或 iPad 变成了完整的 **ARM64e 动态内存分析与逆向验证工作台**。

---

## 核心能力详解

### 1. 内存搜索与结果管理

| 维度 | 支持范围 |
| :--- | :--- |
| **数据类型** | `I8 / I16 / I32 / I64` · `U8 / U16 / U32 / U64` · `F32 / F64` · `UTF-8 / UTF-16LE / UTF-16BE` 字符串 · `Hex` 原始字节 |
| **搜索方式** | 精确搜索 · 改善搜索 · 范围搜索 · 模糊搜索（变大、变小、变化、未变化、等于）· Delta 差值模糊 · 同组与混合类型联合搜索 · 临近搜索 · 字符串搜索 · XOR 搜索 · 多步搜索撤销 |
| **结果操作** | 批量修改 · 递增写入 · 冻结 / 解冻 · 地址偏移计算 · 收藏 · 按类型过滤 · 批量删除 |
| **海量结果处理** | 千万级大结果集与模糊搜索逐地址基准自动采用磁盘 `mmap` 映射存储，控制高负载扫描下的内存峰值 |

### 2. 内存查看器、字符串编辑器与模块脱壳导出

- **灵活跳转**：支持绝对地址与 `模块 + 偏移` 跳转，完整记录跳转历史并支持一键回退。
- **多维浏览**：支持类型数值与 Hex 对照查看、原地刷新及 `Str` 字符串流式翻页。
- **独立字符串编辑器**：支持 `UTF-8 / UTF-16LE / UTF-16BE` 多编码上下文识别与边界安全回写。
- **模块内存导出（Module Dump）**：支持将目标进程已加载的 Mach-O 模块直接从运行内存导出，便于转交 IDA、Ghidra 或 Binary Ninja 做离线静态分析。

### 3. 通用引擎符号树、Il2Cpp 解析与 Unreal 自动 SDK

在悬浮窗内直接把裸内存地址还原为高层引擎类结构与方法语义：

| 模块 | 核心能力 |
| :--- | :--- |
| **六引擎通用符号树** | 统一层级浏览 **Unity（`Il2Cpp`）**、**Unreal Engine**、**Cocos**、**Flutter**、**Swift** 与 **Objective-C / Mach-O** 模块符号 |
| **Unity Il2Cpp 解析器** | 实时枚举程序集、命名空间、类定义、字段偏移、静态实例与方法地址，支持一键跳入内存查看器或反汇编视图做现场验证 |
| **Unreal 自动 SDK** | 运行时自动探测 `GNames`、`GObjects / GUObjectArray` 与 `GWorld`，解析类继承链与属性偏移，支持手机端直接导出 SDK 头文件 |

### 4. PointerMap 与多级指针

将重启即变的动态堆地址转换为稳定的静态模块多级引用链：

- **双路径扫描**：同时提供高速流式 **PointerMap** 快照反向搜索与经典 Legacy 指针扫描。
- **ARM64e 深度适配**：内置 PAC 指针签名剥离、正负偏移支持、环路过滤与分桶磁盘大结果集管理。
- **跨重启验证与自愈**：支持指针文件保存、批量验证与多文件交叉比对；链路发生轻微结构偏移时可自动尝试附近偏移探测与块救援。

### 5. 自动特征码与规则锚点

| 方案 | 核心能力与适用场景 |
| :--- | :--- |
| **自动特征码（Signature）** | 向上 / 向下 / 双向字节采样 · 双快照比对 · 无损位宽原始字节特征提取 · 质量评分 · 实时匹配验证 · 一键导出插件 |
| **规则锚点（Rule Anchor）** | 指定锚点数值与类型 · 限定最小 / 最大地址区间 · 组合多组相对偏移校验条件 · 命中后对多个偏移执行批量写入 |

### 6. 数据硬件断点（`DBGWVR`）

在免越狱签名环境下进一步定位「哪条指令读写了目标地址」：

- **监控模式与位宽**：支持 `Read`、`Write` 与 `Read / Write` 模式，覆盖 `1 / 2 / 4 / 8` 字节位宽（受 ARM64 硬件调试寄存器约束，最多同时管理 4 个数据断点槽位）。
- **命中现场记录**：实时捕获命中次数、旧值与新值对比、读写类型判定、来源 `PC` 过滤、命中指令反汇编、调用栈及完整寄存器快照。

### 7. 代码硬件断点（`DBGBVR`）与实时寄存器

- **执行控制**：支持最多 6 个 `DBGBVR` 代码硬件断点槽位，支持按返回地址 `LR` 过滤、非暂停命中记录，或暂停命中线程实时修改寄存器后再 `Resume` 放行。
- **现场状态对比**：完整查看 `X0–X28`（含 **当前命中 vs 上一次命中** 差异高亮）、`FP / X29`、`LR / X30`、`SP`、`PC`、`PSTATE / NZCV` 条件标志、栈顶预览、`模块 + 偏移`、IDA 基址换算地址与 `FP` 调用栈。

### 8. ARM64 反汇编、汇编与可逆补丁

- **反汇编分析**：支持单条、连续流式与基于 `LC_FUNCTION_STARTS` 的函数级反汇编，自动解析分支跳转目标并提供中英双语指令语义注释。
- **指令汇编与远跳展开**：支持 `ARM64 ⇄ 机器码` 双向转换、PC 相对寻址修补与远距离条件分支自动跳板展开。
- **可逆补丁管理**：支持一键 `NOP`、自定义 `Patch` 与 `Restore` 还原，完整保留原字节以做冲突检测与安全回滚。

### 9. 独立插件合成、Flow 自动化与系统「文件」直出

支持在手机端将 **Pointer（指针链）**、**Patch（指令补丁）**、**Signature（特征码）**、**Rule Anchor（规则锚点）** 与 **Flow（结构化自动化流程）** 直接编译合成为带磨砂悬浮球与多标签面板的独立 `.dylib` 插件（Flow 停止时自动按逆序回滚原始字节）。

- **高系统免越狱导出工作流**：生成的独立插件直接保存在应用沙盒内，无需依赖越狱文件管理器，一键唤起 iOS 原生**「文件（Files）」**选择器即可导出 `.dylib`，方便注入解密 IPA 后重签分发。

---

## 典型分析工作流

```mermaid
flowchart LR
    A["准备内核服务并附加进程"] --> B["内存搜索 / 引擎符号树"]
    B --> C1["PointerMap / 指针链"]
    B --> C2["特征码 / 规则锚点"]
    B --> D["Il2Cpp / UE / 内存查看器"]
    C1 --> E["跨重启验证"]
    C2 --> E
    D --> F["数据断点 / 代码断点"]
    E --> F
    F --> G["寄存器 / 调用栈 / ARM64 反汇编"]
    G --> H["写入 / 冻结 / NOP / Patch"]
    H --> I["合成插件并通过系统文件导出"]
    I --> J["AI Agent / MCP / CE / H5"]
```

在高系统免越狱真机上，一次完整的分析验证通常按以下步骤推进：

```text
启动内核服务并附加目标进程
  ↓  通过内存搜索或通用符号树 / Il2Cpp / UE 锁定目标结构
  ↓  建立稳定定位（Pointer 指针链 / Signature 特征码 / Rule Anchor 规则锚点）
  ↓  下数据硬件断点（DBGWVR）捕获真实读写指令
  ↓  配合代码硬件断点（DBGBVR）观察寄存器变化与调用栈
  ↓  在 ARM64 反汇编视图完成逻辑确认与 Patch 验证
  ↓  合成为独立 .dylib 插件并通过 iOS「文件」导出复用
```

搜到临时地址只是分析的起点，把动态现场验证清楚并沉淀为可复用的插件方案，才算真正跑通闭环。

---

## AI / MCP / Cheat Engine / H5

### AI Agent
内置 AI 通过统一工具层直接读取进程与模块状态、内存区域、搜索结果、引擎符号树、断点命中现场、寄存器、调用栈与 ARM64 反汇编，辅助推导并验证补丁思路。支持 OpenAI / Anthropic 兼容接口，可自定义 Base URL、模型与思考深度。

### MCP Server（`53` 个实时调试工具）
内置 **MCP Server**，支持 **Streamable HTTP / Session**（含连接断开后的会话自动恢复）与 **SSE** 传输，对外开放 **53** 个结构化运行时工具，覆盖内存搜索、指针链、硬件断点、ARM64 反汇编与 Patch、通用符号树、`Il2Cpp`、`Unreal` SDK、模块脱壳与插件合成，可直接供桌面端 AI 编程工具或同机 [**MT 智能体**](https://github.com/susu123oss/MT-Agent) 调用。

### Cheat Engine Server
内置 `ceserver` 服务端，支持桌面端 **Cheat Engine**（建议 CE 7.5+，推荐 CE 7.6）通过 USB / `iproxy` 或可信局域网连接手机远程扫描与浏览内存。

### H5 Bridge
内置悬浮 H5 容器，兼容常用 **H5GG 风格**脚本接口，便于加载自定义交互面板与轻量自动化脚本。

> [!WARNING]
> **MCP Server** 与 **Cheat Engine Server** 具备跨进程实时读写与断点控制权限，仅建议在 USB 端口转发或可信局域网内启用，切勿直接暴露至公网。

---

## 高系统免越狱运行与系统悬浮交互

专为未越狱高系统单机调试场景打磨，全程免除前后台反复切屏：

- **免越狱内核通道准备**：以标准证书签名应用形态启动，应用内完成内核读写服务就绪与进程附加，不依赖 TrollStore 或越狱守护进程。
- **全方向系统级悬浮窗**：支持竖屏（`Portrait`）与左右横屏（`LandscapeLeft / LandscapeRight`）自动跟随前台应用，独立记忆各方向坐标，锁屏安全释放并在解锁稳定后无闪烁恢复。
- **120Hz 水滴选区与后台免切屏剪贴板**：配备高帧率文本编辑水滴拖拽手柄、6 套主题色系（浅色 / 深色 / 跟随系统）、中英双语实时切换，以及悬浮窗内免切前后台的跨应用复制粘贴。
- **内置调试输入法**：自带拼音与双页符号键盘（含 `0x` / `_` / `/` / `=` / `:` 快捷栏、光标移动键与大写锁定）及 H5 输入桥接。

---

## 兼容性与运行边界

| 项目 | 当前支持范围与说明 |
| :--- | :--- |
| **支持系统** | `iOS 17.0 – 18.7.1` · `iOS 26.0 – 26.0.1`（`iOS 16.x` 实验性兼容；`18.7 / 18.7.1` 留意机型差异） |
| **不支持系统** | `iOS 18.7.2+` · `iOS 26.1+` |
| **不支持芯片** | `A19 / A19 Pro / M5` 设备（受硬件 MTE 限制不支持） |
| **处理器架构与包体** | `arm64e` 独立 `.tipa` / `.ipa` 安装包（不提供 `.deb` 越狱包） |
| **安装签名方式** | 全能签、Feather、ESign、Sideloadly、AltStore 等第三方签名工具或个人 / 开发者证书 |
| **硬件断点能力** | 按需内核调度，最多同时支持 4 个 `DBGWVR` 数据断点与 6 个 `DBGBVR` 代码断点 |
| **独立插件导出** | 沙盒内合成保存，通过 iOS 原生「文件」选择器导出 `.dylib` 供重签注入 |
| **MCP / CE / AI** | `53` 工具 MCP Server（`Streamable HTTP` + `SSE`）、`CE 7.5+`（推荐 `7.6`）、OpenAI / Anthropic 兼容接口 |

> [!TIP]
> 在 `iOS 18.7 / 18.7.1` 及 `iOS 16.x` 上，不同硬件批次的内核服务初始化表现可能存在差异。启动应用后请先观察首页顶部状态卡片，确认显示**「内核服务已就绪」**后再附加目标进程或设置硬件断点。

---

## 循序渐进使用建议

1. 使用全能签或个人证书安装 `MT-MemoryToolkit Dark-*.tipa`（或改后缀为 `.ipa`），打开应用等待首页状态变为**「内核服务已就绪」**。
2. 开启**系统悬浮窗**，切入已获测试授权的目标应用并完成进程附加。
3. 先用 **内存搜索 + 内存查看器** 观察基础数值，或直接打开 **通用符号树 / Il2Cpp / Unreal SDK** 查阅引擎类与字段偏移。
4. 遇到重启后地址变化时，使用 **PointerMap / 自动特征码 / 规则锚点** 建立跨重启稳定定位。
5. 需要追查数值改写来源时，结合 **数据硬件断点（`DBGWVR`）**、**代码断点（`DBGBVR`）** 与 **ARM64 反汇编** 理清控制流。
6. 修改逻辑验证无误后，进入 **插件制作器** 合成独立 `.dylib` 并通过系统**「文件」**导出，或连接 **MT 智能体 / MCP / Cheat Engine** 协同分析。

---

## MT 家族工具生态

**MT MemoryToolkit Dark** 属于 **MT 家族**核心成员。四款工具采用统一的工程交互标准，按系统环境与任务分工彼此互补：

| 产品 | 核心定位 | 适用安装环境 | 官方下载仓库 |
| :--- | :--- | :--- | :--- |
| [**MT 内存工具**](https://github.com/susu123oss/MemoryToolkit-Release) | iOS ARM64 动态内存分析、硬件断点调试与自动化工作台 | `TrollStore` · `Rootless` · `RootHide` · `Rootful`（`iOS 14.0+`） | [前往下载](https://github.com/susu123oss/MemoryToolkit-Release/releases/latest) |
| **MT 内存工具 Dark**（当前仓库） | 高系统免越狱 `arm64e` 动态内存分析与硬件断点工作台 | **全能签 / 个人证书 `.tipa / .ipa` · 免越狱 · 免巨魔**（`iOS 17.0–18.7.1` · `26.0–26.0.1`） | [**前往下载**](https://github.com/susu123oss/MemoryToolkitDark-Release/releases/latest) |
| [**MT 智能体**](https://github.com/susu123oss/MT-Agent) | 原生 iOS / iPadOS AI 工程工作站（Codex、Runtime 工具链、Git、静态逆向与 MT MCP 联动） | `TrollStore` · `Rootless` · `RootHide` · `Rootful`（`iOS 15.0+`） | [前往下载](https://github.com/susu123oss/MT-Agent/releases/latest) |
| [**MT 连点器**](https://github.com/susu123oss/MT-Auto-clicker) | 独立悬浮视觉识别（`PP-OCRv6` / 找图 / 找色 / 节点）与触控自动化运行时 | `TrollStore` · `Rootless` · `RootHide` · `Rootful`（`iOS 14.0+`） | [前往下载](https://github.com/susu123oss/MT-Auto-clicker/releases/latest) |

---

## 使用边界

- 仅在您本人拥有、开发或已获得明确测试许可的设备与目标程序上使用。
- 不得用于非法侵入、数据窃取、破坏在线服务公平性或其他违反法律法规的行为。
- 跨进程内存写入、内核服务调用、硬件断点、寄存器修改与 ARM64 补丁均可能造成目标进程异常退出或状态损坏，操作前请做好回滚准备。
- AI 推导结论、MCP 自动化指令与插件流程均应结合真实寄存器、内存与汇编现场人工复核。

---

## 写在最后

把免切屏的全局悬浮窗、跨重启不掉链的稳定定位、六引擎符号还原和硬件断点完整搬进高系统免越狱环境，靠的是在真机上一遍遍拆解系统边界、把每处交互细节磨顺。

找准真机痛点与工程方向，与 **Google Gemini** 大模型并肩攻克底层架构与交互细节，再结合社区使用者的真实反馈持续打磨，才有了今天的 **MT MemoryToolkit Dark**。感谢你的信任与支持，愿它在高版本系统上依然能做你趁手可靠的分析搭档。

---

<p align="center">
  <strong>MT MemoryToolkit Dark</strong><br>
  免越狱，免巨魔；在高版本 iOS 上跑通完整的 ARM64e 动态分析闭环。<br>
  <sub>与 <strong>Google Gemini</strong> 大模型共同架构与开发 · Co-engineered with Google Gemini</sub>
</p>
