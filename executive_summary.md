# Executive Summary — Endfield_FineWine Project History

> **Project Status (2026-09-23): ✅ WORKING** — Arknights: Endfield runs on Apple Silicon macOS through a custom-patched CrossOver Wine, reaching the login screen and gameplay. Verified on M4 Pro (24 GB), M3, and base M4 (16 GB).

---

## Project Overview

**Endfield_FineWine** is a compatibility engineering project that enables **Arknights: Endfield** (a Unity IL2CPP game protected by VMProtect/TenProtect and Tencent's **ACE Anti-Cheat Expert**) to run on **Apple Silicon Macs** via a custom-patched **CrossOver Wine** build.

| Aspect | Details |
|--------|---------|
| **Target Game** | Arknights: Endfield (Gryphline/Hypergryph/Tencent) |
| **Platform** | Apple Silicon (M-series), macOS 15+ (Sequoia/Tahoe) |
| **Runtime** | CrossOver 26.3 (Wine 11.0) with custom patches |
| **Graphics** | Apple D3DMetal (DirectX 11 → Metal) |
| **License** | Scripts/docs: MIT · Patches: LGPL-2.1-or-later (Wine) |
| **Repository** | [github.com/stoicswe/Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine) |

---

## The Problem

Arknights: Endfield was **universally considered impossible** to run on macOS:

- **CodeWeavers' official rating**: *"Installs, Will Not Run"*
- **Community consensus**: CrossOver + Endfield cannot work due to kernel-level anti-cheat
- **ACE Anti-Cheat** (rebranded TenProtect) ships a Windows kernel driver (`ACE-BASE.sys`) that Wine cannot load
- **VMProtect/TenProtect** ("tpshell") protector (`EndfieldBase.dll`) uses exception-based obfuscation that crashed under Wine on macOS

---

## The Breakthrough

The project discovered that **Endfield's live ACE configuration runs in a user-mode-capable path** (no hard kernel-driver requirement), but it still:

1. Calls Windows kernel APIs (`ntoskrnl.exe` exports) that stock Wine doesn't implement
2. Probes the environment to detect Wine (`KiUser*Dispatcher` hooking via tpshell)
3. Performs timing-sensitive checks (`NtDelayExecution`)

**Linux solved this first**: The **dw-proton** (Dawn Winery) Proton fork made Endfield launch on Linux with four key Wine patches. This project **ported those patches to macOS** and **discovered two novel Rosetta 2 bugs** that were the macOS-specific blockers.

---

## Technical Solution Summary

### Two Novel Rosetta 2 Fixes (Stage 1 — macOS-Specific)

| Bug | Root Cause | Fix Location |
|-----|------------|--------------|
| **Multi-byte NOP fault** | Rosetta 2 raises illegal-instruction fault on VMProtect's pervasive `0F 1F` NOPs (e.g., `0F 1F C1`) | `dlls/ntdll/unix/signal_x86_64.c` — decode & skip NOP |
| **Privileged instruction mis-classification** | ACE's `mov rbx, cr3` anti-VM probe: Rosetta delivers invalid-opcode fault instead of `#GP` → Wine reported `EXCEPTION_ILLEGAL_INSTRUCTION` instead of `EXCEPTION_PRIV_INSTRUCTION` | Same file — call `is_privileged_instr()` on Rosetta path |

> **Impact**: These are **general CrossOver-on-Apple-Silicon bugs** affecting any VMProtect/TenProtect/kernel-anti-cheat title (cf. WineHQ Bug 45083). Worth upstreaming to CodeWeavers.

### dw-proton Anti-Cheat Port (Stage 2 — Linux-Proven)

| Component | Description | Origin |
|-----------|-------------|--------|
| **17 `ntoskrnl.exe` backports** | `KeAcquireGuardedMutex`, `PsGetProcessImageFileName`, `PsReferencePrimaryToken`, `MmGetPhysicalMemoryRanges`, etc. | Etaash Mathamsetty / dw-proton |
| **`KiUser*Dispatcher` int3 spoof** | Returns `int3` stub for `GetProcAddress("KiUserApcDispatcher"/"KiUserCallbackDispatcher")` — defeats tpshell hook probe | Ziia Shi / NelloKudo (dw-proton) |
| **`NtDelayExecution` QPC timing** | High-resolution busy-wait for timing-sensitive anti-cheat checks | Etaash Mathamsetty (dw-proton) |

### Surgical Module Swap Architecture

Instead of rebuilding all of CrossOver, we build a **minimal 64-bit-only Wine** and swap **only three modules** into a copy of `CrossOver.app`:

| Module | Path in CrossOver | Contains |
|--------|-------------------|----------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Both Rosetta fixes + QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | int3 dispatcher spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 kernel backports |

**Critical discovery**: `ntdll.so` must carry `@loader_path/../../../lib64` rpath to load `cxcompatdb.so` (which enables D3DMetal). Without it, graphics falls back to WineD3D → white screen (`80004005`).

---

## Performance Reality

| Mac Tier | Settings | Expected FPS | Notes |
|----------|----------|--------------|-------|
| **M4 Pro / Max (24 GB+)** | Medium, 100% render scale | ~60 FPS | Reference platform |
| **Base M-series (16 GB)** | Low/Very Low, 70-80% scale | 30-45 FPS | Memory-constrained; quit background apps |
| **MacBook Air (any)** | ❌ **Not supported** | — | No active cooling → thermal throttle |

**Bottleneck**: CPU (Rosetta 2 JIT + Unity main thread) and unified memory pressure — **not GPU**.

---

## Quick Start

```bash

# 1. Get the patcher (recommended)

# Download latest FineWine Patcher.app from GitHub Releases

# 2. Or build manually

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
./scripts/build-wine.sh all           # Build patched Wine (~20-60 min)
./scripts/swap-into-crossover.sh      # Deploy to /Applications/CrossOver_Endfield_Patch.app
./scripts/create-bottle.sh            # Create "Arknights Endfield" bottle (Win11, D3DMetal+DLSS+MSync)

# 3. Install Gryphline launcher into the bottle via CrossOver GUI

# 4. Launch CrossOver_Endfield_Patch.app → select bottle → GRYPHLINK → "Launch with DirectX 11"

```sql

> ⚠️ **Must use DirectX 11** (`-force-d3d11`). Vulkan/DX12 fail under CrossOver 26.3.

---

## Documentation Map

### User Guides (Start Here)

| Document | Purpose |
|----------|---------|
| [Installation Guide](installation.md) | Full requirements, build, deploy, bottle setup, launch, debug logging |
| [Graphics & Performance](graphics-performance.md) | Backend selection, GPTK4 upgrade, DirectX 11 requirement, Vulkan experimental |
| [Troubleshooting](troubleshooting.md) | Damaged bundle, white screen, error 1114, black screen, memory freeze |
| [16 GB Mac Performance](14-performance-on-16gb-macs.md) | Measured memory/CPU/GPU, settings that work, memory-pressure freeze |

### The Solution (How It Works)

| Document | Purpose |
|----------|---------|
| [Working Solution](13-working-solution.md) | ✅ **Start here** — two Rosetta fixes, full patch set, deploy, graphics/rpath lessons |
| [Milestone 1 Results](10-milestone-1-results.md) | Real failure signature captured on stock CrossOver (stage-1 protector loop) |
| [Linux vs macOS Comparison](11-linux-vs-macos-comparison.md) | Why dw-proton patches are necessary-but-not-sufficient; macOS-specific stage-1 fault |
| [Stage 1 Protector Fault](12-stage1-protector-fault.md) | Investigation, hypotheses, root cause (Rosetta rejects plain NOP) — ✅ solved |

### Subsystem Research (Engineering Reference)

| Document | Purpose |
|----------|---------|
| [ACE Anti-Cheat & Endfield](01-ace-anticheat-and-endfield.md) | What ACE is, Endfield's configuration, what makes it launch under Wine |
| [dw-proton ACE Patches](02-dwproton-ace-patches.md) | Patch-level inventory: exact files, functions, code shape, architecture portability |
| [CrossOver Wine Architecture](03-crossover-wine-architecture.md) | `win32on64`, Rosetta 2, arm64 transition, bundle layout |
| [Building CrossOver Wine](04-building-crossover-wine.md) | Toolchain, dependencies, configure flags, building from source |
| [Swapping into CrossOver](05-swapping-into-crossover.md) | CXPatcher mechanism, code-signing, SIP, quarantine, verified recipe |
| [Graphics & GPTK](06-graphics-and-gptk.md) | GPTK4/D3DMetal/DXMT/DXVK, Endfield's Unity IL2CPP engine, backend keys |
| [Rosetta & Windows Spoofing](07-rosetta-and-windows-spoofing.md) | Rosetta detection surface, Wine-hiding levers, OS spoofing |

### Project History (Research Archive)

| Document | Purpose |
|----------|---------|
| [Executive Summary (this page)](00-EXECUTIVE-SUMMARY.md) | Pre-work summary: blocker, Linux fix, macOS obstacles, go/no-go framework |
| [Risks & Unknowns](08-risks-unknowns-open-questions.md) | Ranked risk register, contradictions between sources, open questions |
| [Implementation Roadmap](09-implementation-roadmap.md) | Ordered de-risking milestone plan (milestones 0-1 done; see 10/13 for rest) |

### Reference

- [References](references.md) — Consolidated, deduplicated source list
- [Patches README](../patches/README.md) — Wine patch inventory + licensing
- [Scripts README](../scripts/README.md) — Build/swap/bottle/launch/capture scripts
- [Patcher App README](../patcher-app/README.md) — FineWine Patcher.app GUI (SwiftPM)

---

## Key Milestones

| Date | Milestone |
|------|-----------|
| **2026-07-14** | Milestone 1: Captured real failure signature — `EndfieldBase.dll` protector loop (not kernel wall) |
| **2026-07-14** | Root cause found: Rosetta faults on `0F 1F` NOP; privileged `mov cr3` mis-classified |
| **2026-07-15** | Stage 1 cleared: protector runs, ACE fully loads, reaches `ntoskrnl.exe.KeAcquireGuardedMutex` |
| **2026-07-16** | Stage 2 cleared: dw-proton patches applied, game reaches login screen |
| **2026-07-16** | Graphics rpath bug discovered & fixed (`cxcompatdb.so` load failure → `80004005`) |
| **2026-09-23** | Verified on M4 Pro (24 GB), M3, base M4 (16 GB); Vulkan experimental path documented |

---

## Ethics & Legal

- **No anti-cheat bypass** — patches adjust the Wine environment so ACE's *existing* user-mode path runs uninterrupted
- **No game modification** — no in-game advantage, no DRM circumvention, no modified game logic
- **You must own** licensed copies of: CrossOver, the game, and (optionally) Apple's Game Porting Toolkit
- **Terms of Service risk**: Running in an unsupported configuration may violate the game's ToS — that risk is yours
- **Not affiliated** with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple

See [LICENSE](../LICENSE) and [patches/README.md](../patches/README.md) for details.

---

## Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — Linux ACE/Endfield patches (stage 2 basis)
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** & **[Wine](https://www.winehq.org/)** — Foundation
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal
- **[Khronos MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — Vulkan-on-Metal (Apache-2.0)
- **WineHQ Bug 45083** reporters — Prior art on Rosetta/VMProtect problem

---

## Contributing

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs worth reporting to **CodeWeavers** (reference Bug 45083). PRs welcome for:

- Build/deploy script improvements
- Packaging (CXPatcher-style overlay)
- Testing on more chips/macOS versions
- Upstreaming the Rosetta fixes

See [CONTRIBUTING.md](../CONTRIBUTING.md).

---

## Navigation

| Section | Entry Point |
|---------|-------------|
| **Get Running** | [Installation Guide](installation.md) |
| **Understand the Fix** | [Working Solution](13-working-solution.md) |
| **Deep Technical** | [Technical Architecture](technical.md) |
| **When Things Break** | [Troubleshooting](troubleshooting.md) |
| **All Docs** | [Documentation Index](README.md) |

---

*Last updated: 2026-09-23 · Part of the Endfield_FineWine Project History*
