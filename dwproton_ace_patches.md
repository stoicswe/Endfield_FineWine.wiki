# dwproton_ace_patches - How It Works

## Overview

The `dwproton_ace_patches` page documents the technical implementation that enables **Arknights: Endfield** to run on Apple Silicon macOS through CrossOver Wine. This project represents a significant compatibility achievement, transforming what was previously rated as "Installs, Will Not Run" into a fully functional gaming environment.

### Project Context

This work is part of the **Endfield_FineWine** project, which aims to provide near-native macOS gaming experience for Arknights: Endfield through custom-patched CrossOver Wine. The patches are based on the **dw-proton (Dawn Winery)** project's anti-cheat compatibility solutions, adapted specifically for the macOS environment.

## Technical Architecture

### Core Problem Statement

Arknights: Endfield was previously blocked on macOS by three independent layers:

1. **VMProtect/TenProtect ("tpshell") protector layer** (`EndfieldBase.dll`)
2. **ACE (Anti-Cheat Expert) Anti-Cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys`)
3. **Graphics translation pipeline** (Unity IL2CPP rendering via D3DMetal/DirectX 11)

### Solution Architecture

The solution combines multiple novel technical approaches:

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect/TenProtect)"]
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

## Key Technical Innovations

### 1. Rosetta 2 Signal Handling Fixes

#### Bug 1: Multi-byte NOP Faults

**Problem:** VMProtect emits hundreds of thousands of `0F 1F` NOP instructions (e.g., `0F 1F C1` = `nop ecx`). Under standard x86 hardware, these are valid no-op instructions. Under Rosetta 2, some forms of `0F 1F` erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`), triggering Wine's SEH exception handling and causing infinite recursive faults.

**Fix:** In `dlls/ntdll/unix/signal_x86_64.c`, when an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length and increment `RIP` past the instruction.

**Location:** `patches/stage1-macos/dlls/ntdll/unix/signal_x86_64.c`

#### Bug 2: Privileged Instruction Misclassification

**Problem:** ACE's kernel driver reads `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware, this causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. Under Rosetta 2, executing `mov rbx, cr3` generates an invalid opcode fault instead of `#GP`, causing ACE to abort with "driver error 13."

**Fix:** In `segv_handler`, inspect the faulting opcode with Wine's `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION` when appropriate.

### 2. Anti-Cheat Port from dw-proton

#### Module Swap Architecture

Instead of replacing the entire CrossOver app, the project performs surgical module replacement of only three core modules:

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

#### Anti-Cheat Components

1. **`ntoskrnl.exe` backports (17 kernel routines):**
  - Guarded mutex primitives: `KeAcquireGuardedMutex`, `KeReleaseGuardedMutex`
  - Process and session metadata: `PsGetProcessSessionId`, `PsGetProcessCreateTimeQuadPart`, `PsGetThreadProcess`, `PsGetProcessImageFileName`, `SeLocateProcessImageName`
  - Token & security: `PsReferencePrimaryToken`
  - Bug check callbacks: `KeRegisterBugCheckCallback`, `KeRegisterBugCheckReasonCallback`, `KeDeregisterBugCheckReasonCallback`
  - Memory & thread tracking: `MmGetVirtualForPhysical`, `MmGetPhysicalMemoryRanges`, `PsGetContextThread`, `KeCapturePersistentThreadState`

2. **`KiUser*Dispatcher` int3 spoof (`kernel32.dll`):**
  - Spoofs `GetProcAddress` for `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to return an `int3` stub
  - Defeats ACE's TenProtect dispatcher hook without exposing real dispatcher addresses

3. **`NtDelayExecution` via QPC timing (`ntdll.so`):**
  - Replaces relative waits with high-resolution QueryPerformanceCounter (QPC) spin loops
  - Avoids ACE anti-cheat timeouts

### 3. Dynamic Linker `LC_RPATH` Corrections

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends. `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`. Because the minimal build didn't carry the custom rpath, `cxcompatdb.so` would silently fail to load, falling back to WineD3D.

**Solution:** Scripts (`swap-into-crossover.sh` and `PatcherEngine.swift`) bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`.

## Implementation Details

### Build Process

#### Dependencies

| Component | Requirement |
|---|---|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | Required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10-core M4, longer on fewer cores |

#### Building the Patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# One shot: deps -> fetch source -> apply patches -> configure -> build (~20-60 min)

./scripts/build-wine.sh all

# Or step by step:

./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # git apply all 24 patches
./scripts/build-wine.sh configure  # 64-bit-only, under `arch -x86_64`
./scripts/build-wine.sh build      # make -j
```bash

### Module Swap Implementation

#### Scripted Deployment (Recommended)

```bash
./scripts/swap-into-crossover.sh
```bash

This copies `/Applications/CrossOver.app` into a staging folder, swaps in the patched modules, re-seals the whole bundle with an ad-hoc signature, verifies it, and moves it into place as `/Applications/CrossOver_Endfield_Patch.app`.

#### Manual Deployment

```bash

# Copy CrossOver (must be 26.3) so the original stays intact

APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the 3 patched modules (move the originals aside as backups)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# ntdll.so needs CrossOver's lib64 rpath (cxcompatdb -> gnutls -> D3DMetal), then an ad-hoc signature

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re-seal the outer bundle ad-hoc (nested CodeWeavers signatures and the app's entitlements are

# kept) and verify it BEFORE the first launch — a bundle with a broken seal gets flagged as

# "damaged" and every binary in it is killed. Don\'t just delete the seal.

xattr -drs com.apple.quarantine "$APP"; xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```python

## Graphics Translation Pipeline

### Recommended Configuration (October 2026)

| Setting | Value |
|---|---|
| **CrossOver Backend** | `dxmt` (`CX_GRAPHICS_BACKEND=dxmt`) |
| **Launch Flag** | `-force-d3d11` |
| **GPTK Patch** | v4 (Game Porting Toolkit 4) — **highly recommended** |
| **Upscaling** | **TAAU** or **AMD FSR3** on stock DXMT; **DLSS via MetalFX** with the NGX fix below |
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

### DLSS under DXMT: Stock and Patched Builds

DXMT's `nvngx.dll` already implements DLSS upscaling through **MetalFX Temporal**. In CrossOver 26.3's bundled DXMT 0.80, Endfield hits a parameter-conversion bug: the game stores input textures through `SetVoidPointer`, while `NVSDK_NGX_D3D11_EvaluateFeature` retrieves them as `ID3D11Resource *`. The missing conversion in `castable()` makes that lookup fail, producing `NGX: missing evaluation parameter Color` and a black scene.

[3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) proposes the resource-pointer conversions, preserving the original pointer. It addresses [3Shain/dxmt#233](https://github.com/3Shain/dxmt/issues/233), reported by LANCYPANCY; windlandneko supplied the PR and an Endfield A/B gameplay test on DXMT 0.80. See [FineWine #48](https://github.com/stoicswe/Endfield_FineWine/issues/48) for the discussion and test details.

- **Stock CrossOver 26.3 / DXMT 0.80:** use **TAAU** or **AMD FSR3**. FineWine 1.2.3 updates Wine and MoltenVK while retaining the source CrossOver app's DXMT modules, so installing that release alone leaves this bug in place.
- **DXMT with the NGX fix:** DLSS upscaling has been tested working in Endfield's D3D11 path. Enable the bottle's **DLSS (MetalFX)** toggle (`DXMT_ENABLE_NVEXT=1`) and select DLSS in the game's graphics settings.

## Mod Loading Support

### XXMI/EFMI Mod Loading Architecture

The project includes comprehensive research into XXMI Launcher / EFMI mod loading, covering:

- **Package layout:** `EFMI/d3d11.dll`, `EFMI/d3dx.ini`, `EFMI/3dmloader.dll`, `EFMI/Mods/`
- **Injection sequence:** Start game process → poll for `Endfield.exe` → inject `EFMI/d3d11.dll` via `CreateRemoteThread`
- **Chain loading:** `[System] proxy_d3d11=<backend d3d11.dll>` option for mod→backend chaining
- **Load ordering:** Bare-name vs full-path resolution rules in Wine 11.0

### Mod Chain Integration

The project includes integration of mod-chain support into patching tools:

```bash

# Optional mod chain phase (env-gated)

MOD_CHAIN=1 MOD_BOTTLE="Arknights Endfield" MOD_APP="$DEST_APP" \
  ./scripts/swap-into-crossover.sh
```bash

**Key features:**
- Detects bottle backend (`d3dmetal`/`dxmt`/`dxvk`)
- Locates EFMI folder via XXMI config or default paths
- Backs up `d3dx.ini` → `d3dx.ini.cxorig`
- Edits `[System]` section with `proxy_d3d11=<target>` path
- Writes state file `EFMI/d3dx.ini.finewine-chain`
- Verifies marker and proxy line presence

## License and Credits

### Licensing

- **Scripts (`scripts/`) and documentation (`docs/`, README):** [MIT](LICENSE)
- **Patches (`patches/`):** These are modifications to **Wine**, so they are **LGPL-2.1-or-later** (Wine's license) — MIT cannot relicense them. The `stage2-dwproton/` patches originate from the **dw-proton (Dawn Winery)** project and retain their upstream authors' rights. See [patches/README.md](patches/README.md).
- This repo's **source** does not include Wine, CrossOver, Apple's GPTK, or the game. Built artifacts (e.g., `FineWine Patcher.app`) bundle the patched Wine modules (**LGPL-2.1-or-later**) and MoltenVK (**Apache-2.0**) — see [patcher-app/README.md](patcher-app/README.md) for the corresponding-source offer.

### Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — the Linux ACE/Endfield patches that stage 2 ports.
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and the **[Wine](https://www.winehq.org/)** project — the foundation this builds on.
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal.
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — the Vulkan-on-Metal layer (Apache-2.0); bundled patched in the patcher app.
- **WineHQ Bug 45083** reporters — the prior art that framed the Rosetta VMProtect problem.

## Contributing Guidelines

### Upstream Contributions

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs and are worth reporting to **CodeWeavers** (with Bug 45083 as reference).

### Local Improvements

- PRs to improve the build/deploy scripts, packaging (e.g., a CXPatcher-style overlay), and testing on more chips/macOS versions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

## Technical References

### Key Documentation Files

- [docs/technical.md](docs/technical.md) — Full architectural deep dive
- [docs/installation.md](docs/installation.md) — Complete step-by-step installation guide
