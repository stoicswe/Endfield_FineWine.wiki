# The Working Solution

> **Status:** ✅ **Working** — Arknights: Endfield runs on Apple Silicon macOS under a custom-patched CrossOver Wine, past the VMProtect/TenProtect protector, past the **ACE (Anti-Cheat Expert)** anti-cheat, rendering through Apple's **D3DMetal**, to the login screen and gameplay.
>
> This page documents the engineering breakthrough that made Endfield playable on macOS — a result previously considered impossible (CodeWeavers rated it *"Installs, Will Not Run"*). It is part of the **How It Works** section of the Endfield_FineWine wiki.

---

## Overview

On **2026-07-14**, Arknights: Endfield was confirmed running on Apple Silicon macOS under a custom-patched CrossOver Wine. The solution combines **two novel Rosetta 2 signal-handling fixes** with a port of the Linux **dw-proton** anti-cheat patches, deployed via a surgical module swap into CrossOver 26.3.

> **Engine correction:** Runtime module analysis proved Endfield is **Unity IL2CPP**, not Unreal Engine 5 as earlier research assumed.

### What Works

| Component | Status | Details |
|---|---|---|
| VMProtect / TenProtect ("tpshell") | ✅ Fixed | `EndfieldBase.dll` protector runs without crashing |
| ACE Anti-Cheat | ✅ Fully passes | `ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys`; no more driver-error-13 |
| Unity Engine | ✅ Loads | `unityplayer.dll` and `GameAssembly.dll` initialize |
| Graphics | ✅ D3DMetal | `using d3dmetal as the graphics backend` |
| Login screen | ✅ Renders | Game is playable to account login |
| Residual issue | ⚠️ Non-fatal | One ACE thread aborts on `ntoskrnl.exe.PsGetProcessExitStatus`; the game reaches login regardless |

---

## The Two Novel Discoveries

Both fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (Wine's x86_64 Unix signal handler, `segv_handler`). They fix bugs in how Apple's **Rosetta 2** translates and raises CPU exceptions for x86_64 instructions on ARM64 hardware.

### Fix 1: Rosetta faults on a multi-byte NOP (`0F 1F`)

**Problem:** VMProtect emits multi-byte `0F 1F` NOP instructions by the hundreds of thousands (e.g. `0F 1F C1` = `nop ecx`). On standard x86 hardware these are valid no-ops with zero side effects. Under Rosetta 2, some forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling. This produced an infinite SEH recursive fault loop ("collided unwind") and stack overflow before the game even loaded.

**Fix:** When an illegal-instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, and displacement) and increment `RIP` past the instruction. A `0F 1F /0` NOP has **zero side effects**, so skipping it is semantically exact and safe.

**Result:** VMProtect executes smoothly without crashing. The protector runs and ACE loads.

### Fix 2: Rosetta mis-classifies privileged instructions (`mov reg, cr3`)

**Problem:** The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues. Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.

**Fix:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.

**Result:** ACE's anti-VM check passes completely.

> Both are **general CrossOver-on-Apple-Silicon bugs** — they affect any VMProtect/TenProtect/kernel-anti-cheat title (cf. WineHQ Bug 45083) and are worth upstreaming to CodeWeavers.

---

## The Complete Patch Set

Applied to CrossOver 26.3's Wine 11.0 (`build/wine-src`): **8 files, ~394 lines**.

| File | Origin | Purpose |
|---|---|---|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — our fixes** | `0F 1F` NOP-skip **+** privileged-instruction (`mov cr3`) → `PRIV_INSTRUCTION`. The two Rosetta fixes. |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof (fired 2×). |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC (timing). |
| `dlls/ntoskrnl.exe/ntoskrnl.c` | dw-proton | 17 `ntoskrnl.exe` em-backports ACE's driver calls. |
| `dlls/ntoskrnl.exe/ntoskrnl.exe.spec` | dw-proton | Export declarations for the backported functions. |
| `dlls/ntoskrnl.exe/ntoskrnl_private.h` | dw-proton | Internal headers for the backports. |
| `dlls/ntoskrnl.exe/sync.c` | dw-proton | Synchronization primitives for the backports. |
| `dlls/win32u/vulkan.c` | build fix | `SONAME_LIBVULKAN` fallback (minimal build compiles). |

Patch locations:
- `patches/x64/stage1-macos/` — the Rosetta fixes
- `patches/x64/stage2-dwproton/` — the dw-proton set

The `signal_x86_64.c` patch also contains an optional `CWC-ILLEGAL-INSTR` debug `ERR` line — harmless (fires 0×), remove for production.

---

## How It's Deployed (Swap Into CrossOver)

The custom Wine is built **minimal** (no graphics libs), so we **surgically swap only the patched modules** into a copy of `CrossOver.app` and let CrossOver provide D3DMetal/Metal + fonts/TLS. This is automated in [`scripts/swap-into-crossover.sh`](../scripts/swap-into-crossover.sh).

### Automated Deployment

```bash
./scripts/swap-into-crossover.sh
```bash

This:
1. Copies `/Applications/CrossOver.app` into a staging folder (must be **26.3**, matching the build).
2. Swaps in the 3 patched modules.
3. Patches the bundle identifier (`CFBundleIdentifier → com.codeweavers.CrossOvEF`) and seeds launcher archives (`Menu Helper.cpbz2` and `Bottle Helper.cpbz2`) so bottle launchers always route to the patched CrossOver.
4. Code-signs swapped Mach-O files; re-seals the outer bundle with an ad-hoc signature; removes quarantine attributes.
5. Moves the result into place as `/Applications/CrossOver_Endfield_Patch.app`.

### Manual Deployment (Audit / Understanding)

If you prefer to do it by hand:

```bash

# 1. Copy CrossOver (must be 26.3) so the original stays intact

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# 2. Swap the 3 patched modules (move originals aside as backups)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# 3. ntdll.so needs CrossOver's lib64 rpath (cxcompatdb -> gnutls -> D3DMetal)

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 4. Re-seal the outer bundle ad-hoc and verify BEFORE first launch

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> **Why re-seal instead of stripping the seal:** Stripping the signature causes macOS to SIGKILL every binary inside the bundle on first launch (exit 137, "damaged and can't be opened"). Re-sealing the outer bundle ad-hoc while preserving nested CodeWeavers signatures is the verified recipe.

### Patched Module Contents

| Patched Module | Contains |
|---|---|
| `lib/wine/x86_64-unix/ntdll.so` | the two Rosetta signal fixes + `NtDelayExecution` QPC timing |
| `lib/wine/x86_64-windows/kernel32.dll` | the `KiUser*Dispatcher` int3 spoof |
| `lib/wine/x86_64-windows/ntoskrnl.exe` | the 17 `ntoskrnl.exe` em-backports |

---

## Reproduce From Scratch

```bash

# 1. Clone the repository

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# 2. Build the patched Wine (one shot: deps -> fetch -> apply patches -> configure -> build)

./scripts/build-wine.sh all

# 3. Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh

# 4. Create the bottle and install the game

./scripts/create-bottle.sh

# 5. Run the game from the patched app

open /Applications/CrossOver_Endfield_Patch.app
```bash

### Build Steps Individually

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download Cross
