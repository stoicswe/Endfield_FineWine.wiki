# Spoofing & Detection

> **Engineering Reference** · Endfield_FineWine
>
> How the patched CrossOver environment presents itself to Arknights: Endfield's protection stack — what the game and its anti-cheat can observe, what this project changes about those observations, and what it deliberately leaves alone.

---

## 1. Scope

This page documents the **detection surface** that Arknights: Endfield's protection layers probe, and the **environment-presentation changes** Endfield_FineWine makes so those probes complete the way they do on Windows.

It is the engineering companion to:

- [Technical Architecture](technical.md) — the full solution overview
- [Rosetta 2 & Windows Spoofing](project-information/07-rosetta-and-windows-spoofing.md) — the original research pass
- [The dw-proton ACE patches](project-information/02-dwproton-ace-patches.md) — patch-level inventory
- [The ACE-CORE regression](project-information/14-ace-core-regression.md) — the late-2026 driver generation
- [CrossOver ARM on Wine 11.21](project-information/19-arm-wine-11.21.md) — the ARM64 variant

> [!IMPORTANT]
> **This is not anti-cheat bypass.** The project does not disable, patch out, or defeat ACE. It adjusts the Wine/CrossOver/Rosetta environment so that ACE's *own* initialisation and verification logic runs to completion, exactly as it would on a Windows machine. The distinction matters legally and ethically — see [§9](#9-scope-ethics-and-licensing).

---

## 2. What "spoofing" means here

Three different kinds of change get lumped under "spoofing" in this project. They have different mechanisms, different risk profiles, and different failure modes.

| Category | What it does | Examples | Where it lives |
|---|---|---|---|
| **Environment presentation** | Makes a probe return the value a Windows machine would return | OS build number, CPUID hypervisor bit, CPU brand string, graphics adapter vendor ID | Bottle config, `ntdll.dll` byte patches, `xtajit64.dll` literal patch |
| **API-surface completion** | Supplies the kernel/user exports ACE calls, which stock Wine leaves unimplemented or stubbed | `ntoskrnl.exe` backports, `KiUser*Dispatcher` stubs, `lsass.exe` | `patches/` → swapped Wine modules |
| **Exception-semantics fidelity** | Makes a CPU fault arrive with the same exception code Windows would deliver | `0F 1F` NOP skip, `mov cr3` → `EXCEPTION_PRIV_INSTRUCTION` | `dlls/ntdll/unix/signal_x86_64.c` |

Only the first category is "spoofing" in the narrow sense. The second and third are compatibility work — the same category as Valve's Proton on Linux. All three are necessary; none is sufficient on its own.

---

## 3. The detection surface

### 3.1 The layer model

Endfield's protection stack probes the environment in three stages, in order. A failure at any stage stops the game before the next one runs.

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, x86_64)"] --> Prot["Stage 1 — tpshell<br/>