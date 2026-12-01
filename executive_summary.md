# Executive Summary

> **Project Status: ✅ WORKING** — Arknights: Endfield runs on Apple Silicon macOS through a custom-patched CrossOver Wine environment. The game launches, passes the ACE anti-cheat, renders through Apple's D3DMetal/DXMT graphics stack, and reaches the login screen and gameplay.

---

## Project Overview

**Endfield_FineWine** is a compatibility project that enables **Arknights: Endfield** (and other Windows games) to run on Apple Silicon Macs. The project provides two distinct solutions that share the same core anti-cheat and compatibility fixes:

| Solution | Description | Target Games | Requirements |
|----------|-------------|--------------|--------------|
| **FineWine (Standalone)** | A standalone menu bar app with its own Wine runtime (ARM64 Wine + FEX for x64 + DXMT + MoltenVK) | Many: Arknights: Endfield, Control Resonant, Zenless Zone Zero, Genshin Impact, Cities: Skylines II, and more | macOS 26+, no CrossOver, no Rosetta 2 |
| **FineWine Patcher** | An app that patches a licensed copy of CrossOver 26.3 so Endfield's protection and ACE anti-cheat run on macOS | Arknights: Endfield only | CrossOver 26.3 (licensed), Rosetta 2, macOS 15+ |

**Project Website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)

---

## What Makes This Possible

Arknights: Endfield was previously rated **"Installs, Will Not Run"** on macOS because it was blocked by three independent layers:

1. **VMProtect / TenProtect ("tpshell") protector layer** (`EndfieldBase.dll`)
2. **ACE (Anti-Cheat Expert) Anti-Cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys`)
3. **Graphics translation pipeline** (Unity IL2CPP rendering via D3DMetal/DirectX 11)

The solution combines **two novel Rosetta 2 signal-handling fixes**, a port of the Linux **dw-proton** anti-cheat patches, dynamic linker `LC_RPATH` corrections, and surgical module replacement into CrossOver.

### The Two Novel Rosetta 2 Fixes

Both fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (Wine's x86_64 Unix signal handler):

| Bug | Problem | Fix |
|-----|---------|-----|
| **1. Multi-byte NOP fault** | VMProtect emits `0F 1F` NOPs pervasively; Rosetta 2 erroneously raises illegal-instruction faults on them, causing an infinite SEH recursive fault loop and stack overflow | Decode the instruction length (mod/rm, SIB, displacement) and increment `RIP` past the instruction |
| **2. Privileged instruction mis-classification** | ACE's kernel driver reads `CR3` (`mov rbx, cr3`) as an anti-VM probe; Rosetta 2 generates an invalid opcode fault instead of `#GP`, so Wine delivered `EXCEPTION_ILLEGAL_INSTRUCTION` instead of `EXCEPTION_PRIV_INSTRUCTION`, causing ACE to abort with "driver error 13" | In `segv_handler`, inspect the faulting opcode with `is_privileged_instr()`; if privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior |

> **Both are general CrossOver-on-Apple-Silicon bugs** affecting any VMProtect/TenProtect/kernel-anti-cheat title. They are worth upstreaming to CodeWeavers (WineHQ Bug 45083 is the reference).

---

## Anti-Cheat Compatibility (Ported from dw-proton)

Linux's [dw-proton](https://dawn.wine/) solved ACE anti-cheat execution under Proton. These patches were ported to CrossOver's Wine 11.0:

1. **`ntoskrnl.exe` backports (17 kernel routines)** — Implement/stub functions ACE's kernel driver expects: `KeAcquireGuardedMutex`, `PsGetProcessSessionId`, `PsGetProcessImageFileName`, `SeLocateProcessImageName`, `PsReferencePrimaryToken`, `MmGetPhysicalMemoryRanges`, `PsGetContextThread`, `KeCapturePersistentThreadState`, and more.

