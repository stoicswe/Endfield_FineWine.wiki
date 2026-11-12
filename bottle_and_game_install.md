# Installing Endfield_FineWine

Endfield_FineWine runs **Arknights: Endfield** on an Apple Silicon Mac through a custom-patched CrossOver Wine. It is **not** a language package (there is no `pip`/`conda` install) and it does **not** ship a Docker image. It is a set of Wine patches, build/deploy scripts, and a GUI patcher that you apply to your own licensed copy of CrossOver.

> ⚠️ **Scope & risk:** These patches are provided as-is. They let Endfield's anti-cheat run on macOS the way it does on Windows; they do **not** bypass anti-cheat. Running the game in an unsupported configuration may violate its Terms of Service, and that risk is yours. You must own the game, CrossOver, and (optionally) Apple's GPTK — none are bundled. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

For the latest release patcher, see the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases). Project website: [endfield-finewine.web.app](https://endfield-finewine.web.app).

---

## Which installation method should I use?

| Method | Best for | Effort |
|---|---|---|
| **Patcher.app — Automated Setup** | Most users. GUI does the whole fresh install. | Lowest |
| **Patcher.app — Create Patched Copy** | You want to patch CrossOver, then set up the bottle yourself. | Low |
| **Manual build from source** | Auditing the patches, customizing, or contributing. | High (build ~10 min–2.5 h) |
| **NotProton (Steam)** | Running Endfield through Steam Play on macOS. | Medium |

> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every launcher it creates with the bundle identifier of the app that created it, so a bottle or launcher made in the stock app keeps reopening the **stock** CrossOver.

---

## System requirements and prerequisites

| Component | Requirement |
|---|---|
| **Mac** | Apple Silicon (M-series). **Intel is not supported.** |
| **macOS** | 15 (Sequoia) or newer — tested on macOS 27.0 and 26.5 |
| **Cooling** | An **actively cooled** Mac (MacBook Pro, Mac Studio, Mac mini). **MacBook Air is off-limits** (no fan → severe thermal throttling). |
| **Rosetta 2** | Required (the patched Wine is x86_64) |
| **CrossOver** | **26.3** specifically, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode Command Line Tools** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) — only needed for the manual build |
| **The game** | A licensed Arknights: Endfield, installed via the Gryphline launcher |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4 (1.5–2.5 h cold on 3 vCPU) |
| **GPTK4** *(optional)* | Apple's Game Porting Toolkit 4 for the D3DMetal backend. **Not** required for the recommended DXMT path. |

### Install the prerequisites

```bash

# 1. Rosetta 2 (required)

softwareupdate --install-rosetta --agree-to-license

# 2. Xcode Command Line Tools

xcode-select --install

# 3. Homebrew (Apple Silicon) — only needed for the manual build

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

Then install **CrossOver 26.3** from CodeWeavers (licensed). Confirm the version before patching:

```bash
defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion
```bash

---

## Method 1 — Patcher.app (recommended)

Download the latest `FineWine Patcher.app` from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases) and open it.

### 1a. Automated Setup (full fresh install)

**Automated Setup…** performs the entire install from the CrossOver you select on the main page:

1. Creates the patched CrossOver copy.
2. Optionally installs **Apple's GPTK4 / D3DMetal 4** (it links to Apple's download page and detects a mounted DMG — GPTK is never bundled).
3. Asks you to download the Gryphline installer.
4. Lets you review the bottle settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync by default).
5. Creates the bottle in the patched app and starts the installer.

### 1b. Create Patched Copy only

**Create Patched Copy…** produces the patched CrossOver on its own (with a progress window), leaving bottle creation and game install to you (see [Method 2, steps 3–4](#method-2--manual-build-and-installation) for the equivalent CLI).

### 1c. Optional: install GPTK4 via the patcher

Mount the *"Evaluation environment for Windows games …"* DMG first; the patcher's optional **GPTK4 / D3DMetal** step reads it from the copy you supply. It is never bundled or redistributed.

---

## Method 2 — Manual build and installation

Use this to audit the patches or build the modules yourself. You need the prerequisites above (including Homebrew and Xcode CLT).

### 1. Clone the repository

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
```bash

### 2. Build the patched Wine

One shot (deps → fetch → patch → configure → build):

```bash
./scripts/build-wine.sh all
```bash

Or step by step, useful if a stage needs attention:

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB), git-init it
./scripts/build-wine.sh apply      # git apply all patches (verified to apply cleanly)
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```python

> The build scripts render a live terminal dashboard (step checklist, progress bars, log tail). Full logs land in `build/<step>.log`. Set `NO_UI=1` to force plain output (used automatically in piped/CI contexts).

### 3. Deploy into CrossOver (scripted)

```bash
./scripts/swap-into-crossover.sh
```bash

This copies `/Applications/CrossOver.app` into a staging folder, swaps in the patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` points at it), re-seals the bundle with an ad-hoc signature, verifies it, and moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

