# Known Issues

A comprehensive catalog of every known issue affecting **Arknights: Endfield** on Apple Silicon through the patched CrossOver Wine — including symptoms, root causes, and verified solutions. For quick-reference troubleshooting, see [troubleshooting.md](troubleshooting.md). For the engineering background behind each issue, consult the linked subsystem docs.

---

## Table of Contents

- [Build & Deployment](#build--deployment)
- [Anti-Cheat & Protector](#anti-cheat--protector)
- [Graphics & Rendering](#graphics--rendering)
- [Performance & Memory](#performance--memory)
- [Code Signing & Bundle Integrity](#code-signing--bundle-integrity)
- [Rosetta & Architecture](#rosetta--architecture)
- [Known Limitations & Open Questions](#known-limitations--open-questions)

---

## Build & Deployment

### `cx-llvm` is unavailable — building `win32on64` is blocked

**Symptom:** `brew install gcenx/wine/cx-llvm` fails or the formula is absent; CrossOver source tarballs no longer bundle `clang`/`llvm`.

**Root cause:** The `gcenx/wine` tap now provides only casks, no `cx-llvm` formula (GabLeRoux issue #51). The CrossOver 26.2.0 source tarball (~142 MB) contains `android, cabextract, freetype, glib, gnutls, makedep, moltenvk, po4a, vkd3d, wine` — **no `clang`, no `llvm`**.

**Solution:** Build a **64-bit-only Wine** using the standard toolchain (Apple/Homebrew clang + `mingw-w64`). Endfield is 64-bit only (`Endfield.exe` loads at `0x140000000`), so `win32on64` is unnecessary. This sidesteps the `cx-llvm` blocker entirely. See [04-building-crossover-wine.md](04-building-crossover-wine.md).

```bash

# The recommended build path — no cx-llvm, no win32on64

./scripts/build-wine.sh all   # deps → fetch → patch → configure → build
```bash

### `bison` version too old — configure dies after multi-hour build

**Symptom:** `configure` fails with *"Your bison version is too old"* — often after hours of compilation have already elapsed.

**Root cause:** Homebrew's `bison` must be ≥ 3.0 and **ahead of macOS's system bison (2.3) on `PATH`**. If `/usr/bin/bison` is found first, configure uses the wrong version.

**Solution:**

```bash
brew install bison
which bison   # must NOT be /usr/bin/bison

# If it is, prepend Homebrew's bin to PATH:

export PATH="$(brew --prefix bison)/bin:$PATH"
```bash

Verify before building: `bison --version` should report ≥ 3.0.

### Missing build dependencies (`mingw-w64`, `meson`, etc.)

**Symptom:** Build fails early with missing headers or tools.

**Solution:** Install all dependencies before building:

```bash
brew install bison mingw-w64 meson pkgconfig flex
brew install freetype gnutls molten-vk sdl2
```bash

See the full dependency list in [04-building-crossover-wine.md](04-building-crossover-wine.md).

### CrossOver version mismatch — "expected 26.2"

**Symptom:** The swap script or manual deployment reports a Wine ABI mismatch.

**Root cause:** The patched Wine must match the installed CrossOver version's ABI. CrossOver **26.2** is the only verified version.

**Solution:** Install CrossOver 26.2 from [codeweavers.com](https://www.codeweavers.com/crossover). Do not use CrossOver 27 or preview builds for the swap — the ABI differs.

---

## Anti-Cheat & Protector

### Stage 1: `EndfieldBase.dll` protector fault — `0x6CD268` execute-fault loop

**Symptom:** Game crashes immediately on launch. Logs show repeated `EXCEPTION_ACCESS_VIOLATION (c0000005)` at `0x6CD268`, `collided unwind` messages, and `virtual_setup_exception stack overflow` — then the process relaunches.

**Root cause:** VMProtect/TenProtect "tpshell" anti-tamper in `EndfieldBase.dll` jumps to a **constant absolute address `0x6CD268`** that is unmapped on Wine/macOS. The protector's SEH handler re-enters itself in a collided-unwind loop (~273×) until stack exhaustion. This is a **Rosetta 2 gap**: Rosetta raises an illegal-instruction fault on a plain `0F 1F` NOP that Wine's `handle_cet_nop` doesn't handle (it only handles `0F 1E`).

**Solution:** The `0F 1F` NOP-skip patch in `patches/stage1-macos/` (applied to `dlls/ntdll/unix/signal_x86_64.c`). This is included in the project's patch set and applied automatically by `./scripts/build-wine.sh`. See [12-stage1-protector-fault.md](12-stage1-protector-fault.md) for the full investigation.

### ACE "driver error 13" — anti-cheat fails to initialize

**Symptom:** After the protector stage passes, ACE reports `driver error 13` or fails to load `ACE-BASE.sys`.

**Root cause:** The patched `ntdll.so`/`ntoskrnl.exe` aren't loading correctly, or the swap wasn't applied to the right CrossOver bundle.

**Solution:**
1. Verify you launched the **patched** `CrossOver_Endfield_Patch.app`, not the stock `CrossOver`.
2. Confirm the swap paths are correct: `lib/wine/x86_64-unix/ntdll.so`, `lib/wine/x86_64-windows/kernel32.dll`, `lib/wine/x86_64-windows/ntoskrnl.exe`.
3. Re-run `./scripts/swap-into-crossover.sh`.

See [troubleshooting.md](troubleshooting.md) → "ACE 'driver error 13' comes back".

### `ntoskrnl.exe.PsGetProcessExitStatus` abort (residual, non-fatal)

**Symptom:** An ACE thread aborts after the game reaches the login screen.

**Root cause:** dw-proton's `ntoskrnl.exe` em-backports don't include `PsGetProcessExitStatus`. The abort is harmless — the game reaches login regardless.

**Solution:** Add `PsGetProcessExitStatus` as an em-backport stub (trivial). Not a blocker. See [13-working-solution.md](13-working-solution.md) → Follow-ups.

### ACE environment detection (Rosetta fingerprinting)

**Symptom:** ACE may fingerprint the Rosetta environment via `VirtualApple` CPUID brand string, missing AVX-512, or other signals.

**Root cause:** Rosetta 2 reports CPUID `vendor = GenuineIntel, Family 6` but the brand string contains `VirtualApple`. AVX-512 is unsupported under Rosetta (SIGILL on AVX-512 instructions).

**Status:** **Not confirmed** as an Endfield-specific blocker. No ACE disassembly confirms which checks fire. The `HideWineExports` patch and OS-version spoofing are cheap mitigations to try (milestone 2). See [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md).

---

## Graphics & Rendering

### White / blank screen after game update

**Symptom:** Game launches but shows a white or blank screen. Most common after a game update.

**Root cause:** A game update resets the renderer to **Vulkan or DirectX 12**. Under CrossOver 26.2:
- **DX12** → `vkd3d` can't compile the game's DXIL/SM6 shaders → `Cannot load DXIL conversion library`
- **Native Vulkan** → MoltenVK also fails

**Solution:** Run the game in **DirectX 11** mode:
- In the Gryphline launcher: use the **dropdown next to the Start button → "Launch with DirectX 11"** (passes `-force-d3d11`)
- Or launch `Endfield.exe` directly with `-force-d3d11`

**Do NOT** overwrite CrossOver's `d3d11/d3d12/dxgi.dll` with `apple_gptk` copies — that breaks `unityplayer.dll` init (Windows error **1114**). See [graphics-performance.md](graphics-performance.md).

### `unityplayer.dll` "missing or corrupt" (error 1114)

**Symptom:** Game fails to start with error 1114.

**Root cause:** A DLL-init failure, usually from:
1. Swapping graphics DLLs incorrectly (see above)
2. Launching `Endfield.exe` directly without the launcher's working directory

**Solution:**
1. Restore CrossOver's default `d3d11/d3d12/dxgi.dll` from a stock `CrossOver.app`
2. Launch via the Gryphline launcher (not directly)

### High Resolution Mode renders white screen

**Symptom:** Enabling the bottle's "High Resolution Mode" (192 DPI) causes a white screen.

**Solution:** Leave it **off**. Reported in [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2).

### Black screen on later launches

**Symptom:** Game launches but shows a black screen after the first successful launch.

**Root cause:** The game's registry data (settings/login cache) becomes corrupted or incompatible after an update.

**Solution:** Delete the game's registry data and log in again:
```bash

# Via CrossOver → Run Command → regedit

# Delete:

# HKCU\Software\Gryphline\Endfield

# HKCU\Software\Gryphline\sdk_data\...

```text
This resets in-game settings. See [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2).

### D3DMetal rpath issue — `libgnutls.30.dylib` not found

**Symptom:** Game set to DX11 fails with `d3d11: failed to create device and context (80004005)` and falls back to Vulkan (which doesn't render).

**Root cause:** The minimal Wine build's `ntdll.so` only had `@loader_path/` as its `LC_RPATH`. CrossOver's `cxcompatdb.so` dlopens at process start and needs `libgnutls.30.dylib` from `lib64/`, but dyld resolves `@rpath` dependencies through the **calling image's** `LC_RPATH` — and our `ntdll.so` couldn't find them. Result: `cxcompatdb.so` silently failed, no backend was applied, d3d11 fell through to wined3d.

**Solution:** Add the rpath to `ntdll.so`:
```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash
This is now automated in `scripts/swap-into-crossover.sh`. See [13-working-solution.md](13-working-solution.md) → The 2026-07-16 regression.

### D3DMetal 3.0 vs GPTK4

**Symptom:** CrossOver 26 bundles D3DMetal 3.0; GPTK4 (D3DMetal 4) is newer and not bundled.

**Root cause:** GPTK4 (released June 2026) postdates CrossOver 26 (Feb 2026). CrossOver 26's `cxbottle.conf` backend keys work with D3DMetal 3.0.

**Solution:** On **macOS 26**, use the bundled D3DMetal 3.0 — no action needed. On **macOS 27**, optionally install GPTK4 for D3DMetal 4 / Metal 4 / DLSS-via-MetalFX:
```bash
GPTK_DIR="/Volumes/<mounted GPTK volume>/redist/lib/external" \
  ./scripts/swap-into-crossover.sh
```bash
See [graphics-performance.md](graphics-performance.md) → Installing GPTK4.

---

## Performance & Memory

### Memory-pressure freeze on 16 GB Macs

**Symptom:** Game freezes while sound continues playing, typically after teleporting into a large area. The machine is deep in swap.

**Root cause:** Unified memory means the game's 5–6 GB GPU allocations share the same 16 GB as everything else. With other apps open (Chrome ~2.1 GB, Discord, Creative Cloud, AI assistants), the system exhausts memory. The Unity main thread under Rosetta pegs at ~100% of one core while spinning on assets that can't be paged in.

**Solution:**
- **Quit other apps** before playing (browsers, chat, Creative Cloud, AI assistants)
- Lower **Texture Quality** first (textures live in unified memory)
- Watch for swap climbing past ~6 GB with free memory near zero
- Force-quit `Endfield.exe`, free memory, relaunch

**Measured data:** On an M4 Pro 16 GB with GPTK 4.0b2 and browsers closed: 7.7 GB → 11 GB Endfield memory, 5.3–6.2 GB GPU memory, "seriously very playable" at Very Low settings. See [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md).

### Frame-rate limited by Unity main thread under Rosetta

**Symptom:** GPU sits at 55–65% busy while one game thread pegs at ~100% CPU.

**Root cause:** The Unity main/render thread runs under Rosetta 2 translation and is bottlenecked on a single core. This is a fundamental limitation of the x86_64-under-Rosetta execution model.

**Solution:** Spend spare GPU capacity on image quality (DLSS/DLAA, resolution) rather than settings that add draw calls or memory. The GPU has headroom; the CPU does not.

---

## Code Signing & Bundle Integrity

### "CrossOver_Endfield_Patch is damaged and can't be opened"

**Symptom:** macOS repeatedly reports the patched bundle is
