# The Working Solution — Endfield_FineWine

## Overview

This document describes the complete technical solution that enables **Arknights: Endfield** to run on Apple Silicon macOS under CrossOver Wine. This was previously considered impossible by CodeWeavers (rated "Installs, Will Not Run") and the community consensus.

### What Works

✅ **VMProtect/TenProtect ("tpshell") protector** (`EndfieldBase.dll`)  
✅ **ACE (Anti-Cheat Expert) Anti-Cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys`)  
✅ **Unity engine** (`unityplayer.dll`, `GameAssembly.dll`) loads and initializes  
✅ **Graphics via Apple D3DMetal** (`using d3dmetal as the graphics backend`)  
✅ **Login screen renders** — the game is playable to the point of account login  

⚠️ **One non-fatal residual:** an ACE thread aborts on `ntoskrnl.exe.PsGetProcessExitStatus` (known but harmless for gameplay)

---

## Technical Architecture Summary

The solution combines **two novel Rosetta 2 signal handling fixes**, a port of the Linux **dw-proton** anti-cheat patches, dynamic linker `LC_RPATH` corrections, and surgical module replacement into CrossOver.

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect/TenProtect)"] 
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking (tpshell workaround)| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal translation)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```

---

## The Two Novel Discoveries

### Discovery 1: Rosetta faults on a plain NOP (`0F 1F`)

**Problem:** VMProtect emits multi-byte `0F 1F` NOPs by the hundreds of thousands. Under standard x86 hardware, these are valid no-op instructions. Under Rosetta 2, some forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine\'s SEH exception handling and causing an infinite SEH recursive fault loop.

**Fix:** In `dlls/ntdll/unix/signal_x86_64.c`, when an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length and increment `RIP` past the instruction.

**Result:** VMProtect executes smoothly without crashing.

### Discovery 2: Rosetta mis-classifies privileged instructions (`mov reg, cr3`)

**Problem:** The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE\'s SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues. Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.

**Fix:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine\'s `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

**Result:** ACE\'s anti-VM check passes completely.

---

## The Complete Patch Set

Applied to CrossOver 26.3\'s Wine 11.0 (`build/wine-src`):

| File | Origin | Purpose |
|---|---|---|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — our fixes** | `0F 1F` NOP-skip **+** privileged-instruction (`mov cr3`) → `PRIV_INSTRUCTION` |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof (fired 2×) |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC (timing) |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports ACE\'s driver calls |
| `dlls/win32u/vulkan.c` | build fix | `SONAME_LIBVULKAN` fallback (minimal build compiles) |

**Patches:** [patches/x64/stage1-macos/](patches/x64/stage1-macos/) (our Rosetta fixes) + [patches/x64/stage2-dwproton/](patches/x64/stage2-dwproton/) (dw-proton set). The `signal_x86_64.c` patch also contains an optional `CWC-ILLEGAL-INSTR` debug `ERR` line — harmless (fires 0×), remove for production.

---

## Surgical Module Swap Architecture

Instead of replacing the entire monolithic CrossOver app, we build a **minimal 64-bit-only Wine** and swap **only three core modules**:

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

### The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver\'s `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (e.g., `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

dyld resolves rpaths through the calling binary (`ntdll.so`). Because our minimal build did not carry the custom rpath, `cxcompatdb.so` would silently fail to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

Our scripts (`swap-into-crossover.sh` and `PatcherEngine.swift`) bake `@loader_path/../../../lib64` directly into `ntdll.so`\'s `LC_RPATH` using `install_name_tool`, ensuring D3DMetal initializes correctly.

---

## Graphics Translation Pipeline

### Recommended Configuration (October 2026)

| Setting | Value |
|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) — **highly recommended** |
| **Upscaling** | **TAAU** or **AMD FSR3** on stock DXMT; **DLSS via MetalFX** with the NGX fix below |
| **Mods (EFMI)** | ✅ Loads and works |

