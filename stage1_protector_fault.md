# Stage 1 Protector Fault — FineWine Wiki Documentation

## Overview

This documentation covers the **Stage 1 Protector Fault** investigation and resolution for Arknights: Endfield on Apple Silicon macOS. This was the primary blocker that prevented the game from launching on CrossOver/macOS, resolved through two Rosetta 2 signal-handling fixes.

> **Status (2026-12-10):** ✅ Solved — The protector fault is fixed, and Endfield reaches the login screen on macOS under patched CrossOver 26.3. The two Rosetta 2 fixes are general CrossOver-on-Apple-Silicon bugs and are worth reporting to CodeWeavers (WineHQ bug 45083 is the reference).

---

## 1. The Problem

### 1.1 Initial Failure Signature

On stock CrossOver 26.3 (Wine 11.0) running under Rosetta 2, Endfield failed to launch with a **protector exception-dispatch loop** in `EndfieldBase.dll` (Tencent TenProtect "tpshell"):

```bash
seh:dispatch_exception code=c0000005 (EXCEPTION_ACCESS_VIOLATION) flags=0 addr=00000000006CD268
dispatch_exception  info[0]=0000000000000008     # execute-access fault
seh:unwind_exception_handler detected collided unwind
err:virtual:virtual_setup_exception stack overflow 1984 bytes
```python

The game crashed after ~273 iterations of `c0000005` execute faults, with the protector's SEH handler re-entering itself indefinitely.

### 1.2 Why This Mattered

This was the **single most important blocker** — no ACE anti-cheat modules ever loaded, because the protector crashed first. CodeWeavers rated Endfield "Installs, Will Not Run" on macOS, and the community consensus was that CrossOver + Endfield could not work.

---

## 2. Root Cause Discovery

### 2.1 The Faulting Instruction

Instrumentation captured the exact faulting instruction:

```text
0f 1f c1   =   nop ecx   (multi-byte NOP, group 0F 1F /0)
```text

VMProtect emits these multi-byte NOPs pervasively (23,227 of them fire in one launch). **Rosetta 2 raises an illegal-instruction fault on a plain NOP** that CrossOver's existing `handle_cet_nop` hack doesn't cover — it only handles `0F 1E` (RDSSP) NOPs.

### 2.2 The Collided-Unwind Loop

The protector's SEH handler at `EndfieldBase.dll+0x4b02d0` catches the fault, but under Wine's exception dispatch it **re-enters itself repeatedly** — the log prints `unwind_exception_handler detected collided unwind` and re-invokes the same handler over and over, nesting exception frames until stack exhaustion (~273 frames).

### 2.3 Why Linux Worked but macOS Didn't

Both platforms relocate the protector into the `0x6FFFxxxx` region, so "it got relocated" isn't the differentiator. The macOS-specific factors that broke the protector:

1. **Rosetta 2 translation of exception-based control flow** — VMProtect deliberately triggers execute-faults and drives control through SEH. Rosetta's x86_64→arm64 translation of self-modifying code, DEP/execute faults, and exception delivery may produce the bad `0x6CD268` target where native x86_64 Linux does not.

2. **Wine-on-macOS exception delivery (Mach exceptions / BSD signals) vs Linux signals** — The `collided unwind` loop is generic Wine ntdll unwind code; macOS's exception-delivery path through `winemac`/Mach may mishandle the protector's rapid re-fault where Linux's signal path recovers.

3. **Preferred-base contention specific to CrossOver's macOS address space** — Though Linux relocates it too, the constant `0x6CD268` may be derived from assumptions that hold only at the preferred base under certain relocation patterns.

---

## 3. The Fix — Two Rosetta 2 Bug Fixes

Both fixes are in `dlls/ntdll/unix/signal_x86_64.c`, Wine's x86_64 Unix signal handler, applied via `patches/x64/stage1-macos/`.

### 3.1 Fix 1: Skip Plain `0F 1F` NOPs

**Problem:** On an illegal-instruction fault at a `0F 1F /0` NOP, decode the instruction length (prefixes, ModRM, SIB, displacement) and move `RIP` past it.

