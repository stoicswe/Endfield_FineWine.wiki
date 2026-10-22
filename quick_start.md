# Endfield_FineWine Wiki — Quick Start

## Overview

This documentation provides a comprehensive guide to getting **Arknights: Endfield** running on Apple Silicon macOS using the Endfield_FineWine project. The project provides custom-patched CrossOver Wine that enables the game to bypass its anti-cheat system and render through Apple's graphics APIs.

> **⚠️ Important:** You must own a licensed copy of Arknights: Endfield, CrossOver, and macOS. This documentation describes compatibility work — no game files, CrossOver, or Wine are redistributed.

---

## 📋 Prerequisites

Before beginning, ensure you have:

| Requirement | Details |
|---|---|
| **Hardware** | Apple Silicon Mac (M-series). Intel Macs are not supported. |
| **macOS** | 15 (Sequoia) or newer recommended; tested on macOS 27.0 and 26.5. |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`). |
| **CrossOver** | **26.3** specifically, licensed from [codeweavers.com](https://www.codeweavers.com/crossover). |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`). |
| **The game** | A licensed Arknights: Endfield installation. |
| **Disk space** | ~5 GB for the build tree. |
| **Time** | Build ~20–60 minutes depending on hardware. |

---

## 🛠️ Using the Patcher.app (Recommended)

The FineWine Patcher provides a graphical interface that automates most of the setup process.

### Automated Setup

1. Open **FineWine Patcher.app**
2. Click **Automated Setup…**
3. The patcher will:
  - Create a patched CrossOver copy
  - Optionally install **Apple's GPTK4 / D3DMetal 4** (requires downloading from Apple)
  - Prompt you to download the Gryphline installer
  - Create the bottle with optimal settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync)
  - Start the Gryphline installer

### Create Patched Copy

- **Creates the patched CrossOver on its own** (with a progress window)
- Can also install GPTK4 if you mount the *"Evaluation environment for Windows games …"* DMG first

> **⚠️ Order matters:** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher. CrossOver stamps every program launcher with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver.

---

## 💻 Manual Build and Installation

For full control or auditability, follow these steps.

### 1. Clone and Build Patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# One-shot build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Or step by step:

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # git apply all 24 patches
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts-build-wine.sh build      # make -j
```yaml

> **Notes:**
> - No `cx-llvm` / `win32on64` needed — Endfield is 64-bit only
> - The build is intentionally minimal (no bundled fonts/TLS/graphics libs)
> - Only 3 core modules will be swapped into CrossOver later

### 2. Deploy into CrossOver

#### Scripted (Recommended)

```bash
./scripts/swap-into-crossover.sh
```bash

This copies `/Applications/CrossOver.app` into a staging folder, swaps in the patched modules, re-seals the bundle with an ad-hoc signature, and moves it to `/Applications/CrossOver_Endfield_Patch.app`.

#### Manual

```bash

# Copy CrossOver (must be 26.3) so the original stays intact

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules (move originals aside as backups)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# ntdll.so needs CrossOver's lib64 rpath (cxcompatdb → gnutls → D3DMetal)

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle and verify

xattr -drs com.apple.quarantine "$APP"; xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> **Why re-seal instead of stripping the seal:** A bundle with a broken seal gets flagged as "damaged" and every binary in it is killed by macOS.

### 3. Create the Bottle and Install the Game

> **Create the bottle with the patched app, after patching.** CrossOver writes the creating app's bundle identifier into the launchers it generates, so a bottle or program launcher created in the stock CrossOver keeps opening the stock app.

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64-bit, D3DMetal + DLSS + MSync
```javascript

Then install the Gryphline launcher:

1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. Use CrossOver → **Arknights Endfield** → *Install Application into Bottle* (or via CLI)
3. Keep the default install location, log in, and let the launcher download the game

> **Prefer the GUI?** The Patcher's **Automated Setup…** does the whole fresh install.

### 4. Run the Game

Once installed, start the game directly — the game has its own login screen:

```bash

# Easy launcher script (handles wineserver cleanup, graphics args, debug logging)

./scripts/launch-endfield.sh

# Or invoke wine directly

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

> **To install or update the game:** Open the Gryphline launcher from the patched CrossOver's bottle page (**Start**). If its window closes immediately, start it through the direct wine path instead (see Troubleshooting).

---

## 🚀 Running the Game

### Launch Options

| Method | Command |
|---|---|
| **Launch script** | `./scripts/launch-endfield.sh` |
| **Direct wine** | `CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"`<br>`"$CXR/bin/wine" --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11` |

### Graphics Backend Selection

In CrossOver's bottle advanced settings:

