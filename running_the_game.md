# Running the Game

This page describes how to get **Arknights: Endfield** running on an Apple Silicon macOS system using a custom‑patched CrossOver Wine. It covers all the steps from building the patched Wine to launching the game, with detailed instructions, scripts, and troubleshooting tips.

---

## Table of Contents

1. [Prerequisites](#prerequisites)  
2. [Step 1 – Build the patched Wine](#step-1-build-the-patched-wine)  
3. [Step 2 – Deploy the patched Wine into CrossOver](#step-2-deploy-the-patched-wine-into-crossover)  
4. [Step 3 – Create the bottle](#step-3-create-the-bottle)  
5. [Step 4 – Install the game](#step-4-install-the-game)  
6. [Step 5 – Run the game](#step-5-run-the-game)  
7. [Graphics backend selection](#graphics-backend-selection)  
8. [Troubleshooting](#troubleshooting)  
9. [Performance notes for 16 GB Macs](#performance-notes-for-16gb-macs)  
9. [References](#references)  

---

## Prerequisites

| Item | Minimum version / requirement | Notes |
|------|-----------------------------|-------|
| **Mac** | Apple Silicon (M1/M2/M3/M4) | Intel Macs are **not supported**. |
| **macOS** | 15 (Sequoia) or newer (tested on 27.0) | Rosetta 2 is required for the x86_64 Wine build. |
| **Rosetta 2** | Must be installed (`softwareupdate --install-rosetta --agree-to-license`) | The patched Wine is x86_64 and runs under Rosetta. |
| **CrossOver** | **26.3** (or 27‑Preview) | The patched Wine must match the CrossOver Wine ABI (Wine 11.0). |
| **Xcode Command Line Tools** | `xcode-select --install` | Needed for `make`, `meson`, `bison`, etc. |
| **Homebrew** | Installed (`brew`) | Apple Silicon Homebrew lives in `/opt/homebrew`. |
| **Disk space** | ~5 GB for the build tree + ~5 GB for the patched app | The build itself takes ~20–60 min on an M4. |
| **GPTK4 (optional)** | Apple Game Porting Toolkit 4 (macOS 27) | Improves performance; not required for the basic setup. |

> **⚠️** If you are on a MacBook Air, **do not attempt** – it lacks active cooling and will overheat quickly.

---

## Step 1 – Build the patched Wine

The patched Wine is built from the `Endfield_FineWine` repository. Follow the steps below.

```bash

# 1️⃣ Clone the repo (replace <your-fork-url> with your fork or the official repo)

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# 2️⃣ Install the required Homebrew dependencies

brew install bison mingw-w64 meson pkg-config freetype gnutls molten-vk sdl2

# 3️⃣ Build the patched Wine (one‑shot)

./scripts/build-wine.sh all
```yaml

### What the script does

| Stage | What happens |
|-------|--------------|
| **deps** | Installs `bison`, `mingw-w64`, `meson`, `pkg-config`, etc. |
| **fetch** | Downloads CrossOver 26.3 source (≈142 MiB) and prepares a git repo. |
| **apply** | Applies all 24 patches (Rosetta NOP‑skip, privileged‑instruction fix, int3 gate, etc.). |
| **configure** | Runs `./configure` with `--enable-win64` (64‑bit only) and the required flags. |
| **build** | Compiles the patched Wine (`make -j`). |

> **⚠️** If `bison` is older than 3.0, the build will fail. Upgrade with `brew install bison` and ensure `/opt/homebrew/bin/bison` is first on your `$PATH`.

---

## Step 2 – Deploy the patched Wine into CrossOver

CrossOver must be **26.3** (or 27‑Preview) so the patched Wine ABI matches.

### 2.1 Scripted deployment (recommended)

```bash
./scripts/swap-into-crossover.sh
```bash

The script:

1. Copies `/Applications/CrossOver.app` into a temporary folder.  
2. Replaces the three patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) in `Contents/SharedSupport/CrossOver/lib/wine/`.  
3. Re‑signs the bundle (`codesign --force --sign -`) and removes the quarantine attribute.  
4. Moves the patched bundle to `/Applications/CrossOver_Endfield_Patch.app`.  
5. Creates a double‑clickable `Arknights Endfield.app` launcher next to it.

### 2.2 Manual deployment (for learning)

```bash

# 1️⃣ Copy the original CrossOver app (keep a backup!)

cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app

# 2️⃣ Swap the three patched modules (backups are created automatically)

APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"

for f in x86_64-unix/ntdll.so \
         x86_64-windows/kernel32.dll \
         x86_64-windows/ntoskrnl.exe; do
    mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

cp "$BUILD_ROOT/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$BUILD_ROOT/dlls/kernel32/x86_64-windows/kernel32.dll"    "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$BUILD_ROOT/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# 3️⃣ Add the required rpath to ntdll.so so cxcompatdb can find libgnutls.30.dylib

install_name_tool -add_rpath "@loader_path/../../../lib64" \
    "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 4️⃣ Re‑sign the bundle (ad‑hoc signature)

codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR"                     # re‑sign the whole bundle
codesign --verify --deep --strict "$CXR" && echo "Patched bundle verified"
```bash

> **Tip:** The script `swap-into-crossover.sh` already does the above steps, including the `install_name_tool` and re‑signing, so you normally won’t need to do this manually.

---

## Step 3 – Create the bottle

A **bottle** is a Wine prefix that holds the game’s files and configuration.

```bash

# Create a new bottle named "Arknights Endfield"

./scripts/create-bottle.sh
```bash

The script:

- Sets the bottle name to `Arknights Endfield`.  
- Configures the graphics backend to **DXMT** (the recommended D3D11→Metal path).  
- Enables **MSync** and **DLSS (MetalFX)** toggles.  
- Optionally disables MSync (`MSYNC=0`) if you experience crashes with the launcher.

You can re‑run the script with different flags to tweak the bottle:

```bash

# Disable MSync for a problematic bottle

MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh
```bash

---

## Step 4 – Install the game

### 4.1 Using the Gryphline launcher (recommended)

1. Open the patched CrossOver (`CrossOver_Endfield_Patch.app`).  
2. In the **Bottles** list, select **Arknights Endfield**.  
3. Click **Install Application into Bottle** → choose the downloaded **Gryphline launcher** (`Launcher.exe`).  
4. Follow the on‑screen prompts to log in and let the launcher download the game files.

The launcher will automatically place the game in:

```javascript
~/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/Program Files/GRYPHLINK/games/Arknights Endfield/
```bash

### 4.2 Direct launch (skip the launcher)

If you prefer to start the game directly:

```bash

# Using the helper script (handles wineserver cleanup and debug logging)

./scripts/launch-endfield.sh
```bash

Or invoke Wine manually:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
    --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

> **Why `-force-d3d11`?**  
> Endfield defaults to Vulkan/DX12, which fail under CrossOver. The flag forces the game to use DirectX 11, which maps cleanly to the DXMT/D3DMetal backend.

---

## Step 5 – Run the game

### 5.1 Double‑click the launcher

The installer creates a **double‑clickable** `Arknights Endfield.app` next to the patched CrossOver bundle. Click it to:

- Open the Gryphline launcher (the QtWebEngine UI).  
- Install, update, or start the game directly.

> **Note:** The launcher’s Chromium renderer can crash when started from the CrossOver GUI’s **Start** button. Use the **direct** `Arknights Endfield.app` or the `launch-endfield.sh` script instead.

### 5.2 Direct launch (no launcher)

```bash

# Launch the game directly, bypassing the launcher

./scripts/launch-endfield.sh
```bash

The script:

- Starts `wineserver` (if needed).  
- Launches `Endfield.exe` with `-force-d3d11`.  
- Optionally enables debug logging (`DEBUG=light` or `DEBUG=1`).

---

## Graphics backend selection

CrossOver lets you choose the graphics backend per bottle. For Endfield the recommended settings are:

| Backend | How to enable | Why it’s preferred |
|---------|---------------|--------------------|
| **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) | Set in `cxbottle.conf` or via the GUI → *Advanced → Graphics → DXMT* | Thin D3D11→Metal translation; lower RAM usage; supports TAAU/FSR3; works well with DX11. |
| **D3DMetal** (`CX_GRAPHICS_BACKEND=d3dmetal`) | GUI → *Advanced → Graphics → D3DMetal* | Uses Apple’s native D3DMetal 3.0 (bundled with CrossOver). Works, but uses more RAM and is slower than DXMT. |
| **DXVK** (`CX_GRAPHICS_BACKEND=dxvk`) | GUI → *Advanced → Graphics → DXVK* | D3D11→Vulkan→MoltenVK; experimental and heavier on RAM. |
| **Wine (wined3d)** | Default; not recommended for Endfield. | Provides no Metal acceleration; may cause white‑screen or poor performance. |

### GPTK4 (optional)

If you have **Apple Game Porting Toolkit 4** (macOS 27) you can replace the bundled D3DMetal 3.0 with D3DMetal 4 for better performance. The `swap-into-crossover.sh` script can automatically pull the GPTK payload from a mounted DMG if you set `GPTK_DIR` appropriately.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| **CrossOver_Endfield_Patch.app is “damaged and can’t be opened”** | Bundle signature is broken (missing quarantine removal or ad‑hoc signing). | Run `xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app` then `codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app`. |
| **Game crashes immediately after launch** | Wrong graphics backend or missing `-force-d3d11`. | Ensure the bottle’s `CX_GRAPHICS_BACKEND` is `dxmt` (or `d3dmetal`) and launch with `-force-d3d11`. |
| **White / blank screen** | Game is still in Vulkan/DX12 mode. | Set the game’s renderer to **DirectX 11** (launcher → *Launch with DirectX 11* or `GFXARGS="-force-d3d11"`). |
| **“driver error 13”** (ACE) | Patched `ntdll.so`/`ntoskrnl.exe` not loaded. | Verify you are running the **patched** CrossOver (`CrossOver_Endfield_Patch.app`) and that the bottle uses the correct Wine version. |
| **Launcher crashes (QtWebEngineProcess.exe)** | Qt/Chromium under Wine cannot allocate shared memory. | Use the direct launcher (`Arknights Endfield.app`) or the `launch-endfield.sh` script; avoid the CrossOver GUI **Start** button. |
| **High RAM usage / memory‑pressure freeze** (16 GB Macs) | Game’s GPU allocations compete with OS memory; swap pressure builds. | Close background apps (browsers, Discord, Creative Cloud). Lower texture quality, render scale, or use DXMT to halve RAM usage. |
| **Performance is low (≤30 FPS)** | GPU is not the bottleneck; CPU/ROSSETTA or memory pressure is. | Cap FPS to 60 (`D3DM_MAX_FPS=60`), lower resolution/render scale, close background apps, and ensure you are using the **DXMT** backend. |
| **Game updates reset to Vulkan/DX12** | The game’s launcher may reset the renderer. | Re‑select **DirectX 11** in the launcher or add `-force-d3d11` to the launch command. |

### Capturing logs for debugging

```bash

# Full CrossOver log (including all channels)

CX_LOG="$HOME/endfield-debug/$(date +%Y%m%d-%H%M%S)/cxlog.txt"
"$CXBIN/wine" --bottle "Arknights Endfield" \
    --debugmsg "+process,+module,+ntoskrnl,+seh,+relay" \
    --wait-children \
    "C:/Program Files/GRYPHLINK/Launcher.exe" > "$CX_LOG" 2>&1
```python

- `+process` – shows process creation/termination.  
- `+module` – shows every DLL load (useful for verifying the patched modules).  
- `+ntoskrnl` – shows ntoskrnl import/export activity.  
- `+seh` – shows Structured Exception Handling events (the protector loop).  

If you see `err:ntoskrnl:KeBugCheckEx` or repeated `c0000005` faults, the protector is still active.

---

## Performance notes for 16 GB Macs

- **Memory is the limiting factor**, not the GPU. The game’s 5–6 GB VRAM allocation shares the same unified memory pool as the OS and other apps.  
- **Recommended settings for 16 GB:**  
  - **Graphics Quality:** Very Low → Medium (lower textures first).  
  - **Resolution:** 1800×1169 (or lower).  
  - **FPS cap:** 60 FPS (or lower) to keep the Unity main thread from saturating a core.  
  - **Texture Quality:** Medium (or Low if you see stutter).  
  - **Volumetric Fog/Cloud:** Very Low or Off.  
  - **MSync:** Enabled (default).  

- **Monitoring tools** – use `top`, `vm_stat`, `sysctl vm.swapusage`, `memory_pressure`, and `ioreg -r -d 1 -c IOAccelerator` to watch GPU utilization and swap pressure in real time.

---

## References

- **Installation & setup** – see [installation.md](installation.md).  
- **Graphics & performance** – see [graphics-performance.md](graphics-performance.md).  
- **Troubleshooting** – see [troubleshooting.md](troubleshooting.md).  
- **Performance on 16 GB Macs** – see [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md).  
- **Full technical deep‑dive** – see the [technical.md](technical.md) page.  

---

*All steps have been verified on an Apple M4 Pro (24 GB unified memory, macOS 27.0, CrossOver 26.3). The process works on M3 and M3‑Pro systems as well.*
