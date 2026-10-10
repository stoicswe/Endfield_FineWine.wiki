# Endfield_FineWine — Overview

> **Run Arknights: Endfield on Apple Silicon macOS through a custom-patched CrossOver Wine.**

This project provides the compatibility patches, build scripts, and deployment tooling needed to run **Arknights: Endfield** on Apple Silicon Macs (M-series) via CrossOver. It is the first known working setup that gets the game past the VMProtect/TenProtect protector, the **ACE (Anti-Cheat Expert)** anti-cheat, and rendering — delivering a near-native macOS gaming experience.

---

## What This Project Is

| ✅ **This Project Provides** | ❌ **This Project Does NOT Provide** |
|---|---|
| Patches to CrossOver's Wine (LGPL) | CrossOver itself — you must own a licensed copy |
| Build scripts for the patched Wine | Apple's Game Porting Toolkit (GPTK) — download separately |
| Deployment scripts (`swap-into-crossover.sh`) | The game — install via the Gryphline launcher |
| A GUI patcher app (`FineWine Patcher.app`) | Any in-game advantage, modified game logic, or DRM circumvention |
| Bottle creation & launch helpers | Affiliation with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple |

> **Scope & Ethics:** This is compatibility work (the same category as Valve's Proton on Linux). Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours. See [LICENSE](../LICENSE).

---

## Quick Navigation

| Goal | Start Here |
|---|---|
| **Get the game running** | [Installation Guide](installation.md) |
| **Understand performance expectations** | [Performance & Hardware Specs](performance.md) |
| **Fix a problem** | [Troubleshooting](troubleshooting.md) |
| **Learn how it works under the hood** | [Technical Architecture](technical.md) |
| **Use the GUI patcher** | [FineWine Patcher.app](../patcher-app/README.md) |
| **Modding / EFMI / XXMI** | [Mod Injection Research](../mod-injection/README.md) |

---

## Current Status (2026-09-23)

| Component | Status | Notes |
|---|---|---|
| **VMProtect / TenProtect ("tpshell")** | ✅ Working | Two novel Rosetta 2 signal-handling fixes |
| **ACE Anti-Cheat** | ✅ Working | 17 `ntoskrnl.exe` backports + int3 dispatcher spoof + QPC timing |
| **Graphics (DX11 → Metal via DXMT)** | ✅ Working | 120 FPS on M4 Pro (Max settings, GPTK4) |
| **Graphics (Vulkan → MoltenVK)** | ⚠️ Experimental | Needs MoltenVK 1.4.2+; pipeline cache issues |
| **Graphics (DX12 → D3DMetal)** | ❌ Broken | `vkd3d` cannot compile game's DXIL/SM6 shaders |
| **Mod Support (EFMI/3DMigoto)** | 🔬 Research Phase | Chain-loading via `proxy_d3d11` — see [mod-injection](../mod-injection/README.md) |

> **Verified on:** Apple M4 Pro (12-core, 24 GB), macOS 27.0, CrossOver 26.3 — **120 FPS on Max settings** using **DXMT + `-force-d3d11`** with **GPTK4 (highly recommended)**, ~8–12 GB RAM.
>
> ⚠️ **MacBook Air is OFF-LIMITS** (no active cooling). Expect ~90 °C thermals; performance is CPU + RAM bound, not GPU.

---

## How It Works (High Level)

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal translation)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```javascript

### The Two Novel Discoveries

1. **Rosetta faults on multi-byte NOPs (`0F 1F`)** — VMProtect emits these pervasively; Rosetta 2 incorrectly raises `EXC_BAD_INSTRUCTION`. Fixed by decoding instruction length and advancing `RIP`.
2. **Rosetta mis-classifies `mov reg, cr3`** — ACE's kernel driver reads `CR3` as an anti-VM probe. Rosetta delivers an invalid-opcode fault instead of `#GP`; fixed by detecting privileged instructions and delivering `EXCEPTION_PRIV_INSTRUCTION` (matching Linux behavior).

### The Anti-Cheat Port (from Linux `dw-proton`)

- **17 `ntoskrnl.exe` kernel backports** — guarded mutexes, process/thread metadata, token/security, bug-check callbacks, memory tracking
- **`KiUser*Dispatcher` int3 spoof** — defeats tpshell's dispatcher hook detection
- **`NtDelayExecution` via QPC** — high-resolution timing loops avoid anti-cheat timeouts

### Surgical Module Swap

Only **3 Wine modules** are swapped into CrossOver; everything else (graphics, audio, fonts, TLS) stays stock CodeWeavers:

| Module | Contains |
|---|---|
| `lib/wine/x86_64-unix/ntdll.so` | Rosetta signal fixes + QPC timing |
| `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 NT kernel backports |

Dynamic linker `LC_RPATH` (`@loader_path/../../../lib64`) is injected into `ntdll.so` so CrossOver's `cxcompatdb.so` (which loads `libgnutls` → D3DMetal) initializes correctly.

---

## Requirements at a Glance

| Requirement | Details |
|---|---|
| **Hardware** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically (licensed, from [codeweavers.com](https://www.codeweavers.com/crossover)) |
| **Toolchain** | Xcode CLT (`xcode-select --install`) + Homebrew ([brew.sh](https://brew.sh)) |
| **Disk / Time** | ~5 GB for build tree; ~10 min build on 10-core M4 |
| **GPTK4** | **Highly recommended** — 120 FPS, ~50% RAM reduction |

---

## Quick Start (TL;DR)

### Option A: FineWine Patcher.app (Easiest)

1. Download the latest **FineWine Patcher.app** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Mount the *"Evaluation environment for Windows games …"* DMG from Apple (for GPTK4)
3. Run the patcher — it creates `/Applications/CrossOver_Endfield_Patch.app`
4. Open the patched app, create the bottle, install the Gryphline launcher, launch with **DirectX 11**

### Option B: Command Line (Full Control)

```bash

