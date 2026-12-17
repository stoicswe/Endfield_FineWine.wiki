# Executive Summary — FineWine Project History

FineWine is a compatibility project that brings **Arknights: Endfield** and other Windows games to Apple Silicon Macs. It consists of two related projects that share the same goal but take different technical approaches:

- **[FineWine (standalone)](#finewine-standalone)** — a menu bar app with its own Wine runtime, supporting many games on macOS 26 or newer without CrossOver or Rosetta 2.
- **[FineWine Patcher](#finewine-patcher)** — an app that patches a licensed copy of CrossOver 26.3 so Arknights: Endfield and its ACE anti-cheat run on macOS 15 or newer.

This page is the executive summary of the project's history, architecture, and current state. It is part of the **Project History** section of the FineWine wiki.

---

## Project Overview

| Property | Value |
|---|---|
| **Name** | FineWine |
| **Repository** | [stoicswe/Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine) |
| **Website** | [endfield-finewine.web.app](https://endfield-finewine.web.app) |
| **Primary target** | Arknights: Endfield on Apple Silicon (ARM64) Macs |
| **Secondary targets** | Other Windows games (standalone FineWine only) |
| **License** | See individual component READMEs; upstream components retain their own licenses |
| **Affiliation** | Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple |

> [!WARNING]
> Both projects are provided as-is. Neither bypasses anti-cheat: they change the Wine environment so that the game's own anti-cheat services run uninterrupted. Using them is your choice and the risk is yours.
>
> **Scope & ethics:** own the game; this is compatibility work (the same category as Valve's Proton on Linux) — no in-game advantage, no modified game logic, no DRM circumvention. Running a game in an unsupported configuration may violate its Terms of Service. The repository does not contain or redistribute CrossOver, Apple's Game Porting Toolkit, or any game.

---

## The Two Projects

FineWine holds two projects that share the goal of running Windows games on Apple Silicon:

### FineWine (standalone)

A menu bar application that manages Wine prefixes, runs programs installed in them, and creates Mac apps for each one. It ships its own Wine runtime built from this repository.

| Component | Role |
|---|---|
| **Wine 12 (native ARM64)** | The Windows layer, with FineWine's own patches |
| **FEX** | Runs x64 and 32-bit Windows code on Apple Silicon (no Rosetta 2) |
| **DXMT** | Direct3D 10/11 on Metal |
| **KosmicKrisp or MoltenVK** | Vulkan on Metal (KosmicKrisp is the default for new prefixes on macOS 26) |
| **vkd3d or vkd3d-proton** | Direct3D 12 on Vulkan |
| **WineD3D, DXVK or mtld3d** | Direct3D 9 and older |

**Games tested:** Arknights: Endfield, Control Resonant, Zenless Zone Zero, Genshin Impact, Cities: Skylines II, Minecraft and Roblox.

**Requirements:** macOS 26 or newer, Apple Silicon. No CrossOver, no Rosetta 2.

**Documentation:** [finewine-app/README.md](finewine-app/README.md)

### FineWine Patcher

An app that patches a copy of your licensed CrossOver 26.3 into a build that runs Arknights: Endfield. Your original CrossOver is never changed.

**Requirements:** CrossOver 26.3 (licensed), Rosetta 2, macOS 15 or newer. Supports Arknights: Endfield only.

**Documentation:** [patcher-app/README.md](patcher-app/README.md)

| | FineWine (standalone) | FineWine Patcher |
|---|---|---|
| What it is | Its own app and Wine runtime | Patches for a CrossOver you own |
| Games | Many (see above) | Arknights: Endfield only |
| Needs CrossOver | No | Yes, 26.3 (or the ARM preview), licensed |
| Needs Rosetta 2 | No (x64 code runs through FEX) | Yes, for the x64 variant |
| macOS | 26 or newer | 15 or newer |
| State | Beta | The established way to play Endfield |

---

## Project History & Milestones

The engineering work behind FineWine is documented in numbered notes under [`project-information/`](project-information/README.md), written in the order the work was done. The history divides into three phases:

### Phase 1: Research & Planning (Notes 00–09)

Before any code was written, the project established what was blocking Endfield on macOS and how the Linux fix (dw-proton) could be ported.

| Note | Topic | Status |
|---|---|---|
| [00 — Executive Summary](00-EXECUTIVE-SUMMARY.md) | Pre-work summary: the blocker, the Linux fix, macOS obstacles, go/no-go plan | Superseded |
| [01 — ACE Anti-Cheat & Endfield specifics](01-ace-anticheat-and-endfield.md) | What ACE is, its kernel driver and user-mode parts, dw-proton patches | Historical |
| [02 — dw-proton ACE patches inventory](02-dwproton-ace-patches.md) | Patch-level inventory of the Wine patches behind Endfield's Linux fix | Ported |
| [03 — CrossOver Wine architecture](03-crossover-wine-architecture.md) | How CrossOver's Wine differs from upstream and Proton | Background |
| [04 — Building CrossOver Wine from source](04-building-crossover-wine.md) | 64-bit-only build with the standard toolchain | What `build-wine.sh` does |
| [05 — Swapping into CrossOver](05-swapping-into-crossover.md) | SIP, code signing, quarantine, bundle identifiers, CXPatcher | Current for x64 patcher |
| [06 — Graphics: GPTK4 / D3DMetal / DXMT / DXVK](06-graphics-and-gptk.md) | macOS graphics backends mapped onto Endfield's renderers | See [graphics-performance.md](../graphics-performance.md) |
| [07 — Rosetta 2 detection & Windows spoofing](07-rosetta-and-windows-spoofing.md) | Rosetta 2 fingerprints and Wine/OS spoofing | Superseded by fault fixes |
| [08 — Risks, unknowns, open questions](08-risks-unknowns-open-questions.md) | Risk register and open questions | Resolved by notes 10 and 13 |
| [09 — Implementation roadmap](09-implementation-roadmap.md) | Milestone plan used to de-risk the port | Completed |

### Phase 2: The Patched CrossOver (Notes 10–19)

This phase produced the FineWine Patcher path: getting Arknights: Endfield running through a patched copy of CrossOver 26.3.

| Note | Topic | Status |
|---|---|---|
| [10 — Milestone 1 results](10-milestone-1-results.md) | First capture of the failure: protector exception loop before ACE loads | Fixed in 12 and 13 |
| [11 — Linux vs macOS comparison](11-linux-vs-macos-comparison.md) | Linux ACE failures vs the macOS-only fault; two-stage model | Both stages solved |
| [12 — Stage 1: the `EndfieldBase.dll` protector fault](12-stage1-protector-fault.md) | Traced to Rosetta faulting on a `0F 1F` NOP | Solved |
| [13 — The working solution](13-working-solution.md) | **Start here.** Two Rosetta signal fixes + dw-proton patches, swapped into CrossOver 26.3 | Working, extended since |
| [14 — The ACE-CORE regression](14-ace-core-regression.md) | October 2026 ACE-CORE driver update; entry bug check fixed | Game playable; "Tace" watchdog open |
| [15 — Launcher QtWebEngine crash](15-launcher-qtwebengine-crash.md) | Gryphline launcher's Chromium renderer dies on CrossOver's GUI path | Unresolved; workaround documented |
| [16 — Launcher black margin](16-launcher-black-margin.md) | Transparent corners and shadow for the launcher window | Fixed |
| [17 — ARM logo freeze](17-arm-logo-freeze.md) | Bad ARM64EC stack walk froze Endfield at the logo | Fixed; ACE on ARM still open |
| [18 — D3DMetal glue mismatch](18-d3dmetal-glue-mismatch.md) | D3DMetal 4.0b3 over CrossOver's 3.0 DLLs crashes the CN launcher | Fixed |
| [19 — CrossOver ARM on Wine 11.21](19-arm-wine-11.21.md) | Porting patches/ARM to the CrossOver ARM preview | Playable but experimental |

**Key breakthrough:** Two novel Rosetta 2 signal-handling fixes in `dlls/ntdll/unix/signal_x86_64.c`:

1. **Multi-byte NOP skip** — VMProtect emits `0F 1F` NOPs pervasively; Rosetta 2 faults on them. The fix decodes the NOP length and advances `RIP` past it.
2. **Privileged-instruction correction** — ACE's `mov rbx, cr3` anti-VM probe raises the wrong exception under Rosetta 2. The fix delivers `EXCEPTION_PRIV_INSTRUCTION` as on Linux.

These are general CrossOver-on-Apple-Silicon bugs and are worth reporting to CodeWeavers (WineHQ bug 45083 is the reference).

### Phase 3: FineWine Standalone & Runtime (Notes 20–57)

This phase built the standalone FineWine app and its own Wine runtime, independent of CrossOver.

| Note | Topic | Status |
|---|---|---|
| [20 — FineWine runtime spike](20-finewine-runtime-spike.md) | Upstream Wine on stock macOS ARM64: x18 and low-memory workarounds, FEX, DXMT | Runtime now on Wine 12.0-rc1 and FEX-2612 |
| [21 — Metal 4 and ray tracing](21-metal4-and-ray-tracing.md) | Metal 4 assessment; MoltenVK ray queries and pipelines; DLSS as MetalFX | Done at test level; DXR not started |
| [22 — Performance measurements](22-performance.md) | Microbenchmarks of FEX, Wine and D3D; MSync default; Game Mode loader | Current |
| [23 — Behaving like a Mac game](23-behaving-like-a-mac-game.md) | Full-screen Spaces, Game Mode, Metal HUD, force shut down | Built; most hand checks open |
| [24 — Steam stand-in for HoYoverse](24-steam-stand-in-for-hoyoverse.md) | `steam.exe` stand-in for Genshin, Zenless Zone Zero, etc. | Built, on by default; untested with games |
| [25 — 32-bit programs and installers](25-32-bit-programs-and-installers.md) | 4 GB window at 1 TB, FEX changes, NSIS interpreter | Works; 32-bit games barely tried |
| [26 — CJK text](26-chinese-japanese-and-korean-text.md) | CJK fonts, DirectWrite fallback, non-Unicode language setting | Built; real CJK programs untested |
| [27 — Prefixes on external drives](27-prefixes-on-external-drives.md) | Prefixes on external APFS/HFS drives, UUID tracking | Built and tested on disk images |
| [28 — Moving prefixes and snapshots](28-moving-prefixes-and-snapshots.md) | Move To, clone and copy snapshots, recovery | Built and tested on disk images |
| [29 — Performance analysis](29-performance-analysis.md) | Genshin (GPU-bound) and Endfield (memory runaway) measured | Memory growth fixed (30) |
| [30 — Emulator memory on macOS](30-emulator-memory-on-macos.md) | Commit-on-use in FEX, zero pages, compact records | Commit-on-use on; other options off |
| [31 — Direct3D 9 on Vulkan](31-direct3d-9-on-vulkan.md) | DXVK path for Direct3D 9 | Built, off by default; Portal 2 loses device |
| [32 — Mac file panels](32-mac-file-panels.md) | Mac open/save panels for Windows file dialogs | On by default; picking by hand untested |
| [33 — Rewritten code and 16K pages](33-rewritten-code-and-16k-pages.md) | Stale JIT code on 16K pages (HoYo launcher crash) | Fixed and tested |
| [34 — Proton features](34-proton-features.md) | Switches, GameFixes, single-game cases, SDL2, GStreamer media | Partly done |
| [35 — Chinese input method keys](35-keys-with-a-chinese-input-method.md) | Game keys with a Chinese input method selected | Committed; not confirmed with a game |
| [36 — Fixes from Siliconium and MacGameFix](36-fixes-from-siliconium-and-macgamefix.md) | Runtime, DXMT, DualSense, mtld3d, GLDirect, FFmpeg fixes | Built and tested with test programs |
| [37 — KosmicKrisp and vkd3d-proton](37-kosmickrisp-and-vkd3d-proton.md) | Second Vulkan driver and Direct3D 12 backend | KosmicKrisp is default for new prefixes on macOS 26 |
| [38 — Shader compilation overlay](38-shader-compilation-overlay.md) | "Compiling shaders…" capsule and progress bar | Committed; not yet seen over a real game |
| [39 — Steam game settings exploration](39-steam-game-settings-exploration.md) | Per-game `FINEWINE_*` settings controlled from Steam | Options A and B built; C and D not |
| [40 — Sidebar groups and tags](40-sidebar-groups-and-tags.md) | Tags and grouped sidebar | Partly superseded by 57 |
| [41 — Mac look for Wine windows](41-mac-look-for-wine-windows.md) | Message boxes as Mac alerts; controls drawn by AppKit | On by default since 55 |
| [42 — Mac menus](42-mac-menus.md) | Pop-up menus as NSMenus, menu bars in the Mac menu bar | On by default since 55 |
| [43 — Dock notifications and Mac dialogs](43-dock-notifications-and-mac-dialogs.md) | Dock progress, notifications, task dialogs, colour/font panels | On by default since 55 |
| [44 — Live Mac controls](44-live-mac-controls.md) | Live AppKit controls over Win32 controls (experimental) | Off for programs; on in Wine's own programs since 55 |
| [45 — Scrolling](45-scrolling.md) | Windows-sized wheel steps, no momentum | Committed; not tried in the game |
| [46 — HDR](46-hdr.md) | HDR on EDR screens for every