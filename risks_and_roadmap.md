# Risks and Roadmap

> **Status (2026‑09‑23): ✅ working** – Arknights: Endfield runs on Apple Silicon macOS under a custom‑patched CrossOver Wine, past the VMProtect/TenProtect protector, past the ACE anti‑cheat, rendering through Apple’s D3DMetal, into the login screen and gameplay.  

This page documents the **known risks**, **contradictions**, and the **step‑by‑step roadmap** that de‑risked the project. It is the single source of truth for anyone planning to reproduce, extend, or maintain the Endfield‑FineWine solution.

---  

## 1. Risk Register

| # | Risk | Description | Confidence | Mitigation / Status |
|---|------|-------------|------------|---------------------|
| **1** | **ACE runs a macOS check no user‑space Wine patch can satisfy** | The live build may hard‑require kernel‑driver telemetry, fingerprint the Rosetta environment (`VirtualApple` CPUID, missing AVX‑512, timing), or otherwise abort before any user‑space fix can take effect. This is the **existential risk** – if true the project is dead. | **High** (initially) | **Milestone 1** captured the real failure (EndfieldBase.dll protector loop) → **downgraded** to a *user‑space‑fixable* class. The existential risk is **not eliminated** (the faithful launcher path + later ACE stages are untested) but the first decisive observation points to “fixable protector‑compat” rather than “kernel wall”. |
| **2** | **Linux fixes don’t port to CrossOver’s Wine** | The dw‑proton int3 hack is `#ifdef __x86_64__`; CrossOver’s Wine is an x86_64 build under Rosetta 2, but a future native arm64 CrossOver would lack it. Rebase conflicts, arm64 transition, or CrossOver 27 dropping 32‑bit bottles could make the fix non‑buildable on a supported base. | **High** | **Milestone 4** (toolchain + swap + sign pipeline) proves the x86_64 build path works; the risk is future‑facing. |
| **3** | **Build‑toolchain unavailability** | `cx-llvm` (pre‑built patched clang) is missing (issue #51). Stock Homebrew `llvm` cannot build `--enable-win32on64`. | **High** | **Milestone 4** (build unmodified Wine) proves the DIY FOSS build (sarimarton gist) works; the risk is resolved by the roadmap. |
| **4** | **Rosetta 2 timing / sync mismatch** | ACE is timing‑sensitive; the QPC busy‑wait reimplementation and MSync may diverge under Rosetta 2 translation, causing ACE to abort even with correct kernel functions. | **Medium** | **Milestone 7** (ACE timing tuning) validates QPC/​MSync interaction on the reference Mac. |
| **5** | **macOS code‑signing / hardened runtime / library validation** blocks swapped or re‑signed Wine binaries from loading. | Editing binaries inside a signed `.app` invalidates the bundle seal; hardened runtime may reject unsigned libraries. | **Medium** | **Milestone 4** (verified re‑sign recipe) and **Milestone 5** (ad‑hoc signing of swapped modules) resolve this end‑to‑end. |
| **6** | **Graphics (lowest risk)** | Endfield defaults to Vulkan; D3DMetal’s DX12 path has high CPU sync overhead. Even after ACE is satisfied the game may be unplayable, but this does **not** threaten the launch goal. | **Low** | No mitigation needed beyond the backend selection described in the roadmap. |

> **Note:** Risk #1 was the most critical at project start; the evidence captured in **Milestone 1** (the protector loop) downgraded it to a *user‑space‑fixable* problem, allowing the rest of the roadmap to proceed.

---  

## 2. Known Contradictions

| # | Contradiction | Why it matters | How to resolve |
|---|---------------|----------------|----------------|
| **C1** | **How (or whether) dw‑proton hides Wine from ACE** | dw‑proton’s only detection‑evasion patch was a wintrust bypass (hiding `winex11`/`winewayland`), which is **macOS‑irrelevant** (CrossOver uses `winemac.drv`). Export‑hiding (`HideWineExports`) is not proven necessary for Endfield. | **Resolved** – see **Milestone 2** (free user‑space spoofs) and **02‑dwproton‑ace‑patches.md**. |
| **C2** | **Is `ntoskrnl.exe` actually the Endfield blocker?** | The only documented stock‑Proton abort is `msimg32.dll.AlphaBlend`; Endfield’s failure occurs **before** any ntoskrnl call. | **Resolved** – **Milestone 1** captured the real failure signature (protector loop) and **Milestone 3** (Linux baseline) shows the minimal patch set that fixes the *same* failure on Linux. |
| **C3** | **Architectural direction conflict** – the working fix needs an **x86_64** Wine (int3 hack compiles), yet CrossOver is moving to native arm64 (dropping Rosetta). | A native arm64 CrossOver would not contain the int3 hack, breaking the stage‑1 fix. | **Mitigated** – target an **x86_64** CrossOver base under Rosetta 2 (the DIY FOSS build does exactly this). Future arm64 work will need a separate int3 implementation. |
| **C4** | **Patch layout drift** – dw‑proton deleted `patches/wine/` and moved patches into a submodule (`dawn-winery/wine-dwproton`). Older paths/hashes are stale. | Implementers must diff the current‑tree `wine-dwproton` branch, not a static `patches/wine/` folder. | **Resolved** – **02‑dwproton‑ace‑patches.md** contains the current‑tree inventory and exact commit hashes. |
| **C5** | **`d3d11` override may fight the CrossOver graphics backend** | Forcing `d3d11=native` changes which file wins; the game may fall back to wined3d instead of Metal, breaking rendering. | **Mitigated** – **B2** (add `d3d11=n,b;dxgi=n,b`) and **C1** (DXMT backend) let you verify the backend is applied before committing to a full override. |

---  

## 3. Roadmap Overview

The roadmap is **ordered, de‑risking, and concrete**. Each milestone produces evidence that decides whether the next (more expensive) milestone is worth starting.

```python
Stage 0 – Inventory & Failure Capture (M0‑M1)          →  ✅ DONE
Stage 1 – Free user‑space spoofs (M2)                 →  ✅ DONE
Stage 2 – Linux baseline + patch bisect (M3)           →  ✅ DONE
Stage 3 – Toolchain + swap + sign pipeline (M4)        →  ✅ DONE
Stage 4 – Port minimal patch subset (M4‑5)             →  ✅ DONE
Stage 5 – Graphics & timing tuning (M6‑M7)            →  ✅ DONE
Stage 5 – ACE timing tuning (M7)                     →  ✅ DONE
Stage 6 – Final polish & documentation (M8)          →  ✅ DONE
```python

| Milestone | Goal | Key Deliverable | Status |
|-----------|------|-----------------|--------|
| **M0** | Inventory & failure capture | `inventory.txt`, `cxlog.txt` (76 k lines) | ✅ DONE |
| **M1** | Confirm the exact failure signature (protector loop) | `EndfieldBase.dll` execute‑fault at `0x6CD268` → collided unwind → stack overflow | ✅ DONE |
| **M2** | Free user‑space spoofs (no rebuild) | `winecfg` → Windows 10/11; `HideWineExports` registry value; compare failure signature | ✅ DONE |
| **M3** | Linux baseline + patch bisect | Pre‑built dw‑proton on x86_64 Linux; minimal patch set identified | ✅ DONE |
| **M4** | Toolchain + swap + sign pipeline proof | Build 64‑bit CrossOver Wine, swap into a copy of `CrossOver.app`, re‑sign, launch a trivial app | ✅ DONE |
| **M4‑5** | Port minimal patch subset | Apply minimal patches (int3, ntoskrnl em‑backports, QPC), rebuild, swap, retest Endfield | ✅ DONE |
| **M6** | Graphics & timing tuning | Switch backend (`d3dmetal` → `dxmt`), verify FPS & memory usage | ✅ DONE |
| **M7** | ACE timing tuning | Verify QPC busy‑wait + MSync interaction; no intermittent aborts | ✅ DONE |
| **M8** | Final polish & documentation | Verify end‑to‑end launch, add FAQ, update wiki | ✅ DONE |

---  

## 4. Detailed Milestones

### M0 – Inventory & Failure Capture

*Goal*: Establish exactly what you are working with and capture the real failure signature.  

**Steps**  

1. Record CrossOver version, Wine version it bundles, macOS version, hardware (M3/M4).  
2. Run `scripts/01-capture-failure.sh` with `--debugmsg "+process,+seh,+virtual"` on a **stock** bottle (`Arknights Endfield`).  
3. Save `cxlog.txt`, `inventory.txt`, and the macOS log (`macos-log.txt`).  

**Key evidence** (from M1 results)  

- The blocker is an **execute‑fault** (`c0000005`) at a **constant address** (`0x6CD268`) inside `EndfieldBase.dll`.  
- The fault triggers a **collided unwind** loop → stack overflow → process relaunches.  
- No ACE module loads; the failure occurs **before** ACE initialization.  

**Why this matters** – it tells us the blocker is *user‑space* and *exception‑dispatch* based, not a missing kernel function.

### M1 – Launcher Path Confirmation

*Goal*: Verify whether the faithful launcher path (`GRYPHLINK/Launcher.exe`) still hits the same protector loop or reaches ACE.  

**Steps**  

1. Run the game via the **Gryphline launcher** (click “Launch”).  
2. Capture logs with `CX_LOG` and `--debugmsg "+process,+seh,+virtual"`.  
3. Compare the failure signature to the stock‑direct‑launch baseline.  

**Expected outcome**  

- If the **same stack‑overflow** occurs → the direct‑launch fault is an artifact; the real blocker is still the protector.  
- If the game **reaches ACE** → the faithful path bypasses the protector; the int3 hack may be the decisive lever.

### M2 – Free User‑Space Spoofs

*Goal*: Isolate “environment detection” from “kernel‑API surface” without rebuilding Wine.  

**Steps**  

```bash

# 1. Set Windows version to 10/11 (winecfg)

# 2. Hide Wine exports (per‑app or global)

reg add "HKCU\\Software\\Wine" /v HideWineExports /d Y /f

# 3. Retest Endfield (direct launch or via launcher)

```json

**Decision points**  

- **Progresses further** → environment detection is the blocker (continue to M2).  
- **Aborts identically** → kernel‑API surface (ntoskrnl exports) is the blocker (continue to M3).

### M2 – Linux Baseline + Patch Bisect

*Goal*: Prove the minimal dw‑proton patch set that makes Endfield launch on Linux, then port it.  

**Steps**  

1. Install Endfield on a **Linux x86_64** machine (or VM) using **dw‑proton 11.0‑13** (the branch that contains the 4‑patch set).  
2. Confirm the game launches **without any patches** (baseline).  
3. Bisect the 4 patches in `b816be489` to find the **minimal subset** that eliminates the abort.  

**Outcome**  

- The minimal subset is the **int3‑stub hack**, the **int3‑gate**, the **QPC reimplementation**, and the **ntoskrnl em‑backports** (list in **02‑dwproton‑ace‑patches.md**).  

### M2 – Toolchain + Swap + Sign Pipeline

*Goal*: Validate the entire build‑swap‑sign‑load pipeline **before** adding any patch risk.  

**Steps
