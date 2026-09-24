# Endfield_FineWine — Installation Guide

**Arknights: Endfield** on Apple Silicon macOS via a custom-patched CrossOver Wine.  
Two installation paths: **Patcher.app** (recommended, no build tools needed) or **manual build from source**.

> ⚠️ This project distributes **patches and scripts only** — not CrossOver, Wine, Apple's Game Porting Toolkit, or the game. You must supply your own licensed copies.

---

## Table of Contents

1. [System Requirements](#system-requirements)
2. [Prerequisites](#prerequisites)
3. [Method A — Patcher.app (easiest)](#method-a--patcherapp-easiest)
4. [Method B — Manual Build & Install](#method-b--manual-build--install)
5. [Verification](#verification)
6. [Troubleshooting — Common Install Issues](#troubleshooting--common-install-issues)
7. [Next Steps — Bottle & Launch](#next-steps--bottle--launch)
8. [Related Documentation](#related-documentation)

---

## System Requirements

| Requirement | Detail |
|---|---|
| **Mac** | Apple Silicon (M-series). **Intel is not supported.** |
| **macOS** | 15 (Sequoia) or newer; tested on 27.0 / 26.5 |
| **CrossOver** | **26.2** specifically (the swapped modules must match the Wine 11.0 ABI) |
| **Rosetta 2** | Required — the patched Wine is x86_64 |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | Apple Silicon path: `/opt/homebrew` |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4 (1.5–2.5 h cold on a 3-vCPU CI runner) |

---

## Prerequisites

Run these once before either installation method:

```bash

# 1. Rosetta 2

softwareupdate --install-rosetta --agree-to-license

# 2. Xcode CLT (if not already installed)

xcode-select --install

# 3. Homebrew dependencies

brew install bison mingw-w64 meson pkg-config

# Verify bison is ≥ 3.0 and ahead of macOS's system bison (2.3)

which bison   # must NOT be /usr/bin/bison
```yaml

> **⚠️ #1 documented failure:** if `bison` is the system 2.3, `configure` dies with "Your bison version is too old" — often after a multi-hour build. Put Homebrew's bison first on `PATH`.

---

## Method A — Patcher.app (easiest)

Use this if you don't want to build Wine from source.

1. Download the latest release patcher from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. Open the `.dmg` and drag **FineWine Patcher.app** into `Applications`.
3. Launch it and follow the GUI — it performs the module swap + re-seal automatically (no terminal required).

> The Patcher.app handles the same swap + re-seal as the manual scripts below, without developer tools.

---

## Method B — Manual Build & Install

### Step 1 — Clone and build the patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# One-shot: deps → fetch source → apply patches → configure → build

./scripts/build-wine.sh all
```bash

Or step-by-step (useful if something needs attention):

```bash
./scripts/build-wine.sh deps       # Homebrew deps
./scripts/build-wine.sh fetch      # download CrossOver 26.2 Wine source (~142 MB)
./scripts/build-wine.sh apply      # git apply all 24 patches
./scripts/build-wine.sh configure  # 64-bit-only, under arch -x86_64 (Rosetta host)
./scripts/build-wine.sh build      # make -j
```bash

> **No `cx-llvm` / `win32on64` needed.** Endfield is 64-bit only, so this builds a 64-bit-only Wine with the standard toolchain — sidestepping the (now-unavailable) patched CrossOver clang. See [04-building-crossover-wine.md](docs/installation.md#04-building-crossover-wine).

### Step 2 — Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This copies `/Applications/CrossOver.app` into a staging folder, swaps in the 3 patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` points at it), re-seals the bundle with an ad-hoc signature, verifies it, and moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

**What gets swapped:**

| Patched module | Contains |
|---|---|
| `lib/wine/x86_64-unix/ntdll.so` | Two Rosetta signal fixes + `NtDelayExecution` QPC timing |
| `lib/wine/x86_64-windows/kernel32.dll` | The `KiUser*Dispatcher` int3 spoof |
| `lib/wine/x86_64-windows/ntoskrnl.exe` | The 17 `ntoskrnl.exe` em-backports |

> **Do not** try to fix graphics by overwriting `d3d11/d3d12/dxgi.dll` with `apple_gptk` copies — that breaks `unityplayer.dll` init (Windows error 1114). Those DLLs are only meant to load through CrossOver's own backend mechanism.

### Step 3 — Create the bottle and install the game

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```javascript

Then install the Gryphline launcher into it:
- Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
- Use CrossOver → **Arknights Endfield** → *Install Application into Bottle*
- Or run:  
  `/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe`
- Keep the default install location, log in, and let the launcher download the game.

### Step 4 — Run the game

**Important: launch via `CrossOver_Endfield_Patch.app`, NOT the stock CrossOver app.**

```bash
open /Applications/CrossOver_Endfield_Patch.app
```python

In the launcher:
- Select the **Arknights Endfield** bottle
- Double-click **GRYPHLINK**
- Use the **dropdown next to the Start button → "Launch with DirectX 11"**  
  (The plain Start button uses the game's default Vulkan renderer, which white-screens under CrossOver 26.2.)

Or launch directly with the helper script:

```bash
./scripts/launch-endfield.sh        # adds -force-d3d11, handles wineserver cleanup, debug logging
DEBUG=light ./scripts/launch-endfield.sh   # Wine errors only
DEBUG=1 ./scripts/launch-endfield.sh       # full CrossOver log (heavy)
```bash

---

## Verification

After launch, confirm the game reaches the login screen. Then verify the setup:

```bash

# 1. Check the patched app verifies

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && echo "OK"

# 2. Confirm the swapped modules are in place

ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
ls -la /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-windows/{kernel32.dll,ntoskrnl.exe}

# 3. Confirm D3DMetal backend is active (in the game process log)

# You should see: "set_graphics_backend using d3dmetal as the graphics backend"

# 4. Check GPU memory / CPU usage

top -o mem -n 10 -stats command,mem
ioreg -r -d 1 -w 0 -c IOAccelerator | grep -oE '"(Device Utilization %|In use system memory)"=[0-9]+'
```bash

---

## Troubleshooting — Common Installation Issues

| Symptom | Cause / Fix |
|---|---|
| **"CrossOver.app is version X, expected 26.2"** | The swap needs a matching Wine ABI. Install CrossOver 26.2. |
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** (repeated) / binaries killed with exit 137 | The patched bundle's signature seal is missing or broken. Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh`. If you edited files by hand, re-seal: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`. |
| **ACE "driver error 13" comes back** | The patched `ntdll.so`/`ntoskrnl.exe` aren't loading. Verify swap paths and that you launched the *patched* app. |
| **Start programs from the CrossOver window**, not from per-program app stubs in `~/Applications/CrossOver/` (or Spotlight/Launchpad). Those stubs' signatures don't verify, so macOS reports them as damaged. |
| **GRYPHLINK isn't listed in the bottle** (only "Uninstall GRYPHLINK") | The launcher's shortcuts weren't registered with CrossOver's menus. Re-register: `/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install` |
| **White / blank screen after a game update** | The game reset its renderer to Vulkan or DX12. **Fix:** run in DirectX 11 — use the launcher's "Launch with DirectX 11" dropdown, or launch Unity with `-force-d3d11`. Do not overwrite `d3d11/d3d12/dxgi.dll` with `apple_gptk` copies (causes error 1114). |
| **`unityplayer.dll` "missing or corrupt" (error 1114)** | Usually from swapping graphics DLLs or launching `Endfield.exe` directly without the launcher's working directory. Restore CrossOver's default DLLs and launch via the Gryphline launcher. |
| **High Resolution Mode renders white screen** | Leave it off ([#2](https://github.com/stoicswe/Endfield_FineWine/issues/2)). |
| **Black screen on later launches** | Delete the game's registry data (`HKCU\Software\Gryphline\Endfield` and `…\Gryphline\sdk_data\…`) via CrossOver → *Run Command* → `regedit`, then log in again (resets in-game settings). |
| **Two copies of the game running** | They fight over the same files. Quit both and start one. |
| **Freeze with sound still playing on a 16 GB Mac** | Memory-pressure freeze — force-quit, free memory, relaunch. See [14-performance-on-16gb-macs.md](docs/installation.md#14-performance-on-16gb-macs). |

> To capture a failure log for a bug report, see [Debug logging](docs/installation.md#debug-logging) in [installation.md](docs/installation.md).

---

## Next Steps — Bottle & Launch

- **Graphics backends:** See [graphics-performance.md](docs/installation.md#graphics-performance) for D3DMetal / DXMT / DXVK / GPTK4 details.
- **Performance on 16 GB Macs:** See [14-performance-on-16gb-macs.md](docs/installation.md#14-performance-on-16gb-macs).
- **Full script reference:** See [scripts/README.md](../scripts/README.md).

---

## Related Documentation

| Doc | What it covers |
|---|---|
| [installation.md](docs/installation.md) | Full requirements, building, deploying, bottle creation, launch options, debug logging |
| [graphics-performance.md](docs/installation.md#graphics-performance) | Backends, GPTK4 upgrade, the DirectX-11 rule |
| [troubleshooting.md](docs/installation.md#troubleshooting) | Common failures and fixes |
| [13-working-solution.md](docs/installation.md#13-working-solution) | The two Rosetta fixes, full patch set, deploy, graphics/rpath lessons |
| [10-milestone-1-results.md](docs/installation.md#10-milestone-1-results) | The real failure signature captured on stock CrossOver |
| [01-ace-anticheat-and-endfield.md](docs/installation.md#01-ace-anticheat-and-endfield) | ACE architecture and what makes it launch under Wine |
| [02-dwproton-ace-patches.md](docs/installation.md#02-dwproton-ace-patches) | Patch-level inventory of the dw-proton fix |
| [references.md](docs/installation.md#references) | Consolidated source list |

---

> **Note on installation methods:** This project does **not** use pip, conda, or Docker. The two supported paths are the **Patcher.app** (prebuilt, GUI) and the **manual source build** (scripts above). Docker is not applicable — the build requires macOS-specific toolchains (Xcode CLT, Homebrew, CrossOver source) and targets a macOS `.app` bundle.
