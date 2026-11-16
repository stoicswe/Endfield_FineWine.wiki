# The Working Solution

> **Status:** ✅ Working — Arknights: Endfield runs on Apple Silicon macOS under a custom-patched CrossOver Wine, past the VMProtect/TenProtect protector, past the ACE anti-cheat, rendering through Apple's D3DMetal, to the login screen.
>
> **Date achieved:** 2026-07-14
> **Verified on:** Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 (macOS 26.5), and base M4 with 16 GB (playable, memory-limited)

This page documents the complete working solution for running **Arknights: Endfield** on Apple Silicon macOS. It covers the two novel Rosetta 2 bug fixes, the patched module set, deployment into CrossOver, and the operational lessons learned after the game first reached the login screen.

> **What this is:** a set of patches to CrossOver's (LGPL) Wine, plus scripts and documentation to build and deploy them. It does **not** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.
>
> **Scope & ethics:** own the game; this is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE)). Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## Table of Contents

1. [Overview](#overview)
2. [What Works](#what-works)
3. [How It Works Under the Hood](#how-it-works-under-the-hood)
  - [The Two Novel Rosetta 2 Discoveries](#the-two-novel-rosetta-2-discoveries)
  - [The Complete Patch Set](#the-complete-patch-set)
  - [Deployment Architecture](#deployment-architecture)
4. [Step-by-Step: Reproduce from Scratch](#step-by-step-reproduce-from-scratch)
5. [Operational Notes: Graphics Renderer & Game Updates](#operational-notes-graphics-renderer--game-updates)
6. [The 2026-07-16 Regression: ntdll.so rpath (SOLVED)](#the-2026-07-16-regression-ntdllso-rpath-solved)
7. [Troubleshooting](#troubleshooting)
8. [Related Documentation](#related-documentation)
9. [Follow-ups & Future Work](#follow-ups--future-work)

---

## Overview

Arknights: Endfield was previously rated **"Installs, Will Not Run"** on macOS by CodeWeavers, and the community consensus was that CrossOver + Endfield was impossible. The game was blocked by three independent layers:

1. **VMProtect / TenProtect ("tpshell") protector layer** (`EndfieldBase.dll`)
2. **ACE (Anti-Cheat Expert) Anti-Cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, and kernel driver `ACE-BASE.sys`)
3. **Graphics translation pipeline** (Unity IL2CPP rendering via D3DMetal / DirectX 11)

The solution combines **two novel Rosetta 2 signal handling fixes**, a port of the Linux **dw-proton** anti-cheat patches, dynamic linker `LC_RPATH` corrections, and surgical module replacement into CrossOver.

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

---

## What Works

| Component | Status | Notes |
|-----------|--------|-------|
| VMProtect/TenProtect "tpshell" protector (`EndfieldBase.dll`) | ✅ Fixed | Rosetta 2 NOP-skip clears stage 1 |
| ACE anti-cheat fully passes | ✅ Fixed | `ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys`; no more driver-error-13 |
| Unity engine (`unityplayer.dll`, `GameAssembly.dll`) | ✅ Loads | Initializes correctly |
| Graphics via Apple D3DMetal | ✅ Working | `using d3dmetal as the graphics backend` |
| Login screen renders | ✅ Working | Game is playable to the point of account login |

> **Engine correction:** Runtime modules prove Endfield is **Unity IL2CPP**, not Unreal Engine 5 as earlier research suggested.

> [!NOTE]
> One non-fatal residual remains: an ACE thread aborts on `ntoskrnl.exe.PsGetProcessExitStatus`. The dw-proton maintainer noted this abort "isn't really related" to the blocker — it's not in the em-backports. The game reaches login regardless. A trivial stub is a clean follow-up.

---

## How It Works Under the Hood

### The Two Novel Rosetta 2 Discoveries

Both core fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (in Wine's x86_64 Unix signal handler). They fix bugs in how Apple's **Rosetta 2** translates and raises CPU exceptions for x86_64 instructions on ARM64 hardware.

#### Bug 1: Rosetta faults on a multi-byte NOP (`0F 1F`)

**Problem:** VMProtect emits multi-byte `0F 1F` NOPs by the hundreds of thousands (e.g. `0F 1F C1` = `nop ecx`). Under standard x86 hardware, these are valid no-op instructions with zero side effects. Under Rosetta 2, some forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling. This resulted in an infinite SEH recursive fault loop ("collided unwind") and stack overflow before the game even loaded.

**Fix:** When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, and displacement) and increment `RIP` past the instruction.

**Result:** VMProtect executes smoothly without crashing.

#### Bug 2: Rosetta mis-classifies privileged instructions (`mov reg, cr3`)

**Problem:** The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues. Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.

**Fix:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

**Result:** ACE's anti-VM check passes completely.

> [!TIP]
> Both are **general CrossOver-on-Apple-Silicon bugs** (they affect any VMProtect/TenProtect/kernel-anti-cheat title, cf. WineHQ Bug 45083) and are worth upstreaming to CodeWeavers.

### The Complete Patch Set

Applied to CrossOver 26.3's Wine 11.0 (`build/wine-src`):

| File | Origin | Purpose |
|------|--------|---------|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — our fixes** | `0F 1F` NOP-skip **+** privileged-instruction (`mov cr3`) → `PRIV_INSTRUCTION`. The two Rosetta fixes. |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof (fired 2×). |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC (timing). |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports ACE's driver calls. |
| `dlls/win32u/vulkan.c` | build fix | `SONAME_LIBVULKAN` fallback (minimal build compiles). |

Patches: [`patches/x64/stage1-macos/`](../patches/x64/stage1-macos/) (our Rosetta fixes) + [`patches/x64/stage2-dwproton/`](../patches/x64/stage2-dwproton/) (dw-proton set). The `signal_x86_64.c` patch also contains an optional `CWC-ILLEGAL-INSTR` debug `ERR` line — harmless (fires 0×), remove for production.

### Deployment Architecture

The custom Wine is built **minimal** (no graphics libs), so we **surgically swap only the patched modules** into a copy of `CrossOver.app` and let CrossOver provide D3DMetal/Metal + fonts/TLS. This is automated in [`scripts/swap-into-crossover.sh`](../scripts/swap-into-crossover.sh):

1. `cp -a /Applications/CrossOver.app build/CrossOver_patched.app` (must be **26.3**, matching the build).
2. Copy 3 patched modules into `Contents/SharedSupport/CrossOver/lib/wine/`:
  - `x86_64-unix/ntdll.so` (both Rosetta fixes + NtDelayExecution)
  - `x86_64-windows/kernel32.dll` (int3 hack)
  - `x86_64-windows/ntoskrnl.exe` (em-backports)
3. Patch bundle identifier (`CFBundleIdentifier -> com.codeweavers.CrossOvEF`) and seed launcher archives (`Menu Helper.cpbz2` and `Bottle Helper.cpbz2`) so bottle launchers always route to the patched CrossOver.
4. `codesign --force --sign -` swapped Mach-O files; re-seal the outer bundle with ad-hoc signature; `xattr -drs com.apple.quarantine`.
5. Run the game through `CrossOver_Endfield_Patch.app` against the bottle → login screen.

#### The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (e.g., `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

dyld resolves rpaths through the calling binary (`ntdll.so`). Because our minimal build did not carry the custom rpath, `cxcompatdb.so` would silently fail to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

Our scripts bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`, ensuring D3DMetal initializes correctly.

---

## Step-by-Step: Reproduce from Scratch

### Prerequisites

| Requirement | Details |
|-------------|---------|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4 |

### Step 1: Build the patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# One shot: deps -> fetch source -> apply patches -> configure -> build

./scripts/build-wine.sh all
```bash

Or step by step:

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w6
