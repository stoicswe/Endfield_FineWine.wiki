# Crossover Wine Architecture

*The engineering reference page that explains how **Arknights: Endfield** runs on Apple Silicon macOS under a custom‑patched CrossOver Wine build.*

---  

## Table of Contents

1. [Overview](#overview)  
2. [Hardware Specs & Real‑World Performance](#hardware-specs--real-world-performance)  
3. [Quick Start](#quick-start)  
4. [Requirements](#requirements)  
5. [Building the Patched Wine](#building-the-patched-wine)  
6. [Deploying into CrossOver](#deploying-into-crossover)  
7. [Creating the Bottle](#creating-the-bottle)  
8. [Running the Game](#running-the-game)  
9. [Technical Architecture](#technical-architecture)  
9.1. [Rosetta 2 Bug Fixes](#rosetta-2-bug-fixes)  
9.2. [dw‑proton ACE Patches](#dw-proton-ace-patches)  
9.3. [Module Swap & Dynamic Linking](#module-swap--dynamic-linking)  
9.4. [Graphics Translation Pipeline](#graphics-translation-pipeline)  
10. [ACE Anti‑Cheat Integration](#ace-anti-cheat-integration)  
11. [Troubleshooting](#troubleshooting)  
12. [References](#references)  

---  

## Overview

CrossOver is a commercial Wine distribution that bundles a **forked version of Wine** with CodeWeavers‑specific patches.  
On Apple Silicon macOS the Wine process runs **under Rosetta 2** (x86_64 → arm64 translation) and uses the **`win32on64`** scheme to execute 32‑bit Windows code inside a 64‑bit process.  

Arknights: Endfield is a Unity IL2CPP game that:

- loads a **VMProtect/TenProtect** anti‑tamper layer (`EndfieldBase.dll`)  
- uses **ACE (Anti‑Cheat Expert)** – a re‑branded TenProtect kernel driver (`ACE‑BASE.sys`) plus user‑mode components  
- renders through **Apple’s D3DMetal** (or DXMT/DXVK) rather than native Vulkan  

The engineering challenge is to make the game **launch**, **pass ACE**, and **render** on macOS while staying within the licensing and security constraints of CrossOver.

---  

## Hardware Specs & Real‑World Performance

| Mac Tier | Configuration | Expected FPS (Max Settings) | RAM Usage | Notes |
|----------|---------------|----------------------------|-----------|-------|
| **M4 Pro** (12‑core, 24 GB) | DXMT + `-force-d3d11` + TAAU | **≈ 120 FPS** | 8–12 GB | Tested on macOS 27.0, CrossOver 26.3.0 |
| M3 Pro (10‑core, 24 GB) | D3DMetal fallback | ≈ 60 FPS | 8–10 GB | |
| Base M1/M2/M3/M4 (16 GB) | DXMT + `-force-d3d11` + TAAU | 45–60 FPS | 5–8 GB | |
| **MacBook Air** (any chip) | ❌ **Not recommended** | — | — | No active cooling → thermal throttling, frequent freezes |

> **⚠️ Do NOT enable NVIDIA DLSS** in‑game – it causes a black screen under DXMT. Use **TAAU** or **AMD FSR3** instead.  

> **⚠️ GPTK4 is optional** – it upgrades the separate D3DMetal backend but does **not** affect the DXMT path.  

> **⚠️ MacBook Air is OFF‑LIMITS** – no active cooling, sustained CPU translation under Rosetta 2 reaches ~90 °C and causes severe stuttering. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.  

---  

## Quick Start

### Using the Patcher.app

1. Download the latest release from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).  
2. The release contains `Arknights.Endfield.app.zip` – the double‑clickable launcher alias.  
3. Drop the zip next to the patched CrossOver app (e.g. `/Applications/CrossOver_Endfield_Patch.app`).  

The patcher will:

- install Apple’s **Game Porting Toolkit 4 (GPTK4)** if you mount the *“Evaluation environment for Windows games …”* DMG first,  
- create a double‑clickable `Arknights Endfield.app` that launches the Gryphline launcher via the **direct wine path** (`wine --cx-app`),  
- and optionally apply the GPTK4 graphics upgrade.  

### Manual Build & Installation

```bash

# 1️⃣ Clone the repo (replace <your‑fork‑url> with your fork or the official repo)

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# 2️⃣ Build the patched Wine (deps → fetch → apply → configure → build)

./scripts/build-wine.sh all
```yaml

The build produces a **64‑bit‑only** Wine binary that runs under Rosetta 2.  
All other dependencies (graphics libs, fonts, etc.) remain stock CodeWeavers binaries.

---  

## Requirements

| Platform | Requirement |
|----------|-------------|
| **Mac** | Apple Silicon (M‑series) – Intel not supported |
| **macOS** | 15 (Sequoia) or newer – tested on 27.0 / 26.5 |
| **Rosetta 2** | Required – `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** (exact ABI match) – licensed from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | `/opt/homebrew` (Apple Silicon) |
| **Disk / time** | ~5 GB for the build tree; ~20–60 min build on an M4, longer on fewer cores |
| **GPTK4** | Highly recommended for best performance (120 FPS, ~50 % RAM reduction) – see [graphics-performance.md](graphics-performance.md) |

---  

## Building the Patched Wine

```bash

# 1️⃣ Install build dependencies (Homebrew)

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config freetype gnutls molten-vk sdl2

# 2️⃣ Clone the repo (replace <fork-url> with your fork or the official repo)

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# 3️⃣ Build the patched Wine (one‑shot)

./scripts/build-wine.sh all
```bash

**Step‑by‑step (useful for debugging):**

```bash
./scripts/build-wine.sh deps       # Homebrew deps (bison, mingw-w64, meson, …)
./scripts/build-wine.sh fetch      # download CrossOver 26.3 source (~142 MB)
./scripts/build-wine.sh apply      # apply all 24 patches
./scripts/build-wine.sh configure  # 64‑bit only, under arch -x86_64 (Rosetta host)
./scripts/build-wine.sh build      # make -j (≈20–60 min on M4)
```python

**Important notes**

- **No `win32on64` needed** – Endfield is 64‑bit only, so a standard 64‑bit Wine build suffices.  
- The **`cx-llvm`** Homebrew bottle is no longer available (issue #51); you must compile the bundled clang/LLVM from the CrossOver source tarball or use the DIY recipe.  
- Verify that `bison` ≥ 3.0 is on your `$PATH` (Homebrew’s default is 2.3 and will cause configure failures).  

---  

## Deploying into CrossOver

The recommended way is to use the **scripted swap**:

```bash
./scripts/swap-into-crossover.sh
```bash

The script:

1. Copies `/Applications/CrossOver.app` into a staging folder.  
2. Replaces the three patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) with the freshly built ones.  
3. Re‑signs the bundle ad‑hoc (`codesign --force --sign -`).  
4. Removes the quarantine attribute (`xattr -drs com.apple.quarantine`).  
5. Moves the patched bundle to `/Applications/CrossOver_Endfield_Patch.app`.  

You can also run the script manually (see [05-swapping-into-crossover.md](05-swapping-into-crossover.md)) if you prefer a hands‑on approach.

### Manual steps (for audit)

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

CXR="$APP/Contents/SharedSupport/CrossOver"
BUILD_ROOT="$PWD/build/wine-build64"

# 1️⃣ Swap the three patched modules (backup originals)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

cp "$BUILD_ROOT/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$BUILD_ROOT/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$BUILD_ROOT/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# 2️⃣ Add the rpath so cxcompatdb can find libgnutls.30.dylib

install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 3️⃣ Re‑seal the outer bundle (ad‑hoc signature)

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "Patched app verifies"
```bash

> **Why re‑seal instead of stripping the seal?**  
> A bundle with a broken seal is flagged as “damaged” and every binary inside is killed on first launch. Re‑signing preserves the original entitlements while giving the new code the required signature.

---  

## Creating the Bottle

```bash
./scripts/create-bottle.sh
```bash

The script creates a **Windows 11 64‑bit** bottle named `Arknights Endfield` with:

- **Graphics backend** = `d3dmetal` (default) – you can change it later in CrossOver’s *Advanced Settings*.  
- **DLSS** = enabled (MetalFX) – safe to keep on.  
- **MSync** = enabled (Mach‑semaphore sync).  

If you experience crashes under Rosetta, you can re‑create the bottle with MSync disabled:

```bash
MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```bash

---  

## Running the Game

### Using the launcher alias

```bash
open /Applications/CrossOver_Endfield_Patch.app   # launches the Gryphline launcher
```bash

The launcher opens the Gryphline UI, installs/updates the game, and finally starts `Endfield.exe` with the `-force-d3d11` flag (or the equivalent GUI option).

### Direct launch (skip the launcher)

```bash
./scripts/launch-endfield.sh
```bash

The script:

- starts `wineserver` in the bottle,  
- launches `Endfield.exe` with `-force-d3d11`,  
- optionally enables debug logging (`DEBUG=light` or `DEBUG=1`).  

### Debug logging

```bash
DEBUG=light ./scripts/launch-endfield.sh      # Wine errors only (lightweight)
DEBUG=1 ./scripts/launch-endfield.sh          # Full CrossOver log (heavy)
```bash

You can also pass `--debugmsg` to the `wine` binary directly:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
  -force-d3d11 --debugmsg err+all
```bash

---  

## Technical Architecture

### 1. High‑level picture

```text
Game (Endfield.exe) ──► Unity IL2CPP ──► DirectX 11 (via -force-d3d11) ──► DXMT (D3D11→Metal) ──► Apple Silicon GPU (Metal)
```text

- **DXMT** is a thin D3D11→Metal translation layer that ships with CrossOver.  
- **GPTK4** (Game Porting Toolkit 4) upgrades the D3DMetal backend to Metal 4 but does **not** affect DXMT.  

### 2. Rosetta 2 Bug Fixes

Both fixes live in `dlls/ntdll/unix/signal_x86_64.c` (`segv_handler`):

| Bug | Symptom | Fix |
|------|---------|-------|
| **Plain NOP (`0F 1F`)** | Rosetta raises `EXCEPTION_ILLEGAL_INSTRUCTION` on every VMProtect/TenProtect NOP → infinite unwind loop → stack overflow. | Decode the multi‑byte NOP (modrm + SIB + displacement) and advance `RIP` past it (no side‑effects). |
| **Privileged `mov cr3`** | ACE’s kernel driver reads `CR3` as an anti‑VM probe; under Rosetta the instruction raises an *invalid‑opcode* fault, causing Wine to report `EXCEPTION_ILLEGAL_INSTRUCTION` and ACE to abort with “driver error 13”. | In `segv_handler` check `is_privileged_instr()`; if true, deliver `EXCEPTION_PRIV_INSTRUCTION` (matching Linux). |

Both fixes are **general** – they apply to any VMProtect/TenProtect‑protected game on macOS.

### 3. dw‑proton ACE Patches

The patches are **not** in a `patches/wine/` folder; they live in a submodule fork `dawn-winery/wine-dwproton` (branch `base`). The relevant files are:

| File | Patch purpose |
|------|-------------|
| `dlls/kernel32/module.c` | **int3‑stub** for `KiUserApcDispatcher` / `KiUserCallbackDispatcher` (defeats ACE’s tpshell probe). Guarded by `#ifdef __x86_64__` and a process‑name gate (`Endfield.exe` / `EM-Win64-Shipping.exe`). |
| `dlls/ntdll/unix/sync.c` | **QPC‑based `NtDelayExecution`** – replaces relative sleeps with a busy‑wait loop using `NtQueryPerformanceCounter`. |
| `dlls/ntoskrnl.exe/…` | **17 em‑backports** of kernel functions ACE calls (e.g. `KeAcquireGuardedMutex`, `PsGetProcessSessionId`, `MmGetPhysicalMemoryRanges`, etc.). |
| `dlls/win32u/wintrust_main.c` (historical) | **wintrust signature‑check bypass** – removed from the current tree; macOS‑irrelevant. |

These patches are **required** for Endfield to launch under CrossOver; they are **not** needed for Linux (dw‑proton already works there).

### 4. Module Swap & Dynamic Linking

CrossOver’s Wine is built **minimal** (no graphics libs). We **swap only three core modules** into the patched CrossOver bundle:

| Module | Original location | Patched location | What it contains |
|--------|-------------------|------------------|------------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | same path | Rosetta 2 NOP‑skip + QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | same path | int3‑stub for `KiUser*Dispatcher` |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | same path | 17 NT kernel back‑ports (mutexes, token APIs, timing, etc.) |

**Why the `LC_RPATH` matters**  
`ntdll.so` loads `cxcompatdb.so`, which in turn depends on `@rpath/libgnutls.30.dylib` in `lib64/`. Our minimal Wine build lacks that rpath, so `cxcompatdb` silently fails and the game falls back to wined3d → white screen. Adding `@loader_path/../../../lib64` with `install_name_tool` fixes the issue.

### 5. Graphics Translation Pipeline

| Backend | CrossOver flag | How it works | When to use |
|---------|----------------|--------------|-------------|
| **DXMT** | `CX_GRAPHICS_BACKEND=dxmt` (or `-force-d3d11`) | DirectX 11 → Metal (3Shain/dxmt) | Recommended for Endfield – full native D3D11 implementation, best performance on macOS. |
| **D3DMetal** | `-force-metal` or `CX_GRAPHICS_BACKEND=d3dmetal` | DirectX 11/12 → Metal (Apple’s D3DMetal framework) | Works but slower; use only if DXMT is unavailable. |
| **DXVK** | `-force-d3d11` (or DXVK backend) | DirectX 10/11 → Vulkan → MoltenVK → Metal | Experimental; useful for Vulkan‑only titles, not recommended for Endfield. |
| **Vulkan (MoltenVK)** | `GFXARGS=-force-vulkan` | DirectX/Vulkan → MoltenVK → Metal | Experimental; requires MoltenVK 1.4.2+ and may black‑screen after swapchain recreation. |

**Key points**

- **DXMT + `-force-d3d11`** is the fastest path – it uses a native D3D11 implementation, avoids the extra hop of DXVK, and works with the GPTK4 upgrade.  
- **Do not overwrite** `lib/wine/x86_64-windows/{d3d11,d3d12,dxgi}.dll` with the `apple_gptk` copies – that breaks `unityplayer.dll` init (error 1114).  
- **MSync** must be enabled in the bottle’s *Advanced Settings* (the `create-bottle.sh` script does this automatically).  

---  

## ACE Anti‑Cheat Integration

- **ACE‑BASE.sys** is a real Windows kernel driver; CrossOver cannot load it.  
- The **dw‑proton** patches provide a **user‑mode‑only** path:  

  1. **int3‑stub** (`KiUser*Dispatcher` spoof) – prevents ACE from detecting the Wine environment.  
  2. **ntoskrnl.exe em‑backports** – supply the kernel functions ACE expects (mutexes, token APIs, timing, etc.).  
  3. **QPC‑based `NtDelayExecution`** – satisfies timing‑sensitive checks.  

These patches are **stage‑2** of the overall solution and are **mandatory** for the game to reach the login screen.

---  

## Troubleshooting

### Common failures & fixes

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| **CrossOver.app is “damaged and can’t be opened”** | Bundle seal is broken after module swap. | Re‑run `./scripts/swap-into-crossover.sh` (it re‑signs the bundle). |
| **White / blank screen after a game update** | Game reset renderer to Vulkan/DX12. | Launch with **DirectX 11** (`-force-d3d11` or “Launch with DirectX 11” in the Gryphline launcher). |
| **Black screen after changing FPS/V‑Sync (Vulkan)** | MoltenVK swapchain recreation bug (pre‑1.4.2). | Upgrade MoltenVK to **1.4.2** (the patched version is installed by `swap-into-crossover.sh`). |
| **Vulkan pipelines render as stretched polygons** | Stale `vulkan_pso_cache.bin`. | Delete the cache file: `rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"` and restart. |
| **`unityplayer.dll` “missing or corrupt” (error 1114)** | Wrong D3D DLLs (e.g. `apple_gptk` copies) were placed in the Wine prefix. | Restore the stock `d3d11.dll`, `d3d12.dll`, `dxgi.dll` from a clean CrossOver install. |
| **Launcher crashes (QtWebEngineProcess.exe)** | Chromium‑under‑Wine renderer OOM (`0xe0000008`). | Use the **direct wine path** (`scripts/launch-endfield.sh` or the double‑clickable `Arknights Endfield.app`). Do **not** use the CrossOver GUI “Start” button. |
| **Game freezes with sound still playing** | Memory‑pressure freeze (CPU maxed, swap pressure). | Quit background apps, free memory, and relaunch. |
| **`KeBugCheckEx 0x65636157`** | New ACE‑CORE driver bugcheck (return address not kernel). | Apply the **ACE‑CORE** patches (see [14‑ace-core-regression.md](14-ace-core-regression.md)) – they set bits 48‑63 of the `DriverInit` return address and add an `lsass.exe` stub. |

### Debug logging tips

- **Full log** (heavy): `DEBUG=1 ./scripts/launch-endfield.sh`  
- **Lightweight log** (errors only): `DEBUG=light ./scripts/launch-endfield.sh`  
- **Process‑level tracing**: `WINEDEBUG=+loaddll,+seh,+process ./scripts/launch-endfield.sh`  

Logs are written to `~/endfield-debug/<timestamp>/cxlog.txt`.

### FAQ

**Q: Why does the game sometimes freeze after teleporting to a large area?**  
A: The freeze is a **memory‑pressure** issue – the game’s Unity main thread is at 100 % CPU while the OS swaps memory. Close browsers, Discord, and other heavy apps before playing.

**Q: Can I use GPTK4 on a 16 GB Mac?**  
A: Yes, but you must have enough free RAM. GPTK4 reduces RAM usage by ~50 % and can push the game to “seriously very playable” on 16 GB machines when combined with low graphics settings.

**Q: The launcher opens and then immediately closes.**  
A: This is the **QtWebEngine renderer crash** (see [15‑launcher-qtwebengine-crash.md](15-launcher-qtwebengine-crash.md)). Use the direct wine path (`wine --cx-app …`) or the double‑clickable `Arknights Endfield.app` that the installer creates.

**Q: My game runs but the log shows `err:ntoskrnl:KeBugCheckEx 65636154 0 0 0 0`.**  
A: This is **harmless** – the kernel component aborts after a short watchdog wait, but the user‑mode ACE process stays connected, so gameplay continues.

---  

## References

- [10‑milestone‑1‑results.md](10-milestone-1-results.md) – the real failure signature captured on stock CrossOver.  
- [11‑linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md) – log comparison between Linux and macOS failures.  
- [12‑stage1-protector-fault.md](12-stage1-protector-fault.md) – detailed investigation of the `EndfieldBase.dll` protector fault.  
- [13‑working‑solution.md](13-working-solution.md) – the complete, verified solution (patch set, deployment, graphics).  
- [14‑ace-core-regression.md](14-ace-core-regression.md) – the Oct‑2026 ACE‑CORE regression and its fix.  
- [15‑launcher-qtwebengine-crash.md](15-launcher-qtwebengine-crash.md) – the unresolved Gryphline launcher crash.  

---  

*End of documentation.*