2. **`KiUser*Dispatcher` int3 spoof (`kernel32.dll`)** — tpshell hooks `KiUserApcDispatcher`/`KiUserCallbackDispatcher` to detect debuggers. The patch spoofs `GetProcAddress` for these symbols to return an `int3` stub, satisfying the hook without exposing real dispatcher addresses.

3. **`NtDelayExecution` via QPC timing (`ntdll.so`)** — ACE performs timing checks sensitive to sleep granularity. Replacing relative waits with high-resolution QueryPerformanceCounter spin loops avoids anti-cheat timeouts.

---

## Surgical Module Swap Architecture

Instead of compiling and replacing the entire monolithic CrossOver app (which bundles proprietary components, custom Clang builds, and graphics runtimes), the project builds a **minimal 64-bit-only Wine** and swaps **only three core modules**:

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

### The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (e.g., `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`. 

dyld resolves rpaths through the calling binary (`ntdll.so`). Because the minimal build did not carry the custom rpath, `cxcompatdb.so` would silently fail to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

**Fix:** Bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`, ensuring D3DMetal initializes correctly.

---

## Graphics Translation Pipeline

### Recommended Configuration (2026)

| Setting | Value |
|---------|-------|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) — highly recommended |
| **Upscaling** | **TAAU** or **AMD FSR3** on stock DXMT; **DLSS via MetalFX** with the NGX fix |
| **Mods (EFMI)** | ✅ Loads and works |

### Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---------|------|-----------|-------------|-------------|-------|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended.** Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXMT** | *(no flag)* | ⚠️ 2D only | ❌ N/A | N/A | Black/grey screen — no 3D rendering without flag |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter, EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` — white screen |

### Why DXMT + `-force-d3d11` Wins

1. **Thinner translation layer** — DXMT maps D3D11 API calls almost 1:1 to Metal
2. **GPTK4 synergy** — Game Porting Toolkit v4 improves Metal shader compilation and resource management
3. **Mod compatibility** — EFMI's 3DMigoto `d3d11.dll` wrapper correctly chains through DXMT's D3D11 implementation
4. **Stable frame pacing** — No shader compilation stutter (unlike DXVK)
5. **Dramatically lower memory usage** — DXMT uses ~8–12 GB RAM vs D3DMetal's ~16 GB (up to **50% reduction**)

### Measured Performance (M4 Pro, 24 GB, macOS 27.0)

| Metric | D3DMetal (`-force-metal`) | DXMT (`-force-d3d11`) |
|--------|---------------------------|------------------------|
| **RAM Usage** | ~16 GB | ~8–12 GB (fluctuates) |
| **Max Settings FPS** | Playable but lower | **120 fps** |
| **Shader Stutters** | Occasional | Occasional (less frequent) |
| **Upscaling** | DLSS via MetalFX | TAAU / FSR3; DLSS via MetalFX with NGX fix |
| **Mod Support** | ✅ | ✅ |

> **Note:** Base M1–M4 with 16 GB reaches ~45–60 FPS on Medium/Low. Performance is bound by CPU and RAM more than GPU. MacBook Air is supported with 16 GB+ RAM recommended, but expect thermal throttling under sustained load.

---

## FineWine (Standalone) — The Native ARM64 Runtime

FineWine is a standalone menu bar app that manages Wine prefixes, runs programs installed in them, and creates Mac apps for each one. Its Wine runtime is built from this repository:

- **Native ARM64 Wine** — Runs ARM64 Windows programs natively
- **FEX** — x64 and 32-bit x86 emulation (no Rosetta 2 needed)
- **DXMT** — Direct3D 10/11 on Metal
- **MoltenVK** — Vulkan and Direct3D 12 on Metal

### Key Features

- **Prefix management** — Create, clone, import (from CrossOver bottles), export, snapshot, move between drives
- **Per-prefix settings** — Graphics backend, sync mode, Windows version, DPI, DLL overrides, macOS appearance
- **Mac integration** — MetalFX upscaling, Game Mode, Dock progress/notifications, native file dialogs, Mac-styled controls/menus/message boxes
- **Steam Play support** — Via NotProton integration (`scripts/notproton-register.sh`)
- **32-bit support** — Installers and programs work (32-bit games untested)

