```markdown

# source_references

**Endfield_FineWine — Wiki Reference Page**

This page consolidates every source, document, and external resource that was consulted while building the **Endfield_FineWine** project (Arknights: Endfield on Apple Silicon). Sources are grouped by theme and subsystem. For each entry you’ll find:

- **Title / Document ID**
- **Purpose / What it covers**
- **Location / Link** (GitHub repo, Apple developer site, WineHQ bug tracker, etc.)
- **Confidence tag** (`[confidence: high]`, `[medium]`, `[low]`)
- **Caveats / Known issues**

---

## Table of Contents

1. [Overview](#overview)
2. [A. ACE Anti‑Cheat & Endfield Specifics](#a-ace-anti-cheat--endfield-specifics)
3. [B. Build & Deployment]
4. [C. Graphics & Rendering Backends]
5. [D. Modding & Mod Loading (XXMI/EFMI)]
6. [E. Rosetta 2 & Windows Spoofing]
7. [F. Kernel & Driver Integrations (ACE‑CORE)]
8. [G. License & Ethical Notes]
9. [H. Credits & Open Questions]

---

## 1. Overview

All primary research artifacts compiled into the Endfield_FineWine repository and referenced throughout the wiki.  
Grouped by **subsystem**, **theme**, and **document number**.  

---

## 2. A. ACE Anti‑Cheat & Endfield Specifics

| Title / Doc | Purpose | Location | Link | Confidence | Caveats |
|---|---|---|---|---|---|
| [01-ace-anticheat-and-endfield.md](https://wiki.endfield_finewine.org/01-ace-anticheat-and-endfield.md) | ACE = Anti‑Cheat Expert (Tencent’s rebrand of TenProtect “tpshell”). Explains kernel driver ACE‑BASE.sys, CVE‑2024‑22830, and why it blocks Endfield before ACE loads. | Project docs | `docs/01-ace-anticheat-and-endfield.md` | High | Near‑future updates may change behavior. |
| [02-dwproton-ace-patches.md](https://wiki.endfield_finewine.org/02-dwproton-ace-patches.md) | Patch‑level inventory of dw‑proton ACE patches: int3 dispatcher spoof, em‑backports, QPC timing loops. | Research sub‑package | `mod-injection/02-wine-dll-loading-and-mod-dlls.md` → `02-dwproton-ace-patches.md` | High | Patches live in `dawn.wine/dwproton` (Anubis‑walled); use GitLab mirror. |
| [03-crossover-wine-architecture.md](https://wiki.endfield_finewine.org/03-crossover-wine-architecture.md) | CrossOver Wine on macOS: `win32on64`, Rosetta 2 translation, arm64 transition, bundle layout. | Architecture deep dive | `project-information/03-crossover-wine-architecture.md` | High | Requires Xcode CLT / Homebrew; Intel unsupported. |
| [04-building-crossover-wine.md](https://wiki.endfield_finewine.org/04-building-crossover-wine.md) | Toolchain, dependencies, configure flags, building CrossOver’s Wine from source. | Build guide | `project-information/04-building-crossover-wine.md` | High | Multi‑hour compile; needs `clang/llvm`. |
| [05-swapping-into-crossover.md](https://wiki.endfield_finewine.org/05-swapping-into-crossover.md) | Getting a custom Wine into CrossOver.app via CXPatcher/code‑signing; SIP quirks. | Swap/deploy steps | `project-information/05-swapping-into-crossover.md` | High | See §08 patcher‑integration plan. |
| [06-graphics-and-gptk.md](https://wiki.endfield_finewine.org/06-graphics-and-gptk.md) | GPTK4 / D3DMetal / DXMT / DXVK graphics rendering, Endfield engine, backend keys. | Graphics & performance | `project-information/06-graphics-and-gptk.md` | High | Optional GPTK4 upgrade recommended for best perf. |
| [07-rosetta-and-windows-spoofing.md](https://wiki.endfield_finewine.org/07-rosetta-and-windows-spoofing.md) | Rosetta 2 fingerprint surface + OS spoofing levers (CPUID, AVX,
