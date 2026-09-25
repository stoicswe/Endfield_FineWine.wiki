# Endfield_FineWine — Installation Documentation

**Arknights: Endfield** runs on Apple Silicon macOS under a custom‑patched CrossOver Wine. This guide covers the multiple ways to install and run the patched environment, from a simple GUI patcher to a full manual build.

---

## 1. Quick Start

1. **Download the latest release patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases) and run it.  
   *(This is the easiest method and requires no developer tools.)*

2. **Or clone the repository and run the scripts** (see *Manual Build and Installation* below).

3. **Create the bottle** and install the Gryphline launcher into it (the scripts handle this).

4. **Launch the game** through the patched CrossOver app (`CrossOver_Endfield_Patch.app`).  
   In the launcher, use **“Launch with DirectX 11”** (the dropdown next to **Start**) for the most stable graphics path.

---

## 2. System Requirements & Prerequisites

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M‑series). **Intel is not supported**. |
| **macOS** | 15 (Sequoia) or newer. Tested on macOS 27.0 and 26.5. |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`). The patched Wine is x86_64 and runs under Rosetta. |
| **CrossOver** | **26.3** (licensed, from [codeweavers.com](https://www.codeweavers.com/crossover)). The patched modules must match this version. |
| **Xcode Command Line Tools** | `xcode-select --install`. |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`). |
| **Disk space** | ~5 GB for the build tree. Build time ≈ 10‑60 min on a 10‑core M4, longer on fewer cores. |
| **Optional – GPTK4** | Apple’s Game Porting Toolkit 4 (June 2026) for D3DMetal 4. Not required for basic functionality. |

> **Note:** This project is **not** a Python package; pip/conda are not applicable. Installation is performed via bash scripts and a macOS GUI patcher.

---

## 3. Installation Methods

### 3.1 Using the Patcher.app (Recommended)

1. Go to the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. Download the latest **FineWine Patcher.app** (a self‑contained macOS app).
3. Open it (you may need to right‑click → “Open” if Gatekeeper complains).
4. Follow the on‑screen prompts – it will:
  - Copy your existing `/Applications/CrossOver.app` into a staging folder.
  - Swap in the three patched Wine modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`).
  - Re‑seal the bundle with an ad‑hoc signature.
  - Place the final `/Applications/CrossOver_Endfield_Patch.app` in `/Applications`.

**Result:** You now have a ready‑to‑run patched CrossOver. Skip to **Verification** below.

---

### 3.2 Manual Build & Installation (Full source control)

> This method is for users who want an auditable, reproducible build. It requires Homebrew, Xcode CLT, and ~1 hour of build time.

#### 3.2.1 Clone the repository

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
```bash

#### 3.2.2 Install dependencies (Homebrew)

```bash

# Toolchain

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config

# Runtime libraries

brew install freetype gnutls molten-vk sdl2

# (Homebrew also pulls in gphoto2, gst-plugins-base, krb5, sane-backends, etc.)

```python

> **⚠️ Important:** Homebrew’s `bison` must be ≥ 3.0 and appear **before** `/usr/bin/bison` on `PATH`. Verify with `which bison`.

#### 3.2.3 Build the patched Wine

```bash

# One‑shot: deps → fetch → apply patches → configure → build

./scripts/build-wine.sh all          # ~20‑60 min on an M4
```bash

*Or step‑by‑step:*

```bash
./scripts/build-wine.sh deps       # install Homebrew deps
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # git apply all 24 patches
./scripts/build-wine.sh configure  # 64‑bit‑only, under `arch -x86_64`
./scripts/build-wine.sh build      # make -j$(sysctl -n hw.ncpu)
```bash

> The build produces `build/wine-build64` with the three patched modules inside `dlls/`.

#### 3.2.4 Deploy into CrossOver

```bash

# Scripted (recommended)

./scripts/swap-into-crossover.sh     # creates /Applications/CrossOver_Endfield_Patch.app
```bash

*Or manual (for audit purposes):*

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the three patched modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# ntdll.so needs the CrossOver lib64 rpath (cxcompatdb → gnutls → D3DMetal)

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re‑seal the outer bundle (required for Gatekeeper)

xattr -drs com.apple.quarantine "$APP"; xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

#### 3.2.5 Create the bottle and install the game

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64‑bit, D3DMetal + DLSS + MSync
```bash

The script creates a bottle named **Arknights Endfield** with the recommended graphics settings.  
You can then install the Gryphline launcher via CrossOver’s GUI or the command line:

```bash

# Using CrossOver GUI:

# Open CrossOver_Endfield_Patch.app → select the bottle → "Install Application into Bottle"

# Or via CLI (replace with your downloaded launcher path):

"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```bash

Follow the launcher’s on‑screen instructions to log in and download the game.

#### 3.2.6 Run the game

**From the Gryphline launcher (recommended):**

