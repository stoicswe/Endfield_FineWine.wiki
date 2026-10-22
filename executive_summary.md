# Executive Summary — Endfield_FineWine

> **Project History section** · [Project README](../README.md) · [Installation Guide](installation.md) · [Technical Architecture](technical.md) · [Troubleshooting](troubleshooting.md)

**Endfield_FineWine** is a compatibility project that brings **Arknights: Endfield** to Apple Silicon macOS through a custom-patched **CrossOver Wine** build. It solves the three independent blockers that previously made the game impossible on macOS: the VMProtect/TenProtect protector layer, the ACE (Anti-Cheat Expert) anti-cheat system, and the DirectX-to-Metal graphics translation pipeline.

> [!IMPORTANT]
> This project provides **patches and scripts only**. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game. You must bring your own licensed copies of each.

---

## Project Overview

| Property | Value |
|---|---|
| **Name** | Endfield_FineWine |
| **Game** | Arknights: Endfield (Gryphline / Tencent) |
| **Platform** | Apple Silicon macOS (M-series) |
| **Compatibility Layer** | CrossOver Wine 26.3 (Wine 11.0 ABI) |
| **Architecture** | x86_64 Wine under Rosetta 2 |
| **Current Status** | ✅ Working — login screen and gameplay reachable |
| **License** | Scripts & docs: MIT · Patches: LGPL-2.1-or-later |

### What This Is

A set of **patches to CrossOver's Wine**, plus **scripts and documentation** to build, deploy, and run them. The patches:

1. Fix two **Rosetta 2 signal-handling bugs** that crashed the VMProtect/TenProtect protector.
2. Port the Linux **dw-proton** anti-cheat patches (17 `ntoskrnl.exe` backports, dispatcher int3 spoof, QPC timing).
3. Enable **ACE anti-cheat** to run uninterrupted — this project does **not** bypass or disable anti-cheat.
4. Optimize **DX11 → Metal** translation via DXMT and D3DMetal.

### What This Is Not

- Not a game crack, bypass, or DRM circumvention tool.
- Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.
- Not a redistribution of CrossOver, Wine, GPTK4, or Arknights: Endfield.

---

## Current Status

| Milestone | Status | Details |
|---|---|---|
| **Protector bypass (VMProtect/TenProtect)** | ✅ Solved | Rosetta 2 `0F 1F` NOP-skip + privileged-instruction fix |
| **ACE anti-cheat initialization** | ✅ Solved | dw-proton port + `ntoskrnl.exe` backports |
| **Game launch to login screen** | ✅ Solved | Verified on M4 Pro, M3, and base M4 (16 GB) |
| **Graphics rendering (DX11 via DXMT/D3DMetal)** | ✅ Solved | Up to 120 FPS on Max settings (M4 Pro) |
| **ACE-CORE driver regression (Oct 2026)** | ✅ Solved | `DriverInit` return-address fix + `lsass.exe` stub |
| **Gryphline launcher (QtWebEngine crash)** | ⚠️ Unresolved | Chromium renderer crashes under Wine; use direct launch |
| **Mod support (XXMI / EFMI / 3DMigoto)** | 🔬 Research | No code changes yet; experiment plan documented |

---

## Key Technical Achievements

### 1. Novel Rosetta 2 Bug Fixes

Two previously undocumented bugs in Apple's Rosetta 2 translation layer were identified and fixed in `dlls/ntdll/unix/signal_x86_64.c`:

| Bug | Symptom | Fix |
|---|---|---|
| **Multi-byte NOP fault** | `0F 1F` NOPs (emitted pervasively by VMProtect) raised illegal-instruction faults, causing an infinite SEH unwind loop and stack overflow. | Decode the NOP length and advance `RIP` past the instruction. |
| **Privileged instruction misclassification** | `mov rbx, cr3` (ACE anti-VM probe) generated an invalid-opcode fault instead of `#GP`, causing ACE to abort with "driver error 13". | Deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux/Wine behavior. |

These are **general CrossOver-on-Apple-Silicon bugs** affecting any VMProtect/TenProtect title (cf. WineHQ Bug 45083) and are candidates for upstreaming to CodeWeavers.

### 2. Anti-Cheat Port (dw-proton)

Ported from the Linux dw-proton (Dawn Winery) project:

- **17 `ntoskrnl.exe` kernel backports** — guarded mutexes, process/session metadata, token/security, bug-check callbacks, memory/thread tracking.
- **`KiUser*Dispatcher` int3 spoof** (`kernel32.dll`) — defeats tpshell dispatcher hooking.
- **`NtDelayExecution` QPC timing** (`ntdll.so`) — high-resolution waits for ACE timing checks.
- **ACE-CORE regression fixes** — `DriverInit` return-address kernel bits, `lsass.exe` stub, MDL/section-view implementations, kernel object constructors.

### 3. Surgical Module Swap

Instead of replacing the entire CrossOver application, only **three core modules** are swapped into a copy of `CrossOver.app`:

