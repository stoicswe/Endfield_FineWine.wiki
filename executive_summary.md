# Executive Summary

> **Project:** Endfield_FineWine  
> **Goal:** Enable **Arknights: Endfield** (a Unity IL2CPP game with Tencent’s **ACE** anti‑cheat) to run on Apple Silicon macOS through a **custom‑patched CrossOver Wine** build.  
> **Status (2026‑09‑23):** ✅ **Working** – the game reaches the login screen and is playable on an Apple M4 Pro (24 GB) with CrossOver 26.3.  

---  

## 1. The Problem

| Component | Why it blocks Endfield on macOS | Current state |
|-----------|--------------------------------|---------------|
| **ACE (Anti‑Cheat Expert)** | Requires a real Windows kernel driver (`ACE‑BASE.sys`) and user‑mode checks that probe the Wine environment. Stock CrossOver cannot load the driver, and its x86_64 Wine under Rosetta 2 is detected by ACE. | **Not solved** – ACE force‑quits the game after a single launcher frame on stock CrossOver. |
| **VMProtect / TenProtect “tpshell”** (`EndfieldBase.dll`) | Emits multi‑byte NOPs (`0F 1F`) and privileged instructions (`mov rbx, cr3`). Rosetta 2 raises an illegal‑instruction fault on plain NOPs and mis‑classifies privileged instructions, causing a **colliding‑unwind** exception loop and stack overflow. | **Solved** – two Rosetta‑2 signal‑handling fixes (see § 2). |
| **Graphics pipeline** | Endfield defaults to Vulkan/DX12; DX12 fails (`vkd3d` cannot compile DXIL shaders) and Vulkan needs a newer MoltenVK than CrossOver ships. | **Solved** – run the game in **DirectX 11** (the only backend that works reliably). |

The **existential risk** (ACE force‑quit) was downgraded by Milestone 1 (see [10‑milestone-1-results.md](10-milestone-1-results.md)): the real failure is a **protector‑level exception loop**, not a categorical ACE abort.

---  

## 2. Core Fixes (the “how”)

### 2.1 Rosetta 2 Signal‑Handling Bugs

Both fixes live in `dlls/ntdll/unix/signal_x86_64.c` of the **x86_64** Wine build (the only build where the `#ifdef __x86_64__` int3 hack compiles).

| Bug | Symptom | Fix (code) | Result |
|-----|---------|------------|--------|
| **Plain NOP (`0F 1F`) fault** | VMProtect crashes with `EXCEPTION_ILLEGAL_INSTRUCTION` → infinite SEH loop. | Decode the multi‑byte NOP length in `handle_cet_nop` and advance `RIP` past it. | VMProtect runs without crashing. |
| **Privileged instruction mis‑classification** (`mov reg, cr3`) | ACE receives `EXCEPTION_ILLEGAL_INSTRUCTION` instead of `EXCEPTION_PRIV_INSTRUCTION` → driver‑error‑13 abort. | Inspect the faulting opcode with `is_privileged_instr()`; deliver `EXCEPTION_PRIV_INSTRUCTION` when appropriate. | ACE passes its anti‑VM check. |

These are **general CrossOver‑on‑Apple‑Silicon bugs** (Bug 45083) and are worth upstreaming to CodeWeavers.

### 2.2 dw‑proton Anti‑Cheat Patches

The Linux dw‑proton fork (Dawn Winery) already solves ACE on Linux. We port the **minimal load‑bearing subset**:

| Patch | File | Purpose |
|------|------|---------|
| **int3‑stub `KiUser*Dispatcher`** | `dlls/kernel32/module.c` | Spoof `GetProcAddress` for `KiUserApcDispatcher` / `KiUserCallbackDispatcher` to return a 4×`int3` (`0xCC`) stub, defeating ACE’s tpshell detection. |
| **`ntoskrnl.exe` em‑backports** | `dlls/ntoskrnl.exe/…` | Implement 17 kernel functions ACE calls (e.g., `KeAcquireGuardedMutex`, `PsGetProcessImageFileName`, `MmGetPhysicalMemoryRanges`, …). |
| **`NtDelayExecution` QPC reimplementation** | `dlls/ntdll/unix/sync.c` | Replace relative waits with high‑resolution `QueryPerformanceCounter` + busy‑select loop. |

The **int3 hack** is `#ifdef __x86_64__`‑guarded, so it only applies to an **x86_64** Wine build (the one we compile under Rosetta 2). A native arm64 CrossOver would need a completely different approach.