1. Open **`CrossOver_Endfield_Patch.app`** – **not** the stock `CrossOver.app`.
2. Select the **Arknights Endfield** bottle.
3. Double‑click **GRYPHLINK**.
4. In the launcher, use the **dropdown next to Start → “Launch with DirectX 11”**.  
   *(The plain Start button uses the default Vulkan renderer, which is experimental.)*

**Or launch directly (adds `-force-d3d11`):**

```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging)

./scripts/launch-endfield.sh

# Or invoke wine directly:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

The game should reach the login screen. For graphics troubleshooting, see **Graphics & Performance** below.

---

## 4. Verification Steps

1. **Check the patched app signature**

   ```bash
   codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

   It should output `CrossOver_Endfield_Patch.app` and no errors.

2. **Confirm the swapped modules**

   ```bash
   otool -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so | grep -i rpath

# Should contain "@loader_path/../../../lib64"

```bash

3. **Run a trivial Wine app** (e.g., `winecfg`) from the patched bundle:

   ```bash
   /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/winecfg
```bash

   If it opens, the Wine binary loads correctly.

4. **Launch Endfield**

  - From the launcher → **Launch with DirectX 11**  
  - Or via `./scripts/launch-endfield.sh`

   Expected outcome: the login screen renders, ACE loads (`ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys`), and the game reaches the account login UI.

5. **Check graphics backend**

   In the game’s process (via `top` or `ps -M`), you should see `using d3dmetal as the graphics backend` in the Wine log (`CX_LOG` or `--debugmsg +process`).

---

## 5. Graphics & Performance (Post‑Launch)

- **DirectX 11** is the recommended renderer. The game defaults to Vulkan/DX12, which fail under CrossOver 26.3.
- **Vulkan** can be used experimentally with a newer MoltenVK (1.4.2+). See `graphics-performance.md` for details.
- **GPTK4** (D3DMetal 4) is an optional upgrade for newer macOS versions. Use the scripted `swap-into-crossover.sh` with `GPTK_DIR` set to the downloaded DMG’s `redist/lib/external` folder.

---

## 6. Troubleshooting Common Issues

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| **“CrossOver.app is version X, expected 26.3”** | The swap script expects a matching Wine ABI. | Install **CrossOver 26.3** (the exact version). Do not mix versions. |
| **“CrossOver_Endfield_Patch is damaged and can’t be opened”** (repeats) | The bundle seal is broken or missing. | Click **Cancel** (not *Move to Trash*), then re‑run `./scripts/swap-into-crossover.sh`. If you edited files manually, re‑seal: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`. |
| **ACE “driver error 13”** | Patched `ntdll.so`/`ntoskrnl.exe` not loading. | Verify the swap paths and that you launched the **patched** app (`CrossOver_Endfield_Patch.app`). |
| **Start programs from the CrossOver window**, not from `~/Applications/CrossOver/` | Those stubs have invalid signatures. | Always start games from the **CrossOver_Endfield_Patch** GUI. |
| **GRYPHLINK isn’t listed in the bottle** | Launcher shortcuts weren’t registered. | Re‑register: `/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install` |
| **White / blank screen after a game update** | Game reset renderer to Vulkan/DX12. | Force **DirectX 11** via the launcher’s “Launch with DirectX 11” or `-force-d3d11`. |
| **Vulkan mode: screen goes black after changing FPS / V‑Sync** | CrossOver’s MoltenVK 1.2.10 swapchain bug. | Upgrade MoltenVK to 1.4.2 (the script does this by default) or play in DirectX 11. |
| **`unityplayer.dll` “missing or corrupt” (error 1114)** | Graphics DLLs were overwritten with D3DMetal copies. | Restore defaults from a stock `CrossOver.app` (`lib/wine/x86_64-windows/`). Launch via the Gryphline launcher. |
| **High Resolution Mode renders a white screen** | Known bug – leave it **off**. |
| **Black screen on later launches** | Game registry data corrupted. | Delete the game’s registry (`HKCU\Software\Gryphline\Endfield` and `…\Gryphline\sdk_data\…`) via CrossOver → *Run Command* → `regedit`, then log in again. |
| **Freeze with sound on a 16 GB Mac** | Memory pressure. | Quit background apps, force‑quit the game, free memory, relaunch. |

For deeper logs, run:

```bash

# Lightweight (errors only)

DEBUG=light ./scripts/launch-endfield.sh > wine.log 2>&1

# Full CrossOver log (heavy)

CX_LOG="$HOME/endfield-cxlog.txt" ./scripts/launch-endfield.sh
```bash

---

## 7. Further Reading & Related Docs

- **Installation & setup** – full step‑by‑step with engineering background: `docs/installation.md`
- **Graphics performance** – backends, GPTK4, Vulkan experimental path: `docs/graphics-performance.md`
- **Technical architecture** – under‑the‑hood details, Rosetta fixes, ACE patches: `docs/technical.md`
- **Performance on 16 GB Macs** – measured memory/CPU/GPU behaviour: `docs/14-performance-on-16gb-macs.md`
- **Troubleshooting** – common failures and fixes: `docs/troubleshooting.md`
- **Scripts README** –
