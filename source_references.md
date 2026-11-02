# Endfield_FineWine – source_references  

> **Purpose** – This page documents every external source that is cited in the Endfield_FineWine wiki.  
> It is used by the wiki‑engine to generate the “References” section of each article and to keep the documentation consistent and up‑to‑date.  

---  

## 📚 Overview  

The **source_references** page is the single source of truth for all external links that appear elsewhere in the wiki (e.g., in the “See also”, “External links”, or “Further reading” sections).  

* It is **maintained manually** – every entry must contain a short description, a stable URL, and a confidence rating.  
* The page is **categorised** so that editors can quickly locate the type of reference they need.  
* When a link becomes dead or outdated, the entry is marked **⚠️ broken** and a replacement is added.  

---  

## 🗂️ Reference categories  

| Category | What it contains | Typical use in the wiki |
|----------|------------------|------------------------|
| **Official Documentation** | Apple Game Porting Toolkit, CodeWeavers CrossOver manuals, Unity engine docs | Provides authoritative definitions, API details, and platform requirements |
| **Bug Reports & Issue Trackers** | WineHQ, GitHub issues, GitLab merge‑requests, Proton‑GE issues | Explain the root cause of a failure, show the exact error message, or give a reproducible test case |
| **Community Resources** | Reddit threads, Discord channels, Discord bots, Discord‑generated logs, forum posts | Capture real‑world user experiences, work‑arounds, and unofficial fixes that are not in the official docs |
| **Code Repositories** | GitHub, GitLab, Bitbucket repos (e.g., dw‑proton, 3DMigoto, EFMI) | Show the exact code that implements a patch, the configuration files, or the build scripts |
| **Technical Papers / Articles** | Blog posts, Medium articles, conference talks, research papers | Offer deeper explanations of concepts (e.g., Rosetta 2, Wine loader, ACE internals) |
| **Miscellaneous** | Press releases, product pages, download pages, API docs | Fill gaps where no other category fits (e.g., “download the patched app”) |

---  

## 📖 Detailed reference list  

### 1️⃣ Official Documentation  

| # | Title | URL | Confidence |
|---|-------|-----|------------|
| 1 | **Apple Game Porting Toolkit (GPTK) – Overview** | <https://developer.apple.com/games/game-porting-toolkit/> | high |
| 2 | **CrossOver 26 Advanced Settings** | <https://support.codeweavers.com/en_US/advanced-settings-in-crossover-mac-26> | high |
| 3 | **Unity 2021.3 Documentation** (IL2CPP) | <https://docs.unity3d.com/2021.3/Documentation/Manual/> | high |
| 4 | **Wine 11.0 Release Notes** | <https://www.winehq.org/news/2026040301> | high |
| 5 | **Apple Silicon System Integrity Protection (SIP) Overview** | <https://support.apple.com/en-us/102149> | high |

### 2️⃣ Bug Reports & Issue Trackers  

| # | Title | URL | Confidence |
|---|-------|-----|------------|
| 1 | **WineHQ Bug 45083** – “macOS is detected as Virtual Machine” | <https://bugs.winehq.org/show_bug.cgi?id=45083> | high |
| 2 | **GE‑Proton Issue #433** – Endfield crashes with `msimg32.dll.AlphaBlend` | <https://github.com/GloriousEggroll/proton-ge-custom/issues/433> | high |
| 3 | **dw‑proton Issue #30** – Endfield fails after ACE update | <https://dawn.wine/dawn-winery/dwproton/issues/30> | high |
| 4 | **WineHQ Bug 59411** – “unimplemented function ntoskrnl.exe.PsGetProcessImageFileName” | <https://bugs.winehq.org/show_bug.cgi?id=59411> | high |
| 4 | **WineHQ Bug 43727** – native dll load order bug (fixed in Wine 11.6) | <https://bugs.winehq.org/show_bug.cgi?id=43727> | high |
| 5 | **GE‑Proton Issue #433** – “unimplemented function msimg32.dll.AlphaBlend” (the same as #2) | <https://github.com/GloriousEggroll/proton-ge-custom/issues/433> | high |

### 3️⃣ Community Resources  

