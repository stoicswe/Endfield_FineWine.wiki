# CrossOver Wine Architecture — Endfield_FineWine Engineering Reference

## Overview

This page provides a comprehensive technical reference for the CrossOver Wine architecture as implemented in the Endfield_FineWine project. It documents how Arknights: Endfield runs on Apple Silicon macOS through a custom-patched CrossOver Wine build, covering the two-stage fix model, architecture decisions, bundle layout, and deployment pipeline.

**Status (2026-09-23): ✅ Working** — Verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 with 16 GB (playable, memory-limited).

---

## 1. Architecture Overview

### 1.1 Two-Stage Fix Model

The Endfield_FineWine project employs a **two-stage** approach to get the game running:

| Stage | Blocker | Fix Applied | Status |
|-------|---------|-------------|--------|
| **Stage 1** | `EndfieldBase.dll` protector exception loop (VMProtect/TenProtect "tpshell") | Rosetta 2 NOP-skip + privileged-instruction fix in `signal_x86_64.c` | ✅ Solved (2026-07-14) |
| **Stage 2** | ACE anti-cheat kernel driver / ntoskrnl exports | dw-proton patches (int3 spoof, em-backports, QPC timing) | ✅ Solved (2026-10-15) |

> **Key insight:** The macOS blocker is *earlier* than the Linux one. On Linux, the game reaches ACE init; on CrossOver/macOS, it fails inside `EndfieldBase.dll` before ACE even loads. See [10-milestone-1-results.md](10-milestone-1-results.md) and [12-stage1-protector-fault.md](12-stage1-protector-fault.md).

### 1.3 Core Fix Files (8 files, ~394 lines)

Applied to CrossOver 26.3's Wine 11.0 (`build/wine-src`):

| File | Origin | Purpose |
|------|--------|---------|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — our fixes** | `0F 1F` NOP-skip **+** privileged-instruction (`mov cr3`) → `PRIV_INSTRUCTION`. The two Rosetta fixes. |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof (fired 2×). |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC (timing). |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports ACE's driver calls. |
| `dlls/win32u/vulkan.c` | build fix | `SONAME_LIBVULKAN` fallback (minimal build compiles). |

> **Both fixes are general CrossOver-on-Apple-Silicon bugs** (they affect any VMProtect/TenProtect/kernel-anti-cheat title, cf. WineHQ Bug 45083) and are worth upstreaming to CodeWeavers.

---

## 2. Architecture Components

### 2.1 `win32on64` — The Central macOS Innovation

> **Runs 32-bit x86 Windows code inside a single 64-bit macOS process.** `[confidence: high — CONFIRMED]`

- Relies on a **Catalina-era kernel feature** allowing a 32-bit code segment inside a 64-bit process, set up via the **i386 LDT** / `i386_set_ldt`.
- On macOS 10.15.0–10.15.3, **SIP had to be disabled**; 10.15.4 added an entitlement removing that need.
- All of Wine's own support code and every macOS dependency library stay **64-bit**; only guest Windows code runs 32-bit.
- Requires a **custom-patched Clang/LLVM** (CodeWeavers-modified) that emits **thunk code** to marshal calls across the 32/64-bit boundary.
- **NOT needed for Endfield** — the game is 64-bit only. A **64-bit-only Wine** builds with the **standard toolchain** (Apple/Homebrew clang + `mingw-w64`), no custom compiler. See [04-building-crossover-wine.md](04-building-crossover-wine.md).

### 2.2 Apple Silicon: x86_64 under Rosetta 2

> **On Apple Silicon, CrossOver Wine is an x86_64 build.** The whole 64-bit Wine process is translated by Apple's **Rosetta 2** (x86_64 → arm64).

```text
Windows API  →  Wine (x86_64)  →  Rosetta 2 (x86_64→arm64)  →  arm64 CPU
                     │
                     ├─ graphics:  D3DMetal / DXMT / DXVK+MoltenVK  →  Metal
                     └─ sync:      MSync (kqueue / Mach semaphores)
```python

> **VERIFIER CAUTION:** Rosetta 2 translates **only 64-bit Intel code**; running 32-bit code there was a **fragile custom hack**, not routine translation. That very difficulty is *why* 32-bit bottles are being dropped.

### 2.3 The arm64 Transition (Strategic Risk)

- CodeWeavers has announced **native arm64 CrossOver** builds: Linux preview since Nov 2025, Mac in progress — intended to drop Rosetta 2 **before Apple removes Rosetta with ~macOS 28 (2027)**.
- **CrossOver 27** retires `win32on64` / 32-bit bottles in favor of 64-bit bottles, **drops Intel Mac support entirely**, and requires Apple Silicon on **macOS 14 Sonoma or later**.
- **Why this matters:** The dw-proton int3 hack that makes Endfield launch is `#ifdef __x86_64__` — it exists **only in an x86_64 Wine**. The platform is trending toward native arm64 exactly where that fix would vanish. See [08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md), risk #2.