> [!IMPORTANT]
> **GPTK4 (Game Porting Toolkit v4) is highly recommended.** The performance gains documented here (120fps, 50% RAM reduction) were achieved with the GPTK4 patch installed. Without GPTK4, you may see significantly worse performance and shader translation issues. Mount the Apple "Evaluation environment for Windows games" DMG and use the patcher or `swap-into-crossover.sh` to install it.

```mermaid
flowchart LR
    Endfield["Endfield Engine (DirectX 11, via -force-d3d11)"]
        │ 
        ▼
    DXMT["DXMT (CrossOver\'s D3D11-to-Metal translation layer)"]
        │ (Thin, direct DX11 → Metal API mapping)
        ▼
    Metal["Apple Silicon GPU"]
```

### Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended.** Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT path |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXMT** | *(no flag)* | ⚠️ 2D only | ❌ N/A | N/A | Black/grey screen — no 3D rendering without flag |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter, EFMI won\'t load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` — white screen |

### DLSS under DXMT: stock and patched builds

DXMT\'s `nvngx.dll` already implements DLSS upscaling through **MetalFX Temporal**. In CrossOver 26.3\'s bundled DXMT 0.80, Endfield hits a parameter-conversion bug: the game stores input textures through `SetVoidPointer`, while `NVSDK_NGX_D3D11_EvaluateFeature` retrieves them as `ID3D11Resource *`. The missing conversion in `castable()` makes that lookup fail, producing `NGX: missing evaluation parameter Color` and a black scene.

