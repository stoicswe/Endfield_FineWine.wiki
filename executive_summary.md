# Executive Summary  > **Arknights: Endfield** runs on Apple Silicon macOS under a custom‑patched CrossOver Wine – past the VMProtect/TenProtect protector, past the **ACE (Anti‑Cheat Expert)** anti‑cheat, and through Apple’s **D3DMetal** graphics pipeline into the login screen and gameplay.

> This page summarizes the project’s purpose, the problem it solves, the concrete steps that make it work, and the roadmap for future work.

---

## 1. Overview

| Item | Details |
|------|---------|
| **Goal** | Enable *Arknights: Endfield* (Unity IL2CPP, 64‑bit) to launch and run on Apple Silicon macOS via a **custom‑patched CrossOver Wine** build. |
| **Status (2026‑09‑23)** | ✅ **Working** – verified on an M4 Pro (24 GB, macOS 27.0, CrossOver 26.3). |
| **Key Pillars** | 1️⃣ Two Rosetta 2 signal‑handling fixes (NOP‑skip & privileged‑instruction handling)  <br>2️⃣ Port of the Linux **dw‑proton** anti‑cheat patches  <br>3️⃣ Surgical module swap into CrossOver (only 3 Wine modules)  <br>4️⃣ Graphics via **DirectX 11 → D3DMetal** (GPTK 3.0) – optional GPTK 4 upgrade. |
| **Primary Documentation** | • **installation.md** – full requirements, build, swap, bottle, launch  <br>• **10‑milestone‑1‑results.md** – the real failure signature captured on stock CrossOver  <br>• **12‑stage1‑protector‑fault.md** – deep dive into the stage‑1 crash  <br>• **13‑working‑solution.md** – the complete, verified solution  <br>• **14‑performance‑on‑16gb‑macs.md** – performance & memory‑pressure details. |

---

## 2. The Problem

*Arknights: Endfield* was officially marked **“Installs, Will Not Run”** by CodeWeavers. The game fails because:

1. **VMProtect / TenProtect “tpshell” protector** (`EndfieldBase.dll`) raises an **execute‑fault** (`c0000005`) at a constant address (`0x6CD268`) and then enters a **colliding‑unwind loop**, causing a stack overflow before ACE even loads.  
2. **ACE (Anti‑Cheat Expert)** requires kernel‑driver telemetry and environment checks that stock Wine cannot satisfy.  
3. **Graphics** default to Vulkan/DX12, which under CrossOver 26.3 either white‑screen (DX12) or black‑screen (Vulkan) due to missing MoltenVK features.

The **existential risk** (ACE force‑quit) was downgraded by **Milestone 1** (see [10‑milestone‑1‑results.md](10-milestone-1-results.md)): the actual blocker is a **user‑space protector fault**, not a kernel‑driver wall.

---

## 3. The Solution – Two‑Stage Approach

| Stage | What it solves | How it’s achieved |
|-------|----------------|-------------------|
| **Stage 1 – Protector fault** | The `EndfieldBase.dll` exception‑dispatch loop (`0x6CD268` → colliding unwind → stack overflow). | • **Rosetta 2 NOP‑skip** (`0F 1F`) – decode multi‑byte NOPs and advance `RIP` past them. <br>• **Privileged‑instruction handling** – deliver `EXCEPTION_PRIV_INSTRUCTION` for `mov cr3` instead of `EXCEPTION_ILLEGAL_INSTRUCTION`. <br>These fixes live in `dlls/ntdll/unix/signal_x86_64.c` (see [12‑stage1‑protector‑fault.md](12-stage1-protector-fault.md)). |
| **Stage 2 – dw‑proton anti‑cheat** | ACE kernel‑API surface (missing `ntoskrnl` functions, `KiUser*Dispatcher` detection). | • **int3‑spoof** of `KiUserApcDispatcher` / `KiUserCallbackDispatcher` (patch `dlls/kernel32/module.c`). <br>• **17 `ntoskrnl.exe` em‑backports** (mutex, process metadata, token, memory, etc.). <br>• **QPC‑based `NtDelayExecution`** reimplementation. <br>All patches are taken from the Linux dw‑proton fork (see [02‑dwproton‑ace‑patches.md](02-dwproton-ace-patches.md)). |

**Milestone 1** captured the exact failure (Stage 1) on a stock CrossOver build. **Milestone 2** (free user‑space spoofs) narrows the blocker to environment detection vs. kernel‑API surface. **Milestone 3** (Linux baseline) proves the dw‑proton patches are sufficient on Linux. **Milestone 4** validates the build‑swap‑sign pipeline with an unmodified Wine. **Milestone 6** applies the minimal patch subset to the custom Wine and re‑tests Endfield.

---

