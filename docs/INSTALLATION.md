# Installation & Upgrade | KODEX AdvanceHUD v1.3.2

## Prerequisites

1. **FXServer Artifact `7290+`** with **OneSync** enabled and an operational MariaDB/MySQL database configured for `oxmysql`.
2. Ensure `oxmysql` and `ox_lib` are installed and started before `kodex-huds`.
3. Stop or disable competing HUD, radar, or vehicle control scripts to avoid duplicate overlays or keybind conflicts.

---

## Fresh Installation

1. Extract the ZIP so `fxmanifest.lua` sits directly inside `resources/[kodex]/kodex-huds/`. **Do not rename the folder.**
2. Keep your database connection string in `server.cfg`. Leave `Config.AutoInstallSQL = true` in `config/config.lua` to auto-create the 4 tables safely on startup, or import `sql/install.sql` manually and set `Config.AutoInstallSQL = false`.
3. Set `Config.Framework` (`'auto'`, `'esx'`, `'qb'`, `'qbox'`, or `'standalone'`) and `Config.Locale` (`'en'`, `'es'`, `'fr'`, `'de'`, `'pt'`, `'tr'`, `'ar'`, `'zh-cn'`) in `config/config.lua`.
4. Add the startup sequence to `server.cfg`:

```cfg
# ESX Legacy example (replace es_extended with qb-core or qbx_core for QB/Qbox)
ensure oxmysql
ensure ox_lib
ensure es_extended
# Start character selector, inventory, voice, and fuel resources here
ensure kodex-huds
add_ace group.admin kodex.admin allow
```

5. Grant `kodex.admin` ACE permission (or use `Config.AdminGroups`) only to trusted staff who should edit server-wide defaults and admin locks.
6. Join your server, wait for character spawn to finish, and verify `/hudsettings`, `/hudeditor`, `F6` (in a vehicle), and `F7` (ESX multi-job).

---

## Database Tables

| Table | Purpose |
| :--- | :--- |
| `kodex_huds_profiles` | Saved character profile slots & preferences |
| `kodex_huds_server_config` | Server-wide default profile & admin locks |
| `kodex_huds_vehicle_mileage` | Persistent built-in vehicle mileage by plate |
| `kodex_huds_jobs` | ESX multi-job assignments & active job state |

---

## Upgrading from Previous Versions

1. Back up your existing `kodex-huds` folder and the four database tables.
2. Save any custom edits in `config/`, `locales/`, `bridge/`, `integrations/`, or `data/postals.json`.
3. Replace the resource folder cleanly with the new `v1.3.2` files (do not merge stale `web/dist` files).
4. Reapply your `config/config.lua` settings and run `refresh` + `restart kodex-huds`. No destructive SQL changes are required.

---

## Troubleshooting

| Symptom | Resolution |
| :--- | :--- |
| HUD does not appear on join | Check framework and character selector startup order; ensure spawn completes. Run `/hudfix` if needed. |
| Cursor / focus stuck on screen | Run `/hudfix` in chat or F8 to force-clear NUI focus and refresh HUD/minimap visibility. |
| Blank NUI or missing icons | Confirm the entire `web/dist/` directory was uploaded intact. |
| Duplicate minimap or icons | Stop the conflicting HUD/radar resource and run `/minimapreset`. |
| F6 / F7 keybind conflict | Rebind `Config.Keybinds.VehicleControls` / `Config.Keybinds.Jobs` in `config/config.lua` or FiveM Key Bindings. |
| Fuel / voice / gang data missing | Verify the third-party script is running and check `Config.Integrations` in `config/config.lua`. |
| Admin tab missing in Profiles | Verify `kodex.admin` ACE permission or `Config.AdminGroups` and relog. |
