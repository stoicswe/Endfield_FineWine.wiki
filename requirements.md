# Requirements — Endfield_FineWine (Getting Started)

This page lists every hardware, software, and account requirement for building and running **Arknights: Endfield** on Apple Silicon macOS through the patched CrossOver Wine provided by this project.

> **Scope:** These requirements cover the build machine, the runtime environment, and the game installation. They do **not** include CrossOver, Apple's Game Porting Toolkit, or the game itself — you must bring your own licensed copies of each. See the [project scope and ethics](../README.md#scope--ethics) note in the README.

---

## 1. At a Glance

| Requirement | Minimum | Recommended / Tested |
|---|---|---|
| **Mac** | Apple Silicon (M-series) | Apple Silicon Mac with active cooling (MacBook Pro, Mac Studio, Mac mini) |
| **Intel Macs** | ❌ Not supported | ❌ Not supported |
| **macOS** | 15 (Sequoia) | 26.5 / 27.0 (tested) |
| **Rosetta 2** | Required | Required (x86_64 Wine runs under Rosetta 2) |
| **CrossOver** | 26.3 (licensed) | 26.3 (Wine 11.0 ABI must match the patched modules) |
| **Xcode CLT** | `xcode-select --install` | Latest available |
| **Homebrew** | brew.sh | `/opt/homebrew` on Apple Silicon |
| **Disk space** | ~5 GB | ~5 GB+ for build tree + bottle + game |
| **Build time** | — | ~10–60 min depending on chip (1.5–2.5 h on CI) |
| **The game** | Licensed Arknights: Endfield | Installed via Gryphline launcher into a CrossOver bottle |
| **GPTK4** | Optional | Highly recommended for best performance (DXMT + MetalFX) |

---

## 2. Hardware Requirements

### Apple Silicon Only

The patched Wine is an **x86_64 build translated by Rosetta 2**. It runs exclusively on Apple Silicon (M1, M2, M3, M4 series). **Intel Macs are not supported** and cannot run this build.

> [!WARNING]
> **MacBook Air — OFF LIMITS.** MacBook Air models have no active cooling fans. Sustained Rosetta 2 translation under load generates intense, continuous heat, causing severe thermal throttling, stuttering, freezes, and stalls very quickly. An actively cooled Mac (MacBook Pro, Mac Studio, or Mac mini) is required for this workload.

### Tested Configurations

| Machine | Chip | Memory | macOS | CrossOver | Typical Result |
|---|---|---|---|---|---|
| MacBook Pro | M4 Pro (12-core) | 24 GB | 27.0 | 26.2 / 26.3 | ~120 FPS Max settings (DXMT + `-force-d3d11`) |
| MacBook Pro | M3 | — | 26.5 | 26.2 / 26.3 | Playable |
| MacBook Pro | M4 (10-core) | 16 GB | 27.0 | 26.2 | Playable at Low/Medium; memory-limited |

> [!TIP]
> Gameplay performance is **CPU and RAM bound**, not GPU bound. See [docs/performance.md](../performance.md) for per-chip FPS targets, thermal behaviour, and optimisation tips.

---

## 3. Software Requirements

### macOS

- **macOS 15 (Sequoia) or newer** is required.
- The project has been tested on **macOS 26.5** and **macOS 27.0**.
- Older macOS versions may work but are untested and may lack Rosetta 2 improvements needed for stable x86_64 translation.

### Rosetta 2 (Mandatory)

Rosetta 2 translates the x86_64 Wine binaries to arm64 at runtime. It must be installed and licensed before building or running.

```bash
softwareupdate --install-rosetta --agree-to-license
```python

Verify it is installed:

```bash
pgrep oahd  # should return a PID if Rosetta 2 daemon is running
```python

> [!IMPORTANT]
> The patched Wine is **x86_64 only**. Without Rosetta 2, nothing will launch.

### CrossOver 26.3 (Licensed)