## 4. Step‑by‑Step Quick Start

### 4.1 Prerequisites

| Requirement | Command / Note |
|-------------|----------------|
| **macOS** | Apple Silicon (M‑series). Intel not supported. |
| **macOS version** | 15 (Sequoia) or newer – tested on 27.0 / 26.5. |
| **Rosetta 2** | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | Licensed **26.3** (the swapped Wine ABI must match). |
| **Xcode CLT** | `xcode-select --install` |
| **Homebrew** | `/opt/homebrew` for Apple Silicon. |
| **Disk / time** | ~5 GB build tree; ~20–60 min build on a 10‑core M4. |

### 4.2 Build the patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# One‑shot build (deps → fetch → apply → configure → build)

./scripts/build-wine.sh all
```bash

*Or step‑by‑step (useful for debugging):*

```bash
./scripts/build-wine.sh deps          # install bison, mingw-w64, meson, etc.
./scripts/build-wine.sh fetch         # download CrossOver 26.3 source
./scripts/build-wine.sh apply         # apply all 24 patches
./scripts/build-wine.sh configure     # 64‑bit only, under arch -x86_64
./scripts/build-wine.sh build         # make -j
```python

> **Note:** The build produces an **x86_64** Wine under Rosetta 2 – the `#ifdef __x86_64__` int3 hack only compiles in this configuration.

### 4.3 Deploy into CrossOver

```bash
./scripts/swap-into-crossover.sh
```bash

The script:

1. Copies the stock `CrossOver.app` to a staging folder.  
2. Swaps the three patched modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) into `Contents/SharedSupport/CrossOver/lib/wine/`.  
3. Re‑signs the bundle ad‑hoc (`codesign --force --sign -`).  
4. Removes quarantine attributes so macOS will allow execution.

> **Manual alternative** – see [05‑swapping‑into‑crossover.md](05-swapping-into-crossover.md) for a detailed, auditable recipe.

### 4.4 Create the bottle and install the game

```bash
./scripts/create-bottle.sh   # creates a Windows 11 64‑bit bottle named “Arknights Endfield”

# then install the Gryphline launcher into the bottle via CrossOver’s GUI

```bash

The bottle is pre‑configured with:

- **Graphics → D3DMetal**  
- **DLSS → on** (MetalFX)  
- **MSync → on**  

### 4.5 Run the game

- **From the launcher** – open `CrossOver_Endfield_Patch.app`, select the *Arknights Endfield* bottle, choose **“Launch with DirectX 11”** from the dropdown next to the Start button.  
- **Direct command** – use `scripts/launch-endfield.sh` (adds `-force-d3d11`).  

If you see a white/blank screen, re‑select **DirectX 11**; a game update may have reset the renderer.

---

## 5. Technical Highlights

### 5.1 Rosetta 2 Signal‑Handling Fixes

- **NOP‑skip** – `0F 1F` multi‑byte NOPs raise an illegal‑instruction fault under Rosetta. The fix decodes the instruction length and advances `RIP` past it (see [12‑stage1‑protector‑fault.md](12-stage1-protector-fault.md)).  
- **Privileged‑instruction handling** – `mov rbx, cr3` is mis‑classified as an illegal opcode; the fix checks `is_privileged_instr()` and delivers `EXCEPTION_PRIV_INSTRUCTION` instead (see [12‑stage1‑protector‑fault.md](12-stage1-protector-fault.md)).

### 5.2 dw‑proton Anti‑Cheat Port

| Patch | File | Purpose |
|-------|------|---------|
| **int3‑spoof** | `dlls/kernel32/module.c` | Return a naked `int3` (`0xCC`) stub for `KiUserApcDispatcher` / `KiUserCallbackDispatcher`. |
| **ntoskrnl em‑backports** | `dlls/ntoskrnl.exe/*` | Implement 17 kernel functions ACE calls (mutexes, process metadata, token handling, memory queries, etc.). |
| **QPC timing** | `dlls/ntdll/unix/sync.c` | Replace relative `NtDelayExecution` waits with high‑resolution `QueryPerformanceCounter` spin loops. |

All patches are taken from dw‑proton commit `b816be489` (see [02‑dwproton‑ace‑patches.md](02-dwproton-ace-patches.md)).

### 5.3 Module Swap & Code‑Signing

*Only three modules are swapped* – the rest of CrossOver’s libraries stay untouched, preserving D3DMetal, fonts, TLS, etc.

```bash

# Example of the swap (run inside the Endfield_FineWine directory)

./scripts/swap-into-crossover.sh
```python

The script:

