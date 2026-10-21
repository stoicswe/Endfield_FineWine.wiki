# Endfield_FineWine — Overview

> **Arknights: Endfield** runs on Apple Silicon macOS through a **custom-patched CrossOver Wine**. This project provides the compatibility edits needed to bring Arknights: Endfield to a near-native macOS gaming experience — past the VMProtect/TenProtect protector armor, past the **ACE anti-cheat**, and rendering through Apple's D3DMetal.

⚠️ These patches for CrossOver are provided as-is. While the patches do allow for the Endfield anti-cheat to operate on macOS like it does on Windows, it is your choice to use this tool and you therefore take on the risks associated with that.

---

## What This Project Is

This repository provides a set of **patches to CrossOver's Wine**, plus **scripts and documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.

### Key Facts

| Aspect | Detail |
|---|---|
| **Project Goal** | Run Arknights: Endfield on Apple Silicon Macs via custom-patched CrossOver Wine |
| **Anti-Cheat Approach** | Adjusts CrossOver's environment to let Endfield's ACE anti-cheat run uninterruptedly — **does NOT bypass anti-cheat** |
| **Graphics Translation** | Optimizes DX11/Vulkan → Apple's D3DMetal pipeline |
| **CodeWeavers Rating** | Originally rated *"Installs, Will Not Run"* — this repo is the first known working setup |
| **Tested Hardware** | Apple M4 Pro (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3 |
| **Performance** | **120 FPS on Max settings** using DXMT + `-force-d3d11` |

### Scope & Ethics

> **What this is:** a set of patches to CrossOver's (LGPL) Wine, plus scripts and documentation to build and deploy them. It does not contain or redistribute CrossOver, Wine, Apple's GPTK, or the game — you bring your own licensed copies of each.
>
> **Scope & ethics:** own the game; this is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE)). Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## Quick Start

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install
> the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates
> with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the
> stock app keeps opening the **stock** CrossOver. Delete launchers the stock app created
> (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

### Using the Patcher.app

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

**Create Patched Copy…** produces the patched CrossOver on its own (with a progress window).
**Automated Setup…** does the whole fresh install from the CrossOver selected on the main page: it
creates the patched copy, optionally installs **Apple's GPTK4 / D3DMetal 4** (with a link to
Apple's download page — it is never bundled), asks you to download the Gryphline installer, lets
you review the bottle settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync by default),
creates the bottle in the patched app and starts the installer.

