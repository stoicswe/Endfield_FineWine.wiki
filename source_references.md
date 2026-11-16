# Endfield_FineWine — Source References

> **Page:** `references.md` (also listed under *References* in the main README)  
> **Purpose:** Consolidated list of all external sources, commits, repositories, and documentation consulted during the research and implementation phases. Includes primary literature, upstream projects, patch inventories, and experimental logs.  
> **Confidence tags** indicate how strongly each entry is verified (`[high]`), whether it requires manual verification (`⚠️`), or is inferred only from secondary reports (`[medium]`).

---

## Table of Contents

1. [Overview](#overview)  
2. [Primary Sources](#primary-sources)  
   - 2.1 Executive Summary  
   - 2.2 ACE Anti‑Cheat & Endfield Specifics  
   - 2.3 CrossOver Wine Architecture & Building  
   - 2.4 Modding / EFMI & XXMI Launcher  
   - 2.5 Graphics: GPTK / D3DMetal / DXMT / DXVK  
   - 2.6 Rosetta 2 Detection Surface & Windows Spoofing  
   - 2.7 Risk Register & Contradictions  
3. [Research Sub‑packages](#research-sub-packages)  
4. [Documentation Index](#documentation-index)  
5. [Licensing & Ethics](#licensing--ethics)  
6. [Open Questions & Future Work](#open-questions--future-work)  

---

## Overview

This page aggregates **every** external resource that contributed to the Endfield_FineWine project’s success. Items are grouped by theme so readers can quickly locate material about:

- The anti‑cheat (ACE) kernel driver failures and fixes.  
- Building a custom patched Wine for CrossOver on Apple Silicon.  
- Integrating modding tools (XXMI Launcher, EFMI, 3DMigoto).  
- Graphics backends (DXMT, D3DMetal, MoltenVK, FEX).  
- Rosetta 2 CPU translation quirks and Windows spoofing.  
- Performance measurements, thermal behaviour, and hardware limits.  
- Legal/licensing considerations and ethical boundaries.

All entries below include:
- A short description of why the source matters.  
- Direct link(s) to the repository or article.  
- Confidence rating (based on evidence collected).  
- Notes on access restrictions (e.g., “blocked by an Anubis PoW wall” → use GitHub mirrors or Kagi).

---

## Primary Sources

### 2.1 Executive Summary
- **File:** `00-EXECUTIVE-SUMMARY.md`  
- **Status:** Historical record (superseded by later work).  
- **Key takeaway:** Identifies the core problem (anti‑cheat exception‑dispatch loop in `EndfieldBase.dll`) and outlines the roadmap before implementation.  
- **Link:** [`00-EXECUTIVE-SUMMARY.md`](project-information/00-EXECUTIVE-SUMMARY.md)

### 2.2 ACE Anti‑Cheat & Arknights: Endfield Specifics
- **Files:** `01-ace-anticheat-and-endfield.md`, `01-ace-anticheat-and-endfield` (section header).  
- **CVE:** CVE‑2024‑22830 (ACE‑BASE.sys local privilege escalation).  
- **Details:** ACE = Anti‑Cheat Expert (Tencent rebrand of TenProtect/TPShell). Kernel driver `ACE-BASE.sys` + user‑mode component. Late‑2026 update introduced `ACE-CORE*.sys` drivers causing a new `KeBugCheckEx 0x65636157` (“Wace”) abort.  
- **Links:**  
  - [01-ace-anticheat-and-endfield](project-information/01-ace-anticheat-and-endfield.md)  
  - [14-ace-core-regression](project-information/14-ace-core-regression.md)  
  - [10-milestone-1-results](project-information/10-milestone-1-results.md)  
- **Confidence:** High for ACE identity and CVE; medium for exact abort cause until Oct‑2026 regression resolved.

### 2.3 CrossOver Wine Architecture & Building
- **Files:** `03-crossover-wine-architecture.md`, `04-building-crossover-wine.md`, `05-swapping-into-crossover.md`, `06-graphics-and-gptk.md`, `07-rosetta-and-windows-spoofing.md`.  
- **Core concepts:**  
  - CrossOver’s Wine is a fork of upstream Wine, LGPL‑2.1.  
  - **win32on64** (macOS‑specific 32‑bit guest mode) required.  
  - Rosetta 2 translates x86_64→arm64; int3 dispatcher spoof, em‑backports, QPC timing fixes.  
  - Surgical swap of three modules: `ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`.  
- **Links:**  
  - [`03-crossover-wine-architecture`](project-information/03-crossover-wine-architecture.md)  
  - [`04-building-crossover-wine`](project-information/04-building-crossover-wine.md)  
  - [`05-swapping-into-crossover`](project-information/05-swapping-into-crossover.md)  
- **Confidence:** High for architecture; medium for exact configure flags (historical tarball dirs return 403).

### 2.4 Modding / EFMI & XXMI Launcher
- **Files:** `mod-injection/01-xxmi-efmi-mod-loading.md`, `02-wine-dll-loading-and-mod-dlls.md`, `03-crossover-backend-landscape.md`, `04-dwproton-and-related-patches.md`, `05-known-issues-and-references.md`, `06-experiment-plan.md`, `07-load-ordering-and-chaining.md`, `08-patcher-integration-plan.md`.  
- **Key findings:**  
  - No existing EFMI/XXMI patches in `dwproton` (Linux side works, but not ported to macOS).  
  - Wine 11.6 heuristic (`prefer_native_heuristics`) may resolve builtin‑vs‑native DLL loading automatically.  
  - Load‑ordering via 3DMigoto’s `proxy_d3d11` chain target is essential for mods to hook correctly.  
- **Links:**  
  - [`mod-injection/01-xxmi-efmi-mod-loading`](mod-injection/01-xxmi-efmi-mod-loading.md)  
  - [`mod-injection/02-wine-dll-loading-and-mod-dlls`](mod-injection/02-wine-dll-loading-and-mod-dlls.md)  
  - [`mod-injection/03-crossover-backend-landscape`](mod-injection/03-crossover-backend-landscape.md)  
- **Confidence:** High for mechanism; medium for whether it applies to current CrossOver builds.

### 2.5 Graphics: GPTK / D3DMetal / DXMT / DXVK
- **Files:** `06-graphics-and-gptk.md`, `18-d3dmetal-glue-mismatch.md`, `19-arm-wine-11.21.md`, `20-finewine-runtime-spike.md`, `21-metal4-and-ray-tracing.md`.  
- **Backends:**  
  - **DXMT** – direct D3D11→Metal translation layer (best performance).  
  - **D3DMetal** – native D3D11→Metal shim (Apple Game Porting Toolkit).  
  - **DXVK** – D3D9/10/11 → Vulkan → MoltenVK chain.  
  - **MetalFX / DLSS** – upscaling through MetalFX temporal scaler.  
- **Known issues:**  
  - CrossOver 26.3’s bundled DXMT 0.80 needs an NGX resource‑parameter fix for DLSS.  
  - Vulkan renders via patched MoltenVK; stock MoltenVK 1.2.10 causes black window after swapchain recreation.  
- **Links:**  
  - [`06-graphics-and-gptk`](project-information/06-graphics-and-gptk.md)  
  - [`18-d3dmetal-glue-mismatch`](project-in