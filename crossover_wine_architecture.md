# Endfield_FineWine — CrossOver Wine Architecture

## Engineering Reference: CrossOver Wine Architecture

**Current Status**: ✅ Working on Apple Silicon macOS (M-series, macOS 26.5+/27.0)

**Last Updated**: 2026-09-23

---

## 1. Overview

This page provides a comprehensive technical overview of the CrossOver Wine architecture as it relates to **Arknights: Endfield** compatibility on Apple Silicon macOS. It covers the Wine fork, module swapping mechanism, Rosetta 2 translation layer, graphics backends, and anti-cheat integration.

**Key Components**:
- Patched Wine 11.0 x86_64 under Rosetta 2
- Three surgically swapped modules (ntdll.so, kernel32.dll, ntoskrnl.exe)
- Graphics backend selection (D3DMetal, DXMT, DXVK)
- ACE anti-cheat port from dw-proton project
- Two Rosetta 2 signal-handling bug fixes

---

## 2. Wine Architecture on Apple Silicon

### 2.1 x86_64 under Rosetta 2

CrossOver Wine on Apple Silicon is an **x86_64 build translated by Rosetta 2** to arm64. The complete architecture flow is:

```mermaid
flowchart TD
    Windows_API["Windows API Calls"] --> Wine_Wineloader["Wine x86_64 Wine Loader"]
    Wine_Wineloader --> Rosetta2["Rosetta 2 (x86_64 → arm64 Translation)"]
    Rosetta2 --> arm64_CPU["Apple Silicon ARM64 CPU"]
    arm64_CPU --> Metal["Metal Graphics Stack"]
    Metal --> D3DMetal["D3DMetal.framework"]
    Metal --> DXMT["DXMT (D3D11→Metal)"]
    Metal --> DXVK["DXVK → MoltenVK → Metal"]
```bash

**Confidence**: [high] — Verified through binary inspection and `file` commands on CrossOver binaries.

### 2.2 `win32on64` — 32-bit Code Support

CrossOver uses a **custom `win32on64` scheme** to run 32-bit Windows code inside a 64-bit macOS process. This relies on:

- Catalina-era kernel feature: 32-bit code segment inside 64-bit process
- `i386 LDT (local descriptor table)` / `i386_set_ldt`
- Custom-patched Clang/LLVM that emits thunk code for 32/64-bit boundary marshaling

**Status**: 32-bit bottles are being dropped in CrossOver 27 in favor of 64-bit only. Endfield is 64-bit only, so `win32on64` is not required.

**Confidence**: [high] — CONFIRMED via Gcenx/wine-on-mac and CodeWeavers documentation.

### 2.3 Bundle Layout

The CrossOver application bundle structure relevant to Endfield:

```text
/Applications/CrossOver_Endfield_Patch.app/
└── Contents/
    └── SharedSupport/
        └── CrossOver/                      ← CX_ROOT
            ├── bin/                        ← wineloader, wineserver
            ├── lib/wine/                   ← 32-bit PE + .so libraries
            ├── lib64/wine/                 ← 64-bit PE + .so libraries
            │   └── apple_gpt/              ← GPTK / D3DMetal payload
            ├── lib64/libMoltenVK.dylib
            └── etc/CrossOver.conf          ← Bottle defaults
```text

**Confidence**: [high] — Verified through direct inspection of patched app bundles.

---

## 3. Module Swapping Mechanism

Instead of replacing the entire CrossOver app, a **minimal 64-bit-only Wine** is built and only **three core modules** are swapped into CrossOver:

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain **stock CodeWeavers binaries**.

### 3.1 The `LC_RPATH` Dependency

Critical finding: CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends. `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

**Problem**: Minimal Wine builds lacked the custom rpath, causing `cxcompatdb.so` to silently fail, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

**Solution**: Scripts bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`, ensuring D3DMetal initializes correctly.

**Confidence**: [high] — Verified through log analysis and `otool -L` output.

