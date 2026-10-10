# Endfield_FineWine — Arknights: Endfield on Apple Silicon

> **⚠️ Important Disclaimer:** These patches for CrossOver are provided as-is. While the patches allow the Endfield anti-cheat to operate on macOS like it does on Windows, it is your choice to use this tool and you therefore take on the risks associated with that. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](https://github.com/stoicswe/Endfield_FineWine/blob/main/LICENSE)).

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

[![Watch on YouTube](https://github.com/stoicswe/Endfield_FineWine/raw/main/docs/screenshot_2026.09.28.png)](https://www.youtube.com/watch?v=baokvOArBKc)

---

## What Is This?

**Endfield_FineWine** enables running **Arknights: Endfield** on Apple Silicon Macs (M-series chips) through a **custom-patched CrossOver Wine** build. This project provides the necessary compatibility edits to bring Arknights: Endfield to a near-native macOS gaming experience.

### Key Achievements

- ✅ **First known working setup** for Endfield on macOS via CrossOver
- ✅ **VMProtect/TenProtect armor** (`EndfieldBase.dll`) executes correctly
- ✅ **ACE Anti-Cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys`) fully passes
- ✅ **Graphics rendering** through Apple's D3DMetal/DXMT at **120 FPS on Max settings** (M4 Pro, 24 GB)
- ✅ **Full engineering write-up** of how the solution was discovered

### What This Is NOT

| ❌ Not This | ✅ What It Actually Is |
|------------|------------------------|
| A bypass of anti-cheat | Compatibility patches allowing ACE to run unmodified |
| Modified game logic | CrossOver Wine patches + deployment scripts + documentation |
| DRM circumvention | Same category as Valve's Proton on Linux |
| Redistribution of CrossOver/Wine/Game | You bring your own licensed copies |
| Affiliated with Gryphline/Hypergryph/Tencent/CodeWeavers/Apple | Independent compatibility research |

---

## Quick Start

### Option 1: FineWine Patcher.app (Recommended)

Use the latest available release patcher from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

The patcher can also install **Apple's GPTK4 / D3DMetal** if you mount the *"Evaluation environment for Windows games …"* DMG first — it is never bundled or redistributed, only read from the copy you supply.

### Option 2: Manual Build & Installation

```bash

# 1. Clone and build the patched Wine

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all          # ~20-60 min on Apple Silicon

# 2. Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh     # Creates /Applications/CrossOver_Endfield_Patch.app

# 3. Create the game bottle

./scripts/create-bottle.sh           # "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

# 4. Install the game via Gryphline launcher in the bottle

# (Use CrossOver_Endfield_Patch.app → Install Application)

# 5. Run the game

open /Applications/CrossOver_Endfield_Patch.app

# In the launcher: dropdown next to Start → "Launch with DirectX 11"

```html

> **Full detailed instructions:** [Installation Guide](installation.md)

---

## Hardware Requirements & Performance

### Minimum Requirements

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series) — **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically, licensed from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk Space** | ~5 GB for build tree |
| **RAM** | 16 GB minimum, **24 GB+ highly recommended** |

### Real-World Performance (M4 Pro, 24 GB, macOS 27.0)

| Configuration | Expected FPS | RAM Usage |
|---------------|--------------|-----------|
| **Max Settings, DXMT + `-force-d3d11` + GPTK4** | **~120 FPS** | ~8–12 GB |
| Medium, D3DMetal fallback | ~60 FPS | ~16 GB |
| Base M1/M2/M3/M4 (16 GB), DXMT + GPTK4 | ~45–60 FPS | ~12–14 GB |
| **MacBook Air (any chip)** | ❌ **Not recommended** | — |

> [!IMPORTANT]
> **Apple Game Porting Toolkit v4 (GPTK4) is highly recommended.** The 120 FPS benchmark and ~50% RAM reduction were achieved with GPTK4. Without it, expect severe stuttering and lower framerates.
>
> **⚠️ Do NOT enable NVIDIA DLSS** in graphics settings — it causes a black screen under DXMT. Use **TAAU** or **AMD FSR3** for upscaling.
>
> **⚠️ MacBook Air is OFF-LIMITS** — no active cooling causes severe thermal throttling.

**Full performance breakdown:** [Performance Guide](performance.md) | [16 GB Mac Analysis](14-performance-on-16gb-macs.md)

---

## Technical Architecture

### The Three Layers That Blocked Endfield

1. **VMProtect / TenProtect** (`EndfieldBase.dll`) — protector/anti-tamper layer
2. **ACE Anti-Cheat** (`ACE-BASE.sys` kernel driver + user-mode components)
3. **Graphics Translation** (Unity IL2CPP rendering via DirectX/Vulkan → Metal)

### The Solution: Two Novel Rosetta 2 Fixes + dw-proton Port

| Fix | Location | Purpose |
|-----|----------|---------|
| **Rosetta Fix 1** | `signal_x86_64.c` | Skip multi-byte `0F 1F` NOP faults from VMProtect |
| **Rosetta Fix 2** | `signal_x86_64.c` | Deliver `EXCEPTION_PRIV_INSTRUCTION` for `mov cr3` (ACE anti-VM probe) |
| **dw-proton Port** | `ntoskrnl.exe`, `kernel32.dll`, `ntdll.so` | 17 kernel backports, `KiUser*Dispatcher` int3 spoof, QPC timing |

### Surgical Module Swap

Instead of replacing all of CrossOver, only **3 core modules** are swapped:

| Module | Contains |
|--------|----------|
| `ntdll.so` | Rosetta signal fixes + QPC timing |
| `kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, fonts, TLS) remain stock CodeWeavers binaries.

**Deep dive:** [Technical Architecture](technical.md) | [Research Docs Index](README.md#subsystem-research--engineering-reference)

---

## Graphics & Rendering

### Required Configuration

| Setting | Value |
|---------|-------|
| **Game Renderer** | **DirectX 11** (via `-force-d3d11` or launcher "Launch with DirectX 11") |
| **CrossOver Backend** | **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) |
| **GPTK** | **v4 (highly recommended)** |
| **Upscaling** | **TAAU** or **AMD FSR3** (NOT NVIDIA DLSS) |

### Why DirectX 11 + DXMT?

- Endfield defaults to Vulkan/DX12 — both fail under CrossOver 26.3
- DX12 → `vkd3d` can't compile game's DXIL/SM6 shaders
- Vulkan needs newer MoltenVK than CrossOver ships
- **DX11 uses mature D3DMetal/DXMT path** and renders correctly

**Graphics details:** [Graphics & Performance](graphics-performance.md)

---

## Documentation Index

### User Guides

| Document | Description |
|----------|-------------|
| [Installation Guide](installation.md) | Complete build, deploy, bottle creation, and launch instructions |
| [Graphics & Performance](graphics-performance.md) | Backend selection, GPTK4 installation, upscaling options |
| [Troubleshooting](troubleshooting.md) | Common failures and fixes (damaged bundle, white screen, error 1114, etc.) |
| [16 GB Mac Performance](14-performance-on-16gb-macs.md) | Measured memory/CPU/GPU behavior, memory-pressure freeze, optimal settings |

### Technical Deep Dives

| Document | Description |
|----------|-------------|
| [Working Solution](13-working-solution.md) | The two Rosetta fixes, full patch set, deploy process, lessons learned |
| [Technical Architecture](technical.md) | Comprehensive under-the-hood explanation with diagrams |
| [Milestone 1 Results](10-milestone-1-results.md) | Actual failure signature captured on stock CrossOver |
| [Stage 1 Protector Fault](12-stage1-protector-fault.md) | Root cause analysis of the `EndfieldBase.dll` fault |
| [Linux vs macOS Comparison](11-linux-vs-macos-comparison.md) | Why dw-proton patches were necessary but not sufficient |

### Subsystem Research

| Document | Description |
|----------|-------------|
| [ACE Anti-Cheat Analysis](01-ace-anticheat-and-endfield.md) | What ACE is, how Endfield ships it, what makes it launch under Wine |
| [dw-proton Patches Inventory](02-dwproton-ace-patches.md) | Patch-level inventory: exact files, functions, code shape |
| [CrossOver Wine Architecture](03-crossover-wine-architecture.md) | `win32on64`, Rosetta 2, bundle layout, arm64 transition |
| [Building CrossOver Wine](04-building-crossover-wine.md) | Toolchain, dependencies, configure flags, build process |
| [Swapping into CrossOver](05-swapping-into-crossover.md) | CXPatcher mechanism, code-signing, SIP, quarantine |
| [Graphics & GPTK Overview](06-graphics-and-gptk.md) | GPTK4/D3DMetal/DXMT/DXVK, Endfield's engine, backend keys |
| [Rosetta & Windows Spoofing](07-rosetta-and-windows-spoofing.md) | Rosetta 2 detection surface, Wine-hiding, OS spoofing levers |

### Modding Research (Experimental)

| Document | Description |
|----------|-------------|
| [Mod Injection Research](../mod-injection/README.md) | XXMI Launcher/EFMI mod loading, Wine DLL loading, chain ordering |
| [Integration Plan](../mod-injection/08-patcher-integration-plan.md) | Adding mod-chain support to patching tools (implemented 2026-09-21) |

---

## License

| Component | License |
|-----------|---------|
| **Scripts (`scripts/`)** and **Documentation (`docs/`, README)** | [MIT](https://github.com/stoicswe/Endfield_FineWine/blob/main/LICENSE) |
| **Patches (`patches/`)** | **LGPL-2.1-or-later** (modifications to Wine) |
| **Stage 2 patches (`patches/stage2-dwproton/`)** | Retain upstream **dw-proton (Dawn Winery)** authors' rights |
| **Built artifacts (Patcher.app)** | Bundle patched Wine modules (**LGPL-2.1-or-later**) and MoltenVK (**Apache-2.0**) |

> This repository's **source** does not include Wine, CrossOver, Apple's GPTK, or the game. Get each from their own sources under their own licenses.

---

## Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — Linux ACE/Endfield patches that Stage 2 ports
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and **[Wine](https://www.winehq.org/)** — Foundation this builds on
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — Vulkan-on-Metal layer (Apache-2.0)
- **WineHQ Bug 45083** reporters — Prior art framing the Rosetta VMProtect problem

---

## Contributing / Upstreaming

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs worth reporting to **CodeWeavers** (with Bug 45083 as reference).

PRs to improve build/deploy scripts, packaging (e.g., CXPatcher-style overlay), and testing on more chips/macOS versions are welcome — see [CONTRIBUTING.md](https://github.com/stoicswe/Endfield_FineWine/blob/main/CONTRIBUTING.md).

---

## Support & Community

- **Issues:** [GitHub Issues](https://github.com/stoicswe/Endfield_FineWine/issues)
- **Discussions:** [GitHub Discussions](https://github.com/stoicswe/Endfield_FineWine/discussions)
- **Latest Releases:** [Releases Page](https://github.com/stoicswe/Endfield_FineWine/releases)

---

*Last updated: 2026-09-23 | Tested on M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0)*
