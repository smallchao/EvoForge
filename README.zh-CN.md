<div align="center">

# EvoForge

<h3>Agent 原生世界引擎 & 自进化本地桌面工作台</h3>
<p>
  <strong>描述一个世界。Agent 自主建造、实机试玩、视觉验收并修复缺陷，最终交付可继续编辑的原生、WebGPU、Godot 与 Unreal Engine 5 工程。</strong>
</p>

<p>
  <a href="https://github.com/smallchao/EvoForge/releases"><img src="https://img.shields.io/badge/Version-1.8.0-111111?style=for-the-badge" alt="Version 1.8.0"></a>
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS-2f6fed?style=for-the-badge" alt="Windows and macOS">
  <img src="https://img.shields.io/badge/Stack-Rust%20%2B%20Tauri-f36d21?style=for-the-badge" alt="Built with Rust and Tauri">
  <img src="https://img.shields.io/badge/Architecture-100%25%20Local--First-30a46c?style=for-the-badge" alt="100% Local-First">
  <img src="https://img.shields.io/badge/Ship%20To-Native%20%C2%B7%20WebGPU%20%C2%B7%20Godot%20%C2%B7%20UE5-7c3aed?style=for-the-badge" alt="Ship to Native, WebGPU, Godot, UE5">
</p>

<p>
  <a href="README.md">English</a> ·
  <strong>简体中文</strong> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.fr.md">Français</a>
</p>

<p>
  <a href="#why-evoforge">核心差异</a> ·
  <a href="#world-engine">世界引擎</a> ·
  <a href="#ship-everywhere">跨引擎交付</a> ·
  <a href="#benchmarks">实测性能</a> ·
  <a href="#agent-kernel">自进化内核</a> ·
  <a href="#security">安全与隐私</a> ·
  <a href="#download">下载体验</a> ·
  <a href="https://evoforge.cc">官方网站</a>
</p>

</div>

---

> **许可说明：** 本仓库用于发布 EvoForge 安装包、文档、更新日志与问题追踪。EvoForge **不是**开源项目，本仓库中的任何内容均不授予开源许可。

<a id="why-evoforge"></a>
## ⚡ 为什么是 EvoForge

大多数 AI 游戏开发工具只是通过薄插件把大模型外挂到传统编辑器上。**EvoForge 从底层全部采用 Rust 自研，将 3D/2D 世界引擎与本地优先的自进化 Agent 内核垂直整合为同一套系统**：

```mermaid
flowchart LR
    A([创作意图]) --> B[八层美术与世界生产管线<br/><small>画风 · 构图 · 玩法 · 补全</small>]
    B --> C[原生引擎实机试玩<br/><small>确定性回放 · 时间线分叉</small>]
    C --> D[自动视觉验收与修复<br/><small>物体 ID · 可见度 · 局部返修</small>]
    D -. 未通过验收 / 最差机位 .-> B
    D --> E[跨引擎可编辑交付<br/><small>原生 · WebGPU · Godot 4 · Unreal 5</small>]
    E --> F([蒸馏技能与记忆<br/><small>受治理的持续演化</small>])
    F -. 下次任务直接复用 .-> B
```

- **Agent 原生仿真，而非盲盒生成**：Agent 通过与玩家完全一致的协议操控引擎——分叉时间线、倒带复盘、读取逐像素物体 ID 与可见度占比、自动修复遮挡与曝光缺陷，并在交付前跑通真实通关验证。
- **可继续编辑的商业引擎交接**：产出的世界不是无法修改的黑盒。同一份程序化配方可同时产出独立桌面包、单文件 WebGPU 网页，以及可供美术和程序继续编辑的 **Godot** 与 **Unreal Engine 5** 工程，并附带多端同机位实拍回归。
- **越用越强的受治理演化**：每次任务结束后，EvoForge 会复盘执行轨迹，将可复用流程蒸馏为 **Skills（技能）**，沉淀结构化 **Memory（记忆）**，并通过人工审批、账本与回滚机制保持长期锋利而不膨胀。

---

<a id="world-engine"></a>
## 🌍 世界引擎与八层生产管线

世界引擎全栈以 Rust 编写并在本机原生运行，将程序化生成、实时渲染、物理仿真与自动化试玩统一在同一运行时内。

### 引擎核心能力

