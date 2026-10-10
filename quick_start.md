# Quick Start — Endfield_FineWine

**Arknights: Endfield** now runs on Apple Silicon Macs through a custom-patched CrossOver Wine. This page gets you from zero to the game's login screen in the fewest steps possible. Choose the path that fits your comfort level:

| Path | Effort | Best for |
|---|---|---|
| **Patcher.app** (recommended) | 5 minutes | Most users — one-click, no terminal needed |
| **Manual build** | 30–60 minutes | Auditors, tinkerers, CI/reproducible setups |

> [!WARNING]
> **These patches are provided as-is.** They allow Endfield's anti-cheat (ACE) to operate on macOS the way it does on Windows, but you choose to use this tool and take on the associated risks. This is compatibility work in the same category as Valve's Proton on Linux — no in-game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE)). Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## Prerequisites (both paths)

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M-series). **Intel is not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required (x86_64 Wine runs under translation):<br>`softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **The game** | A licensed copy of **Arknights: Endfield** (install via the Gryphline launcher) |
| **Disk / time** | ~5 GB for the build tree; ~10 min build on a 10-core M4 (longer on fewer cores) |

> [!NOTE]
> **Apple Game Porting Toolkit v4 (GPTK4) is highly recommended.** The 120 FPS benchmark and ~50% RAM reduction (~8–12 GB) were achieved with the GPTK4 patch installed. Running without GPTK4 can cause severe stuttering, lower framerates, and shader translation bottlenecks. See [graphics-performance.md](graphics-performance.md) for installation.

---

## Path 1 — Using the Patcher.app (recommended)

The **FineWine Patcher.app** does the Wine build, module swap, code-signing, and GPTK4 integration with a single click — no terminal required.

### Step 1 — Download the latest patcher

Get the latest release from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

### Step 2 — (Optional) Mount the GPTK4 evaluation DMG

If you want the performance benefits of GPTK4, mount the *"Evaluation environment for Windows games …"* DMG from [developer.apple.com/games/game-porting-toolkit](https://developer.apple.com/games/game-porting-toolkit/) **before** running the patcher. The patcher reads it and installs GPTK4/D3DMetal into the copy it creates — it is **never bundled or redistributed**, only read from the copy you supply.

### Step 3 — Run the patcher

1. Open `FineWine Patcher.app`
2. Point it at your CrossOver 26.3 install
3. Let it build, swap the patched modules, and re-seal the bundle
4. When finished, launch **`CrossOver_Endfield_Patch.app`** (not the stock `CrossOver`)

### Step 4 — Create the bottle and install the game

1. In the patched CrossOver, create a **Windows 11 64-bit** bottle named `Arknights Endfield`
2. Set **Graphics → D3DMetal**, **DLSS → on**, **MSync → on** (or run `./scripts/create-bottle.sh`)
3. Install the Gryphline launcher into the bottle: **Arknights Endfield → Install Application into Bottle**
4. Log in and let the launcher download the game

### Step 5 — Launch the game

1. In the bottle, double-click **GRYPHLINK**
2. Use the **dropdown next to the Start button → "Launch with DirectX 11"**
3. Play!

> [!TIP]
> The plain **Start** button uses the game's default renderer (Vulkan/DX12), which does not render under CrossOver 26.3. Always use **"Launch with DirectX 11"** or add the `-force-d3d11` flag.

---

## Path 2 — Manual Build and Installation

For those who want to audit every step or run in a CI environment.

### Step 1 — Clone and build the patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # deps → fetch → patch → configure → build
```

Or step by step if something needs attention:

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # git apply all 24 patches
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64` (Rosetta host)
./scripts/build-wine.sh build      # make -j
```

### Step 2 — Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh     # → /Applications/CrossOver_Endfield_Patch.app
```

This copies `CrossOver.app`, swaps in the 3 patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`), re-seals the bundle with an ad-hoc signature, and verifies it.

### Step 3 — Create the bottle

```bash
./scripts/create-bottle.sh           # "Arknights Endfield": Win11 64-bit, D3DMetal + DLSS + MSync
```

Then install the Gryphline launcher into it via CrossOver's GUI (**Install Application into Bottle**) or:

```bash
/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<version>.exe
```

### Step 4 — Run the game

```bash
open /Applications/CrossOver_Endfield_Patch.app   # NOT the stock CrossOver app
```

Then in the patched CrossOver: select the **Arknights Endfield** bottle → double-click **GRYPHLINK** → **"Launch with DirectX 11"**.

