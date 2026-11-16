# Executive Summary

**Arknights: Endfield** runs on Apple Silicon macOS under a custom-patched CrossOver Wine — past the VMProtect/TenProtect protector, past the **ACE (Anti-Cheat Expert)** anti-cheat, rendering through Apple's **D3DMetal**, into the login screen and gameplay. This folder holds the **user guides** and the **full engineering write-up** of how the fix was found.

> **Status (2026-09-23): ✅ working.** Verified on an Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), on M3 / macOS 26.5, and on a base M4 with 16 GB (playable, memory-limited — see [14](14-performance-on-16gb-macs.md)).

## Project Overview

**Endfield_FineWine** is a community-driven compatibility project that enables Arknights: Endfield to run on Apple Silicon macOS through a custom-patched CrossOver Wine build. The project addresses three independent compatibility layers:

1. **VMProtect / TenProtect "tpshell" protector** (`EndfieldBase.dll`) — the game's anti-tamper layer
2. **ACE (Anti-Cheat Expert)** anti-cheat — Tencent's anti-cheat system
3. **Graphics translation pipeline** — Unity IL2CPP rendering via D3DMetal / DirectX 11

The project was universally considered impossible prior to its success. CodeWeavers rated Endfield *"Installs, Will Not Run"* and the community consensus was that CrossOver + Endfield was impossible. This repository is the first known working setup, plus the full engineering write-up of how it was found.

### Key Milestones

| Milestone | Date | Status |
|-----------|------|--------|
| Stage 1 — Protector fault fixed | 2026-07-14 | ✅ `0F 1F` NOP-skip in `signal_x86_64.c` |
| Stage 2 — dw-proton port | 2026-10-15 | ✅ ACE passes, login screen reached |
| Stage 3 — ACE-CORE regression | 2026-10-15 | ✅ Fixed with MDL/section-view patches |
| Full launch verified | 2026-09-23 | ✅ M4 Pro, M3, base M4 all playable |

## Technical Approach

The solution combines several novel discoveries and ported patches:

### Two Novel Rosetta 2 Bug Fixes

