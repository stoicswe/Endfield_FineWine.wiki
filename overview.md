```markdown

# Endfield_FineWine — Overview

> **Arknights: Endfield** runs on Apple Silicon macOS under a custom-patched CrossOver Wine — past the VMProtect/TenProtect protector, past the **ACE (Anti-Cheat Expert)** anti-cheat, rendering through Apple's **D3DMetal**, into the login screen and gameplay.

This wiki is the full engineering write-up of how that was achieved, plus the user-facing guides for getting it running. The project was universally considered impossible — CodeWeavers rated Endfield *"Installs, Will Not Run"* and the community consensus was that CrossOver + Endfield could not work. This repository is the first known working setup.

---

## What this project is

A set of **patches to CrossOver's (LGPL) Wine**, plus **scripts** and **documentation** to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.

The patches originate from the **dw-proton** project (Dawn Winery), which made Endfield launch on Linux, and add a **macOS-specific Rosetta 2 fix** that none of the existing Linux solutions address. The result is a near-native macOS gaming experience for Endfield, with graphics translated through Apple's D3DMetal backend.

> **Scope & ethics:** Own the game. This is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## Quick start

### Using the Patcher.app

The easiest path: grab the latest release patcher from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases). It handles the entire build, swap, and bottle setup without any developer tools.

### Manual build (requires Xcode CLT, Homebrew, and CrossOver 26.2)

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # 1. build the patched Wine (~20–60 min)
./scripts/swap-into-crossover.sh     # 2. deploy into CrossOver_Endfield_Patch.app
./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle

open /Applications/CrossOver_Endfield_Patch.app   # 4. run the game
```text

**Critical launch detail:** In the Gryphline launcher, use the **dropdown next to the Start button → "Launch with DirectX 11"**. The plain Start button uses the game's default Vulkan renderer, which white-screens under CrossOver 26.2.

Full requirements, a manual (auditable) deployment, the bottle/Gryphline setup, and launch options: **[Installation & setup](installation.md)**.

---

## Requirements

| | |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.2**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4 |

---

## How it works — the solution at a glance

The project overcame **two distinct failure stages** that blocked Endfield on macOS:

### Stage 1 — The protector fault (macOS-specific, now solved)

Endfield's VMProtect/TenProtect "tpshell" anti-tamper layer (`EndfieldBase.dll`) triggered an **exception-handling loop** under Rosetta 2: a plain `0F 1F` multi-byte NOP instruction — emitted pervasively by the protector — caused Rosetta to raise an illegal-instruction fault that Wine's unwind handler mishandled, leading to a **collided-unwind stack overflow** (273× `c0000005`). The fix adds a `0F 1F` NOP-skip case to CrossOver's `handle_cet_nop`, alongside a privileged-instruction classification fix for `mov cr3` under Rosetta.

> **This is a general CrossOver-on-Apple-Silicon bug** (cf. WineHQ Bug 45083) affecting any VMProtect/TenProtect title, and is worth upstreaming to CodeWeavers.

### Stage 2 — The ACE anti-cheat (ported from dw-proton)

