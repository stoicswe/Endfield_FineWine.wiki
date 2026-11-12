# The Working Solution — How Arknights: Endfield Runs on Apple Silicon

> **Status:** ✅ **Working** — Verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3), M3 / macOS 26.5, and base M4 16 GB (playable, memory-limited).  
> **Last updated:** 2026-09-23

---

## Overview

Arknights: Endfield now runs on Apple Silicon macOS through a **custom-patched CrossOver Wine** build. The game passes the VMProtect/TenProtect protector, the **ACE (Anti-Cheat Expert)** anti-cheat, and renders through Apple's **D3DMetal** to the login screen and gameplay.

This was universally considered impossible — CodeWeavers rated it *"Installs, Will Not Run"* and the community consensus was that CrossOver + Endfield could not work. This repository is the first known working setup, plus the full engineering write-up of how it was found.

---

## The Two Novel Discoveries (Rosetta 2 Bug Fixes)

Both fixes live in `dlls/ntdll/unix/signal_x86_64.c` (Wine's x86_64 Unix signal handler). They fix bugs in how Apple's **Rosetta 2** translates and raises CPU exceptions for x86_64 instructions on ARM64 hardware.

### Fix 1: Rosetta Faults on Multi-Byte NOP (`0F 1F`)

| Aspect | Details |
|--------|---------|
| **Problem** | VMProtect emits multi-byte `0F 1F` NOPs pervasively (e.g., `0F 1F C1` = `nop ecx`). Under Rosetta 2, some forms erroneously raise `EXC_BAD_INSTRUCTION`, triggering Wine's SEH handling → infinite collided-unwind loop → stack overflow before the game loads. |
| **Fix** | When an illegal-instruction fault arrives on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB, displacement) and advance `RIP` past it. A `0F 1F /0` NOP has **zero side effects**, so skipping is semantically exact. |
| **Result** | VMProtect executes smoothly; the protector runs and ACE loads. |

### Fix 2: Rosetta Mis-classifies Privileged Instruction (`mov reg, cr3`)

| Aspect | Details |
|--------|---------|
| **Problem** | ACE's kernel driver (`ACE-BASE.sys`) reads `CR3` (`mov rbx, cr3`) as an anti-VM probe. On real x86/Linux this causes `#GP` → Wine delivers `EXCEPTION_PRIV_INSTRUCTION` (ACE expects this). Under Rosetta 2, the same instruction generates an *invalid opcode* fault → Wine delivered `EXCEPTION_ILLEGAL_INSTRUCTION` → ACE failed with **"driver error 13"**. |
| **Fix** | In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior. |
| **Result** | ACE's anti-VM check passes completely. |