Both core fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (in Wine's x86_64 Unix signal handler). They fix bugs in how Apple's **Rosetta 2** translates and raises CPU exceptions for x86_64 instructions on ARM64 hardware.

**Bug 1: Rosetta faults on a multi-byte NOP (`0F 1F`)**
- **Problem:** VMProtect emits multi-byte `0F 1F` NOPs by the hundreds of thousands. Under Rosetta 2, some forms erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling and resulting in an infinite SEH recursive fault loop ("collided unwind") and stack overflow.
- **Fix:** When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length and increment `RIP` past the instruction.
- **Result:** VMProtect executes smoothly without crashing.

**Bug 2: Rosetta mis-classifies privileged instructions (`mov reg, cr3`)**
- **Problem:** The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. Under Rosetta 2, executing this generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`, causing ACE to fail with "driver error 13".
- **Fix:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.
- **Result:** ACE's anti-VM check passes completely.

### dw-proton ACE Patches Ported

The project ported the Linux dw-proton (Dawn Winery) anti-cheat patches to CrossOver's Wine 11.0:

1. **`ntoskrnl.exe` backports (17 kernel routines):** Implement/stub the kernel functions ACE calls that stock Wine leaves unimplemented
2. **`KiUser*Dispatcher` int3 spoof (`kernel32.dll`):** Return a naked `int3` (`0xCC`) stub for `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to defeat ACE's environment probe
3. **`NtDelayExecution` via QPC timing (`ntdll.so`):** Replace relative waits with high-resolution QueryPerformanceCounter spin loops to avoid anti-cheat timeouts

### Surgical Module Swap Architecture

Instead of compiling and replacing the entire CrossOver app, a minimal 64-bit-only Wine is built and only **three core modules** are swapped:

| Module | Location | Responsibility |
|--------|----------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

### Graphics Backend Configuration

Once ACE is satisfied, the game renders through one of three supported backends:

- **DXMT** (`CX_GRAPHICS_BACKEND=dxmt` + `-force-d3d11`): DirectX 11 → Metal translation; recommended for memory-constrained Macs (uses ~8-12 GB RAM vs D3DMetal's ~16 GB)
- **D3DMetal** (`CX_GRAPHICS_BACKEND=d3dmetal`): DirectX → Metal directly; Apple's Game Porting Toolkit provides this backend
- **DXVK** (`CX_GRAPHICS_BACKEND=dxvk`): DirectX → Vulkan → MoltenVK; works but with extra hop and no DLSS

The recommended configuration for optimal performance is **DXMT + `-force-d3d11`** with TAAU or AMD FSR3 upscaling.

## Current Status

### Verified Platforms

| Hardware | macOS | CrossOver | Performance |
|----------|-------|-----------|-------------|
| **M4 Pro** (12-core, 24 GB) | 27.0 | 26.3.0 | **~120 FPS on Max settings** (DXMT + `-force-d3d11` + TAAU) |
| **M3** (8-core, 24 GB) | 26.5 - 27.0 | 26.3.0 | ~45-60 FPS (DXMT or D3DMetal) |
| **M4** (10-core, 16 GB) | 27.0 | 26.3.0 | Playable at Low-Medium settings (memory-limited) |

### Known Limitations

- **MacBook Air is OFF-LIMITS** — no active cooling; sustained Rosetta translation generates intense heat (~90 °C)
- **16 GB Macs** are memory-constrained; quit background applications before playing
- **DXMT 0.80 (CrossOver 26.3 stock)** has an NGX resource-parameter bug causing black screen with DLSS; use TAAU or FSR3 instead, or apply the NGX fix from [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235)
- **GPTK4** (Game Porting Toolkit 4) is optional but highly recommended for 120 FPS and ~50% RAM reduction; requires macOS 27 and manual installation from Apple's DMG
- **Vulkan renderer** works through patched MoltenVK but may have shader compilation stutters and no DLSS support
- **Game updates** can reset renderer to DirectX 12, causing white screen; re-select DirectX 11 via launcher

### What Works ✅

- ✅ VMProtect/TenProtect "tpshell" protector (`EndfieldBase.dll`)
- ✅ **ACE anti-cheat fully passes** — `ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys`
- ✅ Unity engine (`unityplayer.dll`, `GameAssembly.dll`) loads and initializes
- ✅ **Graphics via Apple D3DMetal** (`using d3dmetal as the graphics backend`)
- ✅ **Login screen renders** — game is playable to account login
- ✅ **Mod injection framework** (XXMI/EFMI) research complete; configuration documented in [07](07-load-ordering-and-chaining.md)

### What Still Needs Work ⚠️

- Full gameplay past login (combat/rendering stability)
- DLSS upscaling on stock DXMT 0.80 (requires NGX fix)
- ACE-CORE driver stability on 16 GB Macs (memory-pressure freeze risk)
- ARM64 CrossOver support (experimental; ACE drivers don't start on ARM)

## Getting Started

### Prerequisites

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer; tested on 27.0 / 26.5 |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) |
| **CrossOver** | **26.3** specifically (licensed from codeweavers.com) |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **The game** | Licensed Arknights: Endfield, installed via Gryphline launcher |

### Build and Deploy (Scripted, Recommended)

```bash

# 1. Clone and build patched Wine

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all          # builds patched Wine (~20-60 min)

# 2. Deploy into CrossOver

./scripts/swap-into-crossover.sh   # creates /Applications/CrossOver_Endfield_Patch.app

# 3. Create bottle and install game

./scripts/create-bottle.sh         # creates "Arknights Endfield" bottle (Win11 64-bit)

# Then install Gryphline launcher into bottle via CrossOver GUI

# 4. Launch the game

# From Gryphline launcher: choose "Launch with DirectX 11"

# Or via terminal:

CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" --wait-children \
  --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"
```bash

### Manual Build and Installation

For full control and auditability:

```bash

# Build Wine from source

./scripts/build-wine.sh deps       # install Homebrew dependencies
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source
./scripts/build-wine.sh apply      # apply 24 patches
./scripts/build-wine.sh configure  # 64-bit-only under `arch -x86_64`
./scripts-build-wine.sh build      # make -j

# Deploy patched modules into CrossOver

./scripts/swap-into-crossover.sh   # or manual module swap (see docs/05)

# Create bottle and install

./scripts/create-bottle.sh

# Launch

# From Gryphline launcher: "Launch with DirectX 11"

# Or direct:

"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

## Troubleshooting Tips

### Common Failures and Fixes

| Issue | Fix |
|-------|-----|
| **"CrossOver_Endfield_Patch is damaged"** | Re-run `swap-into-crossover.sh` which re-seals the bundle. If manually edited, run: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app` |
| **ACE "driver error 13"** | Verify patched modules are loaded; ensure you launched the *patched* app, not stock CrossOver |
| **Stock CrossOver bottle opens instead of patched** | Delete stock launchers from `~/Applications/CrossOver/` and re-create bottle from `CrossOver_Endfield_Patch.app` |
| **White screen after game update** | Game reset renderer to DX12 → re-select "Launch with DirectX 11" in launcher dropdown, or launch with `-force-d3d11` |
| **Black screen on direct `Endfield.exe` launch** | Not supported; always use Gryphline launcher. Direct launches can stop at black window on recent builds |
| **Launcher crashes (QtWebEngine)** | Use direct `wine` path: `wine --bottle "Arknights Endfield" --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"` instead of GUI Start button |
| **DLSS turns scene black** | CrossOver 26.3's DXMT 0.80 has NGX bug → use TAAU or FSR3. DLSS works only with NGX fix from [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) |
| **Memory-pressure freeze on 16 GB Macs** | Swap climbing past ~6 GB with free memory near zero → force-quit and relaunch. Quit background apps first |
| **Vulkan
