# Endfield_FineWine — Overview

**Arknights: Endfield** runs on Apple Silicon macOS under a custom‑patched **CrossOver** Wine build. This project supplies the necessary compatibility patches, anti‑cheat fixes, and deployment scripts that let the game launch, pass the **ACE (Anti‑Cheat Expert)** checks, and render through Apple’s **D3DMetal** graphics stack.

---

## Project Summary

| Item | Details |
|------|---------|
| **Name** | Endfield_FineWine |
| **Purpose** | Enable **Arknights: Endfield** to run on Apple Silicon macOS via a **custom‑patched CrossOver Wine** build. |
| **Scope** | Patches Wine (x86_64 under Rosetta 2), adds dw‑proton anti‑cheat back‑ports, fixes Rosetta‑2 bugs, and provides scripts for building, swapping, and signing the patched bundle. |
| **Status** | ✅ **Working** – verified on M4 Pro (24 GB), M3, M4 (16 GB) and macOS 27.0/26.5. |
| **Primary Docs** | • [installation.md](installation.md) – full build & deployment guide  <br>• [graphics-performance.md](graphics-performance.md) – backend & performance tuning  <br>• [troubleshooting.md](troubleshooting.md) – common failures & fixes  <br>• [13-working-solution.md](13-working-solution.md) – the complete solution (stage‑1 & stage‑2 fixes). |

---

## What the Project Does

1. **Anti‑cheat compatibility** – dw‑proton patches make the **ACE** kernel driver (`ACE-BASE.sys`) load and the user‑mode ACE components initialise without the “driver error 13” abort.  
2. **Rosetta 2 bug fixes** – two novel patches in `dlls/ntdll/unix/signal_x86_64.c` eliminate the **plain NOP** and **privileged‑instruction** crashes that prevented the VMProtect/TenProtect “tpshell” protector from executing.  
3. **Module swap** – only three Wine modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) are replaced in a copy of CrossOver, keeping the rest of the bundle (D3DMetal, fonts, TLS, etc.) untouched.  
4. **Graphics pipeline** – the game is forced to **DirectX 11** (`-force-d3d11`) and rendered through **D3DMetal** (or DXMT/DXVK) so that the anti‑cheat can see a valid kernel driver.  
5. **Deployment scripts** – `scripts/swap-into-crossover.sh`, `scripts/create-bottle.sh`, `scripts/launch-endfield.sh`, etc., automate the entire workflow from source checkout to a double‑clickable launcher.  

---

## Current Capabilities

- **ACE anti‑cheat** passes completely; no “driver error 13” aborts.  
- **Graphics** – runs at **~120 FPS** on an M4 Pro (24 GB) with Max settings, DXMT + `-force-d3d11`, TAAU upscaling.  
- **Memory** – ~8–12 GB RAM usage on the M4 Pro; ~5–6 GB GPU VRAM (shared unified memory).  
- **Thermal** – ~90 °C under load on actively‑cooled Macs; MacBook Air is **off‑limits** (no active cooling).  
- **Launcher** – the Gryphline launcher (`Launcher.exe`) works via the direct `wine --cx-app` path; the CrossOver GUI “Start” button crashes the Chromium renderer (see [15](15-launcher-qtwebengine-crash.md)).  
- **Optional GPTK4** – Apple’s Game Porting Toolkit 4 can be installed manually for a ~50 % RAM reduction and higher FPS (requires macOS 27+).  

---

## Quick‑Start Installation

### 1️⃣ Using the Patcher.app (recommended)

1. **Download the latest patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).  
2. The patcher also ships `Arknights.Endfield.app.zip` – drop this zip next to the patched CrossOver bundle.  
3. Run `Patcher.app` (double‑click). It will:  

  - Build the patched Wine (`scripts/build-wine.sh all`).  
  - Deploy the patched modules into a copy of CrossOver (`scripts/swap-into-crossover.sh`).  
  - Re‑sign the bundle and remove quarantine attributes.  

4. After the patcher finishes, you will have:  

  - `/Applications/CrossOver_Endfield_Patch.app` (the patched CrossOver).  
  - `Arknights Endfield.app` (the double‑clickable launcher).  

5. **Launch** `Arknights Endfield.app` – the Gryphline launcher opens, you install/update, and the game starts.

### 2️⃣ Manual Build & Installation (auditable)

```bash

# 1️⃣ Clone the repo (use your fork if you plan to contribute)

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# 2️⃣ Install build dependencies (Homebrew)

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config \
    freetype gnutls molten-vk sdl2

# 3️⃣ Build the patched Wine (deps → fetch → apply → configure → build)

./scripts/build-wine.sh all

# 4️⃣ Deploy the patched modules into a copy of CrossOver

./scripts/swap-into-crossover.sh

# 5️⃣ Create the game bottle (Win11 64‑bit, D3DMetal + DLSS + MSync)

./scripts/create-bottle.sh

# 6️⃣ Install the Gryphline launcher into the bottle (via CrossOver GUI or CLI)

# – download the Windows launcher from https://endfield.gryphline.com

# – in CrossOver → “Arknights Endfield” → *Install Application into Bottle*

# 6️⃣ (Optional) Create a double‑clickable launcher app

./scripts/make-launcher-app.sh
```bash

> **Note:** The build takes ~10‑60 minutes on a 10‑core M4; a cold CI runner may take 1.5‑2.5 h.

### 7️⃣ Run the Game

- **Via the launcher:** double‑click `Arknights Endfield.app`.  
- **Direct launch (skip launcher):**  

  ```bash
  ./scripts/launch-endfield.sh          # handles wineserver cleanup, debug logging

# or invoke wine directly:

  CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
  "$CXR/bin/wine" --bottle "Arknights Endfield" \
      --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
      -force-d3d11
```bash

