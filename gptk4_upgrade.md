# GPTK4 Upgrade Guide

> **User Guide** → **Graphics & Performance** → **GPTK4 Upgrade**

---

## Overview

**Game Porting Toolkit 4 (GPTK4)** is Apple's latest graphics translation layer that upgrades CrossOver's bundled **D3DMetal 3.0 → D3DMetal 4.0**, bringing:

- **DirectX 12 → Metal 4** translation (vs. Metal 3 in D3DMetal 3.0)
- **MetalFX frame generation** support
- **HDR** rendering pipeline
- Improved shader compilation and resource management

> [!IMPORTANT]
> **GPTK4 is optional for the recommended DXMT path.** DXMT (`CX_GRAPHICS_BACKEND=dxmt`) has its own D3D11→Metal implementation and does **not** load D3DMetal. GPTK4 only affects the separate D3DMetal backend. Install GPTK4 if you want to use the D3DMetal backend with the latest Metal 4 features, or if you're testing backend comparisons.

> [!NOTE]
> GPTK4 requires **macOS 27 (beta)** or newer. On macOS 26 (Sequoia), CrossOver's bundled **D3DMetal 3.0** is the matched version — no action needed.

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| **macOS** | 27.0 (beta) or newer |
| **CrossOver** | 26.3 (patched copy: `CrossOver_Endfield_Patch.app`) |
| **Apple Developer Account** | Free tier sufficient for download access |
| **Disk Space** | ~2 GB for the DMG + extracted payload |

---

## Method 1: FineWine Patcher.app (Recommended)

The **FineWine Patcher.app** (available from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)) can install GPTK4 automatically during the **Automated Setup…** workflow.

### Steps

1. **Download the GPTK4 DMG from Apple:**
  - Visit [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)
  - Sign in with your Apple ID
  - Search for **"Game Porting Toolkit"** in Downloads
  - Download **"Evaluation environment for Windows games 4.x"** (the DMG listed next to "Game Porting Toolkit 4.x")

2. **Mount the DMG:**
   ```bash

# Double-click the DMG, or:

   hdiutil attach ~/Downloads/Evaluation_environment_for_Windows_games_4.x.dmg

# Note the mount path (e.g., /Volumes/Evaluation environment for Windows games 4.0 beta 2)

```sql

3. **Run FineWine Patcher.app:**
  - Open the patcher
  - Select your CrossOver 26.3 install on the main page
  - Click **Automated Setup…**
  - When prompted for **GPTK4 / D3DMetal**, the patcher will detect the mounted DMG automatically
  - Review and confirm the bottle settings (Windows 11 64-bit, D3DMetal, DLSS/MetalFX, MSync)
  - Complete the setup

The patcher reads `redist/lib/external/` from your mounted DMG and installs it into the patched CrossOver copy. **The DMG is never bundled or redistributed** — only read from your local copy.

---

## Method 2: Manual Installation via `swap-into-crossover.sh`

If you prefer the command line or already have a patched CrossOver copy:

### 1. Mount the GPTK4 DMG

```bash
hdiutil attach ~/Downloads/Evaluation_environment_for_Windows_games_4.x.dmg
ls /Volumes/  # Note the exact volume name
```bash

### 2. Run the Swap Script with GPTK_DIR

```bash
GPTK_DIR="/Volumes/<exact-volume-name>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

The script will:
- Copy your CrossOver 26.3 to a staging area
- Swap in the patched Wine modules (ntdll.so, kernel32.dll, ntoskrnl.exe)
- Replace `lib64/apple_gptk/external/` with the GPTK4 payload from the DMG
- Re-seal the bundle with an ad-hoc signature
- Install as `/Applications/CrossOver_Endfield_Patch.app`

### 3. Persistent GPTK4 Cache (Optional)

To avoid re-mounting the DMG for future rebuilds:

```bash
mkdir -p ~/Downloads/GPTK_4/redist/lib
cp -R "/Volumes/<volume>/redist/lib/external" ~/Downloads/GPTK_4/redist/lib/external
```bash

The script defaults to `~/Downloads/GPTK_4/redist/lib/external` if `GPTK_DIR` isn't set.

---

## Method 3: Fully Manual Installation

For complete control or auditing:

```bash

# 1. Define paths

GPTK_VOL="/Volumes/<mounted GPTK volume — check with: ls /Volumes/>"
APP="/Applications/CrossOver_Endfield_Patch.app"

# 2. Backup original D3DMetal payload

cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"
mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old

# 3. Copy GPTK4 payload (preserves Apple signatures)

ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .

# 4. Re-seal the bundle (editing breaks the signature)

cd - >/dev/null
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> [!WARNING]
> If macOS refuses to modify the app ("Operation not permitted" — App Management protects launched apps), use **Method 2** which builds a fresh copy instead of editing in place.

---

## Verifying the Installation

### 1. Check D3DMetal Version

Launch the patched CrossOver, open the **Arknights Endfield** bottle → **Advanced Settings → Graphics**, and verify the backend shows **D3DMetal 4.0** (or similar).

### 2. Runtime Log Confirmation

Run the game with debug logging:

```bash
DEBUG=light ./scripts/launch-endfield.sh
```bash

Look for this line in the log:
```bash
set_graphics_backend using d3dmetal as the graphics backend
```html

And in the CrossOver log (`~/endfield-debug/<timestamp>/cxlog.txt`):
```sql
D3DMetal 4.0.x initialized
```sql

### 3. In-Game Graphics Settings