Once the protector runs, ACE's anti-cheat still needs:
- The **int3-stub `KiUser*Dispatcher` spoof** (defeats ACE's environment probe)
- **17 `ntoskrnl.exe` em-backports** (implements kernel APIs ACE calls)
- **`NtDelayExecution` via QPC** (timing-sensitive reimplementation)

**Result:** Endfield reaches the login screen, rendering through Apple's D3DMetal via DirectX 11.

---

## Documentation structure

### User guides — start here to get the game running

| Doc | What it covers |
|---|---|
| [Installation & setup](installation.md) | Full requirements, building the patched Wine, deploying into CrossOver, creating the bottle, installing the game, running it, debug logging |
| [Graphics & performance](graphics-performance.md) | The DirectX-11 rule, backend selection (D3DMetal/DXMT/DXVK), and the optional GPTK4 upgrade |
| [Troubleshooting](troubleshooting.md) | Common failures and fixes (damaged bundle, white screen, error 1114, …) |
| [Performance on 16 GB Macs](14-performance-on-16gb-macs.md) | Measured memory/CPU/GPU behaviour, the memory-pressure freeze, settings that play well |

### How it works — the solution

| Doc | What it covers |
|---|---|
| [The working solution](13-working-solution.md) | ✅ **Start here for the engineering story.** The two Rosetta fixes, the full patch set, the deploy, and the graphics/rpath lessons learned |
| [Milestone 1 results](10-milestone-1-results.md) | The real failure signature captured on stock CrossOver (the stage-1 protector loop) |
| [Linux vs. macOS comparison](11-linux-vs-macos-comparison.md) | Why the dw-proton patches were necessary-but-not-sufficient, and the macOS-specific stage-1 fault |
| [Stage 1 protector fault](12-stage1-protector-fault.md) | The `EndfieldBase.dll` fault: hypotheses, experiments, root cause (Rosetta rejects a plain NOP) |

### Subsystem research — engineering reference

| Doc | What it covers |
|---|---|
| [ACE Anti-Cheat & Endfield](01-ace-anticheat-and-endfield.md) | What ACE is, how Endfield ships it, and what makes it launch under Wine |
| [The dw-proton ACE patches](02-dwproton-ace-patches.md) | Patch-level inventory: exact files, functions, code shape |
| [CrossOver Wine architecture](03-crossover-wine-architecture.md) | `win32on64`, Rosetta 2, the arm64 transition, bundle layout |
| [Building CrossOver's Wine](04-building-crossover-wine.md) | Toolchain, dependencies, `./configure` flags, building from source |
| [Swapping into CrossOver](05-swapping-into-crossover.md) | CXPatcher's mechanism, swapping, code-signing, SIP, quarantine |
| [Graphics & GPTK](06-graphics-and-gptk.md) | GPTK4 / D3DMetal / DXMT / DXVK, Endfield's engine and renderers, backend keys |
| [Rosetta & Windows spoofing](07-rosetta-and-windows-spoofing.md) | Rosetta 2's detection surface and every Wine-hiding / OS-spoofing lever |

### Project history — research-phase archive

| Doc | What it covers |
|---|---|
| [Executive Summary](00-EXECUTIVE-SUMMARY.md) | The pre-work summary: the blocker, the Linux fix, the macOS obstacles, the go/no-go framework |
| [Risks, unknowns, contradictions](08-risks-unknowns-open-questions.md) | The ranked risk register and source contradictions |
| [Implementation roadmap](09-implementation-roadmap.md) | The ordered, de-risking milestone plan |

### Reference

- [References](references.md) — consolidated, deduplicated source list
- [patches/](../patches/README.md) — the Wine patch inventory + licensing (LGPL, dw-proton provenance)
- [scripts/](../scripts/README.md) — the build/swap/bottle/launch/capture scripts
- [patcher-app/](../patcher-app/README.md) — the FineWine Patcher.app GUI (SwiftPM)

---

## Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — the Linux ACE/Endfield patches that stage 2 ports
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and the **[Wine](https://www.winehq.org/)** project — the foundation this builds on
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal
- **WineHQ Bug 45083** reporters — the prior art that framed the Rosetta VMProtect problem

---

## Contributing / upstreaming

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs and are worth reporting to **CodeWeavers** (with Bug 45083 as reference). PRs to improve the build/deploy scripts, packaging (e.g. a CXPatcher-style overlay), and testing on more chips/macOS versions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

---

## License

- **Scripts (`scripts/`) and documentation (`docs/`, README):** [MIT](LICENSE).
- **Patches (`patches/`):** modifications to **Wine**, so they are **LGPL-2.1-or-later** (Wine's license) — MIT cannot relicense them. The `stage2-dwproton/` patches originate from the **dw-proton (Dawn Winery)** project and retain their upstream authors' rights. See [patches/README.md](patches/README.md).
- This repo **does not distribute** Wine, CrossOver, Apple's GPTK, MoltenVK, or the game. Get each from its source, under its own license.
```text