Only three Wine modules are swapped:

| Patched module | Contains |
|---|---|
| `lib/wine/x86_64-unix/ntdll.so` | the two Rosetta signal fixes + `NtDelayExecution` QPC timing |
| `lib/wine/x86_64-windows/kernel32.dll` | the `KiUser*Dispatcher` int3 spoof |
| `lib/wine/x86_64-windows/ntoskrnl.exe` | the 17 `ntoskrnl.exe` em-backports |

### 4. Create the bottle and install the game

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```bash

Then install the Gryphline launcher into it:

1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com).
2. In CrossOver → **Arknights Endfield** → *Install Application into Bottle* (or run it directly):

   ```bash
   CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
   "$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```javascript

3. Keep the default install location, log in, and let the launcher download the game.

> **Create the bottle with the patched app, after patching.** If you created the bottle or launcher before patching, delete the stock app's launchers under `~/Applications/CrossOver/` and redo this step from `CrossOver_Endfield_Patch.app`.

---

## Method 3 — NotProton (Steam Play)

Run Endfield through Steam on macOS using [NotProton](https://github.com/NotProtonNot/NotProton) and the FineWine-patched CrossOver.

### 1. Register FineWine in NotProton

```bash
./scripts/notproton-register.sh
```bash

This locates your patched CrossOver, verifies the anti-cheat modules are present, stages the runner into NotProton, and creates the Steam compatibility tool entry. Common options:

```bash
./scripts/notproton-register.sh --app /path/to/CrossOver_Endfield_Patch.app
./scripts/notproton-register.sh --display-name "Endfield FineWine (Custom)"
./scripts/notproton-register.sh --help
```bash

### 2. Configure Steam

1. Quit Steam completely (`⌘Q`) and relaunch so it re-scans `compatibilitytools.d`.
2. Right-click **Arknights: Endfield** → **Properties…** → **Compatibility**.
3. Check **"Force the use of a specific Steam Play compatibility tool"** and select **CrossOver 26.3 - Endfield FineWine - Rosetta**.
4. In **Properties…** → **General** → **Launch Options**, enter:

```sql
   -force-d3d11
```sql

5. Click **Play**.

> The Steam in-game overlay may be unavailable: NotProton's `ntdll-patch` byte pattern can fail against FineWine's rebuilt `ntdll.so`. The game still launches and plays; only the overlay is affected.

---

## Running the game

Start the game from the Gryphline launcher (which also installs and updates it). Open the launcher from the patched CrossOver's bottle page (**Start**), then choose **Launch with DirectX 11** from the dropdown next to Start.

> **DirectX 11 is required.** The game defaults to Vulkan/DX12; DX12 fails under CrossOver 26.3 (white screen). DirectX 11 is the most-tested path. Vulkan also works through the bundled patched MoltenVK.

If the launcher window closes immediately, start it through `wine` directly (its Chromium/QtWebEngine renderer crashes on the GUI path):

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

> Starting `Endfield.exe` directly with `scripts/launch-endfield.sh` is **not supported** and can stop at a black window on recent game builds. It is kept for reference only.

---

## Verifying the installation

### 1. Verify the patched bundle's code signature

A broken seal makes macOS report the app as "damaged" and kill every binary in it. Verify **before** first launch:

```bash
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app \
  && echo "patched app verifies"
```bash

### 2. Confirm the patched modules are in place

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
ls -l "$CXR/lib/wine/x86_64-unix/ntdll.so" \
      "$CXR/lib/wine/x86_64-windows/kernel32.dll" \
      "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"
```bash

### 3. Confirm the graphics backend engaged

Launch once with process tracing and check the log for the backend line:

```bash
"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg +process --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" 2>&1 | grep set_graphics_backend

# expect: set_graphics_backend using <backend> as the graphics backend

```python

### 4. First-run smoke test

Launch through the launcher with **Launch with DirectX 11** and confirm you reach the login screen. The first launch may pause for several minutes while shaders/pipeline caches compile — this is expected.

---

## Troubleshooting

### Setup and deployment

- **"CrossOver.app is version X, expected 26.3"** — the swap needs a matching Wine ABI. Install CrossOver 26.3.
- **"CrossOver_Endfield_Patch is damaged and can't be opened" / binaries killed with exit 137** — the bundle's signature seal is missing or broken. Click **Cancel**
