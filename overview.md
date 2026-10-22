# Endfield_FineWine — Overview

**Run Arknights: Endfield on Apple Silicon macOS through a custom-patched CrossOver Wine.**

> **Status:** ✅ Working — verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 with 16 GB (playable, memory-limited).

---

## Project Badges

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

---

## ⚠️ Important Notices

### Risk Warning

These patches for CrossOver are provided **as-is**. While the patches allow the Endfield anti-cheat to operate on macOS like it does on Windows, **it is your choice to use this tool and you therefore take on the risks associated with that.**

### Scope & Ethics

- **What this is:** a set of **patches** to CrossOver's (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them.
- **What this is NOT:** this repository does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.
- **Compatibility work only:** same category as Valve's Proton on Linux — no in-game advantage, no modified game logic, no DRM circumvention.
- **Terms of Service:** running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE)).
- **Not affiliated** with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## What This Project Does

Arknights: Endfield was previously rated **"Installs, Will Not Run"** on macOS by CodeWeavers, and the community consensus was that CrossOver + Endfield was impossible. This repository is the **first known working setup**, plus the full engineering write-up of how it was found.

The game was blocked by three independent layers:

| Blocker | Component | What the project does |
|---|---|---|
| **Protector layer** | VMProtect / TenProtect ("tpshell") in `EndfieldBase.dll` | Two novel Rosetta 2 signal-handling fixes that skip multi-byte `0F 1F` NOP faults and correctly classify privileged `mov cr3` instructions |
| **Anti-cheat** | ACE (Anti-Cheat Expert) — `ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys` | Port of Linux dw-proton patches: 17 `ntoskrnl.exe` kernel backports, `KiUser*Dispatcher` int3 spoof, and QPC timing loops |
| **Graphics** | Unity IL2CPP rendering via DirectX/Vulkan | Surgical module swap into CrossOver; DXMT (`-force-d3d11`) or D3DMetal backend for Metal translation |

This project does **NOT** bypass anti-cheat. It adjusts the CrossOver environment so Endfield's ACE services can run uninterrupted.

---

## Hardware Requirements & Real-World Performance

### Tested Configuration

| Component | Specification |
|---|---|
| **Mac** | Apple Silicon (M-series) — **Intel is not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Build tools** | Xcode CLT (`xcode-select --install`) + Homebrew ([brew.sh](https://brew.sh)) |
| **Disk / time** | ~5 GB for the build tree; ~10–60 min build time depending on hardware |

### Measured Performance (M4 Pro, macOS 27.0, CrossOver 26.2/26.3)

> **Optimal setup:** DXMT (`CX_GRAPHICS_BACKEND=dxmt`) + `-force-d3d11` + TAAU

| Mac Tier | Configuration | Expected FPS |
|---|---|---|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | Max Settings, DXMT + `-force-d3d11` + TAAU | **~120 FPS** (occasional minor stutters) |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale, D3DMetal | ~60 FPS |
| Base M3 (8-core, 24 GB) | Custom; DXMT or D3DMetal — cap 60 FPS, 1080p-class | ~45–60 FPS (GPU-bound above ~1440p) |
| Base M1 / M2 / M3 / M4 (16 GB) | Medium / Low, DXMT + `-force-d3d11` + TAAU | ~45–60 FPS |
| **MacBook Air (any chip)** | ❌ **Not recommended** | — |

> [!WARNING]
> **MacBook Air is OFF-LIMITS.** MacBook Airs have no active cooling fans. Sustained CPU translation under Rosetta 2 generates intense, continuous heat, causing severe thermal-throttling, stuttering, freezes, and stalls very quickly. An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.

### Graphics Backend Notes

- **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation and does not load D3DMetal. GPTK4 only changes the separate D3DMetal path; keep it optional when using `CX_GRAPHICS_BACKEND=dxmt`.
- **DLSS on DXMT:** CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug that causes a black screen in Endfield. Use **TAAU** or **AMD FSR3** with that build. DXMT with the fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) can run DLSS upscaling through MetalFX. FineWine 1.2.3 does not ship that DXMT fix.

> See **[docs/performance.md](docs/performance.md)** for the full breakdown: per-chip FPS targets, thermal behaviour, swap pressure, and optimisation tips.

---

## Quick Start

The easiest way to get started is with the **FineWine Patcher.app**, available from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver. Delete launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

### Using the Patcher.app

1. Download the latest available release patcher from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. Open **FineWine Patcher.app**.
3. Choose one of two setup paths:
   - **Create Patched Copy…** — produces the patched CrossOver on its own (with a progress window).
   - **Automated Setup…** — does the whole fresh install from the CrossOver selected on the main page: it creates the patched copy, optionally installs Apple's GPTK4 / D3DMetal 4 (with a link to Apple's download page — it is never bundled), asks you to download the Gryphline installer, lets you review the bottle settings (Windows 11 64-bit, D3DMetal, MetalFX/DLSS, MSync by default), creates the bottle in the patched app, and starts the installer.
