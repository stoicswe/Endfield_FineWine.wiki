# Endfield_FineWine — Development Documentation

> **Audience:** contributors and maintainers. For end-user setup, see [`README.md`](README.md), [`docs/installation.md`](docs/installation.md), and [`docs/troubleshooting.md`](docs/troubleshooting.md).
>
> **Project status:** ✅ working. Arknights: Endfield runs on Apple Silicon macOS through a custom-patched CrossOver Wine — past VMProtect/TenProtect, past the ACE anti-cheat, rendering via D3DMetal/DXMT.
>
> **Scope & ethics reminder:** this is *compatibility* work (same category as Valve's Proton). No in-game advantage, no modified game logic, no DRM circumvention, no anti-cheat bypass. You bring your own licensed copies of CrossOver, the game, and (optionally) Apple's GPTK. See [LICENSE](LICENSE).

---

## Table of contents

1. [Development environment setup](#1-development-environment-setup)
2. [Project structure & architecture](#2-project-structure--architecture)
3. [Coding standards & guidelines](#3-coding-standards--guidelines)
4. [Build process](#4-build-process)
5. [Testing procedures](#5-testing-procedures)
6. [CI/CD pipeline](#6-cicd-pipeline)
7. [Debugging & troubleshooting](#7-debugging--troubleshooting)
8. [Release process](#8-release-process)
9. [Contribution & code review guidelines](#9-contribution--code-review-guidelines)
10. [Development tools & references](#10-development-tools--references)

---

## 1. Development environment setup

### 1.1 Hardware & OS requirements

| Requirement | Value | Notes |
|---|---|---|
| **Mac** | Apple Silicon (M-series) | Intel is **not** supported |
| **macOS** | 15 (Sequoia) or newer | Tested on macOS 27.0 / 26.5 |
| **Rosetta 2** | Required | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed | The swapped modules must match its Wine 11.0 ABI |
| **Xcode CLT** | `xcode-select --install` | Compiler toolchain |
| **Homebrew** | [brew.sh](https://brew.sh) | Build dependencies |
| **Disk**