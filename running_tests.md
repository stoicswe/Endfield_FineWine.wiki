# Endfield_FineWine Development Documentation

> **Endfield_FineWine** – A custom‑patched CrossOver Wine build that enables **Arknights: Endfield** to run on Apple Silicon macOS.  
> This document is the single source of truth for developers, contributors, and maintainers. It covers everything from environment setup to CI/CD, code review, and release processes.

---  

## Table of Contents

1. [Overview](#overview)  
2. [Prerequisites & Environment Setup](#overview)  
   1. [System Requirements](#system-requirements)  
   2. [Homebrew & Packages](#homebrew-packages)  
   3. [CrossOver & Wine Versions](#crossover-wine-versions)  
   4. [Rosetta 2 & ARM64 Considerations](#rosetta-arm64)  
5. [Coding Standards & Guidelines](#coding-standards)  
6. [Project Architecture & Architecture Overview](#project-architecture)  
   1. [High‑Level Architecture](#high-level-architecture)  
   2. [Bundle Layout & File Layout](#bundle-layout)  
   3. [Core Modules & Patches](#core-modules)  
7. [Build System & Dependencies](#build-system)  
   1. [Toolchain & Compiler](#toolchain)  
   2. [Wine Build Scripts](#wine-scripts)  
   3. [CrossOver Swap & Signing](#crossover-swap)  
8. [Development Workflow](#development-workflow)  
9. [Testing Procedures](#testing)  
10. [CI/CD Pipeline](#ci-cd)  
11. [Contribution Guidelines](#contributions)  
12. [Debugging & Troubleshooting](#debugging)  
13. [Build & Release Process](#build-release)  
14. [Code Review Procedures](#code-review)  
15. [Links to Development Tools](#tools)  
16. [Appendices](#appendices)  

---  

## 1. Overview

Endfield_FineWine is a **compatibility layer** that enables **Arknights: Endfield** (a Unity IL2CPP game) to run on **Apple Silicon macOS** through a **custom‑patched CrossOver Wine** build.  

Key goals:  

- **Launch** the game past the VMProtect/TenProtect protector and the ACE anti‑cheat.  
- **Render** via Apple’s **D3DMetal** (DXMT) or **Vulkan** (MoltenVK) without native kernel drivers.  
- **Maintain** a reproducible, auditable build pipeline that can be rebuilt on any macOS 15+ Apple Silicon machine.  

The repository contains:

- **Patched Wine source** (x86_64 under Rosetta 2).  
- **CrossOver‑swap scripts** that inject the patched modules into a copy of `CrossOver.app`.  
- **Automation scripts** (`scripts/…`) for building, swapping, signing, and testing.  
- **CI pipelines** that verify builds on macOS 15+ and on Apple Silicon.  

---  

## 2. Prerequisites & Environment Setup

### 2.1 System Requirements

| Requirement | Minimum | Recommended |
|-------------|---------|-------------|
| macOS | 15 (Sequoia) | 15.5+ (Sequoia) |
| CPU | Apple Silicon (M1/M2/M3/M4) | Apple Silicon (M4 Pro) |
| RAM | 16 GB | 24 GB+ |
| Disk | 10 GB free | 20 GB+ (build artefacts) |
| GPU | Apple GPU with Metal support (Metal 3/4) | Apple M4 Pro / M4 Max |
| Rosetta 2 | **Required** (x86_64 → arm64) | Installed via `softwareupdate --install-rosetta` |
| SIP | **Enabled** (no `csrutil disable`) – SIP protects the bundle seal. | Enabled |

> **Note:** The project **does not** support Intel‑based macOS. Only Apple‑silicon (ARM64) is supported.

### 2.2 Homebrew & Packages

```bash

# Install Homebrew (if not present)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Core development tools

brew install \
    git \
    python@3.11 \
    ninja \
    cmake \
    meson \
    ninja \
    bison \
    flex \
    mingw-w64 \
    pkg-config \
    gnutls \
    freetype \
    sdl2 \
    clang \
    llvm \
    gcc \
    make \
    cmake \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
    ninja \
