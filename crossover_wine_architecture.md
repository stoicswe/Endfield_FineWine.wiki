# FineWine — CrossOver Wine Architecture Documentation

## Overview

FineWine is a compatibility layer project that enables running Windows games on Apple Silicon Macs. The repository holds two primary projects:

- **FineWine (standalone)** — a menu bar app with its own Wine runtime. Runs many Windows games without needing CrossOver or Rosetta 2.
- **FineWine Patcher** — patches a copy of CrossOver 26.3 so Arknights: Endfield and its ACE anti-cheat run on macOS.

This documentation covers the Wine architecture used, the patching mechanism, graphics backends, and performance considerations.

## Project Structure

| Component | Description |
|-----------|-------------|
| **FineWine (standalone)** | Menu bar app with its own Wine runtime (ARM64EC with FEX, no Rosetta 2) |
| **FineWine Patcher** | Patches CrossOver 26.3 for Arknights: Endfield only |
| **Graphics Stack** | DXMT, D3DMetal, DXVK, MoltenVK, KosmicKrisp |
| **Anti-Cheat** | ACE (Anti-Cheat Expert) with custom patches |

## Wine Architecture

FineWine uses a custom-patched Wine build based on CrossOver 26.3. The key architectural decisions:

### 64-bit Only Wine Build

- Endfield is 64-bit only, so this builds a 64-bit-only Wine with the standard toolchain
- Sidesteps the (now-unavailable) patched CrossOver clang
- No `cx-llvm` / `win32on64` needed

### Module Swap Mechanism

Instead of rebuilding the whole CrossOver app (which bundles proprietary components), the project builds a minimal 64-bit-only Wine and swaps **only the modules the patches change**:

| Module | Location in CrossOver | Responsibility |
|--------|----------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/` | Rosetta 2 signal fixes (NOP skip, privileged instructions), QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/` | NT kernel backports and ACE-CORE support |
| `lsass.exe` | `lib/wine/x86_64-windows/` | Stub `lsass.exe`: stock CrossOver has none and ACE-CORE requires one |
| `wineboot.exe` | `lib/wine/x86_64-windows/` | Starts the `lsass.exe` stub at boot |
| `wineserver` | `bin/` and `CrossOver-Hosted Application/` | Allows ACE-CORE's kernel objects; protocol must match `ntdll.so` |
| `winemac.so`, `winemac.drv`, `dwmapi.dll` | Various | Launcher window transparency and Dock icons |

All other libraries (graphics, audio, fonts, TLS) stay stock CodeWeavers binaries.

### LC_RPATH Fix

CrossOver's `ntdll.so` loads `cxcompatdb.so` at process start-up to configure the graphics backend. A minimal build doesn't carry CrossOver's rpath, so `cxcompatdb.so` silently failed to load. The project adds `@loader_path/../../../lib64` to `ntdll.so`'s `LC_RPATH` with `install_name_tool`.

## Graphics Backends

### Recommended Configuration (October 2026)

| Setting | Value |
|---------|-------|
| **CrossOver backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch flag** | `-force-d3d11` (the launcher's **Launch with DirectX 11**) |
| **GPTK4** | Optional; upgrades D3DMetal backend only |
| **Upscaling** | **TAAU** or **AMD FSR3** on stock DXMT; **DLSS via MetalFX** with the NGX fix below |

### Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---------|------|-----------|-------------|-------------|-------|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended.** Smooth and fast |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works, but noticeably lower FPS than DXMT |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Works, but DXMT outperforms it |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader-compilation stutter; EFMI injection fails |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library`: white screen |

### DXMT DLSS Fix

DXMT's `nvngx.dll` already implements DLSS upscaling through MetalFX Temporal. In CrossOver 26.3's bundled DXMT 0.80, Endfield hits a parameter-conversion bug. The fix proposed in [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) addresses this. Stock DXMT 0.80 needs **TAAU** or **AMD FSR3**; a fixed DXMT build enables DLSS.

## Anti-Cheat Handling

### Two Rosetta 2 Signal-Handling Fixes

Both fixes are in `dlls/ntdll/unix/signal_x86_64.c`, Wine's x86_64 Unix signal handler:

1. **NOP Skip**: On an illegal-instruction fault at a `0F 1F /0` NOP, decode the instruction length and move `RIP` past it
2. **Privileged Instruction**: Before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, check the faulting instruction with Wine's `is_privileged_instr()`. If privileged, deliver `EXCEPTION_PRIV_INSTRUCTION`

### dw-proton ACE Patches Port

Ported from Linux dw-proton (Dawn Winery) to CrossOver 26.3's Wine:

1. **ntoskrnl.exe backports**: Implement/stub the kernel functions ACE calls (17 routines plus 2 fixups)
2. **ACE-CORE support**: The late-2026 `ACE-CORE*.sys` driver needs more `ntoskrnl` functions
3. **`KiUser*Dispatcher` int3 spoof**: Makes `GetProcAddress` return an `int3` stub for `KiUserApcDispatcher` and `KiUserCallbackDispatcher`
4. **`NtDelayExecution` relative waits via QPC**: Relative wait now computes deadline from `NtQueryPerformanceCounter`

### Module Swap Process

The project uses `scripts/swap-into-crossover.sh` to:

1. Copy `/Applications/CrossOver.app` into a staging folder
2. Swap in the patched Wine modules, keeping originals as `.cxorig`
3. Add the `lib64` rpath to `ntdll.so`
4. Install GPTK4's D3DMetal if `GPTK_DIR` points at it
5. Install MoltenVK 1.4.2
6. Change the bundle identifier to `com.codeweavers.CrossOvEF`
7. Re-seal the bundle with an ad-hoc signature

## Performance Considerations

### 16 GB Macs

- Endfield runs on 16 GB Macs, but memory is the limit, not the GPU
- Unified memory means the game's 5-6 GB of GPU allocations come out of the same 16 GB as everything else
- **Quit other apps before playing**: browsers, chat, Creative Cloud, AI assistants
- **Frame-rate limit**: the Unity main thread under Rosetta is ~100% of one core; the GPU sits at 55-65% busy

### MacBook Air

- **Not recommended**: No fan, thermal throttles into heavy stuttering, freezes and stalls very quickly
- Use an actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) for this workload

