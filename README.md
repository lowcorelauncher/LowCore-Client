# LowCore Client

An ultra-lightweight, bloat-free Minecraft launcher and Fabric optimization client built for low-end PCs, laptops, and competitive play. Built natively in Python + PyQt6, LowCore launches fast, keeps memory usage minimal, and gives you full control over your setups with zero telemetry and no ads.

- **Ultra-low footprint:** ~0.5 MB RAM at idle, 15–20 MB while running, under 0.5s cold startup, 100 MB install size, and 0 background processes after launch
- **Isolated instances:** Each setup keeps its own game version, Fabric loader, mods, shaders, resource packs, and JVM settings
- **Built-in Content Browser:** Search and install mods, shaders, and resource packs from **Modrinth** and **CurseForge** in one click with automatic dependency resolution
- **Multiple UI themes:** Instant palette switching across standard dark minimalist themes (**Obsidian**, **Emerald**, **Nord**, **AMOLED**, **Crimson**) plus Live RGB and Pro themes
- **Flexible accounts:** Sign in with your **Microsoft** account or switch to a local **Offline** profile without leaving the launcher
- **Open source & verified:** 100% open source on GitHub with a 0/62 VirusTotal score
- **Cross-platform:** Available for **Windows (64-bit)** and **Linux (x64)**

**Website:** https://lowcoremc.com
<img width="1657" height="948" alt="image" src="https://github.com/user-attachments/assets/a06b9407-7699-47b0-a70b-6744202b8241" />

---

## Performance & Footprint

| Metric | LowCore Client |
| --- | --- |
| **Latest Version** | `v1.3.4.0` |
| **Tech Stack** | Native Python + PyQt6 |
| **Cold Startup** | < 0.5 seconds |
| **RAM at Idle** | ~0.5 MB |
| **RAM While Running** | 15–20 MB |
| **Install Footprint** | ~100 MB |
| **Background Processes** | 0 after game launch |

---

## Features & Modules

### Core Launcher & Optimization Stack
- **One-Click Performance Mods:** Built-in discovery and dependency resolution for essential Fabric optimization mods including **Sodium** (rendering), **Lithium** (game logic), **Iris** (shaders), and **FerriteCore** (memory reduction).
- **Manual JVM & Memory Controls:** Fine-tune RAM allocation, garbage collection (GC) flags, and Java arguments per isolated instance.
- **Standard Discord Rich Presence:** Displays active session status while playing.

### Competitive & LowCore Pro Modules
- **Totem & Crystal HUDs + LC1 Codes:** Specialized HUD overlays and quick-config codes tailored for competitive and Crystal PvP play.
- **Hardware Auto-Tune & Pro Kits:** Automatic RAM, garbage collection, and CPU thread tuning matched to your PC's hardware.
- **1-Click Server Quick-Launch:** Jump directly into servers from the launcher.
- **Interactive 3D Minecraft Villages:** Interactive 3D village environments inside the launcher.
- **5 Live RGB & 3 Pro Themes:** Expanded animated and custom interface palettes.
- **Custom Discord Status, Spotify RPC & Horizon:** Set custom Discord statuses, show live Spotify tracks with a vinyl card, and launch **Horizon** (Rust).

---

## Free vs. Pro Comparison

| Feature | LowCore Free | LowCore Pro |
| --- | --- | --- |
| **Isolated Instances & Fabric Loader** | Included | Included |
| **Modrinth & CurseForge Browser** | Included | Included |
| **One-Click Performance Mods (Sodium, Lithium, Iris)** | Included | Included |
| **Manual JVM & RAM Controls** | Included | Included |
| **Standard Dark Themes (Obsidian, Emerald, Nord, AMOLED, Crimson)** | Included | Included |
| **Microsoft & Offline Accounts** | Included | Included |
| **Standard Discord Rich Presence** | Included | Included |
| **Totem & Crystal HUDs + LC1 Codes** | — | Included |
| **Hardware Auto-Tune & Pro Kits** | — | Included |
| **1-Click Server Quick-Launch** | — | Included |
| **Interactive 3D Minecraft Villages** | — | Included |
| **5 Live RGB & 3 Pro Themes** | — | Included |
| **Custom Discord Status, Spotify RPC & Horizon** | — | Included |

---

## Code signing policy

Free code signing on Windows is provided by [SignPath.io](https://signpath.io/), using a certificate by [SignPath Foundation](https://signpath.org/).

### Roles and Responsibilities
* **Project Maintainers / Approvers:** `@lowcorelauncher`
* **Build & Signing Pipeline:** Official Windows release installers are built and submitted for signing exclusively via GitHub Actions workflows in this repository.

### Privacy & Security Policy
* LowCore Client collects zero telemetry and will not transfer any information to other networked systems unless specifically requested by the user or the person installing or operating it (such as Microsoft authentication, server connections, or Modrinth/CurseForge content downloads).
* All official Windows binaries are compiled directly from public source code in this repository using Nuitka and Inno Setup, and signed automatically via SignPath.
