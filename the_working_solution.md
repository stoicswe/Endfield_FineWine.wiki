# The Working Solution

> **Status: ✅ Working.** On 2026-07-14, **Arknights: Endfield** ran on Apple Silicon macOS under a custom-patched CrossOver Wine — past the VMProtect/TenProtect protector, past the **ACE (Anti-Cheat Expert)** anti-cheat, rendering through Apple's **D3DMetal**, to the login screen. CodeWeavers rated the game *"Installs, Will Not Run"*; the community consensus was that it could not work. It works.

This page explains **what the solution is, why it works, and how to reproduce it**. It is the "how it works" companion to the hands-on [Installation & Setup](installation) guide. For the full engineering history — the dead ends, the experiments, and the reasoning — see [12 — Stage 1: the protector fault](12-stage1-protector-fault) and [10 — Milestone 1 results](10-milestone-1-results).

---

## At a Glance

| | |
|---|---|
| **Game** | Arknights: Endfield (Unity **IL2CPP**, 64-bit only) |
| **Host** | Apple Silicon Mac, macOS 15+ (tested on macOS 26.5 and 27.0) |
| **Base** | CrossOver **26.3** (Wine 11.0), x86_64 under Rosetta 2 |
| **Approach** | Build a minimal 64-bit Wine with 8 patches, swap **3 modules** into a copy of CrossOver |
| **Result** | Protector passes, ACE passes, Unity initialises, D3DMetal renders, login screen reached |
| **Residual** | One non-fatal ACE thread abort on `ntoskrnl.exe.PsGetProcessExitStatus` |

> [!NOTE]
> The engine is **Unity IL2CPP**, not Unreal Engine 5. Early research documents said UE5; the runtime modules (`unityplayer.dll`, `GameAssembly.dll`, `Player.log` reporting `2021.3.34f5`) settled it.

---

## What "Working" Means

### Confirmed working

- ✅ **VMProtect / TenProtect "tpshell" protector** (`EndfieldBase.dll`) — the layer that killed the game before ACE even loaded.
- ✅ **ACE anti-cheat fully passes** — `ACE-Base64.dll`, `ACE-Service64.exe`, and the kernel driver `ACE-BASE.sys` (registering `\Device\ACE-BASE`). No more **"driver error 13"**.
- ✅ **Unity engine loads and initialises** — `unityplayer.dll` and `GameAssembly.dll`.
- ✅ **Graphics via Apple D3DMetal** — the log shows `using d3dmetal as the graphics backend`.
- ✅ **Login screen renders** — the game is playable to the point of account login.

### Known residual

- ⚠️ One ACE thread aborts on `ntoskrnl.exe.PsGetProcessExitStatus`. dw-proton's maintainer noted this abort *"isn't really related"* to the blocker, and it is not in the em-backports set. The game reaches login regardless. A trivial stub is a clean follow-up.

> [!IMPORTANT]
> This page describes the **x64 (Rosetta 2) solution**. The native ARM64 variant is a separate, still-experimental effort — see [19 — CrossOver ARM on Wine 11.21](19-arm-wine-11.21). The ACE-CORE driver regression of October 2026 is documented in [14 — The ACE-CORE regression](14-ace-core-regression).

---

## Why It Was Considered Impossible

Endfield was blocked by **three independent layers**, each of which had to be cleared in order:

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor<br/>(VMProtect / TenProtect)"]
    Armor -->|"0F 1F multi-byte NOPs"| Fix1["Rosetta Fix 1:<br/>decode & skip NOP faults"]
    Fix1 --> ACE["ACE Anti-Cheat<br/>(ACE-BASE.sys)"]
    ACE -->|"mov cr3 privileged probe"| Fix2["Rosetta Fix 2:<br/>deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|"KiUser*Dispatcher hooking"| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|"Kernel routines"| Ntoskrnl["ntoskrnl.exe<br/>17 backported functions"]
    ACE -->|"Timing checks"| QPC["ntdll.so<br/>NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["D3DMetal / DXMT<br/>(D3D11 → Metal)"]
    DXMT --> Metal["Apple Silicon GPU (Metal)"]
```

| Layer | What it does | Why stock CrossOver fails |
|---|---|---|
| **1. Protector** | VMProtect/TenProtect anti-tamper in `EndfieldBase.dll`, runs *before* ACE | Rosetta 2 faults on plain NOPs the protector emits by the hundred-thousand → collided-unwind loop → stack overflow |
| **2. Anti-cheat** | ACE user-mode + kernel driver, probes the environment and calls `ntoskrnl.exe` | Wine leaves kernel exports unimplemented; Rosetta mis-reports a privileged instruction ACE uses as an anti-VM probe |
| **3. Graphics** | Unity renderer → DirectX → Metal | DX12 white-screens under CrossOver; DX11 works once the game is told to use it |

The solution clears all three. Layers 1 and 2 are the novel work; layer 3 is configuration.

---

## The Two Rosetta 2 Discoveries

Both fixes live in `dlls/ntdll/unix/signal_x86_64.c` — Wine's x86_64 Unix signal handler — alongside CrossOver's existing `handle_cet_nop` / `emulate_xgetbv` hacks. They fix bugs in **how Apple's Rosetta 2 translates and raises CPU exceptions** for x86_64 instructions on ARM64 hardware.

### Discovery 1 — Rosetta faults on a plain NOP

**The problem.** VMProtect emits multi