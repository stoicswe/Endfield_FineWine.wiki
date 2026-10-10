# Endfield_FineWine — Overview

> **Run Arknights: Endfield on Apple Silicon Macs through a custom-patched CrossOver Wine.**  
> This project provides the compatibility patches, build scripts, and documentation needed to bring Arknights: Endfield to a near-native macOS gaming experience on Apple Silicon.

---

## 🎯 What This Project Is

| Aspect | Details |
|--------|---------|
| **Goal** | Enable Arknights: Endfield to run on macOS (Apple Silicon) via CrossOver |
| **Approach** | Patch CrossOver's Wine (LGPL) to fix Rosetta 2 bugs and implement missing `ntoskrnl.exe` functions required by the ACE anti-cheat |
| **Result** | Game launches, passes anti-cheat, renders via D3DMetal/DXMT, reaches login screen and gameplay |
| **Status** | ✅ **Working** — verified on M4 Pro (24 GB), M3, M4 (16 GB) — macOS 26.5/27.0, CrossOver 26.3 |

> ⚠️ **Important Disclaimer**  
> These patches are provided as-is. While they allow the Endfield anti-cheat to operate on macOS like it does on Windows, **you assume all risks** associated with running the game in an unsupported configuration. This may violate the game's Terms of Service. See [LICENSE](../LICENSE).

---

## 🚫 What This Project Is NOT

- ❌ **Not an anti-cheat bypass** — ACE runs fully and unimpeded; we only fix Wine so ACE's checks pass
- ❌ **Not a game crack or DRM circumvention** — you must own the game and use the official Gryphline launcher
- ❌ **Not a CrossOver replacement** — you need a licensed CrossOver 26.3 installation
- ❌ **Not affiliated** with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple
- ❌ **No in-game advantage** — purely compatibility work (same category as Valve's Proton on Linux)

---

## ⚡ Quick Start

### Option 1: FineWine Patcher.app (Easiest)

Download the latest release from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases). The patcher:
- Creates a patched copy of CrossOver (`CrossOver_Endfield_Patch.app`)
- Optionally installs Apple's GPTK4/D3DMetal from a DMG you provide
- Handles code-signing and bundle sealing automatically

### Option 2: Manual Build & Deploy

```bash

# 1. Clone and build the patched Wine

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all          # ~20–60 min on Apple Silicon

# 2. Deploy into a copy of CrossOver 26.3

./scripts/swap-into-crossover.sh     # Creates /Applications/CrossOver_Endfield_Patch.app

# 3. Create the game bottle

./scripts/create-bottle.sh           # "Arknights Endfield" (Win11, D3DMetal + DLSS + MSync)

# 4. Install the game via Gryphline launcher inside the bottle

# (use CrossOver_Endfield_Patch.app → Install Application)

# 5. Launch the game

# • From Gryphline launcher: dropdown next to Start → "Launch with DirectX 11"

# • Or directly: ./scripts/launch-endfield.sh

```html

> 📖 **Full installation guide:** [docs/installation.md](docs/installation.md)

---

## 🖥️ Hardware Requirements & Performance

