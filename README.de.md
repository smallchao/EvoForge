<div align="center">

# EvoForge

<h3>Agent-Native World Engine & Selbstlernende Local-First Desktop-Workbench</h3>
<p>
  <strong>Beschreibe eine Welt. Ein Agent baut sie, spielt sie, prüft und repariert sie visuell und liefert bearbeitbare Projekte für Native, WebGPU, Godot und Unreal Engine 5 aus.</strong>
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
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <strong>Deutsch</strong> ·
  <a href="README.fr.md">Français</a>
</p>

<p>
  <a href="#why-evoforge">Warum EvoForge</a> ·
  <a href="#world-engine">World Engine</a> ·
  <a href="#ship-everywhere">Cross-Engine-Export</a> ·
  <a href="#benchmarks">Benchmarks</a> ·
  <a href="#agent-kernel">Agent-Kernel</a> ·
  <a href="#security">Sicherheit</a> ·
  <a href="#download">Download</a> ·
  <a href="https://evoforge.cc">Website</a>
</p>

</div>

---

> **Lizenzhinweis:** Dieses Repository hostet EvoForge-Releases, Dokumentation, Changelogs und Issue-Tracking. EvoForge ist **keine** Open-Source-Software; nichts in diesem Repository gewährt eine Open-Source-Lizenz.

<a id="why-evoforge"></a>
## ⚡ Warum EvoForge

Die meisten KI-Tools für die Spieleentwicklung hängen lediglich ein LLM per dünnem Plugin an bestehende Editoren. **EvoForge ist von Grund auf in Rust als vertikal integriertes System entwickelt** – es vereint eine eigene 3D/2D-World-Engine mit einem lokalen, sich weiterentwickelnden Agent-Kernel:

```mermaid
flowchart LR
    A([Kreative Idee]) --> B[8-Schichten-World-Art-Pipeline<br/><small>Stil · Komposition · Gameplay · Dressing</small>]
    B --> C[Nativer Engine-Playtest<br/><small>Deterministisches Replay · Timeline-Fork</small>]
    C --> D[Automatisierte Visual QA<br/><small>Objekt-IDs · Sichtbarkeit · Lokale Reparatur</small>]
    D -. Prüffehler / schlechteste Kamera .-> B
    D --> E[Cross-Engine-Auslieferung<br/><small>Native · WebGPU · Godot 4 · Unreal 5</small>]
    E --> F([Skills & Memory destillieren<br/><small>Kontrollierte Evolution</small>])
    F -. verstärkt den nächsten Lauf .-> B
```

- **Agent-native Simulation statt Blindflug:** Der Agent steuert die Engine über dasselbe Protokoll wie ein Spieler – mit Timeline-Forking, Rückspulen, pixelgenauen Objekt-IDs, Sichtbarkeitsmessungen und lokaler Reparatur verdeckter Orientierungspunkte.
- **Bearbeitbare Übergabe an kommerzielle Engines:** Aus einem einzigen prozeduralen Rezept erzeugt EvoForge eigenständige Desktop-Builds, Single-File-WebGPU-Spiele sowie weiterbearbeitbare **Godot**- und **Unreal-Engine-5**-Projekte inklusive automatischer visueller Regressionstests.
- **Kontrolliertes Lernen über Aufgaben hinweg:** Nach jedem Lauf reflektiert EvoForge das Ergebnis, destilliert bewährte Abläufe in **Skills**, pflegt strukturiertes **Memory** und verhindert Aufblähung über Freigabe-Queues, Ledger und Rollbacks.

---

<a id="world-engine"></a>
## 🌍 World Engine & 8-Schichten-Produktionspipeline

Vollständig in Rust geschrieben und lokal ausgeführt, vereint die Engine prozedurale Generierung, Echtzeit-Rendering, Physik und automatisiertes Playtesting in einer Runtime.

### Kernfähigkeiten der Engine

| Bereich | Funktionsumfang |
| --- | --- |
| 🏔 **Prozedurale Welten aus Rezepten** | Deterministische Generierung von Gelände, Straßen, Stadtblöcken, Ladenfronten, möblierten mehrstöckigen Innenräumen, Fahrzeugen, Höhlen und Raumstationen. |
| ♾ **Endlose & geloopte Räume** | Nahtlos nachladende Welten (`g.endless`) mit asynchronem Navmesh-Baking sowie kontinuierliche Loop-Räume (`g.loop`). |
| 🧍 **Motion-Capture & Menschenmengen** | Ganzkörper-Motion-Capture (Laufen, Parkour, Klettern, Kampf, Fahren, Schwimmen), mehrschichtige Animationsgraphen, VRM-Mimik und parallele Crowd-Navigation für tausende Akteure. |
| 🔥 **GPU-Simulation & VFX** | Feuer, Rauch, Flüssigkeiten, Kleidung, Haare, Zerstörung, volumetrischer Nebel, dynamisches Wetter, Wasserauftrieb sowie Path-Tracing für Standbilder. |
| ⚙️ **Lebendige Spielsysteme** | Lieferketten-Wirtschaft (`g.trade`) mit Produktion, Preisen und Engpass-Ursachen; Fahrzeugphysik, Aerodynamik, Waffensysteme, Multi-Track-Cutscenes (`sequencer`) und Rollback-Netcode. |
| 🔁 **Für Agent-Verifikation gebaut** | Timeline-Forks & Rewind, deterministischer Replay-Diff auf Feldebene, Regel-Linting, automatisches Solver-Playtesting und pixelgenaue Objekt-ID-Render-Targets (`sight`). |

