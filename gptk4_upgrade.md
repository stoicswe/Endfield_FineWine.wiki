# GPTK4 Upgrade — Apple's Game Porting Toolkit 4

> **Status:** Optional, advanced upgrade for macOS 27 (beta). On macOS 26, CrossOver's bundled D3DMetal 3.0 is the matched version — no action needed.
>
> **Goal:** Upgrade CrossOver's bundled D3DMetal from **3.0 → 4.0** (DirectX 12 → Metal 4, MetalFX frame generation, HDR), providing the newest/fastest graphics translation path for Arknights: Endfield on Apple Silicon.
>
> **Scope:** This page covers installation, configuration, and operational notes. The full technical architecture is in [technical.md](technical.md); graphics backends and tuning are in [graphics-performance.md](graphics-performance.md).

---

## Why GPTK4?

Apple's **Game Porting Toolkit 4** (GPTK4) ships as an evaluation environment (`Evaluation environment for Windows games 4.x`) and provides:

| Feature | D3DMetal 3.0 (bundled) | D3DMetal 4 (GPTK4) |
|---|---|---|
| API translation | DirectX 11 → Metal 3 | DirectX 12 → Metal 4 |
| Frame generation | MetalFX (limited) | MetalFX (full frame generation) |
| HDR support | Limited | Full HDR pipeline |
| Shader compilation | Standard | Optimized Metal shader compiler |
| macOS requirement | macOS 15+ | macOS 27 (beta) + Metal 4 |

> **Key insight:** GPTK4 only changes the **separate D3DMetal path**. It does **not** affect DXMT (`CX_GRAPHICS_BACKEND=dxmt`), which has its own D3D11→Metal implementation. If you use DXMT, GPTK4 provides no benefit — it only upgrades the D3DMetal backend.

### When you need GPTK4

- You want the **newest/fastest** graphics path (DX12 → Metal 4)
- Your macOS is **macOS 27 (beta)** or later
- You want **MetalFX frame generation** for smoother frame pacing
- You want **HDR** output

### When you don't need GPTK4

- Using **DXMT** (`CX_GRAPHICS_BACKEND=dxmt`) — GPTK4 doesn't load into DXMT
- On **macOS 26** — CrossOver's bundled D3DMetal 3.0 is already matched
- You're happy with D3DMetal 3.0 performance

---

## Prerequisites

Before installing GPTK4, ensure you have:

| Requirement | Details |
|---|---|
| **macOS** | 27 (beta) or later — GPTK4 requires macOS 27 + Metal 4 |
| **CrossOver** | 26.3 specifically (the swapped modules must match Wine 11.0 ABI) |
| **Patched CrossOver app** | `/Applications/CrossOver_Endfield_Patch.app` built from this repo |
| **GPTK DMG** | Downloaded from [developer.apple.com](https://developer.apple.com/games/game-porting-toolkit/) — "Evaluation environment for Windows games 4.x" |
| **Disk space** | ~134 MB for the D3DMetal framework |

> ⚠️ **GPTK4 is evaluation-only software.** Download it yourself; you may not redistribute it. This repo never bundles or redistributes it — the FineWine Patcher reads the DMG you supply.

---

## Installation Methods

### Method 1: Using the FineWine Patcher.app (Recommended)

The patcher automates the entire GPTK4 installation:

```bash

# Mount the GPTK DMG first, then run the patcher

GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

The patcher will:
1. Replace `lib64/apple_gptk/external/D3DMetal.framework` with Apple's version
2. Replace `lib64/apple_gptk/external/libd3dshared.dylib` with Apple's version
3. Preserve Apple's signatures
4. Re-seal the bundle

> **Note:** The patcher also installs the anti-cheat patches. If you already have them installed, this step adds GPTK4 on top. To revert to stock D3DMetal 3.0, set `SKIP_GPTK=1`:
> ```bash
> SKIP_GPTK=1 ./scripts/swap-into-crossover.sh
> ```

### Method 2: Manual Installation

If you prefer to do it by hand (e.g., to audit the process):

#### Step 1: Download and mount the GPTK DMG

From [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/):

1. Sign in with an Apple Developer account (free account historically sufficient)
2. Find **"Evaluation environment for Windows games 4.x"** in the Downloads list
3. Mount the `.dmg` (appears under `/Volumes/...`; run `ls /Volumes/` to get the exact name)

#### Step 2: Apply to your patched CrossOver copy

**Scripted approach (recommended):**

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

Copy that folder to `~/Downloads/GPTK_4/redist/lib/external` for later rebuilds without the DMG.

**Manual approach:**

```bash

# Locate the patched app

APP="/Applications/CrossOver_Endfield_Patch.app"
GPTK_VOL="/Volumes/<mounted GPTK volume>"   # check with: ls /Volumes/

cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external"

# Backup originals

mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old

# Copy Apple's versions (preserving signatures)

ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .

cd - >/dev/null

# Re-seal the bundle (editing broke its seal previously)

codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> ⚠️ **If macOS refuses to modify the app** ("Operation not permitted" — App Management protects launched apps), use the scripted path, which builds a fresh copy.

#### Step 3: Verify installation

Check that D3DMetal 4 is active:

```bash

# Check the D3DMetal version

strings "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gptk/external/D3DMetal.framework/Versions/A/D3DMetal" | grep -i "metal 4\|metalfx"

# Or check via wine debug log

WINEDEBUG=+process CX_LOG=/tmp/gptk-verify.log "$CXR/bin/wine" --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11 2>&1 | grep -i "d3dmetal\|metalfx\|metal 4"
```bash

You should see logs indicating D3DMetal 4 is active.

---

## Configuration

### Graphics Backend Selection

After installing GPTK4, select the appropriate backend in CrossOver:

**Via GUI:**
1. Open `/Applications/CrossOver_Endfield_Patch.app`
2. Select the **Arknights Endfield** bottle
3. **Advanced Settings → Graphics**
4. Select **D3DMetal** backend
5. Enable **DLSS (MetalFX)** if desired
6. Enable **MSync**

**Via command line:**

```bash

# Set backend to D3DMetal (uses GPTK4 if installed)

CX_GRAPHICS_BACKEND=d3dmetal ./scripts/launch-endfield.sh

# Or force DXMT (GPTK4 not used by DXMT)

CX_GRAPHICS_BACKEND=dxmt ./scripts/launch-endfield.sh
```bash

### Launch Flags

For DX11 mode (required for Endfield):

```bash

# Via launcher script

./scripts/launch-endfield.sh

# Or direct wine invocation

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```python

> **Important:** The plain Start button uses the default renderer (Vulkan/DX12). Use **"Launch with DirectX 11"** in the launcher dropdown, or pass `-force-d3d11`. Setting the CrossOver backend alone does **not** reroute the game's DX12 off vkd3d.

---

## Performance Impact

### With GPTK4 (D3DMetal 4)

| Metric | D3DMetal 3.0 | D3DMetal 4 (GPTK4) |
|---|---|---|
| RAM usage | ~16 GB | ~8–12 GB (up to 50% reduction) |
| Max FPS | Lower | ~120 FPS on M4 Pro |
| Frame pacing | Occasional stutter | More stable (MetalFX) |
| HDR | Limited | Full HDR pipeline |
| MetalFX frame gen | Limited | Full frame generation |

### On 16 GB Macs

GPTK4 significantly helps memory-constrained machines:

- **Memory savings:** ~50% RAM reduction vs D3DMetal 3.0
- **Playability:** Endfield fits on 16 GB with GPTK4 (vs struggling on 3.0)
- **Settings priority:** Texture Quality is the main lever; drop it first if large areas hitch

### Thermal Behavior

- CPU remains fully maxed (~100% Rosetta translation overhead)
- GPU utilization 54–66% on M4 Pro
- Expect ~90°C sustained on actively cooled machines
- MacBook Air is **off-limits** (no active cooling)

---

## DLSS Compatibility

GPTK4 affects the **D3DMetal backend only**. DLSS behavior depends on the DXMT build:

| Scenario | DLSS Support |
|---|---|
| D3DMetal + GPTK4 + NGX fix | ✅ DLSS via MetalFX |
| D3DMetal + GPTK4 + stock DXMT 0.80 | ❌ Black screen (`NGX: missing evaluation parameter Color`) |
| DXMT + NGX fix | ✅ DLSS via MetalFX |
| DXMT + stock 0.80 | ❌ Use TAAU or AMD FSR3 |

> **FineWine 1.2.3** does not ship the DXMT NGX fix. If you need DLSS, either upgrade to a DXMT build containing the fix ([3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235)) or use TAAU/AMD FSR3.

### DLSS Settings

In-game graphics settings:

```text
Image Enhancement: NVIDIA DLSS → DLAA (or Quality)
Sharpening: 0 (or 0.3–0.5 for DLSS sharpness)
Frame cap: 120 (or 60 for steadier pacing)
```text

---

## Troubleshooting

### "CrossOver.app is version X, expected 26.3"

The swap needs a matching Wine ABI. Install CrossOver 26.3 specifically.

### "CrossOver_Endfield_Patch is damaged and can't be opened"

The signature seal is broken. Re-run `./scripts/swap-into-crossover.sh`, which re-seals it. If you edited files by hand:

```bash
codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app && echo "verified"
```bash

### ACE "driver error 13" returns

The patched `ntdll.so`/`ntoskrnl.exe` aren't loading. Verify you launched the **patched** app, not stock CrossOver.

### Launcher crashes (QtWebEngine renderer)

The Chromium renderer crashes when started from CrossOver's Start button. Use the direct wine path instead:

```bash

# Double-click Arknights Endfield.app (created by installer)

# OR launch directly:

./scripts/launch-endfield.sh
```bash

### White/blank screen after game update

The game reset its renderer to Vulkan/DX12. Fix: run in DX11 mode:

```bash
./scripts/launch-endfield.sh -force-d3d11
```bash

Or use the launcher's **Launch with DirectX 11** dropdown.

### High Resolution Mode renders white screen

Leave it off:

```bash

# In bottle settings: Advanced Settings → Graphics → High Resolution Mode = OFF

```bash

### Black screen on later launches

Delete the game's registry data:

```bash

# Via CrossOver Run Command → regedit

reg delete "HKCU\Software\Gryphline\Endfield" /f
reg delete "HKCU\Software\Gryphline\sdk_data" /f
```bash

Then log in again.

---

## Reverting GPTK4

To downgrade back to stock D3DMetal 3.0:

```bash
SKIP_GPTK=1 ./scripts/swap-into-crossover.sh
```bash

This rebuilds with the stock 3.0 D3DMetal. Keep the `-old` backups (`D3DMetal.framework-old`, `libd3dshared.dylib-old`) until you're certain you don't need 4.0.

---

## Related Documentation

| Topic | Document |
|---|---|
| Full technical architecture | [technical.md](technical.md) |
| Graphics backends & tuning | [graphics-performance.md](graphics-performance.md) |
| Installation guide | [installation.md](installation.md) |
| Performance measurements | [performance.md](performance.md) |
| 16 GB Mac performance | [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) |
| Troubleshooting | [troubleshooting.md](troubleshooting.md) |
| Graphics backend keys | [06-graphics-and-gptk.md](06-graphics-and-gptk.md) |
| Mod injection research | [mod-injection/README.md](../mod-injection/README.md) |
| ACE
