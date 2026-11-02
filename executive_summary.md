# Executive Summary

> **Status (2026‑09‑23):** ✅ **Working** – Arknights: Endfield runs on Apple Silicon macOS under a custom‑patched CrossOver Wine build, past the VMProtect/TenProtect protector, past the ACE (Anti‑Cheat Expert) anti‑cheat, rendering through Apple’s D3DMetal, into the login screen and gameplay.  

---

## 1. What This Is

**Endfield_FineWine** is a collection of **patches** to CrossOver’s (LGPL) Wine, plus **scripts** and **documentation** that let you run **Arknights: Endfield** on Apple Silicon macOS with a near‑native gaming experience.  

- **Not a game, engine, or DRM circumvention tool.**  
- **You must provide your own licensed copies** of CrossOver, Wine, Apple’s Game Porting Toolkit (GPTK), and the game.  
- The project **does not redistribute** any of those components.  

---

## 2. Why It Exists

- **CodeWeavers** (CrossOver) and the community declared Endfield “Installs, Will Not Run” on macOS.  
- The **dw‑proton** (Dawn Winery) Linux patches proved that the missing kernel functions and dispatcher‑spoofing were the only blockers.  
- By **porting those patches** and adding two **Rosetta 2 signal‑handling fixes**, the project makes the game launchable on macOS while preserving the original anti‑cheat behavior.  

---

## 3. Hardware Specs & Real‑World Performance

| Mac Tier | Configuration | Expected FPS (Max Settings) |
|----------|---------------|----------------------------|
| **M4 Pro / M3 Pro / M4 Max (24 GB+)** | DXMT + `-force-d3d11` + TAAU | **~120 FPS** (occasional minor stutters) |
| **M4 Pro / M3 Pro (D3DMetal fallback)** | Medium, 100 % render scale, D3DMetal | **~60 FPS** |
| **Base M3 (8‑core, 24 GB)** | Custom, D3DMetal or DXMT, 1080p‑class | **45–60 FPS** (GPU‑bound above 1440p) |
| **16 GB Macs** | Medium/Low, DXMT + `-force-d3d11` + TAAU | **45–60 FPS** (memory‑bound) |
| **MacBook Air** | ❌ **Not recommended** (no active cooling) | — |

### Key Performance Points

- **CPU bound** – Rosetta 2 JIT translation + Unity IL2CPP main thread pegs a core at ~100 % sustained.  
- **Memory bound** – Unified memory means the game’s 5–6 GB GPU allocations compete with the OS and other apps.  
- **Thermal** – Expect ~90 °C on actively cooled Macs; MacBook Airs are **off‑limits**.  
- **Swap pressure** – Sustained play can push swap usage to several GB; free memory near zero triggers a “memory‑pressure freeze”.  

> **Tip:** Close browsers, Discord, Creative Cloud, and other heavy apps before launching.  

---

## 4. Quick Start

### 4.1 Using the Patcher.app

1. **Download the latest release** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).  
2. **Run `Patcher.app`** → *Create Patched Copy…* (produces a patched CrossOver app).  
3. **Automated Setup…** → optional GPTK4/D3DMetal 4 installation (mount Apple’s “Evaluation environment for Windows games” DMG).  
4. **Create the bottle** → *Arknights Endfield* → Windows 11 64‑bit, D3DMetal + DLSS + MSync (default).  
5. **Install the Gryphline launcher** → *Install Application into Bottle* → log in → let the launcher download the game.  

> **Result:** Launch the game from the Gryphline launcher → **Launch with DirectX 11** (dropdown next to the Start button).  

### 4.2 Manual Build & Installation

#### 4.2.1 Dependencies

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M‑series). Intel not supported. |
| **macOS** | 15 (Sequoia) or newer; tested on 27.0 / 26.5. |
| **Rosetta 2** | `softwareupdate --install-rosetta --agree-to-license`. |
| **CrossOver** | **26.3** (licensed). |
| **Xcode CLT / Homebrew** | `xcode-select --install`; `brew.sh`. |
| **Disk / time** | ~5 GB build tree; ~10 min (M4) to ~2.5 h (cold) on CI. |

#### 4.2.2 Build Steps