Alternatively, launch `Endfield.exe` directly:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```

Or use the helper script:

```bash
./scripts/launch-endfield.sh
```

---

## Launch options and graphics settings

| Setting | Value | Why |
|---|---|---|
| **CrossOver backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) | Best performance path |
| **Launch flag** | `-force-d3d11` | Game defaults to Vulkan/DX12, which don't render |
| **Upscaling** | **TAAU** or **AMD FSR3** | ⚠️ **Do NOT enable NVIDIA DLSS** — it causes a black screen under DXMT |
| **MSync** | on | Already configured by `create-bottle.sh` |

> [!IMPORTANT]
> **⚠️ Do NOT enable NVIDIA DLSS** in the graphics settings — it causes a black screen under DXMT. Use **TAAU** or **AMD FSR3** for upscaling.

---

## Expected performance

Tested on an Apple **M4 Pro** (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.3 — **120 FPS on Max settings** using **DXMT + `-force-d3d11`** with **GPTK4 (highly recommended)**, ~8–12 GB RAM.

| Mac Tier | Configuration | Expected FPS |
|---|---|---|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | Max Settings, DXMT + `-force-d3d11` + GPTK4 | **~120 FPS** |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale, D3DMetal | ~60 FPS |
| Base M1 / M2 / M3 / M4 (16 GB) | Medium / Low, DXMT + `-force-d3d11` + GPTK4 | ~45–60 FPS |
| MacBook Air (any chip) | ❌ **Not recommended** — no active cooling | — |

> [!WARNING]
> **MacBook Air is OFF-LIMITS** (no active cooling). Expect ~90 °C thermals; performance is CPU + RAM bound, not GPU. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required for this workload.

See **[docs/performance.md](docs/performance.md)** for the full breakdown: per-chip FPS targets, thermal behaviour, swap pressure, and optimisation tips.

---

## Troubleshooting quick fixes

| Problem | Fix |
|---|---|
| **"CrossOver_Endfield_Patch is damaged and can't be opened"** | Click **Cancel** (not *Move to Trash*), then re-run `./scripts/swap-into-crossover.sh` to re-seal. Details: [troubleshooting.md](troubleshooting.md) |
| **White / blank screen** | The game reset its renderer to Vulkan/DX12. Re-select **"Launch with DirectX 11"** in the launcher dropdown, or add `-force-d3d11`. Do **not** overwrite CrossOver's `d3d11/d3d12/dxgi.dll` — that breaks `unityplayer.dll` init (error 1114). |
| **ACE "driver error 13" comes back** | The patched `ntdll.so`/`ntoskrnl.exe` aren't loading; verify the swap paths and that you launched the *patched* app (`CrossOver_Endfield_Patch`). |
| **Start programs from the CrossOver window**, not from per-program app stubs in `~/Applications/CrossOver/` — those stubs' signatures don't verify. |
| **GRYPHLINK isn't listed in the bottle** | Re-register shortcuts: `/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/cxmenu --bottle "Arknights Endfield" --install` |
| **Freeze with sound still playing on a 16 GB Mac** | Memory-pressure freeze — force-quit, free memory, relaunch. See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) |

For deeper engineering detail, follow the links into the research docs. To capture logs for a bug report, see [Debug logging](installation.md#debug-logging) in [installation.md](installation.md).

---

## Where to go next

| Doc | What it covers |
|---|---|
| **[installation.md](installation.md)** | Full requirements, manual (auditable) deployment, bottle/Gryphline setup, and launch options |
| **[graphics-performance.md](graphics-performance.md)** | Graphics backends, the optional GPTK4 upgrade, and upscaling guidance |
| **[troubleshooting.md](troubleshooting.md)** | Common failures and fixes |
| **[performance.md](performance.md)** | Hardware specs, real-world performance, thermal behaviour |
| **[technical.md](technical.md)** | Under-the-hood architecture: Rosetta 2 bug fixes, ACE port, graphics translation |
| **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** | Measured behaviour on 16 GB Macs, the memory-pressure freeze, settings that play well |

---

## Technical architecture (under the hood)

Curious about how this works without cluttering up the setup guide? **[technical.md](technical.md)** covers:

- **Two novel Rosetta 2 CPU bug fixes:** skipping multi-byte `0F 1F` NOP exception loops and fixing privileged `mov cr3` opcode classification in `signal_x86_64.c`.
- **dw-proton anti-cheat port:** 17 `ntoskrnl.exe` kernel backports, `KiUser*Dispatcher` int3 spoofer, and high-resolution QPC timing loops.
- **Surgical module swap & dynamic linking:** why only 3 Wine modules are swapped and how `@loader_path/../../../lib64` rpath is injected so D3DMetal can load.
- **Graphics translation mechanics:** DXMT (`-force-d3d11`) → Metal pipeline delivering 120fps at max settings with ~50% less RAM than D3DMetal.

Complete subsystem research and milestone reports are in [docs/](docs/).

---

## License

- **Scripts (`scripts/`) and documentation (`docs/`, README):** [MIT](LICENSE).
- **Patches (`patches/`):** modifications to **Wine**, so **LGPL-2.1-or-later** (Wine's license) — MIT cannot relicense them. The `stage2-dwproton/` patches originate from the **dw-proton (Dawn Winery)** project and retain their upstream authors' rights. See [patches/README.md](patches/README.md).
- This repo's **source** does not include Wine, CrossOver, Apple's GPTK, or the game. Built artifacts bundle the patched Wine modules (**LGPL-2.1-or-later**) and MoltenVK (**Apache-2.0**) — see [patcher-app/README.md](patcher-app/README.md) for the corresponding-source offer. Get CrossOver, GPTK and the game from their own sources, under their own licenses.