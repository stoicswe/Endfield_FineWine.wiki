# Patch and Script Reference

> **Location:** `docs/patch_and_script_reference.md`  
> **Section:** How It Works  
> **Status:** ✅ Updated for CrossOver 26.3 / Wine 11.0 / macOS 27.0

This page documents the architecture of the Wine patches, the build/deploy scripts, and how they integrate with CrossOver to enable **Arknights: Endfield** on Apple Silicon. Read this after [installation.md](installation.md) if you want to understand what the patches do and how the scripts work; read [technical.md](technical.md) for the deeper engineering write-up.

---

## 1. What the Patches Do

The patches are **modifications to Wine's x86_64 Unix signal handler and kernel stubs**, not to the game. They solve three independent blockers:

| Layer | Problem | Solution | File |
|---|---|---|---|
| **Rosetta 2** | VMProtect's `0F 1F` multi-byte NOPs trigger illegal-instruction faults | Skip the NOP, advance RIP | `ntdll.so` |
| **Rosetta 2** | `mov cr3` privileged probe mis-classified as illegal instruction | Deliver `EXCEPTION_PRIV_INSTRUCTION` | `ntdll.so` |
| **ACE anti-cheat** | Missing `ntoskrnl.exe` kernel exports | 17 em-backports | `ntoskrnl.exe` |
| **ACE anti-cheat** | `KiUser*Dispatcher` hooking by tpshell | Int3 stub spoof | `kernel32.dll` |
| **Timing** | ACE's QPC-based timing checks | Relative waits via QPC spin loops | `ntdll.so` |

**What the patches do NOT do:**
- No game logic modification
- No DRM circumvention
- No anti-cheat bypass (ACE runs uninterrupted; we just make the environment look like Windows)
- No bundled CrossOver, Wine, GPTK, or game binaries

---

## 2. Patch Set Inventory

### 2.1 Stage 1 — macOS Rosetta Fixes (`patches/stage1-macos/`)

Applied to `dlls/ntdll/unix/signal_x86_64.c`. These are **general CrossOver-on-Apple-Silicon bugs** (cf. WineHQ Bug 45083) and should be upstreamed to CodeWeavers.

**Fix A: `0F 1F` NOP skip**
```c
// In segv_handler, TRAP_x86_PRIVINFLT case:
case 0x1F:  // multi-byte NOP (0F 1F /0)
    // Decode mod/rm, SIB, displacement; advance RIP past instruction
    // Zero side effects — safe to skip
    break;
```text

**Fix B: Privileged instruction classification**
```c
// Before defaulting to EXCEPTION_ILLEGAL_INSTRUCTION:
if (is_privileged_instr()) {
    deliver_exception(EXCEPTION_PRIV_INSTRUCTION);  // match Linux behavior
}
```bash

### 2.2 Stage 2 — dw-proton ACE Port (`patches/stage2-dwproton/`)

