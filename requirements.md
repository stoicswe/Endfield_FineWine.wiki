# Requirements — Getting Started (Endfield_FineWine)

**Arknights: Endfield** runs on Apple Silicon macOS under a custom‑patched CrossOver Wine.  
This page lists every prerequisite you need before you can get the game playing smoothly (and without being blocked by anti‑cheat).

---

## 1. Hardware Specifications

| Item | Requirement |
|------|-------------|
| **CPU / Architecture** | Apple Silicon (M‑series: M1, M2, M3, M4). **Intel Macs are unsupported.** |
| **Memory** | 16 GB+ unified memory is recommended. Base models (e.g. 8 GB M3) are playable but hit memory limits early. |
| **GPU** | Any Apple GPU (M‑series). DirectX 11/12 support via Metal. |
| **Cooling** | An actively cooled machine is essential. **MacBook Air is OFF‑LIMITS** (no fan cooling → rapid thermal throttling). Use a MacBook Pro, Mac Studio, or Mac mini. |

> ⚠️ **Thermal warning**: Expect temperatures around **90 °C** on sustained play. Do not leave the laptop idle during gaming.

---

## 2. Operating System & Rosetta 2

| Item | Requirement |
|------|-------------|
| **macOS** | **15 (Sequoia) or newer**. Tested on macOS 26.5 and 27.0. |
| **Rosetta 2** | Must be installed: `softwareupdate --install-rosetta --agree-to-license`. Without it the patched Wine translates x86_64 instructions to ARM64 and breaks. |
| **Target OS mode** | **x86_64 Wine translated by Rosetta 2** (the current DIY build). Native ARM64 Wine does not exist yet. |

---

## 3. Required Software

### Core Games & Tools

- **CrossOver 26.3** (licensed from [CodeWeavers](https://www.codeweavers.com/crossover)). Download the license from [codeweavers.com](https://www.codeweavers.com/crossover).
- **Arknights: Endfield** (licensed game). Install via the Gryphline launcher once created.
- **FineWine patches** (see [patches/README.md](patches/README.md)) — these fix anti‑cheat and graphics issues.

### Launch & Integration

- **Gryphline launcher** – download from [endfield.gryphline.com](https://endfield.gryphline.com) and install inside the patched CrossOver bottle.
- **NotProton** (optional, for Steam Play) – [NotProtonNot/NotProton](https://github.com/NotProtonNot/NotProton). Only needed if you want to run the game through Steam.
- **Apple Game Porting Toolkit (GPTK)** – **Highly recommended** for performance: [apple.com/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/). Version 4 (GPTK4) gives ~50 % less RAM and stable 120 fps on M4.

### Development Tools

- **Xcode Command Line Tools** (`xcode-select --install`).
- **Homebrew** (`brew install ...`).
- **Dependencies**:
  - `bison` ≥ 3.0
  - `mingw-w64`, `meson`, `pkg-config`
  - `git`, `make`, `flex`

---

## 4. Build Environment

Run the following from the repository root:

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# 1. Build the patched Wine (minimal, 64‑bit only)

./scripts/build-wine.sh all

# 2. Deploy the patched modules into a copy of CrossOver

./scripts/swap-into-crossover.sh

# 3. Create the “Arknights Endfield” bottle and install the game

./scripts/create-bottle.sh
```text

**Notes**
- Order matters: patch CrossOver **first**, then create the bottle and install the Gryphline launcher from the patched app.
- Fresh installs require the whole sequence above. If you skip any step, cross‑over will open the *stock* CrossOver instead.
- The build takes **~10 minutes** on a 10‑core M4. On fewer cores or a cold start it can take **1.5–2.5 hours**.

---

## 5. Disk & Time

| Task | Approximate effort |
|------|---------------------|
| Clone repo & build Wine | 5 GB disk space; ~20–60 min on a 10‑core M4 |
| Swap modules into CrossOver | ~5 GB extra; few minutes |
| Create bottle & install game | ~5 GB; 10 min |

---

## 6. Optional Upgrade – GPTK4 (Game Porting Toolkit v4)

- **Why?** Runs D3DMetal 4, improves shader compilation and resource management, reduces RAM usage by ~50 %.
- **How?**
  ```bash

# Mount the Apple “Evaluation environment for Windows games …” DMG

  ls /Volumes/                # find the exact name
  MOUNT_DMG="/Volumes/<mounted>/redist/lib/external"

# Run the swap script pointing at the mounted DMG

  ./scripts/swap-into-crossover.sh GPTK_DIR="$MOUNT_DMG"
```bash
- **Note:** GPTK4 requires macOS 27 (beta) and Apple’s SDK. Keep the `-old`/external backups and be ready to revert (`SKIP_GPTK=1 ./scripts/swap-into-crossover.sh` rebuilds with stock D3DMetal 3.0).

---

## 7. Configuration Flags (Launch Options)

When launching the game:

| Setting | Value | Why |
|---------|-------|-----|
| **Backend** | `CX_GRAPHICS_BACKEND = dxmt` (or `d3dmetal`) | `dxmt` is the most tested renderer; supports DLSS via MetalFX. |
| **DirectX flag** | `-force-d3d11` | Forces DirectX 11 (required; DirectX 12 fails under CrossOver). |
| **MSync** | `WINEMSYNC = 1` (default) | Mach semaphores improve responsiveness. |
| **DLSS (MetalFX)** | `DXMT_ENABLE_NVEXT = 1`, `D3DM_ENABLE_METALFX = 1` | Enables NVIDIA DLSS through MetalFX temporal scaling. |
| **Upscaling** | TAAU or AMD FSR3 (stock DXMT) ; DLSS via MetalFX (with NGX fix) | Stock DXMT 0.80 has a parameter bug causing black screens. Use TAAU/FSR3 unless you apply the NGX fix. |

---

## 8. Troubleshooting Common Issues

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| **Black screen / game crashes immediately** | Starting `Endfield.exe` directly (without the Gryphline launcher) stops at a black window on recent builds. | Always launch via the **Gryphline launcher** or use `scripts/launch-endfield.sh` with `-force-d3d11`. |
| **Launcher opens then closes instantly** | Chromium/QtWebEngine renderer crash (`0xe0000008`). | Launch the game
