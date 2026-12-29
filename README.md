<div align="center">

# EvoForge

<h3>The Agent-Native World Engine & Self-Evolving Desktop Workbench</h3>
<p>
  <strong>Describe a world. An agent builds it, plays it, visually inspects and repairs it, and ships editable projects to Native, WebGPU, Godot, and Unreal Engine 5.</strong>
</p>

<p>
  <a href="https://github.com/smallchao/EvoForge/releases"><img src="https://img.shields.io/badge/Version-1.8.0-111111?style=for-the-badge" alt="Version 1.8.0"></a>
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20macOS-2f6fed?style=for-the-badge" alt="Windows and macOS">
  <img src="https://img.shields.io/badge/Stack-Rust%20%2B%20Tauri-f36d21?style=for-the-badge" alt="Built with Rust and Tauri">
  <img src="https://img.shields.io/badge/Architecture-100%25%20Local--First-30a46c?style=for-the-badge" alt="100% Local-First">
  <img src="https://img.shields.io/badge/Ship%20To-Native%20%C2%B7%20WebGPU%20%C2%B7%20Godot%20%C2%B7%20UE5-7c3aed?style=for-the-badge" alt="Ship to Native, WebGPU, Godot, UE5">
</p>

<p>
  <strong>English</strong> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.fr.md">Français</a>
</p>

<p>
  <a href="#why-evoforge">Why EvoForge</a> ·
  <a href="#world-engine">World Engine</a> ·
  <a href="#ship-everywhere">Cross-Engine Delivery</a> ·
  <a href="#benchmarks">Benchmarks</a> ·
  <a href="#agent-kernel">Agent Kernel</a> ·
  <a href="#security">Security</a> ·
  <a href="#download">Download</a> ·
  <a href="https://evoforge.cc">Website</a>
</p>

</div>

---

> **License Notice:** This repository hosts EvoForge releases, documentation, changelogs, and issue tracking. EvoForge is **not** open-source software; nothing in this repository grants an open-source license.

<a id="why-evoforge"></a>
## ⚡ Why EvoForge

Most AI game-dev tools bolt an LLM onto an existing editor through thin plugins. **EvoForge is built from the ground up in Rust as one vertically integrated system**—combining a custom 3D/2D world engine with a local-first, self-evolving agent kernel:

```mermaid
flowchart LR
    A([Creative Intent]) --> B[8-Layer Art & World Pipeline<br/><small>Style · Composition · Gameplay · Dressing</small>]
    B --> C[Native Engine Playtest<br/><small>Deterministic Replay · Timeline Fork</small>]
    C --> D[Automated Visual QA<br/><small>Object IDs · Visibility · Localized Repair</small>]
    D -. fails check / worst camera .-> B
    D --> E[Cross-Engine Delivery<br/><small>Native · WebGPU · Godot 4 · Unreal 5</small>]
    E --> F([Distill Skills & Memory<br/><small>Governed Self-Evolution</small>])
    F -. compounds on next run .-> B
```

- **Agent-native simulation, not blind generation:** The agent drives the engine through the exact same protocol as a player—forking timelines, rewinding frames, inspecting per-pixel object IDs and visibility ratios, repairing occluded landmarks, and verifying playthroughs before shipping.
- **Editable commercial handoff:** Worlds do not end as uneditable black boxes. From a single procedural recipe, EvoForge builds standalone desktop executables, single-file WebGPU games, and editable **Godot** and **Unreal Engine 5** projects backed by automated multi-engine visual regression.
- **An agent that compounds over time:** After every run, EvoForge reflects on what worked, distills repeatable workflows into **skills**, updates structured **memory**, and prunes bloat through a governed curation loop.

---

<a id="world-engine"></a>
## 🌍 The World Engine & 8-Layer Production Pipeline

Written in Rust and running natively on your machine, the engine powers procedural creation, real-time rendering, physics, and automated playtesting in one runtime.

### Core Engine Capabilities

