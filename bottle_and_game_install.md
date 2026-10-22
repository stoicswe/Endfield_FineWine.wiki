# Endfield_FineWine Installation Documentation

## 📋 Overview

**Endfield_FineWine** provides a custom-patched CrossOver Wine build that enables **Arknights: Endfield** to run on Apple Silicon macOS. This documentation covers the complete installation pipeline, from building the patched Wine to deploying it into CrossOver, creating the game bottle, and launching the game.

> **Important:** You must own licensed copies of CrossOver, Apple's Game Porting Toolkit (optional), and Arknights: Endfield. This repository only patches Wine modules and provides scripts — it does not redistribute any proprietary software.

---

## 🖥️ System Requirements

| Requirement | Minimum | Recommended |
|------------|---------|-------------|
| **Hardware** | Apple Silicon (M-series) | Apple Silicon (M-series) |
| **macOS** | 15 (Sequoia) or newer | 27.0+ |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) | Required |
| **CrossOver** | Licensed v26.3 from CodeWeavers | v26.3 licensed |
| **Disk Space** | ~5 GB for build tree | ~5 GB |
| **Build Time** | — | ~20–60 min (10-core M4) |
| **Memory** | — | 16 GB+ recommended (24 GB tested) |

> ⚠️ **MacBook Air is OFF-LIMITS** — no active cooling; sustained Rosetta translation generates intense heat.

---

## 🛠️ Installation Methods

### Method 1: Full Source Build & Manual Deployment (Recommended)

This method gives you complete control and is the documented workflow.

#### Step 1: Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

#### Step 2: Install Dependencies (macOS)

```bash

# Rosetta 2 (if not already installed)

softwareupdate --install-rosetta --agree-to-license

# Homebrew (Apple Silicon)

brew install bison gnutls mingw-w64 pkg-config flex make

# Verify

which bison  # must not be /usr/bin/bison
```bash

#### Step 3: Build Patched Wine

```bash

# One-shot build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Or step-by-step:

./scripts/build-wine.sh deps       # install build dependencies
./scripts-build-wine.sh fetch      # download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # apply 24 patches
./scripts/build-wine.sh configure  # 64-bit-only configure (under arch -x86_64)
./scripts/build-wine.sh build      # make -j (build ~10 min on 10-core M4)
```bash

#### Step 4: Deploy Patched Wine into CrossOver

```bash

# Scripted (recommended) — creates patched app, swaps modules, re-signs

./scripts/swap-into-crossover.sh

# Or manual:

# 1. Copy CrossOver.app

ditto --noextattr --noqtn /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app

# 2. Swap 3 patched modules (move originals aside as backups)

APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"
for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# 3. Copy patched modules from build

cp "$PWD/build/wine-build64/dlls/ntdll/ntdll.so" "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$PWD/build/wine-build64/dlls/kernel32/x86_64-windows/kernel32.dll" "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$PWD/build/wine-build64/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# 4. Add rpath for D3DMetal initialization

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 5. Re-sign and verify

codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

#### Step 5: Create Bottle & Install Game

```bash

# Create the "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

./scripts/create-bottle.sh

# Install Gryphline launcher via CrossOver GUI:

# Arknights Endfield → Install Application into Bottle

# Download launcher from endfield.gryphline.com

# Log in, let launcher download the game

```javascript

#### Step 6: Launch the Game

```bash

# Easy script (handles wineserver cleanup, graphics args)

./scripts/launch-endfield.sh

# Or direct wine invocation

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---

### Method 2: FineWine Patcher (GUI)

The **FineWine Patcher.app** provides a graphical interface for the same workflow.

```bash

# Download from releases page

# Open Patcher.app and follow prompts:

# 1. Select CrossOver 26.3

# 2. Choose "Automated Setup" or manual steps

# 3. Optionally mount Apple GPTK DMG for D3DMetal 4

# 4. Download Gryphline installer

# 5. Review bottle settings (Win11 64-bit, D3DMetal, MSync)

# 6. Create bottle and start installer

```bash

> The patcher performs the same module swap + re-sign as the shell scripts, but without requiring developer tools.

---

### Method 3: Pre-built (If Available)

Check the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases) for pre-built patched CrossOver app bundles. If available, download and follow the included instructions — typically just launch from the patched app.

---

## 📦 Dependencies

### Build Dependencies (macOS)

| Dependency | Purpose | Install Command |
|------------|---------|-----------------|
| `bison` | Build tool (≥3.0) | `brew install bison` (ensure not `/usr/bin/bison`) |
| `flex` | Lexical analyzer | `brew install flex` |
| `mingw-w64` | Windows cross-compiler | `brew install mingw-w64` |
| `pkg-config` | Library detection | `brew install pkg-config` |
| `make` | Build automation | Included with Xcode CLT |
| `git` | Version control | `brew install git` |
| `xcode-select` | CLT | `xcode-select --install` |

### Runtime Dependencies

| Dependency | Purpose | Notes |
|------------|---------|-------|
| **CrossOver 26.3** | Commercial Wine distribution | Licensed from CodeWeavers |
| **Rosetta 2** | x86_64 → arm64 translation | Required for Apple Silicon |
| **Apple GPTK4 (optional)** | D3DMetal 4 upgrade | Download from developer.apple.com; never bundled |
| **The game** | Licensed Arknights: Endfield | Install via Gryphline launcher |

