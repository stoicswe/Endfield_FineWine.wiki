# Endfield_FineWine — Overview

> **Run Arknights: Endfield on Apple Silicon Macs through a custom-patched CrossOver Wine.**

This project provides the necessary compatibility patches to bring **Arknights: Endfield** to a near-native macOS gaming experience on Apple Silicon (M-series) Macs. It achieves this by patching CrossOver's Wine to properly handle the game's VMProtect/TenProtect armor, the **ACE anti-cheat**, and rendering commands — translating DirectX 11/Vulkan to Apple's **Metal** via D3DMetal/DXMT.

---

## 🎯 What This Project Does

| Aspect | Description |
|--------|-------------|
| **Anti-cheat compatibility** | Patches Wine to allow Endfield's ACE anti-cheat to run uninterrupted (does **not** bypass anti-cheat) |
| **Protector support** | Fixes Rosetta 2 CPU bugs that caused VMProtect/TenProtect (`EndfieldBase.dll`) to crash |
| **Graphics translation** | Optimizes DX11→Metal (DXMT) and D3DMetal paths for performance |
| **Deployment** | Provides scripts and a GUI patcher to build, deploy, and manage the patched CrossOver |

> ⚠️ **Important**: This project does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game. You must own licensed copies of each. Running the game in an unsupported configuration may violate its Terms of Service — that risk is yours.

---

## 🚀 Quick Navigation

### For New Users (Start Here)

