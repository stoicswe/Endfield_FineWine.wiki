# Endfield_FineWine — Installation Guide

**Endfield_FineWine** is a set of patches, build scripts, and a GUI patcher that let **Arknights: Endfield** run on **Apple Silicon Macs** through a custom-patched **CrossOver Wine**. It fixes two Rosetta 2 CPU-translation bugs, ports the Linux `dw-proton` ACE anti-cheat patches, and swaps three Wine modules into a copy of CrossOver.

> **This is not a language package.** There is no `pip`, `conda`, `npm`, or container image. "Installation" means one of three things:
> 1. Running the prebuilt **FineWine Patcher.app** (recommended, no developer tools needed)
> 2. **Building the patched Wine from source** and deploying it into CrossOver
> 3. Registering the patched CrossOver with **Steam via NotProton**
>
> Docker is not applicable — the workload is a macOS-native GUI game.

---

## Table of Contents

1. [What You Get](#what-you-get)
2. [System Requirements & Prerequisites](#system-requirements--prerequisites)
3. [Platform Support](#platform-support)
4. [Installation Method 1 — FineWine Patcher.app (Recommended)](#installation-method-1--finewine-patcheraapp-recommended)
5. [Installation Method 2 — Build & Deploy from Source](#installation-method-2--build--deploy-from-source)
6. [Installation Method 3 — Steam / NotProton Integration](#installation-method-3--steam--notproton-integration)
7. [Post-Installation Configuration](#post-installation-configuration)
8. [Verification](#verification)
9. [Troubleshooting](#troubleshooting)
10. [Related Documentation](#related-documentation)

---

## What You Get

| Component | Description |
|---|---|
| **Patched CrossOver app** | `/Applications/CrossOver_Endfield_Patch.app` — a copy of CrossOver 26.3 with three swapped Wine modules |
| **Patched modules** | `ntdll.so` (Rosetta fixes + QPC timing), `kernel32.dll` (int3 dispatcher spoof), `ntoskrnl.exe` (17 ACE kernel backports) |
| **Bottle** | `Arknights Endfield` — Windows 11 64-bit, D3DMetal/DXMT + DLSS + MSync |
| **FineWine Patcher.app** | Optional SwiftUI GUI that automates patching, GPTK4 install, and bottle creation |
| **NotProton integration** | Optional Steam Play compatibility tool registration |

**Not included** (you supply your own licensed copies): CrossOver, Apple GPTK, and the game.

---

## System Requirements & Prerequisites

### Hardware

| Requirement | Detail |
|---|---|
| **Mac** | Apple Silicon (M1/M2/M3/M4/M5). **Intel Macs are not supported.** |
| **Cooling** | **An actively cooled Mac is required** (MacBook Pro, Mac Studio, Mac mini). ⚠️ **MacBook Air is off-limits** — no fan, severe thermal throttling. |
| **RAM** | 16 GB minimum (playable at reduced settings); 24 GB+ recommended for high settings |
| **Disk** | ~5 GB for the build tree; plus game install (~10–20 GB) |

### Software

| Requirement | How to install / verify |
|---|---|
| **macOS 15 (Sequoia) or newer** | Tested on macOS 27.0 and 26.5 |
| **Rosetta 2** | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver 26.3** (licensed) | [codeweavers.com/crossover](https://www.codeweavers.com/crossover) — **must be 26.3** (module ABI match) |
| **Xcode Command Line Tools** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **The game** | A licensed Arknights: Endfield via the Gryphline launcher |

### Build-time only (Method 2)

```bash
brew install bison mingw-w64 meson pkg-config flex
```bash

> ⚠️ **`bison` must be ≥ 3.0 and ahead of macOS's system bison (2.3) on `PATH`**, or configure fails with *"Your bison version is too old"* — often after a long build. Verify: `which bison` must **not** be `/usr/bin/bison`.

### Optional

| Component | Notes |
|---|---|
| **Apple GPTK4 / D3DMetal 4** | Optional advanced upgrade for the D3DMetal backend. **Not required for DXMT.** Download from Apple; never bundled. |
| **MoltenVK 1.4.2+** | Bundled automatically by the patcher / swap script. Fixes a swapchain-recreation black screen in CrossOver's stock 1.2.10. |

---

## Platform Support

| Platform | Supported? | Notes |
|---|---|---|
| **macOS (Apple Silicon)** | ✅ **Yes** | The only supported platform. macOS 15+, M-series. |
| macOS (Intel) | ❌ No | Rosetta + x86_64 Wine path is Apple-Silicon-only. |
| Windows | ❌ No | This project patches macOS CrossOver bundles. |
| Linux | ❌ No | Use upstream [dw-proton](https://dawn.wine/) on Linux instead. |

---

## Installation Method 1 — FineWine Patcher.app (Recommended)

The GUI patcher automates everything: patching CrossOver, optionally installing GPTK4, creating the bottle, and launching the installer. No Xcode or Homebrew required.

### Step 1 — Download the Patcher

Get the latest release from the **[releases page](https://github.com/stoicswe/Endfield_FineWine/releases)**. Open the DMG and drag **FineWine Patcher.app** to `/Applications`.

### Step 2 — Launch and select CrossOver

Open the patcher. On the main page, select your licensed **CrossOver 26.3** app when prompted.

### Step 3 — Choose a workflow

The patcher offers two paths:

| Option | What it does |
|---|---|
| **Create Patched Copy…** | Produces the patched CrossOver only, with a progress window |
| **Automated Setup…** | Full fresh install: creates the patched copy, optionally installs GPTK4, prompts for the Gryphline installer, lets you review bottle settings, creates the bottle, and starts the installer |

**Automated Setup** is the recommended path for new users. Default bottle settings it applies:

- Windows 11 64-bit
- Graphics backend: D3DMetal (change to DXMT for best performance — see below)
- MetalFX / DLSS: on
- MSync: on

### Step 4 — Install the game

1. Download the Windows Gryphline launcher from [endfield.gryphline.com](https://endfield.gryphline.com).
2. In the patcher's Automated Setup, point it at the downloaded installer when prompted.
3. Log in with your account and let the launcher download the game.

> [!IMPORTANT]
> **Order matters on fresh installs.** Patch CrossOver **first**, then create the bottle and install the launcher **from the patched app**. CrossOver stamps every launcher with the bundle identifier of the app that created it — a bottle made in stock CrossOver keeps opening stock CrossOver.

### Step 5 — Launch

Open the patched CrossOver's bottle page, click **Start** on the Gryphline launcher, then choose **Launch with DirectX 11** from the dropdown next to Start.

---

## Installation Method 2 — Build & Deploy from Source

Use this method if you want an auditable, scripted build, or need to apply custom patches.

### Step 1 — Clone the repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

### Step 2 — Build the patched Wine

One-shot build (deps → fetch → patch → configure → build):

```bash
./scripts/build-wine.sh all
```bash

Or step by step (useful when something needs attention):

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB), git-init it
./scripts/build-wine.sh apply      # git apply all patches
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```yaml

**Build notes:**

- Produces a **64-bit-only x86_64 Wine** (Endfield is 64-bit only) using the standard toolchain — no patched `cx-llvm` / `win32on64` needed.
- Build time: ~10 min on a 10-core M4; 1.5–2.5 h cold on a 3-vCPU CI runner.
- Full logs land in `build/<step>.log`. Set `NO_UI=1` to force plain output.

### Step 3 — Deploy into CrossOver (scripted)

```bash
./scripts/swap-into-crossover.sh
```bash

This copies `/Applications/CrossOver.app` into a staging folder, swaps in the patched modules, re-seals the bundle with an ad-hoc signature, verifies it, and moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

### Step 3 (alternative) — Deploy manually

For auditing or learning:

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules (originals moved aside as backups)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# ntdll.so needs CrossOver's lib64 rpath (cxcompatdb -> gnutls -> D3DMetal), then ad-hoc sign

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle and verify BEFORE first launch

xattr -drs com.apple.quarantine "$APP"; xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> [!CAUTION]
> **Do not strip the code signature.** A bundle with a broken seal is flagged as "damaged" and every binary inside it is SIGKILLed. Re-seal with `codesign --force --sign - --preserve-metadata=entitlements` as above.

### Step 4 — Create the bottle

```bash
./scripts/create-bottle.sh
```bash

Creates the `Arknights Endfield` bottle: Windows 11 64-bit, D3DMetal + DLSS + MSync.

Re-apply settings to an existing bottle:

```bash
UPDATE=1 ./scripts/create-bottle.sh
```bash

### Step 5 — Install the game

Download the Gryphline launcher from [endfield.gryphline.com](https://endfield.gryphline.com), then:

```bash
"/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine" \
  --bottle "Arknights Endfield" --wait-children \
  ~/Downloads/GRYPHLINK_<version>.exe
```javascript

Keep the default install location, log in, and let the launcher download the game.

### Step 6 — Run

```bash
open /Applications/CrossOver_Endfield_Patch.app
```bash

In the bottle page, start the Gryphline launcher and choose **Launch with DirectX 11** from the dropdown next to Start.

---

## Installation Method 3 — Steam / NotProton Integration

Run Endfield through Steam on macOS using [NotProton](https://github.com/NotProtonNot/NotProton), which wraps CrossOver as a Steam Play compatibility tool.

### Prerequisites

| Component | Requirement |
|---|---|
| Patched CrossOver | Built via Method 1 or 2 |
| Steam for macOS | Installed (`~/Library/Application Support/Steam`) |
| NotProton | Installed (`~/Library/Application Support/notproton`) |

### Step 1 — Register FineWine with NotProton

```bash
./scripts/notproton-register.sh
```bash

This stages the runner, creates the Steam compatibility tool entry, and writes optimal Endfield defaults (D3DMetal, MetalFX, MSync, `ROSETTA_ADVERTISE_AVX=1`).

Custom options:

```bash
./scripts/notproton-register.sh --app /path/to/CrossOver_Endfield_Patch.app
./scripts/notproton-register.sh --display-name "Endfield FineWine (Custom)"
./scripts/notproton-register.sh --help
```bash

### Step 2 — Configure Steam

1. Quit Steam completely (`⌘Q`) and relaunch so it re-scans `compatibilitytools.d`.
2. Right-click **Arknights: Endfield** (or your Non-Steam shortcut) → **Properties…** → **Compatibility**.
3. Check **"Force the use of a specific Steam Play compatibility tool"** and select **CrossOver 26.3 - Endfield FineWine - Rosetta**.
4. In **Properties…** → **General** → **Launch Options**, enter:
```bash
   -force-d3d11
```bash
5. Click **Play**.

### Unregister

```bash
./scripts/notproton-register.sh --unregister
```bash

---

## Post-Installation Configuration

### Graphics backend selection

CrossOver → select the **Arknights Endfield** bottle → **Advanced Settings → Graphics**:

| Backend | Flag | Performance | Notes |
|---|---|---|---|
| **DXMT** ⭐ | `-force-d3d11` | **Best** (~120 FPS on M4 Pro) | Recommended. ~8–12 GB RAM. DLSS needs NGX fix (see below). |
| **D3DMetal** | `-force-metal` | Slower (~60 FPS) | Works; higher RAM (~16 GB). GPTK4
