# Quick Start — Endfield_FineWine

Run **Arknights: Endfield** on an Apple Silicon Mac through a custom-patched CrossOver Wine. This page gets you from zero to the login screen as quickly as possible. For deeper technical details, see the related documentation linked throughout.

> [!WARNING]
> These patches for CrossOver are provided **as-is**. While the patches allow Endfield's anti-cheat to operate on macOS like it does on Windows, **using this tool is your choice**, and you take on the risks associated with that. Running the game in an unsupported configuration may violate its Terms of Service. This project is **not** affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## What This Is

Endfield_FineWine is a set of **patches to CrossOver's Wine** (LGPL), plus **scripts and documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.

- ✅ Patches VMProtect/TenProtect protector faults (Rosetta 2 signal handling)
- ✅ Ports Linux dw-proton anti-cheat patches so ACE runs under CrossOver
- ✅ Enables DirectX 11 rendering via D3DMetal / DXMT on Apple Silicon
- ❌ Does **not** bypass anti-cheat, modify game logic, or provide in-game advantage

---

## Hardware & Software Requirements

| Component | Requirement | Notes |
|-----------|-------------|-------|
| **Mac** | Apple Silicon (M-series) | **Intel is not supported** |
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 27.0 and 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed | From [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT** | `xcode-select --install` | For manual builds |
| **Homebrew** | [brew.sh](https://brew.sh) | Apple Silicon (`/opt/homebrew`) |
| **Disk / time** | ~5 GB build tree | Build ~10–60 min depending on chip |

> [!IMPORTANT]
> **MacBook Air is OFF-LIMITS.** It has no active cooling. Sustained Rosetta 2 translation causes severe thermal throttling, stuttering, and freezes. Use an actively cooled Mac (MacBook Pro, Mac Studio, Mac mini).

---

## Option 1: Using the Patcher.app (Recommended)

The easiest path is the **FineWine Patcher.app**, available on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases). Use the **latest available release patcher**.

### What the Patcher Does

| Action | Description |
|--------|-------------|
| **Create Patched Copy…** | Produces a patched CrossOver copy on its own (with a progress window). |
| **Automated Setup…** | Does the whole fresh install: creates the patched copy, optionally installs Apple's GPTK4/D3DMetal 4, creates the bottle, and starts the Gryphline installer. |

### Step-by-Step

1. **Download** the latest `FineWine Patcher.app` from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. **Launch** the patcher and select your installed CrossOver 26.3 app.
3. Choose **Automated Setup…** for a fresh install, or **Create Patched Copy…** if you already have a bottle.
4. If prompted, mount Apple's *"Evaluation environment for Windows games …"* DMG (GPTK4 / D3DMetal 4). The patcher reads it from your copy — it is **never bundled or redistributed**.
5. Review bottle settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync enabled by default).
6. The patcher creates the bottle in the patched app and starts the Gryphline installer.

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher with the bundle identifier of the CrossOver that created it, so a bottle made in the stock app keeps opening the **stock** CrossOver. Delete any launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

---

## Option 2: Manual Build and Installation

If you prefer full control (or want to audit the build), use the shell scripts.

### 1. Clone the Repository

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
```bash

### 2. Build the Patched Wine

```bash

# One-shot: deps -> fetch -> patch -> configure -> build (~10–60 min)

./scripts/build-wine.sh all
```bash

Or step-by-step:

```bash
./scripts/build-wine.sh deps       # Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # Apply all patches
./scripts/build-wine.sh configure  # 64-bit-only, under arch -x86_64
./scripts/build-wine.sh build      # make -j
```python

The build scripts render a live terminal dashboard (checklist, progress bars, scrolling logs). Full logs are always written to `build/<step>.log`. Set `NO_UI=1` to force plain log output for piped/CI use.

### 3. Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This copies `/Applications/CrossOver.app`, swaps in the patched modules, re-seals the bundle, and places it at `/Applications/CrossOver_Endfield_Patch.app`.

### 4. Create the Bottle

```bash
./scripts/create-bottle.sh
```bash

This creates the **"Arknights Endfield"** bottle (Windows 11 64-bit, D3DMetal + DLSS + MSync).

Then install the Gryphline launcher into it via CrossOver's GUI, or from the command line:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```bash

