# Executive Summary

> **Project History** — This document provides the high-level overview of the Endfield_FineWine project, its goals, achievements, and current status. For detailed technical documentation, see the [Technical Architecture](technical.md) and [Installation Guide](installation.md).

---

## Project Overview

**Endfield_FineWine** enables **Arknights: Endfield** to run on **Apple Silicon Macs** through a custom-patched **CrossOver Wine** build. This project provides the necessary compatibility patches, build scripts, and deployment tooling to achieve a near-native macOS gaming experience.

### What This Project Is

| Aspect | Description |
|--------|-------------|
| **Core Deliverable** | Patches to CrossOver's Wine (LGPL) + deployment scripts + documentation |
| **Target Game** | Arknights: Endfield (Unity IL2CPP, 64-bit) |
| **Target Platform** | Apple Silicon (M-series) macOS 15+ |
| **Base Software** | CrossOver 26.3 (licensed, user-provided) |
| **Anti-Cheat** | ACE (Anti-Cheat Expert) — **fully supported, not bypassed** |

### What This Project Is NOT

- ❌ A game crack, cheat, or DRM circumvention tool
- ❌ A redistributable CrossOver/Wine/Game binary package
- ❌ Affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple
- ❌ A native ARM64 Wine port (uses x86_64 Wine under Rosetta 2)

---

## The Problem

Arknights: Endfield was **universally considered impossible** to run on macOS:

| Barrier | Status Before This Project |
|---------|---------------------------|
| **CodeWeavers Rating** | "Installs, Will Not Run" |
| **Community Consensus** | CrossOver + Endfield = impossible |
| **VMProtect/TenProtect** | Crashed on Rosetta 2 (NOP fault loop) |
| **ACE Anti-Cheat** | Kernel driver calls unimplemented in Wine |
| **Graphics Pipeline** | DX12/Vulkan failed; DX11 path broken |

The game uses **ACE (Anti-Cheat Expert)**, a rebrand of **TenProtect**, which includes:
- A Windows kernel driver (`ACE-BASE.sys`)
- User-mode components (`ACE-Service64.exe`, `ACE-Setup64.exe`)
- VMProtect/TenProtect "tpshell" protector (`EndfieldBase.dll`)

---

## The Solution

### Two Novel Rosetta 2 Bug Fixes (Stage 1)

| Bug | Root Cause | Fix Location |
|-----|------------|--------------|
| **Multi-byte NOP fault** | Rosetta 2 raises `EXC_BAD_INSTRUCTION` on `0F 1F` NOPs emitted by VMProtect | `dlls/ntdll/unix/signal_x86_64.c` — decode & skip |
| **Privileged instruction mis-classification** | `mov rbx, cr3` (anti-VM probe) raises invalid-opcode instead of `#GP` | Same file — deliver `EXCEPTION_PRIV_INSTRUCTION` |

These are **general CrossOver-on-Apple-Silicon fixes** affecting any VMProtect/TenProtect title.

### Anti-Cheat Port from dw-proton (Stage 2)