| Pillar | What It Does |
| --- | --- |
| 🏔 **Procedural Worlds from Recipes** | Generate terrain, roads, urban blocks, storefronts, furnished multi-floor interiors, vehicles, caves, and space stations from deterministic seeds and parameters. |
| ♾ **Endless & Looped Spaces** | Background-streamed seamless worlds (`g.endless`) with asynchronous navmesh baking, plus continuous looped spaces (`g.loop`) without visible seams. |
| 🧍 **Full-Body Motion & Characters** | Motion-capture locomotion (running, parkour, climbing, combat, driving, swimming), layered skeletal animation graphs, VRM facial expressions, and crowd avoidance for thousands of agents. |
| 🔥 **GPU Simulation & VFX** | Fire, smoke, fluids, cloth, hair, fracture/destruction, volumetric fog, dynamic sky/weather, water buoyancy, and path-traced stills alongside real-time rendering. |
| ⚙️ **Living World Systems** | Supply-chain economy with production, pricing, freight routing, and stockout causality (`g.trade`); vehicles, flight aerodynamics, combat arms/hulls, multi-track cutscenes (`sequencer`), and rollback netcode. |
| 🔁 **Built for Agent Verification** | Timeline forking and rewind, deterministic replay diffing (pinpointing the exact entity and field where two runs diverge), rule linting, automated solver playtesting, and per-pixel object ID render targets (`sight`). |

### The 8-Layer World Art & Visual QA Pipeline

Instead of relying on an LLM to eyeball screenshots, EvoForge structures world production into an auditable 8-layer pipeline:

1. **Art Direction** — Unified style rules across geometry proportions, palettes, materials, lighting, and atmosphere.
2. **Spatial Composition** — Foreground/midground/background layering, sightlines, skyline variation, and camera-aware framing.
3. **Gameplay-First Levels** — Route topology, traversal envelopes, cover, and objectives generated before visual dressing.
4. **World Completion** — Grounding, curbs, street trees, puddles, decals, distant horizons, ambient motion, and spatial audio.
5. **Automated Visual QA & Repair** — Renders RGB, depth, and object IDs from representative and worst-case cameras, detects occlusion or exposure failures, repairs only unlocked regions, and re-verifies in a fresh process.
6. **Environmental Narrative** — Site history, wealth, climate, and recent events driving visible wear, props, and NPC routines.
7. **Unified Cast & Props** — Cohesive characters, vehicles, and props sharing the same styling grammar as the environment.
8. **Game Feel (Juice)** — Default audiovisual feedback for movement, impacts, pickups, doors, and mission beats.

---

<a id="ship-everywhere"></a>
## 🚀 Cross-Engine Delivery

One game directory (`game.json` + `rules.js` + `check.json`) can target four delivery paths—with clear, honest boundaries on what transfers:

| Target | Output | Rules & Simulation | Editable Project | Automated Verification |
| --- | --- | --- | --- | --- |
| **Native Desktop** | Standalone Windows `.exe` / macOS app | Full native Rust + QuickJS runtime | Source recipe & hot-reload rules | Headless replay + live window screenshot checks |
| **Web (WebGPU)** | Single-file `index.html` (WASM + streamed assets) | Full 2D & 3D runtime in browser | Source recipe | WASM bundle verification & runtime checks |
| **Godot 4.8** | Complete `project.godot` + Windows build | **2D:** Transpiled to native GDScript (1e-6 step parity)<br>**3D:** Rust `evoforge-game-bridge` (`EvoGame`) runs `rules.js` natively with WGSL→Godot shader parity | Yes — scenes, lights, cameras, meshes & materials | Automated Godot headless playthroughs & viewport screenshot diffs |
| **Unreal Engine 5.8** | Editable `.uproject` + Win64 Development package | Native C++ runtime + bridge library for supported district & driving recipes; general 3D scenes hand off placement, meshes, lights & cameras | Yes — static meshes, levels, lights & cameras | 3-stage headless UE import/build/reopen checks + offscreen render captures |

---

<a id="benchmarks"></a>
## 📊 Verified Benchmarks & 32 Playable Samples

Measured directly against **Godot 4.8** on the same workloads (reproducible under `artifacts/engine-bench/`, baseline `2026-12-17`):

| Benchmark | EvoForge Engine | Godot 4.8 | Notes |
| --- | --- | --- | --- |
| **2,500-Enemy Survivor Sim** (3 min game time, crowd avoidance) | **8.3 s** (21.6× real-time) | 66.6 s (2.7× real-time) | Parallel native crowd kernel vs. GDScript spatial grid |
| **Physics Box Towers** (10 towers × 30 tiers, 10 s rest) | **All standing** (0 tilt, **0.37 ms/step**) | Collapses above 12 tiers (1.39 ms/step) | Soft-constraint substep solver with speculative contacts |
| **Cold Start to First Step** | **0.08 s** | 0.19 s (headless) | Fast iteration loop for agent-driven playtests |
| **Rule Hot-Reload** | **< 1 ms** (stage preserved) | Editor reload / headless restart | Live QuickJS rule reload without losing world state |
| **Agent Visual Diagnostics** | Native per-pixel object IDs, coverage & visibility | Not built-in | Enables closed-loop Visual QA and localized repair |

