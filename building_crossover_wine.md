# Building CrossOver Wine — Engineering Reference

> **Section:** Engineering Reference · **Project:** Endfield_FineWine · **Status:** Production (verified on CrossOver 26.3 / Wine 11.0)
>
> This page documents how to build the patched Wine that powers Arknights: Endfield on Apple Silicon macOS. It covers the full toolchain, patch application, build configuration, deployment into CrossOver, and code-signing requirements. For the end-user installation flow, see [installation.md](../installation.md); for the architectural deep dive, see [technical.md](../technical.md).

---

## 1. Overview

Endfield_FineWine does **not** redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game. Instead, it provides:

1. A set of **Wine patches** (LGPL-2.1-or-later) that fix Rosetta 2 signal handling and port the Linux dw-proton anti-cheat compatibility work to CrossOver's Wine 11.0.
2. **Build and deploy scripts** that compile a minimal 64-bit-only Wine and surgically swap three core modules into a licensed copy of CrossOver 26.3.

The result is `/Applications/CrossOver_Endfield_Patch.app` — a patched copy of CrossOver that runs Arknights: Endfield past the VMProtect/TenProtect protector and the ACE anti-cheat, rendering through Apple's D3DMetal/DXMT.

> **What you bring:** a licensed CrossOver 26.3 install from [codeweavers.com](https://www.codeweavers.com/crossover), a licensed copy of Arknights: Endfield, and (optionally) Apple's Game Porting Toolkit 4 DMG. The build scripts never bundle proprietary components.

---

## 2. Prerequisites

| Requirement | Detail |
|-------------|--------|
| **Mac** | Apple Silicon (M-series). **Intel is not supported.** |
| **macOS** | 15 (Sequoia) or newer — tested on macOS 27.0 and 26.5. |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3** specifically, licensed, from CodeWeavers. The swapped modules must match this build's Wine 11.0 ABI. |
| **Xcode Command Line Tools** | `xcode-select --install` |
| **Homebrew** | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| **Disk space** | ~5 GB for the build tree |
| **Build time** | ~10 min on a 10-core M4; 1.5–2.5 h cold on the 3-vCPU CI runner |

### Verify your environment

```bash

# Apple Silicon?

uname -m          # expect arm64

# Rosetta 2 installed?

pgrep oahd        # should return a PID

# CrossOver 26.3 present?

defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleShortVersionString

# expect 26.3

# Homebrew available?

brew --version
```text

---

## 3. Architecture: Why We Build a Minimal Wine

CrossOver bundles a full Wine tree plus proprietary components (custom Clang, graphics runtimes, D3DMetal payloads). Replacing the entire monolith is impractical and unnecessary. Endfield is **64-bit only** (`Endfield.exe` loads at `0x140000000`), so we build a **64-bit-only Wine** with the standard toolchain and swap only three modules:

| Module | CrossOver location | Responsibility |
|--------|-------------------|----------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes (NOP skip, `mov cr3` classification), `NtDelayExecution` QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof (tpshell workaround) |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions + ACE-CORE imports |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

### Key architectural constraints

- **No `cx-llvm` / `win32on64` needed.** The prebuilt patched CrossOver clang bottle (`gcenx/wine/cx-llvm`) is no longer available, and CrossOver 26.3 source does not bundle clang/llvm. Since Endfield is 64-bit only, we sidestep the custom compiler entirely.
- **x86_64 under Rosetta 2.** The DIY build produces x86_64 Wine binaries translated by Rosetta 2 — not native arm64 Wine. The dw-proton int3 hack is `#ifdef __x86_64__`, so it compiles in this path.
- **Minimal dependencies.** The build intentionally omits bundled fonts/TLS/graphics libs; CrossOver provides everything else at runtime.

---

## 4. Step-by-Step Build

Clone the repository and run the build driver:

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# One-shot: deps → fetch → apply → configure → build (~10–60 min)

./scripts/build-wine.sh all
```bash

Or step-by-step for debugging:

```bash

# 1. Install Homebrew dependencies (bison ≥3.0, mingw-w64, meson, pkg-config, ...)

./scripts/build-wine.sh deps

# 2. Download CrossOver 26.3 Wine source (~142 MB) and git-init it

./scripts/build-wine.sh fetch

# 3. Apply all patches (verified to apply cleanly)

./scripts/build-wine.sh apply

# 4. Configure 64-bit-only under arch -x86_64 (Rosetta host)

./scripts/build-wine.sh configure

# 5. Compile (make -j)

./scripts/build-wine.sh build
```yaml

### What `build-wine.sh all` does internally

| Step | Action |
|------|--------|
| `deps` | Installs `bison`, `mingw-w64`, `meson`, `pkg-config`, and related Homebrew formulae. |
| `fetch` | Downloads `crossover-sources-26.3.0.tar.gz` from CodeWeavers and initializes a git repo in `build/wine-src`. |
| `apply` | Runs `git apply` on the patch series in `patches/` (stage1-macos, stage2-dwproton, ace-core). |
| `configure` | Runs `./configure --enable-win64 --disable-tests ...` under `arch -x86_64` (Rosetta host), 64-bit only. |
| `build` | Runs `make -j$(sysctl -n hw.ncpu)` in `build/wine-build64`. |

### Build output

Artifacts land in `build/wine-build64/`:

```python
build/wine-build64/
├── dlls/ntdll/ntdll.so
├── dlls/kernel32/x86_64-windows/kernel32.dll
├── dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe
└── ... (other Wine modules, not swapped)
```python

Full logs for every step are written to `build/<step>.log`. The scripts render a live terminal dashboard (step checklist, progress bars, scrolling log tail); piped/CI output gets plain logs. Set `NO_UI=1` to force plain output.

---

## 5. The Patch Series

Patches are applied in order and live under `patches/`. See [patches/README.md](../patches/README.md) for the full inventory and licensing.

### Stage 1 — macOS Rosetta 2 fixes (`patches/stage1-macos/`)

Two novel fixes in `dlls/ntdll/unix/signal_x86_64.c`:

1. **Multi-byte NOP (`0F 1F`) skip.** VMProtect emits hundreds of thousands of `0F 1F` NOPs. Rosetta 2 erroneously raises `EXCEPTION_ILLEGAL_INSTRUCTION` on them, causing an infinite SEH collided-unwind loop and stack overflow. The fix decodes the instruction length and advances `RIP` past the NOP.
2. **Privileged instruction classification (`mov reg, cr3`).** ACE's driver reads `CR3` as an anti-VM probe. Rosetta 2 generates an invalid-opcode fault instead of `#GP`, so Wine reported `EXCEPTION_ILLEGAL_INSTRUCTION` instead of `EXCEPTION_PRIV_INSTRUCTION`. The fix calls `is_privileged_instr()` and delivers the correct exception code.

### Stage 2 — dw-proton anti-cheat port (`patches/stage2-dwproton/`)

Ported from [dw-proton / Dawn Winery](https://dawn.wine/):

- **17 `ntoskrnl.exe` backports:** guarded mutexes, process/session metadata, token/security, bug-check callbacks, memory/thread tracking.
- **`KiUser*Dispatcher` int3 spoof** in `kernel32.dll`: satisfies tpshell's dispatcher hooking without exposing real dispatcher addresses.
- **`NtDelayExecution` QPC timing** in `ntdll.so`: high-resolution waits to avoid ACE timeouts.

### ACE-CORE regression patches (`patches/stage2-dwproton/ace-core/`)

Added for the late-2026 `ACE-CORE*.sys` driver:

- `DriverInit` return-address kernel-bit fix (bits 48–64 set so ACE's entry check passes).
- `lsass.exe` stub + `wineboot` integration (ACE-CORE scans for `lsass.exe`).
- Missing export implementations: `KeTryToAcquireGuardedMutex`, `KeIpiGenericCall`, `ObDereferenceObjectDeferDelete`, etc.
- MDL/section-view implementations (`MmProbeAndLockPages`, `MmMapLockedPagesSpecifyCache`, etc.).
- Kernel object constructors for `Token` and `Directory` types in `wineserver`.

---

## 6. Deploying into CrossOver

### Scripted deployment (recommended)

```bash
./scripts/swap-into-crossover.sh
```bash

This script:

1. Copies `/Applications/CrossOver.app` to a staging location (must be **26.3**).
2. Swaps in the 3 patched modules, moving originals aside as `.cxorig` backups.
3. Optionally installs Apple's GPTK4 / D3DMetal 4 if `GPTK_DIR` points at a mounted DMG's `redist/lib/external/`.
4. Adds `@loader_path/../../../lib64` to `ntdll.so`'s `LC_RPATH` via `install_name_tool` (required for `cxcompatdb.so` → `libgnutls.30.dylib` → D3DMetal).
5. Re-seals the bundle with an ad-hoc signature (`codesign --force --sign - --preserve-metadata=entitlements`).
6. Verifies the bundle (`codesign --verify --deep --strict`).
7. Moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

#### With GPTK4 (optional, recommended for performance)

```bash

# Mount Apple's "Evaluation environment for Windows games 4.x" DMG first

GPTK_DIR="/Volumes/<mounted volume>/redist/lib/external" ./scripts/swap-into-crossover.sh
```bash

GPTK4 is **never bundled** — the script reads it from the DMG you supply. On macOS 26, stay on CrossOver's bundled D3DMetal 3.0; GPTK4 targets macOS 27-era software.

### Manual deployment (audit / learning)

If you prefer to do it by hand:

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# 1. Copy CrossOver (26.3) so the original stays intact

ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"

# 2. Swap the 3 patched modules

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# 3. Fix the rpath so cxcompatdb.so loads (D3DMetal backend)

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 4. Re-seal the outer bundle (keeps nested CodeWeavers signatures + entitlements)

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"

# 5. Verify BEFORE first launch

codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> **Do not strip the
