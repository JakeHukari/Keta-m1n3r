<p align="center">
  <img src="keta-m1n3r-logo.png" alt="Keta-m1n3r Logo" width="160" />
</p>

<h1 align="center">Keta-m1n3r</h1>

<p align="center">
  An expansion fork of <strong>Ketamine</strong> — turning the classic passive-spy tool into a complete toolset for network/event inspection, live traffic interception, script extraction, and Studio asset exporting.
</p>

---

## Purpose

**Keta-m1n3r** builds on top of the original [Ketamine](https://github.com/InfernusScripts/Ketamine) script to provide cleaner and more capable in-game reverse-engineering and network inspection tooling for Luau environments.

---

## Quick Start

Loadstring:

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/JakeHukari/Keta-m1n3r/main/Keta-m1n3r.lua"))()
```

- Pages or features that require specific executor APIs (such as `hookmetamethod`, `decompile`, `writefile`/`makefolder`, or `getgc`) automatically adapt to your executor's capabilities.

---

## What's Different from Original Ketamine?

| Area | Original Ketamine | Keta-m1n3r |
| :--- | :--- | :--- |
| **Network & Event Spying** | Separate `Remote Spy`, `Event Spy`, and `HTTP Spy` pages with basic argument logging & hooking | **Unified Network & Event Inspector** — single DevTools-style tabbed workbench combining Remotes, Bindables, and HTTP, plus a toggleable **Workspace Auto-Logger** that records every observed call into timestamped `Remotes/`, `Events/`, and `HTTP/` folders |
| **Live Traffic Control** | Passive logging + basic outgoing argument hooks | **Edit & Resend** Lua payload editor, **Real-Time Intercept** (Hold / Edit / Forward / Drop), **Response & Latency** viewer, **Repeat / Burst Replay**, pause/reset controls, and a dedicated **Rules Manager** |
| **Asset Extraction** | Not included | **Dedicated Asset Explorer & Exporter** — browse by Types, Folders, or Items across `All`, `Workspace`, or `Storage` scopes, filter by datatype/class/attributes/tags, and export to **Roblox Studio `.rbxmx`** and **JSON** |
| **Script Scanner** | Keyword search & view single scripts | Adds **Bulk Script Exporter** to export either all scanned scripts or only keyword matches into `KetaM1n3r/Exports/<PlaceId>` |
| **UI / UX** | Original Ketamine theme & standard minimize | Modernized dark IDE theme, custom pickaxe branding (auto-cached logo), hover micro-interactions, and a **draggable quick-minimize floating pill** (`~` toggle) |
| **Stability** | Occasional connection/memory leaks | Major bug fixes, safer cleanup on close, and improved executor compatibility |

### Core Modules Included
- **Inspector** — Unified Remote Spy, Bindable/Event Spy, and HTTP Spy with Edit & Resend, Intercept, Response viewer, Repeat replay, Rules management, and a toggleable **Logger** that auto-saves every observed call into `KetaM1n3r/Logs/<PlaceId>/<YYYY-MM-DD_HH-MM-SS>/{Remotes,Events,HTTP}`.
- **Script Scanner** — Search client-accessible scripts by keyword, inspect decompiled source, and bulk-export scripts to disk.
- **Asset Export** — Scan, filter, and serialize game instances/models to `.rbxmx` (importable directly into Roblox Studio) or `.json`.
- **Memory Scanner** — Inspect in-memory tables/frameworks (automatically hidden on unsupported executors).
- **Home & Settings** — Changelogs and persistent UI/behavior settings.

---

## Credits & Original Author

**Keta-m1n3r** is a fork of **Ketamine**, originally created by **InfernusScripts**. All credit for the original architecture, UI foundation, and core spy tooling goes to her:

- **Original Author:** [InfernusScripts](https://github.com/InfernusScripts)
- **Original Repository:** [InfernusScripts/Ketamine](https://github.com/InfernusScripts/Ketamine)
- **Author's New GitHub Account:** [Its-Kawi](https://github.com/Its-Kawi)

Please be sure to check out and support her work on her new account at [https://github.com/Its-Kawi](https://github.com/Its-Kawi)!
