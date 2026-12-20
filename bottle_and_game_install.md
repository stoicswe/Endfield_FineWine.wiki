# Installing FineWine

FineWine lets you run Windows games on Apple Silicon Macs. It is distributed as **macOS applications and source code** — not as a pip, conda, or Docker package. There are two installation paths depending on what you want to run:

| Path | What it is | Best for | macOS | Needs CrossOver? | Needs Rosetta 2? |
|------|-----------|----------|-------|------------------|------------------|
| **FineWine (standalone)** | Menu bar app with its own Wine runtime | Many Windows games (Endfield, ZZZ, Genshin, Control, etc.) | 26 or newer | No | No |
| **FineWine Patcher** | Patches a licensed CrossOver 26.3 copy | Arknights: Endfield only | 15 or newer | Yes (26.3, licensed) | Yes |

> [!WARNING]
> FineWine is **Apple Silicon only**. Intel Macs are not supported. Both projects are provided as-is; using them to run games is your choice and the risk is yours. See the [project scope and ethics](../README.md#scope--ethics) for details.

---

## System Requirements

### Hardware

- **Apple Silicon Mac** (M1, M2, M3, M4, or later). Intel Macs are not supported.
- **16 GB unified memory or more recommended** (MacBook Air is supported but has no fan and may throttle under sustained load).

### Operating System

| Component | Minimum | Tested |
|-----------|---------|--------|
| FineWine standalone | macOS 26 | macOS 26, 27 |
| FineWine Patcher | macOS 15 (Sequoia) | macOS 26.5, 27.0 |

### Prerequisites

**For FineWine standalone (pre-built release):**
- Nothing beyond a compatible Mac and macOS.

**For FineWine Patcher:**
- [CrossOver 26.3](https://www.codeweavers.com/crossover) — licensed installation
- **Rosetta 2**
- Xcode Command Line Tools (if building from source)
- [Homebrew](https://brew.sh) (if building from source)

Install Rosetta 2 once:

```bash
softwareupdate --install-rosetta --agree-to-license
```bash

Install Xcode Command Line Tools:

```bash
xcode-select --install
```bash

Install Homebrew (Apple Silicon, `/opt/homebrew`):

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```bash

---

## Installation Method 1 — Pre-built Releases (Recommended)

The easiest way to install FineWine is from the [GitHub releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

### FineWine (standalone)

1. Go to the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. Download the newest **FineWine** zip (look for `FineWine-*.zip`).
3. Unzip the archive.
4. Move `FineWine.app` to `/Applications`.
5. Open FineWine from `/Applications` or Launchpad.
6. FineWine lives in the menu bar; its main window opens from there.

### FineWine Patcher

1. Go to the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. Download the newest **FineWine Patcher** zip.
3. Unzip and move `FineWine Patcher.app` to `/Applications`.
4. Open it. The Patcher guides you through patching a copy of CrossOver 26.3.

> [!IMPORTANT]
> The Patcher does **not** include CrossOver. You must install CrossOver 26.3 yourself from CodeWeavers and have a valid license before using the Patcher.

---

## Installation Method 2 — Building from Source

Build FineWine yourself if you want the latest development code, need to customize the build, or are contributing to the project.

### 1. Clone the repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

### 2. Install build dependencies

```bash

# Xcode Command Line Tools

xcode-select --install

# Homebrew packages

brew install bison mingw-w64 pkgconf ccache meson
```bash

### 3. Build FineWine standalone

FineWine's runtime and app are built with `scripts/build-finewine-runtime.sh` and `scripts/build-finewine.sh`.

```bash

# Build the Wine runtime

./scripts/build-finewine-runtime.sh all

# Build the FineWine app

./scripts/build-finewine.sh app
```bash

The built app appears in `build/FineWine.app`. Move it to `/Applications`:

```bash
cp -a build/FineWine.app /Applications/
```bash

### 4. Build FineWine Patcher

The Patcher is built separately. See [`patcher-app/README.md`](../patcher-app/README.md) for build instructions.

### 5. Code signing (for locally built apps)

Locally built apps are ad-hoc signed by default. If you want a proper Developer ID signature:

```bash
CODESIGN_ID="Developer ID Application" NOTARIZE=1 \
  NOTARY_PROFILE=finewine-notary scripts/build-finewine.sh app
```bash

See [doc 59 — Signing and notarization](../project-information/59-signing-and-notarization.md) for full details.

---

## Installation Method 3 — FineWine Patcher (CrossOver Route)

Use this path if you own CrossOver 26.3 and want to play **Arknights: Endfield** specifically.

### Prerequisites

1. Install CrossOver 26.3 from [codeweavers.com](https://www.codeweavers.com/crossover).
2. Install Rosetta 2:

   ```bash
   softwareupdate --install-rosetta --agree-to-license
```bash

3. Download and open **FineWine Patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

### Quick start (Automated Setup)

1. In the Patcher, click **Automated Setup…**.
2. It will:
  - Create the patched copy at `/Applications/CrossOver_Endfield_Patch.app`.
  - Optionally install Apple's GPTK4 / D3DMetal 4 (you supply the DMG download).
  - Ask for the Gryphline installer, create the bottle, and start the installer.
3. Start the game from the Gryphline launcher in the **patched** app with **Launch with DirectX 11**.

### Manual build and deploy (shell)

Instead of the GUI app, you can build and deploy from the terminal:

```bash

# 1. Build the patched Wine modules

./scripts/build-wine.sh all

# 2. Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh

# 3. Create the bottle

./scripts/create-bottle.sh

# 4. Run the patched app

open /Applications/CrossOver_Endfield_Patch.app
```text

Full details are in [`docs/installation.md`](docs/installation.md).

---

## Post-Installation Setup

### FineWine standalone — first launch

1. Open FineWine. Its icon appears in the menu bar.
2. Click the menu bar icon to open the main window.
3. Click **Add New** (**+**) → **New Prefix**.
4. Give the prefix a name and choose **FineWine Defaults** (or your own profile).
5. Right-click the prefix → **Run Installer…** and select a Windows installer (`.exe` or `.msi`).
6. Installed programs appear in the prefix list. Start one from the list or the menu bar.
7. Use **Make Shortcut App** to add it to `~/Applications/FineWine` for Finder, Launchpad, and the Dock.

### Importing an existing CrossOver bottle

If you already have a game in CrossOver:

1. In FineWine, click **Add New** (**+**) → **Import CrossOver Bottle…**.
2. Select the CrossOver bottle. FineWine creates a prefix from a copy of it; the original bottle is not changed.

---

## Verification

After installation, verify that FineWine is working:

### 1. Check the app launches

```bash

# FineWine standalone

open -a FineWine

# FineWine Patcher

open -a "FineWine Patcher"
```text

### 2. Check the menu bar

FineWine standalone should show a menu bar icon. Click it to confirm the main window opens.

### 3. Test Wine in a prefix

Create a test prefix and run a simple program:

1. In FineWine, create a new prefix called `Test`.
2. Right-click → **Run Installer…** and choose a small Windows installer (or use **Run Command…** with `notepad`).
3. Confirm the program opens and runs.

### 4. Check logs if something fails

FineWine stores logs in:

```text
~/Library/Application Support/FineWine/Logs/<prefix>/
```bash

For the Patcher path, see [`docs/troubleshooting.md`](docs/troubleshooting.md) and use:

```bash
./scripts/01-capture-failure.sh
```bash

---

## Troubleshooting Common Installation Issues

| Issue | Likely cause | Fix |
|-------|-------------|-----|
| `"FineWine.app is damaged and can't be opened"` | Gatekeeper quarantine or broken ad-hoc signature | Right-click → Open, or re-download from releases. For self-built apps, re-seal with `codesign --force --sign - --preserve-metadata=entitlements FineWine.app`. |
| `"CrossOver_Endfield_Patch is damaged"` | The patched bundle's signature seal is broken | Re-run `./scripts/swap-into-crossover.sh`, which re-seals the bundle. Do not just delete the signature. |
| Patcher says CrossOver is the wrong version | Needs CrossOver 26.3 specifically | Install CrossOver 26.3 from CodeWeavers. Other versions have incompatible Wine ABIs. |
| Rosetta 2 not installed | Required for the Patcher path | Run `softwareupdate --install-rosetta --agree-to-license`. |
| `command not found: brew` | Homebrew not installed or not on PATH | Install Homebrew from https://brew.sh and add `/opt/homebrew/bin` to your PATH. |
| Build fails on `bison` | System bison is too old (2.3) | `brew install bison` and ensure Homebrew's bison is first on PATH (`which bison` must not be `/usr/bin/bison`). |
| Game launches to a white/blank screen | Renderer reset to DirectX 12 after an update | Use the launcher's **Launch with DirectX 11** (passes `-force-d3d11`). |

For issues not listed here, capture a failure log and open an issue:

```bash
./scripts/01-capture-failure.sh
```bash

See [`docs/troubleshooting.md`](docs/troubleshooting.md) for the full troubleshooting guide.

---

## Related Documentation

| Topic | Document |
|-------|----------|
| Project overview and quick starts | [README](../README.md) |
| FineWine standalone details | [finewine-app/README.md](../finewine-app/README.md) |
| FineWine Patcher details | [patcher-app/README.md](../patcher-app/README.md) |
| Patched CrossOver installation | [docs/installation.md](docs/installation.md) |
| Graphics backends and performance | [docs/graphics-performance.md](docs/graphics-performance.md) |
| Troubleshooting | [docs/troubleshooting.md](docs/troubleshooting.md) |
| Technical architecture | [docs/technical.md](docs/technical.md) |
| Runtime format (`runtime.json`) | [docs/finewine-runtime-format.md](docs/finewine-runtime-format.md) |
| Build and deploy scripts | [scripts/README.md](../scripts/README.md) |
| Patches reference | [patches/README.md](../patches/README.md) |
| Engineering notes | [docs/project-information/](docs/project-information/README.md) |
| Contributing | [CONTRIBUTING.md](../CONTRIBUTING.md) |

---

## What FineWine Is Not

- **Not a pip package** — FineWine is not distributed through Python's package index.
- **Not a conda package** — FineWine is not available through conda or conda-forge.
- **Not a Docker image** — FineWine runs macOS-native applications and does not support Docker installation.
- **Not for Intel Macs** — Apple Silicon (M-series) is required.

For questions about installation, open an issue on the [GitHub repository](https://github.com/stoicswe/Endfield_FineWine/issues).
