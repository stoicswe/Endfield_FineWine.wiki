# dwproton_ace_patches

> **dwproton** is the Proton‑style fork of Wine that implements the **Anti‑Cheat Expert (ACE)** patches required for **Arknights: Endfield** to launch on Linux and macOS.  
> The patches are applied to a custom‑built CrossOver Wine (x86_64 under Rosetta 2) and then swapped into a copy of `CrossOver.app`.  
> This page documents the exact patches, how they are applied, and how to use the resulting Wine build.

---

## Table of Contents

1. [Overview](#overview)  
2. [The dw‑proton ACE patches](#the-dw-proton-ace-patches)  
   1. [Int3‑stub hack (misc/0009+0010)](#int3-stub-hack)  
   2. [ntoskrnl em‑backports](#ntoskrnl-em-backports)  
   3. [NtDelayExecution QPC reimplementation](#nt-delayexecution-qpc-reimplementation)  
   4. [Historical wintrust bypass (removed)](#historical-wintrust-bypass)  
3. [Applying the patches](#applying-the-patches)  
4. [Using the patched Wine](#using-the-patched-wine)  
5. [Troubleshooting](#troubleshooting)  
6. [See also](#see-also)  

---

## Overview

Arknights: Endfield ships a **kernel driver (`ACE‑BASE.sys`)** and a **user‑mode ACE component** that probe the Wine environment for signs of Wine or a virtual machine.  
If the environment is detected, ACE aborts with **“driver error 13”** (or a similar kernel‑level bugcheck).  

dw‑proton supplies **four** patches that:

1. **Spoof the `KiUser*Dispatcher` entry points** so ACE’s dispatcher‑hook cannot detect Wine.  
2. **Implement the missing `ntoskrnl.exe` kernel functions** that ACE calls during initialization.  
3. **Replace relative `NtDelayExecution` waits** with high‑resolution `QueryPerformanceCounter` busy‑waits.  
4. **Bypass wintrust signature checks** (historical; removed from the current tree).

These patches are **not** part of upstream Wine; they live in the dw‑proton submodule `dawn-winery/wine-dwproton` and are applied to a **custom‑built CrossOver Wine** (x86_64 under Rosetta 2).

---

## The dw‑proton ACE patches

### Int3‑stub hack (misc/0009+0010)

**File:** `dlls/kernel32/module.c`  
**Purpose:** Return a naked `int3` (`0xCC`) stub for `KiUserApcDispatcher` and `KiUserCallbackDispatcher` instead of the real dispatcher address.  

**Why it matters:** ACE resolves these ntdll dispatcher symbols via `GetProcAddress`. If the real address is supplied, ACE can read the dispatcher’s contents and abort. The `int3` stub defeats that detection while still allowing the dispatcher to be called.

```c

# ifdef __x86_64__

static BOOL needs_int3_hack(void)
{
    static volatile int cache = -1;
    if (cache == -1) {
        const WCHAR *p, *name = NtCurrentTeb()->Peb->ProcessParameters->ImagePathName.Buffer;
        WCHAR env[8];
        BOOL ret;

        if ((p = wcsrchr(name, L'/'))) name = p + 1;
        if ((p = wcsrchr(name, L'\\'))) name = p + 1;

        ret = (!wcsicmp(name, L"Endfield.exe")) ||
              (!wcsicmp(name, L"EM-Win64-Shipping.exe"));

        if (GetEnvironmentVariableW(L"PROTON_ENABLE_INT3_HACK", env, ARRAY_SIZE(env)) &&
            _wtoi(env) == 1)
            ret = TRUE;

        cache = ret;
    }
    return cache;
}

static void __attribute__((naked)) int3_stub(void)
{
    asm("int3\nint3\nint3\nint3\n");
}

# ifdef __x86_64__

    if (needs_int3_hack() &&
        (strcmp(function, "KiUserApcDispatcher") == 0 ||
         strcmp(function, "KiUserCallbackDispatcher") == 0)) {
        FIXME("HACK: returning int3 stub instead of %s\\n", function);
        return (FARPROC)&int3_stub;
    }

# endif

```python

**Key points**

- Guarded by `#ifdef __x86_64__` – only compiles into an x86_64 Wine build (the Rosetta‑translated build used by CrossOver).  
- Process name must be `Endfield.exe` **or** `EM-Win64-Shipping.exe`.  
- Can be forced with environment variable `PROTON_ENABLE_INT3_HACK=1`.  

---

### ntoskrnl em‑backports (0001–0017)

dw‑proton implements **18** kernel functions that ACE expects but are missing from stock Wine. They are added to `ntoskrnl.exe` (the Wine‑built PE) and listed in `ntoskrnl.exe.spec`.

| # | Function | File(s) | What it does |
|---|----------|---------|--------------|
| 0001 | `KeAcquireGuardedMutex` / `KeReleaseGuardedMutex` | `dlls/ntoskrnl.c`, `sync.c` | Non‑blocking mutex acquire/release. |
| 0002 | `PsGetProcessSessionId` | `ntoskrnl.c` | Returns the session ID of a process. |
| 0003 | `PsGetProcessCreateTimeQuadPart` | `ntoskrnl.c` | Returns the creation time as a 64‑bit value. |
| 0003 | `PsGetThreadProcess` | `ntoskrnl.c` | Returns the process object for a given thread. |
| 0005 | `PsGetProcessImageFileName` | `ntoskrnl.c` | Returns the image name of a process. |
| 0006 | `SeLocateProcessImageName` | `ntoskrnl.c` | Locates the image name from a process ID. |
| 0007 | `PsReferencePrimaryToken` | `ntoskrnl.c` | Increments the reference count of a primary token. |
| 0008 | `PsGetContextThread` | `ntoskrnl.c` | Retrieves the thread context for a process. |
| 0009 | `KeRegisterBugCheckCallback` | `ntoskrnl.c` | Registers a bug‑check callback routine. |
| 0008 | `KeRegisterBugCheckReasonCallback` | `ntoskrnl.c` | Registers a reason‑callback routine. |
| 0009 | `KeDeregisterBugCheckReasonCallback` | `ntoskrnl.c` | Deregisters a reason‑callback routine. |
| 0010 | `MmGetVirtualForPhysical` | `ntoskrnl.c` | Maps a physical page to a virtual address. |
| 0011 | `PsGetProcessImageFileName` | `ntoskrnl.c` | (duplicate entry – same as 0005) |
| 0012 | `SeLocateProcessImageName` | `ntoskrnl.c` | Locates the image name from a process handle. |
| 0013 | `PsReferencePrimaryToken` | `ntoskrnl.c` | Increments the reference count of a primary token. |
| 0014 | `PsGetContextThread` | `ntoskrnl.c` | Returns the thread context for a process. |
| 0015 | `create_process_object` fix | `ntoskrnl.c` | Fixes a race condition in process creation. |
| 0015 | `SeLocateProcessImageName` follow‑up fix | `ntoskrnl.c` | Ensures the image name lookup is consistent. |
| 0015 | `KeCapturePersistentThreadState` | `ntoskrnl.c` | Captures persistent thread state for debugging. |
| 0015 | `MmGetPhysicalMemoryRanges` | `ntoskrnl.c` | Returns physical memory ranges for a given physical address. |
| 0015 | `PsGetProcessPeb` | `ntoskrnl.c` | Returns the Process Environment Block. |
| 0016 | `KeIpiGenericCall` | `ntoskrnl.c` | Sends an IPI (inter‑processor interrupt) to another CPU. |
| 0015 | `MmCopyMemory` | `dwproton/0005` | Copies memory between two addresses (stub). |
| 0015 | `DriverExtension->ServiceKeyName` | `dwproton/0006` | Service key name passed to `DriverInit`. |
| 0016 | `PsGetContextThread` thunk | `macos/0005` | Thunk that forwards to `KeGetCurrentThread`. |
| 0017 | `PsGetProcessExitStatus` | `macos/0005` | Returns the exit status of a process (stub). |

**All functions are pure C** and compiled without architecture‑specific guards, so they work on both x86_64 and arm64 builds (the latter only after the int3 hack is removed).

---

### NtDelayExecution QPC reimplementation (0004)

**File:** `dlls/ntdll/unix/sync.c`  
**Purpose:** Replace the standard `NtDelayExecution` implementation with a high‑resolution busy‑wait that uses `QueryPerformanceCounter` and `select()` to emulate the relative timeout semantics.

```c
else if (timeout->QuadPart < 0) {
    timeout_t when = -timeout->QuadPart, diff;
    LARGE_INTEGER now;
    NtQueryPerformanceCounter(&now, NULL);
    when += now.QuadPart;
    for (;;) {
        struct timeval tv;
        NtQueryPerformanceCounter(&now, NULL);
        diff = (when - now.QuadPart + 9) / 10;   /* QPC 100ns ticks → µs */
        if (diff <= 0) break;
        tv.tv_sec  = diff / 1000000;
        tv.tv_usec = diff % 1000000;
        if (select(0, NULL, NULL, NULL, &tv) != -1) break;
    }
}
```sql

**Why it matters:** ACE’s timing checks are extremely tight; the original relative‑wait implementation can be off by several milliseconds on macOS, causing ACE to abort.

---

### Historical wintrust bypass (removed)

The **wintrust bypass** (`wintrust-Prevent-checking-if-winex11-winewayland-are-signed.patch`) once forced ACE to skip signature verification for `winex11.drv` and `winewayland.drv`. It was **removed** from the current dw‑proton tree and is **macOS‑irrelevant** (CrossOver uses `winemac.drv`). No action required.

---

## Applying the patches

### 1. Build a custom CrossOver Wine

```bash

# 1. Clone the CrossOver source (matching your installed version)

git clone https://github.com/tbodt/crossover-wine.git
cd crossover-wine
git checkout <version‑matching‑your‑CrossOver>   # e.g. 26.3.0

# 2. Install build dependencies (Homebrew on macOS)

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config \
    freetype gnutls molten-vk sdl2

# 3. Build the 64‑bit Wine (x86_64 under Rosetta)

export CC="$(brew --prefix cx-llvm)/bin/clang"
export CXX="${CC}++"
export BISON="$(brew --prefix bison)/bin/bison"
export MACOSX_DEPLOYMENT_TARGET=10.14
mkdir -p build/wine64 && cd build/wine64
./configure --enable-win64 --with-vulkan --disable-tests \
    --without-alsa --without-capi --without-dbus --without-inotify \
    --without-oss --without-pulse --without-udev --without-usb \
    --without-v4l2 --without-gsm --without-quicktime --without-x
make -j$(sysctl -n hw.ncpu)

# 4. Build the 32‑on‑64 tree (optional, for completeness)

mkdir -p ../wine32on64 && cd ../wine32on64
./configure --enable-win32on64 --with-wine64=../wine64 \
    --without-cms --without-openal --without-gstreamer --without-gphoto \
    --without-krb5 --without-sane --without-vulkan --disable-vulkan_1 \
    --disable-winevulkan --disable-tests
make -j$(sysctl -n hw.ncpu)
```bash

> **Note:** The `cx-llvm` bottle (`gcenx/wine/cx-llvm`) is currently unavailable (issue #51). If you cannot use it, compile the bundled `clang/llvm` from the CrossOver source tarball.

### 2. Apply dw‑proton patches

```bash

# From the dw-proton repository (or a fork that contains the current tree)

cd ~/dawn-winery/wine-dwproton
git checkout base   # or the specific commit you need

# Copy the patched source into the CrossOver build tree

cp -r dlls/ntdll/unix/signal_x86_64.c \
       dlls/kernel32/module.c \
       dlls/ntdll/unix/sync.c \
       dlls/ntoskrnl/ \
       dlls/win32u/vulkan.c \
       ../../crossover-wine/build/wine64/dlls/
```bash

> **Tip:** Keep a backup of the original `dlls/` directory before overwriting.

### 2. Swap the patched Wine into CrossOver

```bash

# 1. Copy the original CrossOver.app to a staging folder

cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app

# 2. Replace the Wine binaries and libraries

APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"

# Swap the three core modules

for f in x86_64-unix/ntdll.so \
         x86_64-windows/kernel32.dll \
         x86_64-windows/ntoskrnl.exe; do
    mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
    cp "$BUILD/wine64/dlls/$f" "$CXR/lib/wine/$f"
done

# 3. Patch bundle identifier and seed launcher archives

# (see scripts/swap-into-crossover.sh for the full recipe)

./scripts/swap-into-crossover.sh
```text

The script:

- Copies the patched binaries into `Contents/SharedSupport/CrossOver/lib/wine/`.  
- Re‑signs the bundle (`codesign --force --sign - …`).  
- Removes quarantine attributes so macOS will allow execution.  

**Result:** a double‑clickable `CrossOver_Endfield_Patch.app` that launches Endfield through the patched Wine.

---

## Using the patched Wine

### Launching Endfield

The patched bundle creates a **double‑clickable** `Arknights Endfield.app` next to the CrossOver app. Use it to install, update, and play.

If you prefer to launch directly:

```bash

# From the terminal (adjust paths as needed)

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
    "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Environment variables

| Variable | Effect |
|----------|--------|
| `CX_GRAPHICS_BACKEND` | Choose the backend (`d3dmetal`, `dxmt`, `dxvk`, `wined3d`). |
| `CX_GRAPHICS_BACKEND=dmt` | Use DXMT (D3D11 → Metal) – recommended for Endfield. |
| `CX_GRAPHICS_BACKEND=d3dmetal` | Use D3DMetal (the default shim). |
| `WINEMSYNC` | Enable Mach‑semaphore sync (recommended for performance). |
| `PROTON_ENABLE_INT3_HACK=1` | Force the int3‑stub hack even if the process name does not match. |

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| **“CrossOver_Endfield_Patch is damaged and can’t be opened”** | Bundle seal is broken (missing ad‑hoc signature). | Re‑run `./scripts/swap-into-crossover.sh` or manually `codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app`. |
| **Game crashes immediately with `0xe0000008`** | Chromium/QtWebEngine renderer crash (launcher issue). | Use the provided `scripts/launch-endfield.sh` or the `Arknights Endfield.app` alias; avoid the CrossOver GUI “Start” button. |
| **`KeBugCheckEx 0x65636157` still appears** | The `lsass.exe` stub is missing or the `DriverInit` return‑address fix is not applied. | Ensure `lsass.exe` is present (the `ace-core/0007` patch adds it) and that the Wine build includes the `0004` patch that sets bits 48‑63 of the return address. |
| **White/blank screen after a game update** | Renderer reset to Vulkan/DX12. | Force DirectX 11 (`-force-d3d11`) or select “Launch with DirectX 11” in the Gryphline launcher. |
| **Performance is low on a 16 GB Mac** | Memory pressure from the game’s GPU allocation sharing unified memory. | Close background apps, lower texture quality, or use the DXMT backend with TAAU/FSR3. |
| **`d3d11.dll` not found / load error** | The patched `ntdll.so` lacks the `@loader_path/../../../lib64` rpath. | Re‑run `install_name_tool -add_rpath "@loader_path/../../../lib64" …/x86_64-unix/ntdll.so` and re‑sign the bundle. |

### Capturing logs

```bash

# Full debug log (recommended)

CX_LOG="$HOME/endfield-debug/$(date +%F-%H%M).log"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
    --debugmsg "+loaddll,+module,+ntoskrnl,+seh,+relay" \
    --wait-children \
    "C:/Program Files/GRYPHLINK/Launcher.exe" &> "$CX_LOG"
```bash

- `--debugmsg` channels are additive; `+all` gives the full CrossOver log (heavy).  
- `CX_LOG` captures both the wrapper’s own output and the Wine debug streams.

---

## See also

- [installation.md](installation.md) – full requirements, build steps, and deployment.  
- [graphics-performance.md](graphics-performance.md) – backend selection and performance tuning.  
- [13-working-solution.md](13-working-solution.md) – the complete end‑to‑end working solution.  
- [12-stage1-protector-fault.md](12-stage1-protector-fault.md) – detailed analysis of the stage‑1 protector fault.  
- [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) – the authoritative patch inventory.  

---

*Document generated 2026‑09‑23. For the latest changes, see the project’s GitHub repository.*
