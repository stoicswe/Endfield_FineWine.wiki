# Requirements (Getting Started)

> **This page describes the hardware, software, and procedural requirements needed to get **Arknights: Endfield** running on an Apple Silicon Mac using a custom‑patched CrossOver Wine build.**  
> It is part of the **Getting Started** section of the Endfield_FineWine wiki. For deeper technical details, see the linked documentation pages (e.g., [13‑working‑solution.md](13-working-solution.md), [14‑performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)).

---

## 📋 Project Information

| Item | Details |
|------|---------|
| **Project name** | Endfield_FineWine |
| **Description** | A set of patches to CrossOver (LGPL‑2.1) and scripts that enable **Arknights: Endfield** to run on Apple Silicon macOS under CrossOver Wine. |
| **Project website** | <https://endfield-finewine.web.app> |
| **README** | <https://github.com/stoicswe/Endfield_FineWine#readme> |
| **License** | GNU GPL‑3.0‑or‑later (project tooling, scripts, documentation) – see [LICENSE](LICENSE). |
| **Scope & ethics** | Compatibility work only; no DRM circumvention, no in‑game advantage, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; the risk is yours (see [LICENSE](LICENSE)). |
| **Not affiliated** | Gryphline/Hypergryph, Tencent, CodeWeavers, Apple. |

> **Note:** The project does **not** contain or redistribute CrossOver, Wine, Apple’s Game Porting Toolkit (GPTK), or the game itself. You must provide your own licensed copies of each.

---

## 🖥️ Hardware Specs & Real‑World Performance

> **Tested on:** Apple **M4 Pro** (12‑core CPU, 24 GB unified memory), macOS 27.0, CrossOver 26.2/26.3.  
> Also tested on M3 / macOS 26.5 and a base M4 with 16 GB.

### Frame Rate & Quality Settings

| Mac Tier | Configuration | Expected FPS |
|----------|---------------|--------------|
| **M4 Pro / M3 Pro / M4 Max (24 GB+)** | Max Settings, DXMT + `-force-d3d11` + TAAU | **~120 FPS** (occasional minor stutters) |
| **M4 Pro / M3 Pro (D3DMetal fallback)** | Medium, 100 % render scale, D3DMetal | ~60 FPS |
| **M3 (base, 8‑core)** | Custom; D3DMetal or DXMT – cap 60 FPS, 1080p‑class | ~45–60 FPS |
| **Base M1 / M2 / M3 / M4 (16 GB)** | Medium / Low, DXMT + `-force-d3d11` + TAAU | ~45–60 FPS |
| **MacBook Air (any chip)** | ❌ **Not recommended** – no active cooling | — |

> **⚠️ MacBook Air is OFF‑LIMITS** – no active cooling fans, sustained CPU translation under Rosetta 2 generates intense heat and severe throttling. An actively cooled machine (MacBook Pro, Mac Studio, Mac mini) is required.

### Performance Highlights

- **CPU bound:** Rosetta 2 JIT overhead and the Unity IL2CPP main thread peg at ~100 % of a single core.  
- **RAM bound:** 5–6 GB of GPU VRAM share the same unified memory pool as the OS and game, making memory pressure the primary bottleneck.  
- **Thermal:** Expect ~90 °C on actively cooled machines; Apple Silicon chips are designed to operate up to 100–105 °C before hard throttling.  
- **Swap pressure:** Sustained play often exceeds 6 GB of swap on 16 GB machines; free memory can drop to < 150 MB, causing a **memory‑pressure freeze** (game freezes while sound continues).  

### Recommended Settings for 16 GB Macs

| Lever | Recommended value |
|-------|-----------------|
| **Resolution / render scale** | 1080p or 70–80 % render scale |
| **Texture Quality** | Medium (lower if large areas hitch) |
| **Shadow / Volumetric Fog / Cloud** | Very Low / Off |
| **Resolution** | 1080p (or lower) |
| **MSync** | Enabled (default) |
| **Frame cap** | 60 FPS (or 120 FPS if stable) |
| **Background apps** | Quit browsers, Discord, Creative Cloud, AI assistants, etc. |

> **See** [14‑performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) for detailed measurements and a step‑by‑step guide to spotting the memory‑pressure freeze.

---

## ⚡ Quick Start

> **The easiest path** is to use the **Patcher.app** (the FineWine Patcher) or the **Automated Setup** script. Both handle the full workflow: building the patched Wine, deploying it into a copy of CrossOver, creating the bottle, installing the game, and launching it.

### Using the Patcher.app

1. **Download** the latest release from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).  
2. **Run** `Patcher.app`.  
3. Choose **Automated Setup…** (or **Create Patched Copy…** if you already have a patched CrossOver).  
4. The patcher will:  
  - Build the patched Wine (or use a pre‑built one).  
  - Optionally install **Apple’s Game Porting Toolkit 4 (GPTK 4)** if you have the evaluation DMG mounted.  
  - Create a **Windows 11 64‑bit** bottle named **Arknights Endfield** with **D3DMetal** (or DXMT) backend, **MSync** enabled, and **DLSS/TAAU** selected as the upscaler.  
  - Install the **Gryphline launcher** into the bottle.  
  - Launch the game from the launcher → **Launch with DirectX 11** (dropdown next to the Start button).  

> **Tip:** Enable **Metal HUD** (`METAL_HUD=1`) when creating the bottle for real‑time GPU statistics.

### Manual Build & Deployment (advanced)

If you prefer a manual approach, follow the steps in the **Manual Build and Installation** section below.

---

## 🛠️ Manual Build and Installation

### 1. Prerequisites

