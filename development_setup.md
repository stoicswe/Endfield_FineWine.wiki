# Endfield_FineWine — Development Documentation

> **Project:** *Arknights: Endfield* on Apple Silicon  
> **Repository:** <https://github.com/stoicswe/Endfield_FineWine>  
> **Status (2026‑09‑23):** ✅ Working – verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0); M3 / macOS 26.5; base M4 with 16 GB (playable, memory‑limited).  

---

## 1. Overview

| Item | Value |
|------|-------|
| **Name** | `Endfield_FineWine` |
| **Description** | Runs *Arknights: Endfield* (and other Windows games) on Apple Silicon Macs via a custom‑patched CrossOver Wine. Provides two projects: **FineWine (standalone)** – its own menu‑bar app – and **FineWine Patcher** – turns a licensed CrossOver 26.3 copy into an Endfield build so ACE anti‑cheat runs uninterrupted. |
| **Quick‑start badges** | [Build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml) · [Nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml) · [Wiki](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml) |
| **Tests** | ✅ True |
| **CI/CD** | ✅ True |

### Scope & Ethics
- Own the game; this is **compatibility work** (same category as Valve’s Proton on Linux). No in‑game advantage, no modified game logic, no DRM circumvention. Running unsupported configurations may violate Terms of Service. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple. The repository does **not** contain or redistribute CrossOver, Apple’s Game Porting Toolkit, or any game.

#### FineWine (standalone)
- A menu‑bar app managing Wine prefixes, running installed programs, and creating per‑profile menus. Needs **no** CrossOver and no Rosetta 2 (native ARM64 Wine works).
- Quick start: download newest FineWine zip → unzip → move `FineWine.app` to `/Applications` → open → **New Prefix** → pick profile → **Run Installer…** → start program → **Make Shortcut App**.

#### FineWine Patcher
- An app that patches a copy of your licensed CrossOver 26.3 so the game’s protection and **ACE anti‑cheat** run on macOS as on Windows. Your original CrossOver is never changed.
- **Important:** Fresh installs: **order matters**. Patch CrossOver **first**, then create the bottle and install the Gryphline launcher from the patched app. CrossOver stamps every launcher it creates with the stock CrossOver’s bundle identifier, so old launchers stay bound to the stock app. Delete them (`~/Applications/CrossOver/…`) and re‑create from `CrossOver_Endfield_Patch.app`.

| Feature | FineWine (standalone) | FineWine Patcher |
|---------|-----------------------|------------------|
| What