| Requirement | Specification |
|-------------|---------------|
| **Mac** | Apple Silicon (M-series) — **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 26.5 / 27.0 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** (licensed, from [codeweavers.com](https://www.codeweavers.com/crossover)) |
| **RAM** | 16 GB minimum, **24 GB+ highly recommended** |
| **Cooling** | **Active cooling required** — MacBook Air is **not supported** |

### Real-World Performance (M4 Pro, 24 GB, macOS 27.0, CrossOver 26.3)

| Configuration | FPS (Max Settings) | RAM Usage |
|---------------|-------------------|-----------|
| **DXMT + `-force-d3d11` + GPTK4** ⭐ | **~120 FPS** | ~8–12 GB |
| D3DMetal (stock) | ~60 FPS | ~16 GB |
| DXVK + MoltenVK | Lower, experimental | ~8–10 GB |

> ⚠️ **Critical:** Do **NOT** enable NVIDIA DLSS in-game — it causes a black screen under DXMT. Use **TAAU** or **AMD FSR3** for upscaling.
>
> 📊 **Full performance breakdown:** [docs/performance.md](docs/performance.md) | [docs/14-performance-on-16gb-macs.md](docs/14-performance-on-16gb-macs.md)

---

## 🔧 Technical Architecture (How It Works)

Arknights: Endfield was rated *"Installs, Will Not Run"* on macOS due to three blockers:

```mermaid
flowchart LR
    A[VMProtect/TenProtect<br/>Armor Layer] --> B[ACE Anti-Cheat<br/>Kernel + User Mode]
    B --> C[Graphics Pipeline<br/>Unity IL2CPP → D3D11/12/Vulkan]
    
    A -->|Fixed by| D[Rosetta Fix 1:<br/>0F 1F NOP Skip]
    A -->|Fixed by| E[Rosetta Fix 2:<br/>mov cr3 → PRIV_INSTR]
    B -->|Fixed by| F[dw-proton Port:<br/>17 ntoskrnl backports]
    B -->|Fixed by| G[KiUser*Dispatcher<br/>int3 Spoof]
    B -->|Fixed by| H[NtDelayExecution<br/>QPC Timing]
    C -->|Works via| I[DXMT + -force-d3d11<br/>+ GPTK4 Recommended]
```html

### The Two Novel Rosetta 2 Fixes (Stage 1)

Both fixes live in `dlls/ntdll/unix/signal_x86_64.c`:

1. **Multi-byte NOP (`0F 1F`) fault** — VMProtect emits thousands of `0F 1F` NOPs; Rosetta 2 incorrectly raises `EXC_BAD_INSTRUCTION`. Fix: decode instruction length and skip it.
2. **Privileged `mov cr3` mis-classification** — ACE's anti-VM probe reads `CR3`; Rosetta delivers invalid-opcode instead of `#GP`. Fix: detect privileged instructions via `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION`.

### The Anti-Cheat Port (Stage 2 — from dw-proton)

- **17 `ntoskrnl.exe` kernel backports** — `KeAcquireGuardedMutex`, `PsGetProcessSessionId`, `PsGetProcessImageFileName`, etc.
- **`KiUser*Dispatcher` int3 spoof** — defeats tpshell's dispatcher hook detection
- **`NtDelayExecution` via QPC** — high-resolution timing for ACE's sensitivity checks

### Surgical Module Swap

Only **3 Wine modules** are swapped into CrossOver; everything else (graphics, audio, fonts, TLS) stays stock:

| Module | Contains |
|--------|----------|
| `lib/wine/x86_64-unix/ntdll.so` | Rosetta fixes + QPC timing |
| `lib/wine/x86_64-windows/kernel32.dll` | int3 dispatcher spoof |
| `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 kernel backports |

> 📖 **Deep technical dive:** [docs/technical.md](docs/technical.md) | [project-information/13-working-solution.md](project-information/13-working-solution.md)

---

## 📚 Documentation Index

### User Guides (Start Here)

| Document | Description |
|----------|-------------|
| [Installation Guide](docs/installation.md) | Complete step-by-step: build, deploy, bottle creation, game install, launch |
| [Graphics & Performance](docs/graphics-performance.md) | Backend selection (D3DMetal/DXMT/DXVK), GPTK4 install, upscaling options |
| [Troubleshooting](docs/troubleshooting.md) | Common failures: damaged bundle, white screen, error 1114, ACE errors, Vulkan issues |
| [16 GB Mac Performance](docs/14-performance-on-16gb-macs.md) | Measured memory/CPU/GPU behavior, memory-pressure freeze, optimized settings |

### Technical Reference

| Document | Description |
|----------|-------------|
| [Technical Architecture](docs/technical.md) | Full under-the-hood: Rosetta fixes, anti-cheat port, module swap, graphics pipeline |
| [Working Solution](project-information/13-working-solution.md) | The complete story: patches, deploy, graphics lessons, rpath fix |
| [Milestone 1 Results](project-information/10-milestone-1-results.md) | Actual failure signature captured on stock CrossOver |
| [Stage 1 Protector Fault](project-information/12-stage1-protector-fault.md) | Root cause analysis: Rosetta rejects plain NOP |
| [Linux vs macOS Comparison](project-information/11-linux-vs-macos-comparison.md) | Why dw-proton patches were necessary but not sufficient |

### Subsystem Research

| Area | Documents |
|------|-----------|
| **ACE Anti-Cheat** | [01-ace-anticheat-and-endfield.md](project-information/01-ace-anticheat-and-endfield.md) • [02-dwproton-ace-patches.md](project-information/02-dwproton-ace-patches.md) |
| **CrossOver Wine Architecture** | [03-crossover-wine-architecture.md](project-information/03-crossover-wine-architecture.md) • [04-building-crossover-wine.md](project-information/04-building-crossover-wine.md) |
| **Swapping & Code-Signing** | [05-swapping-into-crossover.md](project-information/05-swapping-into-crossover.md) |
| **Graphics Stack (GPTK/DXMT/DXVK)** | [06-graphics-and-gptk.md](project-information/06-graphics-and-gptk.md) |
| **Rosetta 2 & Spoofing** | [07-rosetta-and-windows-spoofing.md](project-information/07-rosetta-and-windows-spoofing.md) |
| **Mod Injection (XXMI/EFMI)** | [mod-injection/README.md](mod-injection/README.md) • [07-load-ordering-and-chaining.md](mod-injection/07-load-ordering-and-chaining.md) • [08-patcher-integration-plan.md](mod-injection/08-patcher-integration-plan.md) |

### Project Components

| Component | Description |
|-----------|-------------|
| [patches/README.md](../patches/README.md) | Patch inventory, licensing (LGPL-2.1-or-later), dw-proton provenance |
| [scripts/README.md](../scripts/README.md) | All build/deploy/bottle/launch/capture scripts |
| [patcher-app/README.md](../patcher-app/README.md) | FineWine Patcher.app (SwiftPM GUI), source offer for LGPL binaries |
| [.github/workflows/](../.github/workflows/) | CI: Wine builds, nightly, wiki generation |

---

## 📜 License Summary

| Component | License |
|-----------|---------|
| **Scripts (`scripts/`)** | MIT |
| **Documentation (`docs/`, `project-information/`, `mod-injection/`, README)** | MIT |
| **Wine Patches (`patches/`)** | **LGPL-2.1-or-later** (Wine's license — cannot be relicensed to MIT) |
| **dw-proton patches (`patches/stage2-dwproton/`)** | Retain upstream authors' rights |
| **Built Patcher.app** | Bundles patched Wine (LGPL-2.1-or-later) + MoltenVK (Apache-2.0) — [source offer](patcher-app/README.md) |

> CrossOver, Apple GPTK, and the game are **not included** — you obtain them from their respective sources under their own licenses.

---

## 🙏 Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — Linux ACE/Endfield patches (stage 2)
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** & **[Wine](https://www.winehq.org/)** — Foundation
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — Vulkan-on-Metal (Apache-2.0)
- **WineHQ Bug 45083** reporters — Prior art on Rosetta + VMProtect

---

## 🤝 Contributing

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs worth reporting to **CodeWeavers** (reference Bug 45083). Contributions welcome for:

- Build/deploy script improvements
- Packaging (CXPatcher-style overlay)
- Testing on more Apple Silicon chips / macOS versions
- Documentation improvements

See [CONTRIBUTING.md](../CONTRIBUTING.md) for details.

---

## ⚠️ Final Reminders

1. **Use `CrossOver_Endfield_Patch.app`** — not the stock CrossOver app
2. **Launch with DirectX 11** — dropdown in Gryphline launcher or `-force-d3d11` flag
3. **No NVIDIA DLSS** — use TAAU or AMD FSR3
4. **GPTK4 highly recommended** — 120 FPS / 50% RAM reduction vs stock D3DMetal
5. **Active cooling required** — MacBook Air will thermal-throttle severely
6. **Game updates may reset renderer** — re-select DirectX 11 if white screen returns

---

## 🔗 Quick Links

| Link | Description |
|------|-------------|
| [GitHub Repository](https://github.com/stoicswe/Endfield_FineWine) | Source code, issues, releases |
| [Releases Page](https://github.com/stoicswe/Endfield_FineWine/releases) | FineWine Patcher.app downloads |
| [CrossOver Download](https://www.codeweavers.com/crossover) | Licensed CrossOver 26.3 |
| [Apple GPTK Download](https://developer.apple.com/games/game-porting-toolkit/) | Game Porting Toolkit 4 (optional) |
| [Endfield Official Site](https://endfield.gryphline.com) | Game download & info |
