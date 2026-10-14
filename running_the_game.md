# Running the Game

> **Arknights: Endfield** runs on Apple Silicon macOS under a custom‑patched CrossOver Wine. This page describes the complete workflow: from building the patched Wine, deploying it into CrossOver, creating the game bottle, installing the game, and launching it with the correct settings. All steps are documented with code snippets, troubleshooting tips, and references to related documentation.

---

## Overview

Arknights: Endfield (Gryphline/Tencent) uses **ACE (Anti‑Cheat Expert)**, a rebranded TenProtect kernel driver. The game launches under CrossOver Wine only after:

1. The **VMProtect/TenProtect** anti‑tamper (`EndfieldBase.dll`) is bypassed.
2. The **ACE** anti‑cheat loads successfully.
3. The game renders via **Apple’s D3DMetal** (or DXMT/DXVK) using the **DirectX 11** renderer.

The steps below show how to build the patched Wine, deploy it into a copy of CrossOver, create the game bottle, install the game, and run it with the optimal settings.

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M‑series) – Intel is not supported. |
| **macOS** | 15 (Sequoia) or newer (tested on 27.0 / 26.5). |
| **Rosetta 2** | Required for the x86_64 Wine build. Install with:<br>`softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** (the swapped modules must match the Wine 11.0 ABI). Get a licensed copy from <https://www.codeweavers.com/crossover>. |
| **Xcode Command Line Tools** | `xcode-select --install` |
| **Homebrew** | <https://brew.sh> (Apple Silicon, `/opt/homebrew`) |
| **The game** | A licensed copy of **Arknights: Endfield** (installed via the Gryphline launcher). |
| **Disk space / time** | ~5 GB for the build tree; build takes ~10 min on an M4, longer on fewer cores. |

> **⚠️ MacBook Air is OFF‑LIMITS** – no active cooling, sustained CPU translation under Rosetta will cause severe thermal throttling and stalls.

---

## Quick Start

### Using the Patcher.app (recommended)

1. **Download the latest patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).  
2. **Mount the GPTK DMG** (the “Evaluation environment for Windows games …” DMG) from Apple’s Game Porting Toolkit page.  
3. Run **Patcher.app** – it will:  
  - Detect the mounted DMG,  
  - Apply the required Wine patches,  
  - Optionally install **GPTK4 / D3DMetal** (if you have the DMG mounted).  
  - Re‑sign the patched CrossOver bundle and verify it.  

> The patcher does **not** bundle CrossOver, Wine, Apple’s GPTK, or the game – you provide those yourself.

### Manual Build and Installation

#### 1. Install dependencies

| Dependency | Install command / notes |
|------------|------------------------|
| **Mac** | Apple Silicon (M‑series) only. |
| **macOS** | 15 (Sequoia) or newer (tested on 27.0 / 26.5). |
| **Rosetta 2** | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | Licensed 26.3 from CodeWeavers. |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | <https://brew.sh> (Apple Silicon, `/opt/homebrew`) |
| **bison** | `brew install bison` (must be ≥ 3.0 and on PATH) |
| **mingw‑w64** | `brew install mingw-w64` |
| **meson** | `brew install meson` |
| **pkg-config** | `brew install pkg-config` |
| **git** | Pre‑installed on macOS. |
| **The game** | Install via the Gryphline launcher after the bottle is created. |

#### 2. Clone and build the patched Wine

```bash

# 1️⃣ Clone the repository (replace <your-fork-url> with your fork or the official repo)

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# 2️⃣ Build the patched Wine (one‑shot)

./scripts/build-wine.sh all
```bash

If you prefer a step‑by‑step approach:

```bash

# a) Install build dependencies

./scripts/build-wine.sh deps

# b) Download CrossOver 26.3 source (the script will fetch it)

./scripts/build-wine.sh fetch

# c) Apply all patches

./scripts/build-wine.sh apply

# d) Configure for a 64‑bit build under Rosetta 2

./scripts/build-wine.sh configure

# e) Build the Wine binary

./scripts/build-wine.sh build
```python

> **Note:** The build script forces an **x86_64** build (`arch -x86_64 bash`) so the `#ifdef __x86_64__` int3 hack in dw‑proton will compile.

#### 3. Deploy the patched Wine into CrossOver

```bash

# This script copies /Applications/CrossOver.app into a staging folder,

# swaps the three patched modules, re‑signs the bundle, and moves it to

# /Applications/CrossOver_Endfield_Patch.app

./scripts/swap-into-crossover.sh
```text

The script automatically:

- Copies the original CrossOver.app (must be version 26.3).  
- Replaces `ntdll.so`, `kernel32.dll`, and `ntoskrnl.exe` with the patched versions.  
- Adds the required `@loader_path/../../../lib64` rpath to `ntdll.so`.  
- Re‑signs the bundle ad‑hoc (`codesign --force --sign -`) and removes the quarantine attribute.

If you prefer a manual approach, see **[05-swapping-into-crossover.md](05-swapping-into-crossover.md)** for a detailed walkthrough.

#### 4. Create the game bottle and install the game

