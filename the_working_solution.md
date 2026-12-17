# The Working Solution

> **Status:** Working, and extended since.  
> **First achieved:** 2026-07-14  
> **Scope:** Arknights: Endfield on Apple Silicon macOS via a custom-patched CrossOver 26.3.

The Working Solution is the first configuration that lets **Arknights: Endfield** run on Apple Silicon Macs under CrossOver — past the VMProtect/TenProtect protector, past the ACE anti-cheat, and through to the game's login screen. It was universally considered impossible at the time (CodeWeavers rated Endfield "Installs, Will Not Run"), and it works.

This page documents how the solution works, what it contains, how to deploy it, and how to reproduce it from scratch.

---

## What Works

| Component | Status | Notes |
|---|---|---|
| VMProtect/TenProtect "tpshell" protector (`EndfieldBase.dll`) | ✅ Working | Stage 1 cleared — the protector runs and ACE loads. |
| ACE anti-cheat | ✅ Fully passes | `ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys`; no more driver-error-13. |
| Unity engine (`unityplayer.dll`, `GameAssembly.dll`) | ✅ Loads and initializes | Endfield is **Unity IL2CPP**, not Unreal Engine 5. |
| Graphics via Apple D3DMetal | ✅ Working | `using d3dmetal as the graphics backend`. |
| Login screen | ✅ Renders | The game is playable to the point of account login. |
| ACE thread abort on `PsGetProcessExitStatus` | ⚠️ Non-fatal residual | Not part of the em-backports; the game reaches login regardless. A trivial stub is a clean follow-up. |

---

## Architecture Overview

