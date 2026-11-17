# Risks & Roadmap

> **Scope of this page.** This is the consolidated risk register and implementation roadmap for **Endfield_FineWine**, kept in the Project History section because it records *how the project was de-risked* — the gates that were set, the evidence that cleared (or failed) each one, and the risks that remain. It is not a setup guide; for that, start with [installation.md](installation.md).
>
> **Status as of November 2026.** The core project succeeded: Arknights: Endfield runs on Apple Silicon macOS through a patched CrossOver Wine. Several risks that once looked existential are closed; a smaller set remain open, mostly around ARM, anti-cheat kernel components, and the launcher.

---

## 1. How to read this page

The project was run as a sequence of **gates**: each milestone produced evidence that decided whether the next, more expensive milestone was worth starting. This page preserves that structure so a future contributor can see *why* a decision was made, not just what the current code does.

| Badge | Meaning |
|---|---|
| ✅ **Resolved** | The risk was eliminated, with evidence on real hardware. |
| 🔶 **Mitigated** | The risk still exists in principle, but a working mitigation is in place. |
| ⚠️ **Open** | Still unresolved; documented workaround or accepted limitation. |
| ❌ **Refuted** | The original concern turned out to be wrong. |
| ⏸️ **Deferred** | Deliberately skipped because a cheaper gate made it moot. |

Two conventions carried over from the research docs:

- **Confidence tags** — `[confidence: high/medium/low]` — appear where a claim rests on inference rather than measurement.
- **⚠️ macOS unknown** marks claims whose primary evidence is Linux/Proton and whose macOS behaviour was inferred.

---

## 2. The risk register

### 2.1 Ranked risks at project start

The original register ([08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md)) ranked risks by "most likely to kill the project first." The table below preserves that ranking and adds the outcome.

| # | Risk | Original assessment | Outcome | Evidence |
|---|---|---|---|---|
| **R1** | ACE runs a macOS check no user-space Wine patch can satisfy | **Existential.** CodeWeavers saw ACE force-quit Endfield after one launcher frame. | ✅ **Resolved** (twice) | Milestone 1 showed a fixable protector loop, not a force-quit. The Oct-2026 `ACE-CORE` regression was also fixed. See [§6.2](#62-the-ace-core-regression-oct-2026). |
| **R2** | The Linux fixes don't port to CrossOver's Wine | High. The int3 hack is `#ifdef __x86_64__`; CrossOver is moving to arm64. | 🔶 **Mitigated** | The DIY build is x86_64-under-Rosetta, so the guard is satisfied. Future-facing risk remains for native arm64. |
| **R3** | Build-toolchain unavailability (`cx-llvm`) | High. Without a compiler, nothing ships. | ✅ **Resolved** | Endfield is 64-bit only; a 64-bit-only Wine builds with stock clang + mingw-w64. See [04-building-crossover-wine.md](04-building-crossover-wine.md). |
| **R4** | Rosetta 2 timing / sync mismatch | Medium. ACE is timing-sensitive; QPC busy-wait was validated only on Linux. | 🔶 **Mitigated** | MSync is the default; the QPC patch is in the shipped modules. No timing-driven ACE failure observed in play. |
| **R5** | Code-signing / hardened runtime blocks swapped binaries | Medium. Surmountable but unproven end-to-end. | ✅ **Resolved** | Re-sealing only the outer bundle ad-hoc works; verified recipe in [05-swapping-into-crossover.md](05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2630--macos-270--m4). |
| **R6** | Graphics make the game unplayable even after launch | Low (downstream of "launch"). | ✅ **Resolved** | DXMT + `-force-d3d11` reaches ~120 FPS on the reference M4 Pro. See [performance.md](performance.md). |

### 2.2 Risk deep-dives

#### R1 — "ACE runs a check no user-space patch can satisfy"

This was the existential risk. The concern was that ACE would fingerprint the Rosetta environment (`VirtualApple` CPUID brand string, missing AVX-512, timing) and refuse to run, with no user-space lever available.

**What actually happened.** Milestone 1 captured the real failure on stock CrossOver: the game died *before ACE loaded*, inside `EndfieldBase.dll`'s VMProtect/TenProtect protector, in an exception-dispatch loop. That is a **user-space-fixable class** of problem, not a kernel wall. The risk was downgraded, then re-tested in October 2026 when ACE replaced `ACE-BASE.sys` with a hardened `ACE-CORE*.sys` driver. That round was also winnable — the check was a `DriverInit` return-address test, defeated by a Wine-side patch.

**Residual.** ACE can always add another check. The project's own risk register still lists this as the structural risk; the current position is "winnable so far, no evidence of a hard kernel wall."

#### R2 — "The Linux fixes don't port"

The load-bearing `int3` dispatcher spoof is guarded by `#ifdef __x86_64__`. A native arm64 CrossOver would compile it out entirely. The mitigation is architectural: the project targets an **x86_64 CrossOver base under Rosetta 2**, which is exactly the configuration where the guard is satisfied.

**Future-facing concern.** CodeWeavers is moving to native arm64 ahead of Apple removing Rosetta (~macOS 28, 2027). The ARM port ([19-arm-wine-11.21.md](19-arm-wine-11.21.md)) is the project's answer, and it is explicitly experimental.

#### R3 — "Build-toolchain unavailability"

The original recipes required CodeWeavers' patched `cx-llvm` to build `win32on64`. That bottle became unavailable (GabLeRoux issue #51). The resolution was to notice that **Endfield is 64-bit only** — `Endfield.exe` loads at `0x140000000`, all game DLLs are 64-bit — so a 64-bit-only Wine builds with the