- **D3DMetal** — DirectX 11/12 → Metal (with GPTK4 upgrade)
- **DXMT** — DirectX 11 → Metal; supports DLSS through MetalFX when NGX fix is present
- **DXVK** — DirectX 10/11 → Vulkan → MoltenVK (fallback; no DLSS)

> **Recommended:** `DXMT` + `-force-d3d11` for best performance. GPTK4 is optional for D3DMetal path.

### Important Launch Flags

- `-force-d3d11` — Required. Endfield defaults to Vulkan/DX12; DX12 white-screens under CrossOver 26.3.
- `MSync` — Already configured by `create-bottle.sh`; keep enabled.
- GPTK4 — Optional upgrade for D3DMetal path (see Graphics Performance doc).

---

## 🛠️ Troubleshooting

### Common Issues

| Issue | Solution |
|---|---|
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** | Re-run `./scripts/swap-into-crossover.sh`, which re-seals the bundle. If you edited files manually, re-seal: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |
| **ACE "driver error 13"** | Verify the swap paths and that you launched the *patched* app. |
| **Bottle/launcher opens stock CrossOver** | Delete stock app launchers from `~/Applications/CrossOver/…`, then create the bottle and install the launcher **from `CrossOver_Endfield_Patch.app`**. |
| **Game runs but log shows `KeBugCheckEx`** | Ensure you're using the patched app and bottle. See `14-ace-core-regression.md` for ACE-CORE details. |
| **Launcher crashes immediately (QtWebEngine)** | Use direct wine path: `"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"` |
| **White/blank screen after game update** | Game reset renderer to DX12 → **re-select DirectX 11** via launcher dropdown or `-force-d3d11` flag. |
| **DLSS turns scene black** | CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug → use **TAAU** or **AMD FSR3**. DLSS works with the fix in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235). |
| **Memory-pressure freeze on 16 GB Mac** | Quit other apps before playing. See `14-performance-on-16gb-macs.md` for details. |
| **MacBook Air — OFF LIMITS** | No active cooling; sustained Rosetta translation causes severe thermal throttling. Actively cooled Mac (Pro, Studio, mini) required. |

### Debug Logging

```bash

# Light log (Wine errors only — safe to leave on while playing)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Direct wine with debug channels

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --debugmsg err+all --wait-children --cx-app "Endfield.exe"
```bash

---

## 📚 Related Documentation

| Document | Topic |
|---|---|
| [installation.md](installation.md) | Full requirements, building, deploying, running, debug logging |
| [graphics-performance.md](graphics-performance.md) | Graphics backends, GPTK4 upgrade, backend selection |
| [troubleshooting.md](troubleshooting.md) | Common failures and fixes |
| [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) | Memory-constrained Macs, settings, thermal behavior |
| [13-working-solution.md](13-working-solution.md) | The complete engineering write-up (Rosetta fixes, patch set, deployment) |
| [06-graphics-and-gptk.md](06-graphics-and-gptk.md) | GPTK4 / D3DMetal / DXMT / DXVK, Endfield's renderers |
| [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md) | Rosetta 2 detection surface, OS spoofing levers |

---

## 💡 Tips & Best Practices

### Performance Optimization

1. **Close background apps** — browsers, Discord, Creative Cloud consume unified memory
2. **Use DXMT + `-force-d3d11`** — lower memory usage (~8–12 GB vs D3DMetal's ~16 GB)
3. **Set in-game resolution** to 1080p or use 70–80% render scale if experiencing stutters
4. **Enable MSync** — already configured by `create-bottle.sh`
5. **Lower Texture Quality** first if large areas hitch or freeze (main memory lever)

### Thermal & Hardware

- Expect chip temperatures up to **~90 °C** under sustained play (normal for this workload)
- **Rosetta 2** maxes out at least one CPU core (~100% sustained)
- **MacBook Air is NOT recommended** — no active cooling; thermal throttling occurs quickly
- **Quit unnecessary apps** before launching to reduce swap pressure

### Modding (Research Only)

Mod injection research is documented in the `mod-injection/` sub-package. Currently, XXMI Launcher / EFMI are **not installed** in the bottle. See the research docs for experiment plans if you wish to explore mod loading.

---

## 🆘 Need More Help?

- Capture a failure log with `scripts/01-capture-failure.sh` and open an issue
- Check the [project wiki](https://github.com/stoicswe/Endfield_FineWine/wiki) for generated documentation
- Review the [License](LICENSE) and [Credits](CREDITS) sections
- Ensure you're using CrossOver **26.3** — other versions may have incompatible Wine ABIs

---

*Documentation generated from the Endfield_FineWine project. Last updated: 2026-09-23.*
