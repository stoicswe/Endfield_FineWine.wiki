# FineWine — Gaming Compatibility on Apple Silicon (ARM)

![fine_wine_ui](./docs/images/fine_wine_ui.png)

## Page: Engineering Reference — crossover_wine_architecture

**Project**: FineWine  
**Section**: Engineering Reference  
**Last Updated**: 2026-12-17  
**Status**: Active development

---

## 1. Overview

FineWine is a compatibility layer that enables running Windows games on Apple Silicon Macs. The project consists of two main components:

| Component | Description |
|-----------|-------------|
| **FineWine (standalone)** | A menu bar app with its own Wine runtime. Runs many Windows games without needing CrossOver or Rosetta 2. |
| **FineWine Patcher** | Patches a copy of CrossOver 26.3 to run Arknights: Endfield with its ACE anti-cheat. Supports Endfield only. |

**Project website**: [endfield-finewine.web.app](https://endfield-finewine.web.app)

> [!WARNING]
> Both are provided as-is. Neither bypasses anti-cheat: they change the Wine environment so that the game's own anti-cheat services run uninterrupted. Using them is your choice and the risk is yours.

> **Scope & ethics**: own the game; this is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running a game in an unsupported configuration may violate its Terms of Service. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple. The repository does not contain or redistribute CrossOver, Apple's Game Porting Toolkit, or any game.

### Key Features

- **FineWine standalone**: No CrossOver needed, runs many games, macOS 26+, no Rosetta 2
- **FineWine Patcher**: Patches CrossOver 26.3 for Endfield ACE anti-cheat, macOS 15+
- **Graphics backends**: D3DMetal, DXMT, DXVK, MoltenVK, KosmicKrisp
- **Anti-cheat support**: ACE (Anti-Cheat Expert) with Rosetta 2 signal fixes
- **Performance**: Up to 120 FPS on M4 Pro with Max settings (DXMT + `-force-d3d11`)

---

## 2. FineWine (standalone)

### 2.1 What It Is

A menu bar app that manages Wine prefixes, runs programs installed in them, and creates a Mac app for each one. Its Wine runtime is built from this repository.

### 2.2 Architecture Components

| Component | Description |
|-----------|-------------|
| **Wine 12 (native ARM64)** | The Windows layer itself, with FineWine's own patches |
| **FEX** | Runs x64 and 32-bit Windows code on Apple Silicon (no Rosetta 2) |
| **DXMT** | Direct3D 10/11 on Metal |
| **KosmicKrisp or MoltenVK** | Vulkan on Metal (KosmicKrisp is the default for new prefixes on macOS 26) |
| **vkd3d or vkd3d-proton** | Direct3D 12 on Vulkan |
| **WineD3D, DXVK or mtld3d** | Direct3D 9 and older |

### 2.3 Supported Games

Tested games include:
- Arknights: Endfield
- Control Resonant
- Zenless Zone Zero
- Genshin Impact
- Cities: Skylines II
- Minecraft
- Roblox

### 2.4 Quick Start

1. Download the newest **FineWine** zip from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases), unzip it and move `FineWine.app` to `/Applications`.
2. Open it. FineWine lives in the menu bar; its main window opens from there.
3. Click **Add New** (**+**) in the window's toolbar and choose **New Prefix**. Give it a name, and keep **FineWine Defaults** or pick one of your own profiles.
4. Right-click the prefix, choose **Run Installer…** and select the game's Windows installer.
5. Start a program from the list or from the menu bar. **Make Shortcut App** puts it in `~/Applications/FineWine` for Finder, Launchpad and the Dock.

> [!NOTE]
> 32-bit Windows programs run too: installers and ordinary programs have been tried, 32-bit games much less so.

---

## 3. FineWine Patcher

### 3.1 What It Is

An app that turns a copy of **CrossOver 26.3** into a patched build that runs Arknights: Endfield. Your original CrossOver is never changed.

### 3.2 Supported Games

