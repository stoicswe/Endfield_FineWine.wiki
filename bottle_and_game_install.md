# FineWine Installation Guide

FineWine runs Windows games on Apple Silicon Macs. It consists of two projects:

- **FineWine (standalone)** — A menu bar app with its own Wine runtime. Runs many Windows games. No CrossOver or Rosetta 2 required. macOS 26 or newer.
- **FineWine Patcher** — Patches a licensed copy of CrossOver 26.3 to run Arknights: Endfield with its ACE anti-cheat. Endfield only. macOS 15 or newer.

> [!WARNING]
> FineWine is provided as-is. It does not bypass anti-cheat; it changes the Wine environment so the game's own anti-cheat services run uninterrupted. Using it is your choice and the risk is yours. Running a game in an unsupported configuration may violate its Terms of Service. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## Supported Platforms

FineWine is **macOS-only** and requires **Apple Silicon** (M-series Macs).

| Component | Platform | Architecture | macOS Version |
|-----------|----------|--------------|---------------|
| FineWine (standalone) | macOS | Apple Silicon (M1/M2/M3/M4) | 26 or newer |
| FineWine Patcher | macOS | Apple Silicon (M1/M2/M3/M4) | 15 or newer |

Windows and Linux are **not supported**. There is no pip, conda, or Docker installation method. FineWine is distributed as a macOS application bundle (`.app`) and source code.

---

## System Requirements

### FineWine (standalone)

| Requirement | Detail |
|-------------|--------|
| Mac | Apple Silicon (M-series). Intel Macs are not supported. |
| macOS | 26 or newer |
| Memory | 16 GB unified memory or more recommended |
| Disk | ~5 GB for the application and runtime |
| CrossOver | Not required |
| Rosetta 2 | Not required |

### FineWine Patcher

| Requirement | Detail |
|-------------|--------|
| Mac | Apple Silicon (M-series). Intel Macs are not supported. |
| macOS | 15 (Sequoia) or newer |
| Memory | 16 GB unified memory or more recommended |
| CrossOver | **26.3 specifically**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| Rosetta 2 | Required |
| Xcode Command Line Tools | Required for building from source |
| Homebrew | Required for building from source |

---

## Installation Methods

### Method 1: Pre-built Releases (Recommended)