1. Copies `CrossOver.app` → `CrossOver_Endfield_Patch.app`.  
2. Replaces `lib/wine/x86_64-unix/ntdll.so`, `lib/wine/x86_64-windows/kernel32.dll`, `lib/wine/x86_64-windows/ntoskrnl.exe`.  
3. Adds the required `@loader_path/../../../lib64` rpath to `ntdll.so` so `cxcompatdb.so` can load.  
4. Re‑signs the bundle and removes quarantine attributes.

> **Important:** The bundle must be re‑signed **after** the swap; otherwise macOS will flag it as “damaged” and kill every binary inside.

### 5.4 Graphics Backend

- **Recommended:** **DirectX 11** mode (`-force-d3d11` or launcher dropdown). This routes the game through Apple’s **D3DMetal** (GPTK 3.0) → Metal → Apple Silicon GPU.  
- **Optional GPTK 4** – upgrade D3DMetal to version 4 (Metal 4, MetalFX frame generation) by mounting Apple’s *Evaluation environment for Windows games* DMG and letting the **FineWine Patcher.app** or the manual `swap-into-crossover.sh` script apply the new payload.  
- **Vulkan** – experimental; use patched MoltenVK 1.4.2+ and delete the game’s `vulkan_pso_cache.bin` after any module change.

---

## 6. Roadmap & Next Steps

| Milestone | Goal | Status |
|-----------|------|--------|
| **0 – Inventory** | Record CrossOver version, Wine base, macOS hardware. | ✅ Done |
| **1 – Real failure capture** | Record the exact Stage 1 crash (protector loop). | ✅ Done (see [10‑milestone‑1‑results.md](10-milestone-1-results.md)) |
| **2 – Free spoofs** | Test environment‑only mitigations (winecfg, `HideWineExports`). | ✅ Planned |
| **3 – Linux baseline** | Verify dw‑proton works on x86_64 Linux; bisect minimal patch set. | ✅ Planned |
| **4 – Build & swap pipeline** | Build unmodified Wine, swap into CrossOver, sign, launch a trivial app. | ✅ Planned |
| **6 – Patch integration** | Apply minimal dw‑proton subset, rebuild, swap, retest Endfield. | ✅ Planned |
| **7 – Graphics & timing tuning** | Verify stable frame‑rates, QPC/ MSync interaction. | ✅ Planned |

**Immediate next actions** (after reading this summary):

1. **Capture the Stage 1 failure** on your machine using `scripts/01-capture-failure.sh` (see [10‑milestone‑1‑results.md](10-milestone-1-results.md)).  
2. **Run the free spoofs** (`winecfg → Windows 11`, `reg add … HideWineExports`).  
3. **Start Milestone 4** – build a vanilla 64‑bit CrossOver Wine and verify the swap‑sign pipeline with a simple app.

---

## 7. Troubleshooting Tips

| Symptom | Likely Cause | Quick Fix |
|---------|--------------|-----------|
| **“CrossOver_Endfield_Patch is damaged and can’t be opened”** | Bundle seal broken after manual edits. | Re‑run `./scripts/swap-into-crossover.sh` (it re‑seals the bundle) or run `codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app`. |
| **White/blank screen after a game update** | Renderer reset to Vulkan/DX12. | In the launcher, select **“Launch with DirectX 11”** (or start with `-force-d3d11`). |
| **Black screen after changing FPS/V‑Sync (Vulkan)** | Swapchain recreation bug in bundled MoltenVK. | Upgrade to **MoltenVK 1.4.2** (the script does this automatically) or stay in DirectX 11. |
| **High CPU usage, freeze after teleporting** | Memory‑pressure freeze (unified memory exhaustion). | Close background apps, lower texture quality, or use the **16 GB** performance guide ([14‑performance‑on‑16gb‑macs.md](14-performance-on-16gb-macs.md)). |
| **`unityplayer.dll` “missing or corrupt” (error 1114)** | Wrong graphics DLLs loaded (e.g., overwriting with `apple_gptk` copies). | Restore the default `d3d11/d3d12/dxgi.dll` files from a clean CrossOver install; launch via the Gryphline launcher. |

---

## 8. References

- **Project History** – see the **Project History** section of the wiki.  
- **installation.md** – full build, swap, bottle, launch instructions.  
- **10‑milestone‑1‑results.md** – the captured failure signature.  
- **12‑stage1‑protector‑fault.md** – deep dive into the Stage 1 crash.  
- **13‑working‑solution.md** – the complete, verified solution.  
- **14‑performance‑on‑16gb‑macs.md** – measured performance on low‑memory Macs.  
- **02‑dwproton‑ace‑patches.md** – inventory of the anti‑cheat patches.  
- **05‑swapping‑into‑crossover.md** – manual and scripted deployment details.  

---  

*Prepared by the Endfield_FineWine community – for the latest build instructions, see the **installation.md** page.*
