# Endfield_FineWine — Arknights: Endfield on Apple Silicon

**Arknights: Endfield** can be run on Apple Silicon macOS using a **custom‑patched CrossOver Wine**. This project supplies the necessary compatibility edits (patches, scripts, and documentation) to achieve a near‑native gaming experience. It does **not** bypass the anti‑cheat, does not modify game logic, and does not redistribute CrossOver, Wine, Apple’s Game Porting Toolkit, or the game itself.  

---  

## Project Overview

Arknights: Endfield (Gryphline / Tencent) is a Unity IL2CPP title protected by **TenProtect** (the “tpshell” VMProtect/TenProtect anti‑tamper layer) and **ACE (Anti‑Cheat Expert)**, Tencent’s anti‑cheat system. On macOS, the game fails to launch under stock CrossOver because:

1. **Stage 1 – Protector fault** – the `EndfieldBase.dll` anti‑tamper layer raises an execute‑fault at a constant address (`0x6CD268`) and enters a colliding‑unwind loop, causing a stack overflow before ACE even loads.  
2. **Stage 2 – ACE anti‑cheat** – once the protector is cleared, ACE requires kernel‑mode functions (`ntoskrnl.exe`) that stock Wine does not implement, and it probes the Wine environment (e.g., `KiUser*Dispatcher`, CPUID).  

The solution combines **two novel Rosetta 2 signal‑handling fixes**, a **port of the dw‑proton anti‑cheat patches**, a **surgical module swap** into a copy of CrossOver, and **graphics translation** via Apple’s **D3DMetal** (DirectX 11 → Metal).  

---  

## Hardware Specs & Real‑World Performance

| Tested Machine | CPU | RAM | macOS | CrossOver | FPS (Medium, 100 % render) |
|----------------|-----|-----|-------|-----------|----------------------------|
| Apple M4 Pro (12‑core) | 8 P + 4 E | 24 GB | 27.0 | 26.2 / 26.3 | **≈ 60 FPS** |
| Apple M3 (8‑core) | 8 P + 4 E | 24 GB | 26.5 | 26.2 / 26.3 | **≈ 60 FPS** |
| Apple M4 (8‑core) | 8 P + 4 E | 16 GB | 27.0 | 26.3 | **≈ 30–45 FPS** (Low settings) |

- **MacBook Air** is **off‑limits** – no active cooling, thermal throttling > 90 °C, CPU‑bound performance.  
- Performance is **CPU + RAM bound**, not GPU bound.  
- For detailed numbers, see **[14‑performance-on-16gb-macs.md](14-performance-on-16gb-macs.md)**.  

---  

## Quick Start

### Using the Patcher.app

1. Download the latest **Patcher.app** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).  
2. Run the app – it will fetch the required dependencies, build the patched Wine, and create a ready‑to‑use CrossOver bundle (`CrossOver_Endfield_Patch.app`).  

### Manual Build and Installation