### 2.4 CrossOver vs. Proton Wine Differences

| Feature | CrossOver (macOS) | Proton (Linux) |
|---------|-------------------|----------------|
| 32-on-64 | `win32on64` + custom Clang thunks | classic multilib / WoW64 |
| GUI driver | mature **`winemac.drv`** (Cocoa/Quartz/Metal) | `winex11.drv` / `winewayland.drv` |
| Graphics | **D3DMetal** (DX→Metal directly), DXMT, DXVK+MoltenVK | DXVK / VKD3D over native Vulkan |
| Sync | **MSync** (kqueue / Mach semaphores) | esync/fsync (eventfd / futex) |
| App/anti-cheat hacks | CrossOver-specific | Proton/dw-proton-specific |

> **This divergence is why dw-proton patches cannot be assumed to apply cleanly** to CrossOver's tree — they were written against Proton's Wine.

---

## 3. Bundle Layout — Files You Will Edit

```text
/Applications/CrossOver.app/
└── Contents/
    └── SharedSupport/
        └── CrossOver/                      ← CX_ROOT (exposed at runtime)
            ├── bin/                         ← added to PATH by CrossOver
            │   ├── wine                     wineloader
            │   ├── wine64
            │   ├── wine64-preloader         (and/or wine32on64 / wine32on64-preloader)
            │   ├── wineserver               (per-prefix daemon, 64-bit macOS process)
            │   └── wineloader
            ├── lib/wine/                    ← 32-bit-side PE + .so libraries (incl. dxvk)
            ├── lib64/wine/                  ← 64-bit-side PE + .so libraries (incl. dxvk)
            │   └── apple_gpt/               ← GPTK / D3DMetal payload (CXPatcher's EXTERNAL_RESOURCES_ROOT)
            ├── lib64/libMoltenVK.dylib
            └── etc/CrossOver.conf           ← [Bottle Defaults]/[EnvironmentVariables], CX_BOTTLE_PATH
```text

### Runtime Environment (confirmed from CodeWeavers forum output):

```text
CX_ROOT      = /Applications/CrossOver.app/Contents/SharedSupport/CrossOver
PATH        += .../SharedSupport/CrossOver/bin
WINESERVER   = .../bin/wineserver
WINELOADER   = .../bin/wineloader
DYLD_LIBRARY_PATH = .../lib64
```html

### Bottles (prefixes) live at:

`~/Library/Application Support/CrossOver/Bottles/<name>/` — each with `cxbottle.conf`, `*.reg`, `drive_c`, `dosdevices`, etc.

> **See [05-swapping-into-crossover.md](05-swapping-into-crossover.md)** for editing these.

---

## 4. Building and Deployment Pipeline

### 4.1 Build Dependencies (Homebrew)

```bash

# toolchain

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkgconfig

# runtime libs

brew install freetype gnutls molten-vk sdl2

# workflow also pulls: gphoto2 gst-plugins-base krb5 sane-backends

```bash

> **⚠️ The #1 documented failure: `bison`.** Homebrew's `bison` must be **≥ 3.0 and ahead of macOS's system bison (2.3) on PATH**, or configure dies with "Your bison version is too old" — often *after* a multi-hour build (issue #4). Verify with `which bison` (must NOT be `/usr/bin/bison`).

### 4.2 Build Order (two-stage: wine64, then wine32on64)

> **Note:** For Endfield, we only need `wine64` since the game is 64-bit only.

```bash

# 1) Build bundled clang/llvm (if not using cx-llvm bottle)

# 2) Build the 64-bit tree

mkdir -p "$BUILDROOT/wine64" && cd "$BUILDROOT/wine64"
CC=clang CXX=clang++ CROSSCFLAGS="-g -O2"
CFLAGS="-g -O2 -Wno-implicit-function-declaration -Wno-deprecated-declarations -Wno-format"
LDFLAGS="-Wl,-headerpad_max_install_names"
<src>/configure --enable-win64 --with-vulkan --disable-tests
  --without-alsa --without-capi --without-dbus --without-inotify --without-oss
  --without-pulse --without-udev --without-usb --without-v4l2 --without-gsm
  --without-quicktime --without-x
make -j$(sysctl -n hw.ncpu)

# 3) (Not needed for 64-bit-only) build the 32-on-64 tree

```bash

### 4.3 Swap into CrossOver — Scripted (Recommended)

```bash
./scripts/swap-into-crossover.sh
```bash

This copies `/Applications/CrossOver.app` into a staging folder, swaps in the patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` points at it — see [graphics-performance.md](graphics-performance.md)), re-seals the whole bundle with an ad-hoc signature, verifies it, and moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

### 4.4 Manual Swap (Auditable)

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

install_name_tool -add_r
