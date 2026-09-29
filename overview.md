# Endfield_FineWine — Arknights: Endfield on Apple Silicon

> **Status:** ✅ Working – verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3) and on M3 / macOS 26.5.  
> **Quick start:** Use the latest release patcher or follow the manual build steps below.  

---  

## Project Information

| Item | Details |
|------|---------|
| **Name** | Endfield_FineWine |
| **Description** | Use the latest available release patcher from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases). |
| **README badge** | ![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg) [![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml) [![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml) |
| **What this is** | A set of **patches** to CrossOver’s (LGPL) Wine, plus **scripts** and **documentation** to build, deploy, and run Arknights: Endfield on Apple Silicon macOS. It does **not** contain or redistribute CrossOver, Wine, Apple’s Game Porting Toolkit, or the game – you bring your own licensed copies of each. |
| **Scope & ethics** | Compatibility work (same category as Valve’s Proton on Linux). No in‑game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE)). Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple. |

---  

## Hardware Specs & Real‑World Performance

| Mac tier | Recommended settings | Expected FPS |
|----------|----------------------|--------------|
| **M4 Pro / M3 Pro / M4 Max (24 GB+)** | Medium, 100 % render scale | ~60 FPS |
| **Base M1 / M2 / M3 / M4 (16 GB)** | Low / Very Low | 30–45 FPS |
| **MacBook Air (any chip)** | ❌ **Not recommended** – no active cooling | — |

### Thermal & CPU Behaviour

- **CPU:** Rosetta 2 JIT translation + Unity IL2CPP main thread peg at ~100 % sustained.  
- **Temperature:** ~90 °C on actively cooled Macs (MacBook Pro, Mac Studio, Mac mini).  
- **Swap pressure:** Unified memory means the game’s 5–6 GB GPU allocation competes with the OS and other apps; quit heavy background apps before launching.  

### ⚠️ MacBook Air – OFF‑LIMITS

MacBook Air has no active fans. Sustained CPU translation under Rosetta generates intense heat, causing severe throttling, stuttering, and frequent freezes. An actively cooled machine is required.  

### Bottleneck Summary

Gameplay performance is **CPU‑ and RAM‑bound**, not GPU‑bound:  

1. Rosetta 2 JIT overhead (x86_64 → arm64).  
2. Unity’s single‑threaded render dispatch.  
3. Unified memory pressure (5–6 GB VRAM + system RAM).  

---  

## Quick Start

### 1. Using the Patcher.app

1. Download the latest release from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).  
2. Mount the **“Evaluation environment for Windows games …”** DMG (contains Apple’s Game Porting Toolkit 4).  
3. Run **Patcher.app** – it will:  
  - Build the patched Wine (deps → fetch → patch → configure → build).  
  - Deploy the patched modules into a copy of CrossOver (`CrossOver_Endfield_Patch.app`).  
  - Re‑sign the bundle and make it ready to launch.  

> **Note:** The patcher can also install Apple’s GPTK 4 / D3DMetal if you mount the DMG first – it reads the DMG but never bundles it.  

### 2. Manual Build and Installation

#### Dependencies

| Platform | Requirement |
|----------|-------------|
| **Mac** | Apple Silicon (M‑series). Intel is not supported. |
| **macOS** | 15 (Sequoia) or newer – tested on 27.0 and 26.5. |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`). |
| **CrossOver** | **26.3** (licensed, from [codeweavers.com](https://www.codeweavers.com/crossover)). |
| **Xcode CLT / Homebrew** | `xcode-select --install` • [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10‑core M4, longer on fewer cores. |

#### Cloning and Building Locally

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# One‑shot build (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all
```bash

Or step‑by‑step (useful for debugging):

```bash

# 1️⃣ Install build dependencies

./scripts/build-wine.sh deps

# 2️⃣ Download CrossOver 26.3 source

./scripts/build-wine.sh fetch

# 3️⃣ Apply all patches

./scripts/build-wine.sh apply

# 4️⃣ Configure (64‑bit only, under Rosetta)

./scripts/build-wine.sh configure

# 5️⃣ Build

./scripts/build-wine.sh build
```bash

#### Deploy into CrossOver – scripted (recommended)

```bash
./scripts/swap-into-crossover.sh
```bash

This copies `/Applications/CrossOver.app` into a staging folder, swaps the three patched modules (plus optional GPTK4 D3DMetal), re‑signs the bundle, and places the result at `/Applications/CrossOver_Endfield_Patch.app`.

#### Deploy into CrossOver – manual (for audit)

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Swap the three patched modules (backup originals)

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done
cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# Add the required rpath to ntdll.so (required for D3DMetal)