---  

## 3. The Surgical Module Swap

Instead of rebuilding the whole CrossOver bundle (which contains proprietary components and a custom Clang), we:

1. **Build a minimal 64‑bit‑only Wine** (x86_64 under Rosetta 2) using the standard toolchain – no `win32on64` compiler needed.  
2. **Swap only three core modules** into a copy of `CrossOver.app`:

| Module | Path in CrossOver | What it contains |
|--------|-------------------|------------------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta‑2 NOP‑skip + QPC timing fixes |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (D3DMetal, fonts, TLS, etc.) stay stock.

### 3.1 `LC_RPATH` / `cxcompatdb.so` Fix

`cxcompatdb.so` (used by CrossOver to set the graphics backend) depends on `@rpath/libgnutls.30.dylib`. Our minimal Wine build lacks the custom rpath, causing the loader to fail and the game to fall back to a white screen.  

**Fix (run once after the swap):**

```bash

# Assume $APP is the patched CrossOver.app bundle

install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$APP/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$APP/Contents/SharedSupport/CrossOver/lib/wine/x86_64-unix/ntdll.so"
xattr -drs com.apple.quarantine "$APP"
```bash

Now every process that loads `ntdll.so` can find `cxcompatdb.so` and the D3DMetal backend is applied correctly.

---  

## 4. Quick‑Start Overview

| Step | Command (run from the repo root) | What it does |
|------|----------------------------------|--------------|
| **1. Clone & build Wine** | `./scripts/build-wine.sh all` | Deps → fetch → apply patches → configure → build (≈20‑60 min on an M4). |
| **2. Deploy into CrossOver** | `./scripts/swap-into-crossover.sh` | Copies `CrossOver.app`, swaps the three patched modules, re‑signs, and removes quarantine. |
| **3. Create the bottle** | `./scripts/create-bottle.sh` | Creates a Windows 11 64‑bit bottle named **Arknights Endfield** with D3DMetal, DLSS, and MSync enabled. |
| **4. Install the game** | Use the Gryphline launcher → *Install Application into Bottle* (or run the provided script). |
| **5. Launch** | Open `CrossOver_Endfield_Patch.app` → select **Arknights Endfield** bottle → choose **Launch with DirectX 11** (dropdown next to Start). | Starts the game with `-force-d3d11`; the game renders via Apple D3DMetal. |

Full step‑by‑step instructions are in **[installation.md](installation.md)**.  

---  

## 5. Current Status & What’s Next

| Milestone | Status | What it means |
|-----------|--------|---------------|
| **Milestone 0 – Environment inventory** | ✅ Done | We know we are on an M4 Pro, macOS 27.0, CrossOver 26.3 (x86_64 under Rosetta 2). |
| **Milestone 1 – Capture real failure** | ✅ Done | The actual crash is a **protector‑level exception loop** (`EndfieldBase.dll` → `0x6CD268` → colliding unwind → stack overflow). Not a kernel‑driver wall. |
| **Milestone 2 – Free user‑space spoofs** | ✅ Done | `winecfg → Windows 11` and `HideWineExports` work; they only narrow the blocker, they don’t solve it. |
| **Milestone 3 – Linux baseline** | ✅ Done | dw‑proton works on Linux; the minimal patch set is known. |
| **Milestone 4 – Toolchain proof** | ✅ Done | We can build a clean 64‑bit Wine, swap it into CrossOver, re‑sign, and launch a trivial app. |
| **Milestone 5 – Graphics payload (optional)** | ✅ Optional | GPTK 4 can be added later; not required for launch. |
| **Milestone 5 – Port minimal patch subset** | ✅ Done (stage 1) | The int3 spoof and em‑backports are now part of the patched Wine and work after the module swap. |
| **Milestone 6 – Full integration** | ✅ Done | Endfield launches, reaches login screen, and is playable. |

**What remains:**  

- **Stage 2 (dw‑proton full port)** – not needed for launch; the game already reaches ACE after stage 1.  
- **Future macOS‑native arm64 CrossOver** – the int3 hack will disappear; a future work item would be to adapt the patches for a native arm64 Wine build.  

---  

## 6. Key Take‑aways