You must own a licensed copy of **CrossOver 26.3** from [codeweavers.com](https://www.codeweavers.com/crossover).

- The patched Wine modules are built against CrossOver 26.3's **Wine 11.0 ABI**. Using a different CrossOver version will cause ABI mismatches and module load failures.
- CrossOver 26.2 and 27-Preview have been tested, but **26.3 is the officially supported target**.
- This project does **not** redistribute CrossOver. You must install it yourself under your own license.

### Xcode Command Line Tools

Required for the build toolchain (clang, headers, etc.):

```bash
xcode-select --install
```bash

### Homebrew

Required for build dependencies (bison, mingw-w64, meson, pkg-config, etc.):

- Install from [brew.sh](https://brew.sh)
- On Apple Silicon, Homebrew installs to `/opt/homebrew`

Install build dependencies:

```bash
brew install bison mingw-w64 meson pkg-config
```bash

> [!NOTE]
> macOS ships an outdated `bison` (2.3). Homebrew's `bison` (≥3.0) must come **first on your PATH**, or the Wine configure step will fail with "Your bison version is too old." Verify with `which bison` — it must not be `/usr/bin/bison`.

---

## 4. Game Requirements

### Licensed Arknights: Endfield

You must own a licensed copy of Arknights: Endfield. This project does **not** include or redistribute the game.

The game is installed via the **Gryphline launcher** into a CrossOver bottle:

1. Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com).
2. Install it into the `Arknights Endfield` bottle using CrossOver's GUI or `wine --bottle`.
3. Log in and let the launcher download the game.

> [!TIP]
> The installer script `./scripts/create-bottle.sh` creates the bottle and can also generate a double-clickable `Arknights Endfield.app` launcher that opens the Gryphline launcher through the direct Wine path (avoiding a Chromium renderer crash in CrossOver's GUI Start button). See [docs/installation.md](../installation.md) for the full procedure.

---

## 5. Build Requirements

If you are building the patched Wine from source (rather than using a prebuilt release), you need:

### Disk Space

- **~5 GB** for the build tree (source, object files, built modules)
- Additional space for the CrossOver bottle and the game itself (tens of GB)

### Build Time

| Machine | Cores | Approximate Build Time |
|---|---|---|
| M4 Pro / M4 Max | 10+ | ~10–20 min |
| M4 / M3 Pro | 8–10 | ~20–40 min |
| Base M1 / M2 / M3 | 8 | ~40–60 min |
| CI runner (3 vCPU) | 3 | 1.5–2.5 h (cold build) |

### Build Dependencies

| Tool | Purpose | Install |
|---|---|---|
| `bison` (≥3.0) | Parser generator for Wine build | `brew install bison` |
| `mingw-w64` | Windows cross-compiler | `brew install mingw-w64` |
| `meson` | Build system for some deps | `brew install meson` |
| `pkg-config` | Library configuration | `brew install pkg-config` |
| `git` | Source control | Xcode CLT / Homebrew |
| `make` | Build execution | Xcode CLT |

The build script handles dependency installation:

```bash
./scripts/build-wine.sh deps   # Installs Homebrew dependencies
./scripts/build-wine.sh all    # Full build: deps → fetch → patch → configure → build
```bash

See [docs/installation.md](../installation.md#1-build-the-patched-wine) for the complete build procedure.

---

## 6. Optional but Recommended

### Apple Game Porting Toolkit 4 (GPTK4)

GPTK4 upgrades CrossOver's bundled D3DMetal from version 3.0 to 4.0, providing DirectX 12 → Metal 4 translation, MetalFX frame generation, and HDR support.

- **Not bundled or redistributed** by this project (Apple evaluation-only software).
- Download the *"Evaluation environment for Windows games …"* DMG from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/).
- Apply it to your patched CrossOver copy:

```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```python

- **macOS 27 (beta) era software** — treat as optional and advanced. On macOS 26, CrossOver's bundled D3DMetal 3.0 is the matched version; no action needed.
- The [FineWine Patcher.app](../patcher-app/README.md) can perform this step through its GUI.

> [!IMPORTANT]
> GPTK4 is **not a DXMT dependency**. DXMT has its own D3D11→Metal implementation. GPTK4 only changes the separate D3DMetal path. Keep it optional when using `CX_GRAPHICS_BACKEND=dxmt`.

---

## 7. What Is NOT Required / NOT Supported

| Item | Status | Notes |
|---|---|---|
| Intel Mac | ❌ Not supported | x86_64 Wine under Rosetta 2 requires Apple Silicon |
| CrossOver 26.2 / 27 | ⚠️ Untested / partial | 26.3 is the required ABI target |
| Native arm64 Wine | ❌ Not used | The build produces x86_64 binaries under Rosetta 2 |
| Wine redistribution | ❌ Not included | You bring your own licensed CrossOver |
| Game redistribution | ❌ Not included | You bring your own licensed Arknights: Endfield |
| GPTK4 redistribution | ❌ Not included | Download from Apple yourself |
| 32-bit bottles | ❌ Not needed | Endfield is 64-bit only; `win32on64` is not required |

---

## 8. Verification Checklist

Before you begin, confirm each item:

- [ ] Mac is Apple Silicon (M-series) with active cooling (not MacBook Air)
- [ ] macOS 15 (Sequoia) or newer
- [ ] Rosetta 2 installed: `softwareupdate --install-rosetta --agree-to-license`
- [ ] CrossOver 26.3 installed and licensed from codeweavers.com
- [ ] Xcode Command Line Tools installed: `xcode-select --install`
- [ ] Homebrew installed at `/opt/homebrew`
- [ ] `bison` ≥3.0 is first on PATH: `which bison` (not `/usr/bin/bison`)
- [ ] ~5 GB free disk space for the build tree
- [ ] Licensed Arknights: Endfield account ready
- [ ] (Optional) GPTK4 DMG downloaded from Apple

Verify your CrossOver version:

```bash
/Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wine --version

# Should report Wine 11.0 (CrossOver 26.3)

```bash

Verify Rosetta 2:

```bash
sysctl -a | grep -i rosetta

# or check for the oahd daemon

pgrep oahd
```bash

---

## 9. Troubleshooting Common Requirement Issues

| Symptom | Likely Cause | Fix |
|---|---|---|
| `bison: command not found` or "bison version too old" | System bison (2.3) is being used instead of Homebrew's | Put `/opt/homebrew/bin` first in PATH; `brew install bison` |
| `xcode-select: error: command line tools are not installed` | Xcode CLT missing | Run `xcode-select --install` |
| CrossOver version mismatch (ABI error) | Using CrossOver other than 26.3 | Install CrossOver 26.3 from codeweavers.com |
| `Rosetta 2 not installed` | Rosetta 2 missing | Run `softwareupdate --install-rosetta --agree-to-license` |
| Build fails on Intel Mac | Intel architecture not supported | This project requires Apple Silicon |
| Thermal throttling
