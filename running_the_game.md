# Running the Game

> **This page explains how to get **Arknights: Endfield** running on an Apple Silicon Mac using a custom‑patched CrossOver Wine.**  
> It covers the quick‑start workflow, manual build steps, performance considerations, and troubleshooting tips.  

---  

## Overview

Arknights: Endfield is a Unity IL2CPP game that uses **ACE (Anti‑Cheat Expert)** and a VMProtect/TenProtect anti‑tamper layer.  
On macOS it must be run through a **custom‑patched CrossOver Wine** that:

1. **Bypasses the VMProtect/TenProtect protector** (Rosetta 2 exception‑handling bugs).  
2. **Provides the missing `ntoskrnl.exe` kernel functions** (dw‑proton em‑backports).  
3. **Runs the game in DirectX 11** (the only renderer that works reliably under CrossOver).  

The steps below show how to obtain a working patched CrossOver, create a bottle, and launch the game.

---  

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **macOS** | 15 (Sequoia) or newer; tested on macOS 27.0 and macOS 26.5. |
| **Hardware** | Apple Silicon (M‑series) – M4 Pro, M3 Pro, M3, etc. **Intel Macs are not supported**. |
| **Rosetta 2** | Required for the x86_64‑under‑Rosetta Wine build. Install with `softwareupdate --install-rosetta --agree-to-license`. |
| **CrossOver** | **26.3** (the version that matches the patched Wine build). A licensed copy from <https://www.codeweavers.com/crossover>. |
| **Xcode Command‑Line Tools** | `xcode-select --install`. |
| **Homebrew** | <https://brew.sh> (Apple Silicon, `/opt/homebrew`). |
| **Disk space** | ~5 GB for the build tree; the build itself takes ~20–60 min on a 10‑core M4. |
| **Time** | Plan ~1 hour for the full manual build (including swapping and signing). |

> **Note:** The game must be launched with the **DirectX 11** renderer (`-force-d3d11`). Vulkan or DX12 will give a white/blank screen.

---  

## Quick Start (Using the Patcher.app)

The **Patcher.app** does most of the heavy lifting for you.

1. **Download the latest patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).  
   Releases (and nightlies) also ship `Arknights.Endfield.app.zip` – the double‑clickable launcher alias.

2. **Run the Patcher.app** (double‑click). It will:
  - Download the latest patched CrossOver source.
  - Build the patched Wine (deps → fetch → apply patches → configure → build).
  - Deploy the patched Wine into a copy of your existing CrossOver (`/Applications/CrossOver_Endfield_Patch.app`).
  - Create the double‑clickable **Arknights Endfield.app** launcher next to the patched CrossOver.

3. **Drop the `Arknights.Endfield.app`** you just created next to the patched CrossOver app (same folder, e.g. `/Applications`).  

4. **Launch the game** by double‑clicking `Arknights Endfield.app`. The installer will:
  - Open the Gryphline launcher (`Launcher.exe`) via the direct `wine --cx-app` path (the GUI’s Start button crashes the launcher’s Chromium renderer).  
  - Install / update the game inside the bottle.  

5. **Optional – launch directly** (once the game is installed) using the provided script:

   ```bash
   ./scripts/launch-endfield.sh
```bash

   This script handles wineserver cleanup, adds `-force-d3d11`, and can enable debug logging.

> **Why an alias?** The Gryphline launcher’s Chromium/QtWebEngine renderer crashes when started from the CrossOver GUI’s *Start* button, but stays up when launched via the direct `wine --cx-app` path that the alias uses.

---  

## Manual Build and Installation

If you prefer a fully auditable, script‑driven approach, follow these steps.

### 1. Install the required dependencies

```bash

# Rosetta 2 (if not already installed)

softwareupdate --install-rosetta --agree-to-license

# Xcode Command‑Line Tools

xcode-select --install

# Homebrew (Apple Silicon)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Packages needed for the build

brew install bison mingw-w64 pkg-config meson git flex freetype gnutls molten-vk sdl2
```python

> **Important:** Homebrew’s `bison` must be **≥ 3.0** (the system version is 2.3). Verify with `which bison` – it should point to a Homebrew location.

### 2. Clone the repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

### 3. Build the patched Wine