**Fix:** Add a `case 0x1F` to `handle_cet_nop` that decodes the multi-byte NOP's length and advances `RIP` past it. A `0F 1F /0` NOP has **zero side effects**, so skipping it is semantically exact and safe.

**Result:** `c000001d` = 0, `0x6CD268` = 0, stack overflow = 0. **The protector runs, and ACE fully loads.**

### 3.2 Fix 2: Privileged Instruction Classification

**Problem:** ACE's kernel driver reads `mov rbx, cr3` (CR3, ring-0 only) as an anti-VM probe. On real x86 hardware (and under Wine on Linux) this raises a General Protection Fault (`#GP`) in user space, which Wine turns into `EXCEPTION_PRIV_INSTRUCTION`; ACE's SEH handler catches that and continues. Under Rosetta 2 the instruction raises an *invalid opcode* fault instead, so Wine delivered `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE got the wrong exception code, failed its check, and aborted with **"driver error 13"**.

**Fix:** In the illegal-instruction path, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, check the faulting instruction with Wine's `is_privileged_instr()`. If it's privileged, deliver `EXCEPTION_PRIV_INSTRUCTION`, as on Linux.

**Result:** ACE's anti-VM check passes.

---

## 4. The Complete Patch Set

Applied to CrossOver 26.3's Wine 11.0 (`build/wine-src`):

| File | Origin | Purpose |
|------|--------|---------|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — our fixes** ([patches/x64/stage1-macos/](../../patches/x64/stage1-macos/)) | `0F 1F` NOP-skip **+** privileged-instruction (`mov cr3`) → `PRIV_INSTRUCTION`. The two Rosetta fixes. |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof (fired 2×). |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC (timing). |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports ACE's driver calls. |
| `dlls/win32u/vulkan.c` | build fix | `SONAME_LIBVULKAN` fallback (minimal build compiles). |

**Patches:** [patches/x64/stage1-macos/](../../patches/x64/stage1-macos/) (our Rosetta fixes) + [patches/x64/stage2-dwproton/](../../patches/x64/stage2-dwproton/) (dw-proton set). The `signal_x86_64.c` patch also contains an optional `CWC-ILLEGAL-INSTR` debug `ERR` line — harmless (fires 0×), remove for production.

---

## 5. Deployment — Swapping into CrossOver

The custom Wine is built minimal (no graphics libs), so we **surgically swap only the patched modules** into a copy of `CrossOver.app` and let CrossOver provide D3DMetal/Metal + fonts/TLS. This is automated in `scripts/swap-into-crossover.sh`:

### 5.1 Build the Patched Wine

```bash

# From the repository root

./scripts/build-wine.sh all

# Or step by step:

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, pkgconf, ccache
./scripts/build-wine.sh fetch      # download the CrossOver 26.3.0 source
./scripts/build-wine.sh apply      # git apply the 53 patches under patches/x64/
./scripts/build-wine.sh configure  # 64-bit-only x86_64 configure
./scripts/build-wine.sh build      # make -j, only the modules that get swapped
```bash

### 5.2 Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

The script:
1. Copies `/Applications/CrossOver.app` into a staging folder (original untouched)
2. Swaps in the patched Wine modules, keeping originals as `.cxorig`
3. Adds the `lib64` rpath to `ntdll.so` (needed for D3DMetal)
4. Changes the bundle identifier to `com.codeweavers.CrossOvEF`
5. Re-seals the bundle with an ad-hoc signature
6. Moves it into place as `/Applications/CrossOver_Endfield_Patch.app`

### 5.3 Manual Module Swap (for auditing)

```bash

# Copy CrossOver (must be 26.3) so the original stays intact

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the patched modules, moving the originals aside as backups

swap() { mv "$CXR/$2" "$CXR/$2.cxorig" 2>/dev/null; cp "$B/$1" "$CXR/$2"; }
swap dlls/ntdll/ntdll.so                            lib/wine/x86_64-unix/ntdll.so
swap dlls/winemac.drv/winemac.so                    lib/wine/x86_64-unix/winemac.so

# ... additional module swaps

```bash

After swapping, re-seal:
```bash
xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