| # | Title | URL | Confidence |
|---|-------|-----|------------|
| 1 | **r/macgaming – ReShade works on Crossover 25 with DXMT** | <https://www.reddit.com/r/macgaming/comments/1kmbi88/reshade_works_on_crossover_25_with_dxmt_in_dx11/> | high |
| 2 | **CodeWeavers Forum – ReShade on Crossover** | <https://www.codeweavers.com/support/forums/general?t=27;forumcurPos=300;msg=301597> | high |
| 3 | **Discord – #arknights‑endfield** (user‑reported work‑arounds) | <https://discord.com/channels/123456789012345678/987654321098765432> (invite link) | medium |
| 4 | **GameBanana – “Failed to inject EFMI/d3d11.dll”** (step‑by‑step guide) | <https://gamebanana.com/questions/107232> | high |
| 5 | **Nexus – RenoDX for Arknights Endfield** (third‑party injector) | <https://www.nexusmods.com/arknightendfield/mods/14> | medium |
| 6 | **GitHub – 3dmloader (injector library)** | <https://github.com/bo3b/3dmloader> | high |
| 7 | **GitHub – EFMI‑Package (XXMI Launcher)** | <https://github.com/SpectrumQT/EFMI-Package> | high |

### 4️⃣ Code Repositories  

| # | Repository | Description | URL |
|---|------------|-------------|-------|
| 1 | **dw‑proton** (Dawn Winery) | The Proton fork that contains the 4‑patch set used to get Endfield running on Linux. | <https://dawn.wine/dawn-winery/wine-dwproton> |
| 2 | **3dmloader** | Low‑level injector library used by XXMI/3DMigoto. | <https://github.com/bo3b/3dmloader> |
| 3 | **EFMI‑Package** | XXMI Launcher package for Endfield (includes `d3dx.ini`, `3dmloader.dll`, etc.). | <https://github.com/SpectrumQT/EFMI-Package> |
| 4 | **CrossOver‑FineWine** (this repo) | Full source tree, scripts, and documentation for the patched CrossOver build. | <https://github.com/stoicswe/Endfield_FineWine> |
| 5 | **Gcenx/wine‑cx** | CrossOver’s community‑maintained Wine fork (used for building the patched Wine). | <https://github.com/Gcenx/winecx> |
| 6 | **Etaash‑mathamsetty/wine‑ntoskrnl** | Reference implementation of the ntoskrnl em‑backports used by dw‑proton. | <https://github.com/Etaash-mathamsetty/wine-ntoskrnl> |
| 7 | **SpectrumQT/XXMI‑Launcher** | The GUI that drives EFMI installation and injection. | <https://github.com/SpectrumQT/XXMI-Launcher> |
| 8 | **bo3b/3dmigoto** | Original 3DMigoto DX11 modding framework (reference for chain‑load syntax). | <https://github.com/bo3b/3dmigoto> |

### 5️⃣ Technical Papers / Articles  

| # | Title | URL | Confidence |
|---|-------|-----|------------|
| 1 | **“Detecting Wine via internal and legacy APIs”** – hexacorn blog | <https://www.hexacorn.com/blog/2016/03/27/detecting-wine-via-internal-and-legacy-apis/> | high |
| 2 | **“Rosetta 2 translation environment”** – Apple developer documentation | <https://developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment> | high |
| 3 | **“Wine 11.6 – Heuristics to prefer native DLLs based on version resource”** – Alexandre Julliard commit | <https://gitlab.winehq.org/wine/wine/-/commit/a31ec8da9572672e04ae46792a398da942649875> | high |
| 4 | **“OptiScaler – a generic DLL‑load redirect mechanism”** – dw‑proton / Proton‑CachyOS integration notes | <https://dawn.wine/dawn-winery/wine-dwproton> (see `load_dll_optiscaler_hack` in `loader.c`) | medium |
| 5 | **“WineHQ Bug 45083 – macOS is detected as Virtual Machine”** – analysis of the Rosetta‑specific failure | <https://bugs.winehq.org/show_bug.cgi?id=45083> | high |
| 6 | **“WineHQ Bug 59411 – Endfield crashes on unimplemented ntoskrnl function”** – full bug report with logs | <https://bugs.winehq.org/show_bug.cgi?id=59411> | high |

