# Source References — Endfield_FineWine Wiki

> **Section:** References  
> **Page:** `source_references`  
> **Project:** [Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine) — Arknights: Endfield on Apple Silicon  
> **Status:** Current  
> **Audience:** Contributors, maintainers, researchers, and anyone citing or auditing this project's sources.

---

## 1. Overview

This page is the **single source of truth for references** used across the Endfield_FineWine documentation. It consolidates:

- Where the project's own source code lives
- Upstream projects and their exact versions used
- Patch provenance and attribution (who wrote what, and where it came from)
- How to cite sources in documentation
- How to access sources that are behind anti-bot walls or restricted downloads

If you are writing documentation, auditing a patch, or preparing a bug report, start here.

---

## 2. Project Source Code

### 2.1 Main Repository

| Item | Location | Notes |
|------|----------|-------|
| **Canonical repo** | <https://github.com/stoicswe/Endfield_FineWine> | Primary development branch |
| **Issue tracker** | <https://github.com/stoicswe/Endfield_FineWine/issues> | Bug reports, feature requests, discussion |
| **Wiki** | <https://github.com/stoicswe/Endfield_FineWine/wiki> | This documentation, generated from `docs/` |
| **Releases** | <https://github.com/stoicswe/Endfield_FineWine/releases> | FineWine app, FineWine Patcher, and nightly builds |
| **Actions / CI** | <https://github.com/stoicswe/Endfield_FineWine/actions> | Build, nightly, and wiki-generation workflows |

### 2.2 Repository Layout (relevant to sources)

```html
Endfield_FineWine/
├── finewine-app/          # Standalone FineWine menu-bar app (Swift)
├── patcher-app/           # FineWine Patcher GUI (SwiftPM)
├── patches/               # Wine patch inventory + licensing
│   ├── x64/
│   │   ├── stage1-macos/  # Novel Rosetta 2 fixes (this project)
│   │   └── stage2-dwproton/ # dw-proton ACE patches (ported)
│   └── ARM/               # CrossOver ARM patches
├── scripts/               # Build, swap, bottle, launch, capture helpers
├── docs/                  # User guides and engineering write-ups
│   ├── installation.md
│   ├── troubleshooting.md
│   ├── technical.md
│   └── project-information/ # Deep-dive research (numbered 00–33)
├── mod-injection/         # XXMI / EFMI mod-loading research
└── research/              # Cross-platform compatibility research
```text

---

## 3. Upstream Dependencies & Exact Versions

The project builds against specific upstream versions. Pinning these is essential for reproducibility.

### 3.1 Wine / CrossOver Base

| Component | Version | Source | Notes |
|-----------|---------|--------|-------|
| **CrossOver** | 26.3 | <https://www.codeweavers.com/crossover> | Licensed install required; source tarball `crossover-sources-26.3.0.tar.gz` |
| **Wine base** | Wine 11.0 | CrossOver 26.3 source | The patched modules target this ABI |
| **CXPatcher** | Community | <https://github.com/italomandara/CXPatcher> | Graphics payload pattern reference only |

> ⚠️ **Source tarball access:** The CodeWeavers source directory (`media.codeweavers.com/pub/crossover/source/`) returns HTTP 403 to automated fetchers. Use a browser to download the tarball manually.

### 3.2 Graphics Stack

| Component | Version | Source | Role |
|-----------|---------|--------|------|
| **DXMT** | 0.80 (stock in CX 26.3) | <https://github.com/3Shain/dxmt> | D3D11 → Metal translation |
| **MoltenVK** | 1.4.2 (patched) | <https://github.com/KhronosGroup/MoltenVK> | Vulkan → Metal; swapchain-recreation fix |
| **D3DMetal / GPTK** | 3.0 (bundled), 4.0b2/b3 (optional) | Apple Game Porting Toolkit | DirectX → Metal; download from Apple, never redistributed |
| **vkd3d** | 1.18 | Bundled in CrossOver 26 | D3D12 → Vulkan (not recommended for Endfield) |

### 3.3 Anti-Cheat Patch Origins (dw-proton)