| 能力模块 | 核心特性 |
| --- | --- |
| 🏔 **配方驱动的程序化世界** | 由确定性种子与参数生成地形、道路、城市街区、临街门面、带家具的多层室内、载具、洞穴与空间站。 |
| ♾ **无边界与循环空间** | 支持后台流式加载与异步寻路烘焙的无限世界（`g.endless`），以及无缝衔接的循环空间（`g.loop`）。 |
| 🧍 **动捕人物与群体运动** | 全身动捕运动（奔跑、跑酷、攀爬、战斗、驾驶、游泳）、多层骨骼遮罩动画图、VRM 表情，以及数千人并行避让。 |
| 🔥 **GPU 仿真与实时画面** | 火焰、烟雾、流体、布料、毛发、破碎破坏、体积雾、动态天象与水体浮力；兼顾实时渲染与离线路径追踪出图。 |
| ⚙️ **活的世界系统** | 含生产、定价、货运与断货溯源的经济系统（`g.trade`）；载具动力学、气动飞行、多武器与护甲战斗、多轨过场动画（`sequencer`）及回滚联机。 |
| 🔁 **专为 Agent 验收设计** | 操作级时间线分叉与回退、确定性回放逐字段比对（精准定位分岔源头）、规则静态检查、自动求解试玩，以及逐像素物体编号渲染目标（`sight`）。 |

### 八层世界美术生产与 Visual QA 闭环

EvoForge 不依赖大模型“凭感觉看截图”，而是将世界生产拆解为可审计、可回归的八层管线：

1. **美术指导（Art Direction）** — 统一控制造型比例、色彩、材质、光照与空气透视的造型语言。
2. **空间构图（Composition）** — 前中远景分层、视线引导、天际线变化与按相机视角定制布景。
3. **玩法驱动关卡（Gameplay First）** — 先按跳跃、攀爬、潜行、交火等玩法约束生成拓扑与路线，再做环境包装。
4. **世界视觉补全（World Completion）** — 自动补齐地基衔接、路缘、行道树、积水、贴花、多层远景、环境动态与空间声场。
5. **自动视觉验收与修复（Visual QA）** — 从代表性与最差机位渲染 RGB、深度与物体 ID，检测遮挡或曝光异常，仅在允许编辑的区域内局部返修并在新进程复拍核验。
6. **程序化环境叙事（Narrative）** — 由年代、贫富、气候与近期事件直接驱动建筑磨损、摆件与 NPC 行为。
7. **统一角色与物件造型（Cast & Props）** — 让角色、载具与道具共享同一套风格化语言，消除白模感与拼接感。
8. **游戏表现与反馈（Juice）** — 为起跑、跳跃、命中、拾取、开门与任务节点自动挂载视听反馈。

---

<a id="ship-everywhere"></a>
## 🚀 跨引擎交付能力

同一个游戏目录（`game.json` + `rules.js` + `check.json`）可面向四大目标交付，能力边界清晰透明：

| 交付目标 | 产出物 | 规则与模拟保留程度 | 可继续编辑 | 自动化验收方式 |
| --- | --- | --- | --- | --- |
| **原生桌面端** | Windows 独立 `.exe` / macOS 应用 | 完整原生 Rust + QuickJS 运行时 | 源配方与规则热重载 | 无头回放 + 真实窗口启动截屏校验 |
| **Web (WebGPU)** | 单文件 `index.html`（WASM + 内嵌流式资源） | 浏览器内运行完整 2D 与 3D 运行时 | 源配方 | WASM 打包验证与实机校验 |
| **Godot 4.8** | 完整 `project.godot` + Windows 发行包 | **2D：** 转译为原生 GDScript（步进对齐 1e-6）<br>**3D：** 通过纯 Rust `evoforge-game-bridge`（`EvoGame`）原样运行 `rules.js`，着色器由 WGSL 自动转译并校验 | 支持 — 场景、灯光、相机、网格与材质均可编辑 | Godot 无头实机通关 + 视口同机位截图对比 |
| **Unreal Engine 5.8** | 可编辑 `.uproject` + Win64 Development 包 | 街区与试车街配方配备原生 C++ 运行时与桥接库；通用 3D 场景交接摆放、网格、灯光与相机 | 支持 — 静态网格、关卡、灯光与相机均可编辑 | 三阶段无头导入/建图/重开核验 + 离屏实拍验收 |

---

<a id="benchmarks"></a>
## 📊 实测性能与 32 个可验证样例

与 **Godot 4.8** 在同题负载下的实测对照（测试工程位于 `artifacts/engine-bench/`，基准日期 `2026-12-17`，可随时复跑）：

| 评测项 | EvoForge 引擎 | Godot 4.8 | 说明 |
| --- | --- | --- | --- |
| **2,500 敌人幸存者模拟**（3 分钟游戏时间，群体避让） | **8.3 秒**（实时的 21.6 倍） | 66.6 秒（2.7 倍） | 并行原生群体内核 vs GDScript 空间网格 |
| **箱子塔物理求解**（10 座 × 30 层，静置 10 秒） | **全部立住**（0 倾斜，**0.37 ms/步**） | 12 层以上全塌（1.39 ms/步） | 软约束子步求解器 + 推测接触防穿透 |
| **冷启动到第一步** | **0.08 秒** | 0.19 秒（无头） | 为 Agent 高频试玩与回归提供极速循环 |
| **规则热重载** | **< 1 毫秒**（保留当前舞台） | 编辑器重载 / 无头需重启 | QuickJS 实时重载规则，不丢失世界状态 |
| **Agent 视觉诊断** | 原生输出逐像素物体 ID、占比与可见度 | 无内置支持 | 支撑 Visual QA 自动验收与局部修复闭环 |

