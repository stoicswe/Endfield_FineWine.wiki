# Executive Summary

> **Project History — Endfield_FineWine**
>
> A record of how *Arknights: Endfield* went from **"Installs, Will Not Run"** on macOS to running at **120 FPS on Apple Silicon** — the technical breakthroughs, the milestones, and what the project delivers today.

---

## At a Glance

| | |
|---|---|
| **Project** | Endfield_FineWine |
| **Goal** | Run *Arknights: Endfield* (and other Windows games) on Apple Silicon macOS |
| **Status** | ✅ **Working** — verified on M1 through M4 Pro, macOS 15–27 |
| **Started** | July 2026 (research phase) |
| **First working build** | 2026-07-14 — game reaches the login screen |
| **Deliverables** | **FineWine** (standalone app) · **FineWine Patcher** (CrossOver patcher) |
| **Website** | [endfield-finewine.web.app](https://endfield-finewine.web.app) |
| **Repository** | [github.com/stoicswe/Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine) |

---

## The Problem

*Arknights: Endfield* (Gryphline / Hypergryph, built on **Unity IL2CPP**) is protected by **ACE — Anti-Cheat Expert**, Tencent's anti-cheat (a rebrand of TenProtect, "TP"). On macOS through CrossOver, the game did not launch at all:

- CodeWeavers' own compatibility test showed the Gryphline launcher rendering **a single ~1 ms frame** before ACE force-quit the app.
- CodeWeavers rated the game **"Installs, Will Not Run"** and officially does not support anti-cheat issues.
- The community consensus was that CrossOver + Endfield could not work.

Three independent layers blocked the game:

1. **VMProtect / TenProtect ("tpshell")** — the protector layer in `EndfieldBase.dll`
2. **ACE anti-cheat** — `ACE-Base64.dll`, `ACE-Service64.exe`, and the kernel driver `ACE-BASE.sys`
3. **Graphics translation** — Unity's renderer through D3DMetal / DirectX 11

---

## The Journey

### Phase 1 — Research (July 2026)

The project began as a research effort to answer one question: **why does the game fail, and is it fixable?**

The research phase produced a full engineering dossier (see [Project History](00-EXECUTIVE-SUMMARY.md) and the [subsystem research](../README.md)) covering:

- What ACE is and how Endfield ships it
- The dw-proton patches that make the game work on Linux
- CrossOver's Wine architecture on macOS (`win32on64`, Rosetta 2)
- How to build CrossOver's Wine from source
- The graphics backend landscape (D3DMetal, DXMT, DXVK, MoltenVK)

The critical early finding: the failure was **not** a categorical ACE force-quit, but a **fixable protector exception loop** — a user-space-addressable class of problem.

### Phase 2 — The Breakthrough (2026-07-14)

Two **novel Rosetta 2 bug fixes** — discovered and solved by this project — cleared the way:

| # | Bug | Fix |
|---|---|---|
| **1** | Rosetta 2 faults on a multi-byte `0F 1F` NOP that VMProtect emits by the hundred-thousand | Decode the NOP length and skip it (it has no side effects) |
| **2** | Rosetta 2 mis-classifies the privileged `mov reg, cr3` instruction, so ACE's anti-VM probe receives the wrong exception code | Deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behaviour |

Both fixes live in `dlls/ntdll/unix/signal_x86_64.c` and are **general CrossOver-on-Apple-Silicon bugs** — they affect any VMProtect/TenProtect/kernel-anti-cheat title (cf. WineHQ Bug 45083).

**Result:** the protector ran, ACE fully loaded, and the game reached the **login screen**.

### Phase 3 — The Anti-Cheat Port

With the protector cleared, the project ported the Linux **dw-proton** ACE patches to CrossOver's Wine 11.0:

- **17 `ntoskrnl.exe` backports**** — kernel routines ACE's driver calls
- **`KiUser*Dispatcher` int3 spoof** — defeats tpshell's dispatcher probe
- **`NtDelayExecution` via QPC** — high-resolution timing for ACE's checks

### Phase 4 — Graphics & Performance

Once the game launched, the work turned to making it *render well*:

- **DXMT + `-force-d3d11`** became the recommended path — thinner translation, ~50% less RAM than D3DMetal
- **GPTK4** (optional) improved the D3DMetal path further
- **MoltenVK 1.4.2** fixed the Vulkan black-screen-after-swapchain-recreation bug
- **DLSS via MetalFX** was made to work through DXMT's `nvngx.dll`

### Phase 5 — Productisation

The project split into two deliverables:

- **FineWine Patcher** — patches a licensed CrossOver 26.3 so Endfield runs
- **FineWine (standalone)** — a menu bar app with its own Wine runtime, no CrossOver required

---

## Key Technical Breakthroughs

### 1. The Two Rosetta 2 Fixes

The most significant contribution. Both are **general bugs** in how Rosetta 2 delivers CPU faults, not Endfield-specific hacks.

```c
/* Simplified: the NOP-skip fix in segv_handler */
case 0x1F:  /* 0F 1F — multi-byte NOP */
    /* Decode modrm + optional SIB + displacement, advance RIP */
    context->Rip += nop_length;
    break;
```

See [technical.md](../technical.md#2-the-novel-discoveries-rosetta-2-bug-fixes) for the full explanation.

### 2. The ACE Anti-Cheat Port

The dw-proton patches, ported to CrossOver's Wine:

| Patch | What it does |
|---|---|
| `ntoskrnl.exe` backports | 17 kernel routines ACE's driver expects |
| `KiUser*Dispatcher` int3 spoof | Defeats tpshell's debugger detection |
| `NtDelayExecution` QPC | High-resolution timing for ACE's checks |

See [technical.md](../technical.md#3-the-anti-cheat-port-from-linux-dw-proton).

### 3. The Surgical Module Swap

Instead of rebuilding all of CrossOver, the project swaps **only three modules**:

| Module | Location | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/` | Rosetta fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/` | 17 backported NT kernel functions |

The `LC_RPATH` fix for `cxcompatdb.so` was a critical detail — without it, D3DMetal silently fails and the game falls back to wined3d.

### 4. The Graphics Pipeline

**DXMT + `-force-d3d11`** won because:

1. Thinner translation layer (D3D11 → Metal almost 1:1)
2. GPTK4 synergy
3. Mod compatibility (EFMI's 3DMigoto wrapper chains cleanly)
4. Stable frame pacing
5. **~50% less RAM** than D3DMetal

---

## What Was Delivered

### FineWine Patcher

An app that patches a copy of your licensed **CrossOver 26.3** so Endfield's protection and ACE run on macOS as they do on Windows.

- **Supports:** Arknights: Endfield only
- **Requires:** CrossOver 26.3 (licensed), Rosetta 2
- **macOS:** 15 or newer
- **State:** The established way to play Endfield

**Quick start:**

1. Install CrossOver 26.3 and Rosetta 2
2. Download the newest FineWine Patcher from [releases](https://github.com/stoicswe/Endfield_FineWine/releases)
3. Choose **Automated Setup…** — it creates the patched copy, optionally installs GPTK4, creates the bottle, and starts the installer
4. Launch the game from the Gryphline launcher with **Launch with DirectX 11**

See [patcher-app/README.md](../../patcher-app/README.md) for details.

### FineWine (Standalone)

A menu bar app with its own Wine runtime. No CrossOver, no Rosetta 2.

- **Supports:** Many games — tested with Arknights: Endfield, Control Resonant, Zenless Zone Zero, Genshin Impact, Cities: Skylines II, and more
- **Requires:** Nothing but macOS 26+
- **State:** Beta

**Quick start:**

1. Download the newest FineWine zip from [releases](https://github.com/stoicswe/Endfield_FineWine/releases)
2. Move `FineWine.app` to `/Applications`
3. Choose **New Prefix**, then **Run Installer…**
4. Start the program from the prefix's list

See [finewine-app/README.md](../../finewine-app/README.md) for details.

---

## Performance

### Patched CrossOver (reference: M4 Pro, 24 GB)

| Metric | Value |
|---|---|
| **Max settings FPS** | **120 FPS** |
| **RAM usage** | ~8–12 GB |
| **Backend** | DXMT + `-force-d3d11` |
| **Upscaling** | TAAU / FSR3 (DLSS with the NGX fix) |

### Base M1–M4 (16 GB)

| Metric | Value |
|---|---|
| **Medium/Low FPS** | ~45–60 FPS |
| **Bottleneck** | CPU and RAM, not GPU |

### MacBook Air

Supported, but **16 GB+ recommended**. No fan means thermal throttling under sustained load — expect ~90 °C and frame rates that drop after several minutes.

See [performance.md](../performance.md) for the full breakdown.

---

## Timeline of Milestones

| Date | Milestone |
|---|---|
| **2026-07-14** | Research phase complete; failure signature captured |
| **2026-07-14** | Two Rosetta 2 fixes discovered; game reaches login screen |
| **2026-07-15** | Graphics renderer notes (DX11 vs Vulkan) |
| **2026-07-16** | `ntdll.so` rpath fix — D3DMetal engages correctly |
| **2026-09** | Verified on M4 Pro, M3, base M4 (16 GB) |
| **2026-10** | ACE-CORE regression fixed (new driver from a game update) |
| **2026-11** | FineWine standalone runtime development; ARM64 support |
| **2026-12** | Ongoing: HDR, Mac menus, notifications, KosmicKrisp, vkd3d-proton |

---

## Significance

### For Endfield Players

The game runs on Apple Silicon Macs at high frame rates, with a supported, documented path.

### For the Wider Community

The two Rosetta 2 fixes are **general bugs** that affect any VMProtect/TenProtect/kernel-anti-cheat title under CrossOver on Apple Silicon. They are worth reporting to CodeWeavers (WineHQ Bug 45083 is the reference).

### For macOS Gaming

The project demonstrates that the "impossible" — running a kernel-anti-cheat-protected Windows game on macOS — is achievable through careful compatibility work, in the same category as Valve's Proton on Linux.

---

## Scope & Ethics

> **Own the game.** This is compatibility work — no in-game advantage, no modified game logic, no DRM circumvention. Running a game in an unsupported configuration may violate its Terms of Service.
>
> Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple. The repository does not contain or redistribute CrossOver, Apple's Game Porting Toolkit, or any game.

Neither project bypasses anti-cheat: they change the Wine environment so that the game's own anti-cheat services run uninterrupted.

---

## Lessons Learned

1. **The failure signature matters more than the theory.** The research phase's biggest win was capturing the *actual* failure — a protector exception loop, not a kernel wall.

2. **General fixes beat specific hacks.** The two Rosetta 2 fixes solve a whole class of problems, not just Endfield.

3. **Surgical swaps beat full rebuilds.** Replacing three modules in a copy of CrossOver is far more maintainable than rebuilding the whole app.

4. **Graphics is downstream of launch.** The anti-cheat was the blocker; graphics tuning only mattered after the game ran.

5. **Memory is the limit on 16 GB Macs.** The game fits, but only just — and the memory-pressure freeze is a real failure mode.

---

## Related Documentation

### Project History

- [00 — Executive Summary (research phase)](00-EXECUTIVE-SUMMARY.md) — the pre-implementation plan
- [08 — Risks, unknowns, and contradictions](08-risks-unknowns-open-questions.md) — the risk register
- [09 — Implementation roadmap](09-implementation-roadmap.md) — the de-risking plan
- [10 — Milestone 1 results](10-milestone-1-results.md) — the actual failure signature
- [11 — Linux vs macOS comparison](11-linux-vs-macos-comparison.md) — why the dw-proton patches were necessary but not sufficient
- [12 — Stage 1 protector fault](12-stage1-protector-fault.md) — the critical path, solved
- [13 — The working solution](13-working-solution.md) — ✅ the full story

### Technical Reference

- [technical.md](../technical.md) — the architecture, the Rosetta fixes, the anti-cheat port
- [installation.md](../installation.md) — building and deploying the patched CrossOver
- [troubleshooting.md](../troubleshooting.md) — common failures and fixes
- [performance.md](../performance.md) — FPS targets, thermals, tuning
- [graphics-performance.md](../graphics-performance.md) — backends, GPTK4, Vulkan

### Subsystem Research

- [01 — ACE anti-cheat and Endfield](../project-information/01-ace-anticheat-and-endfield.md)
- [02 — dw-proton ACE patches](../project-information/02-dwproton-ace-patches.md)
- [03 — CrossOver Wine architecture](../project-information/03-crossover-wine-architecture.md)
- [04 — Building CrossOver Wine](../project-information/04-building-crossover-wine.md)
- [05 — Swapping into CrossOver](../project-information/05-swapping-into-crossover.md)
- [06 — Graphics and GPTK](../project-information/06-graphics-and-gptk.md)
- [07 — Rosetta and Windows spoofing](../project-information/07-rosetta-and-windows-spoofing.md)

### Components

- [patches/README.md](../../patches/README.md) — every patch and where it came from
- [scripts/README.md](../../scripts/README.md) — build, swap, bottle, launch, capture scripts
- [patcher-app/README.md](../../patcher-app/README.md) — the FineWine Patcher GUI
- [finewine-app/README.md](../../finew