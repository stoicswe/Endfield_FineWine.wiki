# Risks and Roadmap

> **What this page is.** The consolidated risk register and delivery roadmap for **Endfield_FineWine** — the risks identified before any code was written, how each one was retired, confirmed, or is still open, and the milestone plan that was actually followed. It sits in **Project History** because the value is in the record: which bets paid off, which assumptions were wrong, and what a future contributor should re-read before committing effort.
>
> The primary sources are [08 — Risks, unknowns, and contradictions](08-risks-unknowns-open-questions.md) (the pre-work register), [09 — Implementation roadmap](09-implementation-roadmap.md) (the plan of record), [00 — Executive Summary](00-EXECUTIVE-SUMMARY.md) (the go/no-go framework), and the implementation results in [10](10-milestone-1-results.md) and [13](13-working-solution.md). Where those documents disagree with what happened, **this page is the reconciled version**.

---

## Status legend

| Marker | Meaning |
|---|---|
| ✅ **Retired** | The risk was real, and it is now resolved with evidence on hardware. |
| 🔶 **Bounded** | The risk materialised but is contained: it costs something, it does not stop the project. |
| ⚠️ **Open** | Still unresolved, still material, and still worth a contributor's attention. |
| ❌ **Dead end** | Investigated and closed. Do not spend effort here again. |

---

## 1. The original risk register

Written during the research phase (2026-07), before a single line of Wine was patched. The ranking is "most likely to kill the project first".

