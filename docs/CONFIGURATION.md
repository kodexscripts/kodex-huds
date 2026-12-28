# Configuration Reference | KODEX AdvanceHUD v1.3.2

Editable configuration files live in `config/`, translations in `locales/`, and open adapters in `bridge/` and `integrations/`.

| Setting | Purpose |
| :--- | :--- |
| `Config.Framework` | `'auto'`, `'esx'`, `'qb'`, `'qbox'`, or `'standalone'` |
| `Config.Locale` | `'en'`, `'es'`, `'fr'`, `'de'`, `'pt'`, `'tr'`, `'ar'`, or `'zh-cn'` |
| `Config.Debug` | Leave `false` in production |
| `Config.AdminAce` / `Config.AdminGroups` | Permissions for editing server-wide defaults & locks |
| `Config.AutoInstallSQL` | Auto-creates database tables on startup if missing |
| `Config.Commands` / `Config.Keybinds` | Customize or disable chat commands (`/hudsettings`, `/hudeditor`, `/hud`, `/hudfix`, `/vehcontrols`, `/jobs`) and default keys |
| `Config.ServerBranding` | Server name, subtitle, badge text, and optional HTTPS `logoUrl` (empty uses the bundled KODEX logo) |
| `Config.Money` | Currency symbol, number locale, and Cash / Bank / Black Money visibility |
| `Config.HideNativeHud` | GTA V native HUD components hidden while HUD is visible |
| `Config.Integrations` | Auto-detection or overrides for Notify, Fuel, Voice, Status, Gang, Mileage, Nitro, and Weapon |
| `Config.Combat` | PvP Mode settings, `feedScope` (`'bucket'` / `'participants'`), streak window, crosshair replacement, and NPC kill effects |
| `Config.TextUI` | Enables resource-owned interaction prompts |
| `Config.MultiJob` | ESX-only multi-job switcher (`maxJobs`, `exclusiveJobs`, duty toggles, cooldowns, admin commands) |
| `Config.VehicleControls` | F6 control panel, passenger permissions, and OneSync StateBag sync |
| `Config.VehicleFeatures` | Seatbelt, cruise control, indicators, boat anchor, aircraft landing gear, roof, mileage, and speed limits |
| `Config.Stress` | Optional built-in stress gain (disabled by default) |
| `Config.ElectricVehicles` | Vehicle spawn names displayed with Battery % / kWh / Regen telemetry |
| `Config.Performance` | Client telemetry polling presets (`eco`, `balanced`, `high`) and server rate limits |
| `Config.PostalsFile` | Path to postal coordinate dataset (`data/postals.json`) |

Edit `config/defaults.lua` to change out-of-the-box HUD defaults and `config/speedlimits.lua` to customize street speed limits.
