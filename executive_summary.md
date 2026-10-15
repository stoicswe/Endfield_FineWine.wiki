# Executive Summary — Endfield_FineWine Project History

> **Project:** Endfield_FineWine  
> **Status:** ✅ **Working** — Arknights: Endfield runs on Apple Silicon macOS via custom-patched CrossOver Wine  
> **Last Updated:** 2026-10-15  
> **Section:** Project History  

---

## Overview

**Endfield_FineWine** is a compatibility engineering project that enables **Arknights: Endfield** (a Unity IL2CPP game protected by Tencent's **ACE Anti-Cheat Expert** anti-cheat) to run on **Apple Silicon Macs** through a custom-patched **CrossOver Wine** build.

What began as a research effort to understand why the game was rated *"Installs, Will Not Run"* by CodeWeavers has evolved into a fully working solution with comprehensive documentation, automated build tooling, and a GUI patcher application.

---

## Historical Timeline

### Phase 1: Research & Discovery (Jul 2026)

| Date | Milestone |
|------|-----------|
| **2026-07-14** | **First failure capture** — Identified the real blocker: a VMProtect/TenProtect (`EndfieldBase.dll`) exception-dispatch loop (`0x6CD268` execute fault → collided unwind → stack overflow), *not* a kernel anti-cheat wall |
| **2026-07-14** | **Root cause found** — Rosetta 2 incorrectly faults on multi-byte `0F 1F` NOP instructions emitted pervasively by VMProtect |
| **2026-07-15** | **Stage 1 fix implemented** — Added `0F 1F` NOP-skip handler in `signal_x86_64.c`; protector runs, ACE loads |
| **2026-07-15** | **Second Rosetta bug found** — `mov rbx, cr3` (privileged instruction) mis-classified as illegal opcode instead of `#GP`; ACE driver check fails with "driver error 13" |
| **2026-07-16** | **Stage 2 fix implemented** — Privileged instruction classification fix delivers `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior |
| **2026-07-16** | **D3DMetal rpath issue discovered & fixed** — Patched `ntdll.so` missing `@loader_path/../../../lib64` rpath, causing silent `cxcompatdb.so` load failure |

### Phase 2: Integration & Hardening (Aug–Sep 2026)

| Date | Milestone |
|------|-----------|
| **2026-08** | **dw-proton patches ported** — 17 `ntoskrnl.exe` kernel backports, `KiUser*Dispatcher` int3 spoof, QPC timing loop |
| **2026-08** | **Surgical module swap architecture** — Only 3 Wine modules swapped (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) into CrossOver |
| **2026-09** | **Graphics optimization** — DXMT + `-force-d3d11` achieves **120 FPS on Max settings** (M4 Pro, 24 GB) |
| **2026-09** | **FineWine Patcher.app released** — GUI tool automating the entire patch + deploy + bottle creation flow |
| **2026-09** | **GPTK4 integration** — Optional Apple Game Porting Toolkit 4 / D3DMetal 4 upgrade via mounted DMG |

### Phase 3: ACE-CORE Regression & Resolution (Oct 2026)

| Date | Milestone |
|------|-----------|
| **2026-10** | **Game update breaks launch** — New `ACE-CORE*.sys` driver replaces `ACE-BASE.sys`; `KeBugCheckEx 0x65636157` ("Wace") at `DriverEntry` |
| **2026-10-15** | **Root cause identified** — ACE-CORE validates `DriverInit` return address (must have kernel high bits set) and requires `lsass.exe` process |
| **2026-10-15** | **Fix ported from downstream** — `mary-ext/crossover-wine-endfield` patches: `DriverInit` return-address bit fix + `lsass.exe` stub + MDL/section-view implementations |
| **2026-10-15** | **New wall reached** — `KeBugCheckEx 0x65636154` ("Tace") from ACE-CORE worker thread (virtualized self-check); under investigation |

---

## Technical Achievements

### 🏆 Novel Discoveries (Upstreamable)

| # | Discovery | Location | Impact |
|---|-----------|----------|--------|
| **1** | **Rosetta 2 faults on `0F 1F` multi-byte NOPs** | `dlls/ntdll/unix/signal_x86_64.c` | Fixes VMProtect/TenProtect protector execution on *all* Apple Silicon CrossOver |
| **2** | **Rosetta 2 mis-classifies `mov reg, cr3` as illegal opcode** | `dlls/ntdll/unix/signal_x86_64.c` | Fixes ACE kernel driver anti-VM probe; general CrossOver-on-Apple-Silicon bug |

> Both fixes are **general CrossOver-on-Apple-Silicon bugs** affecting any VMProtect/TenProtect/kernel-anti-cheat title (cf. WineHQ Bug 45083). They are candidates for upstreaming to CodeWeavers.

### 🔧 Engineering Solutions

| Area | Solution |
|------|----------|
| **Anti-cheat compatibility** | Ported 17 `ntoskrnl.exe` backports + int3 dispatcher spoof + QPC timing from dw-proton (Linux) |
| **Module deployment** | Surgical 3-module swap into CrossOver (preserves D3DMetal, MoltenVK, fonts, TLS) |
| **Dynamic linking** | `LC_RPATH` injection (`@loader_path/../../../lib64`) so `cxcompatdb.so` loads D3DMetal |
| **Graphics pipeline** | DXMT (`CX_GRAPHICS_BACKEND=dxmt`) + `-force-d3d11` — independent of GPTK, 50% less RAM |
| **Launcher workaround** | Double-clickable `Arknights Endfield.app` alias using direct `wine --cx-app` path (bypasses QtWebEngine crash in CrossOver GUI) |
| **Modding support** | `[System] proxy_d3d11` chain configuration for EFMI/3DMigoto mods (implemented in patcher tools) |

---

## Current Status (2026-10-15)

### ✅ Working

| Component | Status | Notes |
|-----------|--------|-------|
| **VMProtect/TenProtect protector** | ✅ Passes | Both Rosetta NOP fixes active |
| **ACE anti-cheat (BASE → CORE transition)** | ✅ Passes | `DriverInit` return-address fix + `lsass.exe` stub + MDL impls |
| **Unity IL2CPP engine** | ✅ Loads | `unityplayer.dll`, `GameAssembly.dll` initialize |
| **Graphics (DX11 via DXMT)** | ✅ Renders | 120 FPS max settings (M4 Pro 24 GB); TAAU/FSR3 upscaling |
| **Gameplay to login** | ✅ Reached | Past all anti-cheat, into game login screen |
| **Mod injection (EFMI/XXMI)** | ✅ Chain configured | `proxy_d3d11` → CrossOver backend `d3d11.dll` |
| **Automated tooling** | ✅ Complete | `build-wine.sh`, `swap-into-crossover.sh`, `create-bottle.sh`, `FineWine Patcher.app` |

### ⚠️ Known Issues

| Issue | Status | Workaround |
|-------|--------|------------|
| **ACE-CORE "Tace" bugcheck (`0x65636154`)** | 🔴 Blocking gameplay past login | Under investigation; virtualized self-check on worker thread |
| **Gryphline launcher QtWebEngine crash** | 🟡 Unresolved | Use `Arknights Endfield.app` alias or `launch-endfield.sh` direct launch |
| **MacBook Air (no active cooling)** | 🔴 Not supported | Thermal throttling makes gameplay impossible |
| **16 GB Macs** | 🟡 Playable with caveats | Memory pressure freeze risk; quit background apps; use Low/Medium textures |
| **NVIDIA DLSS in-game setting** | 🔴 Black screen on DXMT | Use TAAU or AMD FSR3 instead |

---

## Architecture Summary

```text
┌─────────────────────────────────────────────────────────────────┐
│                    Endfield_FineWine Stack                      │
├─────────────────────────────────────────────────────────────────┤
│  Game: Arknights: Endfield (Unity IL2CPP, 64-bit)              │
│       │                                                         │
│       ▼                                                         │
│  Protector: VMProtect/TenProtect (EndfieldBase.dll)            │
│       │  ── Rosetta Fix 1: 0F 1F NOP skip                      │
│       │  ── Rosetta Fix 2: mov cr3 → PRIV_INSTRUCTION          │
│       ▼                                                         │
│  Anti-Cheat: ACE (ACE-CORE*.sys kernel driver)                 │
│       │  ── 17 ntoskrnl.exe backports                          │
│       │  ── KiUser*Dispatcher int3 spoof                       │
│       │  ── NtDelayExecution QPC timing                        │
│       │  ── DriverInit return-address kernel bits (CORE fix)   │
│       │  ── lsass.exe stub + MDL/section-view impls (CORE fix) │
│       ▼                                                         │
│  Engine: Unity → DirectX 11 (-force-d3d11)                     │
│       │                                                         │
│       ▼                                                         │
│  Translation: DXMT (D3D11 → Metal)                             │
│       │  ── Independent of GPTK/D3DMetal                       │
│       │  ── TAAU / FSR3 upscaling (no DLSS)                    │
│       ▼                                                         │
│  Hardware: Apple Silicon GPU (Metal 3/4)                       │
└─────────────────────────────────────────────────────────────────┘
```text

### Module Swap (3 Modules Only)

| Module | Path in CrossOver | Responsibility |
|--------|-------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 kernel backports + ACE-CORE fixes |

All other libraries (graphics, audio, windowing, fonts, TLS) remain **stock CodeWeavers binaries**.

---

## Performance Profile

### Reference Hardware: Apple M4 Pro (12-core, 24 GB), macOS 27.0, CrossOver 26.3

| Metric | Value |
|--------|-------|
| **Max Settings FPS (DXMT + `-force-d3d11` + TAAU)** | **~120 FPS** |
| **RAM Usage** | 8–12 GB (vs 16+ GB on D3DMetal) |
| **CPU Utilization** | ~100% single core (Rosetta JIT + Unity main thread) |
| **GPU Temperature** | ~90 °C sustained (active cooling required) |
| **Swap Pressure** | Significant on 16 GB; minimal on 24 GB+ |

### Mac Tier Expectations

| Mac Tier | Expected FPS (Max, DXMT) | Notes |
|----------|--------------------------|-------|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | **~120 FPS** | Occasional minor stutters |
| M4 Pro / M3 Pro (D3DMetal fallback) | ~60 FPS | Medium settings |
| Base M1/M2/M3/M4 (16 GB) | ~45–60 FPS | Memory-constrained; see [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) |
| **MacBook Air (any chip)** | ❌ **Not supported** | No active cooling → thermal throttle |

---

## Project Deliverables

### 📦 Core Components

| Component | Location | Description |
|-----------|----------|-------------|
| **Wine Patches** | `patches/` | LGPL-2.1-or-later: stage1-macos (Rosetta fixes) + stage2-dwproton (ACE) + ace-core (CORE regression) |
| **Build Scripts** | `scripts/` | MIT: `build-wine.sh`, `swap-into-crossover.sh`, `create-bottle.sh`, `launch-endfield.sh`, `make-launcher-app.sh` |
| **FineWine Patcher.app** | `patcher-app/` | SwiftPM GUI: drag-and-drop CrossOver patching, GPTK4 install, bottle creation, mod chain config |
| **Documentation** | `docs/` | MIT: User guides + full engineering write-up (this wiki) |
| **CI/CD** | `.github/workflows/` | Wine build matrix, nightly builds, wiki generation |

### 🔗 Key Links

- **Repository:** <https://github.com/stoicswe/Endfield_FineWine>
- **Releases (Patcher.app + launcher alias):** <https://github.com/stoicswe/Endfield_FineWine/releases>
- **Issue Tracker:** <https://github.com/stoicswe/Endfield_FineWine/issues>
- **Discord/Community:** (link if applicable)

---

## Licensing & Ethics

| Component | License | Notes |
|-----------|---------|-------|
| **Scripts & Documentation** | MIT | `scripts/`, `docs/`, `README.md` |
| **Wine Patches** | LGPL-2.1-or-later | Modifications to Wine; cannot be MIT-relicensed |
| **dw-proton patches** | Upstream authors' rights | Retained in `patches/stage2-dwproton/` |
| **Built Artifacts (Patcher.app)** | LGPL-2.1 (Wine modules) + Apache-2.0 (MoltenVK) | Corresponding source offer in `patcher-app/README.md` |

### ⚖️ Scope & Ethics Statement

> **This is compatibility work** (same category as Valve's Proton on Linux) — **no in-game advantage, no modified game logic, no DRM circumvention**.  
> Running the game in an unsupported configuration **may violate its Terms of Service**; that risk is the user's.  
> **Not affiliated** with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.  
> See [LICENSE](../LICENSE) and [README](../README.md#scope--ethics) for full details.

---

## Documentation Index

### User Guides (Start Here)

| Document | Purpose |
|----------|---------|
| [installation.md](installation.md) | Complete setup: build, deploy, bottle, install, launch |
| [graphics-performance.md](graphics-performance.md) | Backend selection, GPTK4, DXMT, upscaling, VRAM tips |
| [troubleshooting.md](troubleshooting.md) | Common failures: damaged bundle, white screen, error 1114, launcher crash |
| [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) | Memory-const