| # | Risk | Why it could have ended the project | Status today |
|---|---|---|---|
| 1 | ACE runs a macOS check no user-space Wine patch can satisfy | If ACE categorically force-quits under Rosetta, no compatibility work helps | ✅ **Retired** (twice — see [§5.1](#51-the-ace-core-regression-oct-2026)) |
| 2 | The Linux fixes don't port to CrossOver's Wine | The load-bearing int3 hack is `#ifdef __x86_64__`; CrossOver is moving to native arm64 | 🔶 **Bounded** — works today, future-facing |
| 3 | Build-toolchain unavailability | `win32on64` needs CodeWeavers' patched clang, which is no longer distributed | ✅ **Retired** — a 64-bit-only build needs no custom compiler |
| 4 | Rosetta 2 timing / sync mismatch | ACE is timing-sensitive; QPC busy-waits were only validated on Linux x86_64 | 🔶 **Bounded** — MSync + QPC patch hold; still a tuning surface |
| 5 | Code-signing / hardened runtime / library validation | A swapped or re-signed Wine may refuse to load on current macOS | ✅ **Retired** — re-seal the outer bundle ad-hoc |
| 6 | Graphics (lowest — downstream of "launch") | Even past ACE, the game may be unplayable | ✅ **Retired** — DXMT + `-force-d3d11`, or Vulkan via patched MoltenVK |

### 1.1 Risk 1 — the existential one

The fear was concrete: CodeWeavers' own compatibility test showed the Gryphlink launcher rendering **a single ~1 ms frame and then the app being force-quit** by ACE. If that was categorical, nothing in user space could fix it.

**What actually happened.** [Milestone 1](10-milestone-1-results.md) captured the real failure, and it was *not* a force-quit and *not* a missing kernel function. It was an **exception-dispatch loop inside `EndfieldBase.dll`'s VMProtect/TenProtect protector** — repeated execute-`c0000005` at a constant address `0x6CD268`, colliding unwind, stack overflow — *before ACE ever loaded*. That is a user-space-fixable class of problem.

The root cause turned out to be almost anticlimactic: **Rosetta 2 raises an illegal-instruction fault on a plain multi-byte NOP** (`0F 1F`), which VMProtect emits by the hundred thousand. CrossOver's `handle_cet_nop` already skipped CET-space `0F 1E` NOPs for exactly this reason, but had no `0F 1F` case. Adding one cleared stage 1 entirely. See [12 — Stage 1: the protector fault](12-stage1-protector-fault.md).

> **Lesson that generalises:** the risk register said "ACE may be a wall". The measurement said "the protector is a NOP-handling gap". Those are different projects. **Capture the real failure before believing the risk ranking.**

### 1.2 Risk 2 — the architecture trap

The dw-proton int3 dispatcher spoof is guarded by `#ifdef __x86_64__`. It compiles into an x86_64 Wine under Rosetta 2 and vanishes in a native arm64 build. CrossOver is moving to native arm64 ahead of Apple removing Rosetta (~macOS 28, 2027).

**Mitigation that worked:** the DIY build is deliberately **64-bit-only x86_64**, built with the standard toolchain. That is exactly the configuration where the guard is satisfied. See [04 — Building CrossOver's Wine](04-building-crossover-wine.md).

**What remains:** this is a *future-facing* risk, not a solved one. It is now tracked as part of the Rosetta sunset in [§6.2](#62-the-rosetta-2-sunset).

### 1.3 Risk 3 — the toolchain blocker that dissolved

The plan assumed `win32on64` was mandatory, which needs CodeWeavers' patched clang/LLVM — and the `gcenx/wine/cx-llvm` bottle had disappeared.

**The observation that retired it:** Arknights: Endfield is **64-bit only**. `Endfield.exe` loads at `0x140000000`; every game DLL is 64-bit. `win32on64` exists only to run 32-bit guest code. A 64-bit-only Wine builds with Apple/Homebrew clang plus `mingw-w64`, no custom compiler.

> **Lesson:** verify the requirement before solving it. The project nearly spent days rebuilding LLVM for a capability it did not need.

### 1.4 Risk 4 — timing under translation

ACE performs timing checks; the `NtDelayExecution` QPC patch and MSync were validated only on Linux x86_64. Under Rosetta the timing could diverge enough to fail.

**Status:** bounded. The QPC patch is portable C and works. MSync is now the default for new prefixes and is **23× faster** than server round-trips for mutexes ([22 — Performance](22-performance.md)). No ACE timing failure has been observed on the reference hardware.

### 1.5 Risk 5 — code signing

**Retired with a verified recipe.** The working approach is to re-seal **only the outer bundle** ad-hoc, keeping CodeWeavers' nested signatures:

```bash
xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
xattr -rd  com.apple.FinderInfo  CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app
codesign --verify --deep --strict CrossOver_Endfield_Patch.app   # must pass before first launch
```

Stripping the seal instead of re-sealing works only while the copy carries no `com.apple.provenance` xattr; once it does, every binary inside is `SIGKILL`ed. Full detail, including why `--deep` is the wrong tool here: [05 — Swapping into CrossOver](05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2630--macos-270--m4).

### 1.6 Risk 6 — graphics

**Retired in practice.** The recommended configuration is **DXMT + `-force-d3d11`**, which reaches ~120 FPS on Max settings on an M4 Pro. Vulkan also works through the patched MoltenVK the Patcher bundles. See [graphics-performance.md](../graphics-performance.md).

---

## 2. Contradictions that had to be resolved first

The research phase surfaced six places where sources disagreed. Each was resolved before it could mislead the implementation.

| # | Contradiction | Resolution |
|---|---|---|
| 1 | How (or whether) dw-proton hides Wine from ACE | **Resolved.** dw-proton's only detection-evasion patch was a wintrust signature bypass, since **removed**, and macOS-irrelevant anyway (it targets `winex11.drv`, not `winemac.drv`). dw-proton does no `wine_get_version` hiding. Export hiding is a *try-it* lever, not a known requirement. |
| 2 | Is `ntoskrnl.exe` actually the Endfield blocker? | **Resolved by milestone 1.** The first blocker is the protector loop; the `ntoskrnl` surface is stage 2 and is only reached after stage 1 clears. |
| 3 | "D3DMetal is the only D3D12 path" | **Refuted.** `vkd3d 1.18` also does D3D12 → Vulkan → MoltenVK. D3DMetal is only the *direct* path. |
| 4 | "ACE tolerates Wine via a