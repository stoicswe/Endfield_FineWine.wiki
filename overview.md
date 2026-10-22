# Endfield_FineWine — Overview

> **Run Arknights: Endfield on Apple Silicon Macs through a custom-patched CrossOver Wine.**

This project provides the necessary compatibility patches to bring **Arknights: Endfield** to a near-native macOS gaming experience on Apple Silicon (M-series) Macs. It achieves this by patching CrossOver's Wine to handle the game's VMProtect/TenProtect armor, the **ACE anti-cheat**, and rendering translation to Apple's **D3DMetal** and **DXMT** backends.

---

## 🎯 What This Project Is

| Aspect | Description |
|--------|-------------|
| **Core deliverable** | A set of **patches to CrossOver's Wine** (LGPL), plus **build/deploy scripts** and **documentation** |
| **What it enables** | Arknights: Endfield launches, passes ACE anti-cheat, renders via D3DMetal/DXMT, reaches login & gameplay |
| **What it does NOT do** | ❌ Bypass anti-cheat · ❌ Modify game logic · ❌ Circumvent DRM · ❌ Redistribute CrossOver, Wine, GPTK, or the game |
| **License** | Scripts & docs: **MIT** · Wine patches: **LGPL-2.1-or-later** (Wine's license) · MoltenVK: **Apache-2.0** |

> ⚠️ **Important**: Running the game in an unsupported configuration may violate its Terms of Service. This risk is yours. See [LICENSE](../LICENSE) and the [README scope note](../README.md#scope--ethics).

---

## 🖥️ Supported Hardware & Performance Snapshot

| Mac Tier | Configuration | Expected FPS | Notes |
|----------|---------------|--------------|-------|
| **M4 Pro / M3 Pro / M4 Max** (24 GB+) | Max Settings, DXMT + `-force-d3d11` + TAAU | **~120 FPS** | Reference platform |
| **M3 / M4 Base** (24 GB) | Custom, 1080p-class, cap 60 FPS | ~45–60 FPS | GPU becomes co-bottleneck |
| **16 GB Unified Memory** (any M-chip) | Low/Medium, DXMT + TAAU | ~45–60 FPS | **Memory is the limit** — see [16 GB guide](docs/14-performance-on-16gb-macs.md) |
| **MacBook Air** (any chip) | ❌ **Not supported** | — | No active cooling → thermal throttling |

> **Key insight**: Performance is **CPU + RAM bound**, not GPU bound. Unified memory means the game's 5–6 GB GPU allocations share the same pool as system RAM. Quit background apps (browsers, Discord, etc.) before playing.

---

## 🚀 Quick Start Options

### Option 1: FineWine Patcher.app (Recommended — GUI)

Download the latest release from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

- **Create Patched Copy…** → builds a patched `CrossOver_Endfield_Patch.app`
- **Automated Setup…** → full fresh install: patches CrossOver, optionally installs GPTK4, creates bottle, launches Gryphline installer

### Option 2: Manual Build & Deploy (CLI)

```bash

# 1. Clone & build patched Wine (~20–60 min)

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all

# 2. Deploy into a copy of CrossOver 26.3

./scripts/swap-into-crossover.sh

# → creates /Applications/CrossOver_Endfield_Patch.app

# 3. Create bottle & install game

./scripts/create-bottle.sh

# Then install Gryphline launcher via CrossOver GUI

# 4. Launch the game (NOT the stock CrossOver.app)

./scripts/launch-endfield.sh
```html

> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the launcher **from the patched app**. CrossOver stamps every launcher with the creating app's bundle ID.

---

## 📚 Documentation Index

### User Guides (Start Here)

| Guide | Description |
|-------|-------------|
| **[Installation & Setup](docs/installation.md)** | Full requirements, building, deploying, bottle creation, game install, launch commands, debug logging |
| **[Graphics & Performance](docs/graphics-performance.md)** | Backend selection (D3DMetal/DXMT/DXVK), GPTK4 upgrade, DX11 vs Vulkan, DLSS/TAAU/FSR3 |
| **[Troubleshooting](docs/troubleshooting.md)** | Common failures: damaged bundle, white screen, error 1114, launcher crashes, ACE errors |
| **[16 GB Mac Performance](docs/14-performance-on-16gb-macs.md)** | Measured memory/CPU/GPU behaviour, memory-pressure freeze, settings that play well |

### Technical Deep Dives

| Document | Covers |
|----------|--------|
| **[Working Solution](docs/13-working-solution.md)** | The two Rosetta fixes, full patch set, deploy process, graphics lessons learned |
| **[Technical Architecture](docs/technical.md)** | Rosetta 2 bug fixes, ACE port from dw-proton, surgical module swap, graphics pipeline |
| **[ACE-CORE Regression](docs/14-ace-core-regression.md)** | Oct 2026 driver update analysis, `DriverInit` return-address fix, `lsass.exe` stub |
| **[Launcher QtWebEngine Crash](docs/15-launcher-qtwebengine-crash.md)** | Unresolved Chromium renderer crash under Wine; workaround: direct `wine` launch |

### Engineering Reference (Research Archive)

| Document | Covers |
|----------|--------|
| [01 - ACE Anti-Cheat & Endfield](docs/01-ace-anticheat-and-endfield.md) | ACE architecture, kernel driver, user-mode, what makes it launch |
| [02 - dw-proton ACE Patches](docs/02-dwproton-ace-patches.md) | Patch-level inventory: int3 hack, em-backports, NtDelayExecution QPC |
| [03 - CrossOver Wine Architecture](docs/03-crossover-wine-architecture.md) | win32on64, Rosetta 2, arm64 transition, bundle layout |
| [04 - Building CrossOver Wine](docs/04-building-crossover-wine.md) | Toolchain, dependencies, configure flags, 64-bit-only build |
| [05 - Swapping into CrossOver](docs/05-swapping-into-crossover.md) | CXPatcher mechanism, code-signing, SIP, quarantine, verified recipe |
| [06 - Graphics & GPTK](docs/06-graphics-and-gptk.md) | GPTK4/D3DMetal/DXMT/DXVK, Endfield's Unity IL2CPP engine, backend keys |
| [07 - Rosetta & Windows Spoofing](docs/07-rosetta-and-windows-spoofing.md) | Rosetta detection surface, HideWineExports, OS version spoofing |
| [10 - Milestone 1 Results](docs/10-milestone-1-results.md) | Real failure signature captured on stock CrossOver |
| [11 - Linux vs macOS Comparison](docs/11-linux-vs-macos-comparison.md) | Why dw-proton patches are necessary-but-not-sufficient on macOS |
| [12 - Stage 1 Protector Fault](docs/12-stage1-protector-fault.md) | VMProtect/TenProtect `0F 1F` NOP fault, Rosetta mis-classification of `mov cr3` |

### Mod Injection Research (Separate Sub-package)

| Document | Covers |
|----------|--------|
| [Mod Injection Overview](mod-injection/README.md) | XXMI/EFMI research status, baseline, document index |
| [01 - XXMI/EFMI Mod Loading](mod-injection/01-xxmi-efmi-mod-loading.md) | How the mod platform injects `d3d11.dll`, launch sequence, `-force-d3d11` |
| [02 - Wine DLL Loading](mod-injection/02-wine-dll-loading-and-mod-dlls.md) | Builtin vs native, WineHQ bug 43727, Wine 11.6 heuristic |
| [03 - CrossOver Backend Landscape](mod-injection/03-crossover-backend-landscape.md) | Four D3D11 implementations in CrossOver, why D3DMetal is awkward for hooks |
| [07 - Load Ordering & Chaining](mod-injection/07-load-ordering-and-chaining.md) | **The answer**: `[System] proxy_d3d11` forces mod→backend chain, no Wine patch needed |
| [08 - Patcher Integration Plan](mod-injection/08-patcher-integration-plan.md) | ✅ Implemented: `scripts/swap-into-crossover.sh --mod-chain` + `ModChain.swift` in Patcher.app |

---

## 🔧 Key Technical Achievements

### Two Novel Rosetta 2 Bug Fixes

1. **Multi-byte NOP (`0F 1F`) fault** — VMProtect emits these pervasively; Rosetta raises illegal-instruction faults. Fixed by decoding instruction length and advancing `RIP`.
2. **Privileged instruction (`mov cr3`) mis-classification** — ACE reads CR3 as anti-VM probe; Rosetta delivers invalid-opcode instead of `#GP`. Fixed by delivering `EXCEPTION_PRIV_INSTRUCTION` via Wine's `is_privileged_instr()`.

### Anti-Cheat Compatibility (Ported from dw-proton)

- **17 `ntoskrnl.exe` kernel backports** — guarded mutex, process/thread metadata, token/security, bug check callbacks, memory tracking
- **`KiUser*Dispatcher` int3 spoof** — defeats tpshell's dispatcher hook detection
- **`NtDelayExecution` via QPC** — high-resolution timing loops for ACE's timing checks
- **ACE-CORE (Oct 2026) support** — `DriverInit` return-address kernel-bit fix + `lsass.exe` stub

### Surgical Module Swap Architecture

Only **3 core modules** swapped into CrossOver; everything else (graphics, audio, fonts, TLS) stays stock:
| Module | Contains |
|--------|----------|
| `ntdll.so` | Rosetta fixes, QPC timing |
| `kernel32.dll` | int3 dispatcher spoof |
| `ntoskrnl.exe` | 17 kernel backports |

Dynamic linker `LC_RPATH` corrected (`@loader_path/../../../lib64`) so `cxcompatdb.so` loads and D3DMetal initializes.

---

## 🎮 Graphics Pipeline Summary

```python
Endfield.exe (Unity IL2CPP, DirectX 11 via -force-d3d11)
       │
       ▼
DXMT (CrossOver's D3D11→Metal translation layer)  ← Recommended backend
       │
       ▼
Metal Framework / Apple Silicon GPU
```javascript

| Backend | Flag | Mods (EFMI) | Performance | Notes |
|---------|------|-------------|-------------|-------|
| **DXMT** | `-force-d3d11` | ✅ Working | ⭐ Best | **Recommended** — smooth, fast, ~50% less RAM |
| **D3DMetal** | `-force-d3d11` | ✅ Working | 🔶 OK | Functional but slower than DXMT |
| **DXVK** | `-force-d3d11` | ❌ Fails | 🔴 Slow | Shader compilation stutter, EFMI won't load |
| **DirectX 12** | (default) | ❌ N/A | ❌ Broken | `vkd3d` can't compile DXIL → white screen |

> **GPTK4 is optional for DXMT**. It upgrades the separate D3DMetal backend only. DXMT has its own D3D11→Metal implementation.

---

## 📦 Project Structure

```yaml
Endfield_FineWine/
├── patches/                 # Wine patches (LGPL-2.1-or-later)
│   ├── stage1-macos/        # Two Rosetta 2 signal-handling fixes
│   └── stage2-dwproton/     # Ported dw-proton ACE patches (+ ace-core/)
├── scripts/                 # Build, deploy, bottle, launch, capture (MIT)
│   ├── build-wine.sh        # Deps → fetch → patch → configure → build
│   ├── swap-into-crossover.sh  # Module swap + re-seal + mod-chain
│   ├── create-bottle.sh     # Bottle config: Win11, backend, MSync, DLSS
│   └── launch-endfield.sh   # Direct game launch with -force-d3d11
├── patcher-app/             # FineWine Patcher.app (SwiftPM, MIT)
│   └── Sources/FineWinePatcher/
├── docs/                    # All documentation (MIT)
│   ├── *.md                 # User guides + technical deep dives
│   └── mod-injection/       # XXMI/EFMI modding research
├── .github/workflows/       # CI: Wine builds, nightly, wiki generator
└── LICENSE                  # MIT (scripts/docs) + LGPL notice (patches)
```css

---

## 🤝 Contributing & Upstreaming

- **Rosetta signal fixes** are general CrossOver-on-Apple-Silicon bugs — worth reporting to **CodeWeavers** (reference WineHQ Bug 45083)
- PRs welcome for: build/deploy script improvements, packaging (CXPatcher-style overlay), testing on more chips/macOS versions
- See [CONTRIBUTING.md](../CONTRIBUTING.md) for guidelines

---

## 🙏 Credits

| Project | Contribution |
|---------|--------------|
| **[dw-proton / Dawn Winery](https://dawn.wine/)** | Linux ACE/Endfield patches (stage 2 basis) |
| **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** & **[Wine](https://www.winehq.org/)** | Foundation |
| **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** | D3DMetal |
| **[Khronos MoltenVK](https://github.com/KhronosGroup/MoltenVK)** | Vulkan-on-Metal (Apache-2.0) |
| **WineHQ Bug 45083** reporters | Prior art on Rosetta VMProtect problem |

---

## ⚖️ Legal & Ethics

- **Own the game** — this is compatibility work (same category as Valve's Proton on Linux)
- **No in-game advantage**, no modified game logic, no DRM circumvention
- **Running in unsupported config may violate ToS** — that risk is yours
- **Not affiliated** with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple
- Built artifacts bundle patched Wine (LGPL-2.1-or-later) and MoltenVK (Apache-2.0) — see [patcher-app/README.md](../patcher-app/README.md) for corresponding-source offer

---

## 🔗 Quick Links

| Resource | Link |
|----------|------|
| **GitHub Repository** | <https://github.com/stoicswe/Endfield_FineWine> |
| **Releases (Patcher.app)** | <https://github.com/stoicswe/Endfield_FineWine/releases> |
| **CrossOver 26.3 Download** | <https://www.codeweavers.com/crossover> |
| **Apple GPTK Download** | <https://developer.apple.com/games/game-porting-toolkit/> |
| **Arknights: Endfield Official** | <https://endfield.gryphline.com> |
| **Issue Tracker** | <https://github.com/stoicswe/Endfield_FineWine/issues> |
| **Discord (Community)** | <https://discord.gg/endfield-finewine> |

---

*Last updated: 2026-10-15 · Tested on M4 Pro / macOS 27.0 / CrossOver 26.3*