[3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) proposes the resource-pointer conversions, preserving the original pointer. It addresses [3Shain/dxmt#233](https://github.com/3Shain/dxmt/issues/233), reported by LANCYPANCY; windlandneko supplied the PR and an Endfield A/B gameplay test on DXMT 0.80. See [FineWine #48](https://github.com/stoicswe/Endfield_FineWine/issues/48) for the discussion and test details.

- **Stock CrossOver 26.3 / DXMT 0.80:** use **TAAU** or **AMD FSR3**. FineWine 1.2.3 updates Wine and MoltenVK while retaining the source CrossOver app\'s DXMT modules, so installing that release alone leaves this bug in place.
- **DXMT with the NGX fix:** DLSS upscaling has been tested working in Endfield\'s D3D11 path. Enable the bottle\'s **DLSS (MetalFX)** toggle (`DXMT_ENABLE_NVEXT=1`) and select DLSS in the game\'s graphics settings.

For a stock installation, follow the upstream PR and CrossOver release notes for inclusion of the fix. GPTK updates affect the separate D3DMetal backend; this DXMT fix belongs in `nvngx.dll`.

### Why DXMT + `-force-d3d11` Wins

1. **Thinner translation layer:** DXMT maps D3D11 API calls almost 1:1 to Metal, avoiding the heavier abstraction that D3DMetal introduces.
2. **GPTK4 synergy:** The Game Porting Toolkit v4 patch improves Metal shader compilation and resource management, which benefits DXMT\'s direct pipeline more than D3DMetal\'s internal pipeline.
3. **Mod compatibility:** EFMI\'s 3DMigoto `d3d11.dll` wrapper correctly chains through DXMT\'s D3D11 implementation, meaning the proxy → real-d3d11 handoff works cleanly.
4. **Stable frame pacing:** No shader compilation stutter (unlike DXVK), and frame times are consistent.
5. **Dramatically lower memory usage:** DXMT uses ~8–12 GB RAM vs D3DMetal\'s ~16 GB — up to a **50% reduction** — making the game viable on 16 GB machines with headroom to spare.

### Measured Performance (October 2026)

| Metric | D3DMetal (`-force-metal`) | DXMT (`-force-d3d11`) |
|---|---|---|
| **RAM Usage** | ~16 GB | ~8–12 GB (fluctuates) |
| **Max Settings FPS** | Playable but lower | **120 fps** |
| **Shader Stutters** | Occasional | Occasional (less frequent) |
| **Upscaling** | DLSS via MetalFX | TAAU / FSR3; DLSS via MetalFX with the NGX fix |
| **Mod Support** | ✅ | ✅ |
| **CPU Cores Used** | ~4 cores | ~4 cores |

> [!NOTE]
> Occasional shader compilation stutters may occur during first-time encounters with new effects or areas. These diminish over time as DXMT\'s shader cache warms up.

> [!TIP]
> **Mod pre-loading:** When using EFMI/3DMigoto character mods (e.g., costume swaps), the mod\'s shader overrides need to be "triggered" by viewing the character or scene for the first time. On the initial encounter, you\'ll see a brief flash of broken/shiny textures as the shader replacement compiles; after that first load the mod renders correctly for the rest of the session.

---

## How It\'s Deployed (the swap into CrossOver)

The custom Wine is built minimal (no graphics libs), so we **surgically swap only the patched modules** into a copy of `CrossOver.app` and let CrossOver provide D3DMetal/Metal + fonts/TLS. This is automated in [scripts/swap-into-crossover.sh](scripts/swap-into-crossover.sh):

1. `cp -a /Applications/CrossOver.app build/CrossOver_patched.app` (must be **26.3**, matching the build).
2. Copy 3 patched modules into `Contents/SharedSupport/CrossOver/lib/wine/`:
   - `x86_64-unix/ntdll.so` (both Rosetta fixes + NtDelayExecution)
   - `x86_64-windows/kernel32.dll` (int3 hack)
   - `x86_64-windows/ntoskrnl.exe` (em-backports)
3. Patch bundle identifier (`CFBundleIdentifier -> com.codeweavers.CrossOvEF`) and seed launcher archives (`Menu Helper.cpbz2` and `Bottle Helper.cpbz2`) so bottle launchers always route to the patched CrossOver.
4. `codesign --force --sign -` swapped Mach-O files; re-seal the outer bundle with ad-hoc signature; `xattr -drs com.apple.quarantine`.
5. Run the game through `CrossOver_Endfield_Patch.app` against the bottle → login screen.

---

## Operational Notes: Graphics Renderer & Game Updates

After the anti-cheat is solved, the remaining day-to-day gotcha is the **graphics renderer**, and game updates make it recur:

- **Endfield runs on DirectX 11 or Vulkan.** It defaults to Vulkan/DX12. DX12 fails under CrossOver 26.3 → **white/blank screen** (`vkd3d` errors `Cannot load DXIL conversion library`; its DXIL/SM6 shaders never compile). Native Vulkan renders through MoltenVK, and the patched app bundles a patched MoltenVK ([graphics-performance.md](graphics-performance.md#the-vulkan-renderer)). **DX11** uses the mature D3DMetal/DXMT path and is the most-tested choice. Set the renderer in the launcher\'s / in-game graphics settings (persists in the game\'s prefs / `Software\\Gryphline\\Endfield`).
- **A game update can reset the renderer back to DirectX 12** → white screen returns. Re-select DirectX 11 (or Vulkan). (This is exactly what happened on 2026-07-15.)
- **Setting the CrossOver backend to D3DMetal (`CX_ACTIVE_GRAPHICS_BACKEND=d3dmetal`) does NOT reroute the game\'s DX12 off `vkd3d`** — verified. It helps DX11 go to D3DMetal, but it will not save you from the game choosing DX12. The game-side DX11 setting is the fix.
- **Do NOT "fix" the white screen by overwriting CrossOver\'s `d3d11/d3d12/dxgi.dll` with the `apple_gptk` copies** — those are only meant to load through CrossOver\'s own D3DMetal backend path; dropping them in as the defaults makes `unityplayer.dll` fail to initialize (**Windows error 1114**, "missing or corrupt"). If you did this, restore the defaults from a stock `CrossOver.app` (`lib/wine/x86_64-windows/`).
- **Launcher vs. direct launch:** the Gryphline launcher sets up the game\'s working directory (and session); launching `Endfield.exe` directly can hit the same 1114 on `unityplayer.dll`. Use the launcher: direct launches are