With GPTK4 + D3DMetal backend:
- **DLSS (MetalFX)** toggle should be available in the bottle's Advanced Settings
- In-game, you can select **NVIDIA DLSS → Quality/Balanced/Performance** or **DLAA**
- **MetalFX Frame Generation** may appear if supported by the game build

---

## Backend Comparison with GPTK4

| Backend | GPTK4 Effect | Recommended For |
|---------|--------------|-----------------|
| **DXMT** (`dxmt`) | **None** — DXMT has its own D3D11→Metal path | **Best performance** (120 FPS on M4 Pro), lowest RAM (~8–12 GB) |
| **D3DMetal** (`d3dmetal`) | **Upgraded to Metal 4** — DX12→Metal 4, MetalFX FG, HDR | Testing Metal 4 features, DX12 path |
| **DXVK** (`dxvk`) | None — uses MoltenVK | Fallback only; no DLSS, extra Vulkan hop |

> [!TIP]
> For Endfield specifically, **DXMT + `-force-d3d11` remains the recommended configuration** even with GPTK4 installed. GPTK4's improvements apply to the D3DMetal backend, which is slower than DXMT for this game.

---

## Known Issues & Caveats

### 1. macOS 27 Required

GPTK4/D3DMetal 4 requires Metal 4 features only present in macOS 27+. On macOS 26, the bundled D3DMetal 3.0 is correct and stable.

### 2. CrossOver 26.3 + GPTK4 4.0b2 Verified

Tested combination: **CrossOver 26.3 + GPTK 4.0b2** ("Evaluation environment for Windows games 4.0 beta 2") on M4 / macOS 27.0. Earlier betas (4.0b1) also worked.

### 3. Keep Backups

Always keep the `-old` / `.cxorig` backups. To revert to stock D3DMetal 3.0:
```bash
SKIP_GPTK=1 ./scripts/swap-into-crossover.sh
```bash

### 4. CrossOver 27 / Procyon May Be Smoother

CrossOver 27 (when released) and the **Procyon** tool (successor to CXPatcher) will have native GPTK4 integration. This manual process is a stopgap for CrossOver 26.3.

### 5. DLSS on DXMT Still Needs NGX Fix

GPTK4 does **not** fix the DXMT DLSS black-screen bug (CrossOver 26.3's DXMT 0.80 has an NGX resource-parameter bug). For DLSS upscaling on DXMT, you need a DXMT build with the fix from [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235). See [Technical Architecture → DLSS under DXMT](technical.md#dlss-under-dxmt-stock-and-patched-builds).

---

## Troubleshooting

| Issue | Cause | Fix |
|-------|-------|-----|
| `"CrossOver_Endfield_Patch is damaged"` after GPTK install | Bundle seal broken | Re-run `swap-into-crossover.sh` (builds fresh copy) or re-seal manually (Method 3 step 4) |
| GPTK4 not detected in bottle settings | DMG not mounted / wrong path | Verify `GPTK_DIR` points to `redist/lib/external/` inside the mounted DMG |
| Game crashes on launch with GPTK4 | Incompatible D3DMetal version | Revert with `SKIP_GPTK=1 ./scripts/swap-into-crossover.sh` |
| DLSS still black on D3DMetal | MetalFX not engaged | Ensure `D3DM_ENABLE_METALFX=1` in bottle (`cxbottle.conf`) and select DLSS in-game |
| "Operation not permitted" editing app | App Management protection | Use scripted Method 2 (builds fresh copy) |

---

## Related Documentation

| Document | Description |
|----------|-------------|
| [Graphics & Performance](graphics-performance.md) | Backend selection, DXMT vs D3DMetal, Vulkan, performance tuning |
| [Technical Architecture](technical.md) | Deep dive: Rosetta fixes, ACE patches, graphics pipeline, DLSS details |
| [Installation Guide](installation.md) | Full setup: build, deploy, bottle creation, game install, launch |
| [Troubleshooting](troubleshooting.md) | Common failures: damaged bundle, white screen, error 1114, launcher crashes |
| [Performance on 16 GB Macs](14-performance-on-16gb-macs.md) | Memory-constrained Mac settings, freeze diagnosis, swap monitoring |

---

## Quick Reference: Commands

```bash

# Mount GPTK4 DMG

hdiutil attach ~/Downloads/Evaluation_environment_for_Windows_games_4.x.dmg

# Install via script (recommended manual method)

GPTK_DIR="/Volumes/<volume>/redist/lib/external" ./scripts/swap-into-crossover.sh

# Cache for future rebuilds

mkdir -p ~/Downloads/GPTK_4/redist/lib
cp -R "/Volumes/<volume>/redist/lib/external" ~/Downloads/GPTK_4/redist/lib/external

# Revert to stock D3DMetal 3.0

SKIP_GPTK=1 ./scripts/swap-into-crossover.sh

# Verify installation

DEBUG=light ./scripts/launch-endfield.sh
grep "d3dmetal" ~/endfield-debug/latest/cxlog.txt
```html

---

## License & Ethics Reminder

> **Apple's GPTK is evaluation-only software — download it yourself; you may not redistribute it.** This repository cannot and does not bundle it. The patcher and scripts only **read** the DMG you supply.

- **GPTK4/D3DMetal**: Apple's evaluation license — for development/testing only
- **CrossOver**: Commercial license required from CodeWeavers
- **Arknights: Endfield**: Licensed game — own your copy
- **This project's patches**: LGPL-2.1-or-later (Wine modifications)

Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours. See [LICENSE](../LICENSE) and the [README](../README.md#scope--ethics) for the full ethics statement.

---

*Last updated: 2026-09-23 | Tested on M4 Pro / macOS 27.0 / CrossOver 26.3.0*
