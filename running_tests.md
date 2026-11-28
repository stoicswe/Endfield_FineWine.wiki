# Endfield_FineWine — Development Documentation

## 1. Overview

**Endfield_FineWine** enables **Arknights: Endfield** to run on Apple Silicon macOS using Wine.  
It comprises two intertwined projects:

| Project | Purpose |
|---|---|
| **FineWine (standalone)** | A menu-bar app with its own Wine runtime (`FineWine.app`). Needs no CrossOver, no Rosetta 2. |
| **FineWine Patcher** | Patches a copy of **CrossOver 26.3** so the game runs *inside* the patched CrossOver (creating `CrossOver_Endfield_Patch.app`). Requires CrossOver 26.3 (licensed) and optionally GPTK4. |

Both share the same goal: run Endfield past **ACE Anti-Cheat**, render via Apple’s **D3DMetal**/Metal, and reach the login screen.  
⚠️ Neither bypasses anti-cheat; they change the Wine environment so the game’s own services run uninterrupted. Running games in unsupported configurations may violate Terms of Service.  
🔗 [Project website](https://endfield-finewine.web.app)

---

## 2. Development Environment Setup

### 2.1 Hardware & OS

- **Apple Silicon Mac** (M-series): Apple M1/M2/M3/M4, 16 GB unified memory recommended.
- **macOS**: 15 (Sequoia) or