```bash

# Create a new bottle named "Arknights Endfield" (Windows 11 64‑bit)

./scripts/create-bottle.sh
```bash

The script:

- Sets the bottle’s graphics backend to **DXMT** (DirectX 11 → Metal).  
- Enables **DLSS (via MetalFX)**, **MSync**, and other recommended options.  
- Installs the Gryphline launcher into the bottle (you can also do this manually via CrossOver’s GUI).

#### 5. Run the game

**From the Gryphline launcher (recommended):**

1. Open **CrossOver_Endfield_Patch.app** (not the stock CrossOver).  
2. Select the **Arknights Endfield** bottle.  
3. Click **GRYPHLINK** → the game’s launcher opens.  
4. In the launcher, use the **dropdown next to the Start button** and choose **“Launch with DirectX 11”**.  
  - This passes the `-force-d3d11` flag, forcing the game to use DirectX 11 instead of its default Vulkan/DX12 renderer.  

**Or launch Endfield.exe directly:**

```bash

# Example using the patched CrossOver binary

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
    --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" \
    -force-d3d11
```bash

**Debug logging (optional):**

```bash

# Light logging (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh
```text

---

## Technical Architecture (Brief)

- **Rosetta 2 fixes** – two patches in `dlls/ntdll/unix/signal_x86_64.c` that decode multi‑byte NOPs (`0F 1F`) and correctly handle privileged `mov cr3` instructions, preventing infinite unwind loops and ACE “driver error 13”.  
- **dw‑proton anti‑cheat patches** – implement 17 `ntoskrnl.exe` kernel back‑ports, spoof `KiUser*Dispatcher` with a naked `int3` stub, and replace relative `NtDelayExecution` waits with high‑resolution QPC busy‑waits.  
- **Module swap** – only three Wine modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) are replaced in a copy of CrossOver; all other libraries (graphics, audio, fonts) remain stock.  
- **Graphics translation** – the game runs in **DirectX 11** (`-force-d3d11`), which is translated to **Metal** via **DXMT** (or D3DMetal). GPTK4 (Game Porting Toolkit 4) is optional but highly recommended for 120 FPS and ~50 % RAM reduction.

For a deeper dive, see **[docs/12-stage1-protector-fault.md](12-stage1-protector-fault.md)**, **[docs/02-dwproton-ace-patches.md](02-dwproton-ace-patches.md)**, and **[docs/06-graphics-and-gptk.md](06-graphics-and-gptk.md)**.

---

## Performance & Settings

| Mac Tier | Configuration | Expected FPS |
|----------|---------------|--------------|
| **M4 Pro / M3 Pro / M4 Max (24 GB+)** | Max settings, DXMT + `-force-d3d11` + **GPTK4** (highly recommended) | **~120 FPS** (occasional minor stutters) |
| **M4 Pro / M3 Pro (D3DMetal fallback)** | Medium, 100 % render scale, D3DMetal | ~60 FPS |
| **Base M1 / M2 / M3 / M4 (16 GB)** | Medium / Low, DXMT + `-force-d3d11` + GPTK4 | 45–60 FPS |
| **MacBook Air (any chip)** | ❌ **Not recommended** – no active cooling, ~90 °C under load | — |

### Recommended Settings (120 FPS target)

| Setting | Value |
|---------|-------|
| **Backend** | `DXMT` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch flag** | `-force-d3d11` |
| **GPTK4** | **Highly recommended** – installs D3DMetal 4 and reduces RAM usage. |
| **Upscaling** | **TAAU** or **AMD FSR3** (do **not** enable NVIDIA DLSS – it causes a black screen). |
| **Resolution** | 1080p or 70–80 % render scale to keep RAM pressure low. |
| **Texture Quality** | Medium (lower if you see memory‑pressure freezes). |
| **Shadow / Scene Details** | Very Low (they add draw‑calls to the already hot main thread). |
| **V‑Sync** | Off (or cap at 120 FPS). |
| **MSync** | Enabled (set via bottle settings). |

> **⚠️ Do NOT enable NVIDIA DLSS** – it breaks 3D rendering under DXMT. Use TAAU or FSR3 instead.

### Thermal & CPU Behaviour

- **CPU** – Rosetta 2 JIT translation + Unity IL2CPP main thread peg at ~100 % on a single core.  
- **Temperature** – Expect ~90 °C on actively cooled machines (M4 Pro).  
- **Swap pressure** – Performance is CPU‑ and RAM‑bound, not GPU‑bound. Close browsers, Discord, and other heavy apps before launching.

### Vulkan (experimental)