```bash

# 1️⃣ Clone and enter the repo

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

# 2️⃣ Build the patched Wine (deps → fetch → configure → build)

./scripts/build-wine.sh all
```bash

> The build script renders a live dashboard, writes logs to `build/<step>.log`, and can be forced to headless mode with `NO_UI=1`.

#### 4.2.3 Deploy into CrossOver

```bash

# Deploy the patched Wine into a copy of CrossOver

./scripts/swap-into-crossover.sh
```bash

The script:

1. Copies `/Applications/CrossOver.app` → `CrossOver_Endfield_Patch.app`.  
2. Swaps the three patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`).  
3. Re‑signs the bundle ad‑hoc and removes quarantine attributes.  

> **Tip:** If you edited files manually, re‑run the script to re‑seal the bundle.

#### 4.2.4 Create the Bottle

```bash
./scripts/create-bottle.sh
```javascript

- Bottle name: **Arknights Endfield**  
- Settings: Windows 11 64‑bit, D3DMetal, DLSS, MSync (default).  
- You can edit the backend, upscaler, and sync options via the GUI or by editing `cxbottle.conf`.

#### 4.2.5 Install & Run

1. **Install the Gryphline launcher** into the bottle (via CrossOver GUI or `wine` command).  
2. **Log in** to the launcher, let it download the game.  
3. **Launch** → choose **Launch with DirectX 11** (or start `Endfield.exe` directly with `-force-d3d11`).  

> **Note:** Direct launches (`scripts/launch-endfield.sh`) are **not supported** and may stop at a black window on recent builds.

---

## 5. Technical Architecture

### 5.1 Core Challenges

1. **VMProtect/TenProtect “tpshell” protector** (`EndfieldBase.dll`) – anti‑tamper that triggers execute‑faults and colliding unwind loops.  
2. **ACE anti‑cheat** – requires kernel‑mode driver (`ACE-BASE.sys`) and user‑mode components that probe Wine’s environment.  
3. **Graphics translation** – Unity IL2CPP renders via DirectX 11/12 → Apple D3DMetal / DXMT / DXVK → Metal.  

### 5.2 The Two Novel Rosetta 2 Fixes

| Bug | Symptom | Fix (in `dlls/ntdll/unix/signal_x86_64.c`) |
|-----|---------|-------------------------------------------|
| **Plain NOP (`0F 1F`)** | Rosetta raises `EXCEPTION_ILLEGAL_INSTRUCTION` → infinite SEH loop → stack overflow. | Decode the NOP length (modrm + SIB + displacement) and advance `RIP` past it. |
| **Privileged `mov cr3`** | ACE’s SEH receives `EXCEPTION_ILLEGAL_INSTRUCTION` instead of `EXCEPTION_PRIV_INSTRUCTION` → driver error 13. | Detect privileged opcode via `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION`. |

These fixes are **general** for any VMProtect/TenProtect‑protected game on Apple Silicon.

### 5.3 dw‑proton ACE Patch Set

| Patch | File(s) | Purpose |
|-------|---------|---------|
| **int3‑stub** | `dlls/kernel32/module.c` | Return a naked `int3` (`0xCC`) for `KiUserApcDispatcher` / `KiUserCallbackDispatcher` when the process name matches `Endfield.exe` or `EM‑Win64‑Shipping.exe`. |
| **int3‑gate** | `dlls/kernel32/module.c` | Guard the int3 hack with `PROTON_ENABLE_INT3_HACK=1` and a process‑name check. |
| **NtDelayExecution QPC** | `dlls/ntdll/unix/sync.c` | Replace relative waits with `NtQueryPerformanceCounter` + busy‑select loop. |
| **ntoskrnl.exe backports** | `dlls/ntoskrnl.exe/*` | Implement 17 kernel functions ACE expects (e.g., `KeAcquireGuardedMutex`, `PsGetProcessSessionId`, `MmGetPhysicalMemoryRanges`, etc.). |
| **wintrust bypass** (removed) | `dlls/wintrust/wintrust_main.c` | Previously hid `winex11`/`winewayland` signatures; not needed on macOS. |

> **Note:** The int3 hack only compiles for **x86_64** builds (the Rosetta‑translated CrossOver Wine). Native arm64 builds will need a separate ARM‑equivalent stub.

### 5.4 Module Swap & Bundle Layout

| Patched Module | Location in CrossOver | What It Fixes |
|----------------|----------------------|---------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta NOP‑skip + QPC timing + CX‑compatdb rpath. |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof. |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 em‑backported kernel functions. |

**Bundle layout (relevant parts)**  

```javascript
/Applications/CrossOver_Endfield_Patch.app/
└─ Contents/
   └─ SharedSupport/
      └─ CrossOver/
         ├─ bin/                ← wine64, wineloader, wineserver (ad‑hoc signed)
         ├─ lib/wine/          ← 32‑bit PE + .so (kept stock)
         ├─ lib64/wine/        ← 64‑bit PE + .so (patched modules)
         └─ lib64/apple_gptk/   ← GPTK4 D3DMetal payload (optional)
```yaml

**RPath fix** – `install_name_tool -add_rpath "@loader_path/../../../lib64" …/ntdll.so` ensures `cxcompatdb.so` can locate `libgnutls.30.dylib` at runtime.

### 5.5 Graphics Backend Selection

| Backend | Flag | How to set | Remarks |
|---------|------|------------|---------|
| **D3DMetal** | `CX_GRAPHICS_BACKEND=d3dmetal` | GUI → Advanced → Graphics → D3DMetal (default) | Uses Apple’s D3DMetal 3.0; best for unmodded play. |
| **DXMT** | `CX_GRAPHICS_BACKEND=dxmt` | `CX_GRAPHICS_BACKEND=dxmt` (bottle config) or `./scripts/create-bottle.sh` | Full native D3D11→Metal; best hooking target for 3DMigoto. |
| **DXVK** | `CX_GRAPHICS_BACKEND=dxvk` | Same as above | Vulkan → MoltenVK; works but adds an extra hop. |
| **Wine (wined3d)** | `CX_GRAPHICS_BACKEND=wined3d` | Same as above | Fallback; slower, higher memory use. |

> **Recommendation:** Use **DXMT** for modding; keep **D3DMetal** for vanilla play.

### 5.6 GPTK4 (Game Porting Toolkit 4) – Optional Upgrade

- **Download** from Apple’s developer site (requires Apple ID).  
- **Mount** the “Evaluation environment for Windows games” DMG.  
- **Apply** via `swap-into-crossover.sh` (set `GPTK_DIR` env var) or via the Patcher.app’s *GPTK4 / D3DMetal* step.  
- **Result:** D3DMetal 4 → Metal 4, better shader compilation, lower RAM usage (~50 % less).  

> **Caveat:** GPTK4 requires macOS 27 (beta) + Metal 4; on macOS 26 stay on the bundled D3DMetal 3.0.

---

## 6. Performance on 16 GB Macs

- **Memory pressure freeze** occurs when free memory drops below ~150 MB and swap exceeds ~6 GB.  
- **Settings that work:** Very Low graphics, 1080p‑class resolution, Medium texture quality, Volumetric Fog off, Volumetric Cloud Very Low, Anisotropic ×4, DLAA, Frame cap 60 FPS.  
- **Tools to diagnose:** `sysctl vm.swapusage`, `memory_pressure`, `ioreg -c IOAccelerator`, `ps -M`.  

---

## 7. License

- **Project source, scripts, documentation:** GNU GPL‑3.0‑or‑later.  
- **Patched Wine modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`):** LGPL‑2.1‑or‑later (Wine’s license).  
- **MoltenVK (bundled in the patcher app):** Apache‑2.0.  

> See `LICENSE` for full terms.

---

## 8. Credits

- **dw‑proton / Dawn Winery** – original Linux ACE patches and the int3‑spoof mechanism.  
- **CodeWeavers CrossOver** – foundation Wine distribution and bundle layout.  
- **Apple Game Porting Toolkit** – D3DMetal, Metal 4, and GPTK4.  
- **MoltenVK** – Vulkan‑to‑Metal translation layer (Apache‑2.0).  
- **Community contributors** – many developers, testers, and bug‑reporters (see `CREDITS.md`).  

---

## 9. Contributing

- **Roadmap:** see `CONTRIBUT
