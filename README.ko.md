<div align="center">

# EvoForge

<h3>에이전트 네이티브 월드 엔진 & 자가 진화 로컬 데스크톱 워크벤치</h3>
<p>
  <strong>원하는 세계를 설명하세요. 에이전트가 직접 구축하고, 플레이하며, 시각적 검증과 수정까지 마친 뒤 편집 가능한 프로젝트를 Native · WebGPU · Godot · Unreal Engine 5로 배포합니다.</strong>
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
  <strong>한국어</strong> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.fr.md">Français</a>
</p>

<p>
  <a href="#why-evoforge">차별점</a> ·
  <a href="#world-engine">월드 엔진</a> ·
  <a href="#ship-everywhere">크로스 엔진 배포</a> ·
  <a href="#benchmarks">벤치마크</a> ·
  <a href="#agent-kernel">에이전트 커널</a> ·
  <a href="#security">보안</a> ·
  <a href="#download">다운로드</a> ·
  <a href="https://evoforge.cc">공식 웹사이트</a>
</p>

</div>

---

> **라이선스 안내:** 이 저장소는 EvoForge의 릴리스 배포, 문서, 변경 이력 및 이슈 트래킹을 제공합니다. EvoForge는 오픈소스 소프트웨어가 **아니며**, 이 저장소의 어떠한 내용도 오픈소스 라이선스를 부여하지 않습니다.

<a id="why-evoforge"></a>
## ⚡ 왜 EvoForge인가

대부분의 AI 게임 개발 도구는 기존 에디터에 얇은 플러그인으로 LLM을 덧붙이는 데 그칩니다. **EvoForge는 Rust로 처음부터 수직 통합 설계되어, 자체 3D/2D 월드 엔진과 로컬 우선 자가 진화 에이전트 커널을 하나의 시스템으로 결합했습니다.**

```mermaid
flowchart LR
    A([창작 의도]) --> B[8계층 월드 아트 파이프라인<br/><small>화풍 · 구도 · 게임플레이 · 보완</small>]
    B --> C[네이티브 엔진 실기 플레이<br/><small>결정론적 리플레이 · 타임라인 분기</small>]
    C --> D[자동 비주얼 QA & 수정<br/><small>오브젝트 ID · 가시성 · 국소 복구</small>]
    D -. 검증 실패 / 최악 시점 .-> B
    D --> E[크로스 엔진 배포<br/><small>Native · WebGPU · Godot 4 · Unreal 5</small>]
    E --> F([스킬 및 메모리 증류<br/><small>거버넌스 기반 자가 진화</small>])
    F -. 다음 작업에서 즉시 재사용 .-> B
```

- **맹목적 생성이 아닌 에이전트 네이티브 검증**: 에이전트가 플레이어와 동일한 프로토콜로 엔진을 조작합니다. 타임라인 분기·되감기, 픽셀 단위 오브젝트 ID 및 가시성 비율 측정, 가림/노출 결함의 국소 수정을 거쳐 검증된 결과만 출하합니다.
- **상용 엔진에서 계속 편집 가능한 핸드오프**: 단일 절차적 레시피로 독립 데스크톱 실행 파일, 단일 파일 WebGPU 웹 게임, 그리고 팀이 바로 이어서 편집할 수 있는 **Godot** 및 **Unreal Engine 5** 프로젝트를 자동 시각 회귀 테스트와 함께 생성합니다.
- **사용할수록 축적되는 에이전트**: 모든 실행 후 결과를 성찰해 반복 가능한 워크플로를 **Skills**로 증류하고 구조화된 **Memory**를 갱신하며, 승인 큐와 롤백을 통해 비대화 없이 정교함을 유지합니다.

---

<a id="world-engine"></a>
## 🌍 월드 엔진 & 8계층 프로덕션 파이프라인

Rust로 작성되어 로컬 머신에서 네이티브로 실행되며, 절차적 생성·실시간 렌더링·물리 시뮬레이션·자동 플레이테스트를 단일 런타임에 통합합니다.

### 핵심 엔진 역량

| 영역 | 주요 기능 |
| --- | --- |
| 🏔 **레시피 기반 절차적 세계** | 결정론적 시드와 파라미터로 지형, 도로, 도시 블록, 상점 외관, 가구가 배치된 다층 실내, 차량, 동굴, 우주 정거장을 생성. |
| ♾ **무한 공간 & 루프 공간** | 백그라운드 스트리밍 및 비동기 내비메시 베이킹을 지원하는 무한 월드(`g.endless`)와 이음새 없는 순환 공간(`g.loop`). |
| 🧍 **전신 모션 캡처 & 군중** | 달리기·파쿠르·등반·전투·운전·수영 모션, 다층 스켈레탈 애니메이션 그래프, VRM 표정, 수천 명 규모의 병렬 군중 회피. |
| 🔥 **GPU 시뮬레이션 & VFX** | 화염, 연기, 유체, 천, 머리카락, 파괴, 볼류메트릭 포그, 동적 하늘·날씨, 부력 시뮬레이션 및 실시간 렌더링과 패스 트레이싱 정지화. |
| ⚙️ **살아있는 월드 시스템** | 생산·가격·화물 운송·결품 인과를 추적하는 경제 시스템(`g.trade`), 차량 동역학, 공력 비행, 무장/장갑 전투, 멀티트랙 컷신(`sequencer`), 롤백 넷코드. |
| 🔁 **에이전트 검증 특화 기능** | 타임라인 분기·되감기, 결정론적 리플레이 필드 단위 차이 추적, 규칙 린팅, 자동 솔버 플레이테스트, 픽셀 단위 오브젝트 ID 렌더 타깃(`sight`). |