4. The patcher can also install **Apple's GPTK4 / D3DMetal** if you mount the *"Evaluation environment for Windows games …"* DMG first — it is never bundled or redistributed, only read from the copy you supply.
5. Once the game is installed, start it with `scripts/launch-endfield.sh` (or the `wine` command in [docs/installation.md](docs/installation.md#5-run-the-game)); the Gryphline launcher is only needed to install and update the game.

---

## Manual Installation (Overview)

If you prefer to build and deploy manually, the process has three main stages. Full details are in **[docs/installation.md](docs/installation.md)**.

### 1. Build the Patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # deps → fetch → patch → configure → build
```

Or step by step:

```bash
./scripts/build-wine.sh deps       # Homebrew dependencies
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # apply all patches
./scripts/build-wine.sh configure  # 64-bit-only, under arch -x86_64
./scripts/build-wine.sh build      # make -j
```

### 2. Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```

This copies `/Applications/CrossOver.app`, swaps in the patched modules, re-seals the bundle with an ad-hoc signature, verifies it, and moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

### 3. Create the Bottle and Install the Game

```bash
./scripts/create-bottle.sh           # "Arknights Endfield": Win11 64-bit, D3DMetal + DLSS + MSync
```

Then install the Gryphline launcher into the bottle via CrossOver's GUI, download the game, and launch with:

```bash
./scripts/launch-endfield.sh
```

---

## Technical Architecture (Summary)

For the full deep dive, see **[docs/technical.md](docs/technical.md)**.

### The Two Novel Rosetta 2 Fixes

Both reside in `dlls/ntdll/unix/signal_x86_64.c` (Wine's x86_64 Unix signal handler):

1. **Multi-byte NOP skip (`0F 1F`):** VMProtect emits hundreds of thousands of multi-byte `0F 1F` NOPs. Rosetta 2 erroneously raises an illegal-instruction fault on some forms, causing an infinite SEH recursive fault loop. The fix decodes the instruction length and advances `RIP` past it.
2. **Privileged instruction classification (`mov cr3`):** ACE's driver reads `CR3` as an anti-VM probe. Rosetta 2 generates an invalid-opcode fault instead of a General Protection Fault. Wine translated this to `EXCEPTION_ILLEGAL_INSTRUCTION` instead of `EXCEPTION_PRIV_INSTRUCTION`, causing ACE to abort with "driver error 13". The fix inspects the faulting opcode and delivers the correct exception code.

### The Anti-Cheat Port (from Linux dw-proton)

- **17 `ntoskrnl.exe` kernel backports:** guarded mutex primitives, process/session metadata, token & security functions, bug check callbacks, memory & thread tracking.
- **`KiUser*Dispatcher` int3 spoof (`kernel32.dll`):** satisfies tpshell's dispatcher hooks without exposing real dispatcher addresses.
- **`NtDelayExecution` via QPC timing (`ntdll.so`):** replaces relative