The solution combines two novel Rosetta 2 signal-handling fixes with a port of the Linux dw-proton anti-cheat patches, surgically swapped into a copy of CrossOver 26.3.

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Protector["Protector: VMProtect / TenProtect (tpshell)"]
    Protector -->|"0F 1F multi-byte NOPs"| Fix1["Rosetta Fix 1: decode & skip NOP faults"]
    Fix1 --> ACE["ACE anti-cheat (kernel driver)"]
    ACE -->|"mov cr3 privileged probe"| Fix2["Rosetta Fix 2: deliver EXCEPTION_PRIV_INSTRUCTION"]
    Protector -->|"KiUser*Dispatcher hooking"| Spoof["kernel32.dll int3 dispatcher spoof (dw-proton)"]
    ACE -->|"Kernel routines"| Ntoskrnl["ntoskrnl.exe: em-backports (dw-proton)"]
    ACE -->|"Timing checks"| QPC["ntdll.so: NtDelayExecution via QPC (dw-proton)"]
    Game --> Unity["Unity engine renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| D3DMetal["D3DMetal / DXMT → Metal"]
    D3DMetal --> GPU["Apple Silicon GPU (Metal)"]
```html

---

## The Two Novel Discoveries: Rosetta 2 Bug Fixes

Both fixes live in `dlls/ntdll/unix/signal_x86_64.c`, Wine's x86_64 Unix signal handler (`segv_handler`, the `TRAP_x86_PRIVINFLT` case), alongside CrossOver's existing `handle_cet_nop`/`emulate_xgetbv` hacks. They are packaged in [`patches/x64/stage1-macos/`](../../patches/x64/stage1-macos/).

### Bug 1: Rosetta Faults on a Plain NOP (`0F 1F`)

**Problem.** VMProtect emits multi-byte `0F 1F` NOPs pervasively (100,000+ per launch). For example, `0F 1F C1` is `nop ecx`. On real x86 hardware these are valid no-ops. Under Rosetta 2, some forms raise an illegal-instruction fault. CrossOver's `handle_cet_nop` already skipped CET-space `0F 1E` (RDSSP) NOPs that Rosetta wrongly faults on, but it had **no case for `0F 1F`**. Each fault fell through to `c000001d` (`EXCEPTION_ILLEGAL_INSTRUCTION`), triggering the protector's SEH handler, which collided during unwind and caused a stack overflow before the game loaded.

**Fix.** Add a `case 0x1F` to `handle_cet_nop` that decodes the multi-byte NOP's length (ModRM, optional SIB, optional displacement) and advances `RIP` past it. A `0F 1F /0` NOP has **zero side effects**, so skipping it is semantically exact and safe.

**Result.** `c000001d` faults drop to zero; the protector runs and ACE fully loads (`ACE-Base64.dll`, `ACE-Setup64.exe`, `ACE-Service64.exe`, and kernel driver `ACE-BASE.sys` registering `\\Device\\ACE-BASE`).

### Bug 2: Rosetta Mis-classifies a Privileged Instruction (`mov reg, cr3`)

**Problem.** The ACE kernel driver reads the `CR3` control register (`mov rbx, cr3`) as an anti-VM probe. On real x86 hardware (and under Wine on Linux) this raises a General Protection Fault (`#GP`) in user space, which Wine translates to `EXCEPTION_PRIV_INSTRUCTION`; ACE's SEH handler catches it and continues. Under Rosetta 2, the instruction raises an *invalid opcode* fault instead, so Wine delivered `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed its check, and aborted with **"driver error 13"**.

**Fix.** In the illegal-instruction path, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, check the faulting instruction with Wine's existing `is_privileged_instr()`. If it is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION`, matching Linux behavior.

**Result.** ACE's anti-VM check passes; the driver-error-13 abort is eliminated.

> **Both fixes are general CrossOver-on-Apple-Silicon bugs.** They affect any VMProtect/TenProtect- or kernel-anti-cheat-protected title (cf. WineHQ Bug 45083) and are worth upstreaming to CodeWeavers.

---

## The Complete Patch Set

Applied to CrossOver 26.3's Wine 11.0 (`build/wine-src`):

| File | Origin | Purpose |
|---|---|---|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — this project** ([`patches/x64/stage1-macos/`](../../patches/x64/stage1-macos/)) | `0F 1F` NOP-skip **+** privileged-instruction (`mov cr3`) → `PRIV_INSTRUCTION`. The two Rosetta fixes. |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof (fired 2×). |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC (timing sensitivity). |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports that ACE's driver calls. |
| `dlls/win32u/vulkan.c` | Build fix | `SONAME_LIBVULKAN` fallback (minimal build compiles). |

Patches: [`patches/x64/stage1-macos/`](../../patches/x64/stage1-macos/) (the Rosetta fixes) + [`patches/x64/stage2-dwproton/`](../../patches/x64/stage2-dwproton/) (the dw-proton set).

The `signal_x86_64.c` patch also contains an optional `CWC-ILLEGAL-INSTR` debug `ERR` line — harmless (fires 0×), remove for production.

---

## Deployment: Swapping into CrossOver

The custom Wine is built **minimal** (no graphics libraries), so the project **surgically swaps only the patched modules** into a copy of `CrossOver.app` and lets CrossOver provide D3DMetal/Metal, fonts, and TLS. This is automated in [`scripts/swap-into-crossover.sh`](../../scripts/swap-into-crossover.sh).

### Prerequisites

- CrossOver **26.3** installed and licensed (the swapped modules must match its Wine ABI).
- The patched Wine modules built from this repository (see [Reproducing from Scratch](#reproducing-from-scratch)).
- Apple Silicon Mac, macOS 15 or newer, Rosetta 2 installed.

### Step-by-Step Procedure

1. **Copy CrossOver** (the original is never touched):
   ```bash
   cp -a /Applications/CrossOver.app build/CrossOver_patched.app
```bash

2. **Copy the three patched modules** into `Contents/SharedSupport/CrossOver/lib/wine/`:
  - `x86_64-unix/ntdll.so` — both Rosetta fixes + `NtDelayExecution`
  - `x86_64-windows/kernel32.dll` — int3 hack
  - `x86_64-windows/ntoskrnl.exe` — em-backports

3. **Change the bundle identifier** (`CFBundleIdentifier → com.codeweavers.CrossOvEF`) and patch the seed launcher archives (`Menu Helper.cpbz2` and `Bottle Helper.cpbz2`) so bottle launchers always route to the patched CrossOver.

4. **Code-sign and re-seal:**
   ```bash
   codesign --force --sign - <swapped Mach-O files>
   codesign --force --sign - --preserve-metadata=entitlements build/CrossOver_patched.app
   xattr -drs com.apple.quarantine build/CrossOver_patched.app
```bash

5. **Verify before first launch:**
   ```bash
   codesign --verify --deep --strict build/CrossOver_patched.app
```bash

6. **Move into place** and run the game through `CrossOver_Endfield_Patch.app` against the `Arknights Endfield` bottle.

### Bundle Identifier Separation

If the patched app keeps `com.codeweavers.CrossOver`, macOS Launch Services considers both apps interchangeable. Bottle-created launchers may delegate to the original `CrossOver.app`, bypassing the patched Wine modules and causing an instant crash. Changing the identifier to `com.codeweavers.CrossOvEF` (same byte length as the stock identifier) isolates the patched environment.

### Code Signing Notes

- Nested binaries keep CodeWeavers' Developer ID signatures.
- The swapped PE modules (`kernel32.dll`, `ntoskrnl.exe`) need no signature of their own — stock CrossOver's PE files have none; the bundle seal covers them.
- GPTK's `D3DMetal.framework` / `libd3dshared.dylib` keep Apple's signature when copied with `ditto --noextattr`.
- Replace swapped files with `mv` + `cp` rather than overwriting in place, and do not launch the bundle before it verifies — a failed first launch tags the bundle and blocks further edits.

---

## Reproducing from Scratch

```bash

# 1. Build the patched Wine

./scripts/build-wine.sh all

# Or step by step:

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, pkgconf, ccache
./scripts/build-wine.sh fetch      # Download CrossOver 26.3.0 source (~150 MB), verify SHA-256
./scripts/build-wine.sh apply      # git apply the 53 patches under patches/x64/
./scripts/build-wine.sh configure  # 64-bit-only x86_64 configure
./scripts/build-wine.sh build      # make -j, only the modules that get swapped

# 2. Apply all patches

git apply patches/x64/stage1-macos/*.patch patches/x64/stage2-dwproton/*.patch

# 3. Rebuild, then swap into CrossOver

./scripts/swap-into-crossover.sh
```text

Full build details are in [04 — Building CrossOver's Wine from source](project-information/04-building-crossover-wine.md).

---

## Graphics Renderer & Game Updates

After the anti-cheat is solved, the remaining day-to-day concern is the **graphics renderer**, and game updates can make it recur.

### Renderer Options

Endfield runs on **DirectX 11 or Vulkan**. It defaults to Vulkan/DX12:

| Renderer | Status under CrossOver 26.3 |
|---|---|
| **DirectX 11** | ✅ Works — the mature D3DMetal/DXMT path; most-tested choice. |
| **Vulkan** | ✅ Works through MoltenVK; patched MoltenVK 1.4.2 fixes swapchain-recreation black screens. |
| **DirectX 12** | ❌ Fails — `vkd3d` cannot compile the game's DXIL/SM6 shaders → white/blank screen. |

### Game Updates Reset the Renderer

A game update can reset the renderer back to **DirectX 12**, causing the white screen to return. Re-select **DirectX 11** (or Vulkan) in the launcher's or in-game graphics settings. The setting persists in the game's preferences (`Software\\Gryph