### Die 8-Schichten-Art- & Visual-QA-Pipeline

1. **Art Direction** — Einheitliche Formsprache für Proportionen, Farbpaletten, Materialien, Beleuchtung und Atmosphäre.
2. **Räumliche Komposition** — Vorder-/Mittel-/Hintergrund-Schichtung, Blickführung, Skylines und kameragerechtes Framing.
3. **Gameplay-First-Leveldesign** — Routen, Sprung-/Kletter-Hüllkurven, Deckung und Ziele vor der visuellen Ausgestaltung.
4. **World Completion** — Bodenkontakt, Bordsteine, Straßenbäume, Pfützen, Decals, Fernhorizonte, Umgebungsbewegung und Raumklang.
5. **Automatisierte Visual QA & Reparatur** — Rendert RGB, Tiefe und Objekt-IDs aus repräsentativen und kritischen Kameras, erkennt Verdeckungen oder Fehlbelichtung, repariert nur freigegebene Bereiche und prüft im frischen Prozess erneut.
6. **Umgebungs-Narrativ** — Alter, Wohlstand, Klima und jüngste Ereignisse steuern Abnutzung, Props und NPC-Routinen.
7. **Einheitliche Charaktere & Props** — Konsistente Formensprache über Figuren, Fahrzeuge und Requisiten hinweg.
8. **Game Feel (Juice)** — Standardmäßiges audiovisuelles Feedback für Bewegung, Treffer, Interaktionen und Missionsmomente.

---

<a id="ship-everywhere"></a>
## 🚀 Cross-Engine-Auslieferung

Ein Spielverzeichnis (`game.json` + `rules.js` + `check.json`) bedient vier Zielplattformen mit klar dokumentierten Grenzen:

| Ziel | Ausgabe | Regeln & Simulation | Bearbeitbares Projekt | Automatisierte Prüfung |
| --- | --- | --- | --- | --- |
| **Native Desktop** | Eigenständige Windows `.exe` / macOS App | Volle Rust + QuickJS Runtime | Quellrezept & Hot-Reload | Headless-Replay + Live-Fenster-Screenshots |
| **Web (WebGPU)** | Einzelne `index.html` (WASM + Assets) | Volle 2D- & 3D-Runtime im Browser | Quellrezept | WASM-Bundle- & Laufzeitprüfung |
| **Godot 4.8** | Vollständiges `project.godot` + Windows-Build | **2D:** Transpiliert zu nativem GDScript (1e-6 Parität)<br>**3D:** Rust `evoforge-game-bridge` (`EvoGame`) führt `rules.js` nativ aus, WGSL→Godot-Shader automatisch verifiziert | Ja — Szenen, Licht, Kameras, Meshes & Materialien | Headless-Durchläufe & Viewport-Screenshot-Vergleich |
| **Unreal Engine 5.8** | Bearbeitbares `.uproject` + Win64-Paket | Native C++-Runtime + Bridge für unterstützte Stadt-/Fahrrezepte; allgemeine 3D-Szenen übergeben Platzierung, Meshes, Licht & Kameras | Ja — Static Meshes, Level, Licht & Kameras | 3-stufige Headless-UE-Import/Build/Reopen-Checks + Offscreen-Captures |

---

<a id="benchmarks"></a>
## 📊 Verifizierte Benchmarks & 32 spielbare Beispiele

Direkter Vergleich gegen **Godot 4.8** bei identischer Arbeitslast (`artifacts/engine-bench/`, Stand `2026-12-17`):

