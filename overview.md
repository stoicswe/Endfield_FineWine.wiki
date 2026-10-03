# Endfield_FineWine Wiki — Home

## Welcome to the Endfield_FineWine Project

**Arknights: Endfield** runs on Apple Silicon macOS under a custom-patched CrossOver Wine — past the VMProtect/TenProtect protector, past the **ACE (Anti-Cheat Expert)** anti-cheat, rendering through Apple's **D3DMetal**, into the login screen and gameplay.

> **Status (2026-09-23): ✅ working.** Verified on an Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), on M3 / macOS 26.5, and on a base M4 with 16 GB (playable, memory-limited — see [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)).

---

## What This Project Achieves

This repository provides the **first known working setup** for running Arknights: Endfield on Apple Silicon macOS through CrossOver Wine, along with the full engineering write-up of how it was found.

**Key accomplishments:**
- ✅ **VMProtect/TenProtect "tpshell" protector** (`EndfieldBase.dll`) — bypassed via Rosetta 2 NOP-skip fix
- ✅ **ACE anti-cheat fully passes** — `ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys`; no more driver-error-13
- ✅ **Unity engine** (`unityplayer.dll`, `GameAssembly.dll`) loads and initializes
- ✅ **Graphics via Apple D3DMetal** — rendering through Apple's D3DMetal to the login screen
- ✅ **Login screen renders** — the game is playable to the point of account login

> **CodeWeavers rated Endfield "Installs, Will Not Run"** and the community consensus was that CrossOver + Endfield was impossible; this repository is the first known working setup.

---

## Project Information

| Field | Details |
|------|---------|
| **Name** | Endfield_FineWine |
| **Description** | Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases). |
| **Engine** | Unity 2021.3.34f5, IL2CPP (not Unreal Engine 5 as initially assumed) |
| **Anti-Cheat** | ACE (Anti-Cheat Expert), a rebrand of TenProtect ("TP") |
| **Graphics** | Apple D3DMetal (DirectX → Metal translation) |
| **Compatibility** | CrossOver 26.3 on Apple Silicon (M-series) |

---

## Hardware Specs & Real-World Performance

