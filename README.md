#  Kage Launcher

**A modern, minimalist, and fully customizable Minecraft launcher.**

Kage Launcher is much more than an ordinary game launcher. Built on Electron with a stunning interface and Content Hub integration, it reinvents the Minecraft experience.

![Version](https://img.shields.io/badge/version-1.2.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Electron](https://img.shields.io/badge/electron-28+-purple)

---

## ✨ Why Kage?

Most launchers lock you into a limited interface. Kage does the opposite: **everything is under your control.**

- 🧩 **4 Mod Loader Support** — Fabric, Quilt, Forge, and NeoForge, seamless installation
- 📦 **Content Hub** — Install mods, shaders, resource packs, and modpacks from Modrinth and CurseForge
- 🎭 **Smart Profile Management** — Separate Java, RAM, and mod settings for each profile
- 🎬 **Pixel Landscape** — Code-generated silhouette backgrounds unique to each profile
- 👤 **Multi-Account** — Offline and Microsoft accounts side by side

---

## 🚀 Key Features

### 🎮 Comprehensive Mod Loader Support
Fabric, Quilt, Forge, and NeoForge — all via official APIs, with no silent fallback to vanilla. If a loader can't be installed, the reason is clearly stated; version lists are correctly marked (stable/beta/recommended).

- **Fabric/Quilt** — Fast installation via the Meta API
- **Forge 1.7.2+** — Official installer run headlessly
- **NeoForge** — Legacy 1.20.1 + new 1.20.2+ schema support
- **Accurate version lists** — Recommended/latest marked, stable by default
- **Argument engine** — Handles variables like `${library_directory}`, `${classpath_separator}`

### 📦 Content Hub — Modrinth × CurseForge
- Mods, shaders, and resource packs **compatible** with your profile are automatically filtered
- Required dependencies are installed recursively
- Modpacks install by creating a new profile
- SHA1 verification, `.part` files, zip-slip protection
- CurseForge API key entered from Settings

### 👤 Multi-Account Management
Offline and Microsoft accounts side by side. A **fixed, symmetric pixel avatar** is generated from each username.

### 🎬 Pixel Landscape Engine
A 6-layer, Bayer-dithered silhouette landscape generated from `hash(profileId)` for each profile. Character changes with the loader — Fabric forest, Forge mountainous terrain…

### 🌍 Multi-Language
Turkish, English, Spanish — full interface included.

---

## 🛠️ Technical Details

- **Electron 28+** — Modern, secure, IPC-based architecture
- **Vanilla JS** — No framework, no build step, runs directly
- **Canvas 2D** — Pixel landscape generation
- **Context Isolation** — Secure bridge via `preload.js`, `nodeIntegration` disabled

## Kage is open source and open to community contributions. Bug reports, feature suggestions, or pull requests — all are valuable.
