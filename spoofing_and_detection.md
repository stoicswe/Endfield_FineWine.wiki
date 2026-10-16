# Spoofing and Detection — Engineering Reference

## Page Overview

This page documents the **spoofing and detection mechanisms** employed in the Endfield_FineWine project to enable Arknights: Endfield to run on Apple Silicon macOS under CrossOver Wine. It covers the Rosetta 2 bug fixes, ACE anti-cheat spoofing techniques, module detection strategies, and practical implementation guidance.

**Status (2026-09-23):** ✅ Implementation complete. The two Rosetta 2 signal-handling fixes and the dw-proton anti-cheat port are verified working on M4 Pro / M3 / base M4 configurations.

---

## 1. Rosetta 2 Signal-Handling Bug Fixes

Both core fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (in Wine's x86_64 Unix signal handler). They fix bugs in how Apple's **Rosetta 2** translates and raises CPU exceptions for x86_64 instructions on ARM64 hardware.

### Bug 1: Rosetta faults on multi-byte NOP (`0F 1F`) instructions

**Problem:** VMProtect emits multi-byte `0F 1F` NOPs by the hundreds of thousands (e.g. `0F 1F C1` = `nop ecx`). Under standard x86 hardware, these are valid no-op instructions with zero side effects. Under Rosetta 2, some forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling. This resulted in an infinite SEH recursive fault loop ("collided unwind") and stack overflow before the game even loaded.

**Fix:** When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, and displacement) and increment `RIP` past the instruction.

**Result:** VMProtect executes smoothly without crashing. This fix is general — it affects any VMProtect/TenProtect-protected game under CrossOver on Apple Silicon (cf. WineHQ Bug 45083).

### Bug 2: Rosetta mis-classifies privileged instructions (`mov reg, cr3`)

**Problem:** The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues. Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.

**Fix:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

**Result:** ACE's anti-VM check passes completely.

**Files modified:**
- `dlls/ntdll/unix/signal_x86_64.c` — both fixes applied

**Confidence:** [high] — verified on reference M4 Pro / macOS 27.0 / CrossOver 26.3

---

## 2. ACE Anti-Cheat Spoofing

The ACE anti-cheat system requires several Windows kernel APIs and environment checks. The project ports patches from the **dw-proton (Dawn Winery)** Linux Proton fork to CrossOver's Wine 11.0.

### 2.1 Kernel Function Backports (`ntoskrnl.exe`)

17 `ntoskrnl.exe` kernel functions are backported/emulated so ACE's user-mode code can successfully call into the kernel shim. These include:

| Function | Purpose |
|---|---|
| `KeAcquireGuardedMutex` / `KeReleaseGuardedMutex` | Guarded mutex primitives |
| `PsGetProcessSessionId` | Process session metadata |
| `PsGetProcessCreateTimeQuadPart` | Process creation time |
| `PsGetThreadProcess` | Thread-to-process mapping |
| `PsGetProcessImageFileName` | Image filename retrieval |
| `SeLocateProcessImageName` | Process image name location |
| `PsReferencePrimaryToken` | Primary token reference |
| `KeRegisterBugCheckCallback` / `KeDeregisterBugCheckReasonCallback` | Bug check registration |
| `MmGetVirtualForPhysical` / `MmGetPhysicalMemoryRanges` | Memory mapping |
| `PsGetContextThread` / `KeCapturePersistentThreadState` | Thread/state capture |

**Files modified:**
- `dlls/ntoskrnl.exe/ntoskrnl.c` — em-backport implementations
- `dlls/ntoskrnl.exe/ntoskrnl.exe.spec` — export definitions

### 2.2 `KiUser*Dispatcher` Int3 Spoof (`kernel32.dll`)

ACE resolves `KiUserApcDispatcher` and `KiUserCallbackDispatcher` via `GetProcAddress` to install hooks and probe the environment. The patch returns a naked `int3` (`0xCC`) stub instead of the real address, defeating the probe.

**Gate:** `#ifdef __x86_64__` — only compiles into an x86_64 Wine build (the DIY FOSS build path). A native arm64 CrossOver Wine would not include it.

**Env override:** `PROTON_ENABLE_INT3_HACK=1` forces enable regardless of process name.

