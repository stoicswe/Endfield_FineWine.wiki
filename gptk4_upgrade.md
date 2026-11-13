# GPTK4 Upgrade Guide

Installing Apple's **Game Porting Toolkit 4 (GPTK4)** into your patched CrossOver copy upgrades the bundled **D3DMetal 3.0 → D3DMetal 4**, giving Endfield access to Apple's newest DirectX-to-Metal translation pipeline. This page covers what GPTK4 is, when to use it, how to install it, and how to revert if needed.

> [!TIP]
> **GPTK4 is optional.** Endfield runs well on CrossOver 26.3's bundled D3DMetal 3.0. GPTK4 is an advanced, performance-oriented upgrade — primarily beneficial on **macOS 27** with **Metal 4** support. It does **not** affect the DXMT (`-force-d3d11`) rendering path.

---

## 1. What Is GPTK4?

Apple's **Game Porting Toolkit (GPTK)** is Apple's evaluation environment for running Windows games on macOS. Its core graphics component is **D3DMetal**, which translates Direct3D calls directly to Metal.

| Component | CrossOver 26.3 (bundled) | GPTK4 (optional upgrade) |
|-----------|--------------------------|--------------------------|
| **D3DMetal version** | 3.0 | 4.0 (beta) |
| **Metal API** | Metal 3 | Metal 4 |
| **DirectX 12 support** | Limited / broken | Improved (Metal 4 path) |
| **macOS target** | 15 (Sequoia)+ | 27-era (beta) |

### What GPTK4 does for Endfield

- Upgrades the **D3DMetal backend** used when the bottle is set to `CX_GRAPHICS_BACKEND=d3dmetal`
- Can improve frame pacing and reduce GPU memory pressure on supported hardware
- Enables newer MetalFX features (frame generation, HDR) where the game and driver support them

### What GPTK4 does **not** do