| Module | Responsibility |
|---|---|
| `ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | 17 backported NT kernel functions |

An `LC_RPATH` entry (`@loader_path/../../../lib64`) is injected into `ntdll.so` so `cxcompatdb.so` can load `libgnutls.30.dylib` and initialize the selected graphics backend (D3DMetal/DXMT).

---

## Hardware Requirements & Performance

### Minimum Requirements

| Component | Requirement |
|---|---|
| **Mac** | Apple Silicon (M-series) — Intel is **not supported** |
| **macOS** | 15 (Sequoia) or newer; tested on 26.5 and 27.0 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | 26.3, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for build tree; ~10–60 min build time |

### Real-World Performance (M4 Pro, 24 GB RAM, macOS 27.0)

| Configuration | Expected FPS | Notes |
|---|---|---|
| **DXMT + `-force-d3d11` + TAAU** (Max settings) | **~120 FPS** | Recommended configuration |
| D3DMetal fallback (Medium, 1080p) | ~60 FPS | Slower than DXMT path |
| Base M3 (8-core, 24 GB) | ~45–60 FPS | GPU-bound above ~1440p |
| Base M1/M2/M3/M4 (16 GB) | ~45–60 FPS | Memory-constrained |
| **MacBook Air (any chip)** | ❌ Not recommended | No active cooling; severe thermal throttling |

> [!WARNING]
> **MacBook Air is OFF-LIMITS.** Sustained Rosetta 2 CPU translation generates intense heat without active cooling, causing severe thermal throttling, stuttering, and freezes. Use an actively cooled Mac (MacBook Pro, Mac Studio, Mac mini).

### Memory Usage

- **DXMT path:** ~8–12 GB RAM (fluctuates)
- **D3DMetal path:** ~16 GB RAM
- DXMT provides up to **50% memory reduction**, making the game viable on 16 GB machines.

---

## Quick Start

### Option 1: Using the Patcher.app (Recommended)

1. Download the latest release patcher from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. Run **Create Patched Copy…** to produce the patched CrossOver (`CrossOver_Endfield_Patch.app`).
3. Use **Automated Setup…** for a complete fresh install:
  - Creates the patched copy
  - Optionally installs Apple's GPTK4 / D3DMetal 4 (you supply the DMG; it is never bundled)
  - Creates the "Arknights Endfield" bottle (Windows 11 64-bit, D3DMetal/DXMT, MSync)
  - Starts the Gryphline installer
4. Launch the game with `scripts/launch-endfield.sh` or the direct `wine` command.

### Option 2: Manual Build and Installation

```bash

# 1. Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# 2. Build the patched Wine

./scripts/build-wine.sh all

# 3. Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh

# 4. Create the bottle and install the game

./scripts/create-bottle.sh

# Then install the Gryphline launcher into the bottle via CrossOver's GUI

# 5. Run the game

./scripts/launch-endfield.sh
```python

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every program launcher with the bundle identifier of the CrossOver that created it, so a bottle made in the stock app keeps opening the stock CrossOver.

---

## Graphics Configuration

### Recommended Configuration (October 2026)

| Setting | Value |
|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **Upscaling** | TAAU or AMD FSR3 (stock DXMT); DLSS via MetalFX with NGX fix |
| **MSync** | Enabled |
| **GPTK4** | Optional; upgrades the separate D3DMetal backend |

### Backend Comparison

| Backend | Flag | 3D Rendering | Mods (EFMI) | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full | ✅ Working | ⭐ Best | **Recommended** |
| D3DMetal | `-force-metal` | ✅ Full | ✅ Working | 🔶 Slower | Works but lower FPS |
| DXVK | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader stutter |
| DirectX 12 | N/A | ❌ Broken | ❌ N/A | N/A | White screen — `vkd3d` can't compile DXIL |

> [!IMPORTANT]
> **GPTK4 is not a DXMT dependency.** DXMT has its own D3D11→Metal implementation. GPTK4 only changes the separate D3DMetal path. Keep it optional when using `CX_GRAPHICS_BACKEND=dxmt`.

### DLSS Under DXMT

CrossOver 26.3's bundled DXMT 0.80 has an NGX resource-parameter bug causing a black screen with DLSS. Use **TAAU** or **AMD FSR3** with that build. A DXMT build containing the fix from [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) enables DLSS upscaling through MetalFX.

---

## Installation Overview

The full installation process is documented in [installation.md](installation.md). Here is the high-level flow:

### Step 1: Build the Patched Wine

```bash
./scripts/build-wine.sh deps      # Install Homebrew dependencies
./scripts/build-wine.sh fetch     # Download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply     # Apply all 24+ patches
./scripts/build-wine.sh configure # Configure 64-bit-only build
./scripts/build-wine.sh build     # Compile (~10–60 min)
```bash

### Step 2: Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This copies `CrossOver.app`, swaps in the patched modules, adds the `LC_RPATH` entry, re-seals the bundle with an ad-hoc signature, and verifies it.

### Step 3: Create the Bottle

```bash
./scripts/create-bottle.sh
```bash

Creates the "Arknights Endfield" bottle (Windows 11 64-bit, D3DMetal + DLSS + MSync). Then install the Gryphline launcher into it via CrossOver's GUI.

### Step 4: Run the Game

```bash
./scripts/launch-endfield.sh
```bash

Or directly:

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

---

## Known Issues & Limitations

### Unresolved Issues

| Issue | Severity | Workaround |
|---|---|---|
| **Gryphline launcher QtWebEngine crash** | High | Launch via direct `wine` path instead of GUI Start button; use `scripts/launch-endfield.sh` for the game |
| **MacBook Air thermal throttling** | Critical | Use an actively cooled Mac only |
| **DXMT 0.80 DLSS black screen** | Medium | Use TAAU or AMD FSR3; wait for NGX fix |
| **Game updates reset renderer to DX12** | Medium | Re-select DirectX 11 in launcher/game settings |

### Documented Troubleshooting

See [troubleshooting.md](troubleshooting.md) for detailed solutions to:

- "CrossOver.app is damaged" / exit code 137 (code-signing seal issues)
- ACE "driver error 13" (patched modules not loading)
- Old launchers opening the stock CrossOver (bundle identifier mismatch)
- White/blank screen after game updates (renderer reset to DX12)
- `unityplayer.dll` error 1114 (D3D DLL tampering)
- Vulkan pipeline cache corruption (stretched
