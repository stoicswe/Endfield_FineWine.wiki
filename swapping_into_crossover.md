# Swapping into CrossOver

> **Engineering Reference** — how the FineWine patched Wine modules get from the build tree into a working copy of `CrossOver.app`: the surgical module swap, the `LC_RPATH` fix, code-signing / re-sealing, bundle-identifier separation, and the optional GPTK/D3DMetal payload. This is the "under the hood" companion to the user-facing deployment steps in [installation.md](installation.md#2-deploy-into-crossover--scripted-recommended).

This page documents **stage 2 of the build pipeline** — the deploy step that turns a freshly built patched Wine into a runnable app. It sits between [building the Wine](04-building-crossover-wine.md) and [creating the bottle](installation.md#4-create-the-bottle-and-install-the-game).

---

## Overview

The patched Wine produced by `scripts/build-wine.sh` is a **minimal, 64-bit-only build** — it deliberately omits fonts, TLS, and graphics libraries. Rather than compiling and replacing the entire monolithic CrossOver bundle (which ships proprietary components, a custom Clang, and graphics runtimes we cannot rebuild), FineWine performs a **surgical module swap**: it copies `CrossOver.app`, replaces only the handful of Wine modules that carry the patches, fixes their dynamic-linking metadata, and re-seals the bundle so macOS will load it.

The whole operation is automated by [`scripts/swap-into-crossover.sh`](../scripts/swap-into-crossover.sh) and mirrored by the [FineWine Patcher.app](../patcher-app/README.md). This page explains what those tools do and why each step is necessary.

```text
build/wine-build64/…            /Applications/
  patched modules      ──────►   CrossOver_Endfield_Patch.app/
  (ntdll.so, …)                  Contents/SharedSupport/CrossOver/lib/wine/…
       │                                    │
       ├─ install_name_tool (rpath)         ├─ re-sign swapped Mach-O
       └─ codesign (ad-hoc)                 └─ re-seal outer bundle + de-quarantine
```text

---

## Why a surgical swap (not a full replacement)

CrossOver's Wine on macOS is an **x86_64 build translated by Rosetta 2**, using CodeWeavers' `win32on64` scheme for 32-bit guest code, a Metal graphics stack (D3DMetal / DXMT / DXVK + MoltenVK), and Mach-based synchronization (MSync). Rebuilding that whole stack from source is impractical:

- `win32on64` requires CodeWeavers' patched Clang/LLVM, which is no longer reliably obtainable.
- The graphics runtimes, fonts, and TLS libraries are proprietary or large; the game only needs the patched **core** modules to change.

Because Arknights: Endfield is **64-bit only**, a minimal 64-bit-only Wine builds with the standard toolchain and produces exactly the modules that matter. Everything else stays as stock CodeWeavers binaries. See [03 — CrossOver's Wine architecture](03-crossover-wine-architecture.md) for the full bundle layout and the `win32on64` background.

---

## The modules that get swapped

The core anti-cheat fix is **three modules**. Later ACE work (the `ACE-CORE*.sys` regression) added three more. All are built by `scripts/build-wine.sh` and carried in the patcher payload.

### Core anti-cheat set (3 modules)

| Patched module | Location in CrossOver | Contains |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | The two Rosetta 2 signal fixes (`0F 1F` NOP skip + `mov cr3` → `EXCEPTION_PRIV_INSTRUCTION`) and `NtDelayExecution` QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | The `KiUser*Dispatcher` `int3` spoof (tpshell workaround) |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | The 17 `ntoskrnl.exe` em-backports ACE's driver calls |

### ACE-CORE additions (late-2026)

The `ACE-CORE*.sys` driver regression ([14 — ACE-CORE regression](14-ace-core-regression.md)) required additional modules because the new driver needs a running `lsass.exe` and a patched `wineboot.exe`, and its process/thread enumeration needs a patched `wineserver`:

| Module | Location | Why |
|---|---|---|
| `lsass.exe` | `programs/lsass` (installed as a **new** file — stock CrossOver has none) | ACE-CORE scans the process list for `lsass.exe` and fails `DriverInit` without one |
| `wineboot.exe` | `programs/wineboot` | Starts the `lsass.exe` stub on bottle init |
| `wineserver` | `bin/wineserver` **and** `CrossOver-Hosted Application/wineserver` | Token/directory kernel-object constructors (`get_kernel_obj_list`) so ACE-CORE can open a kernel object for every process token |

> **Note on `wineserver`:** unlike the DLL/PE modules, this change lives in the *server* binary. CrossOver ships the same binary at two paths — both are replaced and ad-hoc signed. On **CrossOver ARM** the server binary is `bin/wineserver-arm64` and cannot be replaced at all, which is why some ACE-CORE fixes are x64-only.

The patch inventory and licensing (LGPL-2.1, dw-proton provenance) are documented in [patches/README.md](../patches/README.md).

---

## The `LC_RPATH` / `cxcompatdb.so` dependency

This is the single most important non-obvious step, and getting it wrong produces a confusing downstream failure.

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to apply the bottle's graphics backend (e.g. `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` in turn depends on `@rpath/libgnutls.30.dylib`, which lives in CrossOver's `lib64/`.

`dyld` resolves a `dlopen`'d library's `@rpath` entries through the **calling image's** `LC_RPATH` — and the caller here is `ntdll.so`. CodeWeavers' own `ntdll.so` carries `@loader_path/../../../lib64`; our minimal build does not. Without it:

1. `cxcompatdb.so` silently fails to load in every process.
2. No graphics backend is ever applied.
3. `d3d11` device creation falls through to wined3d and fails with **`80004005`** (`failed to create device and context`) — easily misread as "Vulkan is broken."

The fix is one command, applied to the swapped `ntdll.so` before signing:

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

Both `swap-into-crossover.sh` and the patcher's `PatcherEngine.swift` bake this rpath in. When it is present, every process logs `set_graphics_backend using d3dmetal as the graphics backend` and DX11 device creation succeeds. The full diagnosis is recorded in [13 — the rpath regression](13-working-solution.md#the-2026-07-16-regression-ntdllm-so-rpath--cxcompatdb--no-d3dmetal-solved).

---

## The real barriers: code-signing, SIP, and quarantine

A common misconception is that SIP protects `CrossOver.app`. It does not.

> **SIP does not protect user-installed apps.** Filesystem protection in `/Applications` covers only Apple's *preinstalled* apps (Safari, Terminal, etc.). A user-installed `CrossOver.app` is freely modifiable with normal permissions — **no `csrutil disable` is required.**

The actual barriers are:

1. **Code-signing integrity.** Editing any binary inside a signed `.app` breaks the bundle seal (`Contents/_CodeSignature` / `CodeResources`). On Apple Silicon, every Mach-O must carry at least an **ad-hoc signature** to execute.
2. **Gatekeeper / quarantine.** A downloaded or provenance-tagged bundle has its signature checked at first exec.

### Why re-seal instead of strip the seal

CXPatcher's historical approach — deleting/disabling `CodeResources` and `_CodeSignature` — **fails** once the copy carries a `com.apple.provenance` extended attribute (which macOS attaches to files created by Gatekeeper-checked apps, including shells spawned by many editors and coding agents). With the seal stripped, **every binary inside is `SIGKILL`ed** (even unmodified ones — `wineserver --version` exits 137) and macOS shows *"CrossOver_Endfield_Patch is damaged and can't be opened"* on every launch attempt. After the first failure macOS also tags the bundle with `com.apple.macl` and blocks further edits inside it.

The robust approach — and what the script now does — is to **re-seal only the outer bundle ad-hoc**, leaving CodeWeavers' nested Developer ID signatures intact.

### Verified re-seal recipe (CrossOver 26.3.0 / macOS 27.0 / M4)

Run this on a **fresh copy that has never been launched** (the script stages it in `$TMPDIR`, then `mv`s it into place):

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"

# Strip the attributes that trigger first-exec signature checks and block edits

xattr -drs com.apple.quarantine "$APP"
xattr -rd  com.apple.FinderInfo  "$APP"   # else: "resource fork, Finder information, or similar detritus not allowed"

# Re-seal ONLY the outer bundle, preserving entitlements

codesign --force --sign - --preserve-metadata=entitlements "$APP"

# Verify BEFORE the first launch — a broken seal gets flagged as "damaged"

codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```python

Key properties of this recipe:

- **Nested binaries keep CodeWeavers' signatures.** `bin/wineloader` and `bin/wineserver` carry `com.apple.security.cs.disable-library-validation`, so they load the ad-hoc-signed `ntdll.so`.
- **The swapped PE modules** (`kernel32.dll`, `ntoskrnl.exe`) need no signature of their own — stock CrossOver PE files have none; the bundle seal covers them.
- **The main executable keeps its entitlements** (`apple-events`, `allow-unsigned-executable-memory`, camera/mic) but loses the hardened runtime. This is deliberate: with the hardened runtime *and* an ad-hoc signature, library validation would reject the CodeWeavers-signed `Python.framework` / `Sparkle.framework`. No restricted entitlements are involved, so an ad-hoc signature is allowed to carry them.
- **GPTK's `D3DMetal.framework` / `libd3dshared.dylib`** keep Apple's "Software Signing" signature when copied with `ditto --noextattr`.
- **Replace swapped files with `mv` + `cp`, never overwrite in place.** Overwriting a signed Mach-O in place leaves the kernel's cached signature stale and the process is killed with `Code Signature Invalid`. Write a new file and move it over.

---

## The swap procedure

### Scripted (recommended)

```bash
./scripts/swap-into-crossover.sh
```bash

This copies `/Applications/CrossOver.app` (must be **26.3**) into a staging folder, swaps in the patched modules, injects the `lib64` rpath into `ntdll.so`, optionally installs GPTK4's D3DMetal (when `GPTK_DIR` points at it), re-seals the bundle ad-hoc, verifies it, and moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

### Manual (auditable)

For understanding or auditing the process by hand:

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# 1. Swap the patched modules (move the originals aside as backups)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                       "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll" "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# 2. ntdll.so needs CrossOver's lib64 rpath (cxcompatdb -> gnutls -> D3DMetal
