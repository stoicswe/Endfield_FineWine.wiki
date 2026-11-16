# Endfield_FineWine Installation Guide

Complete installation documentation for running **Arknights: Endfield** on Apple Silicon Macs through a custom-patched CrossOver Wine.

---

## 📋 System Requirements

| Requirement | Specification |
|-------------|---------------|
| **Hardware** | Apple Silicon (M-series: M1/M2/M3/M4) — **Intel Macs not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on macOS 26.5 & 27.0 |
| **Memory** | 16 GB unified memory minimum; 24 GB+ recommended |
| **Cooling** | **Active cooling required** — MacBook Air not supported (thermal throttling) |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically (licensed from [codeweavers.com](https://www.codeweavers.com/crossover)) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk Space** | ~5 GB for build tree; ~20–60 min build time |
| **Game** | Licensed copy of Arknights: Endfield via Gryphline launcher |

> **⚠️ Important**: GPTK4 (Game Porting Toolkit 4) is **highly recommended** for best performance (120 FPS, ~50% less RAM). See [Graphics & Performance](#graphics--performance) section.

---

## 🚀 Installation Methods

### Method 1: FineWine Patcher.app (Recommended — GUI)

The easiest way — handles everything automatically.

#### Prerequisites

- CrossOver 26.3 installed in `/Applications/CrossOver.app`
- (Optional) GPTK4 DMG mounted for D3DMetal 4 upgrade

#### Steps

1. **Download** the latest `FineWine Patcher.app` from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)

2. **Open** `FineWine Patcher.app` — macOS may prompt "Open Anyway" for the first run

3. **Select CrossOver** — the app detects `/Applications/CrossOver.app` automatically

4. **Choose setup mode**:
  - **Create Patched Copy…** — builds only the patched CrossOver app
  - **Automated Setup…** — **recommended for fresh installs**: creates patched copy, optionally installs GPTK4, creates bottle, launches Gryphline installer

5. **If using Automated Setup**:
  - Mount the *"Evaluation environment for Windows games …"* DMG from [Apple Developer](https://developer.apple.com/games/game-porting-toolkit/) for GPTK4 (optional but recommended)
  - Download the Gryphline installer from [endfield.gryphline.com](https://endfield.gryphline.com)
  - Review bottle settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync enabled by default)
  - The patcher creates the bottle and starts the installer

6. **Launch the game** from the patched app:
  - Open `CrossOver_Endfield_Patch.app` (NOT the stock CrossOver)
  - Select the **Arknights Endfield** bottle → **Start**
  - In the Gryphline launcher, choose **Launch with DirectX 11** from the dropdown next to Start

---

### Method 2: Manual Build & Deployment (Command Line)

For users who want full control or need to audit the process.

#### 1. Clone Repository

```bash
git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
```bash

#### 2. Build Patched Wine

```bash

# One-shot build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Or step-by-step:

./scripts/build-wine.sh deps       # Install Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # Apply all 24 patches
./scripts/build-wine.sh configure  # Configure 64-bit-only build under Rosetta
./scripts/build-wine.sh build      # Compile (20–60 min depending on CPU)
```bash

#### 3. Deploy into CrossOver

```bash

# Scripted (recommended) — creates /Applications/CrossOver_Endfield_Patch.app

./scripts/swap-into-crossover.sh

# With GPTK4 (mount GPTK DMG first):

GPTK_DIR="/Volumes/<GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

**Manual deployment** (if you prefer to audit):
```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Fix rpath for D3DMetal loading

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the bundle

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

#### 4. Create Bottle & Install Game

```bash

# Creates "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

./scripts/create-bottle.sh
```javascript

Then install the Gryphline launcher:
1. Download Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com)
2. In `CrossOver_Endfield_Patch.app`: **Arknights Endfield** bottle → **Install Application into Bottle**
3. Select the downloaded `GRYPHLINK_<version>.exe`
4. Keep default install location, log in, let launcher download the game

#### 5. Run the Game

```bash

# Open patched CrossOver (NOT stock)

open /Applications/CrossOver_Endfield_Patch.app
```bash
- Select **Arknights Endfield** bottle → **Start**
- In Gryphline launcher: dropdown next to Start → **Launch with DirectX 11**

---

### Method 3: NotProton / Steam Integration

Run Endfield through Steam using NotProton with the FineWine-patched CrossOver.

#### Prerequisites

- Steam for macOS installed
- NotProton installed (`~/Library/Application Support/notproton`)
- FineWine-patched CrossOver already built (Method 1 or 2)

#### Register FineWine with NotProton

```bash

# Auto-detect patched CrossOver and register

./scripts/notproton-register.sh

# Custom options:

./scripts/notproton-register.sh --app /path/to/CrossOver_Endfield_Patch.app
./scripts/notproton-register.sh --display-name "Endfield FineWine (Custom)"
./scripts/notproton-register.sh --help  # All options
```yaml

#### Configure Steam

1. **Restart Steam** completely (`⌘Q` → relaunch)
2. In Steam Library: right-click **Arknights: Endfield** → **Properties** → **Compatibility**
3. Check **"Force the use of a specific Steam Play compatibility tool"**
4. Select **CrossOver 26.3 - Endfield FineWine - Rosetta**
5. **Launch Options** (General tab): add `-force-d3d11`
6. Click **Play**

#### Unregister

```bash
./scripts/notproton-register.sh --unregister
```bash

---

## 🎮 Graphics & Performance

### Recommended Configuration (2026)

| Setting | Value |
|---------|-------|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` (via Gryphline launcher's "Launch with DirectX 11") |
| **GPTK4** | Highly recommended (mount DMG, install via patcher or `swap-into-crossover.sh`) |
| **Upscaling** | **TAAU** or **AMD FSR3** on stock DXMT; **DLSS via MetalFX** with NGX fix |
| **MSync** | Enabled (default in `create-bottle.sh`) |

> **⚠️ CrossOver 26.3's bundled DXMT 0.80 has an NGX bug causing black screen with DLSS.** Use TAAU or FSR3 until the fix from [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) is included. FineWine 1.2.3 does not ship this fix.

### Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---------|------|-----------|-------------|-------------|-------|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended** — smooth, fast, low RAM |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but lower FPS |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Shader stutter, EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | White screen — `Cannot load DXIL conversion library` |

### Performance Targets (M4 Pro, 24 GB, macOS 27.0)

| Configuration | Expected FPS | RAM Usage |
|---------------|--------------|-----------|
| Max Settings, DXMT + `-force-d3d11` + TAAU | **~120 FPS** | 8–12 GB |
| Medium, D3DMetal | ~60 FPS | ~16 GB |
| Base M3 (8-core), 24 GB | 45–60 FPS | 11–12 GB |
| **16 GB Macs** | Playable at Low/Medium | **Memory limited** — see [16 GB Guide](docs/14-performance-on-16gb-macs.md) |

> **⚠️ MacBook Air: NOT SUPPORTED** — no active cooling causes severe thermal throttling.

---

## ✅ Verification Steps

### 1. Verify Patched CrossOver

```bash

# Check bundle identifier changed

defaults read /Applications/CrossOver_Endfield_Patch.app/Contents/Info.plist CFBundleIdentifier

# Should output: com.codeweavers.CrossOvEF

# Verify code signature

codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

### 2. Verify Bottle Configuration

```bash

# Check bottle settings

cat ~/Library/Application\ Support/CrossOver/Bottles/Arknights\ Endfield/cxbottle.conf

# Should contain:

# "CX_GRAPHICS_BACKEND" = "d3dmetal"  (or "dxmt")

# "WINEMSYNC" = "1"

# "DXMT_ENABLE_NVEXT" = "1"  (if using DXMT)

```bash

### 3. Verify Patched Modules Loaded

```bash

# Launch with debug logging

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children --debugmsg +loaddll,+module,+ntoskrnl --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe" 2>&1 | head -50

# Look for:

# - "set_graphics_backend using d3dmetal as the graphics backend"

# - No "unimplemented function ntoskrnl.exe" errors

# - ACE modules loading: ACE-Base64.dll, ACE-Service64.exe, ACE-BASE.sys

```javascript

### 4. Game Launch Test

1. Open `CrossOver_Endfield_Patch.app`
2. Select **Arknights Endfield** bottle → **Start**
3. In Gryphline launcher: **Launch with DirectX 11**
4. Game should reach login screen without crashes

---

## 🔧 Troubleshooting

### Common Issues

| Issue | Solution |
|-------|----------|
| **"CrossOver.app is version X, expected 26.3"** | Install CrossOver 26.3 exactly |
| **"CrossOver_Endfield_Patch is damaged"** | Re-run `./scripts/swap-into-crossover.sh` — it re-seals the bundle |
| **ACE "driver error 13" returns** | Patched modules not loading; verify swap paths and launch patched app |
| **Launcher opens stock CrossOver** | Delete `~/Applications/CrossOver/` stubs; recreate bottle from patched app |
| **White/blank screen after game update** | Game reset to DirectX 12; use **Launch with DirectX 11** in Gryphline launcher |
| **DXMT: DLSS causes black screen** | Use **TAAU** or **AMD FSR3**; stock DXMT 0.80 has NGX bug |
| **Launcher window closes immediately** | Chromium renderer crash; launch via CLI: `"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"` |
| **Game stops launching after late-2026 update** | New `ACE-CORE*.sys` driver; fixed in FineWine 1.2.3+ (ace-core patches) |
| **Black window on direct `Endfield.exe` launch** | Not supported; use Gryphline launcher instead |
| **Freeze with sound on 16 GB Mac** | Memory-pressure freeze; force-quit, close apps, relaunch |

### Debug Logging

```bash

# Light debug (errors only — safe for gameplay)

DEBUG=light ./scripts/launch-endfield.sh

# Full CrossOver log (heavy)

DEBUG=1 ./scripts/launch-endfield.sh

# Custom channels via wine command

"$CXR/bin/wine" --bottle "Arknights Endfield" --debugmsg "err+all,+seh,+loaddll" --wait-children --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### Capture Failure Logs

```bash

# For bug reports

./scripts/01-capture-failure.sh

# Output in ~/endfield-debug/<timestamp>/

```html

---

## 📚 Related Documentation

| Document | Description |
|----------|-------------|
| [Techn
