<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg">
  <img alt="Bireo — Local-First Systems &amp; Desktop Engineering" src="./assets/header-light.svg" width="100%">
</picture>

Building local-first, hardware-native desktop, mobile, and engineering software in Rust, Python, and native platform APIs. Every tool ships with zero ads, zero telemetry, and performance verified against real hardware benchmarks.

<sub>专注本地优先与硬件原生路径的跨平台桌面、移动与工程软件——零广告、零遥测，以实测基准为准。</sub>

---

### Shipped Projects · 已发布项目

| Project | Release | Links | Summary | Stack |
| :--- | :--- | :--- | :--- | :--- |
| **[Biro](https://github.com/Bireo/Biro)** | [![Release](https://img.shields.io/github/v/release/Bireo/Biro?style=flat-square&label=&color=0284c7)](https://github.com/Bireo/Biro/releases) | [Web Demo](https://bireo.github.io/Biro/) | Cross-platform native cinema player with in-window `mpv`/D3D11VA 10-bit HDR10 passthrough, WebGL2/DirectML enhancement & multi-source library. | `Rust` · `WebGL2` · `mpv` · `Kotlin` · `Swift` |
| **[Qlink](https://github.com/Bireo/Qlink)** | [![Release](https://img.shields.io/github/v/release/Bireo/Qlink?style=flat-square&label=&color=0284c7)](https://github.com/Bireo/Qlink/releases) | [qlinkapp.top](https://qlinkapp.top) | Ultra-low-latency remote desktop built on QUIC, adaptive RS-FEC, 4-tier free P2P, mutual Ed25519 E2EE & zero-copy GPU (`3.29 ms` 1080p encode). | `Rust` · `QUIC` · `DXGI` · `Tauri v2` · `SwiftUI` · `Compose` |
| **[QDisk](https://github.com/Bireo/QDisk)** | [![Release](https://img.shields.io/github/v/release/Bireo/QDisk?style=flat-square&label=&color=0284c7)](https://github.com/Bireo/QDisk/releases) | [Site](https://bireo.github.io/QDisk/) | Local-only Windows file organizer with dry-run preview & undo (`1.39 s` / 1,000 files), 7-format Rust archiver (`304 MB/s`) & local AI disk assistant. | `Tauri v2` · `Rust` · `Python` · `SQLite FTS5` |
| **[ShipForge](https://github.com/Bireo/ShipForge)** | [![Release](https://img.shields.io/github/v/release/Bireo/ShipForge?style=flat-square&label=&color=0284c7)](https://github.com/Bireo/ShipForge/releases) | [Site](https://bireo.github.io/ShipForge/) | Local multi-framework build, directory audit, atomic version sync & multi-host release studio (GitHub / Gitee / GitLab / Gitea via WinHTTP + DPAPI). | `Tauri v2` · `Rust` · `WinHTTP` · `DPAPI` |
| **[solidworks-modeling-skill](https://github.com/Bireo/solidworks-modeling-skill)** | [![Release](https://img.shields.io/github/v/release/Bireo/solidworks-modeling-skill?style=flat-square&label=&color=0284c7)](https://github.com/Bireo/solidworks-modeling-skill/releases) | — | Deterministic 6-gate SolidWorks 3D modeling, `IDragOperator` assembly & GB/T 4458 engineering drawing Agent Skill. | `Python` · `pywin32` · `SolidWorks COM` |

---

### Engineering Principles · 工程原则

- **Local-First & Zero Telemetry**: User data stays in local SQLite/files; no mandatory cloud lock-in or ads.
- **Hardware-Native Paths**: Zero-copy DXGI/NVENC, DXVA, `mpv (gpu-next)`, SIMD RS-FEC, and native platform UIs where latency or fidelity matters.
- **Evidence Over Claims**: Ship with automated regression gates, SHA-256 verification, and measured numbers instead of marketing estimates.

---

### Core Stack · 核心技术栈

![Rust](https://img.shields.io/badge/Rust-0f172a?style=flat-square&logo=rust&logoColor=f97316)
![Python](https://img.shields.io/badge/Python-0f172a?style=flat-square&logo=python&logoColor=38bdf8)
![TypeScript](https://img.shields.io/badge/TypeScript-0f172a?style=flat-square&logo=typescript&logoColor=3b82f6)
![Tauri](https://img.shields.io/badge/Tauri-0f172a?style=flat-square&logo=tauri&logoColor=2dd4bf)
![QUIC](https://img.shields.io/badge/QUIC-0f172a?style=flat-square)
![Kotlin](https://img.shields.io/badge/Kotlin-0f172a?style=flat-square&logo=kotlin&logoColor=a78bfa)
![Swift](https://img.shields.io/badge/Swift-0f172a?style=flat-square&logo=swift&logoColor=fb923c)
![Windows / Win32](https://img.shields.io/badge/Windows%20%2F%20Win32-0f172a?style=flat-square)
