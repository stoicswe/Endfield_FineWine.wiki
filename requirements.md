# Requirements — Endfield_FineWine (Getting Started)

This page outlines every hardware, software, and configuration prerequisite needed to run **Arknights: Endfield** (Endfield_FineWine) on an Apple Silicon Mac using a custom‑patched CrossOver Wine environment.

---

## 1. Hardware

| Item | Specification | Notes |
|------|---------------|-------|
| **Operating System** | macOS 15 (Sequoia) or newer | Tested on macOS 26.5 and 27.0. Apple Silicon (M‑series) chipset required. Intel Macs are **not supported**. |
| **CPU** | Apple Silicon (M1/M2/M3/M4) | Native ARM64 architecture. Running on Intel Macs causes translation issues. |
| **Memory** | At least **16 GB** unified memory recommended; base M3/M4 with 8–16 GB can play but is memory‑limited. |
| **Thermal** | Active cooling fans required. MacBook Air is **not recommended** due to lack of cooling and severe thermal throttling. |
| **Storage** | ~5 GB free disk space for build tree. SSD preferred. |
| **Graphics** | Apple’s Metal GPU (Metal 3/4). Direct3D 11/12/Vulkan support via MoltenVK/DXMT. |

---

## 2. Software

### 2.1 Operating System
- **macOS**: 15 (Sequoia) or newer. Prefer macOS 27.x (latest beta/release).

### 2.2 Rosetta 2
- **Required** because the patched Wine builds are x86_64 and must run under Rosetta 2 to translate to ARM64.
- Install via: `softwareupdate --install-rosetta --agree-to-license`.

### 2.3 CrossOver Wine
- **Version 26.3** of CrossOver (CodeWeavers) is mandatory. This is the specific build whose Wine patches are applied.
- Must be a **licensed** installation from [CodeWeavers