**Command used**:
```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

---

## 4. Rosetta 2 Bug Fixes

Two novel Rosetta 2 signal-handling fixes were discovered and applied to `dlls/ntdll/unix/signal_x86_64.c`:

### 4.1 Bug 1: Rosetta faults on multi-byte NOP (`0F 1F`)

**Problem**: VMProtect emits multi-byte `0F 1F` NOPs by the hundreds of thousands. Under Rosetta 2, some forms erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling and resulting in infinite recursive fault loops ("collided unwind") and stack overflow.

**Fix**: When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, and displacement) and increment `RIP` past the instruction.

**Result**: VMProtect executes smoothly without crashing. ✅ Stage 1 cleared.

### 4.2 Bug 2: Rosetta mis-classifies privileged instructions (`mov reg, cr3`)

**Problem**: The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, this causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches this and continues. Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code and aborted with "driver error 13".

**Fix**: In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

**Result**: ACE's anti-VM check passes completely. ✅ ACE driver check cleared.

**Both fixes are general CrossOver-on-Apple-Silicon bugs** and are worth upstreaming to CodeWeavers (with Bug 45083 as reference).

---

## 5. Anti-Cheat Port (from dw-proton)

Port of Linux dw-proton (Dawn Winery) anti-cheat patches to CrossOver's Wine 11.0:

### 5.1 `ntoskrnl.exe` backports (17 kernel routines)

ACE communicates with its Windows kernel driver (`ACE-BASE.sys`) which expects standard NT kernel exports. Backported implementations and stubs for missing functions:

| Function | Status |
|----------|--------|
| `KeAcquireGuardedMutex` | implement |
| `KeReleaseGuardedMutex` | implement |
| `PsGetProcessSessionId` | implement |
| `PsGetProcessCreateTimeQuadPart` | implement |
| `PsGetThreadProcess` | implement |
| `PsGetProcessImageFileName` | implement |
| `SeLocateProcessImageName` | implement |
| `PsReferencePrimaryToken` | implement |
| `KeRegisterBugCheckCallback` | stub |
| `KeRegisterBugCheckReasonCallback` | stub |
| `KeDeregisterBugCheckReasonCallback` | stub |
| `MmGetVirtualForPhysical` | semi-stub |
| `PsGetContextThread` | implement (no arch `#ifdef`) |
| `create_process_object` fix | fix in `ntoskrnl.c` |
| `MmGetPhysicalMemoryRanges` | implement |
| `PsGetProcessPeb` | implement |

**Confidence**: [high] — Verified against patch filenames and `ntoskrnl.exe.spec`.

### 5.2 `KiUser*Dispatcher` int3 spoof (`kernel32.dll`)

**tpshell** (VMProtect/TenProtect in `EndfieldBase.dll`) hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to detect debugger presence and intercept dispatchers. The patch spoofs `GetProcAddress` for these symbols to return an `int3` stub, satisfying the hook without exposing real dispatcher addresses.

**Patch location**: `dlls/kernel32/module.c` — gated by `#ifdef __x86_64__` and process name matching (`Endfield.exe` or `EM-Win64-Shipping.exe`).

**Confidence**: [high] — Verbatim from patch code.

### 5.3 `NtDelayExecution` via QPC timing (`ntdll.so`)

ACE performs timing checks sensitive to sleep granularity. Replacing relative waits with high-resolution QueryPerformanceCounter (QPC) spin loops avoids anti-cheat timeouts.

**Patch location**: `dlls/ntdll/unix/sync.c`.

**Confidence**: [high] — Verbatim from patch code.

### 5.4 ACE-CORE regression (Oct 2026)

A late-2026 Endfield update replaced `ACE-BASE.sys` with new `ACE-CORE*.sys` driver that aborts during `DriverEntry` when return address bits are not set correctly. Fixed by:

1. `dwproton/0004` — OR bits 48-64 of return address on stack before jumping to `DriverInit`
2. `macos/0007` — Add `lsass.exe` stub and start it from `wineboot`

**Status**: Fix ported into `patches/x64/stage2-dwproton/ace-core/` — see `14-ace-core-regression.md` for full details.

---

## 6. Graphics Translation Pipeline

### 6.1 Recommended Configuration (October 2026)

| Setting | Value | Notes |
|---------|-------|-------|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) | Recommended. DXMT is independent of D3DMetal/GPTK payload |
| **Launch Flag** | `-force-d3d11` | Required. Game defaults to DX12/Vulkan; DX12 white-screens under CrossOver |
| **GPTK Patch** | v4 (optional) | Upgrades D3DMetal 3.0 → 4.0; performance gains (120 FPS, ~50% less RAM) |
| **Upscaling** | TAAU or AMD FSR3 on stock DXMT | DLSS broken until NGX fix included |
| **MSync** | On (default) | Mach semaphore sync; 23x faster mutex/semaphore ops |

**Confidence**: [high] — Based on measured performance on M4 Pro / macOS 27.0.

### 6.2 Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---------|------|-----------|-------------|-------------|-------|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | Recommended. Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but lower FPS than DXMT |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` — white screen |

**Confidence**: [high] — Based on measured performance data.

### 6.3 DXMT DLSS Compatibility

**Stock CrossOver 26.3 / DXMT 0.80**: Use TAAU or AMD FSR3. DLSS broken due to NGX resource-parameter bug.

**DXMT with NGX fix** (proposed in [3Shain/dxmt#235]): DLSS upscaling through MetalFX works.

**FineWine 1.2.3**: Does not ship the DXMT NGX fix. DLSS unavailable until fix included in CrossOver release.

**Confidence**: [high] — Based on issue tracking and PR status.

---

## 7. Build and Deployment Pipeline

### 7.1 Building the Patched Wine

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# Build patched Wine (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all
```bash

**Or step by step**:
```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Git apply all 24 patches
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64`
./scripts-build-wine.sh build      # make -j
```yaml

**Dependencies** (Homebrew):
- `bison` (≥ 3.0, must be first on PATH)
- `flex`
- `mingw-w64`
- `meson`
- `pkg-config`
- `git`
- `make`
- `freetype`
- `gnut