#### Dependencies

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M‑series). Intel not supported. |
| **macOS** | 15 (Sequoia) or newer – tested on 27.0 and 26.5. |
| **Rosetta 2** | Must be installed (`softwareupdate --install-rosetta --agree-to-license`). |
| **CrossOver** | **26.3** (licensed, from [codeweavers.com](https://www.codeweavers.com/crossover)). |
| **Xcode CLT / Homebrew** | `xcode-select --install` and [brew.sh](https://brew.sh). |
| **Disk / time** | ~5 GB for the build tree; ~10 min on a 10‑core M4, longer on fewer cores. |

#### Cloning and Building Locally

```bash

# 1️⃣ Clone your fork (or the official repo)

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# 2️⃣ Build the patched Wine (deps → fetch → patch → configure → build)

./scripts/build-wine.sh all
```bash

Or step‑by‑step (useful for debugging):

```bash
./scripts/build-wine.sh deps       # install Homebrew deps (bison, mingw-w64, meson, …)
./scripts/build-wine.sh fetch      # download CrossOver 26.3 source (~142 MiB)
./scripts/build-wine.sh apply      # apply all 24 patches
./scripts/build-wine.sh configure  # 64‑bit only, under `arch -x86_64`
./scripts/build-wine.sh build      # make -j (≈10 min on M4)
```yaml

**Notes**

- No `cx-llvm` / `win32on64` compiler is needed – Endfield is 64‑bit only.  
- The build produces a **64‑bit‑only** Wine that runs under Rosetta 2 on Apple Silicon.  
- Full details are in **[04‑building-crossover-wine.md](04-building-crossover-wine.md)**.  

#### Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

This script:

1. Copies `/Applications/CrossOver.app` to a staging folder.  
2. Replaces the three patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`).  
3. Re‑signs the bundle ad‑hoc (preserving entitlements).  
4. Moves the patched bundle to `/Applications/CrossOver_Endfield_Patch.app`.  

**Manual alternative** (see **[05‑swapping-into-crossover.md](05-swapping-into-crossover.md)** for the exact commands).  

#### Create the Bottle and Install the Game

```bash
./scripts/create-bottle.sh    # creates a “Arknights Endfield” bottle (Win11 64‑bit, D3DMetal + DLSS + MSync)
```bash

Then install the Gryphline launcher into the bottle via CrossOver’s GUI or the command line:

```bash

# Example using the launcher binary

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" --wait-children ~/Downloads/GRYPHLINK_<ver>.exe
```bash

#### Run the Game

- **Recommended:** Open `CrossOver_Endfield_Patch.app`, select the **Arknights Endfield** bottle, launch **GRYPHLINK**, then use the **dropdown next to the Start button → “Launch with DirectX 11”**.  
- **Alternative:** launch `Endfield.exe` directly with `-force-d3d11` (the launcher script `scripts/launch-endfield.sh` does this).  

**Debug logging** (optional):  

```bash
DEBUG=light ./scripts/launch-endfield.sh   # Wine errors only (light)
DEBUG=1 ./scripts/launch-endfield.sh      # Full CrossOver log (heavy)
```bash

---  

## Technical Architecture (Under the Hood)

### 1. Two Novel Rosetta 2 CPU Bug Fixes

Both fixes live in `dlls/ntdll/unix/signal_x86_64.c` of the patched Wine:

| Bug | Symptom | Fix |
|-----|---------|-----|
| **Plain NOP (`0F 1F`) fault** | Rosetta raises `EXCEPTION_ILLEGAL_INSTRUCTION` on every multi‑byte NOP emitted by VMProtect/TenProtect, causing a stack‑overflow loop. | Decode the NOP length (mod/rm, SIB, displacement) and advance `RIP` past it in `handle_cet_nop`. |
| **Privileged‑instruction mis‑classification** | `mov rbx, cr3` is reported as an illegal‑opcode instead of a General Protection Fault, leading ACE to abort with “driver error 13”. | In `segv_handler`, check the faulting opcode with `is_privileged_instr()`. If privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` (matching Linux). |

These fixes are **general** to any VMProtect/TenProtect‑protected game on Apple Silicon and merit upstreaming to CodeWeavers (Bug 45083).  

### 2. dw‑proton Anti‑Cheat Port

The Linux dw‑proton patches (commit `b816be489…`) provide the following load‑bearing pieces:

| Patch | File | Purpose |
|-------|------|---------|
| **int3‑stub `KiUser*Dispatcher`** | `dlls/kernel32/module.c` | Spoof `GetProcAddress` for `KiUserApcDispatcher` / `KiUserCallbackDispatcher` to return a naked `int3` (`0xCC`) stub, defeating tpshell detection. |
| **ntoskrnl.exe back‑ports** | `dlls/ntoskrnl.exe/*` | Implement 17 kernel functions ACE expects (e.g., `KeAcquireGuardedMutex`, `PsGetProcessImageFileName`, `MmGetPhysicalMemoryRanges`, etc.). |
| **`NtDelayExecution` QPC reimplementation** | `dlls/ntdll/unix/sync.c` | Replace relative sleeps with high‑resolution `NtQueryPerformanceCounter` + busy‑select loop for timing‑sensitive checks. |
| **wintrust bypass (historical)** | `dlls/wintrust/wintrust_main.c` | *Removed* from current tree – macOS‑irrelevant. |

The **int3 hack** is guarded by `#ifdef __x86_64__`; it only compiles into an x86_64 Wine build (the Rosetta‑translated build used today). A native arm64 CrossOver would need a separate ARM‑equivalent stub.  

### 3. Surgical Module Swap

Instead of rebuilding the whole CrossOver app, we **swap only three core modules** into a copy of CrossOver:

| Module | Path in CrossOver | What it contains |
|--------|-------------------|------------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP‑skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, fonts, TLS) stay stock.  

#### `LC_RPATH` / `cxcompatdb.so` Fix

`ntdll.so` must be able to locate `libgnutls.30.dylib` via an `@loader_path/../../../lib64` rpath. The minimal Wine build lacks this rpath, causing `cxcompatdb.so` to fail to load and forcing a fallback to WineD3D (error 80004005).  

Our scripts add the rpath with:

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

### 4. Graphics Translation

Endfield defaults to **Vulkan**, which under CrossOver 26.3 fails (MoltenVK cannot handle the game’s DXIL shaders). The **recommended path** is **DirectX 11** → **D3DMetal**:

- Launch with **“Launch with DirectX 11”** (dropdown in the Gryphline launcher) or pass `-force-d3d11`.  
- D3DMetal translates DirectX 11 directly to **Metal** (no intermediate Vulkan layer).  
- **DXMT** (DirectX 11 → Metal) and **DXVK** (DirectX 10/11 → Vulkan → Metal) are alternatives, but DX11 + D3DMetal gives the most stable frame times and supports **DLSS‑style MetalFX upscaling**.  

**Optional GPTK4** (Apple’s Game Porting Toolkit 4) upgrades D3DMetal to version 4, enabling Metal 4 and frame‑generation. It is **macOS 27‑only**; on macOS 26 stay with the bundled D3DMetal 3.0.  

---  

## License

- **Scripts (`scripts/`) and documentation (`docs/`, README):** MIT.  
- **Patches (`patches/`):** LGPL‑2.1‑or‑later (Wine’s license). The dw‑proton patches retain their upstream authors’ rights.  
- The repo does **not** contain or redistribute CrossOver, Wine, Apple’s Game Porting Toolkit, or the game – you must provide your own licensed copies.  

---  

## Credits

- **dw‑proton / Dawn Winery** – original Linux anti‑cheat patches.  
- **CodeWeavers CrossOver** and **Wine** – foundation of the compatibility layer.  
- **Apple Game Porting Toolkit** – D3DMetal.  
- **KhronosGroup MoltenVK** – Vulkan‑on‑Metal layer (Apache‑2.0).  
- **Bug 45083 reporters** – prior art that framed the Rosetta 2 issues.  

---  

## Contributing / Upstreaming

- The two Rosetta 2 signal‑handling fixes are **general CrossOver‑on‑Apple‑Silicon bugs**; they should be reported to CodeWeavers (reference Bug 45083).  
- Pull requests that improve the build/deploy scripts, package the patched bundle, or add testing on additional Apple Silicon chips/macOS versions are welcome. See **[CONTRIBUTING.md](CONTRIBUTING.md)**.  

---  

## See Also

- **[installation.md](installation.md)** – full requirements, manual build steps, and deployment.  
- **[performance.md](performance.md)** – hardware specs, FPS targets, thermal behaviour, and optimisation tips.  
- **[troubleshooting.md](troubleshooting.md)** – common failure modes and fixes (damaged bundle, white screen, error 1114, etc.).  
- **[06‑graphics-and-gptk.md](06-graphics-and-gptk.md)** – detailed graphics back‑ends, GPTK4 integration, and backend selection.  
- **[07‑rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md)** – Rosetta 2 detection surface and OS‑spoofing levers.  
- **[10‑milestone-1-results.md](10-milestone-1-results.md)** – the real failure signature captured on stock CrossOver.  
- **[11‑linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md)** – how the Linux dw‑proton fix differs from our macOS observations.  
- **[12‑stage1-protector-fault.md](12-stage1-protector-fault.md)** – deep dive into the `EndfieldBase.dll` protector fault and its resolution.  
- **[13‑working-solution.md](13-working-solution.md)** – the complete, verified solution that gets Endfield past ACE and onto the login screen.  

---  

*This overview page is the entry point for newcomers. For detailed engineering notes, see the linked documentation.*