| Benchmark | EvoForge Engine | Godot 4.8 | Hinweis |
| --- | --- | --- | --- |
| **2.500-Gegner-Survivor-Sim** (3 Min. Spielzeit, Crowd-Avoidance) | **8,3 s** (21,6× Echtzeit) | 66,6 s (2,7× Echtzeit) | Paralleler nativer Crowd-Kernel vs. GDScript-Grid |
| **Physik-Kistentürme** (10 Türme × 30 Ebenen, 10 s Ruhe) | **Alle stabil** (0 Neigung, **0,37 ms/Step**) | Stürzt ab >12 Ebenen ein (1,39 ms/Step) | Soft-Constraint-Substep-Solver + spekulativer Kontakt |
| **Kaltstart bis zum ersten Schritt** | **0,08 s** | 0,19 s (Headless) | Schnelle Iterationsschleife für Agent-Playtests |
| **Regel-Hot-Reload** | **< 1 ms** (Zustand erhalten) | Editor-Reload / Headless-Neustart | QuickJS-Reload ohne Verlust des Weltzustands |
| **Agent-Visuelle-Diagnose** | Native pixelgenaue Objekt-IDs & Sichtbarkeit | Nicht integriert | Basis für geschlossene Visual-QA-Reparatur |

Enthalten sind **32 selbstprüfende Beispielspiele** (16× 3D + 16× 2D) mit `check.json` – von Raumlogistik & Stationsbau (`lifeline`) über Dach-Stealth (`eaves`), Fahrdynamik (`motorcourt`), Souls-like-Kampf (`vigil`), Snowboard (`powder`) und RTS (`ford`) bis zu Dungeon-RPG (`undercroft`).

---

<a id="agent-kernel"></a>
## 🧠 Selbstlernender Agent-Kernel & Desktop-Workbench

Die **Tauri + Rust**-Desktop-App bündelt interaktive Sitzungen, Langzeit-Ziele, geplante Aufgaben und Multi-Agent-Swarms auf einer gemeinsamen Runtime.

- **Kontrollierte Selbst-Evolution:** Reflexion schlägt neue Skills und Memory-Einträge vor; Freigabe-Queue, Ledger, Auswahl-Gate und Rollback steuern jede dauerhafte Änderung.
- **Vollständige Wahrnehmungs- & Aktionsebene:** Dateien, Terminal, Git, CDP-Browser, Desktop-Steuerung (Computer Use), Tree-sitter Codegraph, LSP, SSH/SFTP sowie Toolkits für 3D, Medien, Wissenschaft und Robotik.
- **Integrationen & offene Protokolle:** Ein-Klick-Verbindung für **GitHub, Cloudflare, Supabase**; **MCP** (stdio & HTTP mit automatischem OAuth/PKCE); **ACP Registry** für **Zed** und **JetBrains** IDEs.
- **UI für lange Sessions:** 4 Themes (**Cold Gray**, **Paper**, **Mist**, **Graphite**) × 5 Akzentfarben × Hell/Dunkel (**40 Kombinationen**) und **6 UI-Sprachen**.

---

<a id="security"></a>
## 🔒 Sicherheit, Datenschutz & klare Grenzen

**100 % Local-First.** API-Keys, Sitzungen, Memory, Skills und Artefakte bleiben lokal in `~/.evoforge`. Nichts verlässt dein Gerät außer Aufrufen an deine konfigurierten Modellanbieter.

| Plattform | OS-Isolation | Schutzmechanismus |
| --- | --- | --- |
| **macOS** | **Seatbelt** — OS-erzwungener Schreibbereich & Netzwerkblock | Strikte Kernel-Sandbox + Freigabepflicht für kritische Aktionen |
| **Windows** | **Job Objects** — Prozessbaum- & Ressourcenbegrenzung (keine OS-Datei-/Netzwerkisolation) | Freigabe-Gates sichern nicht isolierbare Grenzen (Shell, Git-Write, Subagents) explizit ab |

---

<a id="download"></a>
## 📦 Download & Schnellstart

Lade die aktuelle Version über [**GitHub Releases**](https://github.com/smallchao/EvoForge/releases) herunter:

| Plattform | Paket | Hinweis |
| --- | --- | --- |
| **Windows (x64)** | `.exe`-Installer / Portable `.exe` | Integrierter Updater (`Help → Check for Updates`) |
| **macOS (Apple Silicon)** | `.dmg`-Image | Signiertes Bundle mit In-App-Updates |

1. **Modell verbinden** — Anbieter wählen und API-Key oder OAuth-Login einrichten.
2. **Ziel vorgeben** — von *„Erstelle eine regnerische Küstenstraße mit fahrbaren Autos und exportiere sie nach Godot“* bis *„Schreibe Tests und öffne einen PR“*.
3. **Evolution steuern** — in den Panels **Skills** und **Evolution** gelernte Fähigkeiten prüfen, freigeben oder zurückrollen.

---

## 📚 Links & Feedback

- **Offizielle Website & Downloads:** [evoforge.cc](https://evoforge.cc)
- **Releases & Changelogs:** [GitHub Releases](https://github.com/smallchao/EvoForge/releases)
- **Fehler & Vorschläge:** Erstelle ein [Issue](https://github.com/smallchao/EvoForge/issues) mit relevanten Ausgaben aus dem **Logs**-Panel.
---

<p align="center">
  <sub>EvoForge © 2026 · Non-commercial license · Evolution against forgetting</sub>
</p>