**Tested on an Apple M4 Pro** (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3 — ~**60 FPS on Medium** at 100% render scale.

⚠️ **MacBook Air is OFF-LIMITS** (no active cooling). Expect ~90 °C thermals and a fully maxed CPU on any Mac; performance is CPU + RAM bound, not GPU.

> See **[docs/performance.md](docs/performance.md)** for the full breakdown: per-chip FPS targets, thermal behaviour, swap pressure, and optimisation tips.

### Performance Tiers

| Mac Tier | Recommended Settings | Expected FPS |
|----------|---------------------|-------------|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | Medium, 100% render scale | ~60 FPS |
| Base M1 / M2 / M3 / M4 (16 GB) | Low / Very Low | 30–45 FPS |
| MacBook Air (any chip) | ❌ **Not recommended** | — |

---

## Quick Start

### Using the Patcher.app

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

The patcher can also install **Apple's GPTK4 / D3DMetal** if you mount the *"Evaluation environment for Windows games …"* DMG first — it is never bundled or redistributed, only read from the copy you supply.

### Manual Build and Installation

#### Dependencies

| Category | Requirement |
|----------|-------------|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4 |

#### Cloning and Building Locally

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # 1. build the patched Wine (deps -> fetch -> patch -> configure -> build)

./scripts/swap-into-crossover.sh     # 2. deploy into a copy of CrossOver -> /Applications/CrossOver_Endfield_Patch.app

./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

# …then install the Gryphline launcher into it via CrossOver's GUI

open /Applications/CrossOver_Endfield_Patch.app   # 4. run the game — NOT the stock CrossOver app

# in the launcher: dropdown next to Start -> "Launch with DirectX 11"

# (the plain Start button uses the game's default Vulkan renderer:

# experimental, see docs/graphics-performance.md)

```text

Full requirements, a manual (auditable) deployment, the bottle/Gryphline setup, and launch options: **[docs/installation.md](docs/installation.md)**.

---

## Technical Architecture (Under The Hood)

Curious about how this works under the hood without cluttering up the setup guide? Read **[docs/technical.md](docs/technical.md)** for the full architectural deep dive, including:

- **Two novel Rosetta 2 CPU bug fixes:** skipping multi-byte `0F 1F` NOP exception loops and fixing privileged `mov cr3` opcode classification in `signal_x86_64.c`.
- **dw-proton anti-cheat port:** 17 `ntoskrnl.exe` kernel backports, `KiUser*Dispatcher` int3 spoofer, and high-resolution QPC timing loops.
- **Surgical module swap & dynamic linking:** why only 3 Wine modules are swapped and how `@loader_path/../../../lib64` rpath is injected so D3DMetal can load.
- **Graphics translation mechanics:** Direct DirectX 11 → Metal pipeline vs broken DX12/Vulkan paths.
- Complete subsystem research and milestone reports in [docs/](docs/).

---

## License

- **Scripts (`scripts/`) and documentation (`docs/`, README):** [MIT](LICENSE).
- **Patches (`patches/`):** these are modifications to **Wine**, so they are **LGPL-2.1-or-later** (Wine's license) — MIT cannot relicense them. The `stage2-dwproton/` patches originate from the **dw-proton (Dawn Winery)** project and retain their upstream authors' rights. See [patches/README.md](patches/README.md).
- This repo's **source** does not include Wine, CrossOver, Apple's GPTK, or the game. Built artifacts (e.g. `FineWine Patcher.app`) bundle the patched Wine modules (**LGPL-2.1-or-later**) and MoltenVK (**Apache-2.0**) — see [patcher-app/README.md](patcher-app/README.md) for the corresponding-source offer. Get CrossOver, GPTK and the game from their own sources, under their own licenses.

---

## Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — the Linux ACE/Endfield patches that stage 2 ports.
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and the **[Wine](https://www.winehq.org/)** project — the foundation this builds on.
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal.
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — the Vulkan-on-Metal layer (Apache-2.0); bundled patched in the patcher app.
- **WineHQ Bug 45083** reporters — the prior art that framed the Rosetta VMProtect problem.

## Contributing / upstreaming

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs and are worth reporting to **CodeWeavers** (with Bug 45083 as reference). PRs to improve the build/deploy scripts, packaging (e.g. a CXPatcher-style overlay), and testing on more chips/macOS versions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

---

## Documentation Structure

The wiki is organized into the following major sections:

### User Guides (start here)

| Doc | What it covers |
|-----|----------------|
| [installation.md](installation.md) | Full requirements, building the patched Wine, deploying it into CrossOver (scripted + manual), creating the bottle, installing the game, running it, debug logging. |
| [graphics-performance.md](graphics-performance.md) | The DirectX-11 rule, backend selection (D3DMetal/DXMT/DXVK), and the optional GPTK4 upgrade. |
| [troubleshooting.md](troubleshooting.md) | Common failures and fixes (damaged bundle, white screen, error 1114, …). |
| [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) | Measured memory/CPU/GPU behaviour on a 16 GB M4, the memory-pressure freeze, settings that play well. |

### How It Works — The Solution

| Doc | What it covers |
|-----|----------------|
| [13-working-solution.md](13-working-solution.md) | ✅ **Start here.** The two Rosetta fixes, the full patch set, the deploy, and the graphics/rpath lessons learned after it worked. |
| [10-milestone-1-results.md](10-milestone-1-results.md) | The real failure signature captured on stock CrossOver (the stage-1 protector loop) — the observation everything else was gated on. |
| [11-linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md) | The Linux-vs-macOS log comparison: why the dw-proton patches were necessary-but-not-sufficient, and the macOS-specific stage-1 fault. |
| [12-stage1-protector-fault.md](12-stage1-protector-fault.md) | The stage-1 `EndfieldBase.dll` fault: hypotheses, experiments, root cause (Rosetta rejects a plain NOP). ✅ solved. |

### Subsystem Research — Engineering Reference

| Doc | What it covers |
|-----|----------------|
| [01-ace-anticheat-and-endfield.md](01-ace-anticheat-and-endfield.md) | What ACE is, how Endfield ships it, and what makes it launch under Wine. |
| [02-dwproton-ace-patches.md](02-dwproton-ace-patches.md) | Patch-level inventory of the dw-proton fix: exact files, functions, code shape. |
| [03-crossover-wine-architecture.md](03-crossover-wine-architecture.md) | CrossOver's Wine on macOS: `win32on64`, Rosetta 2, the arm64 transition, bundle layout. |
| [04-building-crossover-wine.md](04-building-crossover-wine.md) | Toolchain, dependencies, `./configure` flags, building CrossOver's Wine from source. |
| [05-swapping-into-crossover.md](05-swapping-into-crossover.md) | Getting a custom Wine into `CrossOver.app`: CXPatcher's mechanism, swapping, code-signing, SIP, quarantine. |
| [06-graphics-and-gptk.md](06-graphics-and-gptk.md) | GPTK4 / D3DMetal / DXMT / DXVK, Endfield's engine and renderers, backend keys. |
| [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md) | Rosetta 2's detection surface and every Wine-hiding / OS-spoofing lever. |

### Project History — Research Phase

| Doc | What it covers |
|-----|----------------|
| [00-EXECUTIVE-SUMMARY.md](00-EXECUTIVE-SUMMARY.md) | The pre-work summary: the blocker, the Linux fix, the macOS obstacles, the go/no-go framework. ⚠️ Superseded — e.g. it says Unreal Engine 5; the engine is **Unity IL2CPP**. |
| [08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md) | The ranked risk register and the contradictions between sources (top risks since resolved). |
| [09-implementation-roadmap.md](09-implementation-roadmap.md) | The ordered, de-risking milestone plan with concrete commands (milestones 0–1 done; see 10/13 for the rest). |

### Reference

- [references.md](references.md) — consolidated, deduplicated source list.
- The other components (not in `docs/`, each with its own README): **[patches/](../patches/README.md)** — the Wine patch inventory + licensing (LGPL, dw-proton provenance) · **[scripts/](../scripts/README.md)** — the build/swap/bottle/launch/capture scripts · **[patcher-app/](../patcher-app/README.md)** — the FineWine Patcher.app GUI (SwiftPM) · **[.github/workflows/](../.github)** — Wine CI builds, nightly, and the wiki generator.

---

## Research Sub-Packages

| Sub-package | What it covers |
|-------------|----------------|
| [../mod-injection/](../mod-injection/README.md) | ⭐ **Modding research (2026-09-20):** how XXMI Launcher / EFMI loads mods, whether dwproton has patches for it (no), Wine's builtin-vs-native DLL loading and the upstream Wine 11.6 fix, CrossOver's four D3D11 backends, and a documentation-only experiment plan for getting EFMI working in the `Arknights Endfield` bottle. |

---

## Conventions Used in These Docs

- **Confidence** is tagged inline as `[confidence: high/medium/