---

## Running the Game – Key Options

| Action | Command / Setting | Effect |
|--------|-------------------|--------|
| **Force DirectX 11** | `-force-d3d11` (in‑game or via `launch-endfield.sh`) | Bypasses Vulkan/DX12; uses the mature D3DMetal/DXMT path. |
| **Graphics backend** | CrossOver bottle → *Advanced Settings → Graphics* → **DXMT**, **D3DMetal**, or **DXVK** | Determines which D3D→Metal translation layer is used. |
| **DLSS / Upscaling** | Enable **TAAU** or **AMD FSR3** on stock DXMT; enable **DLSS (MetalFX)** with the NGX fix (see [graphics-performance.md](graphics-performance.md)). |
| **MSync** | Enabled by default in the bottle (`WINEMSYNC=1`). Disable with `MSYNC=0` if you see crashes. |
| **Debug logging** | `DEBUG=light ./scripts/launch-endfield.sh` (Wine errors only) or `DEBUG=1` (full CrossOver log). |
| **Rosetta 2** | Required – `softwareupdate --install-rosetta --agree-to-license`. The patched Wine is x86_64, so Rosetta translates it to arm64. |

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|--------|--------------|-----|
| **CrossOver.app is damaged / can’t be opened** | Bundle signature broken after module swap. | Re‑run `./scripts/swap-into-crossover.sh` (it re‑seals the bundle). If you edited files manually, run `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`. |
| **ACE “driver error 13”** | Patched `ntoskrnl.exe` or `ntdll.so` not loading. | Verify you launched the **patched** CrossOver (`CrossOver_Endfield_Patch.app`). Check that the bottle’s `CX_GRAPHICS_BACKEND` is set to `dxmt` or `d3dmetal`. |
| **White / blank screen after a game update** | Game switched renderer to Vulkan/DX12. | Set the game’s **Launch with DirectX 11** option in the Gryphline launcher, or start with `-force-d3d11`. |
| **Black screen on later launches** | Registry/settings cache corrupted. | Use CrossOver → *Run Command* → `regedit` → delete `HKCU\Software\Gryphline\Endfield` and `…\sdk_data\…` (login cache). Log in again. |
| **Game freezes with sound still playing** | Memory‑pressure freeze (swap > 6 GB, free memory ≈ 0). | Force‑quit, free memory (close browsers, Discord, etc.), then relaunch. |
| **Launcher crashes immediately** | Chromium/QtWebEngine renderer (`QtWebEngineProcess.exe`) dies under the CrossOver GUI “Start” path. | Use the **direct wine path** (`Arknights Endfield.app`) or the script `scripts/launch-endfield.sh`. |
| **High CPU / stutter on 16 GB Macs** | CPU‑bound Rosetta translation + memory pressure. | Close background apps, lower in‑game settings (Texture → Medium, Shadows → Very Low), and keep the bottle’s **MSync** enabled. |
| **`d3d11: failed to create device and context (80004005)`** | `ntdll.so` missing `@loader_path/../../../lib64` rpath → `cxcompatdb.so` cannot load D3DMetal. | Ensure `install_name_tool -add_rpath "@loader_path/../../../lib64" …/x86_64-unix/ntdll.so` is run after each rebuild, then re‑sign the bundle. |

### Helpful Commands

```bash

# Show the current CrossOver version and Wine base version

/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Verify the patched ntdll.so has the required rpath

codesign -dv --entitlements :- /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so

# Capture a failure log (use the helper script)

./scripts/01-capture-failure.sh   # runs with WINEDEBUG=+ntoskrnl,+module,+loaddll,+seh,+process
```text

---

## Where to Find More Information

| Topic | Documentation |
|-------|-----------------|
| **Full installation & build steps** | [installation.md](installation.md) |
| **Graphics back‑ends & performance tuning** | [graphics-performance.md](graphics-performance.md) |
| **Detailed troubleshooting** | [troubleshooting.md](troubleshooting.md) |
| **Performance on 16 GB Macs** | [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) |
| **Launcher crash (QtWebEngine)** | [15-launcher-qtwebengine-crash.md](15-launcher-qtwebengine-crash.md) |
| **ACE‑Core regression (Oct 2026)** | [14-ace-core-regression.md](14-ace-core-regression.md) |
| **Stage‑1 protector fault** | [12-stage1-protector-fault.md](12-stage1-protector-fault.md) |
| **Full working solution** | [13-working-solution.md](13-working-solution.md) |

---

## References & Further Reading

- **Project Wiki** – the generated wiki (linked from the Home page) contains the full engineering write‑up, milestone logs, and source‑code diffs.  
- **dw‑proton** – the upstream anti‑cheat patch set that this project builds upon: <https://dawn.wine/dawn-winery/wine-dwproton>.  
- **CrossOver source & bundle layout** – see [03-crossover-wine-architecture.md](03-crossover-wine-architecture.md).  
- **Rosetta 2 & Wine detection** – detailed in [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md).  

---

### TL;DR

- **Endfield works** on Apple Silicon macOS via a **custom‑patched CrossOver Wine** that swaps three core Wine modules, applies Rosetta 2 NOP/privileged‑instruction fixes, and uses dw‑proton’s ACE back‑ports.  
- **Installation** is either via the `Patcher.app` (download → run) or a manual build (`scripts/build-wine.sh …`).  
- **Run** the game with the provided launcher (`Arknights Endfield.app`) or directly with `scripts/launch-endfield.sh`.  
- **Troubleshoot** using the detailed guides; most failures are resolved by re‑signing the patched bundle, ensuring the correct graphics backend, or forcing DirectX 11.  

For any deeper dive, see the linked documentation pages above. Happy gaming!
