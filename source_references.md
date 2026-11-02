# Source References

This page is the **central index of all external and internal source materials** for the Endfield_FineWine project. It consolidates repositories, patch origins, build dependencies, and reference documentation so contributors, auditors, and power users can trace every component back to its upstream source.

> **Purpose:** Endfield_FineWine does not redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or Arknights: Endfield. Everything in this project is either **original tooling/scripts/documentation** (GPL-3.0-or-later) or **patches applied to Wine sources** (LGPL-2.1-or-later). Use this page to locate the sources you need to build, audit, or extend the project.

---

## 1. Primary Repositories

| Repository | Purpose | License | Access |
|---|---|---|---|
| **[stoicswe/Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine)** | Main project: patches, scripts, patcher app, documentation | GPL-3.0-or-later (tooling) / LGPL-2.1-or-later (Wine patches) | Public GitHub |
| **[stoicswe/Endfield_FineWine/releases](https://github.com/stoicswe/Endfield_FineWine/releases)** | Release patcher binaries and nightly builds | — | Public GitHub |
| **[mary-ext/crossover-wine-endfield](https://github.com/mary-ext/crossover-wine-endfield)** | Downstream fork with the ACE-CORE fix (`dwproton/0004`, `macos/0007`) | — | Public GitHub |

### Cloning the Main Repository

```bash

# Clone with your fork URL

git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Add the upstream remote to track official changes

git remote add upstream https://github.com/stoicswe/Endfield_FineWine.git
git fetch upstream
```text

---

## 2. Wine Source & Patch Provenance

The patched Wine modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) are derived from **CrossOver 26.3 / Wine 11.0** source, with patches from two families:

### 2.1 CrossOver Wine Source

CrossOver is CodeWeavers' commercial Wine distribution. The Wine portions remain **LGPL-2.1-or-later**.

| Item | Source | Notes |
|---|---|---|
| CrossOver source page | <https://www.codeweavers.com/crossover/source> | May return HTTP 403 to automated fetchers; use a browser |
| Source tarball pattern | `https://media.codeweavers.com/pub/crossover/source/crossover-sources-<VERSION>.tar.gz` | Example: `crossover-sources-26.3.0.tar.gz` (~142 MB) |
| Git mirror | <https://github.com/tbodt/crossover-wine> | Unofficial mirror |
| Community build fork | <https://github.com/Gcenx/winecx> | Branch: `crossover-wine` |

> **Note:** The CrossOver 26.3.0 source tarball does **not** bundle `clang`/`llvm`. Its `sources/` directory contains `android, cabextract, freetype, glib, gnutls, makedep, moltenvk, po4a, vkd3d, wine` — no compiler source.

### 2.2 dw-proton (Dawn Winery) Patches

The Linux ACE anti-cheat patches that form the basis of stage 2.

| Item | Source | Status |
|---|---|---|
| dw-proton repo (Anubis-walled) | <https://dawn.wine/dawn-winery/dwproton> | Requires browser / proof-of-work |
| GitHub mirror | <https://github.com/dawn-winery/dwproton-mirror> | Public mirror |
| Wine fork proxy | <https://github.com/NelloKudo/wine-dwproton> | Used to read current sources |
| Historical `patches/wine/` tree | <https://github.com/TomerGamerTV/dwproton> | Pre-`11.0-2` layout |
| Fix commit | `b816be489049a10453b470c6a12dcf552ea41773` | "4 misc patches imported from upstream wine" |
| Wine submodule pin (11.0-7) | `e75e5bd2bc5a0eb70852d0081485c4faa99bc3f6` | Branch: `base` |

> **Structural note:** The `patches/wine/` folder was deleted between releases `11.0-1` and `11.0-2`. Wine patches now live in the `wine-dwproton` submodule fork. Do not look for `patches/wine/` in current releases.

### 2.3 Patch Locations in This Repository

All patches are stored under `patches/`:

```text
patches/
├── x64/
│   ├── stage1-macos/          # Novel Rosetta 2 signal fixes (this project)
│   ├── stage2-dwproton/       # dw-proton ACE backports
│   │   ├── ace-core/          # ACE-CORE regression patches (0001–0019)
│   │   └── misc/              # int3 spoof, NtDelayExecution QPC, etc.
│   └── moltenvk/              # Patched MoltenVK (ported from mary-ext)
└── README.md                  # Patch inventory + licensing
```text

Key patch files:

| Patch File | Origin | Purpose |
|---|---|---|
| `patches/x64/stage1-macos/0001-signal-nop-skip.patch` | Endfield_FineWine (novel) | Rosetta 2 `0F 1F` NOP decode-and-skip |
| `patches/x64/stage1-macos/0002-privileged-instr.patch` | Endfield_FineWine (novel) | `mov cr3` → `EXCEPTION_PRIV_INSTRUCTION` |
| `patches/x64/stage2-dwproton/misc/0009-int3-spoof.patch` | dw-proton | `KiUser*Dispatcher` int3 stub |
| `patches/x64/stage2-dwproton/misc/0010-qpc-delay.patch` | dw-proton | `NtDelayExecution` QPC timing |
| `patches/x64/stage2-dwproton/ace-core/0003-driverinit-return-addr.patch` | mary-ext / dwproton `09a9cb034e` | ACE-CORE `DriverInit` return-address kernel bits |
| `patches/x64/stage2-dwproton/ace-core/0007-lsass-stub.patch` | mary-ext / `macos/0007` | `lsass.exe` stub + wineboot integration |
| `patches/x64/stage2-dwproton/ace-core/0010-mdl-section-view.patch` | mary-ext / upstream `0037–0042` | MDL implementations + section-view deferral |

See [`patches/README.md`](../patches/README.md) for the full inventory and licensing details.

---

## 3. Graphics Sources

Endfield_FineWine touches three graphics translation layers. None are bundled in the source repository; they are obtained from their respective upstreams.

### 3.1 DXMT (D3D11 → Metal)

| Item | Source | Version Notes |
|---|---|---|
| DXMT project | <https://github.com/3Shain/dxmt> | Latest v0.80 (2026-04-23) |
| NGX resource-parameter fix | <https://github.com/3Shain/dxmt/pull/235> | Required for DLSS under DXMT |
| Issue tracking | <https://github.com/3Shain/dxmt/issues/233> | Reported by LANCYPANCY |

CrossOver 26.3 bundles **DXMT 0.80**. FineWine 1.2.3 preserves the source app's DXMT modules and does **not** install the NGX fix.

### 3.2 MoltenVK (Vulkan → Metal)

| Item | Source | Version Notes |
|---|---|---|
| MoltenVK project | <https://github.com/KhronosGroup/MoltenVK> | Apache-2.0 |
| Swapchain recreation fix | <https://github.com/KhronosGroup/MoltenVK/pull/2722> | Fixed in 1.4.2 |
| Patched fork | <https://github.com/mary-ext/crossover-wine-endfield> | Fixes Snowy Forest GPU hang + polygon artifacts |

CrossOver 26.2 bundles MoltenVK 1.2.10 (black screen after swapchain recreation). `swap-into-crossover.sh` downloads **1.4.2** by default (`MVK_VER` to pin another release).

### 3.3 GPTK / D3DMetal (DirectX → Metal)

| Item | Source | Notes |
|---|---|---|
| Apple Game Porting Toolkit | <https://developer.apple.com/games/game-porting-toolkit/> | Evaluation-only; download yourself |
| GPTK4 download page | <https://developer.apple.com/download/all/?q=game%20porting%20toolkit> | Sign in with Apple ID |
| File to download | "Evaluation environment for Windows games 4.x" | DMG contains `redist/lib/external/` |

> **Important:** GPTK4 is **never bundled or redistributed** by this project. The patcher app reads the DMG you supply. Only `lib64/apple_gptk/external/` is replaced.

---

## 4. Build Dependencies & Toolchain

The build scripts require the following external tools and libraries.

### 4.1 System Requirements

| Dependency | Minimum | Install Command | Notes |
|---|---|---|---|
| macOS | 15 (Sequoia) | — | Tested on 26.5 / 27.0 |
| Hardware | Apple Silicon (M-series) | — | Intel not supported |
| Rosetta 2 | Required | `softwareupdate --install-rosetta --agree-to-license` | x86_64 Wine runs under Rosetta |
| Xcode CLT | Latest | `xcode-select --install` | Provides clang, git, make |
| Homebrew | Latest | <https://brew.sh> | Apple Silicon: `/opt/homebrew` |
| CrossOver | 26.3 | <https://www.codeweavers.com/crossover> | Licensed; Wine 11.0 ABI match |

### 4.2 Homebrew Packages

```bash

# Core build dependencies

brew install bison mingw-w64 meson pkg-config

# Runtime libraries (optional, for full builds)

brew install freetype gnutls molten-vk sdl2

# Patched CrossOver clang (if building win32on64)

# brew install gcenx/wine/cx-llvm   # ⚠️ Reportedly unavailable (issue #51)

```html

> **⚠️ Bison version:** Homebrew's `bison` must be **≥ 3.0** and ahead of macOS system bison (2.3) on `PATH`. Verify with `which bison` — it must not be `/usr/bin/bison`.

### 4.3 Source Downloads

| Component | URL | Size |
|---|---|---|
| CrossOver 26.3 source | `https://media.codeweavers.com/pub/crossover/source/crossover-sources-26.3.0.tar.gz` | ~142 MB |
| GPTK4 DMG | Apple Developer Downloads | Varies |

---

## 5. Internal Documentation Index

The project's own documentation is split between user-facing guides and engineering write-ups.

### 5.1 User Guides (`docs/`)

| Document | Path | Covers |
|---|---|---|
| Installation & setup | `docs/installation.md` | Requirements, building, deploying, bottle creation, launching, debug logging |
| Graphics & performance | `docs/graphics-performance.md` | Backend selection (D3DMetal/DXMT/DXVK), GPTK4 upgrade, DLSS |
| Troubleshooting | `docs/troubleshooting.md` | Common failures, damaged bundle, white screen, error 1114 |
| 16