Download the Windows launcher from [endfield.gryphline.com](https://endfield.gryphline.com).

---

## Running the Game

1. Open **CrossOver_Endfield_Patch.app** (not the stock CrossOver app).
2. Open the **Arknights Endfield** bottle page.
3. Start the **Gryphline launcher**.
4. From the dropdown next to Start, choose **Launch with DirectX 11**.

This passes `-force-d3d11` to the game. Endfield defaults to Vulkan/DX12, which does not work under CrossOver 26.3.

> [!TIP]
> **Recommended graphics configuration (October 2026):**
> - **Backend:** DXMT (`CX_GRAPHICS_BACKEND=dxmt`)
> - **Launch flag:** `-force-d3d11`
> - **Upscaling:** TAAU or AMD FSR3 on stock DXMT; DLSS via MetalFX with the DXMT NGX fix
> - **Expected:** ~120 FPS on Max settings on an M4 Pro (24 GB RAM)

### Unsupported: Direct Game Launch

Starting `Endfield.exe` directly (e.g. with `scripts/launch-endfield.sh`) is **not supported**. On recent game builds it can stop at a black window. It is kept for reference only. Always launch through the Gryphline launcher.

---

## Performance Expectations

Tested on an Apple **M4 Pro** (MacBook Pro, 12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3:

| Setting | Result |
|---------|--------|
| Max settings, DXMT + `-force-d3d11` | **~120 FPS** |
| RAM usage | ~8–12 GB |
| Thermals | ~90 °C (actively cooled Macs) |

Performance is **CPU and RAM bound**, not GPU bound. Close browsers, Discord, and other heavy background apps before launching.

> [!NOTE]
> See [docs/performance.md](docs/performance.md) for per-chip FPS targets, thermal behavior, and optimization tips. See [docs/14-performance-on-16gb-macs.md](docs/14-performance-on-16gb-macs.md) for 16 GB Mac guidance.

---

## Related Documentation

| Document | What It Covers |
|----------|----------------|
| [installation.md](docs/installation.md) | Full requirements, manual deployment, bottle/Gryphline setup, launch options |
| [technical.md](docs/technical.md) | Architecture deep dive: Rosetta fixes, anti-cheat port, graphics pipeline |
| [graphics-performance.md](docs/graphics-performance.md) | Backend selection (D3DMetal/DXMT/DXVK), optional GPTK4 upgrade |
| [performance.md](docs/performance.md) | Hardware specs, real-world FPS, thermal behavior |
| [14-performance-on-16gb-macs.md](docs/14-performance-on-16gb-macs.md) | Measured behavior on 16 GB Macs, memory-pressure freeze |
| [troubleshooting.md](docs/troubleshooting.md) | Common failures and fixes |
| [notproton.md](docs/notproton.md) | Running through Steam with NotProton |

---

## Quick Troubleshooting

| Symptom | Quick Fix |
|---------|-----------|
| `"CrossOver_Endfield_Patch is damaged"` | Re-run `./scripts/swap-into-crossover.sh` to re-seal the bundle |
| ACE "driver error 13" | Verify you launched the **patched** app, not stock CrossOver |
| Old launcher opens stock CrossOver | Delete stubs under `~/Applications/CrossOver/…`, re-create from patched app |
| Black/white screen after game update | Game likely reset to DirectX 12; select **Launch with DirectX 11** |
| DLSS shows black scene | Use TAAU or FSR3 on stock DXMT 0.80; DLSS needs the DXMT NGX fix |
| Launcher window closes immediately | Start `Launcher.exe` via the `wine` command (see installation.md §5) |

For full troubleshooting coverage, see [docs/troubleshooting.md](docs/troubleshooting.md).

---

## License & Ethics

- **Project tooling, scripts, documentation, patcher UI:** [GNU GPL-3.0-or-later](LICENSE)
- **Patches (`patches/`):** Modifications to Wine, remain **LGPL-2.1-or-later**
- **Source does not include** Wine, CrossOver, Apple's GPTK, or the game. Obtain each from its own source under its own license.

> **Scope:** This is compatibility work (same category as Valve's Proton on Linux). Own the game; no in-game advantage, no modified game logic, no DRM circumvention. See the repository README and [LICENSE](LICENSE) for full details.

---

## Next Steps

1. Follow **Option 1** (Patcher.app) or **Option 2** (manual scripts) above.
2. Once the game launches, tune graphics settings per [docs/graphics-performance.md](docs/graphics-performance.md).
3. If something goes wrong, check [docs/troubleshooting.md](docs/troubleshooting.md) and capture logs with `scripts/01-capture-failure.sh` before opening an issue.

Contributions to build scripts, packaging, and testing on more chips/macOS versions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).