### 8계층 월드 아트 & 비주얼 QA 파이프라인

1. **아트 디렉션** — 조형 비율, 색채, 머티리얼, 조명, 대기 원근을 아우르는 통일된 스타일 규칙.
2. **공간 구도** — 전경·중경·원경 계층화, 시선 유도, 스카이라인 변화, 카메라 시점 기반 배치.
3. **게임플레이 우선 레벨** — 점프·은신·교전 거리 등 플레이 제약으로부터 동선과 구조를 먼저 생성.
4. **월드 시각 보완** — 지면 접합, 연석, 가로수, 물웅덩이, 데칼, 원경, 환경 동적 요소 및 공간 음향 자동 보완.
5. **자동 비주얼 QA & 수정** — 대표/최악 시점에서 RGB·깊이·오브젝트 ID를 렌더링해 가림·노출 문제를 탐지하고, 편집 허용 영역만 국소 수정 후 새 프로세스에서 재검증.
6. **환경 내러티브** — 장소의 연식·경제·기후·사건 데이터가 마모·소품·NPC 동선을 직접 구동.
7. **통일된 캐릭터 & 소품 조형** — 환경과 동일한 스타일 문법을 공유해 회색 더미감과 에셋 이질감 제거.
8. **게임 필 (Juice)** — 이동, 타격, 획득, 문 개폐 등 주요 액션에 기본 시청각 피드백 자동 결합.

---

<a id="ship-everywhere"></a>
## 🚀 크로스 엔진 배포

하나의 게임 디렉터리(`game.json` + `rules.js` + `check.json`)에서 4가지 타깃으로 배포할 수 있습니다.

| 타깃 | 결과물 | 규칙 & 시뮬레이션 | 편집 가능 여부 | 자동 검증 |
| --- | --- | --- | --- | --- |
| **Native Desktop** | Windows `.exe` / macOS 앱 | 완전한 Rust + QuickJS 런타임 | 소스 레시피 & 규칙 핫 리로드 | 헤드리스 리플레이 + 실제 창 캡처 검증 |
| **Web (WebGPU)** | 단일 파일 `index.html` (WASM + 에셋) | 브라우저 내 2D/3D 전체 실행 | 소스 레시피 | WASM 번들 및 실행 검증 |
| **Godot 4.8** | 전체 `project.godot` + Windows 빌드 | **2D:** 네이티브 GDScript 변환 (1e-6 스텝 일치)<br>**3D:** Rust `evoforge-game-bridge`(`EvoGame`)로 `rules.js` 원본 실행, WGSL→Godot 셰이더 자동 검증 | 가능 (씬·조명·카메라·메시·머티리얼) | Godot 헤드리스 플레이 + 뷰포트 스크린샷 비교 |
| **Unreal Engine 5.8** | 편집 가능한 `.uproject` + Win64 패키지 | 지원 도시·주행 레시피에 네이티브 C++ 런타임 + 브리지 탑재, 일반 3D 씬은 배치·메시·조명·카메라 전달 | 가능 (스태틱 메시·레벨·조명·카메라) | 3단계 헤드리스 UE 임포트/빌드/재오픈 검증 + 오프스크린 렌더링 검증 |

---

<a id="benchmarks"></a>
## 📊 실측 벤치마크 & 32개 검증 샘플

동일 워크로드 기준 **Godot 4.8**과의 실측 비교(`artifacts/engine-bench/`, 기준일 `2026-12-17`):

| 벤치마크 | EvoForge 엔진 | Godot 4.8 | 비고 |
| --- | --- | --- | --- |
| **2,500 적 서바이버 시뮬레이션** (3분 게임 시간, 군중 회피) | **8.3초** (실시간 21.6배) | 66.6초 (2.7배) | 병렬 네이티브 군중 커널 vs GDScript 공간 그리드 |
| **물리 박스 타워** (10개 × 30단, 10초 정지) | **전부 유지** (기울기 0, **0.37 ms/step**) | 12단 이상 붕괴 (1.39 ms/step) | 소프트 제약 서브스텝 솔버 + 투기적 접촉 |
| **콜드 스타트 → 첫 스텝** | **0.08초** | 0.19초 (헤드리스) | 에이전트 고속 반복 테스트 최적화 |
| **규칙 핫 리로드** | **< 1 ms** (스테이지 유지) | 에디터 리로드 / 헤드리스 재시작 | 월드 상태 유지한 채 QuickJS 즉시 리로드 |
| **에이전트 시각 진단** | 픽셀 단위 오브젝트 ID·점유율·가시성 내장 | 미지원 | 폐루프 비주얼 QA 및 국소 수정 지원 |