Download the latest release from the [FineWine releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

#### FineWine (standalone)

1. Download the newest **FineWine** zip from the releases page.
2. Unzip the archive.
3. Move `FineWine.app` to `/Applications`.
4. Open FineWine. It lives in the menu bar; its main window opens from there.
5. Click **Add New** (**+**) in the toolbar and choose **New Prefix**.
6. Give the prefix a name and keep **FineWine Defaults** or select a profile.
7. Right-click the prefix, choose **Run Installer…**, and select the game's Windows installer.
8. Start a program from the list or from the menu bar. Use **Make Shortcut App** to put it in `~/Applications/FineWine` for Finder, Launchpad, and the Dock.

#### FineWine Patcher

1. Install [CrossOver 26.3](https://www.codeweavers.com/crossover) (licensed).
2. Install Rosetta 2:
   ```bash
   softwareupdate --install-rosetta --agree-to-license
```python
3. Download the newest **FineWine Patcher** from the releases page and open it.
4. Choose **Automated Setup…**. It:
  - Creates the patched copy at `/Applications/CrossOver_Endfield_Patch.app`;
  - Optionally installs Apple's GPTK4 / D3DMetal 4 (you must download the GPTK DMG yourself from Apple);
  - Asks for the Gryphline installer, creates the bottle, and starts the installer.
5. Start the game from the Gryphline launcher in the **patched** app with **Launch with DirectX 11**.

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher from the patched app. CrossOver stamps every program launcher with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the stock CrossOver. Delete launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

---

### Method 2: Building from Source

Use this method if you want to build FineWine or the Patcher from source, or if you need a custom build.

#### Prerequisites

Install the required developer tools:

```bash

# Xcode Command Line Tools

xcode-select --install

# Homebrew (if not already installed)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

For the Patcher, you also need a licensed installation of CrossOver 26.3 at `/Applications/CrossOver.app`.

#### Build FineWine Patcher (patched CrossOver modules)

```bash

# Clone the repository

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# One-shot build: dependencies, fetch, apply patches, configure, build

./scripts/build-wine.sh all

# Or step by step:

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, pkgconf, ccache
./scripts/build-wine.sh fetch      # Download CrossOver 26.3.0 source (~150 MB)
./scripts/build-wine.sh apply      # Apply patches under patches/x64/
./scripts/build-wine.sh configure  # 64-bit-only x86_64 configure
./scripts/build-wine.sh build      # Build only the modules that get swapped
```bash

#### Deploy into CrossOver

```bash

# Scripted deployment (recommended)

./scripts/swap-into-crossover.sh
```bash

This script:
1. Copies `/Applications/CrossOver.app` into a staging folder (the original is never touched).
2. Swaps in the patched Wine modules, keeping originals as `.cxorig`.
3. Adds the `lib64` rpath to `ntdll.so` (needed for D3DMetal).
4. Installs GPTK4's D3DMetal if `GPTK_DIR` points at it.
5. Installs MoltenVK 1.4.2 from KhronosGroup's release.
6. Changes the bundle identifier to `com.codeweavers.CrossOvEF`.
7. Re-seals the bundle with an ad-hoc signature, verifies it, and moves it to `/Applications/CrossOver_Endfield_Patch.app`.

Run `./scripts/swap-into-crossover.sh --help` for all options.

#### Build FineWine (standalone app)

```bash

# Build the FineWine app bundle

scripts/build-finewine.sh app
```python

The resulting `FineWine.app` can be moved to `/Applications`.

---

## Dependency Installation

FineWine has no Python, Node.js, or language-specific package dependencies. The table below lists system dependencies for building from source.

| Dependency | Purpose | Installation |
|------------|---------|--------------|
| Xcode Command Line Tools | Compiler, headers, build tools | `xcode-select --install` |
| Homebrew | Package manager for build dependencies | [brew.sh](https://brew.sh) |
| bison | Parser generator | `brew install bison` |
| mingw-w64 | Windows cross-compiler | `brew install mingw-w64` |
| pkgconf | Library configuration tool | `brew install pkgconf` |
| ccache | Compiler cache | `brew install ccache` |
| CrossOver 26.3 | Required for the Patcher path | [codeweavers.com](https://www.codeweavers.com/crossover) |
| Rosetta 2 | Required for the Patcher path (x86_64 Wine) | `softwareupdate --install-rosetta --agree-to-license` |
| GPTK4 | Optional graphics upgrade for the Patcher | Download from Apple Developer |

---

## Verification

After installation, verify that FineWine is working correctly.

### FineWine (standalone)

1. Open FineWine from `/Applications`.
2. Confirm the FineWine icon appears in the menu bar.
3. Click the menu bar icon to open the main window.
4. Click **Add New** (**+**) → **New Prefix** and create a test prefix.
5. Right-click the prefix → **Run Installer…** and select a Windows installer.
6. Confirm the installed program appears in the prefix's list.
7. Start the program from the list or menu bar.
8. (Optional) Right-click a program → **Make Shortcut App** and confirm it appears in `~/Applications/FineWine`.

### FineWine Patcher

1. Open `/Applications/CrossOver_Endfield_Patch.app`.
2. Confirm the app launches without a "damaged" or "unidentified developer" error.
3. Open the **Arknights Endfield** bottle.
4. Start the Gryphline launcher from the bottle page.
5. Choose **Launch with DirectX 11** and confirm the game starts.

If the patched app is reported as damaged, re-run `./scripts/swap-into-crossover.sh` to re-seal it, or use the Patcher's **Repair D3DMetal** button if applicable.

---

## Troubleshooting

### "CrossOver_Endfield_Patch is damaged and can't be opened"

The patched bundle's code signature seal is missing or broken.

1. Click **Cancel** (not *Move to Trash*).
2. Re-run `./scripts/swap-into-crossover.sh`, which re-seals the bundle.
3. If you edited files inside the patched app by hand, re-seal it yourself:
   ```bash
   codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
```bash

### "CrossOver.app is version X, expected 26.3"

The swap requires a matching Wine ABI. Install CrossOver 26.3 specifically.

### ACE "driver error 13" comes back

The patched `ntdll.so` / `ntoskrnl.exe` are not loading. Verify you launched the patched app (`CrossOver_Endfield_Patch.app`), not the stock CrossOver.

### Clicking a bottle program opens the stock CrossOver

CrossOver bakes the creating app's bundle identifier into every program stub. Anything created before patching stays bound to the stock app.

1. Quit both apps.
2. Delete stubs under `~/Applications/CrossOver/…`.
3. Create the bottle and install the launcher from `CrossOver_Endfield_Patch.app`.

### Program stubs reported as damaged

Start programs from the CrossOver window, not from per-program app stubs in `~/Applications/CrossOver/`. Those stubs' signatures may not verify.

### The Gryphline launcher opens and immediately closes

The launcher's Chromium/QtWebEngine renderer crashes on CrossOver's GUI path. Start it through `wine --cx-app` instead:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### White or blank screen after a game update

The update likely reset the renderer to DirectX 12, which does not work under CrossOver 26.3. Start the game with the launcher's **Launch with DirectX 11** (passes `-force-d3d11`).

### Capture logs for a bug report

```bash
./scripts/01-capture-failure.sh
```bash

For hang diagnosis:

```bash
./scripts/capture-hang.sh
```bash

---

## Related Documentation

| Document | Description |
|----------|-------------|
| [Main README](../README.md) | Project overview and quick starts |
| [Installation & setup](installation.md) | Detailed patched-CrossOver setup |
| [Graphics & performance](graphics-performance.md) | Renderers, backends, and GPTK4 |
| [Performance](performance.md) | Expected FPS by Mac tier |
| [Troubleshooting](troubleshooting.md) | Common failures and fixes |
| [Technical architecture](technical.md) | How the patched CrossOver works |
| [FineWine runtime format](finewine-runtime-format.md) | Describing other Wine builds in `runtime.json` |
| [NotProton integration](notproton.md) | Running Endfield through Steam with NotProton |
| [Documentation index](docs/README.md) | Full documentation index |
| [Project website](https://endfield-finewine.web.app) | Official FineWine website |

---

## Contributing

PRs that improve the build and deploy scripts, the apps, and testing on more chips and macOS versions are welcome. See [CONTRIBUTING.md](../CONTRIBUTING.md).

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs and are worth reporting to CodeWeavers (WineHQ bug 45083 is the reference).
