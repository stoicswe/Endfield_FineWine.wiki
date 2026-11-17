# Executive Summary

## Project Overview

**Endfield_FineWine** is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. This project represents a significant breakthrough in macOS gaming compatibility, addressing what was previously considered an impossible configuration.

### Core Problem Solved

The game was previously rated by CodeWeavers as "**Installs, Will Not Run**" on macOS due to three independent blocking layers:

1. **VMProtect/TenProtect ("tpshell") protector layer** (`EndfieldBase.dll`)
2. **ACE (Anti-Cheat Expert) Anti-Cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, and kernel driver `ACE-BASE.sys`)
3. **Graphics translation pipeline** (Unity IL2CPP rendering via D3DMetal/DirectX 11)

### Key Achievements

#### ✅ **Technical Breakthroughs**

**Two Novel Rosetta 2 Bug Fixes:**
- **Bug 1:** Multi-byte `0F 1F` NOP exception handling - fixed infinite SEH recursive fault loops
- **Bug 2:** Privileged `mov cr3` opcode classification - resolved ACE driver error 13

**Anti-Cheat Port (from dw-proton):**
- 17 `ntoskrnl.exe` kernel backports for ACE compatibility
- `KiUser*Dispatcher` int3 spoof for tpshell detection
- High-resolution QPC timing loops for ACE timing checks

**Surgical Module Swap Architecture:**
- Minimal 64-bit-only Wine build
- Surgical replacement of only 3 core modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`)
- All other libraries remain stock CodeWeavers binaries

#### ✅ **Performance Results**

**On Reference M4 Pro (24 GB, macOS 27.0):**
- **120 FPS on Max settings** using DXMT + `-force-d3d11`
- ~8–12 GB RAM usage (50% reduction vs D3DMetal)
- Playable on 16 GB Macs with appropriate settings

**Graphics Backend Comparison:**
| Backend | FPS | RAM Usage | Mod Support | Notes |
|---|---|---|---|---|
| DXMT (`-force-d3d11`) | **120 fps** | ~8-12 GB | ✅ Working | ⭐ Best |
| D3DMetal (`-force-metal`) | ~60 fps | ~16 GB | ✅ Working | 🔶 Slower |
| D3DMetal (`-force-d3d11`) | OK | ~16 GB | ✅ Working | 🔶 OK |

#### ✅ **Current Status**

**Game Reaches Login Screen** ✅
- VMProtect/TenProtect protector runs successfully
- ACE anti-cheat fully passes (`ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys`)
- Unity engine (`unityplayer.dll`, `GameAssembly.dll`) loads and initializes
- Graphics via Apple D3DMetal working
- **Login screen renders** - the game is playable to the point of account login

**Remaining Challenges:**
- ACE thread abort on `ntoskrnl.exe.PsGetProcessExitStatus` (minor residual)
- Graphics backend selection for optimal performance
- Mod injection compatibility (XXMI/EFMI research ongoing)

## Technical Architecture

### Core Components

1. **Patched Wine Build**
  - Minimal 64-bit-only Wine with surgical module replacement
  - Rosetta 2 signal handling fixes in `dlls/ntdll/unix/signal_x86_64.c`
  - dw-proton anti-cheat patches ported to CrossOver

2. **Graphics Pipeline**
  - **Recommended:** DXMT (`CX_GRAPHICS_BACKEND=dxmt`) + `-force-d3d11`
  - **Alternative:** D3DMetal with GPTK4 for best performance
  - **Fallback:** Vulkan via MoltenVK (patched 1.4.2+)

3. **Anti-Cheat Solution**
  - Stage 1: Rosetta 2 bug fixes for VMProtect/TenProtect
  - Stage 2: dw-proton ACE patches (17 ntoskrnl exports + int3 spoof + QPC timing)

### Deployment Strategy

**Build Process:**
```bash

# 1. Build patched Wine

./scripts/build-wine.sh all

# 2. Deploy into CrossOver

./scripts/swap-into-crossover.sh

# 3. Create bottle and install game