Ported **17 `ntoskrnl.exe` kernel backports** + **`KiUser*Dispatcher` int3 spoof** + **QPC timing loops** from the Linux [dw-proton](https://dawn.wine/) project:

| Component | Functions | Purpose |
|-----------|-----------|---------|
| `ntoskrnl.exe` | 17 backports (mutex, process info, bugcheck, memory, thread) | Satisfy ACE kernel driver probes |
| `kernel32.dll` | `KiUserApcDispatcher`, `KiUserCallbackDispatcher` → `int3` stub | Defeat tpshell dispatcher hooking |
| `ntdll.so` | `NtDelayExecution` via QPC spin-loop | Pass ACE timing checks |

### Surgical Module Swap Architecture

Instead of rebuilding all of CrossOver, we **swap only 3 core modules** into a copy of CrossOver.app:

| Module | Path in CrossOver | Responsibility |
|--------|-------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta fixes, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | Int3 dispatcher spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 kernel backports |

All other libraries (graphics, audio, fonts, TLS) remain stock CodeWeavers binaries.

### Graphics Translation Pipeline

```python
Endfield.exe (Unity IL2CPP, DirectX 11 via -force-d3d11)
       │
       ▼
DXMT (D3D11 → Metal translation layer)
       │
       ▼
Apple Silicon GPU (Metal 3/4)
```yaml

**Recommended configuration:** `CX_GRAPHICS_BACKEND=dxmt` + `-force-d3d11` + **TAAU/FSR3** upscaling (NOT NVIDIA DLSS — causes black screen).

---

## Current Status (2026-09-23)

| Milestone | Status | Verified On |
|-----------|--------|-------------|
| Stage 1: Protector fault fixed | ✅ Complete | M4 Pro, M3, M4 (16GB) |
| Stage 2: ACE anti-cheat passes | ✅ Complete | CrossOver 26.2/26.3 |
| Graphics: DX11 via DXMT renders | ✅ Complete | 120 FPS max settings (24GB) |
| Graphics: Vulkan (experimental) | ⚠️ Partial | MoltenVK 1.4.2+ required |
| 16 GB Mac playability | ✅ Verified | Low settings, memory-managed |
| Mod injection (EFMI/XXMI) | 🔬 Research phase | See [mod-injection](../mod-injection/README.md) |

### Performance Summary

| Hardware | Settings | Backend | FPS | RAM |
|----------|----------|---------|-----|-----|
| M4 Pro (24GB) | Max | DXMT + `-force-d3d11` | **~120** | 8–12 GB |
| M4 Pro (24GB) | Medium | D3DMetal | ~60 | ~16 GB |
| Base M4 (16GB) | Low/Medium | DXMT + `-force-d3d11` | 45–60 | ~14 GB (swap pressure) |
| MacBook Air | — | — | **Not supported** | — |

> ⚠️ **MacBook Air is OFF-LIMITS** — no active cooling causes severe thermal throttling.

---

## Quick Start

### Option 1: FineWine Patcher.app (Recommended)

Download the latest release from [GitHub Releases](https://github.com/stoicswe/Endfield_FineWine/releases).

The patcher:
1. Copies your licensed CrossOver 26.3
2. Swaps in the 3 patched Wine modules
3. Optionally installs GPTK4/D3DMetal from your mounted DMG
4. Re-seals the bundle with ad-hoc signature
5. Creates `/Applications/CrossOver_Endfield_Patch.app`

### Option 2: Manual Build & Deploy

```bash

# 1. Clone and build patched Wine (~20-60 min)

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all

# 2. Deploy into CrossOver copy

./scripts/swap-into-crossover.sh

# 3. Create bottle & install game

./scripts/create-bottle.sh

# → Install Gryphline launcher via CrossOver GUI

# → Log in and download game

# 4. Launch via patched app (NOT stock CrossOver)

open /Applications/CrossOver_Endfield_Patch.app

# In launcher: dropdown next to Start → "Launch with DirectX 11"

```text

Full details: [Installation Guide](installation.md)

---

## Technical Architecture Highlights

### Why This Works When Others Failed

| Challenge | Traditional Approach | Our Solution |
|-----------|---------------------|--------------|
| VMProtect NOPs | "Impossible on macOS" | Decode & skip in signal handler |
| ACE `mov cr3` probe | "Kernel driver required" | Deliver correct exception code |
| `ntoskrnl.exe` calls | "Wine can't do kernel" | 17 surgical backports from dw-proton |
| CrossOver integration | Full rebuild (proprietary clang) | 3-module surgical swap + rpath fix |
| Graphics | D3DMetal only | DXMT (thinner, faster, lower RAM) |

### Key Innovation: `LC_RPATH` Fix

CrossOver's `cxcompatdb.so` (backend selector) depends on `@rpath/libgnutls.30.dylib` in `lib64/`. Our minimal Wine build lacked this rpath, causing silent fallback to wined3d (error `80004005`). Fixed by:

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" ntdll.so
```bash

---

## License & Ethics

| Component | License | Notes |
|-----------|---------|-------|
| Scripts (`scripts/`) | MIT | |
| Documentation (`docs/`, README) | MIT | |
| Wine Patches (`patches/`) | **LGPL-2.1-or-later** | Wine's license; cannot be MIT |
| dw-proton patches (`stage2-dwproton/`) | LGPL-2.1-or-later | Upstream authors' rights retained |
| Built Patcher.app | LGPL-2.1 (Wine modules) + Apache-2.0 (MoltenVK) | Source offer in [patcher-app/README.md](../patcher-app/README.md) |

**Ethics Statement:** This is compatibility work (like Valve's Proton) — no in-game advantage, no modified game logic, no DRM circumvention. Running in an unsupported configuration may violate the game's ToS; that risk is yours. See [LICENSE](../LICENSE).

---

## Credits & Upstreaming

| Contributor | Contribution |
|-------------|--------------|
| **[dw-proton / Dawn Winery](https://dawn.wine/)** | Linux ACE/Endfield patches (Stage 2 basis) |
| **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** | Foundation Wine + macOS graphics stack |
| **[Apple GPTK](https://developer.apple.com/games/game-porting-toolkit/)** | D3DMetal framework |
| **[Khronos MoltenVK](https://github.com/KhronosGroup/MoltenVK)** | Vulkan-on-Metal layer |
| **WineHQ Bug 45083** reporters | Prior art on Rosetta/VMProtect problem |

**Upstreaming candidates:** The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs worth reporting to CodeWeavers (reference Bug 45083).

---

## Documentation Index

### User Guides

- [Installation Guide](installation.md) — Complete setup from build to launch
- [Graphics & Performance](graphics-performance.md) — Backend selection, GPTK4, upscaling
- [Troubleshooting](troubleshooting.md) — Common failures and fixes
- [16 GB Mac Performance](14-performance-on-16gb-macs.md) — Memory-constrained optimization

### Technical Deep Dives

- [Technical Architecture](technical.md) — Full under-the-hood documentation
- [Stage 1: Protector Fault](12-stage1-protector-fault.md) — Rosetta NOP/CR3 fixes
- [Stage 2: dw-proton Patches](02-dwproton-ace-patches.md) — Patch-level inventory
- [CrossOver Wine Architecture](03-crossover-wine-architecture.md) — win32on64, Rosetta, bundle layout
- [Building CrossOver Wine](04-building-crossover-wine.md) — Toolchain, flags, 64-bit-only path
- [Swapping into CrossOver](05-swapping-into-crossover.md) — Code-signing, SIP, verified recipe
- [Graphics Backends](06-graphics-and-gptk.md) — D3DMetal, DXMT, DXVK, GPTK4
- [Rosetta & Spoofing](07-rosetta-and-windows-spoofing.md) — Detection surface, HideWineExports

### Project History

- [Executive Summary (this page)](00-EXECUTIVE-SUMMARY.md) — Pre-implementation overview
- [Milestone 1 Results](10-milestone-1-results.md) — Actual failure signature capture
- [Linux vs macOS Comparison](11-linux-vs-macos-comparison.md) — Why dw-proton wasn't enough
- [Working Solution](13-working-solution.md) — Complete post-success write-up
- [Risks & Unknowns](08-risks-unknowns-open-questions.md) — Historical risk register
- [Implementation Roadmap](09-implementation-roadmap.md) — Original de-risking plan

### Mod Injection Research

- [Mod Injection Overview](../mod-injection/README.md) — XXMI/EFMI on patched CrossOver
- [Load Ordering & Chaining](../mod-injection/07-load-ordering-and-chaining.md) — `proxy_d3d11` chain fix
- [Patcher Integration Plan](../mod-injection/08-patcher-integration-plan.md) — Implemented mod-chain support

---

## Contributing

See [CONTRIBUTING.md](../CONTRIBUTING.md) for:
- Build/script improvements
- Testing on more chips/macOS versions
- CXPatcher-style overlay packaging
- Upstreaming Rosetta fixes to CodeWeavers

---

## Links

- **Repository:** [github.com/stoicswe/Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine)
- **Releases:** [Latest Patcher.app](https://github.com/stoicswe/Endfield_FineWine/releases)
- **Issues:** [Bug reports & feature requests](https://github.com/stoicswe/Endfield_FineWine/issues)
- **Discussions:** [Community support](https://github.com/stoicswe/Endfield_FineWine/discussions)
- **Video Demo:** [YouTube](https://www.youtube.com/watch?v=baokvOArBKc)

---

*Last updated: 2026-09-23 | Project status: ✅ Working on M-series Apple Silicon*