install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re‑seal the outer bundle (ad‑hoc signature)

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

> **Why re‑seal?** A bundle with a broken code‑signature is flagged as “damaged” and every binary inside is killed. The script re‑applies a valid ad‑hoc signature while preserving the original entitlements.

#### Create the bottle and install the game

```bash
./scripts/create-bottle.sh    # "Arknights Endfield": Windows 11 64‑bit, D3DMetal + DLSS + MSync
```bash

Then install the Gryphline launcher into the bottle (download from https://endfield.gryphline.com) via CrossOver’s **Install Application into Bottle** menu, or:

```bash
./scripts/create-bottle.sh   # re‑applies settings to an existing bottle
```bash

#### Run the game

**From the Gryphline launcher (recommended):**  

1. Open **CrossOver_Endfield_Patch** (not the stock CrossOver).  
2. Select the **Arknights Endfield** bottle.  
3. Double‑click **GRYPHLINK**.  
4. Use the **dropdown next to the Start button → “Launch with DirectX 11”**.  

**Or launch directly:**  

```bash
CXR="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXR/bin/wine" --bottle "Arknights Endfield" \
  --cx-app "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```bash

**Debug logging:**  

```bash
DEBUG=light ./scripts/launch-endfield.sh   # Wine errors only
DEBUG=1 ./scripts/launch-endfield.sh      # Full CrossOver log (heavy)
```bash

---  

## Technical Architecture (Under The Hood)

### 2.1 Rosetta 2 Signal‑Handling Bug Fixes

Both core fixes live in `dlls/ntdll/unix/signal_x86_64.c` (Wine’s x86_64 Unix signal handler).  

| Bug | Symptom | Fix |
|-----|---------|-----|
| **Plain NOP (`0F 1F`) fault** | Rosetta raises `EXC_BAD_INSTRUCTION` on every multi‑byte NOP emitted by VMProtect/TenProtect. | Decode the NOP length (mod/rm, SIB, displacement) and advance `RIP` past it in `handle_cet_nop`. |
| **Privileged instruction (`mov reg, cr3`)** | Rosetta reports `EXCEPTION_ILLEGAL_INSTRUCTION`; ACE receives the wrong exception code → “driver error 13”. | In `segv_handler`, inspect the faulting opcode with `is_privileged_instr()`. If privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` (matching Linux). |

These fixes are **general** to any VMProtect/TenProtect‑protected game on Apple Silicon, not just Endfield. They are worth upstreaming to CodeWeavers (see Bug 45083).  

### 2.2 dw‑proton Anti‑Cheat Port

The Linux dw‑proton patches (commit `b816be489…`) provide the minimal set needed for Endfield to launch:

| Patch | File | Purpose |
|-------|------|---------|
| **int3‑stub `KiUser*Dispatcher`** | `dlls/kernel32/module.c` | Spoof `GetProcAddress` for `KiUserApcDispatcher` / `KiUserCallbackDispatcher` to return a naked `int3` (`0xCC`) instead of the real address. |
| **`ntoskrnl.exe` em‑backports** | `dlls/ntoskrnl/…` | Implement 17 kernel functions ACE calls (e.g., `KeAcquireGuardedMutex`, `PsGetProcessImageFileName`, `MmGetPhysicalMemoryRanges`, etc.). |
| **`NtDelayExecution` via QPC** | `dlls/ntdll/unix/sync.c` | Replace relative waits with high‑resolution `QueryPerformanceCounter` + busy‑`select()` loop. |
| **wintrust bypass (removed)** | `dlls/wintrust/wintrust_main.c` | Historically hid `winex11`/`winewayland` from ACE; now removed and irrelevant on macOS. |

The int3 hack is guarded by `#ifdef __x86_64__` and a process‑name gate (`Endfield.exe` or `EM‑Win64‑Shipping.exe`), so it **only compiles in an x86_64 Wine build** (the Rosetta‑translated build we use).  

### 2.3 Module Swap Architecture

Instead of rebuilding the whole CrossOver app, we **swap only three core modules** into a copy of CrossOver:

| Module | Path in CrossOver | What it contains |
|--------|-------------------|------------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 NOP‑skip, QPC timing, privileged‑instruction handling |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, fonts, TLS, etc.) stay stock CodeWeavers binaries.  

#### The `LC_RPATH` / `cxcompatdb.so` Dependency