./scripts/create-bottle.sh
```text

**Key Features:**
- **CrossOver_Endfield_Patch.app** - Patched CrossOver bundle
- **Arknights Endfield bottle** - Windows 11 64-bit, D3DMetal + DLSS + MSync
- **Gryphline launcher integration** - DirectX 11 launch option
- **GPTK4 support** - Optional Game Porting Toolkit 4 for enhanced performance

## Performance Optimization

### Recommended Configuration (October 2026)

| Setting | Value | Expected FPS |
|---|---|---|
| **Mac Tier** | M4 Pro / M3 Pro / M4 Max (24 GB+) | **~120 FPS** (Max Settings, DXMT + `-force-d3d11` + TAAU) |
| **M3 (base, 8-core)** | 14" MBP, 24 GB | ~45-60 FPS (1080p-class) |
| **Base M-series (16 GB)** | Medium/Low, DXMT + `-force-d3d11` + TAAU | ~45-60 FPS |

### Memory Management

**Critical for 16 GB Macs:**
- **Texture Quality** is the main memory lever - drop to Medium or Very Low first
- **Volumetric Fog/Cloud** are most expensive GPU effects - set low or off
- **Resolution** - 1080p-class or 70-80% render scale
- **Close background apps** - browsers, chat, Creative Cloud, AI assistants

**Performance Tips:**
- Use `-force-d3d11` launch flag (or "Launch with DirectX 11" in Gryphline launcher)
- Enable **MSync** in CrossOver bottle settings
- Set in-game **FPS cap to 60** for steadier pacing
- **Quit background applications** before launching

## Technical Challenges & Solutions

### 1. VMProtect/TenProtect Exception Handling

**Problem:** Rosetta 2 faults on multi-byte `0F 1F` NOPs, causing infinite SEH loops
**Solution:** Decode instruction length and increment RIP past the instruction

### 2. ACE Anti-Cheat Kernel Driver

**Problem:** ACE driver reads `mov rbx, cr3` as anti-VM probe, but Rosetta misclassifies it
**Solution:** Inspect faulting opcode with `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION`

### 3. Graphics Backend Selection

**Problem:** Multiple graphics backends with different trade-offs
**Solution:** DXMT recommended for best performance and memory efficiency

### 4. Mod Compatibility

**Problem:** XXMI/EFMI mod injection requires specific backend configuration
**Solution:** DXMT backend with `[System] proxy_d3d11` chain option in `d3dx.ini`

## Research & Development

### Mod Injection Research

The project includes extensive research into XXMI Launcher / EFMI mod loading compatibility, focusing on:
- DLL loading order and chaining mechanisms
- Wine DLL resolution (builtin vs native)
- 3DMigoto integration with CrossOver backends
- Practical experiment plans for mod compatibility

### Performance Measurements

Comprehensive performance testing on various Mac configurations:
- **M4 Pro (24 GB):** 120 FPS, ~8-12 GB RAM
- **M3 (8-core, 24 GB):** ~45-60 FPS, GPU-bound above 1440p
- **16 GB Macs:** Memory-constrained, require careful settings optimization

## Future Directions

### Technical Roadmap

1. **Upstream the Rosetta 2 bug fixes** to CodeWeavers
2. **Complete mod injection compatibility** research
3. **Optimize for ARM64 native builds** (future CrossOver direction)
4. **Enhance graphics performance** with GPTK4 integration

### Community Impact

- **First working setup** for Arknights: Endfield on macOS
- **Full engineering write-up** of compatibility solution
- **Open research** into modding and performance optimization
- **Foundation for future compatibility work** on Apple Silicon

## Key Resources

### Documentation

- [Installation Guide](docs/installation.md) - Complete setup instructions
- [Graphics Performance](docs/graphics-performance.md) - Backend selection and optimization
- [Technical Architecture](docs/technical.md) - Deep technical overview
- [Troubleshooting](docs/troubleshooting.md) - Common issues and solutions

### Scripts & Tools

- [Build Scripts](scripts/README.md) - Automated build and deployment
- [Mod Injection Research](mod-injection/README.md) - XXMI/EFMI compatibility
- [Patcher App](patcher-app/README.md) - GUI equivalent of build scripts

### Project Information

- [Project History](project-information/README.md) - Technical deep dives and research
- [References](project-information/references.md) - Source inventory and citations

## Conclusion

Endfield_FineWine successfully addresses the fundamental challenge of running a modern anti-cheat-protected game on Apple Silicon macOS. The project demonstrates that:

1. **Compatibility work** can solve complex anti-cheat and graphics translation problems
2. **Minimal builds** can achieve excellent performance through surgical module replacement
3. **Research-driven development** can overcome platform-specific limitations
4. **Community collaboration** can advance macOS gaming compatibility

The solution provides a foundation for future compatibility work and represents a significant step forward in macOS gaming compatibility, particularly for games with complex anti-cheat systems and graphics requirements.