Arknights: Endfield only. For other games, use [FineWine (standalone)](#2-finewine-standalone).

### 3.3 Quick Start

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**.

1. Install [CrossOver 26.3](https://www.codeweavers.com/crossover) (licensed) and Rosetta 2:
   ```bash
   softwareupdate --install-rosetta --agree-to-license
```bash
2. Download the newest **FineWine Patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases) and open it.
3. Choose **Automated Setup…**. It:
  - creates the patched copy, `/Applications/CrossOver_Endfield_Patch.app`;
  - optionally installs Apple's GPTK4 / D3DMetal 4 from a copy you download yourself;
  - asks for the Gryphline installer, creates the bottle in the patched app and starts the installer.

   **Create Patched Copy…** does only the first of these.
4. Start the game from the Gryphline launcher in the **patched app** with **Launch with DirectX 11** ([docs/installation.md](docs/installation.md#5-run-the-game)).

### 3.4 Building from Shell

```bash
./scripts/build-wine.sh all          # 1. build the patched Wine
./scripts/swap-into-crossover.sh     # 2. deploy into a copy of CrossOver
./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle, then install the launcher into it
open /Applications/CrossOver_Endfield_Patch.app   # 4. run the game from the patched app
```bash

### 3.5 Bottle Setup

| Setting | Default | Effect |
|---------|---------|--------|
| `BACKEND` | `d3dmetal` | `d3dmetal`, `dxmt`, `dxvk` or `wined3d` |
| `MSYNC` | `1` | `0` turns MSync off |
| `METAL_HUD` | `0` | `1` turns on Metal Performance HUD |
| `MAX_FPS` | unset | Sets `D3DM_MAX_FPS` (a D3DMetal frame cap), e.g. `60` |

### 3.6 Graphics Backends

| Backend | Translates | Notes |
|---------|------------|-------|
| **D3DMetal** | DirectX 11/12 → Metal | DLSS upscaling served by MetalFX. GPTK updates replace this backend's D3DMetal payload. |
| **DXMT** | DirectX 11 → Metal | DLSS upscaling through MetalFX only with the NGX resource-parameter fix. |
| **DXVK** | DirectX 10/11 → Vulkan → MoltenVK | Fallback; an extra hop, no DLSS. |

---

## 4. Performance

### 4.1 Frame Rate Targets by Mac Tier

| Mac tier | Configuration | Expected FPS |
|----------|---------------|--------------|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | **Max settings**, DXMT + `-force-d3d11` + TAAU | **~120 FPS** (occasional minor stutters) |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale, D3DMetal | ~60 FPS |
| **M3 (base, 8-core)**, 14" MBP, 24 GB | Custom; D3DMetal or DXMT, **cap at 60 FPS**, 1080p-class | ~45–60 FPS (GPU-bound above ~1440p) |
| Base M1 / M2 / M3 / M4 (16 GB) | Medium / Low, DXMT + `-force-d3d11` + TAAU | ~45–60 FPS |
| MacBook Air (any chip) | **Not recommended** | — |

> [!WARNING]
> **CrossOver 26.3's bundled DXMT 0.80 needs an NGX fix for DLSS.** Use **TAAU** or **AMD FSR3** on that build.

### 4.2 Performance Notes

- **DXMT + `-force-d3d11`** is the recommended path for best performance
- **GPTK4 upgrades the separate D3DMetal backend.** DXMT doesn't use it.
- **Memory is the limit, not the GPU** on 16 GB Macs
- **Close background apps** before playing to reduce swap pressure
- **MacBook Air is not recommended** due to thermal throttling

### 4.3 Measured Performance

See detailed measurements in:
- [performance.md](performance.md) — FPS targets per chip, thermals, swap pressure and tuning
- [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) — measured behaviour on a 16 GB Mac
- [22-performance.md](project-information/22-performance.md) — the FineWine runtime's measurements

---

## 5. Documentation

### 5.1 Main Entry Points

| For | Read |
|-----|------|
| Patched CrossOver: setup and problems | [installation.md](docs/installation.md), [troubleshooting.md](docs/troubleshooting.md), [graphics-performance.md](docs/graphics-performance.md) |
| Patched CrossOver: how it works | [technical.md](docs/technical.md) — the two Rosetta 2 fixes, the anti-cheat port, the module swap, the graphics paths, DLSS |
| Steam with NotProton | [notproton.md](docs/notproton.md) |
| FineWine standalone | [finewine-app/README.md](finewine-app/README.md) |
| Using another Wine build in FineWine | [finewine-runtime-format.md](docs/finewine-runtime-format.md) |
| Patches and scripts | [patches/README.md](patches/README.md), [scripts/README.md](scripts/README.md) |
| Engineering write-ups, in the order the work was done | [project-information/](project-information/README.md) |

### 5.2 Documentation Index

Start at the **[documentation index](docs/README.md)**. Main entry points organized by topic:

#### For Patched CrossOver

| Topic | Document |
|-------|----------|
| Setup and problems | installation.md, troubleshooting.md, graphics-performance.md |
| Graphics and performance | graphics-performance.md |
| Performance targets | performance.md, 14-performance-on-16gb-macs.md |
| NotProton integration | notproton.md |

#### For FineWine Standalone

| Topic | Document |
|-------|----------|
| App: prefixes, settings, graphics backends | finewine-app/README.md |
| Runtime format | finewine-runtime-format.md |
| Steam bridge | runtime-extras/steam-bridge/README.md |

#### Engineering Write-ups

| Topic | Document |
|-------|----------|
| Project information index | project-information/README.md |
| Engineering notes (00–57) | project-information/ |
| Research notes | research/Windows_ARM_Translations.md |

---

## 6. How It Works — Technical Architecture

### 6.1 The Two-Stage Model

The project follows a two-stage model where Stage 1 must be cleared before Stage 2:

```bash
STAGE 1 — Protector fault (tpshell / EndfieldBase.dll)
           └─ Fixed by: Rosetta 2 signal fixes (0F 1F NOP skip + privileged instruction handling)
STAGE 2 — ACE init (ntoskrnl em-backports + module swap)
           └─ Fixed by: dw-proton patches (em-backports, int3 spoof, QPC timing)
```bash

### 6.2 Stage 1: Rosetta 2 Signal Fixes

Two novel Rosetta 2 bug fixes are critical:

#### Fix 1: Multi-byte NOP (`0F 1F`) Handling

- **Problem**: VMProtect emits multi-byte `0F 1F` NOPs by the hundreds of thousands. Under Rosetta 2, some forms raise an illegal-instruction fault, causing an endless recursive fault loop ("collided unwind") and stack overflow.
- **Fix**: On an illegal-instruction fault at a `0F 1F /0` NOP, decode the instruction length (prefixes, ModRM, SIB, displacement) and move `RIP` past it.
- **Result**: The VMProtect-protected code runs without crashing.

#### Fix 2: Privileged Instruction (`mov reg, cr3`) Handling

- **Problem**: The ACE kernel driver reads the `CR3` control register (`mov rbx, cr3`) as an anti-VM probe. Under Rosetta 2 this raises an *invalid opcode* fault instead of the expected General Protection Fault, so Wine delivers `EXCEPTION_ILLEGAL_INSTRUCTION` and ACE aborts with "driver error 13".
- **Fix**: In the illegal-instruction path, check the faulting instruction with Wine's `is_privileged_instr()`. If it's privileged, deliver `EXCEPTION_PRIV_INSTRUCTION`, as on Linux.
- **Result**: ACE's anti-VM check passes.

### 6.3 Stage 2: ACE Anti-Cheat Port

The project ports Linux `dw-proton` anti-cheat patches to CrossOver 26.3:

| Patch Category | Description |
|----------------|-------------|
| **NToskrnl em-backports** | 17 routines implementing missing NT kernel exports (guarded mutex primitives, process metadata, token and security functions, bug-check
