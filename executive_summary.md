# Executive Summary

## Project Overview

**Endfield_FineWine** is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon Macs through a custom-patched **CrossOver Wine**. This project provides the necessary compatibility edits to bring the game to a near-native macOS gaming experience, overcoming the ACE anti-cheat, VMProtect/TenProtect armor, and rendering challenges.

> **Status: ✅ Working** — Verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 with 16 GB (playable, memory-limited).

---

## The Problem

*Arknights: Endfield* (Gryphline / Tencent) uses **ACE — Anti-Cheat Expert**, Tencent's anti-cheat (a rebrand of TenProtect). On macOS through CrossOver, the game was universally considered impossible — CodeWeavers rated it *"Installs, Will Not Run"* and the community consensus was that CrossOver + Endfield could not work.

The game presented three independent blocking layers:

1. **VMProtect / TenProtect ("tpshell") protector layer** (`EndfieldBase.dll`) — anti-tamper that runs before ACE
2. **ACE (Anti-Cheat Expert) Anti-Cheat** — including kernel driver `ACE-BASE.sys`
3. **Graphics translation pipeline** — Unity IL2CPP rendering through D3DMetal / DirectX 11

---

## The Solution

The project succeeded by discovering **two novel Rosetta 2 bug fixes**, porting the Linux **dw-proton** anti-cheat patches, and implementing a surgical module swap into CrossOver.

### The Two Novel Rosetta 2 Discoveries

Both fixes reside in `dlls/ntdll/unix/signal_x86_64.c` and address bugs in how Apple's Rosetta 2 translates and raises CPU exceptions for x86_64 instructions on ARM64 hardware.

#### Bug 1: Rosetta faults on a multi-byte NOP (`0F 1F`)

VMProtect emits multi-byte `0F 1F` NOPs by the hundreds of thousands (e.g., `0F 1F C1` = `nop ecx`). Under standard x86 hardware, these are valid no-op instructions with zero side effects. Under Rosetta 2, some forms erroneously raise an illegal-instruction fault, triggering an infinite SEH recursive fault loop and stack overflow before the game loads.

**The fix:** When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, and displacement) and increment `RIP` past the instruction.

#### Bug 2: Rosetta mis-classifies privileged instructions (`mov reg, cr3`)

The ACE kernel driver reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`, causing ACE to fail with **"driver error 13"**.

**The fix:** In `segv_handler`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

### The Anti-Cheat Port (from Linux dw-proton)

Linux's [dw-proton (Dawn Winery)](https://dawn.wine/) solved ACE anti-cheat execution under Proton. The project ported these patches to CrossOver's Wine 11.0:

1. **`ntoskrnl.exe` backports (17 kernel routines):** ACE communicates with its Windows kernel driver (`ACE-BASE.sys`) which expects standard NT kernel exports. Backported implementations and stubs for missing functions including `KeAcquireGuardedMutex`, `PsGetProcessSessionId`, `PsGetProcessImageFileName`, `PsReferencePrimaryToken`, `MmGetPhysicalMemoryRanges`, and more.

2. **`KiUser*Dispatcher` int3 spoof (`kernel32.dll`):** tpshell (VMProtect/TenProtect in `EndfieldBase.dll`) hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to detect debugger presence. The patch spoofs `GetProcAddress` for these symbols to return an `int3` stub, satisfying the hook without exposing real dispatcher addresses.

3. **`NtDelayExecution` via QPC timing (`ntdll.so`):** ACE performs timing checks sensitive to sleep granularity. Replacing relative waits with high-resolution QueryPerformanceCounter (QPC) spin loops avoids anti-cheat timeouts.

### The Surgical Module Swap Architecture

Instead of compiling and replacing the entire monolithic CrossOver app, the solution builds a **minimal 64-bit-only Wine** and swaps **only three core modules**:

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

### The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends. `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`. dyld resolves rpaths through the calling binary (`ntdll.so`). The scripts bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`, ensuring D3DMetal initializes correctly.

---

## Performance

Tested on an Apple **M4 Pro** (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3 — **~60 FPS on Medium** at 100% render scale.

| Mac Tier | Recommended Settings | Expected FPS |
|---|---|---|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | Medium, 100% render scale | ~60 FPS |
| Base M1 / M2 / M3 / M4 (16 GB) | Low / Very Low | 30–45 FPS |
| MacBook Air (any chip) | ❌ **Not recommended** | — |

⚠️ **MacBook Air is OFF-LIMITS** (no active cooling). Performance is CPU + RAM bound, not GPU.

---

## Quick Start

### Using the Patcher.app
Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

### Manual Build and Installation

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # 1. build the patched Wine

./scripts/swap-into-crossover.sh     # 2. deploy into a copy of CrossOver

./scripts/create-bottle.sh           # 3. create the "Arknights Endfield" bottle

open /Applications/CrossOver_Endfield_Patch.app   # 4. run the game
```

Full requirements and detailed instructions: **[docs/installation.md](installation.md)**.

---

## Documentation Guide

| Doc | What it covers |
|---|---|
| [installation.md](installation.md) | Full requirements, building the patched Wine, deploying it, creating the bottle, installing the game, running it. |
| [graphics-performance.md](graphics-performance.md) | The DirectX-11 rule, backend selection (D3DMetal/DXMT/DXVK), and the optional GPTK4 upgrade. |
| [troubleshooting.md](troubleshooting.md) | Common failures and fixes (damaged bundle, white screen, error 1114, …). |
| [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) | Measured memory/CPU/GPU behaviour on a 16 GB M4. |
| [13-working-solution.md](13-working-solution.md) | ✅ **The full working solution** — the two Rosetta fixes, the complete patch set, the deploy, and lessons learned. |
| [technical.md](technical.md) | Comprehensive technical architecture deep dive. |
| [00-EXECUTIVE-SUMMARY.md](00-EXECUTIVE-SUMMARY.md) | ⚠️ Historical research-phase summary (pre-implementation). |

---

## License

- **Scripts and documentation:** [MIT](LICENSE).
- **Patches:** modifications to Wine are **LGPL-2.1-or-later**. The `stage2-dwproton/` patches originate from the **dw-proton (Dawn Winery)** project and retain their upstream authors' rights.

---

## Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — the Linux ACE/Endfield patches that stage 2 ports.
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and the **[Wine](https://www.winehq.org/)** project — the foundation this builds on.
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal.
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — the Vulkan-on-Metal layer.
- **WineHQ Bug 45083** reporters — the prior art that framed the Rosetta VMProtect problem.