Ported from [dw-proton](https://dawn.wine/) (Dawn Winery), which solved ACE on Linux.

| Patch | Origin | Purpose |
|---|---|---|
| `ntoskrnl.exe` backports | Etaash Mathamsetty | 17 kernel routines ACE calls |
| `KiUser*Dispatcher` int3 spoof | Ziia Shi | Defeat tpshell dispatcher probe |
| `NtDelayExecution` QPC | Etaash Mathamsetty | Timing-sensitive wait granularity |

**Note on the int3 hack gate:** The original dw-proton patch is guarded by `#ifdef __x86_64__` and matches process names `Endfield.exe` or `EM-Win64-Shipping.exe`, with `PROTON_ENABLE_INT3_HACK=1` override. Our build is x86_64 under Rosetta 2, so the guard compiles in.

### 2.3 Graphics Translation (`patches/moltenvk/`)

Optional: a patched MoltenVK (from [mary-ext's fork](https://github.com/mary-ext/crossover-wine-endfield)) that fixes:
- Swapchain recreation black screen
- GPU hang on Snowy Forest teleport
- Pipeline cache staleness after module updates

Build with `scripts/build-moltenvk.sh` (requires full Xcode).

---

## 3. Script Reference

All scripts live in `scripts/`. Run them from the repo root.

### 3.1 `build-wine.sh`

Builds the patched Wine from CrossOver 26.3 source.

```bash

# One-shot build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all

# Step-by-step (useful for debugging)

./scripts/build-wine.sh deps       # Homebrew dependencies
./scripts/build-wine.sh fetch      # Download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # Apply all 24 patches (verified clean)
./scripts/build-wine.sh configure  # 64-bit-only under arch -x86_64
./scripts/build-wine.sh build      # make -j
```yaml

**Key flags:**
- `DEBUG=1` — verbose build output
- `JOBS=N` — override parallelism (default: `sysctl -n hw.ncpu`)

**Output:** `build/wine-build64/` (minimal 64-bit-only Wine, no bundled fonts/TLS/graphics)

### 3.2 `swap-into-crossover.sh`

Deploys the patched Wine into a copy of CrossOver and re-seals the bundle.

```bash

# Basic usage (uses defaults: CrossOver 26.3, bottle "Arknights Endfield")

./scripts/swap-into-crossover.sh

# With GPTK4 D3DMetal (mount the DMG first)

GPTK_DIR="/Volumes/Game Porting Toolkit 4/redist/lib/external" \
  ./scripts/swap-into-crossover.sh

# Mod chain support (EFMI/XXMI) — opt-in

MOD_CHAIN=1 MOD_APP="/Applications/CrossOver_Endfield_Patch.app" \
  ./scripts/swap-into-crossover.sh
```text

**What it does:**
1. Copies `/Applications/CrossOver.app` → `build/CrossOver_patched.app`
2. Swaps 3 modules:
  - `lib/wine/x86_64-unix/ntdll.so` (Rosetta fixes + QPC)
  - `lib/wine/x86_64-windows/kernel32.dll` (int3 spoof)
  - `lib/wine/x86_64-windows/ntoskrnl.exe` (em-backports)
3. Injects `@loader_path/../../../lib64` rpath into `ntdll.so` (for `cxcompatdb.so` → D3DMetal)
4. Re-seals with ad-hoc signature (`codesign --force --sign - --preserve-metadata=entitlements`)
5. Verifies signature before moving to `/Applications/CrossOver_Endfield_Patch.app`

**⚠️ Critical:** Never launch the bundle before `codesign --verify --deep --strict` passes. A broken seal causes macOS to flag the app as "damaged" and SIGKILL every binary inside.

### 3.3 `create-bottle.sh`

Creates the "Arknights Endfield" bottle with optimal settings.

```bash

# Create fresh bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

./scripts/create-bottle.sh

# Update existing bottle (re-apply settings)

UPDATE=1 ./scripts/create-bottle.sh
```text

**Settings applied:**
- `CX_GRAPHICS_BACKEND=d3dmetal`
- `D3DM_ENABLE_METALFX=1` (DLSS via MetalFX)
- `DXMT_ENABLE_NVEXT=1`
- `WINEMSYNC=1`

### 3.4 `launch-endfield.sh`

Launches the game with proper working directory, graphics args, and debug logging.

```bash

# Standard launch (DirectX 11, debug logging off)

./scripts/launch-endfield.sh

# With debug logging (light = Wine errors only; heavy = full CrossOver log)

DEBUG=light ./scripts/launch-endfield.sh
DEBUG=1 ./scripts/launch-endfield.sh

# Override graphics (e.g., experimental Vulkan)

GFXARGS="-force-vulkan" ./scripts/launch-endfield.sh
```html

**What it handles:**
- Sets `CX_ROOT`, `WINEPREFIX`, `PATH`
- Cleans up stale wineserver processes
- Appends `-force-d3d11` (override with `GFXARGS`)
- Captures logs to `~/endfield-debug/<timestamp>/`

### 3.5 `01-capture-failure.sh`

Captures failure logs for bug reports.

```bash

# Captures CX_LOG + --debugmsg channels, waits for children

./scripts/01-capture-failure.sh "Endfield.exe"
```python

**Why this exists:** CrossOver's `bin/wine` is a Perl wrapper that overwrites `WINEDEBUG`. Plain `WINEDEBUG=… wine … > log` captures nothing. This script uses `CX_LOG` and `--debugmsg` correctly.

---

## 4. The Surgical Module Swap Architecture

Instead of rebuilding all of CrossOver, we swap **only three modules** into a copy of the app. This preserves CodeWeavers' proprietary components (Python, Sparkle, GUI frameworks) while replacing only the Wine internals we modified.

### 4.1 Why Only Three Modules?

| Module | Responsibility |
|---|---|
| `ntdll.so` | Signal handling (Rosetta fixes), `NtDelayExecution` QPC timing |
| `kernel32.dll` | `KiUser*Dispatcher` int3 spoof (tpshell workaround) |
| `ntoskrnl.exe` | 17 kernel export backports (ACE driver) |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries. The game's D3D11 calls go through CrossOver's `cxcompatdb.so` → D3DMetal, which we do **not** patch.

### 4.2 The `LC_RPATH` Injection

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` to configure the graphics backend. `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

**Problem:** Our minimal Wine build's `ntdll.so` only had `@loader_path/` as its rpath. dyld resolves `@rpath` through the calling binary, so `cxcompatdb.so` failed to load, falling back to wined3d with error `80004005`.

**Fix:** `install_name_tool -add_rpath "@loader_path/../../../lib64" ntdll.so`

This makes `ntdll.so` look for libraries in CrossOver's `lib64/` directory, where `libgnutls.30.dylib` and `D3DMetal.framework` live.

---

## 5. Anti-Cheat Interaction Model

ACE (Anti-Cheat Expert) is Tencent's kernel-mode anti-cheat. On Windows it loads `ACE-BASE.sys` and probes the environment via `NtQueryInformationProcess`. On macOS through CrossOver, it cannot load the real kernel driver, so it takes a user-mode-capable path — but still calls unimplemented `ntoskrnl.exe` functions and probes for Wine.

### 5.1 What ACE Checks

1. **Environment fingerprints:** `wine_get_version`, `HKCU\Software\Wine`, `Z:` drive mapping
2. **Kernel exports:** `NtQuerySystemInformation`, `PsGetProcessImageFileName`, etc.
3. **Dispatcher probes:** `KiUserApcDispatcher`, `KiUserCallbackDispatcher` (tpshell hook detection)
4. **Timing:** `NtDelayExecution` granularity, QPC consistency

### 5.2 How the Patches Satisfy ACE

| ACE Check | Patch Response |
|---|---|
| Missing `ntoskrnl.exe` exports | 17 em-backports return plausible stubs |
| `KiUser*Dispatcher` hook detection | Int3 stub returns `0xCC` breakpoints (tpshell expects to catch these) |
| Timing sensitivity | QPC busy-wait instead of `NtDelayExecution` |
| Wine exports visible | Not hidden by dw-proton (Linux ACE tolerates them); macOS spoofs are optional (see [07-rosetta-and-windows-spoofing.md](project-information/07-rosetta-and-windows-spoofing.md)) |

**⚠️ Important:** The patches do **not** bypass ACE. They make the Wine environment sufficiently Windows-like that ACE's checks pass. If ACE performs additional integrity checks (e.g., on module hashes or thread contexts), those are not addressed here and would require escalation.

---

## 6. Graphics Translation Pipeline

```python
Endfield Engine (Unity IL2CPP)
       │
       ▼
DirectX 11 mode (-force-d3d11)
       │
       ▼
CrossOver D3DMetal (Apple GPTK)  ← CX_GRAPHICS_BACKEND=d3dmetal
       │  Direct translation: DX11 → Metal
       ▼
Metal Framework / Apple Silicon GPU
```sql

### 6.1 Why DirectX 11 is Required

- **DX12:** CrossOver uses `vkd3d` for DX12. Endfield's DXIL/SM6 shaders fail to compile (`Cannot load DXIL conversion library`) → white screen.
- **Vulkan (experimental):** Requires MoltenVK 1.4.2+ (CrossOver ships 1.2.10). Even with 1.4.2, swapchain recreation can cause black screens.
- **DX11:** Routes directly to D3DMetal with zero intermediate hops. Stable, supports MetalFX upscaling (spoofed as NVIDIA DLSS).

### 6.2 Backend Selection

Set in the bottle's `cxbottle.conf`:
```ini
CX_GRAPHICS_BACKEND = "d3dmetal"   # Direct DX→Metal (recommended)

# CX_GRAPHICS_BACKEND = "dxmt"     # Full native D3D11→Metal (alternative)

# CX_GRAPHICS