| Guide | Description |
|-------|-------------|
| **[Installation Guide](installation.md)** | Complete step-by-step: build patched Wine → deploy to CrossOver → create bottle → install game → launch |
| **[Quick Start](README.md#quick-start)** | Minimal commands to get running using the FineWine Patcher.app |
| **[Graphics & Performance](graphics-performance.md)** | Backend selection (DXMT/D3DMetal/DXVK), GPTK4, DLSS/FSR, and measured FPS |

### For Troubleshooting

| Guide | Description |
|-------|-------------|
| **[Troubleshooting](troubleshooting.md)** | Common failures: damaged bundle, white screen, error 1114, launcher crashes, ACE errors |
| **[16 GB Mac Performance](14-performance-on-16gb-macs.md)** | Memory-constrained Macs: settings, freeze diagnosis, swap pressure |

### Technical Deep Dives

| Document | Description |
|----------|-------------|
| **[Technical Architecture](technical.md)** | Rosetta 2 bug fixes, ACE patch ports, module swap architecture, graphics pipeline |
| **[Working Solution](project-information/13-working-solution.md)** | The complete fix: two Rosetta fixes + dw-proton patches + deployment details |
| **[ACE-CORE Regression](project-information/14-ace-core-regression.md)** | Oct 2026 game update that broke launch — root cause and downstream fix |

### Research Archive (Historical)

| Document | Description |
|----------|-------------|
| **[Milestone 1 Results](project-information/10-milestone-1-results.md)** | The actual failure signature captured on stock CrossOver |
| **[Stage 1 Protector Fault](project-information/12-stage1-protector-fault.md)** | How the VMProtect/TenProtect fault was diagnosed and fixed |
| **[Linux vs macOS Comparison](project-information/11-linux-vs-macos-comparison.md)** | Why dw-proton patches were necessary but not sufficient on macOS |

---

## 🖥️ Hardware Requirements & Performance

| Mac Tier | Configuration | Expected FPS |
|----------|---------------|--------------|
| **M4 Pro / M3 Pro / M4 Max** (24 GB+) | Max Settings, DXMT + `-force-d3d11` + TAAU | **~120 FPS** |
| **M3 (base, 8-core)** — 14" MBP, 24 GB | Custom, cap 60 FPS, 1080p-class | ~45–60 FPS |
| **Base M1/M2/M3/M4** (16 GB) | Medium/Low, DXMT + TAAU | ~45–60 FPS |
| **MacBook Air** (any chip) | ❌ **Not recommended** — no active cooling | — |

> **Key insight**: Performance is **CPU + RAM bound**, not GPU bound. Unified memory means GPU allocations (5–6 GB) share the same pool as system RAM. Quit background apps (browsers, Discord, etc.) before playing.

---

## 📦 Installation Methods

### Method 1: FineWine Patcher.app (Recommended)

Download the latest release from [GitHub Releases](https://github.com/stoicswe/Endfield_FineWine/releases).

1. **Create Patched Copy…** — Produces a patched CrossOver app with progress window
2. **Automated Setup…** — Full fresh install: creates patched copy, optionally installs GPTK4, creates bottle, launches Gryphline installer

### Method 2: Manual Build & Deploy

```bash

# 1. Clone and build patched Wine (~20-60 min)

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all

# 2. Deploy into a copy of CrossOver 26.3

./scripts/swap-into-crossover.sh

# → Creates /Applications/CrossOver_Endfield_Patch.app

# 3. Create bottle and install game

./scripts/create-bottle.sh

# Then install Gryphline launcher via CrossOver GUI

# 4. Launch the game (NOT the stock CrossOver app)

open /Applications/CrossOver_Endfield_Patch.app
./scripts/launch-endfield.sh
```html

> **Critical**: Patch CrossOver **first**, then create the bottle. CrossOver stamps launchers with the creating app's bundle ID — bottles made in stock CrossOver will keep opening stock CrossOver.

---

## 🔧 Key Technical Innovations

### Two Novel Rosetta 2 Bug Fixes

1. **Multi-byte NOP (`0F 1F`) fault skip** — VMProtect emits thousands of these; Rosetta incorrectly faults on them. Fixed by decoding instruction length and advancing `RIP`.
2. **Privileged instruction (`mov cr3`) mis-classification** — ACE's anti-VM probe reads `CR3`; Rosetta raises invalid-opcode instead of `#GP`. Fixed by delivering `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

### Anti-Cheat Port (from dw-proton)

- **17 `ntoskrnl.exe` kernel backports** — Guarded mutexes, process/thread metadata, token/security, bug check callbacks, memory tracking
- **`KiUser*Dispatcher` int3 spoof** — Defeats tpshell's dispatcher hooking probe
- **QPC-based `NtDelayExecution`** — High-resolution timing loops for ACE's timing checks

### Surgical Module Swap

Only **3 core modules** are replaced in CrossOver:
| Module | Responsibility |
|--------|----------------|
| `ntdll.so` | Rosetta signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, fonts, TLS) remain stock CodeWeavers binaries. The `LC_RPATH` is patched into `ntdll.so` so `cxcompatdb.so` can load D3DMetal correctly.

---

## 📊 Graphics Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---------|------|-----------|-------------|-------------|-------|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended** — smooth, fast, GPTK4 synergy |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but lower FPS than DXMT |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation, EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` |

> **DLSS on DXMT**: CrossOver 26.3's bundled DXMT 0.80 has an NGX bug causing black screen. Use **TAAU** or **AMD FSR3** until the fix from [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) is included.

---

## 📄 License & Credits

### Licensing

- **Scripts (`scripts/`) and documentation (`docs/`, README)**: [MIT](LICENSE)
- **Patches (`patches/`)**: **LGPL-2.1-or-later** (modifications to Wine) — see [patches/README.md](patches/README.md)
- **Built artifacts** (FineWine Patcher.app): Bundle patched Wine modules (LGPL-2.1-or-later) and MoltenVK (Apache-2.0)

### Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — Linux ACE/Endfield patches (stage 2 basis)
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** & **[Wine](https://www.winehq.org/)** — Foundation
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — Vulkan-on-Metal (Apache-2.0)
- **WineHQ Bug 45083** reporters — Prior art on Rosetta VMProtect problem

---

## 🤝 Contributing

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs worth reporting to **CodeWeavers** (reference Bug 45083). PRs welcome for:
- Build/deploy script improvements
- Packaging (e.g., CXPatcher-style overlay)
- Testing on more chips/macOS versions

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

## ⚠️ Disclaimer

> These patches for CrossOver are provided **as-is**. While they allow Endfield's anti-cheat to operate on macOS like it does on Windows, **it is your choice to use this tool and you therefore take on the risks associated with that**. This project is not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## 📚 Full Documentation Index

| Category | Documents |
|----------|-----------|
| **User Guides** | [Installation](installation.md) · [Graphics & Performance](graphics-performance.md) · [Troubleshooting](troubleshooting.md) · [16 GB Macs](14-performance-on-16gb-macs.md) |
| **Technical** | [Architecture](technical.md) · [Working Solution](project-information/13-working-solution.md) · [ACE-CORE Regression](project-information/14-ace-core-regression.md) |
| **Research** | [Milestone 1](project-information/10-milestone-1-results.md) · [Stage 1 Fault](project-information/12-stage1-protector-fault.md) · [Linux vs macOS](project-information/11-linux-vs-macos-comparison.md) |
| **Subsystems** | [ACE Analysis](project-information/01-ace-anticheat-and-endfield.md) · [dw-proton Patches](project-information/02-dwproton-ace-patches.md) · [CrossOver Architecture](project-information/03-crossover-wine-architecture.md) · [Building Wine](project-information/04-building-crossover-wine.md) · [Swapping Modules](project-information/05-swapping-into-crossover.md) · [Graphics/GPTK](project-information/06-graphics-and-gptk.md) · [Rosetta Spoofing](project-information/07-rosetta-and-windows-spoofing.md) |
| **Modding Research** | [XXMI/EFMI Overview](../mod-injection/README.md) · [Mod Loading](mod-injection/01-xxmi-efmi-mod-loading.md) · [DLL Loading](mod-injection/02-wine-dll-loading-and-mod-dlls.md) · [Backend Landscape](mod-injection/03-crossover-backend-landscape.md) · [Experiment Plan](mod-injection/06-experiment-plan.md) · [Load Ordering](mod-injection/07-load-ordering-and-chaining.md) · [Patcher Integration](mod-injection/08-patcher-integration-plan.md) |

---

*Last updated: 2026-09-23 | Tested on M4 Pro (24 GB, macOS 27.0, CrossOver 26.3) · M3 (macOS 26.5) · M4 16 GB*
