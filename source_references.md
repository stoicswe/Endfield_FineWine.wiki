# Source References

This page consolidates all primary source code repositories, commits, and code references used in the Endfield_FineWine project. These references are essential for understanding the technical implementation, verifying patch origins, and tracing the evolution of compatibility solutions.

## Core Project Forks and Mirrors

### dw-proton / Dawn Winery
The foundation of our anti-cheat patches comes from this Linux Proton fork:
- **Main Repository**: [dawn.wine/dawn-winery/dwproton](https://dawn.wine/dawn-winery/dwproton) (Anubis-walled, access via mirrors)
- **GitHub Mirror**: [dawn-winery/dwproton-mirror](https://github.com/dawn-winery/dwproton-mirror)
- **Wine Fork** (where patches reside): [dawn-winery/dawn-winery/wine-dwproton](https://dawn.wine/dawn-winery/wine-dwproton) (`base` branch)
- **Wine Fork Proxy**: [NelloKudo/wine-dwproton](https://github.com/NelloKudo/wine-dwproton)
- **Historical Patches Tree**: [TomerGamerTV/dwproton](https://github.com/TomerGamerTV/dwproton)

**Key Commit**: 
- `b816be489049a10453b470c6a12dcf552ea41773` (NelloKudo, 2026-01-26) - "add more timing compatibility patches, re-organize folders"

### CrossOver Wine Source
The base Wine source we patch and build:
- **Official Source**: [CodeWeavers CrossOver Source](https://www.codeweavers.com/crossover/source)
- **Tarball Pattern**: `https://media.codeweavers.com/pub/crossover/source/crossover-sources-<VERSION>.tar.gz`
- **Git Mirror**: [tbodt/crossover-wine](https://github.com/tbodt/crossover-wine)
- **Community Build Fork**: [Gcenx/winecx](https://github.com/Gcenx/winecx) (`crossover-wine` branch)

### XXMI Launcher / EFMI
Modding infrastructure references:
- **Launcher Repository**: [SpectrumQT/XXMI-Launcher](https://github.com/SpectrumQT/XXMI-Launcher)
- **EFMI Package**: [SpectrumQT/EFMI-Package](https://github.com/SpectrumQT/EFMI-Package)
- **XXMI DLL Fork** (3DMigoto base): [SpectrumQT/XXMI-Libs-Package](https://github.com/SpectrumQT/XXMI-Libs-Package)
- **Alternative Loader**: [wakka810/3dmigoto-arknights-endfield](https://github.com/wakka810/3dmigoto-arknights-endfield)

## Specific Patches and Commits

### Stage 1: macOS-Specific Rosetta Fixes
Our novel discoveries for handling Rosetta 2 exceptions:
- **NOP-skip Fix**: `patches/stage1-macos/0001-ntdll-signal_x86_64-c.patch`
  - Adds `case 0x1F` to `handle_cet_nop` in `dlls/ntdll/unix/signal_x86_64.c`
  - Decodes and skips multi-byte `0F 1F` NOP instructions
- **Privileged Instruction Fix**: Part of the same patch
  - Uses `is_privileged_instr()` to correctly deliver `EXCEPTION_PRIV_INSTRUCTION` for `mov reg, cr3`

### Stage 2: dw-proton Anti-cheat Port
Ported patches from dw-proton release `11.0-7`:
- **Int3 Dispatcher Spoof**: `patches/stage2-dwproton/misc/0002-kernel32-module-c.patch`
  - In `dlls/kernel32/module.c`: returns `int3` stub for `KiUserApcDispatcher`/`KiUserCallbackDispatcher`
  - Gated by `needs_int3_hack()` matching `Endfield.exe`/`EM-Win64-Shipping.exe`
- **NtDelayExecution QPC**: `patches/stage2-dwproton/misc/0004-ntdll-unix-sync-c.patch`
  - In `dlls/ntdll/unix/sync.c`: replaces relative waits with QPC spin loops
- **Em-backports**: `