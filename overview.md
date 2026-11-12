# Endfield_FineWine — Arknights: Endfield on Apple Silicon

> **Run Arknights: Endfield on an Apple Silicon Mac through a custom-patched CrossOver Wine.**  
> This project provides the compatibility patches, build scripts, and documentation needed to bring Arknights: Endfield to a near-native macOS gaming experience.

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

**Project website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)  
**Releases:** [GitHub Releases](https://github.com/stoicswe/Endfield_FineWine/releases)

---

## ⚠️ Important Notice

These patches for CrossOver are provided **as-is**. While the patches allow the Endfield anti-cheat to operate on macOS like it does on Windows, **it is your choice to use this tool, and you therefore take on the risks associated with that.**

Running the game in an unsupported configuration may violate its Terms of Service. This project is **not affiliated** with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## What This Is

Endfield_FineWine is a set of **patches to CrossOver's (LGPL) Wine**, plus **scripts and documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.

### What it does

- Patches CrossOver's Wine so Arknights: Endfield's **VMProtect/TenProtect armor** and **ACE anti-cheat** run correctly on Apple Silicon under Rosetta 2.
- Enables rendering through Apple's **D3DMetal** / **DXMT** translation layers.
- Provides build scripts, a patcher GUI, bottle creation helpers, and launch scripts.

### What it does **not** do

- ❌ Does **not** bypass anti-cheat.
- ❌ Does **not** modify game logic or provide in-game advantages.
- ❌ Does **not** circumvent DRM.
- ❌ Does **not** include CrossOver, Wine, GPTK4, or the game files.

> **Scope & ethics:** This is compatibility work in the same category as Valve's Proton on Linux. You must own the game and CrossOver. See [LICENSE](LICENSE) for full terms.

---

## Hardware Requirements & Real-World Performance

| Requirement | Detail |
|-------------|--------|
| **Mac** | Apple Silicon (M-series). **Intel is not supported.** |
| **macOS** | 15 (Sequoia) or newer — tested on macOS 27.0 and 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4 |

### Tested Performance

Tested on an Apple **M4 Pro** (MacBook Pro, 12-core CPU, 24 GB RAM), macOS 27.0, CrossOver 26.2/26.3:

- **~120 FPS on Max settings** using **DXMT + `-force-d3d11`**
- ~8–12 GB RAM usage
- Expect ~90 °C thermals on actively cooled machines
- Performance is **CPU + RAM bound**, not GPU bound

> [!WARNING]
> **MacBook Air is OFF-LIMITS.** MacBook Airs have no active cooling fans. Sustained CPU translation under Rosetta 2 causes severe thermal throttling, stuttering, and freezes. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.

> [!IMPORTANT]
> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation. GPTK4 only changes the separate D3DMetal path and is optional when using `CX_GRAPHICS_BACKEND=dxmt`.

> [!NOTE]
> **DLSS on DXMT:** CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug that causes a black screen in Endfield. Use **TAAU** or **AMD FSR3** with that build. DXMT with the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX.

See **[docs/performance.md](docs/performance.md)** for the full breakdown: per-chip FPS targets, thermal behavior, swap pressure, and optimization tips.

---

## Quick Start

### Option 1: Using the Patcher.app (Recommended)

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

1. **Create Patched Copy…** — produces the patched CrossOver on its own (with a progress window).
2. **Automated Setup…** — does the whole fresh install:
  - Creates the patched CrossOver copy
  - Optionally installs Apple's GPTK4 / D3DMetal 4 (you supply the DMG; it is never bundled)
  - Asks you to download the Gryphline installer
  - Lets you review bottle settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync by default)
  - Creates the bottle in the patched app and starts the installer

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver. Delete launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

