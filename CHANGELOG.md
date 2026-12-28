# Changelog

## 1.3.2 - Modern Settings UI, Multi-Language Locales & Performance Polish
- **Modern Glassmorphic Settings UI**: Redesigned the `/hudsettings` menu with translucent obsidian-indigo glassmorphism, custom segmented controls & dropdown menus, gradient-filled sliders, glowing active states, and a sidebar module filter (`Filter modules...`).
- **Server Logo in Menu**: Added `Config.ServerBranding.logoUrl` / bundled server logo and `serverName` display directly inside the settings sidebar header.
- **Performance & Stuck-State Fixes**: Removed redundant per-frame and per-tick `IsPauseMenuActive()` native calls across `minimap.lua`, `player.lua`, `vehicle.lua`, and `navigation.lua` by sharing cached pause state from `ClientNui`. Added `/hudfix` (`Config.Commands.FixHud`) and forced NUI focus cleanup on resource stop/modal close so the cursor or HUD never gets stuck.
- **Multi-Language Support (8 Locales)**: Added `es.json` (Spanish), `fr.json` (French), `de.json` (German), `pt.json` (Portuguese), `tr.json` (Turkish), `ar.json` (Arabic), and `zh-cn.json` (Simplified Chinese) alongside `en.json` (English).
- **Escrow Ready**: Configured `fxmanifest.lua` `escrow_ignore` for `config/*.lua`, `data/*.json`, `locales/*.json`, `bridge/*.lua`, `integrations/*.lua`, and `sql/*.sql`.

## 1.3.1 - Customer release patch
- Packaged only runtime files and documentation. The compiled UI, media and thumbnails are unchanged.
- Reject invalid vehicle network IDs before calling server natives; verify mileage entities are vehicles.
- Normalize validated door/window requests and forward only the action-specific payload. Protect seat switches from delayed replies after leaving the vehicle.
- Handle unexpected seatbelt statebag values and invalid profile JSON encoding without crashing the request.
- Return clean errors from ESX job callbacks when a callback fails or times out.
- Refresh fuel-provider detection on resource starts/stops.
- Gate HUD/minimap diagnostic commands behind `Config.Debug`.
- Updated README, installation, configuration, integration and deployment documentation. No schema changes.
- Includes separate logo/name layouts, 12 roleplay status styles, row/column layout, centered vehicle previews, two compass styles, three roleplay weapon styles, cinematic letterbox and five roleplay preset imports from the existing NUI build.


## 1.3.0 - Job Switcher
- New job switcher (ESX): a character can hold two jobs and switch which one is active from a menu (F7 or /jobs).
- Only the active job exists for other scripts, so job menus and boss/management menus only work for the job you're currently in.
- On/off duty button for the active job, a quit button, and a switch cooldown.
- Police and EMS are dedicated jobs: those characters hold only that job and get no switch menu (Config.MultiJob.exclusiveJobs).
- Maximum two jobs per character.
- Fired from the active job (boss tablet, /setjob): only that job is removed and the character switches to their other job automatically. Firing while offline is handled at the next login.
- Hiring and promotions from any other script are picked up automatically; jobs are saved per character.
- Logging out and back in keeps the job that was active.
- Admin commands: /removejob <id> <job|all> and /playerjobs <id>; exports GetPlayerJobs and RemovePlayerJob.
- PvP: players can turn the crosshair on or off in settings.
- The saved crosshair (style + colour) now also shows in roleplay mode while aiming; crosshair options are on the Weapon HUD settings page.
- New car/bike speedometer: Concentric Rails (four staggered speed rails, fuel arc, lights, built-in speed limit sign).
- Sport+ Dual-Dial is replaced by Sweep + Needle (glowing speed sweep, needle, gear, fuel and a built-in speed limit sign; scale labels line up exactly).
- Progressive Bar is replaced by Tactile Digital (big digital speed, gear badge, slanted RPM bars, fuel / engine / nitro pills).
- New seatbelt icon on every speedometer and in vehicle controls.
- The HUD now always hides while the pause menu, map or GTA settings are open (checked 10× a second).
- Bicycle: Cycle Computer is replaced by Aero Sprint (race theme) and Aero Ride by Arc Ride (stamina, light, bell, brake, trip distance/time/average).
- Aircraft: Avionics PFD and Cockpit Analog are replaced by Aero Wing (airspeed/altitude wings, attitude gyro, heading, VSI, gear, overspeed and low-airspeed warnings; no stall warning for helicopters).
- Boat: new Hydrofoil Ribbon style (thrust bar, live sonar depth chart, nav lights, anchor, trim).
- Train: Metro Train HUD is replaced by Metro Line (route line to the next station, distance, speed arc with track limit).
- Boat: Marine Helm and Compact Nautic are replaced by Nautica Helm (compass ribbon, helm speed arc, fuel/engine crescents, depth wave, anchor, nav lights).
- Each vehicle type (car, motorbike, bicycle, boat, aircraft, train) now saves its own speedometer position. Existing players start with their old position for every type.
- Server logo & name are now their own movable piece (above the player info by default); the server name is bigger and uses its own font.
- Layout editor: the shared "Move single icons & tags" switch is replaced by a Lock / Unlock button for Player info and for Player status separately. Unlocked pieces start where the block was.
- The speedometer now stays exactly where it was placed (other HUD parts move around it instead) and is always kept fully on screen; the editor shows the same position as the live HUD. Default is snapped to the bottom-right corner for every vehicle type.
- Fixed: on a fresh join the HUD could stay hidden until the script was restarted.
- Fixed: the death counter could stay stuck after a revive; boat anchor didn't fully block throttle; mileage from the last trip was lost on a resource restart.
- Unlocked Player info pieces keep your chosen style (Tactical Stack, Modular Grid, etc.) and are stacked neatly where the block was, with no overlap. The old "Move independently" switches in Settings are gone; use Lock/Unlock in the Layout Editor.