# 1. Clone & build

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all          # builds patched Wine (~10 min on M4)

# 2. Deploy into CrossOver

./scripts/swap-into-crossover.sh     # creates /Applications/CrossOver_Endfield_Patch.app

# 3. Create bottle & install game

./scripts/create-bottle.sh           # "Arknights Endfield" bottle (Win11, D3DMetal+DLSS+MSync)

# → Install Gryphline launcher into the bottle via CrossOver GUI

# 4. Launch

open /Applications/CrossOver_Endfield_Patch.app

# In launcher: dropdown next to Start → "Launch with DirectX 11" (adds -force-d3d11)

```html

> **Critical:** Do **NOT** enable NVIDIA DLSS in-game — it causes a black screen under DXMT. Use **TAAU** or **AMD FSR3**.

---

## Documentation Map

### User Guides

| Document | Description |
|---|---|
| [Installation](installation.md) | Complete requirements, build, deploy, bottle creation, game install, launch, debug logging |
| [Performance](performance.md) | Per-chip FPS targets, thermal behavior, swap pressure, optimization tips |
| [Troubleshooting](troubleshooting.md) | Common failures: damaged bundle, white screen, error 1114, ACE driver error 13, Vulkan issues |
| [16 GB Macs](14-performance-on-16gb-macs.md) | Measured memory/CPU/GPU behavior, memory-pressure freeze, settings that play well |

### Technical Deep Dives

| Document | Description |
|---|---|
| [Technical Architecture](technical.md) | Rosetta fixes, anti-cheat port, module swap, graphics pipeline, full subsystem references |
| [Graphics & GPTK](graphics-performance.md) | Backend comparison (D3DMetal/DXMT/DXVK), GPTK4 install, why DXMT + `-force-d3d11` wins |
| [Working Solution](project-information/13-working-solution.md) | The complete story: two Rosetta fixes, full patch set, deploy, graphics/rpath lessons |

### Engineering History (Research Phase)

| Document | Description |
|---|---|
| [Milestone 1 Results](project-information/10-milestone-1-results.md) | The actual failure signature captured on stock CrossOver (protector loop) |
| [Stage 1 Protector Fault](project-information/12-stage1-protector-fault.md) | Root cause analysis: Rosetta rejects plain NOP; the fix |
| [Linux vs macOS](project-information/11-linux-vs-macos-comparison.md) | Why dw-proton patches are necessary-but-not-sufficient on macOS |
| [dw-proton ACE Patches](project-information/02-dwproton-ace-patches.md) | Patch-level inventory: exact files, functions, code shape |
| [CrossOver Wine Architecture](project-information/03-crossover-wine-architecture.md) | `win32on64`, Rosetta 2, bundle layout, arm64 transition |
| [Building CrossOver Wine](project-information/04-building-crossover-wine.md) | Toolchain, dependencies, configure flags, 64-bit-only build path |
| [Swapping into CrossOver](project-information/05-swapping-into-crossover.md) | CXPatcher mechanism, code-signing, SIP, quarantine, verified recipe |
| [Rosetta & Windows Spoofing](project-information/07-rosetta-and-windows-spoofing.md) | Rosetta detection surface, `HideWineExports`, OS version spoofing |

### Modding Research

| Document | Description |
|---|---|
| [Mod Injection Overview](../mod-injection/README.md) | XXMI/EFMI loading, dw-proton relevance, experiment plan |
| [Load Ordering & Chaining](../mod-injection/07-load-ordering-and-chaining.md) | How `proxy_d3d11` forces "mod first, CrossOver mapping second" |
| [Patcher Integration Plan](../mod-injection/08-patcher-integration-plan.md) | Implemented: optional mod-chain step in script + app (flags/env vars) |

---

## License Summary

| Component | License |
|---|---|
| **Scripts (`scripts/`) & Documentation (`docs/`, README)** | [MIT](../LICENSE) |
| **Patches (`patches/`)** | **LGPL-2.1-or-later** (modifications to Wine) — see [patches/README.md](../patches/README.md) |
| **Built Artifacts (Patcher.app)** | Bundles patched Wine modules (LGPL-2.1-or-later) + MoltenVK (Apache-2.0) — see [patcher-app/README.md](../patcher-app/README.md) |

---

## Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — Linux ACE/Endfield patches (stage 2)
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** & **[Wine](https://www.winehq.org/)** — Foundation
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — Vulkan-on-Metal (Apache-2.0)
- **WineHQ Bug 45083** reporters — Prior art on Rosetta VMProtect problem

---

## Contributing

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs worth reporting to **CodeWeavers** (reference Bug 45083). PRs to improve build/deploy scripts, packaging (CXPatcher-style overlay), and testing on more chips/macOS versions are welcome — see [CONTRIBUTING.md](../CONTRIBUTING.md).

---

## Support & Community

- **Issues:** [GitHub Issues](https://github.com/stoicswe/Endfield_FineWine/issues)
- **Discussions:** [GitHub Discussions](https://github.com/stoicswe/Endfield_FineWine/discussions)
- **Wiki:** This documentation (auto-generated from `docs/` via CI)

---

> **Last updated:** 2026-09-23 | **CrossOver:** 26.3 | **macOS:** 27.0 / 26.5 | **Tested hardware:** M4 Pro, M3, base M4 (16 GB)
