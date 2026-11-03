# CrossOver Wine Architecture

## Overview

This document details the architecture of CrossOver's Wine implementation on macOS, with specific focus on how the Endfield_FineWine project leverages and modifies it to run **Arknights: Endfield** on Apple Silicon Macs.

**CrossOver** (CodeWeavers) is a commercial Wine distribution that enables Windows applications and games to run on macOS and Linux without requiring a Windows license. For Apple Silicon Macs, CrossOver's Wine operates as an **x86_64 build translated by Rosetta 2** to arm64, with a unique `win32on64` scheme for 32-bit code compatibility.

> **Key insight:** Endfield_FineWine does **not** replace CrossOver's entire Wine implementation. Instead, it performs a **surgical module swap** — replacing only three core modules while leaving all other components (graphics, audio, fonts, TLS) intact.

---

## Architecture Layers

```json
┌─────────────────────────────────────────────────────────────┐
│                    Arknights: Endfield                       │
│                    (Unity IL2CPP, 64-bit)                    │
└──────────────────────┬──────────────────────────────────────┘
                       │ Windows API Calls
                       ▼
┌─────────────────────────────────────────────────────────────┐
│                     Wine (x86_64)                            │
│  ┌─────────────────┐  ┌──────────────────┐                  │
│  │  ntdll.so       │  │  kernel32.dll    │                  │
│  │  (signal fixes) │  │  (int3 spoof)    │                  │
│  └─────────────────┘  └──────────────────┘                  │
│  ┌─────────────────────────────────────────────────────┐    │
│  │           ntoskrnl.exe (17 backports)                │    │
│  └─────────────────────────────────────────────────────┘    │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│                    Rosetta 2 Translation                     │
│                 (x86_64 → arm64 at runtime)                  │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────────────┐
│                  Apple Silicon GPU (Metal)                   │
│   ← D3DMetal / DXMT / DXVK+MoltenVK graphics backends       │
└─────────────────────────────────────────────────────────────┘
```text

---

## How CrossOver's Wine Differs from Standard Wine

CrossOver's Wine is a **fork of upstream Wine** with CodeWeavers-specific patches. Understanding these differences is critical when porting patches from other projects like dw-proton.

| Feature | CrossOver (macOS) | Proton (Linux) | Upstream Wine |
|---------|-------------------|----------------|---------------|
| 32-on-64 | `win32on64` + custom Clang thunks | Classic multilib / WoW64 | Standard WoW64 |
| GUI driver | Mature `winemac.drv` (Cocoa/Quartz/Metal) | `winex11.drv` / `winewayland.drv` | `winex11.drv` |
| Graphics | **D3DMetal** (DX→Metal directly), DXMT, DXVK+MoltenVK | DXVK / VKD3D over native Vulkan | Platform-dependent |
| Sync | **MSync** (kqueue / Mach semaphores) | esync/fsync (eventfd / futex) | Platform-dependent |
| App/anti-cheat hacks | CrossOver-specific | Proton/dw-proton-specific | Community contributions |

### The `win32on64` Innovation

Apple removed all 32-bit code and libraries starting with macOS 10.15 Catalina. CrossOver's answer is `win32on64`:

- Runs 32-bit x86 Windows code **inside a single 64-bit macOS process**
- Relies on a kernel feature allowing a **32-bit code segment inside a 64-bit process**, set up via the **i386 LDT** (local descriptor table)
- All of Wine's own support code and every macOS dependency library stay **64-bit**; only guest Windows code runs 32-bit
- Requires a **custom-patched Clang/LLVM** that emits **thunk code** to marshal calls across the 32/64-bit boundary

> ⚠️ **For Endfield specifically:** The game is **64-bit only** (`Endfield.exe` loads at `0x140000000`). This means `win32on64`/`cx-llvm` are **not needed** — a 64-bit-only Wine builds with the standard toolchain, sidestepping the (now-unavailable) patched CrossOver clang.

---

## The Three Swapped Modules

Endfield_FineWine builds a minimal 64-bit-only Wine and swaps only three core modules into a copy of CrossOver:

| Module | CrossOver Location | Contains |
|--------|-------------------|----------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes + `NtDelayExecution` QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

### The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends. `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

dyld resolves rpaths through the calling binary (`ntdll.so`). Because the minimal build did not carry the custom rpath, `cxcompatdb.so` would silently fail to load, falling back to WineD3D and producing error `80004005`.

**The fix** (automated in `swap-into-crossover.sh`):

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

---

## The Rosetta 2 Signal Handling Fixes

Both core fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (in Wine's x86_64 Unix signal handler). They fix bugs in how Apple's **Rosetta 2** translates and raises CPU exceptions for x86_64 instructions on ARM64 hardware.

### Bug 1: Rosetta faults on a multi-byte NOP (`0F 1F`)

**Problem:** VMProtect emits multi-byte `0F 1F` NOPs by the hundreds of thousands (e.g., `0F 1F C1` = `nop ecx`). Under standard x86 hardware, these are valid no-op instructions. Under Rosetta 2, some forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling and an infinite recursive fault loop.

**Fix:** When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, and displacement) and increment `RIP` past the instruction.