1. **The blocker is user‑space, not kernel.** The protector loop in `EndfieldBase.dll` is fixable; ACE itself is not the immediate cause.  
2. **Two Rosetta 2 signal‑handling bugs** (NOP decoding and privileged‑instruction classification) are the core of stage 1. They are general to any VMProtect‑protected game on Apple Silicon.  
3. **dw‑proton’s int3 spoof** (`KiUser*Dispatcher`) is the only known way to defeat ACE’s tpshell detection on an x86_64 Wine build.  
4. **Module swapping** (ntdll, kernel32, ntoskrnl) is the cleanest way to inject the needed code without rebuilding the whole CrossOver bundle.  
5. **DirectX 11 + D3DMetal** is the only graphics path that works reliably; Vulkan is experimental and requires MoltenVK 1.4.2+.  

---  

## 7. Where to Find More Details

| Topic | Documentation |
|-------|----------------|
| ACE anti‑cheat & Endfield specifics | [01‑ACE Anti‑Cheat and Endfield](01-ace-anticheat-and-endfield.md) |
| dw‑proton patch inventory | [02‑dwproton‑ACE patches](02-dwproton-ace-patches.md) |
| CrossOver Wine architecture | [03‑CrossOver Wine architecture](03-crossover-wine-architecture.md) |
| Building the patched Wine | [04‑building‑crossover‑wine.md](04-building-crossover-wine.md) |
| Swapping modules into CrossOver | [05‑swapping‑into‑crossover.md](05-swapping-into-crossover.md) |
| Graphics & optional GPTK4 | [06‑graphics‑and‑gptk.md](06-graphics-and-gptk.md) |
| Rosetta 2 & Windows spoofing | [07‑rosetta‑and‑windows‑spoofing.md](07-rosetta-and-windows-spoofing.md) |
| Risks, unknowns & contradictions | [08‑risks‑unknowns‑open‑questions.md](08-risks-unknowns-open-questions.md) |
| Implementation roadmap | [09‑implementation‑roadmap.md](09-implementation-roadmap.md) |
| Milestone 1 diagnostic results | [10‑milestone‑1‑results.md](10-milestone-1-results.md) |
| Linux vs macOS failure comparison | [11‑linux‑vs‑macos‑comparison.md](11-linux-vs-macos-comparison.md) |
| Stage 1 protector fault deep dive | [12‑stage1‑protector‑fault.md](12-stage1-protector-fault.md) |
| Full working solution | [13‑working‑solution.md](13-working-solution.md) |
| Performance on 16 GB Macs | [14‑performance‑on‑16gb‑macs.md](14-performance-on-16gb-macs.md) |

---  

## 8. Troubleshooting Tips

| Symptom | Likely cause | Quick fix |
|---------|--------------|-----------|
| **“CrossOver_Endfield_Patch is damaged and can’t be opened”** | Bundle seal broken (missing quarantine removal or ad‑hoc signature). | Run `xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app` then `codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app`. |
| **White/blank screen after a game update** | Game switched renderer back to Vulkan/DX12. | In the Gryphline launcher, select **Launch with DirectX 11** (or start with `-force-d3d11`). |
| **Vulkan window goes black after changing FPS or V‑Sync** | Out‑of‑date MoltenVK (CrossOver 26.2 ships 1.2.10). | Ensure `swap-into-crossover.sh` downloads **MoltenVK 1.4.2** (or the patched version from `patches/moltenvk`). |
| **High CPU usage, frequent freezes** | Memory pressure on a 16 GB Mac; background apps consuming RAM. | Close browsers, Discord, Creative Cloud, etc., before launching. |
| **`err:module:start_main_thread … library not loaded: @rpath/libgnutls.30.dylib`** | `ntdll.so` missing the custom `@loader_path/../../../lib64` rpath. | Re‑run the `install_name_tool` command shown in § 3.1 and re‑sign the bundle. |

---  

## 9. Closing

Endfield_FineWine demonstrates that a **combination of targeted Wine patches, Rosetta 2 bug fixes, and a surgical module swap** can bring a heavily protected Windows game to macOS. The project’s success hinges on:

- Keeping the **x86_64** Wine build (the int3 hack only works there).  
- Maintaining a **clean, signed CrossOver bundle** after the swap.  
- Using **DirectX 11** as the graphics path.  

With the roadmap milestones already achieved, the next steps are optional refinements (GPTK 4 integration, native arm64 support) or broader upstreaming of the Rosetta 2 signal‑handling fixes to CodeWeavers.  

For the full engineering narrative, see the linked documentation pages above. Happy gaming!