Once the game is installed, start it with `scripts/launch-endfield.sh` (or the `wine` command in [docs/installation.md](docs/installation.md#5-run-the-game)); the Gryphline launcher is only needed to install and update the game.

### Manual Build and Installation

#### Dependencies

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | required: `softwareupdate --install-rota --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores |

#### Cloning and Building Locally

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # 1. build the patched Wine (deps -> fetch -> patch -> configure -> build)

./scripts/swap-into-crossover.sh     # 2. deploy into a copy of CrossOver -> /Applications/CrossOver_Endfield_Patch.app

./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

# …then install the Gryphline launcher into it via CrossOver's GUI

open /Applications/CrossOver_Endfield_Patch.app   # 4. run the game — NOT the stock CrossOver app

# Set bottle backend to DXMT (CX_GRAPHICS_BACKEND=dxmt)

# in the launcher: dropdown next to Start -> "Launch with DirectX 11"

# or add -force-d3d11 flag. Stock DXMT: use TAAU or FSR3.

# DLSS needs the DXMT NGX fix; see the compatibility note above.

```text

Full requirements, a manual (auditable) deployment, the bottle/Gryphline setup, and launch options: **[docs/installation.md](docs/installation.md)**.

---

## Technical Architecture (Under The Hood)

Curious about how this works under the hood without cluttering up the setup guide? Read **[docs/technical.md](docs/technical.md)** for the full architectural deep dive, including:

- **Two novel Rosetta 2 CPU bug fixes:** skipping multi-byte `0F 1F` NOP exception loops and fixing privileged `mov cr3` opcode classification in `signal_x86_64.c`.
- **dw-proton anti-cheat port:** 17 `ntoskrnl.exe` kernel backports, `KiUser*Dispatcher` int3 spoofer, and high-resolution QPC timing loops. A further `ace-core/` set adds the 7 new `ntoskrnl.exe` imports the late-2026 `ACE-CORE*.sys` driver requests, calls `DriverInit` with kernel return-address bits so ACE-CORE's entry check passes, and ships an `lsass.exe` stub.
- **Surgical module swap & dynamic linking:** why only 3 Wine modules are swapped and how `@loader_path/../../../lib64` rpath is injected so D3DMetal can load.
- **Graphics translation mechanics:** DXMT (`-force-d3d11`) is its own D3D11→Metal path; GPTK4/D3DMetal changes do not alter DXMT rendering.
- Complete subsystem research and milestone reports in [docs/](docs/).

---

## Hardware Specs & Real-World Performance

Tested on an Apple **M4 Pro** (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3 — **120 FPS on Max settings** using **DXMT + `-force-d3d11`**, ~8–12 GB RAM. ⚠️ **MacBook Air is OFF-LIMITS** (no active cooling). Expect ~90 °C thermals; performance is CPU + RAM bound, not GPU.

> [!IMPORTANT]
> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only changes the separate D3DMetal path; keep it optional when using `CX_GRAPHICS_BACKEND=dxmt`.
>
> **DLSS on DXMT depends on the installed DXMT build.** CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug that causes a black screen in Endfield; use **TAAU** or **AMD FSR3** with that build. DXMT with the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX. FineWine 1.2.3 does not ship that DXMT fix. See [DLSS compatibility](docs/technical.md#dlss-under-dxmt-stock-and-patched-builds).

➜ See **[docs/performance.md](docs/performance.md)** for the full breakdown: per-chip FPS targets, thermal behaviour, swap pressure, and optimisation tips.

---

## Graphics Backend Options

### Recommended Configuration

| Setting | Value |
|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) — highly recommended |
| **Upscaling** | TAAU or AMD FSR3 on stock DXMT; DLSS via MetalFX with the NGX fix |
| **Mods (EFMI)** | ✅ Loads and works |

### Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | Recommended. Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXMT** | *(no flag)* | ⚠️ 2D only | ❌ N/A | N/A | Black/grey screen — no 3D rendering without flag |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter, EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` — white screen |

### Vulkan Mode

Vulkan renders through MoltenVK (Vulkan → Metal). The patched app bundles a patched MoltenVK, so **Vulkan works out of the box**. Key issues:

- **Black screen after swapchain recreation** — fixed by MoltenVK 1.4.2+
- **Bushes/grass render as odd polygons** — stale pipeline cache. Delete `vulkan_pso_cache.bin`:
  ```bash
  rm "$HOME/Library/Application Support/CrossOver/Bottles/Arknights Endfield/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"
```python
- **Pipeline compile failures** — push descriptor sets exceed Metal's 16-slot limit

See [graphics-performance.md](graphics-performance.md#the-vulkan-renderer) for details.

---

## Installing GPTK4 (Optional)

> **Apple's GPTK is evaluation-only software — download it yourself; you may not redistribute it**, so this repo cannot bundle it. See [patcher-app/README.md](patcher-app/README.md) for the corresponding-source offer.

### Steps

1. Download from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/) → search "Game Porting Toolkit" → sign in with Apple ID
2. Mount the `.dmg` (it appears under `/Volumes/…`)
3. Apply to your **patched** CrossOver copy:
   ```bash
   GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

### Caveats

- **GPTK4 wants macOS 27 (beta)** + Metal 4. On macOS 26, stay on the bundled D3DMetal 3.0.
- On macOS 27, GPTK4 upgrades D3DMetal 3.0 → 4.0b2 ("Evaluation environment for Windows games 4.0 beta 2") and runs Endfield at 120 FPS with ~50% less RAM.
- **DXMT does not load GPTK4** — it uses its own D3D11→Metal path. GPTK4 only affects the separate D3DMetal backend.

---

## License

| Component | License |
|---|---|
| Scripts (`scripts/`) and documentation (`docs/`, README) | [MIT](LICENSE) |
| Patches (`patches/`) | **LGPL-2.1-or-later** (Wine's license) — MIT cannot relicense them |
| Built artifacts (e.g. `FineWine Patcher.app`) | Patched Wine modules (**LGPL-2.1-or-later**) + MoltenVK (**Apache-2.0**) |

The `stage2-dwproton/` patches originate from the **dw-proton (Dawn Winery)** project and retain their upstream authors' rights. See [patches/README.md](patches/README.md).

---

## Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — the Linux ACE/Endfield patches that stage 2 ports.
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and the **[Wine](https://www.winehq.org/)** project — the foundation this builds on.
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal.
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — the Vulkan-on-Metal layer (Apache-2.0); bundled patched in the patcher