仓库内置 **32 个带 `check.json` 自动验收的样例游戏**（16 个 3D + 16 个 2D），覆盖太空补给线与建站（`lifeline`）、屋顶潜行（`eaves`）、试车街与座舱评审（`motorcourt`）、类魂单挑（`vigil`）、单板滑雪（`powder`）、即时战略（`ford`）、地下城 RPG（`undercroft`）、方格生存建造（`stead`）以及 16 个二维玩法模板。

---

<a id="agent-kernel"></a>
## 🧠 自进化 Agent 内核与桌面工作台

桌面端基于 **Tauri + Rust** 构建，将交互对话、长程目标（Goal）、定时任务与多 Agent 协作统一在同一运行内核之上。

### 工作台核心特性

- **受治理的自进化闭环**：任务完成后自动复盘并提出技能与记忆候选，经由审批队列、账本、选择门与回滚机制决定哪些知识持久生效。
- **统一的感知与行动平面**：文件、终端、Git、CDP 浏览器控制、桌面无障碍操控（Computer Use）、Tree-sitter 代码图谱、LSP、SSH/SFTP，以及内置的 3D、媒体、科研与机器人工具栈。
- **一键生态连接与开放协议**：
  - **GitHub、Cloudflare、Supabase** 通过官方 CLI 与浏览器授权一键打通，Agent 直接感知你已连接的云端设施。
  - **MCP（Model Context Protocol）**：粘贴任意 stdio 或远程 HTTP MCP 配置即可使用，OAuth 发现、PKCE 与令牌刷新全自动完成。
  - **ACP Registry（编辑器接入）**：支持直接在 **Zed** 与 **JetBrains** 等编辑器中调用 EvoForge。
- **面向长会话打磨的界面**：4 套校准主题（**Cold Gray**、**Paper**、**Mist**、**Graphite**）× 5 种强调色 × 亮暗模式（共 **40 种组合**），内置 **6 种界面语言**（English、简体中文、日本語、한국어、Deutsch、Français）。

---

<a id="security"></a>
## 🔒 安全、隐私与透明边界

**100% 本地优先。** API 密钥、会话、记忆、技能与世界产物均保存在本机 `~/.evoforge`。除调用你配置的模型服务外，不向外部上传任何数据。

**清晰诚实的执行边界。** 提供三级沙箱（`只读` / `工作区可写` / `完全访问`）、风险感知审批、检查点回滚与完整审计日志，并如实说明不同操作系统的底层隔离能力：

| 平台 | 操作系统级隔离 | EvoForge 安全保障机制 |
| --- | --- | --- |
| **macOS** | **Seatbelt** — 内核级限制文件系统写入范围与网络访问 | 操作系统沙箱 + 高风险操作人工确认 |
| **Windows** | **Job Objects** — 进程树管控与资源上限（无 OS 级文件/网络隔离） | 在系统无法隔离的边界上由审批策略兜底——Shell、Git 写入与子 Agent 调用均需确认，避免静默失控 |

---

<a id="download"></a>
## 📦 下载与三步上手

前往 [**GitHub Releases**](https://github.com/smallchao/EvoForge/releases) 获取最新版本：

| 平台 | 安装包 | 说明 |
| --- | --- | --- |
| **Windows (x64)** | `.exe` 安装包 / 便携版 `.exe` | 支持应用内自动更新（`帮助 → 检查更新`） |
| **macOS (Apple Silicon)** | `.dmg` 镜像 | 已签名打包，支持应用内更新 |

### 三步开始使用

1. **配置模型** — 启动后选择模型服务并填入 API Key 或完成 OAuth 登录（也可点击「稍后设置」先浏览界面）。
2. **下达目标** — 无论是「生成一个带可驾驶车辆的雨夜沿海街区并导出为 Godot 工程」，还是「为当前仓库补齐测试并提交 PR」。
3. **见证持续进化** — 打开 **Skills（技能）** 与 **Evolution（演化）** 面板，查看、审批或回滚 EvoForge 从你的工作流中学会的能力。

---

## 📚 相关链接与反馈

- **官方网站与下载：** [evoforge.cc](https://evoforge.cc)
- **版本发布与更新日志：** [GitHub Releases](https://github.com/smallchao/EvoForge/releases)
- **问题与建议反馈：** 欢迎提交 [Issue](https://github.com/smallchao/EvoForge/issues)，附带 **Logs（日志）** 面板的相关输出可大幅加快定位速度。
---

<p align="center">
  <sub>EvoForge © 2026 · Non-commercial license · Evolution against forgetting</sub>
</p>