**Process name gate:** Matches `Endfield.exe` OR `EM-Win64-Shipping.exe` (via `wcsicmp`).

**File modified:**
- `dlls/kernel32/module.c` — int3-stub implementation

**Confidence:** [high] — verified on Linux dw-proton; compiles into CrossOver's x86_64 build

### 2.3 `NtDelayExecution` QPC Timing Reimplementation (`ntdll.so`)

ACE performs timing checks sensitive to sleep granularity. The patch reimplements relative waits using `QueryPerformanceCounter` + busy-select, avoiding anti-cheat timeouts.

**File modified:**
- `dlls/ntdll/unix/sync.c` — QPC-based timing implementation

**Confidence:** [high] — validated on Linux x86_64; Rosetta 2 timing divergence is a known risk (see [08](08-risks-unknowns-open-questions.md) risk #4)

---

## 3. Module Detection and Swap Architecture

Instead of replacing the entire CrossOver app, the project builds a **minimal 64-bit-only Wine** and swaps **only three core modules** into CrossOver:

| Module | CrossOver Location | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

### 3.1 The `LC_RPATH` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (e.g., `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

**Problem:** The minimal build did not carry the custom rpath, so `cxcompatdb.so` silently failed to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

**Fix:** Bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`:

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

Then ad-hoc re-sign:

```bash
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

**Verification:** Every process logs `set_graphics_backend using d3dmetal as the graphics backend`, and DX11 device creation succeeds.

### 3.2 Why Only 3 Modules?

The anti-cheat and Rosetta fixes are the only modules that need surgical replacement. CrossOver already provides:
- D3DMetal / DXMT graphics translation
- Fonts, TLS, audio libraries
- Window management
- Other DLLs the game needs

Swapping only the 3 core modules keeps the bundle size manageable and avoids breaking CrossOver's proprietary components, custom Clang builds, and graphics runtimes.

---

## 4. Practical: Building and Deploying the Patched Wine

### 4.1 Build Dependencies

| Component | Requirement |
|---|---|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from codeweavers.com |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | `brew.sh` (Apple Silicon, `/opt/homebrew`) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4 |

### 4.2 Cloning and Building Locally

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# One-shot build (deps -> fetch -> patch -> configure -> build)

./scripts/build-wine.sh all

# Or step by step:

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # git apply all 24 patches
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64`
./scripts/build-wine.sh build      # make -j
```bash

**Notes:**
- **No `cx-llvm` / `win32on64` needed.** Endfield is 64-bit only, so this builds a 64-bit-only Wine with the standard toolchain — sidestepping the (now-unavailable) patched CrossOver clang.
- The build is intentionally **minimal** (no bundled fonts/TLS/graphics libs). That's fine: we swap only 3 core modules into CrossOver, which already provides everything else.
- The patch set and what each patch does: [patches/README.md](../patches/README.md)

### 4.3 Deploy into CrossOver — Scripted (Recommended)

```bash
./scripts/swap-into-crossover.sh
```bash

This copies `/Applications/CrossOver.app` into a staging folder, swaps in the patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` points at it — see [graphics-performance.md](graphics-performance.md)), re-seals the whole bundle with an ad-hoc signature, verifies it, and moves it into place as `/Applications/CrossOver_Endfield_Patch.app`. It also creates a double-clickable **`Arknights Endfield.app`** beside it that launches the game directly (step 5).

### 4.4 Deploy into CrossOver — Manual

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

# ntdll.so needs CrossOver's lib64 rpath (cxcompatdb -> gnutls -> D3DMetal),

# then an ad-hoc signature

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle ad-hoc (nested CodeWeavers signatures and the app's

# entitlements are kept) and verify it BEFORE the first launch — a bundle with

# a broken seal gets flagged as "damaged" and every binary in it is killed.

xattr -drs com.apple.quarantine "$APP"; xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

**Why re-seal instead of stripping the seal:** [05-swapping-into-crossover.md → Verified recipe](05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4).

### 4.5 Create the Bottle and Install the Game

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```bash

Then install the Gryphline launcher into it: download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com), use CrossOver → **Arknights Endfield** → *Install Application into Bottle* (or `/Applications/CrossOver_Endfield_Patch.app/Contents