```c
case 0x1F:  /* multi-byte NOP */
    /* Decode the NOP length and skip it */
    rip += get_instruction_length(ctx);
    break;
```text

### Bug 2: Rosetta mis-classifies privileged instructions (`mov reg, cr3`)

**Problem:** The ACE kernel driver reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`, causing ACE to receive the wrong exception code and abort with "driver error 13".

**Fix:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

```c
if (is_privileged_instr(faulting_address)) {
    deliver_exception(EXCEPTION_PRIV_INSTRUCTION);
    return;
}
```text

---

## The Anti-Cheat Port (from Linux dw-proton)

Linux's [dw-proton (Dawn Winery)](https://dawn.wine/) solved ACE anti-cheat execution under Proton. These patches were ported to CrossOver's Wine 11.0:

### 1. `ntoskrnl.exe` backports (17 kernel routines)

ACE communicates with its Windows kernel driver (`ACE-BASE.sys`) which expects standard NT kernel exports. Backported implementations and stubs include:

- **Guarded mutex primitives:** `KeAcquireGuardedMutex`, `KeReleaseGuardedMutex`
- **Process and session metadata:** `PsGetProcessSessionId`, `PsGetProcessCreateTimeQuadPart`, `PsGetThreadProcess`, `PsGetProcessImageFileName`, `SeLocateProcessImageName`
- **Token & security:** `PsReferencePrimaryToken`
- **Bug check callbacks:** `KeRegisterBugCheckCallback`, `KeRegisterBugCheckReasonCallback`, `KeDeregisterBugCheckReasonCallback`
- **Memory & thread tracking:** `MmGetVirtualForPhysical`, `MmGetPhysicalMemoryRanges`, `PsGetContextThread`, `KeCapturePersistentThreadState`

### 2. `KiUser*Dispatcher` int3 spoof (`kernel32.dll`)

**tpshell** (VMProtect/TenProtect in `EndfieldBase.dll`) hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to detect debugger presence and intercept dispatchers. The patch spoofs `GetProcAddress` for these symbols to return an `int3` stub, satisfying the hook without exposing real dispatcher addresses.

```c

# ifdef __x86_64__

if (needs_int3_hack() &&
    (strcmp(function,"KiUserApcDispatcher")==0 || strcmp(function,"KiUserCallbackDispatcher")==0))
{
    FIXME("HACK: returning int3 stub instead of %s\n", function);
    return (FARPROC)&int3_stub;
}

# endif

```html

### 3. `NtDelayExecution` via QPC timing (`ntdll.so`)

ACE performs timing checks sensitive to sleep granularity. Replacing relative waits with high-resolution QueryPerformanceCounter (QPC) spin loops avoids anti-cheat timeouts.

```c
else if (timeout->QuadPart < 0) {
    timeout_t when = -timeout->QuadPart, diff;
    LARGE_INTEGER now;
    NtQueryPerformanceCounter(&now, NULL);
    when += now.QuadPart;
    for (;;) {
        struct timeval tv;
        NtQueryPerformanceCounter(&now, NULL);
        diff = (when - now.QuadPart + 9) / 10;
        if (diff <= 0) break;
        tv.tv_sec = diff / 1000000;
        tv.tv_usec = diff % 1000000;
        if (select(0, NULL, NULL, NULL, &tv) != -1) break;
    }
}
```sql

---

## Building CrossOver's Wine from Source

### Dependencies

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4 |

### Build Script

```bash

# One shot: deps -> fetch source -> apply patches -> configure -> build

./scripts/build-wine.sh all

# Or step by step:

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB), git-init it
./scripts/build-wine.sh apply      # git apply all patches
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```python

### Key Build Notes

- **No `cx-llvm` / `win32on64` needed.** Endfield is 64-bit only, so a 64-bit-only Wine builds with the **standard toolchain**.
- The build is intentionally **minimal** (no bundled fonts/TLS/graphics libs). This is fine: we swap only 3 core modules into CrossOver, which already provides everything else.
- The build scripts render a live dashboard in the terminal. Piped output / CI gets the plain log instead — set `NO_UI=1` to force it.

---

## Swapping Modules into CrossOver

### Scripted Deployment (Recommended)

```bash
./scripts/swap-into-crossover.sh
```bash

This copies `/Applications/CrossOver.app` into a staging folder, swaps in the patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` points at it), re-seals the whole bundle with an ad-hoc signature, verifies it, and moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

### Manual Deployment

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

# ntdll.so needs CrossOver's lib64 rpath, then an ad-hoc signature

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle ad-hoc and verify it BEFORE the first launch

xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### Code-Signing After Modification

SIP does **not** protect `CrossOver.app` — you do not need `csrutil disable` to patch it. The real barriers are:

1. **Code-signing integrity** of the bundle
2. **Gatekeeper/quarantine**

The verified recipe (2026-09, CrossOver 26.3.0 / macOS 27.0 / M4):

```bash

# On a fresh copy that has never been launched

xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
xattr -rd  com.apple.FinderInfo  CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app
codes
