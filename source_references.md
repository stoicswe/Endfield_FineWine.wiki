# Source References

This page consolidates the primary sources, patch inventories, and engineering references that underpin the Endfield_FineWine project. It is the canonical index for anyone porting, auditing, or extending the compatibility work.

## Table of Contents

- [Patch Inventory](#patch-inventory)
- [Wine Source & Build](#wine-source--build)
- [CrossOver Integration](#crossover-integration)
- [Anti-Cheat Research](#anti-cheat-research)
- [Graphics & Translation](#graphics--translation)
- [Mod Injection Research](#mod-injection-research)
- [Community & Prior Art](#community--prior-art)
- [Tooling & Scripts](#tooling--scripts)

---

## Patch Inventory

The project's Wine patches are organized into two stages under [`patches/`](../patches/README.md):

### Stage 1 — macOS Rosetta 2 Fixes (`patches/stage1-macos/`)

These are the **two novel discoveries** that clear the VMProtect/TenProtect protector and ACE driver checks on Apple Silicon:

| File | Description |
|---|---|
| [`patches/stage1-macos/0001-ntdll-Rosetta-2-faults-on-plain-NOP-skip-0F-1F.patch`](../patches/stage1-macos/0001-ntdll-Rosetta-2-faults-on-plain-NOP-skip-0F-1F.patch) | **Bug 1:** Decodes multi-byte `0F 1F` NOPs and advances `RIP` past them in `segv_handler`, preventing the infinite SEH recursive fault loop. |
| [`patches/stage1-macos/0002-ntdll-Deliver-EXCEPTION_PRIV_INSTRUCTION-for-privileged-opcodes-on-Rosetta.patch`](../patches/stage1-macos/0002-ntdll-Deliver-EXCEPTION_PRIV_INSTRUCTION-for-privileged-opcodes-on-Rosetta.patch) | **Bug 2:** Classifies privileged instructions like `mov rbx, cr3` as `EXCEPTION_PRIV_INSTRUCTION` (matching Linux) instead of `EXCEPTION_ILLEGAL_INSTRUCTION`, so ACE's anti-VM check passes. |

### Stage 2 — dw-proton Port (`patches/stage2-dwproton/`)

These are the ported Linux Proton fixes from the [dw-proton (Dawn Winery)](https://dawn.wine/) project:

| Subfolder | Description |
|---|---|
| [`patches/stage2-dwproton/em-backports/`](../patches/stage2-dwproton/em-backports/) | 17 `ntoskrnl.exe` kernel function backports (guarded mutexes, process metadata, token/security, bug check callbacks, memory management). |
| [`patches/stage2-dwproton/misc/`](../patches/stage2-dwproton/misc/) | `KiUser*Dispatcher` int3 spoof (defeats tpshell dispatcher hooks), `NtDelayExecution` QPC timing fix, and other misc Wine patches. |
| [`patches/stage2-dwproton/ace-core/`](../patches/stage2-dwproton/ace-core/) | Patches for the Oct-2026 `ACE-CORE*.sys` regression (DriverInit return-address kernel-bit check, `lsass.exe` stub, MDL/section-view fixes, token/directory kernel objects). |

### MoltenVK Patches (`patches/moltenvk/`)

| File | Description |
|---|---|
| [`patches/moltenvk/`](../patches/moltenvk/) | Patches ported from [mary-ext's fork](https://github.com/mary-ext/crossover-wine-endfield) to fix Vulkan swapchain recreation black screens and Snowy Forest GPU hangs. |

---

## Wine Source & Build

### CrossOver Wine Source

- **Source tarballs:** `https://media.codeweavers.com/pub/crossover/source/crossover-sources-26.3.0.tar.gz` (~142 MB)
- **Git mirror:** [`github.com/tbodt/crossover-wine`](https://github.com/tbodt/crossover-wine) (LGPL-2.1)
- **Gcenx fork:** [`github.com/Gcenx/winecx`](https://github.com/Gcenx/winecx) (branch `crossover-wine`)

### Build Toolchain

| Component | Source | Notes |
|---|---|---|
| **Patched Clang/LLVM** | `brew install gcenx/wine/cx-llvm` | Required for `win32on64` (32-bit support). ⚠️ Reported unavailable (GabLeRoux issue #51). |
| **Standard toolchain** | Apple Xcode CLT + Homebrew | Sufficient for **64-bit-only** builds (Endfield is 64-bit only). |
| **Dependencies** | `brew install bison mingw-w64 meson pkg-config freetype gnutls sdl2` | `bison` must be ≥ 3.0 and ahead of `/usr/bin/bison` on PATH. |

### Build Scripts

| Script | Purpose |
|---|---|
| [`scripts/build-wine.sh`](../scripts/build-wine.sh) | One-shot build: deps → fetch → apply → configure → build. |
| [`scripts/swap-into-crossover.sh`](../scripts/swap-into-crossover.sh) | Deploys patched modules into a copy of CrossOver.app, re-seals the bundle. |

---

## CrossOver Integration

### Bundle Layout

```text
/Applications/CrossOver.app/
└── Contents/
    └── SharedSupport/
        └── CrossOver/
            ├── bin/                    ← wine, wineserver, wineloader
            ├── lib/wine/               ← 32-bit PE + .so libraries
            ├── lib64/wine/             ← 64-bit PE + .so libraries
            │   └── apple_gpt/          ← GPTK / D3DMetal payload
            ├── lib64/libMoltenVK.dylib
            └── etc/CrossOver.conf
```yaml

### Bottle Configuration

Bottles live at `~/Library/Application Support/CrossOver/Bottles/<name>/` with key files:

| File | Purpose |
|---|---|
| `cxbottle.conf` | Bottle settings (backend, MSync, DLSS toggles) |
| `*.reg` | Registry hives (per-app DLL overrides, OS version) |
| `drive_c/` | Windows C: drive |
| `dosdevices/` | Drive letter mappings |

### Graphics Backend Keys

| GUI Setting | `cxbottle.conf` Key | Values |
|---|---|---|
| Graphics | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d` |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

---

## Anti-Cheat Research

### dw-proton Fix Commit

- **Commit:** [`b816be489`](https://dawn.wine/dawn-winery/dwproton/commit/b816be489049a10453b470c6a12dcf552ea41773.patch)
- **Description:** "4 misc patches imported from upstream wine" — the int3 spoof, int3 gate, `NtDelayExecution` QPC fix, and (historically) a wintrust bypass.

### Key Patches (Current Tree, Release 11.0-7)

| Patch | File | Purpose |
|---|---|---|
| int3 spoof | `dlls/kernel32/module.c` | Returns `int3` stub for `KiUserApcDispatcher`/`KiUserCallbackDispatcher` |
| int3 gate | `dlls/kernel32/module.c` | `#ifdef __x86_64__` guard; matches `Endfield.exe`/`EM-Win64-Shipping.exe` |
| QPC timing | `dlls/ntdll/unix/sync.c` | `NtDelayExecution` relative waits via `NtQueryPerformanceCounter` |
| em-backports | `dlls/ntoskrnl.exe/` | 17 kernel function implementations/stubs |

### ACE-CORE Regression (Oct 2026)

- **Issue:** [Endfield_FineWine #43](https://github.com/stoicswe/Endfield_FineWine/issues/43)
- **Downstream fix:** [`mary-ext/crossover-wine-endfield`](https://github.com/mary-ext/crossover-wine-endfield)
- **Key patches:**
  - `dwproton/0004` (`09a9cb034e`): Sets bits 48–63 of `DriverInit` return address
  - `macos/0007`: Adds `lsass.exe` stub, started from `wineboot`
  - `upstream/0037–0042`: MDL implementations
  - `dwproton/0007`: Keep section views mapped while locked MDL uses them

### Anti-Cheat References

| Source | URL |
|---|---|
| dw-proton repo | https://dawn.wine/dawn-winery/dwproton |
| dw-proton Wine fork | https://dawn.wine/dawn-winery/wine-dwproton |
| Wine-ntoskrnl (Etaash) | https://github.com/Etaash-mathamsetty/wine-ntoskrnl |
| WineHQ Bug 45083 | https://bugs.winehq.org/show_bug.cgi?id=45083 |
| WineHQ Bug 59411 | https://bugs.winehq.org/show_bug.cgi?id=59411 |
| Wine MR 2044 | https://gitlab.winehq.org/wine/wine/-/merge_requests/2044 |
| Wine Bug 49224 | https://bugs.winehq.org/show_bug.cgi?id=49224 |
| CVE-2024-22830 | https://nvd.nist.gov/vuln/detail/CVE-2024-22830 |
| AreWeAntiCheatYet #1905 | https://github.com/AreWeAntiCheatYet/AreWeAntiCheatYet/issues/1905 |

---

## Graphics & Translation

### Apple Game Porting Toolkit

- **Main page:** https://developer.apple.com/games/game-porting-toolkit/
- **AppleGamingWiki:** https://www.applegamingwiki.com/wiki/Game_Porting_Toolkit
- **GPTK4 coverage:** https://appleinsider.com/articles/26/06/17/apples-game-porting-toolkit-4-is-a-big-improvement-for-modern-game-coders

### DXMT (D3D11 → Metal)

- **Repository:** https://github.com/3Shain/dxmt
- **NGX resource-parameter fix:** https://github.com/3Shain/dxmt/pull/235
- **Issue #233:** https://github.com/3Shain/dxmt/issues/233

### MoltenVK (Vulkan → Metal)

- **Repository:** https://github.com/KhronosGroup/MoltenVK
- **Swapchain fix:** https://github.com/KhronosGroup/MoltenVK/pull/2722

### CrossOver Graphics

| Component | Version (CrossOver 26) |
|---|---|
| Wine | 11.0 |
| vkd3d | 1.18 |
| DXMT | 0.72 |
| D3DMetal | 3.0 |

---

## Mod Injection Research

The `mod-injection/` sub-package contains research-only documentation on getting XXMI Launcher / EFMI working with the patched CrossOver build. No source changes have been made.

| Document | Description |
|---|---|
| [`mod-injection/README.md`](../mod-injection/README.md) | Overview and status |
| [`mod-injection/01-xxmi-efmi-mod-loading.md`](../mod-injection/01-xxmi-efmi-mod-loading.md) | How XXMI Launcher / EFMI loads mods |
| [`mod-injection/02-wine-dll-loading-and-mod-dlls.md`](../mod-injection/02-wine-dll-loading-and-mod-dlls.md) | Wine DLL loading, builtin-vs-native, Wine 11.6 fix |
| [`mod-injection/03-crossover-backend-landscape.md`](../mod-injection/03-crossover-backend-landscape.md) | Four D3D11 implementations in CrossOver 26.x |
| [`mod-injection/04-dwproton-and-related-patches.md`](../mod-injection/04-dwproton-and-related-patches.md) | dwproton patch inventory (no EFMI patches) |
| [`mod-injection/05-known-issues-and-references.md`](../mod-injection/05-known-issues-and-references.md) | Known issues and references |
| [`mod-injection/06-experiment-plan.md`](../mod-injection/06-experiment-plan.md) | Documentation-only experiment plan |
| [`mod-injection/07-load-ordering-and-chaining.md`](../mod-injection/07-load-ordering-and-chaining.md) | Load ordering and mod→backend chaining |
| [`mod-injection/08-patcher-integration-plan.md`](../mod-injection/08-patcher-integration-plan.md) | Integration plan for patcher tools |

### Key Mod Injection References

| Source | URL |
|---|---|
| XXMI Launcher | https://github.com/SpectrumQT/XXMI-Launcher |
| EFMI Package | https://github.com/SpectrumQT/EFMI-Package |
| XXMI Libs Package | https://github.com/SpectrumQT/XXMI-Libs-Package |
| 3DMigoto (upstream) | https://github.com/bo3b/3Dmigoto |
| Wine 11.6 release notes | https://www.winehq.org/news/2026040301 |
| Wine commit a31ec8da | https://github.com/wine-mirror/wine/commit/a31ec8da9572672e04ae46792a398da942649875 |
| WineHQ Bug 43727 | https://bugs.winehq.org/show_bug.cgi?id=43727 |
| ReShade on macOS | https://www.reddit.com/r/macgaming/comments/1kmbi88/reshade_works_on_crossover_25_with_dxmt_in_dx11/ |
| 3dmigoto-arknights-endfield | https://github.com/wakka810/3dmigoto-arknights-endfield |

---

## Community & Prior Art

### CrossOver Building & Patching

| Source | URL |
|---|---|
| sarimarton compile gist | https://gist.github.com/sarimarton/471e9ff8046cc746f6ecb8340f942647 |
| GabLeRoux cloud builder | https://github.com/GabLeRoux/macos-crossover-wine-cloud-builder |
| Gcenx/wine-on-mac | https://github.com/Gcenx/wine-on-mac |
| Gcenx/winecx | https://github.com/Gcenx/winecx |
| Gcenx/macOS_Wine_builds | https://github.com/Gcenx/macOS_Wine_builds |
| MacPorts wine-crossover | https://ports.macports.org/port/wine-crossover/ |
| CXPatcher | https://github.com/italomandara/CXPatcher |
| Gcenx/CrossOver-fixes | https://github.com/Gcenx/CrossOver-fixes |

### CodeWeavers Resources

| Source | URL |
|---|---|
| CrossOver source | https://www.codeweavers.com/crossover/source |
| CrossOver changelog | https://www.codeweavers.com/crossover/changelog |
| CrossOver 26 Advanced Settings | https://support.codeweavers.com/en_US/advanced-settings-in-crossover-mac-26 |
| CrossOver 27 "what's in/out" | https://www.codeweavers.com/blog/mjohnson/2026/6/11/whats-in-and-whats-out-for-crossover-27 |
| ARM64 preview blog | https://www.codeweavers.com/blog/mjohnson/2025/11/6/twist-our-arm64-heres-the-latest-crossover-preview |
| Change bottle directory | https://support.codeweavers.com/change-the-bottle-directory-in-crossover-mac |
| Advanced configuration | https://support.codeweavers.com/en_US/advanced-crossover-mac-configuration |

### Apple Resources

| Source | URL |
|---|---|
| Apple GPTK | https://developer.apple.com/games/game-porting-toolkit/ |
| AppleGamingWiki GPTK | https://www.applegamingwiki.com/wiki/Game_Porting_Toolkit |
| Rosetta translation environment | https://developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment |
| System Integrity Protection | https://support.apple.com/en-us/102149 |

---

## Tooling & Scripts

### Build & Deploy Scripts

| Script | Purpose |
|---|---|
| [`scripts/build-wine.sh`](../scripts/build-wine.sh) | Build patched Wine (deps → fetch → patch → configure → build) |
| [`scripts/swap-into-crossover.sh`](../scripts/swap-into-crossover.sh) | Deploy into a copy of CrossOver.app |
| [`scripts/create-bottle.sh`](../scripts/create-bottle.sh) | Create the "Arknights Endfield" bottle |
| [`scripts/launch-endfield.sh`](../scripts/launch-endfield.sh) | Launch the game with proper flags |
| [`scripts/01-capture-failure.sh`](../scripts/01-capture-failure.sh) | Capture debug logs for bug reports |

### Patcher App

- **Repository:**