Once the game is installed, start it from the Gryphline launcher with **Launch with DirectX 11**. See [docs/installation.md](docs/installation.md#5-run-the-game) for details.

### Option 2: Manual Build and Installation

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# 1. Build the patched Wine

./scripts/build-wine.sh all

# 2. Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh

# 3. Create the bottle

./scripts/create-bottle.sh

# 4. Run the patched app (NOT the stock CrossOver app)

open /Applications/CrossOver_Endfield_Patch.app
```text

Full requirements, manual deployment, bottle/Gryphline setup, and launch options: **[docs/installation.md](docs/installation.md)**.

---

## How It Works (Technical Overview)

Arknights: Endfield was previously rated *"Installs, Will Not Run"* on macOS because it was blocked by three independent layers:

1. **VMProtect / TenProtect ("tpshell") protector layer** (`EndfieldBase.dll`)
2. **ACE (Anti-Cheat Expert) Anti-Cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, and kernel driver `ACE-BASE.sys`)
3. **Graphics translation pipeline** (Unity IL2CPP rendering via D3DMetal / DirectX 11)

The solution combines **two novel Rosetta 2 signal handling fixes**, a port of the Linux **dw-proton** anti-cheat patches, dynamic linker `LC_RPATH` corrections, and surgical module replacement into CrossOver.

### The Two Rosetta 2 Fixes

Both reside in `dlls/ntdll/unix/signal_x86_64.c` (Wine's x86_64 Unix signal handler):

| Fix | Problem | Solution |
|-----|---------|----------|
| **Multi-byte NOP skip** | VMProtect emits `0F 1F` NOPs; Rosetta 2 erroneously raises illegal-instruction faults on them, causing an infinite SEH loop | Decode the instruction length and advance `RIP` past the NOP |
| **Privileged instruction classification** | ACE's driver reads `mov rbx, cr3`; Rosetta generates an invalid-opcode fault instead of `#GP`, so Wine reported the wrong exception code and ACE aborted with "driver error 13" | Inspect the faulting opcode with `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION` |

### The Anti-Cheat Port

Ported from Linux **[dw-proton / Dawn Winery](https://dawn.wine/)**:

- **17 `ntoskrnl.exe` kernel backports** — guarded mutex primitives, process/session metadata, token & security functions, bug check callbacks, memory & thread tracking
- **`KiUser*Dispatcher` int3 spoof** (`kernel32.dll`) — defeats tpshell dispatcher hooking
- **`NtDelayExecution` QPC timing** (`ntdll.so`) — high-resolution timing loops for ACE timing checks

### Surgical Module Swap

Instead of replacing the entire CrossOver app, only **three core modules** are swapped:

| Module | Location | Responsibility |
|--------|----------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

An `LC_RPATH` (`@loader_path/../../../lib64`) is injected into `ntdll.so` so D3DMetal can load correctly.

### Graphics Pipeline

```python
Endfield Engine (DirectX 11, via -force-d3d11)
       │
       ▼
DXMT (D3D11-to-Metal translation layer)
       │
       ▼
Metal Framework / Apple Silicon GPU
```yaml

**Recommended configuration:** DXMT backend + `-force-d3d11` launch flag. GPTK4 is optional and upgrades the separate D3DMetal backend.

See **[docs/technical.md](docs/technical.md)** for the full architectural deep dive.

---

## License

| Component | License | Notes |
|-----------|---------|-------|
| Original tooling, scripts, documentation, patcher UI | **GNU GPL-3.0-or-later** | See [LICENSE](LICENSE) |
| Patches (`patches/`) | **LGPL-2.1-or-later** | Modifications to Wine; retain Wine's license |
| `stage2-dwproton/` patches | Upstream authors' rights | Originate from dw-proton (Dawn Winery) |
| MoltenVK (bundled in patcher app) | **Apache-2.0** | See [patcher-app/README.md](patcher-app/README.md) |

This repo's **source** does not include Wine, CrossOver, Apple's GPTK, or the game. Built artifacts bundle patched Wine modules (LGPL-2.1-or-later) and MoltenVK (Apache-2.0). Get CrossOver, GPTK, and the game from their own sources, under their own licenses.

---

## Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — the Linux ACE/Endfield patches that stage 2 ports.
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and the **[Wine](https://www.winehq.org/)** project — the foundation this builds on.
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal.
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — the Vulkan-on-Metal layer (Apache-2.0).
- **WineHQ Bug 45083** reporters — prior art that framed the Rosetta VMProtect problem.

---

## Contributing

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs and are worth reporting to **CodeWeavers** (with Bug 45083 as reference). PRs to improve the build/deploy scripts, packaging, and testing on more chips/macOS versions are welcome.

See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

---

## Related Documentation

| Document | Description |
|----------|-------------|
| [installation.md](docs/installation.md) | Full requirements, building, deploying, bottle creation, and running the game |
| [performance.md](docs/performance.md) | Hardware specs, FPS targets, thermal behavior, and optimization tips |
| [technical.md](docs/technical.md) | Deep dive into Rosetta