| Patch family | Origin | Commit / Release | Location in this repo |
|--------------|--------|------------------|----------------------|
| int3 `KiUser*Dispatcher` spoof | dw-proton | `b816be489…` (NelloKudo, 2026-01-26) | `patches/x64/stage2-dwproton/misc/` |
| `NtDelayExecution` QPC timing | dw-proton (Etaash Mathamsetty) | `11.0-7` era | `patches/x64/stage2-dwproton/misc/` |
| `ntoskrnl.exe` em-backports (17 functions) | dw-proton (Etaash Mathamsetty) | `11.0-7` | `patches/x64/stage2-dwproton/ace-core/` |
| ACE-CORE `DriverInit` return-address fix | mary-ext / dwproton `_dw` | `09a9cb034e` | `patches/x64/stage2-dwproton/ace-core/0003` |
| `lsass.exe` stub + wineboot start | mary-ext / CrossOver ARM | `macos/0007` | `patches/x64/stage2-dwproton/ace-core/0007` |

> **Important:** dw-proton's primary site (dawn.wine) is behind an **Anubis proof-of-work wall**. Use the GitHub mirrors listed in §4.

### 3.4 Novel Rosetta 2 Fixes (this project)

| Fix | File | Author | Location |
|-----|------|--------|----------|
| `0F 1F` multi-byte NOP skip | `dlls/ntdll/unix/signal_x86_64.c` | Endfield_FineWine project | `patches/x64/stage1-macos/` |
| Privileged-instruction (`mov cr3`) exception reclassification | `dlls/ntdll/unix/signal_x86_64.c` | Endfield_FineWine project | `patches/x64/stage1-macos/` |

These are **general CrossOver-on-Apple-Silicon bugs** (cf. WineHQ Bug 45083) and are candidates for upstreaming to CodeWeavers.

---

## 4. Mirrors & Access Workarounds

Several primary sources are blocked by anti-bot protection or require authentication. The table below lists working mirrors and how to use them.

| Primary source | Status | Working mirror | Access notes |
|----------------|--------|----------------|--------------|
| dawn.wine (dw-proton) | ⚠️ Anubis PoW wall | <https://github.com/dawn-winery/dwproton-mirror> | Clone with `--filter=blob:none --no-checkout` to search history |
| dawn-winery/wine-dwproton | ⚠️ Anubis PoW wall | <https://github.com/NelloKudo/wine-dwproton> | Read current sources; branch `base` |
| Historical `patches/wine/` tree | Deleted after `11.0-1` | <https://github.com/TomerGamerTV/dwproton> | Last snapshot with file-based patch layout |
| CodeWeavers source tarballs | HTTP 403 (automated) | Browser download | <https://www.codeweavers.com/crossover/source> |
| WineHQ bug 59411 | ⚠️ Anubis PoW wall | Title/summary only | Body unrecovered; dated 2026-02-26 |
| GitLab Wine MRs | ⚠️ Anubis PoW wall | GitHub Wine mirror | <https://github.com/wine-mirror/wine/commit/<sha>.patch> |
| Reddit threads | HTTP 403 (plain fetch) | Kagi search snippets | Use a logged-in browser session for full threads |

### 4.1 Example: Cloning a blob-less dw-proton mirror

```bash

# Search history without downloading every blob

git clone --filter=blob:none --no-checkout \
  https://github.com/NelloKudo/wine-dwproton.git \
  wine-dwproton

cd wine-dwproton
git checkout base

# Now grep history for a specific patch

git log --all --oneline --grep="int3"
```bash

### 4.2 Example: Fetching a Wine commit patch via GitHub mirror

```bash

# Replace <sha> with the upstream Wine commit hash

curl -L "https://github.com/wine-mirror/wine/commit/a31ec8da9572672e04ae46792a398da942649875.patch" \
  -o wine-11.6-heuristic.patch
```html

---

## 5. Citation & Referencing Guidelines

When writing or editing documentation in this project, follow these conventions.

### 5.1 Inline Confidence Tags

Tag factual claims where certainty matters:

```markdown
[confidence: high]   # Verified against primary source / byte-identical
[confidence: medium] # Plausible, community-sourced, or inferred
[confidence: low]    # Unverified; treat as hypothesis
```bash

### 5.2 Verifier Caution Markers

Use `⚠️ VERIFIER CAUTION` for places where adversarial fact-checking downgraded, corrected, or refuted an earlier finding:

```markdown
> ⚠️ **VERIFIER CAUTION:** The `/* workaround for tpshell */` comment was removed
> from current dw-proton code (`11.0-7`). Do not grep live sources for it.
```bash

### 5.3 Citation Format

Cite sources with a direct link and, where possible, an exact commit or version:

```markdown
- dw-proton fix commit `b816be489…` —
  <https://dawn.wine/dawn-winery/dwproton/commit/b816be489049a10453b470c6a12dcf552ea41773.patch>
- WineHQ bug 45083 — <https://bugs.winehq.org/show_bug.cgi?id=45083>
- CrossOver 26.3 source — <https://media.codeweavers.com/pub/crossover/source/crossover-sources-26.3.0.tar.gz>
```html

### 5.4 Do Not Redistribute Proprietary Binaries

This repository **does not** contain or redistribute:

- CrossOver (CodeWeavers)
- Apple's Game Porting Toolkit (GPTK) / D3DMetal
- Arknights: Endfield game files
- Any game installer or launcher

Users must obtain these themselves. Documentation may describe **how to apply** patches to a user-owned copy, but must never include the proprietary binaries.

---

## 6. Patch Provenance & Attribution

Every patch in `patches/` must carry provenance. When adding a new patch, document:

1. **Origin:** Upstream project, commit, or "novel (this project)"
2. **Author:** Original author (if known)
3. **Purpose:** What it fixes
4. **Location:** Path in `patches/`
5. **License:** LGPL-2.1 for Wine portions; note any divergent licensing

### 6.1 Example Patch Header

```diff
--- a/dlls/ntdll/unix/signal_x86_64.c
+++ b/dlls/ntdll/unix/signal_x86_64.c
@@ -120,6 +120,14 @@
+/* Endfield_FineWine: Rosetta 2 raises EXC_BAD_INSTRUCTION on multi-byte
- 0F 1F NOPs emitted by VMProtect/TenProtect. Decode the NOP length and skip
- it; the instruction has zero side effects. */
+case 0x1F:
- ...
```text

### 6.2 Patch Inventory

The authoritative patch inventory is maintained in:

- [`patches/README.md`](../patches/README.md) — every patch and where it came from
- [`docs/project-information/02-dwproton-ace-patches.md`](project-information/02-dwproton-ace-patches.md) — patch-level inventory of dw-proton fixes
- [`docs/project-information/13-working-solution.md`](project-information/13-working-solution.md) — the complete 8-file patch set that makes Endfield launch

---

## 7. Related Documentation

### 7.1 User Guides

| Doc | What it covers |
|-----|----------------|
| [installation.md](../installation.md) | Requirements, building, deploying, bottle creation, running, debug logging |
| [graphics-performance.md](../graphics-performance.md) | Backend selection (D3DMetal/DXMT/DXVK), GPTK4 upgrade |
| [troubleshooting.md](../troubleshooting.md) | Common failures and fixes |
| [14-performance-on-16gb-macs.md](project-information/14-performance-on-16gb-macs.md) | Memory-constrained Macs, settings, memory-pressure freeze |

### 7.2 Engineering Reference

| Doc | What it covers |
|-----|----------------|
| [13-working-solution.md](project-information/13-working-solution.md) | The complete working patch set and deployment |
| [02-dwproton-ace-patches.md](project-information/02-dwproton-ace-patches.md) | dw-proton patch inventory |
| [05-swapping-into-crossover.md](project-information/05-swapping-into-crossover.md) | Code-signing, SIP, quarantine, bundle layout |
| [06-graphics-and-gptk.md](project-information/06-graphics-and-gptk.md) | Graphics backends, Endfield's renderers |
| [07-rosetta-and-windows-spoofing.md](project-information/07-rosetta-and-windows-spoofing