> **Both are general CrossOver-on-Apple-Silicon bugs** (affect any VMProtect/TenProtect/kernel-anti-cheat title, cf. [WineHQ Bug 45083](https://bugs.winehq.org/show_bug.cgi?id=45083)) and are worth upstreaming to CodeWeavers.

---

## The Complete Patch Set (8 Files, ~394 Lines)

Applied to CrossOver 26.3's Wine 11.0 (`build/wine-src`):

| File | Origin | Purpose |
|------|--------|---------|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — our fixes** ([patches/x64/stage1-macos/](../patches/x64/stage1-macos/)) | `0F 1F` NOP-skip + privileged-instruction (`mov cr3`) → `PRIV_INSTRUCTION` |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof (fired 2×) |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC (timing) |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports ACE's driver calls |
| `dlls/win32u/vulkan.c` | build fix | `SONAME_LIBVULKAN` fallback (minimal build compiles) |

**Patch locations:**
- Our Rosetta fixes: `patches/x64/stage1-macos/`
- dw-proton set: `patches/x64/stage2-dwproton/`

> The `signal_x86_64.c` patch also contains an optional `CWC-ILLEGAL-INSTR` debug `ERR` line — harmless (fires 0×), remove for production.

---

## How It's Deployed (Surgical Module Swap)

The custom Wine is built **minimal** (no graphics libs), so we **surgically swap only the patched modules** into a copy of `CrossOver.app` and let CrossOver provide D3DMetal/Metal + fonts/TLS.

### Automated (Recommended)

```bash
./scripts/swap-into-crossover.sh
```bash

This script:
1. Copies `/Applications/CrossOver.app` → staging folder (must be **26.3**, matching the build)
2. Swaps 3 patched modules into `Contents/SharedSupport/CrossOver/lib/wine/`:
  - `x86_64-unix/ntdll.so` (both Rosetta fixes + NtDelayExecution)
  - `x86_64-windows/kernel32.dll` (int3 hack)
  - `x86_64-windows/ntoskrnl.exe` (em-backports)
3. Patches bundle identifier (`CFBundleIdentifier → com.codeweavers.CrossOvEF`) and seeds launcher archives (`Menu Helper.cpbz2`, `Bottle Helper.cpbz2`) so bottle launchers always route to the patched CrossOver
4. `codesign --force --sign -` swapped Mach-O files; re-seals outer bundle ad-hoc; `xattr -drs com.apple.quarantine`
5. Outputs `/Applications/CrossOver_Endfield_Patch.app`

### Manual (Auditable)

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules (back up originals first)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# ntdll.so needs CrossOver's lib64 rpath (cxcompatdb → gnutls → D3DMetal)

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle ad-hoc (preserves CodeWeavers signatures + entitlements)

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> **Why re-seal instead of stripping the seal:** See [05-swapping-into-crossover.md → Verified recipe](05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2620--macos-270--m4).

---

## Reproduce From Scratch

```bash

# 1. Build the patched Wine (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all          # ~20–60 min on M4

# 2. Deploy into CrossOver

./scripts/swap-into-crossover.sh     # creates /Applications/CrossOver_Endfield_Patch.app

# 3. Create the bottle and install the game

./scripts/create-bottle.sh           # "Arknights Endfield": Win11 64-bit, D3DMetal + DLSS + MSync

# Then install Gryphline launcher into it via CrossOver's GUI

# 4. Run the game from the patched app

open /Applications/CrossOver_Endfield_Patch.app

# In the launcher: dropdown next to Start → "Launch with DirectX 11"

```text

Full requirements, manual deployment, bottle/Gryphline setup, and launch options: **[docs/installation.md](installation.md)**.

---

## Operational Notes: Graphics Renderer & Game Updates

After the anti-cheat is solved, the remaining day-to-day gotcha is the **graphics renderer**, and game updates make it recur.

### Renderer Selection

| Renderer | Status | How to Select |
|----------|--------|---------------|
| **DirectX 11** | ✅ Recommended, most-tested | Launcher dropdown → **Launch with DirectX 11** (passes `-force-d3d11`) |
| **Vulkan** | ✅ Works (patched MoltenVK 1.4.2+) | `GFXARGS=-force-vulkan scripts/launch-endfield.sh` (unsupported direct launch) |
| **DirectX 12** | ❌ Broken | `vkd3d` cannot compile DXIL/SM6 shaders → white screen |

### Critical Behaviors

1. **Game updates can reset the renderer to DirectX 12** → white screen returns. Re-select **DirectX 11** in the launcher.
2. **Setting `CX_GRAPHICS_BACKEND=d3dmetal` does NOT reroute DX12 off `vkd3d`** — verified. The game-side DX11 setting is the fix.
3. **Do NOT overwrite `lib/wine/x86_64-windows/{d3d11,d3d12,dxgi}.dll` with `apple_gptk` copies** — breaks `unityplayer.dll` init (Windows error **1114**). Restore from stock CrossOver if done.
4. **Launcher vs. direct launch:** The Gryphline launcher sets up the game's working directory; launching `Endfield.exe` directly can hit error 1114. Direct launches are not supported and can stop at a black window on recent builds.

---

## The 2026-07-16 Regression: `ntdll.so` rpath → `cxcompatdb` → No D3DMetal (SOLVED)

After a clean rebuild, the game (set to DX11) failed with:
```text
d3d11: failed to create device and context (80004005)
```text
and fell back to wined3d (Vulkan renderer) — easily misread as "Vulkan is broken."

### Diagnosis Chain

1. `WINEDEBUG=+process` showed `err:winediag:wined3d_adapter_create Using the Vulkan renderer for d3d10/11 applications` — **wined3d**, not D3DMetal, was serving d3d11.
2. CrossOver applies the bottle's `CX_GRAPHICS_BACKEND=d3dmetal` **per process** via `lib/wine/x86_64-unix/cxcompatdb.so`, which stock `ntdll.so` dlopens at process start.
3. **Smoking gun:** `warn:module:start_main_thread error loading cxcompatdb.so: Library not loaded: @rpath/libgnutls.30.dylib`
  - dyld resolves a dlopen'd library's `@rpath` through the **calling image's** `LC_RPATH` — the caller is `ntdll.so`.
  - CodeWeavers' `ntdll.so` carries `@loader_path/../../../lib64` (where `libgnutls.30.dylib` lives).
  - **Our minimal build's `ntdll.so` only had `@loader_path/`** → `cxcompatdb` silently failed to load → no backend applied → d3d11 fell through to wined3d.

### Fix (One Command, Now Automated)

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
codesign --force --sign - /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so
```bash

**Verified:** Every process now logs `set_graphics_backend using d3dmetal as the graphics backend`, DX11 device creation succeeds, the game renders.

### Adjacent Findings

- **Direct `Endfield.exe` launch does not inherit the launcher's DX11 setting** — the launcher passes it at spawn. `launch-endfield.sh` now appends `-force-d3d11` (override with `GFXARGS`).
- The base `/Applications/CrossOver.app` had GPTK4 (D3DMetal **4.0b1**) manually installed; the rebuilt patch app had 3.0 until GPTK4 was reinstalled. The 80004005 was *not* a 3.0-vs-4.0b1 issue (it was the rpath), but the proven-good configuration is 4.0b1.
- CodeWeavers' compat database (`~/Library/Application Support/CrossOver/compatdb-26.dat`) is **innocent** — no need to touch it.

---

## Follow-Ups (Polish, Not Blockers)

| Item | Description |
|------|-------------|
| `PsGetProcessExitStatus` stub | Silence the one residual ACE-thread abort (dw-proton maintainer noted it "isn't really related"). |
| Play-test past login | Combat/rendering stability, QPC-timing × D3DMetal interaction, DLSS fallback (NVIDIA-spoofed adapter). |
| **Upstream Rosetta fixes** | Submit the two signal fixes to CodeWeavers (with Bug 45083 as reference) — they fix a whole class of protected games on Apple Silicon. |
| Distributable overlay | Bundle patched modules as a CXPatcher-style overlay so others can apply to their own CrossOver 26.3. |

---

## Related Documentation

| Document | Purpose |
|----------|---------|
| [installation.md](installation.md) | Full requirements, build, deploy, bottle setup, launch, debug logging |
| [graphics-performance.md](graphics-performance.md) | Backend selection (D3DMetal/DXMT/DXVK), GPTK4 upgrade, DLSS compatibility |
| [troubleshooting.md](troubleshooting.md) | Common failures: damaged bundle, white screen, error 1114, launcher crashes |
| [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) | Measured memory/CPU/GPU on 16 GB Macs, memory-pressure freeze, settings |
| [technical.md](
