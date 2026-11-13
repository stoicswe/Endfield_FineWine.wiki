# Milestone 1 Results — The Actual Failure Signature

> **Project History · Research-phase archive.** This page records the single most important
> observation the whole project was gated on: the *real* failure signature of **Arknights: Endfield**
> on stock CrossOver, captured on physical hardware before any patches existed. It supersedes the
> "unknown failure signature" caveat in the earlier planning docs.
>
> **Status: Milestone 1 DONE** (captured 2026-07-14). The root cause was later pinned down to a
> Rosetta 2 NOP-handling bug and fixed — see [stage1_protector_fault](stage1_protector_fault) and
> [working_solution](working_solution). This page is kept as the record of *how the investigation
> started*.

---

## Summary

Milestone 1 answered one question: **when Endfield fails to launch on stock CrossOver, what actually
happens?** The answer reshaped the entire roadmap.

The blocker is a **protector (anti-tamper) exception-handling loop** inside `EndfieldBase.dll`
(Tencent's VMProtect/TenProtect "tpshell" runtime). It is:

- **NOT** a kernel-driver wall,
- **NOT** a missing `ntoskrnl.exe` function abort,
- and it happens **before ACE anti-cheat ever loads**.

Because the failure is an exception-dispatch problem in user space, it belongs to the **same problem
class the dw-proton project fixes on Linux** — a *user-space-fixable* class. This evidence
**downgraded the project's existential risk** (a categorical, unfixable ACE force-quit).

---

## Test Environment

| | |
|---|---|
| **Hardware** | Apple **M3**, macOS **26.5.2** (arm64) |
| **CrossOver