The repository ships with **32 self-verifying sample games** (16 3D + 16 2D), each backed by an executable `check.json`—spanning space logistics & station building (`lifeline`), rooftop stealth (`eaves`), vehicle dynamics (`motorcourt`), souls-like combat (`vigil`), snowboarding (`powder`), RTS (`ford`), dungeon RPG (`undercroft`), voxel survival (`stead`), and 2D platforming/strategy/economy templates.

---

<a id="agent-kernel"></a>
## 🧠 The Self-Evolving Agent Kernel & Workbench

The desktop app (built with **Tauri + Rust**) is a unified control surface over a shared agent runtime—supporting interactive sessions, long-running goals, scheduled automation, and bounded multi-agent swarms.

### Key Workbench Capabilities

- **Governed Self-Evolution:** Post-run reflection proposes new skills and memory updates; a review queue, ledger, selection gate, and rollback mechanism decide what becomes permanent.
- **Full Perception & Action Plane:** Files, terminal, Git, CDP browser automation, native desktop accessibility (Computer Use), Tree-sitter code graph, LSP, SSH/SFTP, and specialized toolkits for 3D, media, science, and robotics.
- **One-Click Stack & Protocol Integration:**
  - **GitHub, Cloudflare, and Supabase** connect via official CLIs and browser OAuth—the agent immediately understands your linked infrastructure.
  - **MCP (Model Context Protocol):** Paste any stdio or remote HTTP MCP server config; OAuth discovery, PKCE, and token refresh work automatically.
  - **ACP Registry (Editor Integration):** Connect EvoForge directly inside **Zed** and **JetBrains** IDEs.
- **Designed for Long Sessions:** 4 calibrated UI themes (**Cold Gray**, **Paper**, **Mist**, **Graphite**) × 5 accent colors × light/dark (**40 combinations**) and **6 UI languages** (English, 简体中文, 日本語, 한국어, Deutsch, Français).

---

<a id="security"></a>
## 🔒 Security, Privacy & Honest Boundaries

**100% Local-First.** API keys, sessions, memories, skills, and world artifacts stay on your machine in `~/.evoforge`. Nothing leaves your device except calls to the model providers you configure.

**Explicit Execution Boundaries.** Three sandbox tiers (`read-only`, `workspace-write`, `full-access`), risk-aware approvals, checkpoints, rollback, and full audit trails—with transparent platform enforcement:

| Platform | OS-Level Isolation | How EvoForge Protects You |
| --- | --- | --- |
| **macOS** | **Seatbelt** — OS-enforced filesystem write scope and network blocking | Strict kernel sandbox + approval gates for elevated actions |
| **Windows** | **Job Objects** — process-tree containment and resource caps (no OS-level file/network isolation) | Approval gates enforce boundaries where the OS cannot—shell, git-write, and subagent actions prompt before running unconfined |

---

<a id="download"></a>
## 📦 Download & Quick Start

Download the latest release from [**GitHub Releases**](https://github.com/smallchao/EvoForge/releases):

| Platform | Package | Notes |
| --- | --- | --- |
| **Windows (x64)** | `.exe` installer / portable `.exe` | Built-in auto-updater (`Help → Check for Updates`) |
| **macOS (Apple Silicon)** | `.dmg` disk image | Signed bundle with in-app updates |

### Three Steps In

1. **Connect a model** — Pick a provider and add your API key or OAuth login on launch (or explore first with *Set up later*).
2. **Give it a goal** — From *"generate a rainy coastal street with drivable cars and export to Godot"* to *"audit this repo, write tests, and open a PR"*.
3. **Watch it compound** — Open the **Skills** and **Evolution** panels to inspect, approve, or roll back what EvoForge learns from your workflow.

---

## 📚 Links & Feedback

- **Official Website & Downloads:** [evoforge.cc](https://evoforge.cc)
- **Releases & Changelogs:** [GitHub Releases](https://github.com/smallchao/EvoForge/releases)
- **Issues & Bug Reports:** Open an [Issue](https://github.com/smallchao/EvoForge/issues) and attach relevant output from the **Logs** panel.
---

<p align="center">
  <sub>EvoForge © 2026 · Non-commercial license · Evolution against forgetting</sub>
</p>