## 1.2.0 - PvP Mode Update
- New PvP HUD theme: slate panels, team colours, chamfered corners and a condensed display font.
- Every PvP element moves, scales and hides on its own in /hudeditor: ID/FPS strip, street and zone, match score, K/D bar, gang tag, kill feed, kill banner, cash, microphone, item slots, health/armor and ammo.
- 5-stage video kill banner with its own sound per kill, shown bottom centre; restarts at stage 1 after five kills or when you die.
- Kill effects now play in both PvP and roleplay mode, including your own bot/NPC kills (cosmetic only, never sent to the server).
- Live K / D / KD / Streak bar: player kills/deaths from the server plus local bot kills and non-player deaths; streak counts kills since your last death.
- Gang tag shows the character's gang and rank.
- New health/armor design: big HP number, slanted bars, a red damage trail and a low-HP pulse.
- New weapon panel: fire mode, glowing silhouette, magazine count with reserve, bullet ticks, low-ammo and reload states.
- Crosshair picker: Plus, Dot or Star dot, in any colour; GTA's own reticle is hidden while you hold a gun in PvP mode.
- HUD theme colour: 8 presets or a custom colour, saved per player.
- Arena export SetPvPContext accepts objectiveTimer and buyPhase.
- New config options: Config.Combat.pvpCrosshair, Config.Combat.npcKills.
- Startup is fail-safe: one error or missed spawn signal no longer leaves the HUD hidden; added /huddebug.
- Removed the Primary/Sidearm/Melee tabs from the PvP weapon panel.

## 1.1.1
- Fixed HUD recovery after a full server restart and after a HUD-only restart.
- Wait for the finished character spawn and gameplay camera before revealing HUD, radar and Text UI; fade in with reduced-motion support.
- Retry framework/export detection, NUI readiness, database initialization and bounded bootstrap requests.
- Discard stale character bootstrap responses on relog; preserve saved HUD and PvP preferences.
- Added isolated startup, relog, framework and session visibility regression tests.

## 1.1.0
- Added optional PvP vitals, independent competitive weapon and feedback settings, a server-validated combat feed and original synthesized confirmations.
- Added resource-owned Text UI prompts and an optional ox_lib compatibility adapter.
- Fixed character initialization, editor history, profile transactions, F6 preview isolation, radio and weapon updates, vehicle state cleanup and hidden-HUD impact checks.
- Moved built-in mileage persistence to server measurements and added isolated UI and Lua regression checks.

## 1.0.0 - Initial Release
- Added multi-framework adapter layer (`esx`, `qb`, `qbox`, `standalone`) with optional integrations (`esx_status`, `pma-voice`, `ox_fuel`, `ox_inventory`, `kodex_notify`, external fuel/mileage/nitro fallbacks).
- Added React + TypeScript + Vite NUI using KODEX charcoal glass tokens, locally bundled Inter font, Lucide outline icons, and custom inline SVG vehicle symbols.
- Added 14 vehicle clusters (6 car, 3 bike, 2 boat, 2 aircraft, 1 train), 4 player status styles, 4 player info layouts, 3 compass styles, weapon HUD, and round/rectangular minimap controller.
- Added `/hudsettings` (9 pages), `/hudeditor` (drag/resize, snap, guides, undo/redo, reset, 16:9/21:9/32:9 support), validated JSON import/export, character profile persistence, and server-side admin defaults/locks.
- Added server-validated `F6` Vehicle Controls panel with OneSync Entity StateBag & network-owner routing.
