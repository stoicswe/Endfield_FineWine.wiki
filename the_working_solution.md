# The Working Solution

## How Arknights: Endfield Runs on Apple Silicon Mac

This page explains the complete technical solution that allows **Arknights: Endfield** to run on Apple Silicon macOS through a custom-patched CrossOver Wine. The solution combines two novel Rosetta 2 bug fixes, a port of the Linux dw-proton anti-cheat patches, surgical module replacement, and graphics translation optimizations.

> **Status:** ✅ Working — verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 with 16 GB (playable, memory-limited).

---

## Table of Contents

1. [The Problem](#the-problem)
2. [The Two Novel Rosetta 2 Bug Fixes](#the-two-novel-rosetta-2-bug-fixes)
3. [The Complete Patch Set](#the-complete-patch-set)
4. [How It's Deployed: The Module Swap](#how-its-deployed-the-module-swap)
5. [Graphics Translation Pipeline](#graphics-translation-pipeline)
6. [Step-by-Step: Building and Deploying](#step-by-step-building-and-deploying)
7. [Why This Works: The Architecture](#why-this-works-the-architecture)
8. [Troubleshooting](#troubleshooting)

---

## The Problem

Arknights: Endfield was universally considered impossible to run on macOS. CodeWeavers rated it *"Installs, Will Not Run"* and the community consensus was that CrossOver + Endfield could not work. The game was blocked by three independent layers:

1. **VMProtect / TenProtect ("tpshell") protector layer** (`EndfieldBase.dll`) — anti-tamper that runs before the game loads
2. **ACE (Anti-Cheat Expert) Anti-Cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, and kernel driver `ACE-BASE.sys`)
3. **Graphics translation pipeline** (Unity IL2CPP rendering via D3DMetal / DirectX 11)

The solution had to address all three without bypassing anti-cheat — it adjusts the CrossOver environment to allow Endfield's anti-cheat services to run uninterrupted.

---

## The Two Novel Rosetta 2 Bug Fixes

Both core fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (in Wine's x86_64 Unix signal handler). They fix bugs in how Apple's **Rosetta 2** translates and raises CPU exceptions for x86_64 instructions on ARM64 hardware.

### Bug 1: Rosetta faults on a multi-byte NOP (`0F 1F`)

**Problem:** VMProtect emits multi-byte `0F 1F` NOPs by the hundreds of thousands (e.g., `0F 1F C1` = `nop ecx`). Under standard x86 hardware, these are valid no-op instructions with zero side effects. Under Rosetta 2, some forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling. This resulted in an infinite SEH recursive fault loop ("collided unwind") and stack overflow before the game even loaded.

**Fix:** When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, and displacement) and increment `RIP` past the instruction.

**Result:** VMProtect executes smoothly without crashing. The protector runs, and ACE fully loads.

### Bug 2: Rosetta mis-classifies privileged instructions (`mov reg, cr3`)

**Problem:** The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues. Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.

**Fix:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

**Result:** ACE's anti-VM check passes completely.

> **Why this matters generally:** These are Rosetta-2 NOP-handling and privileged-instruction classification gaps that affect *any* VMProtect/TenProtect-protected game under CrossOver on Apple Silicon (cf. WineHQ Bug 45083). The fixes belong upstream in CrossOver's signal handling code.

---

## The Complete Patch Set

The patch set is applied to CrossOver 26.3's Wine 11.0 (`build/wine-src`):

| File | Origin | Purpose |
|---|---|---|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — our fixes** | `0F 1F` NOP-skip **+** privileged-instruction (`mov cr3`) → `PRIV_INSTRUCTION`. The two Rosetta fixes. |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof (fired 2×). |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC (timing). |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports ACE's driver calls. |
| `dlls/win32u/vulkan.c` | build fix | `SONAME_LIBVULKAN` fallback (minimal build compiles). |

Patches are organized in:
- [`patches/x64/stage1-macos/`](../patches/x64/stage1-macos/) — our Rosetta fixes
- [`patches/x64/stage2-dwproton/`](../patches/x64/stage2-dwproton/) — dw-proton set

---

## How It's Deployed: The Module Swap

Instead of compiling and replacing the entire monolithic CrossOver app (which bundles proprietary components, custom Clang builds, and graphics runtimes), we build a **minimal 64-bit-only Wine** and swap **only three core modules**:

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

### The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (e.g., `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

dyld resolves rpaths through the calling binary (`ntdll.so`). Because our minimal build did not carry the custom rpath, `cxcompatdb.so` would silently fail to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

Our scripts bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`, ensuring D3DMetal initializes correctly.

### Automated Deployment

```bash
./scripts/swap-into-crossover.sh
```bash

This script:
1. Copies `/Applications/CrossOver.app` into a staging folder
2. Swaps in the patched modules (plus GPTK4's D3DMetal if `GPTK_DIR` points at it)
3. Re-seals the whole bundle with an ad-hoc signature
4. Verifies the signature
5. Moves it into place as `/Applications/CrossOver_Endfield_Patch.app`

---

## Graphics Translation Pipeline

### Recommended Configuration

| Setting | Value |
|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) — **highly recommended** |
| **Upscaling** | **TAAU** or **AMD FSR3** on stock DXMT; **DLSS via MetalFX** with the NGX fix |
| **Mods (EFMI)** | ✅ Loads and works |

### Backend Comparison

| Backend | Flag | Rendering | Mods (EFMI) | Performance | Notes |
|---|---|---|---|---|---|
| **DXMT** | `-force-d3d11` | ✅ Full 3D | ✅ Working | ⭐ Best | **Recommended.** Smooth, fast, with GPTK4 patch |
| **D3DMetal** | `-force-metal` | ✅ Full 3D | ✅ Working | 🔶 Slower | Works but noticeably lower FPS than DXMT path |
| **D3DMetal** | `-force-d3d11` | ✅ Full 3D | ✅ Working | 🔶 OK | Functional but DXMT outperforms it |
| **DXMT** | *(no flag)* | ⚠️ 2D only | ❌ N/A | N/A | Black/grey screen — no 3D rendering without flag |
| **DXVK** | `-force-d3d11` | ⚠️ Partial | ❌ Fails | 🔴 Slow | Heavy shader compilation stutter, EFMI won't load |
| **DirectX 12** | N/A | ❌ Broken | ❌ N/A | N/A | `Cannot load DXIL conversion library` — white screen |

### DLSS under DXMT

DXMT's `nvngx.dll` already implements DLSS upscaling through **MetalFX Temporal**. In CrossOver 26.3's bundled DXMT 0.80, Endfield hits a parameter-conversion bug: the game stores input textures through `SetVoidPointer`, while `NVSDK_NGX_D3D11_EvaluateFeature` retrieves them as `ID3D11Resource *`. The missing conversion in `castable()` makes that lookup fail, producing `NGX: missing evaluation parameter Color` and a black scene.

- **Stock CrossOver 26.3 / DXMT 0.80:** use **TAAU** or **AMD FSR3**
- **DXMT with the NGX fix:** DLSS upscaling has been tested working in Endfield's D3D11 path

GPTK updates affect the separate D3DMetal backend; this DXMT fix belongs in `nvngx.dll`.

### Why DXMT + `-force-d3d11` Wins

1. **Thinner translation layer:** DXMT maps D3D11 API calls almost 1:1 to Metal, avoiding the heavier abstraction that D3DMetal introduces
2. **GPTK4 synergy:** The Game Porting Toolkit v4 patch improves Metal shader compilation and resource management, which benefits DXMT's direct pipeline more than D3DMetal's internal pipeline
3. **Mod compatibility:** EFMI's 3DMigoto `d3d11.dll` wrapper correctly chains through DXMT's D3D11 implementation
4. **Stable frame pacing:** No shader compilation stutter (unlike DXVK), and frame times are consistent
5. **Dramatically lower memory usage:** DXMT uses ~8–12 GB RAM vs D3DMetal's ~16 GB — up to a **50% reduction**

---

## Step-by-Step: Building and Deploying

### Prerequisites

| Requirement | Details |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4 |

### Cloning and Building Locally

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# 1. Build the patched Wine (deps -> fetch -> patch -> configure -> build)

./scripts/build-wine.sh all

# 2. Deploy into a copy of CrossOver -> /Applications/CrossOver_Endfield_Patch.app

./scripts/swap-into-crossover.sh

# 3. Create the "Arknights Endfield" bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

./scripts/create-bottle.sh
```sql

### Running the Game

1. Open `/Applications/CrossOver_Endfield_Patch.app` — **NOT** the stock CrossOver app
2. Select the **Arknights Endfield** bottle
3. Set bottle backend to DXMT (`CX_GRAPHICS_BACKEND=dxmt`)
4. In the Gryphline launcher: dropdown next to Start → **"Launch with DirectX 11"**
5. Or add `-force-d3d11` flag

> **GPTK4 is optional for DXMT;** it upgrades the separate D3DMetal backend. Stock DXMT: use TAAU or FSR3. DLSS needs the DXMT NGX fix.

### Fresh Installs: Order Matters

> [!IMPORTANT]
> **Patch CrossOver first, then create the bottle and install the Gryphline launcher from the patched app.** CrossOver stamps every program launcher it creates with the bundle identifier of the CrossOver that created it, so a bottle or launcher made in the stock app keeps opening the **stock** CrossOver. Delete launchers the stock app created (`~/Applications/CrossOver/…`) and re-create them from the patched copy.

---

## Why This Works: The Architecture

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking (tpshell workaround)| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal translation)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```javascript

### The Three-Layer Solution

1. **Layer 1 — Protector Compatibility (Rosetta Fixes):** VMProtect's `0F 1F` NOPs and privileged instruction probes are handled by the two novel Rosetta 2 signal fixes in `signal_x86_64.c`

2. **Layer 2 — Anti-Cheat Compatibility (dw-proton Port):** The `KiUser*Dispatcher` int3 spoof defeats tpshell's dispatcher hooking. The 17 `ntoskrnl.exe` backports satisfy ACE's kernel driver API requirements. The QPC timing fix handles ACE's timing sensitivity checks.

3. **Layer 3 — Graphics Translation (DXMT/D3DMetal):** The game's DirectX 11 rendering is translated to Metal through DXMT (recommended) or D3DMetal, with optional GPTK4 upgrade for the D3DMetal backend.

---

## Troubleshooting

### Common Issues

**"CrossOver