### Performance Tuning Tips

- Close browsers, Discord and other heavy background apps before launching
- Run DirectX 11: choose **Launch with DirectX 11** in the Gryphline launcher
- Set in-game resolution to **1080p**, or use the **70-80% render scale** slider
- Keep **MSync** on in the bottle settings
- Lower **Texture Quality** first if large areas hitch or freeze

## Installation & Setup

### Requirements

- Apple Silicon (M-series) Mac
- macOS 15 (Sequoia) or newer
- Rosetta 2 installed: `softwareupdate --install-rosetta --agree-to-license`
- CrossOver 26.3 specifically (licensed install from codeweavers.com)
- Xcode Command Line Tools: `xcode-select --install`
- Homebrew: `brew.sh`
- A licensed Arknights: Endfield

### Build and Deploy

```bash

# Build the patched Wine

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine
./scripts/build-wine.sh all

# Deploy into CrossOver

./scripts/swap-into-crossover.sh

# Create the bottle and install the game

./scripts/create-bottle.sh

# Install the Gryphline launcher into the bottle

# Run the game

# Open the launcher from the patched CrossOver's bottle page (Start)

# Choose Launch with DirectX 11 from the dropdown next to Start

```text

### Manual Deployment

Use `scripts/swap-into-crossover.sh --help` for every option. Manual deployment skips some steps and requires careful code-signing.

## Troubleshooting

### Common Issues

| Symptom | Fix |
|---------|-----|
| "CrossOver.app is version X, expected 26.3" | Install CrossOver 26.3 |
| "CrossOver_Endfield_Patch is damaged and can't be opened" | Re-run `./scripts/swap-into-crossover.sh`, which re-seals it |
| ACE "driver error 13" comes back | Check the swap paths, and that you launched the *patched* app |
| Clicking a bottle's program opens the *stock* CrossOver | Delete the stubs under `~/Applications/CrossOver/…` and re-create them from the patched copy |
| Program stubs reported as damaged | Start programs from the CrossOver window, not from per-program app stubs |
| DXMT turns white after changing resolution/display mode | Use **Fullscreen Window** and avoid changing V-Sync |
| DXMT: enabling DLSS turns the scene black | Use **TAAU** or **AMD FSR3** with that build |
| Vulkan: logged out with every app closed after teleporting to Snowy Forest | Delete the game's pipeline cache: `vulkan_pso_cache.bin` |
| Vulkan: bushes and grass render as odd, stretched polygons | Delete the game's pipeline cache and let it rebuild |
| `unityplayer.dll` "missing or corrupt" (error 1114) | Restore CrossOver's default `d3d11/d3d12/dxgi.dll`, and launch through the Gryphline launcher |
| White screen with High Resolution Mode on | Leave it off |
| Black screen on later launches | Delete the game's registry data (`HKCU\Software\Gryphline\Endfield` and `...\Gryphline\sdk_data\…`) and log in again |
| Game stopped launching after a late-2026 update | Ensure the `ace-core` patches are applied (0001-0020) |

### Debug Logging

- Add `--debugmsg` to the `wine` command for detailed logs
- Use `scripts/01-capture-failure.sh` to capture failure logs
- For launcher issues, use `scripts/launch-endfield.sh` (unsupported direct launch)

## Related Documentation

- [installation.md](installation.md) — Full setup steps, building the patched Wine, deploying into CrossOver
- [graphics-performance.md](graphics-performance.md) — Graphics backends, GPTK4 upgrade, DLSS
- [performance.md](performance.md) — Expected FPS by Mac tier
- [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) — Measured behaviour on 16 GB Macs
- [troubleshooting.md](troubleshooting.md) — Common failures and their fixes
- [technical.md](technical.md) — The patched CrossOver in one page
- [notproton.md](notproton.md) — Running Arknights: Endfield through Steam with NotProton
- [project-information/](project-information/README.md) — Engineering write-ups, in the order the work was done

## Conclusion

FineWine represents a significant engineering achievement in running Windows games on Apple Silicon. The project combines custom Wine patches, Rosetta 2 workarounds, and graphics backend optimizations to enable Arknights: Endfield and other Windows games on macOS. While performance varies by hardware, the architecture provides a viable compatibility layer for users with Apple Silicon Macs.

The key to success lies in the careful module swapping, the two Rosetta 2 signal-handling fixes, and the ACE anti-cheat patching. Users should expect to invest time in the initial setup but can achieve playable performance on supported hardware configurations.
