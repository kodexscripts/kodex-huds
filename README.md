<div align="center">

# KODEX AdvanceHUD

**Premium Multi-Class RP & PvP HUD for FiveM**

[![Buy on Tebex](https://img.shields.io/badge/BUY_NOW-TEBEX-2857C8?style=for-the-badge)](https://kodex-scripts.tebex.store/package/7920791)
[![Showcase](https://img.shields.io/badge/WATCH-SHOWCASE-222222?style=for-the-badge&logo=youtube)](https://www.youtube.com/watch?v=tyf4ok2xOPg)
[![Discord](https://img.shields.io/badge/DISCORD-SUPPORT-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/kGCtQWa5EM)

[![Version](https://img.shields.io/badge/VERSION-1.3.2-2857C8?style=flat-square)](https://kodex-scripts.tebex.store/package/7920791)
![Frameworks](https://img.shields.io/badge/ESX%20%7C%20QBCore%20%7C%20Qbox%20%7C%20Standalone-191A1B?style=flat-square)
![Locales](https://img.shields.io/badge/8-LANGUAGES-2857C8?style=flat-square)
![Asset Escrow](https://img.shields.io/badge/Cfx.re-ASSET_ESCROW-191A1B?style=flat-square)

[![KODEX HUD product showcase](https://dunb17ur4ymx4.cloudfront.net/packages/images/a195ec604d639b4d1f77eb0e2d9f85606b006ad1.png)](https://kodex-scripts.tebex.store/package/7920791)

[Features](#key-features) • [Gallery](#product-gallery) • [Requirements](#requirements) • [Installation](#quick-installation) • [Documentation](#documentation) • [Support](#purchase--support)

</div>

---

## Built for Roleplay. Ready for PvP.

One customizable HUD suite for everyday roleplay, competitive combat and every major vehicle class. AdvanceHUD brings the KODEX premium dark glass interface, live previews, responsive layouts and configurable server branding together in a single resource.

| **12** Player vitals styles | **12** Player info layouts | **12** Vehicle clusters | **3** Weapon HUD styles |
| :---: | :---: | :---: | :---: |
| Row / column layouts | Character identity & jobs | Multi-class telemetry | Ammo & reload feedback |

## Key features

| Module | Included features |
| :--- | :--- |
| **Settings** | Glassmorphic live-preview menu, module search, configurable logo, custom controls and colors |
| **Player HUD** | 12 vitals designs, per-metric visibility rules, row/column layouts, stamina and oxygen auto-hide |
| **Identity HUD** | 12 layouts, character portrait, server branding, job/gang tags, duty, cash, bank and black money |
| **Voice & radio** | Speaking indicator, proximity range, radio channel badge and adapter support |
| **Navigation** | Rectangular radar, postal lookup, Minimal and Compact Glass Pill compass |
| **Layout editor** | Drag, resize, snap, visibility, individual locks, opacity, undo/redo; 16:9, 21:9 and 32:9 |
| **Profiles** | Character preferences, server defaults and admin locks |
| **Vehicle controls** | F6 doors, windows, seats, seatbelt, cruise, indicators, anchor, roof and landing gear via OneSync |
| **Multi-job** | ESX F7 dual-job switching, active duty and configurable exclusive jobs |
| **Performance** | Idle-optimized design, cached pause state and HUD recovery controls |

### Dedicated PvP Mode

- Tactical health and armor display with damage trail and low-health feedback.
- Live K/D, streak counter, gang tag and kill feed.
- Three crosshair styles: Plus, Dot and Star Dot, with custom colors.
- Eight theme presets and custom theme color.
- Five-stage kill confirmation banner with optional sounds.
- Competitive weapon HUD with fire mode, ammunition, low-ammo and reload states.
- Arena/redzone context integration.
- Switch back to your roleplay HUD when PvP is disabled.

### 12 multi-class vehicle clusters

| Class | Styles |
| :--- | :--- |
| Car & motorcycle | Tactile Digital, LCD Arc, Twin Analog, Minimalist, Sweep + Needle, Concentric Rails |
| Bicycle | Aero Sprint, Arc Ride |
| Boat | Nautica Helm, Hydrofoil Ribbon |
| Aircraft | Aero Wing |
| Train | Metro Line |

Vehicle telemetry includes class-specific indicators, EV battery/regen, boat anchor and depth, aircraft altitude and attitude, and train station information where applicable.

## Product gallery

<p align="center">
  <img width="100%" src="https://dunb17ur4ymx4.cloudfront.net/packages/images/9bc4c909c7fdeaf32a1e1b5e7044028c97bdf2d0.png" alt="AdvanceHUD showcase preview 1" />
  <img width="49%" src="https://dunb17ur4ymx4.cloudfront.net/packages/images/d82c6cf0b40203893037b88dde0df4744fc23d49.png" alt="AdvanceHUD showcase preview 2" />
  <img width="49%" src="https://dunb17ur4ymx4.cloudfront.net/packages/images/a46fd0fb75ebc117366f78648d94c266eeb8aaf9.png" alt="AdvanceHUD showcase preview 3" />
</p>

[View full gallery on Tebex](https://kodex-scripts.tebex.store/package/7920791) · [Watch official video](https://www.youtube.com/watch?v=tyf4ok2xOPg)

## Requirements

- FXServer artifact **7290+**, OneSync enabled.
- `ox_lib` and `oxmysql`.
- ESX Legacy, QBCore, Qbox or Standalone.
- Eight included locales: English, Spanish, French, German, Portuguese, Turkish, Arabic and Simplified Chinese.

## Quick installation

1. Purchase and claim the resource through Cfx.re Asset Escrow.
2. Extract to `resources/[kodex]/kodex-huds` without renaming the folder.
3. Set framework, locale and branding in `config/config.lua`.
4. Start the dependencies and resource:

```cfg
ensure oxmysql
ensure ox_lib
ensure es_extended
ensure kodex-huds
add_ace group.admin kodex.admin allow
```

Replace `es_extended` with your framework resource for QB/Qbox; omit it for Standalone. Leave `Config.AutoInstallSQL = true` for automatic database setup, or follow the included installation guide for manual SQL.

| Command / key | Action |
| :--- | :--- |
| `/hudsettings` or `/hudedit` | HUD settings |
| `/hudeditor` | Layout editor |
| `/hud` | Toggle visibility |
| `/hudfix` | Recover HUD and NUI focus |
| `/vehcontrols` / F6 | Vehicle controls |
| `/jobs` / F7 | ESX multi-job switcher |

## Documentation

| Guide | Description |
| :--- | :--- |
| [Installation & upgrade](docs/INSTALLATION.md) | First-time setup, database tables and troubleshooting |
| [Configuration reference](docs/CONFIGURATION.md) | Framework, branding, language, performance and module settings |
| [Developer integrations & exports](docs/INTEGRATION.md) | Integrate AdvanceHUD with other FiveM resources |
| [Importable RP profiles](profile.md) | Ready-to-import HUD layout presets |
| [Full changelog](CHANGELOG.md) | Version history and release changes |
| [Third-party notices](docs/THIRD_PARTY_NOTICES.md) | Attribution and license notices |

## What's new in v1.3.2

- Modern glassmorphic settings menu and module filter.
- Configurable server logo and name in menu.
- Cached pause-state checks and stuck-focus fixes.
- Expanded localization to eight languages.
- Escrow-ready configuration with editable bridges, integrations, SQL, locales and postals.

## Purchase & support

This repository is the public product showcase. The paid FiveM resource is delivered separately via Tebex and Cfx.re Asset Escrow, not as an open-source download.

| Official links | |
| :--- | :--- |
| **Buy KODEX AdvanceHUD** | [Purchase on Tebex](https://kodex-scripts.tebex.store/package/7920791) |
| **Official store** | [KODEX Scripts](https://kodex-scripts.tebex.store/) |
| **Video showcase** | [Watch on YouTube](https://www.youtube.com/watch?v=tyf4ok2xOPg) |
| **Customer support** | [Join Discord](https://discord.gg/kGCtQWa5EM) |

For installation or purchase assistance, open a private Discord support ticket with your transaction ID.

---

<div align="center">

**KODEX SCRIPTS** · Premium FiveM Development

</div>