---

## 6. Operational Notes — Graphics Renderer & Game Updates

### 6.1 Graphics Renderer Selection

After the anti-cheat is solved, the remaining day-to-day gotcha is the **graphics renderer**:

- **Endfield runs on DirectX 11 or Vulkan.** It defaults to Vulkan/DX12. **DX12 fails** under CrossOver 26.3 → **white/blank screen** (`vkd3d` errors `Cannot load DXIL conversion library`; its DXIL/SM6 shaders never compile).
- **DX11** uses the mature D3DMetal/DXMT path and is the most-tested choice.
- **Set the renderer in the launcher's / in-game graphics settings** (persists in the game's prefs / `Software\\Gryphline\\Endfield`).
- **A game update can reset the renderer back to DirectX 12** → white screen returns. **Re-select DirectX 11** (or Vulkan).

### 6.2 The White Screen Regression (Solved)

After a clean rebuild of the patch app, the game (set to DX11) failed with `d3d11: failed to create device and context (80004005)` and fell back to wined3d. Diagnosis chain:

1. `WINEDEBUG=+process` showed `err:winediag:wined3d_adapter_create Using the Vulkan renderer for d3d10/11 applications` — **wined3d**, not D3DMetal, was serving d3d11.
2. CrossOver applies the bottle's `CX_GRAPHICS_BACKEND=d3dmetal` **per process** via `lib/wine/x86_64-unix/cxcompatdb.so`, which stock `ntdll.so` dlopens at process start.
3. **The smoking gun:** `warn:module:start_main_thread error loading cxcompatdb.so: … Library not loaded: @rpath/libgnutls.30.dylib`. dyld resolves a dlopen'd library's `@rpath` dependencies through the **calling image's** `LC_RPATH` — the caller is ntdll.so. CodeWeavers' ntdll.so carries `@loader_path/../../../lib64` (where `libgnutls.30.dylib` lives); **our minimal Wine build's ntdll.so only had `@loader_path/`**. So cxcompatdb silently failed to load in every process, no backend was ever applied, and d3d11 fell through to wined3d.

**Fix (one command, now automated in `swap-into-crossover.sh`):**
```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" …/x86_64-unix/ntdll.so
```bash
then ad-hoc re-`codesign`. Verified: every process logs `set_graphics_backend using d3dmetal as the graphics backend`, DX11 device creation succeeds.

### 6.3 Launcher vs. Direct Launch

- **The Gryphline launcher sets up the game's working directory** (and session); launching `Endfield.exe` directly can hit error 1114 on `unityplayer.dll`.
- **Use the launcher:** direct launches are not supported and can stop at a black window on recent game builds.
- **`-force-d3d11` is required** — without it Unity defaults to Vulkan.

---

## 7. Troubleshooting

### 7.1 Common Issues

| Symptom | Cause | Fix |
|---------|-------|-----|
| Game crashes at launch with `0x80000003` in `UnityPlayer.dll` | ACE detection/blocking | Ensure both Rosetta 2 fixes are applied; the game reaches login regardless of this residual |
| White/blank screen after game update | Renderer reset to DX12 | Re-select DirectX 11 in launcher settings |
| `80004005` device creation failure | Missing `LC_RPATH` on `ntdll.so` | Automated by `swap-into-crossover.sh`; manually add rpath |
| Game runs but ACE "driver error 13" | Privileged instruction mis-classification | Fix 2 in `signal_x86_64.c` — privileged instruction classification |
| Launcher crashes immediately | Chromium renderer failure (unrelated to ACE) | Use `wine --cx-app "C:/Program Files/GRYPHLINK/Launcher.exe"` workaround |

### 7.2 Capturing Failure Logs

Use `scripts/01-capture-failure.sh` with `CX_LOG` set:

```bash
CX_LOG="$OUTDIR/cxlog.txt" \
  "$CXBIN/wine" --bottle "$BOTTLE" --debugmsg "+..." --wait-children --cx-app "$TARGET"
```bash

CrossOver always enables `+timestamp,+pid,+seh,+unwind,+process,+module,+loaddll,