---

## 🐧 Platform-Specific Instructions

### macOS (Apple Silicon)

1. **Prerequisites**: Apple Silicon Mac, macOS 15+, Rosetta 2 installed
2. **Build**: Follow the source build steps above (tested on M3/M4 Pro/Max)
3. **Graphics Backend Selection**:
  - **DXMT** (`CX_GRAPHICS_BACKEND=dxmt` + `-force-d3d11`): Recommended for best performance + memory efficiency
  - **D3DMetal**: Works but slower; use GPTK4 for D3DMetal 4 upgrade
  - **Vulkan**: Through patched MoltenVK; see troubleshooting for swapchain issues
4. **Performance Tips** (from docs/performance.md):
  - Close background apps (browsers, Discord, Creative Cloud)
  - Use TAAU or AMD FSR3 on stock DXMT 0.80 (DLSS broken until NGX fix)
  - Cap FPS at 60 on base M3/M4 (16 GB) to reduce thermal throttling
  - Lower Texture Quality first if experiencing memory-pressure freezes

### Windows

> **Not supported** — Endfield_FineWine targets Apple Silicon macOS only. CrossOver on Windows uses native Wine without Rosetta translation.

### Linux

> **Not supported** — This project patches CrossOver's macOS-specific Wine. Linux users should use dw-proton/GE-Proton directly.

---

## 🔍 Verification Steps

After installation, verify the setup:

```bash

# 1. Confirm patched CrossOver launches

open /Applications/CrossOver_Endfield_Patch.app

# 2. Verify bottle exists and is configured

ls ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/

# 3. Check bottle configuration

cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf

# 4. Launch game and check for login screen

./scripts/launch-endfield.sh

# 5. Capture debug log if issues arise

DEBUG=1 ./scripts/launch-endfield.sh 2>&1 | tail -50
```html

> **Success criteria**: Game reaches login screen, ACE anti-cheat passes (no driver-error-13), graphics render through D3DMetal/DXMT.

---

## 🛠️ Troubleshooting

### Common Issues & Fixes

| Problem | Cause | Fix |
|---------|-------|-----|
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** | Broken code signature after module swap | Re-run `./scripts/swap-into-crossover.sh` which re-seals the bundle. If manually edited, run: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |
| **Game opens stock CrossOver instead of patched** | Bottle launchers baked with stock app's bundle ID | Delete old launchers: `rm -rf ~/Applications/CrossOver/...`. Re-create bottle from `CrossOver_Endfield_Patch.app`. |
| **White/blank screen after game update** | Game reset renderer to DX12 | Re-select **DirectX 11** via launcher dropdown or launch with `-force-d3d11`. Do NOT overwrite CrossOver DLLs with GPTK copies (breaks `unityplayer.dll` init — error 1114). |
| **DLSS turns scene black (DXMT 0.80)** | NGX resource-parameter bug | Use **TAAU** or **AMD FSR3** on stock DXMT 0.80. DLSS works only with DXMT build containing the [NGX fix](technical.md#dlss-under-dxmt-stock-and-patched-builds). |
| **Memory-pressure freeze on 16 GB Mac** | Unified memory competition | Quit background apps, lower Texture Quality to Medium/Low, cap FPS at 60, avoid large-area teleports when swap >6 GB |
| **Launcher crashes immediately (QtWebEngine)** | Chromium renderer incompatibility | **Workaround**: Launch game directly via `scripts/launch-endfield.sh` or `wine --bottle ... --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"`. Launcher only needed for install/update. |
| **ACE "driver error 13"** | Patched modules not loading | Verify you launched the **patched** `CrossOver_Endfield_Patch.app`, not stock. Check module swap paths. |
| **Game runs but ACE-CORE bugchecks** | New ACE-CORE driver (post-Oct 2026) | Apply `ace-core/` patches from `patches/stage2-dwproton/` (see `14-ace-core-regression.md`). Deploy via `scripts/package.sh` + `scripts/apply-modules.sh`. |

### Debug Logging

```bash

# Light log (Wine errors only, safe to leave on)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Direct wine with channels

"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg err+all --wait-children --cx-app "path/to/Endfield.exe"
```python

---

## 📚 Related Documentation

| Document | Contents |
|----------|----------|
| **[installation.md](installation.md)** | Full build, deploy, and launch pipeline |
| **[graphics-performance.md](graphics-performance.md)** | Backend selection, GPTK4, DXMT, DLSS/FSR3 tuning |
| **[troubleshooting.md](troubleshooting.md)** | Common failures and fixes |
| **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** | Memory-constrained Mac measurements and settings |
| **[13-working-solution.md](13-working-solution.md)** | The two Rosetta 2 fixes and complete patch set |
| **[06-graphics-and-gptk.md](06-graphics-and-gptk.md)** | Graphics pipeline architecture and backend comparison |
| **[02-dwproton-ace-patches.md](02-dwproton-ace-patches.md)** | ACE patch inventory and porting details |
| **[07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md)** | Rosetta 2 detection surface and spoofing levers |

---

## 📄 License

- **Scripts (`scripts