| Requirement | Details |
|------------|---------|
| **Mac** | Apple Silicon (M‑series). Intel Macs are **not supported**. |
| **macOS** | 15 (Sequoia) or newer (tested on 26.5, 27.0). |
| **Rosetta 2** | Required for the x86_64 Wine build. Install with: <br>`softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** (the exact Wine ABI used by the build scripts). |
| **Xcode Command Line Tools** | `xcode-select --install` |
| **Homebrew** | Apple Silicon Homebrew (`/opt/homebrew`). |
| **Git** | Any recent Git client. |
| **Disk space** | ~5 GB for the build tree; ~10 min to 1 h for the build (depends on core count). |
| **GPTK 4** (optional) | Apple’s Game Porting Toolkit 4 – download from Apple’s developer site; **not bundled**. |

### 2. Clone the repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### 3. Build the patched Wine

The build script handles dependencies, configuration, and compilation.

```bash

# One‑shot build (recommended)

./scripts/build-wine.sh all
```bash

Or step‑by‑step (useful for debugging):

```bash
./scripts/build-wine.sh deps       # install Homebrew deps (bison, mingw-w64, meson, etc.)
./scripts/build-wine.sh fetch      # download CrossOver 26.3 source
./scripts/build-wine.sh apply      # apply all 24 patches
./scripts/build-wine.sh configure  # 64‑bit only, under arch -x86_64
./scripts/build-wine.sh build      # make -j (use all cores)
```python

> **Important:** The build produces an **x86_64** Wine binary that runs under **Rosetta 2** on Apple Silicon. It does **not** produce a native arm64 Wine.

### 4. Deploy the patched Wine into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This script:

1. Copies your installed CrossOver.app to a staging folder.  
2. Replaces the three patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) in the CrossOver bundle.  
3. Re‑signs the bundle and removes the quarantine flag.  
4. Leaves the original CrossOver.app untouched.

> **Tip:** If you already have a patched CrossOver.app, you can skip the app copy and run the script directly on the existing bundle.

### 5. Create the bottle and install the game

```bash
./scripts/create-bottle.sh
```bash

The script creates a **Windows 11 64‑bit** bottle named **Arknights Endfield** with the following defaults (editable):

- **Graphics backend:** `d3dmetal` (or `dxmt` if you prefer DXMT)  
- **MSync:** enabled  
- **DLSS/TAAU:** enabled (or TAAU/FSR3 if using stock DXMT)  

You can edit the bottle settings later with:

```bash
UPDATE=1 ./scripts/create-bottle.sh   # re‑apply settings to an existing bottle
```javascript

#### Installing the game

1. Download the **Gryphline launcher** from <https://endfield.gryphline.com>.  
2. In CrossOver, open the **Arknights Endfield** bottle → **Start** → **Install Application into Bottle** → point to the downloaded launcher.  
3. Log in, let the launcher download the game, and let it install.

> **Tip:** If the launcher crashes on the GUI path, use the direct `wine` command (see [installation.md §5](installation.md#5-run-the-game)).

### 6. Run the game

- **From the launcher:** Click **Start** → choose **Launch with DirectX 11** from the dropdown next to the Start button.  
- **Direct launch (unsupported):**  

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

> **Note:** Direct launches are **not supported** and may stop at a black screen on recent game builds.

### 7. Debug logging (capture logs)

To capture a detailed log for troubleshooting:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
CXBIN="$CXR/bin"
CXBOTTLE="Arknights Endfield"

# Full log (includes CrossOver's default channels + your debug channels)

CX_LOG="$HOME/endfield-debug/$(date +%Y%m%d-%H%M%S)/cxlog.txt"
"$CXBIN/wine" --bottle "$CXBOTTLE" \
  --debugmsg "+process,+module,+ntoskrnl,+seh,+relay" \
  --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" \
  > "$CX_LOG" 2>&1
```bash

- **`+process`** – all Wine process messages.  
- **`+module`** – module load/unload events.  
- **`+ntoskrnl`** – ntoskrnl‑related messages (useful for ACE‑related issues).  
- **`+seh`** – structured exception handling (crash dumps).  
- **`+relay`** – Wine relay messages (useful for low‑level Wine debugging).

Logs are stored in `~/endfield-debug/<timestamp>/cxlog.txt`.

---

## 🛠️ Troubleshooting

### Common failures & fixes

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| **“CrossOver.app is damaged and can’t be opened”** | Bundle seal is broken (missing ad‑hoc signature). | Re‑sign the bundle: <br>`xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app` <br>`codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app` |
| **Black screen / white screen on launch** | Wrong graphics backend or missing `-force-d3d11`. | Ensure the game is launched with `-force-d3d11` (launcher dropdown or `GFXARGS`). |
| **Game crashes with “driver error 13”** | ACE anti‑cheat fails to load (missing ntoskrnl exports). | Verify the **dw‑proton** patches are applied (stage 6). |
| **Launcher window disappears instantly** | QtWebEngine renderer crash (known issue). | Launch via the direct `wine` command (see §5). |
| **Game freezes after teleporting** | Memory‑pressure freeze (swap > 6 GB, free RAM ≈ 0). | Quit background apps, lower texture quality, or cap FPS. |
| **`0x65636157` bugcheck** (new ACE‑CORE driver) | Missing `lsass.exe` stub or invalid driver init address. | Ensure `lsass.exe` is present (installed by `ace-core/0007`) and that the driver’s `DriverInit` receives a kernel‑address return address (patched in `0004`). |
| **`0x65636154` “Tace” bugcheck** | MDL/section‑view issue (NULL map pointer). | Apply the MDL/section‑view patches (`patches/x64/stage2-dwproton/ace-core/0010`). |
| **`0xe0000008` crash in the launcher** | Qt
