# Endfield_FineWine — Overview

**Arknights: Endfield** on Apple Silicon | Custom‑patched CrossOver Wine  

---

## 1. Project Summary

| Item | Detail |
|------|--------|
| **Name** | `Endfield_FineWine` |
| **Description** | Bring *Arknights: Endfield* to a near‑native macOS gaming experience by applying a **custom‑patched CrossOver Wine** built from the latest release patcher. The solution fixes the game’s anti‑cheat (ACE) and graphics layers so it launches, plays, and renders correctly on Apple Silicon Macs. |
| **Core idea** | Instead of trying to run the game natively, wrap **CodeWeavers’ CrossOver** inside **Wine**, inject **three surgical modules** (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) and apply **dw‑proton anti‑cheat patches**. This lets Endfield run under CrossOver while letting ACE (Tencent’s “Anti‑Cheat Expert”) operate uninterrupted. |
| **Status (2026‑09‑23)** | ✅ Working – verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3), M3/macOS 26.5, and a 16 GB base M4 (memory‑limited). |

> ⚠️ **These patches are provided as‑is.** They do **not** bypass any anti‑cheat; they merely adapt the environment so Endfield’s services run normally. Running the game in an unsupported configuration may violate its Terms of Service – take the risks yourself (see [LICENSE](#license)).

---

## 2. Why This Is Needed

- **Arknights: Endfield** was rated **“Installs, Will Not Run”** on macOS because three independent layers block it:  
  1. **VMProtect / TenProtect (“tpshell”) protector** (`EndfieldBase.dll`).  
  2. **ACE Anti‑Cheat** (`ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys`).  
  3. **Graphics translation pipeline** (Unity IL2CPP → D3D11 → Metal).  

- **CrossOver Wine** on macOS cannot satisfy ACE’s kernel probes or deliver Mach exceptions properly. Previous community efforts (GE‑Proton, Proton‑CachyOS) hit the same walls.

- **Solution**: a minimal x86_64 Wine built from source, three surgically swapped modules, and the **dw‑proton** ACE/anti‑cheat patches. See [docs/technical.md](docs/technical.md) for the deep dive.

---

## 3. Core Components

### 3.1 Patched CrossOver Wine

- **Source**: Latest release patcher from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).  
- **Build command** (manual):  
  ```bash
  git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
  ./scripts/build-wine.sh all          # deps → fetch → apply → configure → build
  ./scripts/swap-into-crossover.sh    # deploy into a copy of CrossOver
  ./scripts/create-bottle.sh          # create “Arknights Endfield” bottle
```bash
- **Disk/time**: ≈5 GB build tree; ~10 min on a 10‑core M4 (longer on fewer cores).  
- **Output**: Minimal 64‑bit‑only Wine with **only three modules** replaced:  
  - `lib/wine/x86_64-unix/ntdll.so` – Rosetta signal fixes + QPC timing.  
  - `lib/wine/x86_64-windows/kernel32.dll` – `KiUser*Dispatcher` int3 spoof.  
  - `lib/wine/x86_64-windows/ntoskrnl.exe` – 17 `ntoskrnl.exe` em‑backports.  

### 3.2 Anti‑Cheat Port (dw‑proton)

- **17 `ntoskrnl.exe` kernel backports** (e.g., `KeAcquireGuardedMutex`, `PsGetProcessSessionId`, …).  
- **`KiUser*Dispatcher` int3 stub** in `kernel32.dll` – defeats ACE’s `GetProcAddress` hook.  
-