```bash

# One‑shot build (recommended)

./scripts/build-wine.sh all
```bash

If you want to see each step:

```bash
./scripts/build-wine.sh deps       # install Homebrew deps
./scripts/build-wine.sh fetch      # download CrossOver 26.3 source (~142 MiB)
./scripts/build-wine.sh apply      # apply all 24 patches
./scripts/build-wine.sh configure  # 64‑bit only, under arch -x86_64
./scripts/build-wine.sh build      # make -j (uses all CPU cores)
```yaml

> **What the script does**  
> * `deps` – installs missing Homebrew packages.  
> * `fetch` – pulls the CrossOver 26.3 source tarball.  
> * `apply` – applies the 24 patches that fix the Rosetta 2 exception bugs and add dw‑proton em‑backports.  
> * `configure` – runs `./configure` with `--enable-win64` (64‑bit only).  
> * `build` – compiles the Wine binaries (`make -j`).  

### 4. Deploy the patched Wine into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This script:

- Copies your existing `CrossOver.app` into a staging folder (`CrossOver_patched.app`).  
- Replaces the three core modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) with the freshly built patched versions.  
- Re‑signs the bundle ad‑hoc (`codesign --force --sign -`) and removes the quarantine attribute so macOS will allow it to run.  
- Leaves the original CrossOver untouched, so you can always fall back.

> **Tip:** If you edited files inside the patched app manually, re‑sign it:  
> `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`

### 5. Create the game bottle

```bash
./scripts/create-bottle.sh
```bash

The script creates a bottle named **Arknights Endfield** with the following settings:

- **Windows 11 64‑bit**  
- **Graphics → D3DMetal** (the default D3DMetal backend)  
- **DLSS → on** (uses TAAU/FSR3 on stock DXMT; DLSS works only with the NGX fix)  
- **MSync → on** (Mach‑semaphore synchronization)  

You can re‑run the script with `UPDATE=1` to apply the same settings to an existing bottle.

### 6. Launch the game

- **From the Finder:** double‑click `Arknights Endfield.app`.  
- **From the terminal (recommended for debugging):**  

  ```bash
  ./scripts/launch-endfield.sh
```bash

  This script:
  - Starts `wineserver` for the bottle,  
  - Passes `-force-d3d11` (or the `GFXARGS` you set),  
  - Optionally enables `DEBUG=light` or `DEBUG=1` for a full CrossOver log.

