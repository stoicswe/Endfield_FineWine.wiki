# Patch and Script Reference

*How It Works – Endfield_FineWine*  

> **TL;DR** – This page documents every patch and script you need to build a patched CrossOver Wine, deploy it into a copy of CrossOver, create the game bottle, and run **Arknights: Endfield** on Apple Silicon macOS. Follow the step‑by‑step instructions in the **Quick Start** section, then dive into the detailed procedures below.

---

## Table of Contents

1. [Overview](#overview)  
2. [Prerequisites](#prerequisites)  
3. [Patches](#patches)  
4. [Build the Patched Wine](#build-the-patched-wine)  
5. [Deploy into CrossOver](#deploy-into-crossover)  
6. [Create the Game Bottle](#create-the-game-bottle)  
7. [Run the Game](#run-the-game)  
8. [Debug Logging & Capture](#debug-logging--capture)  
9. [Troubleshooting](#troubleshooting)  
10. [References & Further Reading](#references--further-reading)  

---

## Overview

The **Endfield_FineWine** project supplies:

- **Patches** – modifications to CrossOver’s Wine build that defeat the anti‑cheat (ACE) and the VMProtect/TenProtect protector (`EndfieldBase.dll`).  
- **Scripts** – automation for building the patched Wine, swapping the patched binaries into a copy of CrossOver, creating the game bottle, and launching the game with the correct settings.

All patches are **LGPL‑2.1‑or‑later** (the same license as Wine) and are derived from the **dw‑proton** project. The scripts are MIT‑licensed.

> **Important** – You must provide your own licensed copies of **CrossOver**, **Wine**, **Apple’s Game Porting Toolkit (GPTK)**, and **Arknights: Endfield**. This repository does **not** redistribute any of those.

---

## Prerequisites

| Item | Minimum / Recommended | Notes |
|------|-----------------------|-------|
| **Mac** | Apple Silicon (M‑series) – **Intel not supported** | M1/M2/M3/M4 tested |
| **macOS** | 15 (Sequoia) or newer (tested on 27.0 / 26.5) | |
| **Rosetta 2** | Required – `softwareupdate --install-rosetta --agree-to-license` | The patched Wine is x86_64 and runs under Rosetta |
| **CrossOver** | **26.2** (licensed) | Must match the Wine ABI used in the build |
| **Xcode CLT** | `xcode-select --install` | Provides `make`, `gcc`, etc. |
| **Homebrew** | `brew.sh` (Apple Silicon) | |
| **Disk space** | ~5 GB for the build tree | Build time ≈ 10 min on an M4 (10‑core) |
| **Optional** | Apple Game Porting Toolkit 4 (GPTK 4) | Improves graphics performance; see [graphics‑performance.md](graphics-performance.md) |

> **Tip:** Verify your environment before starting:  

```bash

# CrossOver & Wine version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# macOS version

sw_vers
```text

---

## Patches

The project ships **8 patch files** (≈ 394 lines) that modify the Wine source tree. They are located in `patches/` and described in `patches/README.md`.

| Patch | File | Purpose | Where it lives |
|-------|------|---------|----------------|
| **Stage 1 – Rosetta signal‑handling fixes** | `patches/stage1-macos/` | Skips `0F 1F` NOPs and correctly classifies privileged instructions (`mov cr3`) → `EXCEPTION_PRIV_INSTRUCTION`. | `dlls/ntdll/unix/signal_x86_64.c` |
| **Int3‑stub & gate** | `patches/stage2-dwproton/misc/0009‑0010` | Returns a naked `int3` (`0xCC`) stub for `KiUserApcDispatcher` / `KiUserCallbackDispatcher`; gates the hack to `Endfield.exe` / `EM‑Win64‑Shipping.exe` (or via `PROTON_ENABLE_INT3_HACK=1`). | `dlls/kernel32/module.c` |
| **`NtDelayExecution` QPC reimplementation** | `patches/stage2-dwproton/misc/0004` | Uses `NtQueryPerformanceCounter` + busy‑`select()` for timing‑sensitive relative waits. | `dlls/ntdll/unix/sync.c` |
| **`ntoskrnl.exe` em‑backports** | `patches/stage2-dwproton/ntoskrnl/` | Implements 18 kernel functions that ACE calls (e.g., `KeAcquireGuardedMutex`, `PsGetProcessImageFileName`, `MmMapLockedPagesSpecifyCache`, etc.). | `dlls/ntoskrnl.exe/…` |
| **`wintrust` bypass (historical)** | `patches/stage2-dwproton/misc/0003‑dna/0018` | Skips signature verification for `winex11.drv` / `winewayland.drv`. **Removed** from current tree – macOS‑irrelevant. | `dlls/wintrust/wintrust_main.c` |
| **`cxbottle.conf` keys** | `scripts/create-bottle.sh` | Sets `CX_GRAPHICS_BACKEND`, `D3DM_ENABLE_METALFX`, `DXMT_ENABLE_NVEXT`, `WINEMSYNC` etc. | See [06‑graphics‑and‑gptk.md](06-graphics-and-gptk.md) |

### How to apply the patches

The build script (`scripts/build-wine.sh`) automatically fetches the CrossOver source, applies **all** patches, and builds the patched Wine. No manual `git apply` is needed unless you want to inspect or modify a single patch.

> **NOTE:** The patches are **x86_64‑only** (`#ifdef __x86_64__`). They will **not compile** into a native arm64 CrossOver build. Use an x86_64 CrossOver base (Rosetta 2) for now.

---

## Build the Patched Wine

### One‑shot command

```bash
./scripts/build-wine.sh all
```bash
*This runs:* deps → fetch → apply → configure → build (≈ 10 min on an M4).

### Step‑by‑step (useful for debugging)

```bash

# 1. Install dependencies

./scripts/build-wine.sh deps

# 2. Download CrossOver 26.2 source (≈ 142 MB)

./scripts/build-wine.sh fetch

# 3. Apply all patches

./scripts/build-wine.sh apply

# 4. Configure (64‑bit only, under Rosetta)

./scripts/build-wine.sh configure

# 5. Build

./scripts/build-wine.sh build
```bash

#### Build notes

- **Toolchain** – Requires a patched Clang/LLVM (`gcenx/wine/cx-llvm` or bundled from the CrossOver source).  
- **bison** – Must be ≥ 3.0 and **first on `$PATH`** (`which bison` should point to Homebrew’s `bison`, not `/usr/bin/bison`).  
- **Compiler flags** – The script forces `-arch x86_64` (Rosetta) and disables 32‑bit support.  

After a successful build you will have:

- `build/wine-build64/bin/wine64` (64‑bit)  
- `build/wine-build64/bin/wine32on64` (32‑bit on 64‑bit)  

Both are **un‑stripped** and ready for deployment.

---

## Deploy into CrossOver

The deployment script copies a **fresh copy** of `CrossOver.app`, swaps the patched Wine binaries, re‑signs the bundle, and removes quarantine attributes.

### One‑shot deployment

```bash
./scripts/swap-into-crossover.sh
```bash

### Manual deployment (audit‑friendly)

```bash

# 1. Copy CrossOver (must be 26.2) so the original stays untouched

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

# 2. Paths

CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# 3. Swap the three patched modules (move originals aside as backups)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# 4. Copy the patched modules

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# 5. Add the required rpath to ntdll.so (required for cxcompatdb)

install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 6. Re‑sign everything (ad‑hoc signature is enough)

codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$APP"

# 7. Remove quarantine & verify

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --verify --deep --strict "$APP" && echo "✅ Patched app verifies"
```bash

#### Why re‑seal?

CrossOver’s hardened runtime and SIP will **kill any binary inside a bundle whose outer signature is broken**. Stripping the seal (deleting `Contents/_CodeSignature`) prevents the app from launching at all. The script’s “re‑seal” step preserves the original CodeWeavers signatures while adding an ad‑hoc signature for the swapped binaries.

> **Tip:** If you edited files inside the patched app manually, re‑seal with:  

```bash
codesign --force --sign - --preserve-metadata=entitlements "$APP"
```bash

---

## Create the Game Bottle

The bottle defines the Wine prefix, graphics backend, DLSS, MSync, etc.

```bash
./scripts/create-bottle.sh
```bash

*Result:* a bottle named **“Arknights Endfield”** with:

- **Windows 11 64‑bit**  
- **Graphics → D3DMetal** (default)  
- **DLSS → on**  
- **MSync → on**  

You can re‑run the script (`UPDATE=1 ./scripts/create-bottle.sh`) to apply new settings to an existing bottle.

### Installing the Gryphline launcher

1. Download the Windows launcher from <https://endfield.gryphline.com>.  
2. In CrossOver, select **Arknights Endfield → Install Application into Bottle** (or use the CLI):  

```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<ver>.exe
```bash

The launcher will download the game files into the bottle’s `drive_c` directory.

---

## Run the Game

### Recommended: use the Gryphline launcher

1. Open **CrossOver_Endfield_Patch.app** (not the stock CrossOver).  
2. In the bottle’s page, click **GRYPHLINK** → **Launch**.  
3. In the launcher UI, use the **dropdown next to the Start button** → **“Launch with DirectX 11”**.  
   *This forces `-force-d3d11` and uses the mature D3DMetal/DXMT path.*  

If you prefer to launch directly:

```bash

# Using the launcher script (handles wineserver cleanup & debug logging)

./scripts/launch-endfield.sh

# Or invoke wine manually:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

### Debug logging (optional)

- **Light** – only Wine errors:  

```bash
DEBUG=light ./scripts/launch-endfield.sh
```bash

- **Full** – entire CrossOver log (heavy):  

```bash
DEBUG=1 ./scripts/launch-endfield.sh
```bash

You can also pass `--debugmsg` to the `wine` binary directly (e.g., `--debugmsg err+all`).

---

## Debug Logging & Capture

CrossOver’s `bin/wine` wrapper overwrites the `WINEDEBUG` environment variable, so a plain `WINEDEBUG=… wine … > log 2>&1` captures almost nothing. Use one of the following methods:

```bash

# Full log (wrapper + CrossOver channels)

CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+..." --wait-children --cx-app "$TARGET"

# Light log (only errors you ask for)

"$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "err+all" --wait-children --cx-app "$TARGET" > wine.log 2>&1
```bash

The **capture script** (`scripts/01-capture-failure.sh`) automates this with `CX_LOG` and `--wait-children` so you get a complete trace for post‑mortem analysis.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| **“CrossOver.app is damaged and can’t be opened”** (repeated) | Bundle signature broken after swap | Re‑run `swap-into-crossover.sh` (it re‑seals the bundle). If you edited files manually, run `codesign --force --sign - --preserve-metadata=entitlements "$APP"` and remove quarantine (`xattr -drs com.apple.quarantine "$APP"`). |
| **Exit 137 (SIGKILL) repeatedly** | Bundle seal missing or corrupted; macOS kills the process. | Ensure you **re‑seal** the app (`codesign --force --sign - "$APP"`). Verify with `codesign --verify --deep --strict "$APP"`. |
| **ACE “driver error 13” returns** | Patched `ntdll.so` / `ntoskrnl.exe` not loading; wrong bottle path. | Verify you launched the **patched** app (`CrossOver_Endfield_Patch.app`). Check that the bottle name matches exactly (`Arknights Endfield`). |
| **White / blank screen** | Game defaulted to Vulkan/DX12; CrossOver 26.2 cannot handle those renderers. | In the launcher, select **“Launch with DirectX 11”** (dropdown next to Start). Do **not** replace `d3d11.dll`/`d3d12.dll` with Apple‑provided GPTK copies – that breaks `unityplayer.dll` init (error 1114). |
| **`unityplayer.dll` “missing or corrupt” (error 1114)** | Wrong DLLs loaded (e.g., overwritten `d3d11.dll`). | Restore the default `d3d11.dll` from a stock CrossOver install, then launch via the Gryphline launcher. |
| **High‑Resolution Mode → white screen** | Known bug – keep High‑Resolution Mode **off** (see issue #2). |
| **Black screen on later launches** | Corrupt in‑game registry data. | Delete `HKCU\Software\Gryphline\Endfield` and related keys via CrossOver → *Run Command* → `regedit`, then log in again. |
| **Two copies of the game running** | Two processes fighting over the same files (`Player.log` shows “process cannot access the file”). | Quit both, then start a single instance (use the launcher or `launch-endfield.sh`). |
| **Freeze with sound still playing on a 16 GB Mac** | Memory‑pressure freeze (see [14‑performance‑on‑16gb‑macs.md](14-performance-on-16gb-macs.md)). | Force‑quit, free memory (close other apps), then relaunch. |
| **GRYPHLINK not listed in the bottle** | Launcher shortcuts not registered with CrossOver’s menus. | Re‑register with `cxmenu --bottle "Arknights Endfield" --install`. Then reopen the bottle’s page in CrossOver. |

### Quick‑fix checklist

1. **Run the patched app** (`CrossOver_Endfield_Patch.app`) – not the stock CrossOver.  
2. **Select DirectX 11** in the launcher.  
3. **Verify the bundle** (`codesign --verify …`).  
4. **Check the log** (`CX_LOG` or `wine.log`) for `set_graphics_backend using d3dmetal` – if missing, the rpath fix (`install_name_tool`) may be needed.  

---

## References & Further Reading

- **Installation & setup** – [docs/installation.md](installation.md)  
- **Graphics & performance** – [graphics-performance.md](graphics-performance.md)  
- **Troubleshooting** – [troubleshooting.md](troubleshooting.md)  
- **Performance on 16 GB Macs** – [14‑performance‑on‑16gb‑macs.md](14-performance-on-16gb-macs.md)  
- **Stage 1 protector fault** – [12‑stage1‑protector‑fault.md](12-stage1-protector-fault.md)  
- **Linux vs. macOS failure comparison** – [11‑linux‑vs‑macos‑comparison.md](11-linux-vs-macos-comparison.md)  

All scripts are documented in `scripts/README.md`.  

---  

*End of documentation.*