- **Does not affect DXMT.** DXMT (`-force-d3d11`) is an independent D3D11→Metal translation layer and does not load D3DMetal. Keep GPTK4 optional when using `CX_GRAPHICS_BACKEND=dxmt`.
- **Does not fix the ACE anti-cheat.** Anti-cheat compatibility comes from the Wine module patches (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`), not the graphics payload.
- **Is not bundled or redistributed.** You must download it yourself from Apple and point the tools at your mounted DMG.

---

## 2. Benefits & Real-World Impact

Measured on the reference **M4 Pro (24 GB RAM, macOS 27.0)**:

| Metric | D3DMetal 3.0 (stock) | D3DMetal 4 (GPTK4) |
|--------|----------------------|--------------------|
| **Max Settings FPS** | Playable, lower | **~120 FPS** (with DXMT + `-force-d3d11`) |
| **RAM Usage** | ~16 GB | ~8–12 GB (up to **50% reduction**) |
| **Shader Stutters** | Occasional | Occasional (less frequent) |

> [!IMPORTANT]
> The 120 FPS / 50% RAM figures were achieved with **DXMT + `-force-d3d11` + GPTK4**. GPTK4 upgrades the separate D3DMetal backend; it should not be expected to change DXMT FPS or shader translation behavior directly.

On **16 GB Macs**, GPTK4 combined with closing background apps can be the difference between a playable session and a memory-pressure freeze. See [14-performance-on-16gb-macs.md](docs/14-performance-on-16gb-macs.md) for measured memory behavior.

---

## 3. Prerequisites & Requirements

| Requirement | Detail |
|-------------|--------|
| **Mac** | Apple Silicon (M-series). Intel is not supported. |
| **macOS** | 15 (Sequoia) or newer; **macOS 27 recommended** for GPTK4 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Patched CrossOver** | `CrossOver_Endfield_Patch.app` already created via `scripts/swap-into-crossover.sh` or the Patcher app |
| **GPTK4 DMG** | Downloaded from Apple (see §4) — never bundled |
| **Disk space** | ~2–3 GB additional for the GPTK payload inside the app bundle |

> [!WARNING]
> **MacBook Air is OFF-LIMITS** for this workload. It has no active cooling, and sustained Rosetta 2 translation causes severe thermal throttling, stuttering, and freezes. Use an actively cooled Mac (MacBook Pro, Mac Studio, Mac mini).

---

## 4. Download GPTK4 from Apple

1. Go to **[developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/)**
2. Sign in with an Apple ID (a free Apple Developer account has historically been sufficient)
3. Navigate to **Downloads** → search "Game Porting Toolkit"
4. Download **"Evaluation environment for Windows games 4.x"** (listed next to "Game Porting Toolkit 4.x")
5. Mount the `.dmg` — it appears under `/Volumes/`. Run `ls /Volumes/` to get the exact volume name

The DMG contains the D3DMetal redistributable in `redist/lib/external/`. You only need:
- `redist/lib/external/` (D3DMetal.framework, libd3dshared.dylib)
- `redist/lib/wine/x86_64-windows/` (matching D3DMetal DLLs for 4.0b3+)

> [!NOTE]
> Ignore the DMG's Homebrew/Wine standalone path — that is for standalone GPTK, not for integration into CrossOver. The DLLs go into `apple_gptk/wine/`, never into `lib/wine/`.

---

## 5. Installation Methods

### Method 1: FineWine Patcher.app (Recommended GUI)

The [FineWine Patcher.app](../patcher-app/README.md) can install GPTK4 for you:

1. Launch **FineWine Patcher.app**
2. Select your CrossOver 26.3 app on the main page
3. Choose **Automated Setup…** or the optional **GPTK4 / D3DMetal** step
4. When prompted, mount the GPTK4 DMG ("Evaluation environment for Windows games …")
5. The patcher reads the DMG you supply, installs D3DMetal 4 into the patched copy, re-seals the bundle, and verifies it
6. The DMG is **never bundled or redistributed** — the app only reads from your mounted copy

### Method 2: `swap-into-crossover.sh` (Recommended CLI)

Point the swap script at the mounted DMG's `external` directory:

```bash

# Mount the GPTK DMG first, then:

GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

What this does:
1. Copies `/Applications/CrossOver.app` into a staging folder
2. Swaps in the patched Wine modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`)
3. Replaces `D3DMetal.framework` and `libd3dshared.dylib` in `lib64/apple_gpt/external/` with GPTK4's versions
4. Replaces the D3DMetal DLLs from the sibling `redist/lib/wine/` directory
5. Re-seals the bundle with an ad-hoc signature and verifies it
6. Moves it into place as `/Applications/CrossOver_Endfield_Patch.app`

> [!TIP]
> Copy the DMG's whole `redist/lib` to `~/Downloads/GPTK_4/redist/lib` — later rebuilds pick it up without needing the DMH mounted again.

### Method 3: Manual Installation (Audit / Advanced)

If you prefer to do it by hand:

```bash
GPTK_VOL="/Volumes/<mounted GPTK volume — check with: ls /Volumes/>"
APP="/Applications/CrossOver_Endfield_Patch.app"

cd "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gpt/external"

# Back up the stock D3DMetal 3.0 framework

mv D3DMetal.framework D3DMetal.framework-old
mv libd3dshared.dylib  libd3dshared.dylib-old

# Install GPTK4 framework and shared library

ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/external/" .

# Replace the Windows-side D3DMetal DLLs

cd ../wine
mv x86_64-windows x86_64-windows-old && mv x86_64-unix x86_64-unix-old && mkdir x86_64-unix
ditto --noextattr --noqtn "$GPTK_VOL/redist/lib/wine/x86_64-windows/" x86_64-windows/

# Each x86_64-unix/*.so is a link to external/libd3dshared.dylib

for so in "$GPTK_VOL"/redist/lib/wine/x86_64-unix/*.so; do
  ln -s ../../external/libd3dshared.dylib "x86_64-unix/$(basename "$so")"
done

cd - >/dev/null

# Re-seal the bundle (editing broke the code signature)

xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"

# Verify BEFORE first launch

codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> [!WARNING]
> If macOS refuses to modify the app ("Operation not permitted" — App Management protects apps that have been launched), use the scripted path, which builds a fresh copy.

---

## 6. Version Compatibility & Critical Warnings

### D3DMetal 4.0b3+ Requires Matching DLLs

Starting with **D3DMetal 4.0b3**, Apple's DLLs reach the framework through a jump table. CrossOver 26.3's D3DMetal 3.0 DLLs pass garbage arguments to 4.0b3+, causing every DirectX 11 program to crash inside `d3d11.dll` as it loads.

| Framework | DLLs | Result |
|-----------|------|--------|
| 3.0 | 3.0 | ✅ Works |
| 4.0b1 | 3.0 | ✅ Works |
| 4.0b2 | 3.0 | ✅ Works |
| **4.0b3+** | **3.0** | ❌ **Crashes** (`d3d11.dll` load failure) |
| 4.0b3+ | 4.0b3+ | ✅ Works |

The patcher and `swap-into-crossover.sh`:
- Install the DMG's DLLs automatically
- **Refuse** a 4.0b3+ framework without matching DLLs
- Show **Repair D3DMetal** for existing mixed copies

### CrossOver 27 as an Alternative Source

A CrossOver 27 app ships D3DMetal 4.0b3 with matching DLLs in `lib/apple_gpt/`. You can use it as the GPTK source instead of the Apple DMG.

### macOS Version Guidance

| macOS Version | Recommendation |
|---------------|----------------|
| **macOS 26** | Stay on bundled **D3DMetal 3.0**. No action needed. |
| **macOS 27 (beta)** | GPTK4 is appropriate; Metal 4 support available. |
| **macOS 28+** | Rosetta 2 will be largely discontinued; native ARM64 CrossOver is the future path. |

---

## 7. Verification

After installation, verify the patched app before launching:

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"

# Check code signature

codesign --verify --deep --strict "$APP" && echo "Signature OK"

# Confirm D3DMetal 4 is present

ls -la "$APP/Contents/SharedSupport/CrossOver/lib64/apple_gpt/external/D3DMetal.framework"

# Launch the patched app (NOT stock CrossOver)

open "$APP"
```bash

In the bottle settings, confirm:
- **Graphics backend:** `d3dmetal` (or `dxmt` if you prefer the DXMT path)
- **DLSS (MetalFX):** Enabled (if using D3DMetal with GPTK4)
- **MSync:** Enabled

---

## 8. Reverting / Uninstalling GPTK4

To revert to stock D3DMetal 3.0:

```bash

# Rebuild the patched app without