- Use `GFXARGS=-force-vulkan` to launch with MoltenVK.  
- Requires **MoltenVK 1.4.2+** (the patched version is installed by default).  
- The game may freeze after an FPS or V‑Sync change; force‑quit with:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
WINEPREFIX="$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield"
CX_ROOT="$CXR" "$CXR/bin/wineserver" -k
```bash

*If you experience a GPU hang in Snowy Forest, play that area in DirectX 11 instead.*

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| **“CrossOver.app is version X, expected 26.3”** | Wrong CrossOver version (modules must match Wine 11.0 ABI). | Install CrossOver 26.3. |
| **“CrossOver_Endfield_Patch is damaged and can’t be opened”** (repeated) | Bundle signature is broken or quarantine attribute remains. | Run `./scripts/swap-into-crossover.sh` again (re‑seals the bundle) or manually re‑sign: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`. |
| **ACE “driver error 13” returns** | Patched `ntdll.so`/`ntoskrnl.exe` not loading. | Verify you launched the **patched** CrossOver app, not the stock one. |
| **Start programs from the CrossOver window, not from per‑program stubs** | The stub executables have broken signatures (`codesign: “code has no resources but signature indicates they must be present”`). | Launch the game from the **CrossOver window** (the bottle’s “Arknights Endfield” entry). |
| **GRYPHLINK not listed in the bottle** | Launcher shortcuts weren’t registered with CrossOver’s menus. | Re‑register: `./scripts/create-bottle.sh` (re‑applies settings) or run `cxmenu --bottle "Arknights Endfield" --install`. |
| **White / blank screen after a game update** | Game reset renderer to Vulkan/DX12. | Use the launcher’s **“Launch with DirectX 11”** option or start `Endfield.exe` with `-force-d3d11`. |
| **Vulkan screen goes black after changing FPS or V‑Sync** | Swapchain recreation bug in bundled MoltenVK. | Upgrade to **MoltenVK 1.4.2** (installed automatically by `swap-into-crossover.sh`) or play in DirectX 11. |
| **Vulkan stutter / odd polygons after updating patched MoltenVK** | Stale pipeline cache (`vulkan_pso_cache.bin`). | Delete the cache file: `rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"` and relaunch. |
| **`unityplayer.dll` “missing or corrupt” (error 1114)** | Wrong graphics DLLs swapped in or launching `Endfield.exe` without proper working directory. | Restore default `d3d11/d3d12/dxgi.dll` files and always launch via the Gryphline launcher. |
| **High Resolution Mode (bottle Advanced Settings) → white screen** | Known issue – leave it **off**. |
| **Black screen on later launches** | Registry/data cache corruption. | Delete the game’s registry data (`HKCU\Software\Gryphline\Endfield` and related keys) via CrossOver → *Run Command* → `regedit`, then log in again. |
| **Freeze with sound still playing on a 16 GB Mac** | Memory‑pressure freeze (CPU maxed, swap climbing). | Force‑quit, free memory (close heavy apps), and relaunch. |
| **Two copies of the game running** | Competing for the same files (`Player.log` shows “The process cannot access the file…”). | Ensure only **one** instance runs at a time. |
| **Freeze with sound still playing on a 16 GB Mac** | Memory‑pressure freeze (see above). | Same as above – free memory and relaunch. |
| **Other** | Capture a failure log with `./scripts/01-capture-failure.sh` and open an issue. | See **[docs/10-milestone-1-results.md](10-milestone-1-results.md)** for details on how the capture loop was used. |

---

## See Also

- **[graphics-performance.md](graphics-performance.md)** – detailed FPS targets, thermal behaviour, and optimisation tips.  
- **[troubleshooting.md](troubleshooting.md)** – comprehensive guide to common failures and their remedies.  
- **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** – measured performance on 16 GB machines, memory‑pressure freeze, and settings that work.  
- **[09-implementation-roadmap.md](09-implementation-roadmap.md)** – the de‑risking milestone plan.  
- **[02-dwproton-ace-patches.md](02-dwproton-ace-patches.md)** – inventory of the anti‑cheat patches.  

---

## License

- **Scripts (`scripts/`) and documentation (`docs/`, README)**: MIT License.  
- **Patches (`patches/`)**: LGPL‑2.1‑or‑later (Wine’s license). The `stage2-dwproton/` patches retain the upstream dw‑proton authors’ rights.  
- **Patcher.app payload** bundles patched Wine modules (LGPL‑2.1) and MoltenVK (Apache‑2.0).  

> **You must provide your own licensed copies of CrossOver, Wine, Apple’s Game Porting Toolkit, and Arknights: Endfield.** The repository does **not** contain or redistribute any of these.

---

## Credits

- **dw‑proton / Dawn Winery** – the Linux ACE/Endfield patches that formed the basis of this work.  
- **CodeWeavers CrossOver** and the **Wine** project – the foundation this builds on.  
- **Apple Game Porting Toolkit** – D3DMetal.  
- **Khronos Group MoltenVK** – the Vulkan‑on‑Metal layer (Apache‑2.0).  
- **Bug 45083 reporters** – prior art that framed the Rosetta VMProtect problem.  

---

## Contributing / Upstreaming

- The two Rosetta 2 signal‑handling fixes are general CrossOver‑on‑Apple‑Silicon bugs and are worth reporting to **CodeWeavers** (reference Bug 45083).  
- Pull requests that improve the build/deploy scripts, package the app (e.g., a CXPatcher‑style overlay), or add testing on additional chips/macOS versions are welcome – see **[CONTRIBUTING.md](CONTRIBUTING.md)**.  

---

*Document generated 2026‑09‑23. For the latest updates, see the project’s GitHub repository.*