저장소에는 실행 가능한 `check.json`을 갖춘 **32개의 샘플 게임**(3D 16종 + 2D 16종)이 포함되어 있습니다. 우주 보급 및 정거장 건설(`lifeline`), 옥상 잠입(`eaves`), 차량 주행(`motorcourt`), 소울라이크 전투(`vigil`), 스노보드(`powder`), RTS(`ford`), 던전 RPG(`undercroft`) 등을 포괄합니다.

---

<a id="agent-kernel"></a>
## 🧠 자가 진화 에이전트 커널 & 워크벤치

**Tauri + Rust** 데스크톱 앱이 대화형 작업, 장기 목표(Goal), 스케줄 자동화, 멀티 에이전트 스웜을 단일 런타임 위에서 통합 제어합니다.

- **거버넌스 기반 자가 진화**: 실행 후 성찰로 스킬·메모리 후보를 제안하고, 승인 큐·원장·선택 게이트·롤백을 통해 영속화를 통제합니다.
- **통합 인지 및 실행 평면**: 파일, 터미널, Git, CDP 브라우저 자동화, 데스크톱 접근성 제어(Computer Use), Tree-sitter 코드 그래프, LSP, SSH/SFTP, 3D·미디어·과학·로보틱스 도구 모음.
- **원클릭 스택 & 오픈 프로토콜 연동**:
  - **GitHub · Cloudflare · Supabase**: 공식 CLI와 브라우저 OAuth로 원클릭 연결.
  - **MCP (Model Context Protocol)**: stdio 및 원격 HTTP 서버 설정 붙여넣기만으로 자동 OAuth/PKCE 연동.
  - **ACP Registry**: **Zed** 및 **JetBrains** IDE에서 직접 EvoForge 사용.
- **장시간 작업을 위한 UI**: 4가지 테마(**Cold Gray**, **Paper**, **Mist**, **Graphite**) × 5가지 강조색 × 라이트/다크(**40가지 조합**) 및 **6개 언어 UI** 지원.

---

<a id="security"></a>
## 🔒 보안, 프라이버시 및 투명한 실행 경계

**100% 로컬 우선.** API 키, 대화, 메모리, 스킬, 월드 산출물은 모두 로컬 `~/.evoforge`에 저장되며, 사용자가 설정한 모델 제공자 외 외부로 전송되지 않습니다.

| 플랫폼 | OS 수준 격리 | EvoForge 보호 방식 |
| --- | --- | --- |
| **macOS** | **Seatbelt** — OS가 파일시스템 쓰기 범위 및 네트워크 차단 강제 | 커널 샌드박스 + 고위험 작업 승인 게이트 |
| **Windows** | **Job Objects** — 프로세스 트리 및 리소스 상한 제어(OS 수준 파일/네트워크 격리 없음) | OS가 격리할 수 없는 경계를 승인 게이트로 보완하여 셸·Git 쓰기·서브에이전트 실행 전 확인 요청 |

---

<a id="download"></a>
## 📦 다운로드 & 빠른 시작

[**GitHub Releases**](https://github.com/smallchao/EvoForge/releases)에서 최신 버전을 다운로드하세요:

| 플랫폼 | 패키지 | 비고 |
| --- | --- | --- |
| **Windows (x64)** | `.exe` 설치 파일 / 포터블 `.exe` | 앱 내 자동 업데이트 지원 (`Help → Check for Updates`) |
| **macOS (Apple Silicon)** | `.dmg` 이미지 | 서명된 번들 및 앱 내 업데이트 지원 |

1. **모델 연결** — 시작 화면에서 제공자를 선택하고 API 키 또는 OAuth 로그인을 설정합니다.
2. **목표 지시** — *"운전 가능한 차량이 있는 비 오는 해안 거리를 생성해 Godot로 내보내 줘"*부터 *"테스트를 작성하고 PR을 열어 줘"*까지.
3. **진화 확인** — **Skills** 및 **Evolution** 패널에서 학습된 역량을 검토·승인·롤백합니다.

---

## 📚 링크 & 피드백

- **공식 웹사이트 & 다운로드:** [evoforge.cc](https://evoforge.cc)
- **릴리스 & 변경 이력:** [GitHub Releases](https://github.com/smallchao/EvoForge/releases)
- **이슈 및 버그 제보:** **Logs** 패널 출력을 첨부해 [Issue](https://github.com/smallchao/EvoForge/issues)를 등록해 주세요.
---

<p align="center">
  <sub>EvoForge © 2026 · Non-commercial license · Evolution against forgetting</sub>
</p>
