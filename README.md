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

> **Note:** If your build includes a specific 60-module in-game pack or client suite, list the categories here (e.g., *HUD & Overlays, PvP/Combat, Movement, Render/FPS, Utility, World*) so users can see every toggleable module at a glance.

---

## Free vs. Pro Comparison

| Feature | LowCore Free | LowCore