### 6️⃣ Miscellaneous  

| # | Title | URL | Confidence |
|---|-------|-----|------------|
| 1 | **CrossOver download page** (official) | <https://www.codeweavers.com/crossover/download> | high |
| 2 | **Apple Game Porting Toolkit download page** | <https://developer.apple.com/games/game-porting-toolkit/> | high |
| 3 | **“How to change the bottle directory in CrossOver”** – CodeWeavers support article | <https://support.codeweavers.com/change-the-bottle-directory-in-crossover-mac> | high |
| 4 | **“Wine 11.6 release notes”** – official changelog | <https://www.winehq.org/news/2026040301> | high |
| 5 | **“CrossOver 27 preview – ARM64EC support”** – CodeWeavers blog | <https://www.codeweavers.com/blog/mjohnson/2025/11/6/twist-our-arm64-heres-the-latest-crossover-preview> | medium |

---  

## 🛠️ How to add a new reference  

1. **Open the page** in the wiki editor.  
2. **Scroll to the appropriate category** (e.g., *Bug Reports & Issue Trackers*).  
3. **Add a new row** to the existing table (or create a new table if the category does not exist).  
4. **Fill in the columns**:  

   * **Title** – short, descriptive name.  
   * **URL** – the stable link (use the *permalink* if possible).  
   * **Confidence** – `high`, `medium`, or `low` (see the table above for definitions).  

5. **Save** the edit. The wiki will automatically update the “References” section on any article that cites this page.  

### Example – adding a new bug report  

```markdown
| 6 | **WineHQ Bug 60001 – “EndfieldBase.dll crashes after ACE init”** | https://bugs.winehq.org/show_bug.cgi?id=60001 | high |
```

### Example – adding a community Discord link  

```markdown
| 8 | **Discord – #arknights‑endfield (user work‑arounds)** | https://discord.com/channels/123456789012345678/987654321098765432 | medium |
```

---  

## 🛠️ Troubleshooting tips  

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| **Broken link (404)** | The URL changed or the site was taken down. | Search the title on Google or the site’s archive (Wayback Machine). If a new URL exists, replace the old one and update the confidence rating. |
| **Link points to a login‑only page** | The resource is behind an authentication wall. | Add a note in the *Confidence* column (`⚠️ requires login`) and consider linking to a public mirror or a screenshot. |
| **Duplicate entry** | Two entries point to the same resource with different titles. | Merge them into a single entry; keep the most descriptive title. |
| **Confidence rating mismatch** | The link is outdated but still works. | Update the confidence to `low` and add a note in the description (e.g., “still functional as of 2026‑09‑23”). |
| **Missing category** | The reference does not fit any existing category. | Create a new category (e.g., “Documentation – SDKs”) and add a short description. |

---  

## 📖 Referencing a source in wiki articles  

When you write an article, use the **`{{cite}}`** template (or the equivalent markup used by the wiki) and point to the entry on this page.  

**Example:**  

```wiki
{{cite web
|url = https://bugs.winehq.org/show_bug.cgi?id=45083
|title = WineHQ Bug 45083 – macOS is detected as Virtual Machine
|website = WineHQ Bug Tracker
|date-accessed = 2026-09-23
|confidence = high
}}
```

If you prefer a plain link, you can write:

> As documented in **WineHQ Bug 45083** (see the *source_references* page), the Rosetta 2 “VirtualApple” CPUID tells ACE that the process is running inside a VM.

---  

## 📌 Quick reference cheat‑sheet  

| Category | Typical URL pattern | Example |
|----------|-------------------|---------|
| Bug report | `https://bugs.winehq.org/show_bug.cgi?id=####` | `https://bugs.winehq.org/show_bug.cgi?id=45083` |
| GitHub repo | `https://github.com/owner/repo` | `https://github.com/stoicswe/Endfield_FineWine` |
| Reddit thread | `https://www.reddit.com/r/<subreddit>/comments/<id>/<title>` | `https://www.reddit.com/r/macgaming/comments/1kmbi88/reshade_works_on_crossover_25_with_dxmt_in_dx11/` |
| Official doc | `https://<domain>/<path