`ntdll.so` dynamically loads `cxcompatdb.so` at process start to configure graphics backends (e.g., `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` located in `lib64/`. Because our minimal build did **not** carry the custom rpath, `cxcompatdb.so` silently failed to load, causing a fallback to WineD3D and the error `80004005` (DirectX device creation failure).  

**Fix:** `install_name_tool -add_rpath "@loader_path/../../../lib64" …/ntdll.so` followed by an ad‑hoc re‑sign. This is automated in `swap-into-crossover.sh`.  

### 2.4 Graphics Translation Pipeline

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64‑bit)"]
    Armor["Protector (VMProtect / TenProtect)"]
    ACE["ACE Anti‑Cheat (ACE‑Base64.dll, ACE‑Service64.exe, ACE‑BASE.sys)"]
    Graphics["DirectX 11 (default) → D3DMetal"]
    D3DMetal["Apple D3DMetal (GPTK 3.0 / 4.0)"]
    Metal["Apple Silicon GPU (Metal 3 / 4)"]
    Game --> Armor
    Armor --> ACE
    ACE --> Graphics
    Graphics --> D3DMetal
    D3DMetal --> Metal
```html

- **DirectX 11** routes straight into **Apple D3DMetal** (no intermediate Vulkan/MoltenVK hop).  
- **DirectX 12** uses `vkd3d` → Vulkan → MoltenVK → Metal; shader compilation often fails, leading to a white screen.  
- **Vulkan** (experimental) works with **MoltenVK 1.4.2+** (the patched version bundled by `swap-into-crossover.sh`).  

**Recommendation:** launch the game with **“Launch with DirectX 11”** (dropdown in the Gryphline launcher) or pass `-force-d3d11`.  

---  

## License

- **Scripts (`scripts/`) and documentation (`docs/`, README):** MIT License.  
- **Patches (`patches/`):** LGPL‑2.1‑or‑later (Wine’s license). The `stage2-dwproton/` patches retain the upstream dw‑proton authors’ rights.  
- **Built artifacts (e.g., `FineWine Patcher.app`):** bundle patched Wine modules (LGPL‑2.1‑or‑later) and MoltenVK (Apache‑2.0). See `patcher-app/README.md` for source‑offer details.  

---  

## Credits

- **[dw‑proton / Dawn Winery](https://dawn.wine/)** – original Linux ACE/Endfield patches.  
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and **[Wine](https://www.winehq.org/)** – foundation.  
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** – D3DMetal.  
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** – Vulkan‑on‑Metal layer (Apache‑2.0).  
- **WineHQ Bug 45083** reporters – prior art that framed the Rosetta VMProtect problem.  

---  

## Contributing / Upstreaming

- The two Rosetta signal‑handling fixes are **general CrossOver‑on‑Apple‑Silicon bugs** and merit a bug report to CodeWeavers (reference Bug 45083).  
- Pull requests that improve the build/deploy scripts, package the patched bundle (e.g., a CXPatcher‑style overlay), or add testing on additional chips/macOS versions are welcome – see **[CONTRIBUTING.md](CONTRIBUTING.md)**.  

---  

## See Also

- **[graphics-performance.md](graphics-performance.md)** – detailed graphics backends, optional GPTK4 upgrade, and experimental Vulkan notes.  
- **[troubleshooting.md](troubleshooting.md)** – common failures and fixes (damaged bundle, white screen, error 1114, etc.).  
- **[14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)** – measured performance on 16 GB Macs, memory‑pressure freeze, and optimisation tips.  
- **[10-milestone-1-results.md](10-milestone-1-results.md)** – the real failure signature captured on stock CrossOver.  
- **[11-linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md)** – how the Linux failure differs from our macOS crash.  

---  

## References

- [references.md](references.md) – consolidated source list.  
- [01‑ace‑anticheat‑and‑endfield.md](01-ace-anticheat-and-endfield.md)  
- [02‑dwproton‑ace‑patches.md](02-dwproton-ace-patches.md)  
- [03‑crossover‑wine‑architecture.md](03-crossover-wine-architecture.md)  
- [04‑building‑crossover‑wine.md](04-building-crossover-wine.md)  
- [05‑swapping‑into‑crossover.md](05-swapping-into-crossover.md)  
- [06‑graphics‑and‑gptk.md](06-graphics-and-gptk.md)  
- [07‑rosetta‑and‑windows‑spoofing.md](07-rosetta-and-windows-spoofing.md)  
- [10‑milestone‑1‑results.md](10-milestone-1-results.md)  
- [12‑stage1‑protector‑fault.md](12-stage1-protector-fault.md)  
- [13‑working‑solution.md](13-working-solution.md)  

---  

*This overview page is the entry point for the Endfield_FineWine wiki. All deeper technical details, step‑by‑step guides, and troubleshooting information are linked above.*