### Quick Start (Standalone)

1. Download newest **FineWine** zip from [releases](https://github.com/stoicswe/Endfield_FineWine/releases), unzip, move `FineWine.app` to `/Applications`
2. Open it — FineWine lives in the menu bar; manager window opens from there
3. Choose **New Prefix**, pick a profile (Standard, or Arknights: Endfield), give it a name
4. Right-click prefix → **Run Installer…** → select game's Windows installer
5. Start program from list or menu bar; **Make Shortcut App** puts it in `~/Applications/FineWine`

---

## FineWine Patcher — The CrossOver Patch Path

The Patcher turns a copy of **CrossOver 26.3** into a patched build that runs Arknights: Endfield. Your original CrossOver is never changed.

### Quick Start (Patcher)

> **⚠️ Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**.

1. Install [CrossOver 26.3](https://www.codeweavers.com/crossover) (licensed) and Rosetta 2: `softwareupdate --install-rosetta --agree-to-license`
2. Download newest **FineWine Patcher** from [releases](https://github.com/stoicswe/Endfield_FineWine/releases) and open it
3. Choose **Automated Setup…** — creates patched copy (`/Applications/CrossOver_Endfield_Patch.app`), optionally installs GPTK4/D3DMetal 4, asks for Gryphline installer, creates bottle, starts installer
4. Start game from Gryphline launcher in the **patched** app with **Launch with DirectX 11**

### Building from Shell (Alternative)

```bash
./scripts/build-wine.sh all          # 1. Build the patched Wine
./scripts/swap-into-crossover.sh     # 2. Deploy into a copy of CrossOver
./scripts/create-bottle.sh           # 3. Create "Arknights Endfield" bottle, install launcher
open /Applications/CrossOver_Endfield_Patch.app   # 4. Run game from patched app
```

---

## ACE-CORE Regression (October 2026) — Fixed

A late-2026 Endfield update replaced `ACE-BASE.sys` with a new `ACE-CORE*.sys` driver that aborted during `DriverEntry` with `KeBugCheckEx 0x65636157` ("Wace"). 

**Root cause:** The new driver validates the kernel image itself (anti-emulator/anti-hook integrity checks: signature-scan `MmGetVirtualForPhysical`, parse `ntoskrnl.exe`, read `KeServiceDescriptorTableShadow`, read IDT `KiPageFault` entry). Wine cannot satisfy those checks.

**Fix (ported from mary-ext/crossover-wine-endfield):**
1. **`dwproton/0004`** — Sets bits 48–63 of the `DriverInit` return address so ACE's "invoked by kernel?" check passes
2. **`macos/0007`** — Adds `lsass.exe` stub and starts it from `wineboot` (ACE-CORE scans process list for `lsass.exe`)

The game now launches and is playable. A residual `KeBugCheckEx 0x65636154` ("Tace") from a background watchdog thread is **cosmetic** — the user-mode ACE path keeps the game fully playable.

---

## Documentation Structure

### User Guides
| Document | Purpose |
|----------|---------|
| [installation.md](installation.md) | Full requirements, building, deploying, bottle creation, game install, launch, debug logging |
| [graphics-performance.md](graphics-performance.md) | Graphics backends, DX11 rule, optional GPTK4 upgrade |
| [troubleshooting.md](troubleshooting.md) | Common failures and fixes (damaged bundle, white screen, error 1114, etc.) |
| [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) | Memory/CPU/GPU behavior on 16 GB Macs, memory-pressure freeze, optimal settings |
| [notproton.md](notproton.md) | Running Endfield through Steam with NotProton |

### Technical Architecture
| Document | Purpose |
|----------|---------|
| [technical.md](technical.md) | Comprehensive technical overview: Rosetta fixes, anti-cheat patches, module swap, graphics pipeline |
| [13-working-solution.md](13-working-solution.md) | The complete working solution: patches, deployment, graphics lessons learned |
| [