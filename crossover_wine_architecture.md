# CrossOver Wine Architecture — Endfield_FineWine

> **Section:** Engineering Reference · **Status:** ✅ Working (verified 2026-09-23) · **Last updated:** 2026-09-23

This page documents the **CrossOver Wine architecture** as modified by Endfield_FineWine to run *Arknights: Endfield* on Apple Silicon macOS. It covers the foundation (CrossOver's Wine on macOS), the patch architecture (Rosetta 2 fixes + dw-proton anti-cheat port), the surgical module swap, the dependency chain, and the graphics translation pipeline.

---

## Table of Contents

1. [Overview](#overview)
2. [CrossOver Wine on macOS: The Foundation](#crossover-wine-on-macos-the-foundation)
3. [Patch Architecture: Two Stages](#patch-architecture-two-stages)
4. [The Surgical Module Swap](#the-surgical-module-swap)
5. [Dependency Chain: LC_RPATH and cxcompatdb](#dependency-chain-lc_rpath-and-cxcompatdb)
6. [Graphics Translation Pipeline](#graphics-translation-pipeline)
7. [Build & Deployment Architecture](#build--deployment-architecture)
8. [Code Structure](#code-structure)
9. [Troubleshooting](#troubleshooting)
10. [Related Documentation](#related-documentation)

---

## Overview

Endfield_FineWine does **not** redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game. It provides:

| Component | Type | License |
|---|---|---|
| `patches/` | Wine source modifications | LGPL-2.1-or-later (Wine's license) |
| `scripts/` | Build, swap, bottle, launch automation | MIT |
| `docs/` | Documentation | MIT |
| `patcher-app/` | GUI patcher (FineWine Patcher.app) | MIT |

The patched Wine modules are bundled into `FineWine Patcher.app` (built artifacts) alongside MoltenVK (Apache-2.0). You bring your own licensed copies of CrossOver, GPTK, and the game.

**What this is:** a set of patches to CrossOver's (LGPL) Wine, plus scripts and documentation to build and deploy them. It does **not** bypass anti-cheat — it adjusts the CrossOver environment so Endfield's anti-cheat services run uninterupted, and optimizes DX11/Vulkan → D3DMetal translation.

---

## CrossOver Wine on macOS: The Foundation

### Architecture Stack

```json
Windows API (Endfield.exe)
        │
        ▼
Wine (x86_64) — CrossOver 26.3 fork, Wine 11.0
        │
        ├─ Rosetta 2 (x86_64 → arm64 translation)
        │
        ├─ win32on64 (32-bit guest code in 64-bit process)
        │
        ├─ graphics: D3DMetal / DXMT / DXVK+MoltenVK → Metal
        │
        └─ sync: MSync (kqueue / Mach semaphores)
```text

### Key Architectural Facts

| Fact | Detail |
|---|---|
| **Wine base** | CrossOver 26.3 = Wine 11.0 + NTSync |
| **Binary arch** | x86_64, runs under **Rosetta 2** on Apple Silicon |
| **32-bit support** | `win32on64` (32-bit guest in 64-bit process) — **dropped in CrossOver 27** |
| **Compiler** | CodeWeavers patched clang/LLVM (required for `--enable-win32on64`) |
| **GUI driver** | `winemac.drv` (Cocoa/Quartz/Metal) |
| **Sync** | MSync (kqueue / Mach semaphores) |

### Bundle Layout

```text
/Applications/CrossOver.app/
└── Contents/
    └── SharedSupport/
        └── CrossOver/                      ← CX_ROOT (runtime)
            ├── bin/                        ← added to PATH
            │   ├── wine                    (wineloader)
            │   ├── wine64
            │   ├── wine64-preloader
            │   ├── wineserver              (per-prefix daemon)
            │   └── wineloader
            ├── lib/wine/                   ← 32-bit-side PE + .so
            ├── lib64/wine/                 ← 64-bit-side PE + .so
            │   └── apple_gpt/              ← GPTK / D3DMetal payload
            ├── lib64/libMoltenVK.dylib
            └── etc/CrossOver.conf          ← [Bottle Defaults]/[EnvironmentVariables]
```bash

Runtime environment:

```bash
CX_ROOT      = /Applications/CrossOver.app/Contents/SharedSupport/CrossOver
PATH        += .../SharedSupport/CrossOver/bin
WINESERVER   = .../bin/wineserver
WINELOADER   = .../bin/wineloader
DYLD_LIBRARY_PATH = .../lib64
```yaml

### Bottles (Prefixes)

Bottles live at `~/Library/Application Support/CrossOver/Bottles/<name>/` with:

- `cxbottle.conf` — bottle configuration (graphics backend, environment variables)
- `*.reg` — per-bottle registry (Wine spoofs, DLL overrides)
- `drive_c/` — the Windows filesystem
- `dosdevices/` — drive mappings (`z: -> /`)

---

## Patch Architecture: Two Stages

The fix spans **two stages**, each addressing a different failure layer.

### Stage 1 — Rosetta 2 Signal Handling Fixes (macOS-specific)

Both fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (Wine's x86_64 Unix signal handler). They fix bugs in how Apple's **Rosetta 2** translates and raises CPU exceptions for x86_64 instructions on ARM64 hardware.

#### Bug 1: Rosetta faults on a multi-byte NOP (`0F 1F`)

| | |
|---|---|
| **Problem** | VMProtect emits multi-byte `0F 1F` NOPs by the hundreds of thousands (e.g. `0F 1F C1` = `nop ecx`). Under standard x86 hardware these are valid no-ops with zero side effects. Under Rosetta 2, some forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling → infinite SEH recursive fault loop ("collided unwind") and stack overflow before the game even loads. |
| **Fix** | When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, and displacement) and increment `RIP` past the instruction. |
| **Result** | VMProtect executes smoothly without crashing. |

#### Bug 2: Rosetta mis-classifies privileged instructions (`mov reg, cr3`)

| | |
|---|---|
| **Problem** | The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-VM probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues. Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**. |
| **Fix** | In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior. |
| **Result** | ACE's anti-VM check passes completely. |

**Both are general CrossOver-on-Apple-Silicon bugs** (they affect any VMProtect/TenProtect/kernel-anti-cheat title, cf. WineHQ Bug 45083) and are worth reporting to CodeWeavers.

### Stage 2 — Anti-Cheat Port (from Linux dw-proton)

Linux's [dw-proton (Dawn Winery)](https://dawn.wine/) solved ACE anti-cheat execution under Proton. We ported these patches to CrossOver's Wine 11.0:

| Patch | File | Purpose |
|---|---|---|
| **ntoskrnl.exe backports (17 kernel routines)** | `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | ACE communicates with its Windows kernel driver (`ACE-BASE.sys`) which expects standard NT kernel exports. Backported implementations and stubs for missing functions. |
| **KiUser*Dispatcher int3 spoof** | `dlls/kernel32/module.c` | **tpshell** (VMProtect/TenProtect in `EndfieldBase.dll`) hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to detect debugger presence. The patch spoofs `GetProcAddress` for these symbols to return an `int3` stub, satisfying the hook without exposing real dispatcher addresses. |
| **NtDelayExecution via QPC timing** | `dlls/ntdll/unix/sync.c` | ACE performs timing checks sensitive to sleep granularity. Replacing relative waits with high-resolution QueryPerformanceCounter (QPC) spin loops avoids anti-cheat timeouts. |

**17 `ntoskrnl.exe` kernel backports:**

```bash
KeAcquireGuardedMutex, KeReleaseGuardedMutex,
PsGetProcessSessionId, PsGetProcessCreateTimeQuadPart, PsGetThreadProcess,
PsGetProcessImageFileName, SeLocateProcessImageName,
PsReferencePrimaryToken,
KeRegisterBugCheckCallback, KeRegisterBugCheckReasonCallback,
KeDeregisterBugCheckReasonCallback,
MmGetVirtualForPhysical, MmGetPhysicalMemoryRanges,
PsGetContextThread, KeCapturePersistentThreadState
```text

---

## The Surgical Module Swap

Instead of compiling and replacing the entire monolithic CrossOver app (which bundles proprietary components, custom Clang builds, and graphics runtimes), we build a **minimal 64-bit-only Wine** and swap **only three core modules**:

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

### Manual Swap Recipe

```bash

# Copy CrossOver (must be 26.3) so the original stays intact

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules (move the originals aside as backups)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# ntdll.so needs CrossOver's lib64 rpath (cxcompatdb -> gnutls -> D3DMetal), then an ad-hoc signature

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle ad-hoc (nested CodeWeavers signatures and the app's entitlements are kept)

xattr -drs com.apple.quarantine "$APP"; xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### Code-Signing After Modification

Editing binaries inside a signed `.app` invalidates the bundle seal (`CodeResources`). Under **hardened runtime + library validation**, replacement dylibs not signed by Apple or the **same Team ID** won't load.

**Verified recipe (2026-09, CrossOver 26.3.0 / macOS 27.0 / M4):**

```bash

# on a fresh copy that has never been launched

xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
xattr -rd  com.apple.FinderInfo  CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app
codesign --verify --deep --strict CrossOver_Endfield_Patch.app  # must pass before first launch
```text

- Nested binaries keep CodeWeavers' Developer ID signatures. `bin/wineloader` and `bin/wineserver` carry `com.apple.security.cs.disable-library-validation`, so they load the ad-hoc-signed `ntdll.so`.
- The swapped PE modules (`kernel32.dll`, `ntoskrnl.exe`) need no signature of their own — stock CrossOver's PE files have none; the bundle seal covers them.
- GPTK
