# Developer Integration Reference

Use these exports from the indicated runtime only. Keep `kodex-huds` started before an external script invokes an export. Do not call internal network events directly; those are implementation details, not a stable integration API.

## Client exports

```lua
local hud = exports['kodex-huds']
hud:SetHudVisible(false)           -- Hide during an external interaction
hud:SetHudVisible(true)            -- Restore normal visibility, subject to session/profile state
local visible = hud:IsHudVisible()
hud:OpenSettings()
hud:OpenLayoutEditor()
hud:OpenVehicleControls()
local profile = hud:GetCurrentProfile()
local category = hud:GetActiveVehicleCategory()
local seatbeltOn = hud:IsSeatbeltOn()
```

Additional client export: `ToggleHud([visible])` toggles or sets visibility; `ToggleSeatbelt()` toggles the current seatbelt and returns its state. The character selector integration also uses `SetHudVisible` when called by `kodex_multicharacter`. Do not mutate a returned profile table directly; use settings for persistent edits.

## Text UI

```lua
local hud = exports['kodex-huds']
hud:ShowTextUI('Open garage', {
    key = 'E', controller = 'X', icon = 'car', position = 'right-center'
})
hud:UpdateTextUI('Store vehicle')
local visible, text = hud:IsTextUIOpen()
hud:HideTextUI()
```

Prompts are tracked per calling resource, with the most recently shown prompt visible. Hiding or stopping that caller restores the previous prompt. Use these calls on interaction transitions, not every frame. Key labels do not bind actual inputs. Positions include center, left/right/top/bottom-center and four corners; `icon = false` hides the icon. Lowercase aliases for show/hide/isOpen are also available.

For existing ox_lib Text UI users, include `@kodex-huds/integrations/textui_adapter.lua` in that resource's client scripts after `@ox_lib/init.lua` and before scripts that call Text UI. The adapter forwards showTextUI, hideTextUI and isTextUIOpen; keep ox_lib installed.

## PvP presentation

```lua
exports['kodex-huds']:SetPvPContext({
    zone = 'Arena', inRedzone = true,
    match = { allyScore = 2, enemyScore = 1, timer = '02:30', round = 4, maxTeam = 5 }
})
exports['kodex-huds']:ClearPvPContext()
```

Call from the arena resource on meaningful context changes. This export only affects presentation; it cannot award points, change health or determine kills.

## Server exports

| Export | Purpose |
| --- | --- |
| `GetServerDefaults()` | Current server profile defaults |
| `GetAdminLocks()` | Current admin locks |
| `GetPlayerProfile(source)` | Bootstrap/profile data for an online character |
| `GetPlayerJobs(source)` | ESX job assignments for an online player |
| `RemovePlayerJob(source, jobOrAll)` | Remove a job or all jobs; returns success and optional error |
| `ReportCombatStatus(victimId, stage, verifiedHeadshot)` | Trusted server medical status integration |

Only invoke profile/job exports from trusted server scripts after the database and framework have initialized. The job exports are ESX-only. Removing the active job activates the fallback or unemployed job. Do not expose these exports through an unprotected client event; validate your own access before invoking them.

### Combat/medical integration

Server-side OneSync weapon-damage attribution checks recent hits, target ped, routing context and fatal/medical state. The HUD's feed is visual only. Do not use it for economy, experience or leaderboard rewards. The auto fatal-state mode supports ESX ambulance, QB ambulance and Qbox medical when detected. Set `Config.Combat.fatalStatus` appropriately for custom servers.

From trusted server-side medical handlers, report transitions:

```lua
exports['kodex-huds']:ReportCombatStatus(victimId, 'downed', verifiedHeadshot == true)
exports['kodex-huds']:ReportCombatStatus(victimId, 'eliminated')
exports['kodex-huds']:ReportCombatStatus(victimId, 'revived')
```

These are separate calls at the respective transitions, not three calls in sequence. Initial reports require a matching recent player damage event within `attributionMs`; only supply the headshot flag if verified. Report revive for medical systems that restore the same ped without a normal spawn. Down-to-elimination updates the entry rather than duplicating the effect.