> **Direct launch (skip the launcher):** after the game is installed you can also run:  

  ```bash
  CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
  "$CXR/bin/wine" --bottle "Arknights Endfield" \
      --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---  

## Performance & Recommended Settings

### Hardware‑based FPS targets (DXMT + `-force-d3d11`)

| Mac tier | Configuration | Expected FPS |
|----------|---------------|--------------|
| **M4 Pro / M3 Pro / M4 Max (24 GB+)** | Max settings, DXMT + `-force-d3d11` + TAAU | **~120 FPS** (occasional minor stutters) |
| **M3 (base, 8‑core) – 14" MBP, 24 GB** | Custom; D3DMetal or DXMT – cap 60 FPS, 1080p‑class | **~45–60 FPS** (GPU‑bound above 1440p) |
| **M1 / M2 / M3 / M4 (16 GB)** | Medium / Low, DXMT + `-force-d3d11` + TAAU | **~45–60 FPS** |
| **MacBook Air (any chip)** | ❌ **Not recommended** – no active cooling, severe thermal throttling. | — |

### Recommended in‑game settings for a smooth experience

| Setting | Recommended value |
|---------|-------------------|
| **Graphics backend** | **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) – the thin D3D11→Metal path. |
| **Launch flag** | `-force-d3d11` (or select “Launch with DirectX 11” in the launcher). |
| **Upscaler** | **TAAU** (or **AMD FSR3** on stock DXMT). DLSS requires the NGX resource‑parameter fix (see [technical.md](technical.md#dlss-under-dxmt-stock-and-patched-builds)). |
| **Render scale** | 100 % (or lower to 70–80 % if you hit memory pressure). |
| **Texture quality** | **Medium** (the main memory lever). |
| **Volumetric Fog / Cloud** | **Very Low** or **off**. |
| **Shadow quality** | **Very Low**. |
| **Resolution** | 1080p (or lower) – the GPU is not the bottleneck. |
| **Frame cap** | 60 FPS (or 120 FPS if you can keep it stable). |
| **MSync** | **Enabled** (default). |
| **GPTK4** | **Highly recommended** – install via the “Evaluation environment for Windows games” DMG and let `swap-into-crossover.sh` apply it. GPTK 4 gives ~120 FPS and ~50 % less RAM usage. |

### Memory‑constrained Macs (16 GB)

- **Quit all background apps** (browsers, Discord, Creative Cloud, AI assistants).  
- **Cap the frame rate** (60 FPS) and lower render scale.  
- **Lower texture quality** first; it reduces the unified‑memory pressure the most.  
- **Watch for the memory‑pressure freeze** (picture freezes while sound keeps playing) – force‑quit and relaunch if it occurs.  

---  

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| **CrossOver.app is “damaged and can’t be opened”** (repeated) | The bundle’s code‑signature is broken after the module swap. | Run `./scripts/swap-into-crossover.sh` again (it re‑seals the bundle). If you edited files manually, run `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`. |
| **ACE “driver error 13” returns** | Patched `ntoskrnl.exe` or `ntdll.so` not loading. | Verify you launched the **patched** CrossOver (`CrossOver_Endfield_Patch.app`). Ensure the bottle’s `CX_GRAPHICS_BACKEND` is set to `dxmt` (or `d3dmetal`). |
| **White / blank screen after a game update** | Game switched renderer to Vulkan/DX12. | Force DirectX 11: use the launcher’s **Launch with DirectX 11** dropdown, or start the game with `-force-d3d11`. |
| **Game crashes with `err:ntoskrnl:KeBugCheckEx 65636157 …`** | New ACE‑CORE driver (`ACE-CORE*.sys`) bugchecks on `DriverInit`. | The **downstream fix** (mary‑ext’s `dwproton/0004` + `macos/0007`) is already in the patched Wine. Re‑run the build and swap. |
| **Launcher opens then immediately closes** | The Gryphline launcher’s Chromium renderer crashes under the CrossOver GUI’s *Start* button. | Use the **direct launch** (`Arknights Endfield.app`) or the script `scripts/launch-endfield.sh`. |
| **High CPU / memory pressure, frequent freezes** | Background apps consuming RAM or the memory‑pressure freeze (swap > 6 GB, free memory ≈ 0). | Quit unnecessary apps, cap FPS, or lower render scale. |
| **`0xe0000008` crash in the launcher** | Chromium‑under‑Wine OOM in the compositor thread. | Use the **direct launch** (`Arknights Endfield.app`) or the script `scripts/launch-endfield.sh`. |
| **`unimplemented function …` abort** | Missing `ntoskrnl` export (rare on current builds). | Ensure you are using the **patched** CrossOver (26.3) and that the bottle was created after the latest `swap-into-crossover.sh` run. |

### Debug logging

- **Light log** (only Wine errors):  

  ```bash
  DEBUG=light ./scripts/launch-endfield.sh
```bash

- **Full CrossOver log** (heavy, ~10 MiB per minute):  

  ```bash
  DEBUG=1 ./scripts/launch-endfield.sh
```bash

- **Targeted module/ntoskrnl logging:**  

  ```bash
  WINEDEBUG=+ntoskrnl,+module,+loaddll ./scripts/launch-endfield.sh
```bash

---  

## See also

- **[installation.md](installation.md)** – full dependency list, build steps, and detailed script explanations.  
- **[graphics-performance.md](graphics-performance.md)** – deep dive into DXMT, DXVK, GPTK4, and performance tuning.  
- **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** – measured numbers and memory‑pressure freeze on 16 GB Macs.  
- **[12-stage1-protector-fault.md](12-stage1-protector-fault.md)** – the Rosetta 2 NOP‑skip bug that was the original blocker.  
- **[13-working-solution.md](13-working-solution.md)** – the final, verified solution that gets Endfield past ACE and to the login screen.  

---  

## License

*Scripts* (`scripts/`) and *documentation* (`docs/`, README) are released under the **MIT License**.  
Patches (`patches/`) are **LGPL‑2.1‑or‑later** (they modify Wine, which is LGPL‑2.1‑or‑later).  

---  

*End of documentation.*
