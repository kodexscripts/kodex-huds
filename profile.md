# KODEX HUD - 5 Roleplay Import Profiles

These are complete, independent schema v1 profiles. They use actual KODEX HUD settings and normalized viewport coordinates. The runtime auto-fit system adapts the widgets to different resolutions and avoids occupied areas.

## Import

1. Open /hudsettings and select **Profiles**.
2. To preserve your current setup, save it as a new slot or use **Export JSON** first. The resource supports five slots total, including Default.
3. Choose a built-in Roleplay Preset or copy only the JSON inside one code block below.
4. Paste into **JSON Profile Import / Export**, then click **Validate & Import**. This applies the preset to the selected slot.
5. Use the Layout Editor if you want to fine-tune any position. Server-admin locks may override preset values.

All five presets disable PvP and cinematic mode, retain live ESX/QB/Qbox data, and leave the server logo/name separate. They avoid duplicate voice/radio indicators by using Player Info. Recommended viewing target: 1920 x 1080; auto-fit also adapts to 1280 x 720 and ultrawide.

| Preset | Player status | Weapon | Navigation | Road gauge |
| --- | --- | --- | --- | --- |
| Balanced RP | circle-ring (row) | classic | minimal | progressive-bar |
| Urban Minimal | min-values (row) | minimal | minimal | minimalist-ring |
| Patrol Duty | square-ring (column) | tactical | pill | twin-analog |
| Street Driver | slant (row) | minimal | minimal | lcd-arc |
| Executive Glass | capsule (row) | classic | pill | concentric-rail |

## Balanced RP

Everyday civilian RP, readable without clutter.

**Placement:** Map and compass lower left, circular status row beneath, branding and player info upper right, weapon mid-right, speedometer bottom-right.

```json
{
  "schemaVersion": 1,
  "combat": {
    "enabled": false,
    "crosshairEnabled": false,
    "crosshair": "plus",
    "crosshairColor": "#53F7DB",
    "accent": "#38E4C6",
    "showStats": true,
    "normal": {
      "tactical": false,
      "effects": false,
      "sound": false,
      "feed": false,
      "duration": 1500,
      "volume": 35,
      "maxFeed": 4,
      "feedMs": 4500
    },
    "pvp": {
      "tactical": true,
      "effects": true,
      "sound": true,
      "feed": true,
      "duration": 1500,
      "volume": 35,
      "maxFeed": 4,
      "feedMs": 4500
    },
    "statusLayout": {
      "anchor": "bottom-left",
      "x": 4.4,
      "y": 87.6,
      "scale": 1,
      "opacity": 1,
      "color": "#EF4444",
      "hidden": false
    },
    "weaponLayout": {
      "anchor": "bottom-right",
      "x": 81,
      "y": 89,
      "scale": 1,
      "opacity": 1,
      "color": "#EF4444",
      "hidden": false
    },
    "minimapLayout": {
      "anchor": "top-left",
      "x": 1.5,
      "y": 5,
      "scale": 0.85,
      "opacity": 0.92,
      "color": "#FF4655",
      "hidden": false
    },
    "layouts": {
      "pvpTelemetry": {
        "anchor": "top-left",
        "x": 1.2,
        "y": 1.4,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      },
      "pvpLocation": {
        "anchor": "top-left",
        "x": 1.2,
        "y": 27,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      },
      "pvpStats": {
        "anchor": "top-left",
        "x": 85.5,
        "y": 1.6,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      },
      "pvpGang": {
        "anchor": "top-left",
        "x": 85,
        "y": 5.8,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      },
      "pvpFeed": {
        "anchor": "top-left",
        "x": 84.4,
        "y": 11,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      },
      "pvpKillBanner": {
        "anchor": "top-left",
        "x": 41.1,
        "y": 70,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      },
      "pvpCash": {
        "anchor": "top-left",
        "x": 91,
        "y": 84.4,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      },
      "pvpVoice": {
        "anchor": "top-left",
        "x": 1.2,
        "y": 87.6,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      },
      "pvpUtility": {
        "anchor": "top-left",
        "x": 4.4,
        "y": 82.4,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      }
    }
  },
  "general": {
    "speedUnit": "kmh",
    "distanceUnit": "meters",
    "timeFormat": "24h",
    "useRealTime": false,
    "hideInPauseMenu": true,
    "cinematicMode": false,
    "audioAlerts": true,
    "reducedMotion": false,
    "globalScale": 1
  },
  "playerStatus": {
    "enabled": true,
    "style": "circle-ring",
    "orientation": "row",
    "borderRadius": "fully-rounded",
    "spacing": 1,
    "visibility": {
      "armor": "above-zero",
      "stamina": "in-use",
      "oxygen": "in-use",
      "stress": "above-zero"
    },
    "autoHideArmor": true,
    "autoHideStamina": true,
    "autoHideOxygen": true,
    "showHealth": true,
    "showArmor": true,
    "showHunger": true,
    "showThirst": true,
    "showStamina": true,
    "showStress": true,
    "showOxygen": true,
    "showVoice": false,
    "showRadio": false,
    "colors": {
      "health": "#EF4444",
      "armor": "#38BDF8",
      "hunger": "#F59E0B",
      "thirst": "#0EA5E9",
      "stamina": "#22C55E",
      "stress": "#A855F7",
      "oxygen": "#2DD4BF",
      "voice": "#2857C8",
      "radio": "#38BDF8"
    },
    "bgColors": {
      "health": "#17191E",
      "armor": "#17191E",
      "hunger": "#17191E",
      "thirst": "#17191E",
      "stamina": "#17191E",
      "stress": "#17191E",
      "oxygen": "#17191E",
      "voice": "#17191E",
      "radio": "#17191E"
    },
    "iconColors": {
      "health": "#FECACA",
      "armor": "#BAE6FD",
      "hunger": "#FDE68A",
      "thirst": "#BAE6FD",
      "stamina": "#BBF7D0",
      "stress": "#E9D5FF",
      "oxygen": "#99F6E4",
      "voice": "#BFDBFE",
      "radio": "#BAE6FD"
    },
    "thresholds": {
      "health": 100,
      "armor": 100,
      "hunger": 100,
      "thirst": 100,
      "stamina": 100,
      "stress": 100,
      "oxygen": 100,
      "voice": 100,
      "radio": 100
    },
    "layout": {
      "anchor": "bottom-left",
      "x": 1.6,
      "y": 93,
      "scale": 0.95,
      "opacity": 0.96,
      "color": "#2857C8",
      "hidden": false
    },
    "individualLayoutsEnabled": false,
    "itemLayouts": {
      "health": {
        "x": 2,
        "y": 92.5,
        "hidden": false
      },
      "armor": {
        "x": 6.2,
        "y": 92.5,
        "hidden": false
      },
      "hunger": {
        "x": 10.4,
        "y": 92.5,
        "hidden": false
      },
      "thirst": {
        "x": 14.6,
        "y": 92.5,
        "hidden": false
      },
      "stamina": {
        "x": 18.8,
        "y": 92.5,
        "hidden": false
      },
      "stress": {
        "x": 23,
        "y": 92.5,
        "hidden": false
      },
      "oxygen": {
        "x": 27.2,
        "y": 92.5,
        "hidden": false
      },
      "voice": {
        "x": 31.4,
        "y": 92.5,
        "hidden": false
      },
      "radio": {
        "x": 35.6,
        "y": 92.5,
        "hidden": false
      }
    }
  },
  "playerInfo": {
    "enabled": true,
    "layoutStyle": "compact-stack",
    "borderRadius": "slightly-rounded",
    "bgColor": "#0E1014",
    "iconBgColor": "#1E222B",
    "textColor": "#F4F6F8",
    "iconColor": "#FFFFFF",
    "showCharacterName": true,
    "showServerId": true,
    "showJob": true,
    "showGrade": true,
    "showDuty": true,
    "showGang": true,
    "showGangGrade": true,
    "showCash": true,
    "showBank": true,
    "showBlackMoney": false,
    "showTime": true,
    "showServerLogo": true,
    "showServerName": true,
    "showAvatar": true,
    "avatarMode": "auto",
    "avatarUrl": "",
    "showRadioChannel": true,
    "voiceIndicator": true,
    "voiceRangeMeter": true,
    "voiceHideSilent": false,
    "voiceAnimation": true,
    "voiceAlignment": "right",
    "voiceBorderRadius": "slightly-rounded",
    "voiceBgColor": "#0E1014",
    "voiceTextColor": "#FFFFFF",
    "voiceSpeakingColor": "#22C55E",
    "layout": {
      "anchor": "top-right",
      "x": 99.5,
      "y": 12,
      "scale": 0.9,
      "opacity": 0.95,
      "color": "#2857C8",
      "hidden": false
    },
    "logoLayout": {
      "anchor": "top-right",
      "x": 99.5,
      "y": 1.2,
      "scale": 0.85,
      "opacity": 1,
      "color": "#FFFFFF",
      "hidden": false
    },
    "nameLayout": {
      "anchor": "top-right",
      "x": 99.5,
      "y": 8.2,
      "scale": 0.85,
      "opacity": 1,
      "color": "#FFFFFF",
      "hidden": false
    },
    "individualLayoutsEnabled": false,
    "itemLayouts": {
      "voice": {
        "x": 85,
        "y": 2.5,
        "hidden": false
      },
      "identity": {
        "x": 81.5,
        "y": 6.2,
        "hidden": false
      },
      "serverId": {
        "x": 85.5,
        "y": 9.8,
        "hidden": false
      },
      "time": {
        "x": 90,
        "y": 9.8,
        "hidden": false
      },
      "job": {
        "x": 82,
        "y": 13.4,
        "hidden": false
      },
      "gang": {
        "x": 82,
        "y": 17,
        "hidden": false
      },
      "cash": {
        "x": 81,
        "y": 20.6,
        "hidden": false
      },
      "bank": {
        "x": 88.5,
        "y": 20.6,
        "hidden": false
      },
      "blackMoney": {
        "x": 91,
        "y": 24.2,
        "hidden": false
      }
    }
  },
  "vehicleHud": {
    "enabled": true,
    "presets": {
      "car": "progressive-bar",
      "bike": "progressive-bar",
      "bicycle": "cycle-computer",
      "boat": "boat-marine",
      "aircraft": "air-avionics",
      "train": "train-transit"
    },
    "showRpm": true,
    "showGear": true,
    "showFuel": true,
    "showEngineHealth": true,
    "showEngineTemperature": true,
    "showMileage": true,
    "showIndicators": true,
    "showSeatbelt": true,
    "showCruise": true,
    "showHandbrake": true,
    "showNitro": true,
    "showSpeedLimit": true,
    "overspeedAlert": true,
    "overspeedOffset": 10,
    "layout": {
      "anchor": "bottom-right",
      "x": 99.5,
      "y": 99.5,
      "scale": 0.95,
      "opacity": 0.96,
      "color": "#2857C8",
      "hidden": false
    },
    "categoryLayouts": {
      "bike": {
        "anchor": "bottom-right",
        "x": 99.5,
        "y": 99.5,
        "scale": 0.95,
        "opacity": 0.96,
        "color": "#2857C8",
        "hidden": false
      },
      "bicycle": {
        "anchor": "bottom-right",
        "x": 99.5,
        "y": 99.5,
        "scale": 0.95,
        "opacity": 0.96,
        "color": "#2857C8",
        "hidden": false
      },
      "boat": {
        "anchor": "bottom-right",
        "x": 99.5,
        "y": 99.5,
        "scale": 0.95,
        "opacity": 0.96,
        "color": "#2857C8",
        "hidden": false
      },
      "aircraft": {
        "anchor": "bottom-right",
        "x": 99.5,
        "y": 99.5,
        "scale": 0.95,
        "opacity": 0.96,
        "color": "#2857C8",
        "hidden": false
      },
      "train": {
        "anchor": "bottom-right",
        "x": 99.5,
        "y": 99.5,
        "scale": 0.95,
        "opacity": 0.96,
        "color": "#2857C8",
        "hidden": false
      }
    },
    "speedLimitLayout": {
      "anchor": "bottom-right",
      "x": 73,
      "y": 79,
      "scale": 0.8,
      "opacity": 0.96,
      "color": "#2857C8",
      "hidden": false
    }
  },
  "mapCompass": {
    "minimapEnabled": true,
    "minimapShape": "rectangular",
    "minimapStyle": "classic",
    "minimapVisibility": "always",
    "minimapScale": 0.95,
    "minimapZoom": 1100,
    "showNorthBlip": false,
    "moveCompassDownWhenHidden": true,
    "minimapLayout": {
      "anchor": "bottom-left",
      "x": 1.6,
      "y": 72,
      "scale": 1,
      "opacity": 0.92,
      "color": "#2857C8",
      "hidden": false
    },
    "compassEnabled": true,
    "compassStyle": "minimal",
    "compassVisibility": "always",
    "compassFollowCamera": false,
    "compassBorderRadius": "slightly-rounded",
    "compassBgColor": "#0F1115",
    "compassShowBg": true,
    "compassBgOpacity": 0.78,
    "showStreet": true,
    "showZone": true,
    "showPostal": true,
    "showPostalDistance": false,
    "compassLayout": {
      "anchor": "bottom-left",
      "x": 1.6,
      "y": 64,
      "scale": 0.95,
      "opacity": 0.94,
      "color": "#2857C8",
      "hidden": false
    }
  },
  "weaponHud": {
    "style": "classic",
    "enabled": true,
    "hideWhenUnarmed": true,
    "showAmmo": true,
    "showWeaponName": true,
    "showReloadIndicator": true,
    "borderRadius": "slightly-rounded",
    "bgColor": "#0E1014",
    "shadowColor": "#000000",
    "layout": {
      "anchor": "top-right",
      "x": 99.5,
      "y": 46,
      "scale": 0.9,
      "opacity": 0.95,
      "color": "#FFFFFF",
      "hidden": false
    }
  },
  "vehicleControls": {
    "enabled": true,
    "closeOnAction": false,
    "showUnavailableAsHidden": true
  },
  "performance": {
    "preset": "balanced"
  }
}
```

## Urban Minimal

Clean driving and city exploration with essential information.

**Placement:** Small map lower left, minimal values along the lower center, compact player info upper right, minimal weapon strip mid-right.

```json
{
  "schemaVersion": 1,
  "combat": {
    "enabled": false,
    "crosshairEnabled": false,
    "crosshair": "plus",
    "crosshairColor": "#53F7DB",
    "accent": "#38E4C6",
    "showStats": true,
    "normal": {
      "tactical": false,
      "effects": false,
      "sound": false,
      "feed": false,
      "duration": 1500,
      "volume": 35,
      "maxFeed": 4,
      "feedMs": 4500
    },
    "pvp": {
      "tactical": true,
      "effects": true,
      "sound": true,
      "feed": true,
      "duration": 1500,
      "volume": 35,
      "maxFeed": 4,
      "feedMs": 4500
    },
    "statusLayout": {
      "anchor": "bottom-left",
      "x": 4.4,
      "y": 87.6,
      "scale": 1,
      "opacity": 1,
      "color": "#EF4444",
      "hidden": false
    },
    "weaponLayout": {
      "anchor": "bottom-right",
      "x": 81,
      "y": 89,
      "scale": 1,
      "opacity": 1,
      "color": "#EF4444",
      "hidden": false
    },
    "minimapLayout": {
      "anchor": "top-left",
      "x": 1.5,
      "y": 5,
      "scale": 0.85,
      "opacity": 0.92,
      "color": "#FF4655",
      "hidden": false
    },
    "layouts": {
      "pvpTelemetry": {
        "anchor": "top-left",
        "x": 1.2,
        "y": 1.4,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      },
      "pvpLocation": {
        "anchor": "top-left",
        "x": 1.2,
        "y": 27,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      },
      "pvpStats": {
        "anchor": "top-left",
        "x": 85.5,
        "y": 1.6,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      },
      "pvpGang": {
        "anchor": "top-left",
        "x": 85,
        "y": 5.8,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      },
      "pvpFeed": {
        "anchor": "top-left",
        "x": 84.4,
        "y": 11,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      },
      "pvpKillBanner": {
        "anchor": "top-left",
        "x": 41.1,
        "y": 70,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      },
      "pvpCash": {
        "anchor": "top-left",
        "x": 91,
        "y": 84.4,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      },
      "pvpVoice": {
        "anchor": "top-left",
        "x": 1.2,
        "y": 87.6,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      },
      "pvpUtility": {
        "anchor": "top-left",
        "x": 4.4,
        "y": 82.4,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      }
    }
  },
  "general": {
    "speedUnit": "kmh",
    "distanceUnit": "meters",
    "timeFormat": "24h",
    "useRealTime": false,
    "hideInPauseMenu": true,
    "cinematicMode": false,
    "audioAlerts": true,
    "reducedMotion": false,
    "globalScale": 1
  },
  "playerStatus": {
    "enabled": true,
    "style": "min-values",
    "orientation": "row",
    "borderRadius": "fully-rounded",
    "spacing": 0.75,
    "visibility": {
      "armor": "above-zero",
      "stamina": "in-use",
      "oxygen": "in-use",
      "stress": "above-zero"
    },
    "autoHideArmor": true,
    "autoHideStamina": true,
    "autoHideOxygen": true,
    "showHealth": true,
    "showArmor": true,
    "showHunger": true,
    "showThirst": true,
    "showStamina": true,
    "showStress": false,
    "showOxygen": true,
    "showVoice": false,
    "showRadio": false,
    "colors": {
      "health": "#EF4444",
      "armor": "#38BDF8",
      "hunger": "#F59E0B",
      "thirst": "#0EA5E9",
      "stamina": "#22C55E",
      "stress": "#A855F7",
      "oxygen": "#2DD4BF",
      "voice": "#2857C8",
      "radio": "#38BDF8"
    },
    "bgColors": {
      "health": "#17191E",
      "armor": "#17191E",
      "hunger": "#17191E",
      "thirst": "#17191E",
      "stamina": "#17191E",
      "stress": "#17191E",
      "oxygen": "#17191E",
      "voice": "#17191E",
      "radio": "#17191E"
    },
    "iconColors": {
      "health": "#FECACA",
      "armor": "#BAE6FD",
      "hunger": "#FDE68A",
      "thirst": "#BAE6FD",
      "stamina": "#BBF7D0",
      "stress": "#E9D5FF",
      "oxygen": "#99F6E4",
      "voice": "#BFDBFE",
      "radio": "#BAE6FD"
    },
    "thresholds": {
      "health": 100,
      "armor": 100,
      "hunger": 100,
      "thirst": 100,
      "stamina": 100,
      "stress": 100,
      "oxygen": 100,
      "voice": 100,
      "radio": 100
    },
    "layout": {
      "anchor": "bottom-center",
      "x": 31,
      "y": 94,
      "scale": 0.85,
      "opacity": 0.96,
      "color": "#2857C8",
      "hidden": false
    },
    "individualLayoutsEnabled": false,
    "itemLayouts": {
      "health": {
        "x": 2,
        "y": 92.5,
        "hidden": false
      },
      "armor": {
        "x": 6.2,
        "y": 92.5,
        "hidden": false
      },
      "hunger": {
        "x": 10.4,
        "y": 92.5,
        "hidden": false
      },
      "thirst": {
        "x": 14.6,
        "y": 92.5,
        "hidden": false
      },
      "stamina": {
        "x": 18.8,
        "y": 92.5,
        "hidden": false
      },
      "stress": {
        "x": 23,
        "y": 92.5,
        "hidden": false
      },
      "oxygen": {
        "x": 27.2,
        "y": 92.5,
        "hidden": false
      },
      "voice": {
        "x": 31.4,
        "y": 92.5,
        "hidden": false
      },
      "radio": {
        "x": 35.6,
        "y": 92.5,
        "hidden": false
      }
    }
  },
  "playerInfo": {
    "enabled": true,
    "layoutStyle": "horizontal-strip",
    "borderRadius": "slightly-rounded",
    "bgColor": "#0E1014",
    "iconBgColor": "#1E222B",
    "textColor": "#F4F6F8",
    "iconColor": "#FFFFFF",
    "showCharacterName": true,
    "showServerId": true,
    "showJob": true,
    "showGrade": false,
    "showDuty": false,
    "showGang": false,
    "showGangGrade": true,
    "showCash": true,
    "showBank": false,
    "showBlackMoney": false,
    "showTime": true,
    "showServerLogo": true,
    "showServerName": true,
    "showAvatar": false,
    "avatarMode": "hidden",
    "avatarUrl": "",
    "showRadioChannel": true,
    "voiceIndicator": true,
    "voiceRangeMeter": true,
    "voiceHideSilent": false,
    "voiceAnimation": true,
    "voiceAlignment": "right",
    "voiceBorderRadius": "slightly-rounded",
    "voiceBgColor": "#0E1014",
    "voiceTextColor": "#FFFFFF",
    "voiceSpeakingColor": "#22C55E",
    "layout": {
      "anchor": "top-right",
      "x": 99.5,
      "y": 12,
      "scale": 0.8,
      "opacity": 0.95,
      "color": "#2857C8",
      "hidden": false
    },
    "logoLayout": {
      "anchor": "top-right",
      "x": 99.5,
      "y": 1.2,
      "scale": 0.85,
      "opacity": 1,
      "color": "#FFFFFF",
      "hidden": false
    },
    "nameLayout": {
      "anchor": "top-right",
      "x": 99.5,
      "y": 8.2,
      "scale": 0.85,
      "opacity": 1,
      "color": "#FFFFFF",
      "hidden": false
    },
    "individualLayoutsEnabled": false,
    "itemLayouts": {
      "voice": {
        "x": 85,
        "y": 2.5,
        "hidden": false
      },
      "identity": {
        "x": 81.5,
        "y": 6.2,
        "hidden": false
      },
      "serverId": {
        "x": 85.5,
        "y": 9.8,
        "hidden": false
      },
      "time": {
        "x": 90,
        "y": 9.8,
        "hidden": false
      },
      "job": {
        "x": 82,
        "y": 13.4,
        "hidden": false
      },
      "gang": {
        "x": 82,
        "y": 17,
        "hidden": false
      },
      "cash": {
        "x": 81,
        "y": 20.6,
        "hidden": false
      },
      "bank": {
        "x": 88.5,
        "y": 20.6,
        "hidden": false
      },
      "blackMoney": {
        "x": 91,
        "y": 24.2,
        "hidden": false
      }
    }
  },
  "vehicleHud": {
    "enabled": true,
    "presets": {
      "car": "minimalist-ring",
      "bike": "minimalist-ring",
      "bicycle": "cycle-computer",
      "boat": "boat-marine",
      "aircraft": "air-avionics",
      "train": "train-transit"
    },
    "showRpm": true,
    "showGear": true,
    "showFuel": true,
    "showEngineHealth": true,
    "showEngineTemperature": true,
    "showMileage": true,
    "showIndicators": true,
    "showSeatbelt": true,
    "showCruise": true,
    "showHandbrake": true,
    "showNitro": true,
    "showSpeedLimit": true,
    "overspeedAlert": true,
    "overspeedOffset": 10,
    "layout": {
      "anchor": "bottom-right",
      "x": 99.5,
      "y": 99.5,
      "scale": 0.95,
      "opacity": 0.96,
      "color": "#2857C8",
      "hidden": false
    },
    "categoryLayouts": {
      "bike": {
        "anchor": "bottom-right",
        "x": 99.5,
        "y": 99.5,
        "scale": 0.95,
        "opacity": 0.96,
        "color": "#2857C8",
        "hidden": false
      },
      "bicycle": {
        "anchor": "bottom-right",
        "x": 99.5,
        "y": 99.5,
        "scale": 0.95,
        "opacity": 0.96,
        "color": "#2857C8",
        "hidden": false
      },
      "boat": {
        "anchor": "bottom-right",
        "x": 99.5,
        "y": 99.5,
        "scale": 0.95,
        "opacity": 0.96,
        "color": "#2857C8",
        "hidden": false
      },
      "aircraft": {
        "anchor": "bottom-right",
        "x": 99.5,
        "y": 99.5,
        "scale": 0.95,
        "opacity": 0.96,
        "color": "#2857C8",
        "hidden": false
      },
      "train": {
        "anchor": "bottom-right",
        "x": 99.5,
        "y": 99.5,
        "scale": 0.95,
        "opacity": 0.96,
        "color": "#2857C8",
        "hidden": false
      }
    },
    "speedLimitLayout": {
      "anchor": "bottom-right",
      "x": 73,
      "y": 79,
      "scale": 0.8,
      "opacity": 0.96,
      "color": "#2857C8",
      "hidden": false
    }
  },
  "mapCompass": {
    "minimapEnabled": true,
    "minimapShape": "rectangular",
    "minimapStyle": "classic",
    "minimapVisibility": "always",
    "minimapScale": 0.8,
    "minimapZoom": 1100,
    "showNorthBlip": false,
    "moveCompassDownWhenHidden": true,
    "minimapLayout": {
      "anchor": "bottom-left",
      "x": 1.6,
      "y": 78,
      "scale": 1,
      "opacity": 0.92,
      "color": "#2857C8",
      "hidden": false
    },
    "compassEnabled": true,
    "compassStyle": "minimal",
    "compassVisibility": "always",
    "compassFollowCamera": false,
    "compassBorderRadius": "slightly-rounded",
    "compassBgColor": "#0F1115",
    "compassShowBg": false,
    "compassBgOpacity": 0.78,
    "showStreet": true,
    "showZone": true,
    "showPostal": true,
    "showPostalDistance": false,
    "compassLayout": {
      "anchor": "bottom-left",
      "x": 1.6,
      "y": 70,
      "scale": 0.85,
      "opacity": 0.94,
      "color": "#2857C8",
      "hidden": false
    }
  },
  "weaponHud": {
    "style": "minimal",
    "enabled": true,
    "hideWhenUnarmed": true,
    "showAmmo": true,
    "showWeaponName": true,
    "showReloadIndicator": true,
    "borderRadius": "slightly-rounded",
    "bgColor": "#0E1014",
    "shadowColor": "#000000",
    "layout": {
      "anchor": "top-right",
      "x": 99.5,
      "y": 46,
      "scale": 0.9,
      "opacity": 0.95,
      "color": "#FFFFFF",
      "hidden": false
    }
  },
  "vehicleControls": {
    "enabled": true,
    "closeOnAction": false,
    "showUnavailableAsHidden": true
  },
  "performance": {
    "preset": "balanced"
  }
}
```

## Patrol Duty

Police, EMS and security RP with clear vitals and equipment.

**Placement:** Square-ring vitals in a left-side column above the map, tactical player info upper right, magazine HUD mid-right.

```json
{
  "schemaVersion": 1,
  "combat": {
    "enabled": false,
    "crosshairEnabled": false,
    "crosshair": "plus",
    "crosshairColor": "#53F7DB",
    "accent": "#38E4C6",
    "showStats": true,
    "normal": {
      "tactical": true,
      "effects": false,
      "sound": false,
      "feed": false,
      "duration": 1500,
      "volume": 35,
      "maxFeed": 4,
      "feedMs": 4500
    },
    "pvp": {
      "tactical": true,
      "effects": true,
      "sound": true,
      "feed": true,
      "duration": 1500,
      "volume": 35,
      "maxFeed": 4,
      "feedMs": 4500
    },
    "statusLayout": {
      "anchor": "bottom-left",
      "x": 4.4,
      "y": 87.6,
      "scale": 1,
      "opacity": 1,
      "color": "#EF4444",
      "hidden": false
    },
    "weaponLayout": {
      "anchor": "bottom-right",
      "x": 81,
      "y": 89,
      "scale": 1,
      "opacity": 1,
      "color": "#EF4444",
      "hidden": false
    },
    "minimapLayout": {
      "anchor": "top-left",
      "x": 1.5,
      "y": 5,
      "scale": 0.85,
      "opacity": 0.92,
      "color": "#FF4655",
      "hidden": false
    },
    "layouts": {
      "pvpTelemetry": {
        "anchor": "top-left",
        "x": 1.2,
        "y": 1.4,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      },
      "pvpLocation": {
        "anchor": "top-left",
        "x": 1.2,
        "y": 27,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      },
      "pvpStats": {
        "anchor": "top-left",
        "x": 85.5,
        "y": 1.6,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      },
      "pvpGang": {
        "anchor": "top-left",
        "x": 85,
        "y": 5.8,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      },
      "pvpFeed": {
        "anchor": "top-left",
        "x": 84.4,
        "y": 11,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      },
      "pvpKillBanner": {
        "anchor": "top-left",
        "x": 41.1,
        "y": 70,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      },
      "pvpCash": {
        "anchor": "top-left",
        "x": 91,
        "y": 84.4,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      },
      "pvpVoice": {
        "anchor": "top-left",
        "x": 1.2,
        "y": 87.6,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      },
      "pvpUtility": {
        "anchor": "top-left",
        "x": 4.4,
        "y": 82.4,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      }
    }
  },
  "general": {
    "speedUnit": "kmh",
    "distanceUnit": "meters",
    "timeFormat": "24h",
    "useRealTime": false,
    "hideInPauseMenu": true,
    "cinematicMode": false,
    "audioAlerts": true,
    "reducedMotion": false,
    "globalScale": 1
  },
  "playerStatus": {
    "enabled": true,
    "style": "square-ring",
    "orientation": "column",
    "borderRadius": "fully-rounded",
    "spacing": 0.7,
    "visibility": {
      "armor": "above-zero",
      "stamina": "in-use",
      "oxygen": "in-use",
      "stress": "above-zero"
    },
    "autoHideArmor": true,
    "autoHideStamina": true,
    "autoHideOxygen": true,
    "showHealth": true,
    "showArmor": true,
    "showHunger": true,
    "showThirst": true,
    "showStamina": true,
    "showStress": true,
    "showOxygen": true,
    "showVoice": false,
    "showRadio": false,
    "colors": {
      "health": "#EF4444",
      "armor": "#38BDF8",
      "hunger": "#F59E0B",
      "thirst": "#0EA5E9",
      "stamina": "#22C55E",
      "stress": "#A855F7",
      "oxygen": "#2DD4BF",
      "voice": "#2857C8",
      "radio": "#38BDF8"
    },
    "bgColors": {
      "health": "#17191E",
      "armor": "#17191E",
      "hunger": "#17191E",
      "thirst": "#17191E",
      "stamina": "#17191E",
      "stress": "#17191E",
      "oxygen": "#17191E",
      "voice": "#17191E",
      "radio": "#17191E"
    },
    "iconColors": {
      "health": "#FECACA",
      "armor": "#BAE6FD",
      "hunger": "#FDE68A",
      "thirst": "#BAE6FD",
      "stamina": "#BBF7D0",
      "stress": "#E9D5FF",
      "oxygen": "#99F6E4",
      "voice": "#BFDBFE",
      "radio": "#BAE6FD"
    },
    "thresholds": {
      "health": 100,
      "armor": 100,
      "hunger": 100,
      "thirst": 100,
      "stamina": 100,
      "stress": 100,
      "oxygen": 100,
      "voice": 100,
      "radio": 100
    },
    "layout": {
      "anchor": "center-left",
      "x": 1.6,
      "y": 21,
      "scale": 0.85,
      "opacity": 0.96,
      "color": "#2857C8",
      "hidden": false
    },
    "individualLayoutsEnabled": false,
    "itemLayouts": {
      "health": {
        "x": 2,
        "y": 92.5,
        "hidden": false
      },
      "armor": {
        "x": 6.2,
        "y": 92.5,
        "hidden": false
      },
      "hunger": {
        "x": 10.4,
        "y": 92.5,
        "hidden": false
      },
      "thirst": {
        "x": 14.6,
        "y": 92.5,
        "hidden": false
      },
      "stamina": {
        "x": 18.8,
        "y": 92.5,
        "hidden": false
      },
      "stress": {
        "x": 23,
        "y": 92.5,
        "hidden": false
      },
      "oxygen": {
        "x": 27.2,
        "y": 92.5,
        "hidden": false
      },
      "voice": {
        "x": 31.4,
        "y": 92.5,
        "hidden": false
      },
      "radio": {
        "x": 35.6,
        "y": 92.5,
        "hidden": false
      }
    }
  },
  "playerInfo": {
    "enabled": true,
    "layoutStyle": "tactical-stack",
    "borderRadius": "slightly-rounded",
    "bgColor": "#0E1014",
    "iconBgColor": "#1E222B",
    "textColor": "#F4F6F8",
    "iconColor": "#FFFFFF",
    "showCharacterName": true,
    "showServerId": true,
    "showJob": true,
    "showGrade": true,
    "showDuty": true,
    "showGang": false,
    "showGangGrade": true,
    "showCash": false,
    "showBank": false,
    "showBlackMoney": false,
    "showTime": true,
    "showServerLogo": true,
    "showServerName": true,
    "showAvatar": false,
    "avatarMode": "hidden",
    "avatarUrl": "",
    "showRadioChannel": true,
    "voiceIndicator": true,
    "voiceRangeMeter": true,
    "voiceHideSilent": false,
    "voiceAnimation": true,
    "voiceAlignment": "right",
    "voiceBorderRadius": "slightly-rounded",
    "voiceBgColor": "#0E1014",
    "voiceTextColor": "#FFFFFF",
    "voiceSpeakingColor": "#22C55E",
    "layout": {
      "anchor": "top-right",
      "x": 99.5,
      "y": 12,
      "scale": 0.9,
      "opacity": 0.95,
      "color": "#2857C8",
      "hidden": false
    },
    "logoLayout": {
      "anchor": "top-right",
      "x": 99.5,
      "y": 1.2,
      "scale": 0.85,
      "opacity": 1,
      "color": "#FFFFFF",
      "hidden": false
    },
    "nameLayout": {
      "anchor": "top-right",
      "x": 99.5,
      "y": 8.2,
      "scale": 0.85,
      "opacity": 1,
      "color": "#FFFFFF",
      "hidden": false
    },
    "individualLayoutsEnabled": false,
    "itemLayouts": {
      "voice": {
        "x": 85,
        "y": 2.5,
        "hidden": false
      },
      "identity": {
        "x": 81.5,
        "y": 6.2,
        "hidden": false
      },
      "serverId": {
        "x": 85.5,
        "y": 9.8,
        "hidden": false
      },
      "time": {
        "x": 90,
        "y": 9.8,
        "hidden": false
      },
      "job": {
        "x": 82,
        "y": 13.4,
        "hidden": false
      },
      "gang": {
        "x": 82,
        "y": 17,
        "hidden": false
      },
      "cash": {
        "x": 81,
        "y": 20.6,
        "hidden": false
      },
      "bank": {
        "x": 88.5,
        "y": 20.6,
        "hidden": false
      },
      "blackMoney": {
        "x": 91,
        "y": 24.2,
        "hidden": false
      }
    }
  },
  "vehicleHud": {
    "enabled": true,
    "presets": {
      "car": "twin-analog",
      "bike": "twin-analog",
      "bicycle": "cycle-computer",
      "boat": "boat-marine",
      "aircraft": "air-avionics",
      "train": "train-transit"
    },
    "showRpm": true,
    "showGear": true,
    "showFuel": true,
    "showEngineHealth": true,
    "showEngineTemperature": true,
    "showMileage": true,
    "showIndicators": true,
    "showSeatbelt": true,
    "showCruise": true,
    "showHandbrake": true,
    "showNitro": true,
    "showSpeedLimit": true,
    "overspeedAlert": true,
    "overspeedOffset": 10,
    "layout": {
      "anchor": "bottom-right",
      "x": 99.5,
      "y": 99.5,
      "scale": 0.95,
      "opacity": 0.96,
      "color": "#2857C8",
      "hidden": false
    },
    "categoryLayouts": {
      "bike": {
        "anchor": "bottom-right",
        "x": 99.5,
        "y": 99.5,
        "scale": 0.95,
        "opacity": 0.96,
        "color": "#2857C8",
        "hidden": false
      },
      "bicycle": {
        "anchor": "bottom-right",
        "x": 99.5,
        "y": 99.5,
        "scale": 0.95,
        "opacity": 0.96,
        "color": "#2857C8",
        "hidden": false
      },
      "boat": {
        "anchor": "bottom-right",
        "x": 99.5,
        "y": 99.5,
        "scale": 0.95,
        "opacity": 0.96,
        "color": "#2857C8",
        "hidden": false
      },
      "aircraft": {
        "anchor": "bottom-right",
        "x": 99.5,
        "y": 99.5,
        "scale": 0.95,
        "opacity": 0.96,
        "color": "#2857C8",
        "hidden": false
      },
      "train": {
        "anchor": "bottom-right",
        "x": 99.5,
        "y": 99.5,
        "scale": 0.95,
        "opacity": 0.96,
        "color": "#2857C8",
        "hidden": false
      }
    },
    "speedLimitLayout": {
      "anchor": "bottom-right",
      "x": 73,
      "y": 79,
      "scale": 0.8,
      "opacity": 0.96,
      "color": "#2857C8",
      "hidden": false
    }
  },
  "mapCompass": {
    "minimapEnabled": true,
    "minimapShape": "rectangular",
    "minimapStyle": "classic",
    "minimapVisibility": "always",
    "minimapScale": 0.95,
    "minimapZoom": 1100,
    "showNorthBlip": true,
    "moveCompassDownWhenHidden": true,
    "minimapLayout": {
      "anchor": "bottom-left",
      "x": 1.6,
      "y": 72,
      "scale": 1,
      "opacity": 0.92,
      "color": "#2857C8",
      "hidden": false
    },
    "compassEnabled": true,
    "compassStyle": "pill",
    "compassVisibility": "always",
    "compassFollowCamera": false,
    "compassBorderRadius": "slightly-rounded",
    "compassBgColor": "#0F1115",
    "compassShowBg": true,
    "compassBgOpacity": 0.78,
    "showStreet": true,
    "showZone": true,
    "showPostal": true,
    "showPostalDistance": true,
    "compassLayout": {
      "anchor": "bottom-left",
      "x": 1.6,
      "y": 64,
      "scale": 0.95,
      "opacity": 0.94,
      "color": "#38BDF8",
      "hidden": false
    }
  },
  "weaponHud": {
    "style": "tactical",
    "enabled": true,
    "hideWhenUnarmed": true,
    "showAmmo": true,
    "showWeaponName": true,
    "showReloadIndicator": true,
    "borderRadius": "slightly-rounded",
    "bgColor": "#0E1014",
    "shadowColor": "#000000",
    "layout": {
      "anchor": "top-right",
      "x": 99.5,
      "y": 46,
      "scale": 0.9,
      "opacity": 0.95,
      "color": "#F2F2F2",
      "hidden": false
    }
  },
  "vehicleControls": {
    "enabled": true,
    "closeOnAction": false,
    "showUnavailableAsHidden": true
  },
  "performance": {
    "preset": "balanced"
  }
}
```

## Street Driver

Sporty automotive layout with readable speed and navigation.

**Placement:** Map lower left, slanted status row lower center, modular player info upper right, prominent LCD Arc speedometer lower right.

```json
{
  "schemaVersion": 1,
  "combat": {
    "enabled": false,
    "crosshairEnabled": false,
    "crosshair": "plus",
    "crosshairColor": "#53F7DB",
    "accent": "#38E4C6",
    "showStats": true,
    "normal": {
      "tactical": false,
      "effects": false,
      "sound": false,
      "feed": false,
      "duration": 1500,
      "volume": 35,
      "maxFeed": 4,
      "feedMs": 4500
    },
    "pvp": {
      "tactical": true,
      "effects": true,
      "sound": true,
      "feed": true,
      "duration": 1500,
      "volume": 35,
      "maxFeed": 4,
      "feedMs": 4500
    },
    "statusLayout": {
      "anchor": "bottom-left",
      "x": 4.4,
      "y": 87.6,
      "scale": 1,
      "opacity": 1,
      "color": "#EF4444",
      "hidden": false
    },
    "weaponLayout": {
      "anchor": "bottom-right",
      "x": 81,
      "y": 89,
      "scale": 1,
      "opacity": 1,
      "color": "#EF4444",
      "hidden": false
    },
    "minimapLayout": {
      "anchor": "top-left",
      "x": 1.5,
      "y": 5,
      "scale": 0.85,
      "opacity": 0.92,
      "color": "#FF4655",
      "hidden": false
    },
    "layouts": {
      "pvpTelemetry": {
        "anchor": "top-left",
        "x": 1.2,
        "y": 1.4,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      },
      "pvpLocation": {
        "anchor": "top-left",
        "x": 1.2,
        "y": 27,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      },
      "pvpStats": {
        "anchor": "top-left",
        "x": 85.5,
        "y": 1.6,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      },
      "pvpGang": {
        "anchor": "top-left",
        "x": 85,
        "y": 5.8,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      },
      "pvpFeed": {
        "anchor": "top-left",
        "x": 84.4,
        "y": 11,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      },
      "pvpKillBanner": {
        "anchor": "top-left",
        "x": 41.1,
        "y": 70,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      },
      "pvpCash": {
        "anchor": "top-left",
        "x": 91,
        "y": 84.4,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      },
      "pvpVoice": {
        "anchor": "top-left",
        "x": 1.2,
        "y": 87.6,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      },
      "pvpUtility": {
        "anchor": "top-left",
        "x": 4.4,
        "y": 82.4,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      }
    }
  },
  "general": {
    "speedUnit": "kmh",
    "distanceUnit": "meters",
    "timeFormat": "24h",
    "useRealTime": false,
    "hideInPauseMenu": true,
    "cinematicMode": false,
    "audioAlerts": true,
    "reducedMotion": false,
    "globalScale": 1
  },
  "playerStatus": {
    "enabled": true,
    "style": "slant",
    "orientation": "row",
    "borderRadius": "fully-rounded",
    "spacing": 0.65,
    "visibility": {
      "armor": "above-zero",
      "stamina": "in-use",
      "oxygen": "in-use",
      "stress": "above-zero"
    },
    "autoHideArmor": true,
    "autoHideStamina": true,
    "autoHideOxygen": true,
    "showHealth": true,
    "showArmor": true,
    "showHunger": true,
    "showThirst": true,
    "showStamina": true,
    "showStress": false,
    "showOxygen": true,
    "showVoice": false,
    "showRadio": false,
    "colors": {
      "health": "#EF4444",
      "armor": "#38BDF8",
      "hunger": "#F59E0B",
      "thirst": "#0EA5E9",
      "stamina": "#22C55E",
      "stress": "#A855F7",
      "oxygen": "#2DD4BF",
      "voice": "#2857C8",
      "radio": "#38BDF8"
    },
    "bgColors": {
      "health": "#17191E",
      "armor": "#17191E",
      "hunger": "#17191E",
      "thirst": "#17191E",
      "stamina": "#17191E",
      "stress": "#17191E",
      "oxygen": "#17191E",
      "voice": "#17191E",
      "radio": "#17191E"
    },
    "iconColors": {
      "health": "#FECACA",
      "armor": "#BAE6FD",
      "hunger": "#FDE68A",
      "thirst": "#BAE6FD",
      "stamina": "#BBF7D0",
      "stress": "#E9D5FF",
      "oxygen": "#99F6E4",
      "voice": "#BFDBFE",
      "radio": "#BAE6FD"
    },
    "thresholds": {
      "health": 100,
      "armor": 100,
      "hunger": 100,
      "thirst": 100,
      "stamina": 100,
      "stress": 100,
      "oxygen": 100,
      "voice": 100,
      "radio": 100
    },
    "layout": {
      "anchor": "bottom-center",
      "x": 26,
      "y": 94,
      "scale": 0.9,
      "opacity": 0.96,
      "color": "#2857C8",
      "hidden": false
    },
    "individualLayoutsEnabled": false,
    "itemLayouts": {
      "health": {
        "x": 2,
        "y": 92.5,
        "hidden": false
      },
      "armor": {
        "x": 6.2,
        "y": 92.5,
        "hidden": false
      },
      "hunger": {
        "x": 10.4,
        "y": 92.5,
        "hidden": false
      },
      "thirst": {
        "x": 14.6,
        "y": 92.5,
        "hidden": false
      },
      "stamina": {
        "x": 18.8,
        "y": 92.5,
        "hidden": false
      },
      "stress": {
        "x": 23,
        "y": 92.5,
        "hidden": false
      },
      "oxygen": {
        "x": 27.2,
        "y": 92.5,
        "hidden": false
      },
      "voice": {
        "x": 31.4,
        "y": 92.5,
        "hidden": false
      },
      "radio": {
        "x": 35.6,
        "y": 92.5,
        "hidden": false
      }
    }
  },
  "playerInfo": {
    "enabled": true,
    "layoutStyle": "modular-grid",
    "borderRadius": "slightly-rounded",
    "bgColor": "#0E1014",
    "iconBgColor": "#1E222B",
    "textColor": "#F4F6F8",
    "iconColor": "#FFFFFF",
    "showCharacterName": true,
    "showServerId": true,
    "showJob": true,
    "showGrade": false,
    "showDuty": true,
    "showGang": false,
    "showGangGrade": true,
    "showCash": true,
    "showBank": true,
    "showBlackMoney": false,
    "showTime": true,
    "showServerLogo": true,
    "showServerName": true,
    "showAvatar": false,
    "avatarMode": "hidden",
    "avatarUrl": "",
    "showRadioChannel": true,
    "voiceIndicator": true,
    "voiceRangeMeter": true,
    "voiceHideSilent": false,
    "voiceAnimation": true,
    "voiceAlignment": "right",
    "voiceBorderRadius": "slightly-rounded",
    "voiceBgColor": "#0E1014",
    "voiceTextColor": "#FFFFFF",
    "voiceSpeakingColor": "#22C55E",
    "layout": {
      "anchor": "top-right",
      "x": 99.5,
      "y": 12,
      "scale": 0.9,
      "opacity": 0.95,
      "color": "#2857C8",
      "hidden": false
    },
    "logoLayout": {
      "anchor": "top-right",
      "x": 99.5,
      "y": 1.2,
      "scale": 0.85,
      "opacity": 1,
      "color": "#FFFFFF",
      "hidden": false
    },
    "nameLayout": {
      "anchor": "top-right",
      "x": 99.5,
      "y": 8.2,
      "scale": 0.85,
      "opacity": 1,
      "color": "#FFFFFF",
      "hidden": false
    },
    "individualLayoutsEnabled": false,
    "itemLayouts": {
      "voice": {
        "x": 85,
        "y": 2.5,
        "hidden": false
      },
      "identity": {
        "x": 81.5,
        "y": 6.2,
        "hidden": false
      },
      "serverId": {
        "x": 85.5,
        "y": 9.8,
        "hidden": false
      },
      "time": {
        "x": 90,
        "y": 9.8,
        "hidden": false
      },
      "job": {
        "x": 82,
        "y": 13.4,
        "hidden": false
      },
      "gang": {
        "x": 82,
        "y": 17,
        "hidden": false
      },
      "cash": {
        "x": 81,
        "y": 20.6,
        "hidden": false
      },
      "bank": {
        "x": 88.5,
        "y": 20.6,
        "hidden": false
      },
      "blackMoney": {
        "x": 91,
        "y": 24.2,
        "hidden": false
      }
    }
  },
  "vehicleHud": {
    "enabled": true,
    "presets": {
      "car": "lcd-arc",
      "bike": "lcd-arc",
      "bicycle": "cycle-computer",
      "boat": "boat-ribbon",
      "aircraft": "air-avionics",
      "train": "train-transit"
    },
    "showRpm": true,
    "showGear": true,
    "showFuel": true,
    "showEngineHealth": true,
    "showEngineTemperature": true,
    "showMileage": true,
    "showIndicators": true,
    "showSeatbelt": true,
    "showCruise": true,
    "showHandbrake": true,
    "showNitro": true,
    "showSpeedLimit": true,
    "overspeedAlert": true,
    "overspeedOffset": 10,
    "layout": {
      "anchor": "bottom-right",
      "x": 99.5,
      "y": 99.5,
      "scale": 1,
      "opacity": 0.96,
      "color": "#2857C8",
      "hidden": false
    },
    "categoryLayouts": {
      "bike": {
        "anchor": "bottom-right",
        "x": 99.5,
        "y": 99.5,
        "scale": 1,
        "opacity": 0.96,
        "color": "#2857C8",
        "hidden": false
      },
      "bicycle": {
        "anchor": "bottom-right",
        "x": 99.5,
        "y": 99.5,
        "scale": 0.95,
        "opacity": 0.96,
        "color": "#2857C8",
        "hidden": false
      },
      "boat": {
        "anchor": "bottom-right",
        "x": 99.5,
        "y": 99.5,
        "scale": 0.95,
        "opacity": 0.96,
        "color": "#2857C8",
        "hidden": false
      },
      "aircraft": {
        "anchor": "bottom-right",
        "x": 99.5,
        "y": 99.5,
        "scale": 0.95,
        "opacity": 0.96,
        "color": "#2857C8",
        "hidden": false
      },
      "train": {
        "anchor": "bottom-right",
        "x": 99.5,
        "y": 99.5,
        "scale": 0.95,
        "opacity": 0.96,
        "color": "#2857C8",
        "hidden": false
      }
    },
    "speedLimitLayout": {
      "anchor": "bottom-right",
      "x": 74,
      "y": 80,
      "scale": 1,
      "opacity": 0.96,
      "color": "#2857C8",
      "hidden": false
    }
  },
  "mapCompass": {
    "minimapEnabled": true,
    "minimapShape": "rectangular",
    "minimapStyle": "classic",
    "minimapVisibility": "always",
    "minimapScale": 0.9,
    "minimapZoom": 1100,
    "showNorthBlip": false,
    "moveCompassDownWhenHidden": true,
    "minimapLayout": {
      "anchor": "bottom-left",
      "x": 1.6,
      "y": 72,
      "scale": 1,
      "opacity": 0.92,
      "color": "#2857C8",
      "hidden": false
    },
    "compassEnabled": true,
    "compassStyle": "minimal",
    "compassVisibility": "always",
    "compassFollowCamera": false,
    "compassBorderRadius": "slightly-rounded",
    "compassBgColor": "#0F1115",
    "compassShowBg": true,
    "compassBgOpacity": 0.78,
    "showStreet": true,
    "showZone": true,
    "showPostal": true,
    "showPostalDistance": false,
    "compassLayout": {
      "anchor": "bottom-left",
      "x": 1.6,
      "y": 64,
      "scale": 0.95,
      "opacity": 0.94,
      "color": "#2857C8",
      "hidden": false
    }
  },
  "weaponHud": {
    "style": "minimal",
    "enabled": true,
    "hideWhenUnarmed": true,
    "showAmmo": true,
    "showWeaponName": true,
    "showReloadIndicator": true,
    "borderRadius": "slightly-rounded",
    "bgColor": "#0E1014",
    "shadowColor": "#000000",
    "layout": {
      "anchor": "top-right",
      "x": 99.5,
      "y": 46,
      "scale": 0.9,
      "opacity": 0.95,
      "color": "#FFFFFF",
      "hidden": false
    }
  },
  "vehicleControls": {
    "enabled": true,
    "closeOnAction": false,
    "showUnavailableAsHidden": true
  },
  "performance": {
    "preset": "balanced"
  }
}
```

## Executive Glass

Premium, subdued glass for business and social roleplay.

**Placement:** Capsule status row under the compact lower-left map, premium player info upper right, understated weapon HUD mid-right.

```json
{
  "schemaVersion": 1,
  "combat": {
    "enabled": false,
    "crosshairEnabled": false,
    "crosshair": "plus",
    "crosshairColor": "#53F7DB",
    "accent": "#38E4C6",
    "showStats": true,
    "normal": {
      "tactical": false,
      "effects": false,
      "sound": false,
      "feed": false,
      "duration": 1500,
      "volume": 35,
      "maxFeed": 4,
      "feedMs": 4500
    },
    "pvp": {
      "tactical": true,
      "effects": true,
      "sound": true,
      "feed": true,
      "duration": 1500,
      "volume": 35,
      "maxFeed": 4,
      "feedMs": 4500
    },
    "statusLayout": {
      "anchor": "bottom-left",
      "x": 4.4,
      "y": 87.6,
      "scale": 1,
      "opacity": 1,
      "color": "#EF4444",
      "hidden": false
    },
    "weaponLayout": {
      "anchor": "bottom-right",
      "x": 81,
      "y": 89,
      "scale": 1,
      "opacity": 1,
      "color": "#EF4444",
      "hidden": false
    },
    "minimapLayout": {
      "anchor": "top-left",
      "x": 1.5,
      "y": 5,
      "scale": 0.85,
      "opacity": 0.92,
      "color": "#FF4655",
      "hidden": false
    },
    "layouts": {
      "pvpTelemetry": {
        "anchor": "top-left",
        "x": 1.2,
        "y": 1.4,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      },
      "pvpLocation": {
        "anchor": "top-left",
        "x": 1.2,
        "y": 27,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      },
      "pvpStats": {
        "anchor": "top-left",
        "x": 85.5,
        "y": 1.6,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      },
      "pvpGang": {
        "anchor": "top-left",
        "x": 85,
        "y": 5.8,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      },
      "pvpFeed": {
        "anchor": "top-left",
        "x": 84.4,
        "y": 11,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      },
      "pvpKillBanner": {
        "anchor": "top-left",
        "x": 41.1,
        "y": 70,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      },
      "pvpCash": {
        "anchor": "top-left",
        "x": 91,
        "y": 84.4,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      },
      "pvpVoice": {
        "anchor": "top-left",
        "x": 1.2,
        "y": 87.6,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      },
      "pvpUtility": {
        "anchor": "top-left",
        "x": 4.4,
        "y": 82.4,
        "scale": 1,
        "opacity": 1,
        "color": "#FFFFFF",
        "hidden": false
      }
    }
  },
  "general": {
    "speedUnit": "kmh",
    "distanceUnit": "meters",
    "timeFormat": "24h",
    "useRealTime": false,
    "hideInPauseMenu": true,
    "cinematicMode": false,
    "audioAlerts": true,
    "reducedMotion": false,
    "globalScale": 1
  },
  "playerStatus": {
    "enabled": true,
    "style": "capsule",
    "orientation": "row",
    "borderRadius": "fully-rounded",
    "spacing": 0.9,
    "visibility": {
      "armor": "above-zero",
      "stamina": "in-use",
      "oxygen": "in-use",
      "stress": "above-zero"
    },
    "autoHideArmor": true,
    "autoHideStamina": true,
    "autoHideOxygen": true,
    "showHealth": true,
    "showArmor": true,
    "showHunger": true,
    "showThirst": true,
    "showStamina": true,
    "showStress": true,
    "showOxygen": true,
    "showVoice": false,
    "showRadio": false,
    "colors": {
      "health": "#EF4444",
      "armor": "#38BDF8",
      "hunger": "#F59E0B",
      "thirst": "#0EA5E9",
      "stamina": "#22C55E",
      "stress": "#A855F7",
      "oxygen": "#2DD4BF",
      "voice": "#2857C8",
      "radio": "#38BDF8"
    },
    "bgColors": {
      "health": "#17191E",
      "armor": "#17191E",
      "hunger": "#17191E",
      "thirst": "#17191E",
      "stamina": "#17191E",
      "stress": "#17191E",
      "oxygen": "#17191E",
      "voice": "#17191E",
      "radio": "#17191E"
    },
    "iconColors": {
      "health": "#FECACA",
      "armor": "#BAE6FD",
      "hunger": "#FDE68A",
      "thirst": "#BAE6FD",
      "stamina": "#BBF7D0",
      "stress": "#E9D5FF",
      "oxygen": "#99F6E4",
      "voice": "#BFDBFE",
      "radio": "#BAE6FD"
    },
    "thresholds": {
      "health": 100,
      "armor": 100,
      "hunger": 100,
      "thirst": 100,
      "stamina": 100,
      "stress": 100,
      "oxygen": 100,
      "voice": 100,
      "radio": 100
    },
    "layout": {
      "anchor": "bottom-left",
      "x": 1.6,
      "y": 92,
      "scale": 0.9,
      "opacity": 0.96,
      "color": "#2857C8",
      "hidden": false
    },
    "individualLayoutsEnabled": false,
    "itemLayouts": {
      "health": {
        "x": 2,
        "y": 92.5,
        "hidden": false
      },
      "armor": {
        "x": 6.2,
        "y": 92.5,
        "hidden": false
      },
      "hunger": {
        "x": 10.4,
        "y": 92.5,
        "hidden": false
      },
      "thirst": {
        "x": 14.6,
        "y": 92.5,
        "hidden": false
      },
      "stamina": {
        "x": 18.8,
        "y": 92.5,
        "hidden": false
      },
      "stress": {
        "x": 23,
        "y": 92.5,
        "hidden": false
      },
      "oxygen": {
        "x": 27.2,
        "y": 92.5,
        "hidden": false
      },
      "voice": {
        "x": 31.4,
        "y": 92.5,
        "hidden": false
      },
      "radio": {
        "x": 35.6,
        "y": 92.5,
        "hidden": false
      }
    }
  },
  "playerInfo": {
    "enabled": true,
    "layoutStyle": "gta6-vice",
    "borderRadius": "slightly-rounded",
    "bgColor": "#191A1B",
    "iconBgColor": "#1E222B",
    "textColor": "#F4F6F8",
    "iconColor": "#FFFFFF",
    "showCharacterName": true,
    "showServerId": true,
    "showJob": true,
    "showGrade": true,
    "showDuty": false,
    "showGang": false,
    "showGangGrade": true,
    "showCash": true,
    "showBank": true,
    "showBlackMoney": false,
    "showTime": true,
    "showServerLogo": true,
    "showServerName": true,
    "showAvatar": true,
    "avatarMode": "auto",
    "avatarUrl": "",
    "showRadioChannel": true,
    "voiceIndicator": true,
    "voiceRangeMeter": true,
    "voiceHideSilent": false,
    "voiceAnimation": true,
    "voiceAlignment": "right",
    "voiceBorderRadius": "slightly-rounded",
    "voiceBgColor": "#0E1014",
    "voiceTextColor": "#FFFFFF",
    "voiceSpeakingColor": "#22C55E",
    "layout": {
      "anchor": "top-right",
      "x": 99.5,
      "y": 12,
      "scale": 0.9,
      "opacity": 0.95,
      "color": "#2857C8",
      "hidden": false
    },
    "logoLayout": {
      "anchor": "top-right",
      "x": 99.5,
      "y": 1.2,
      "scale": 0.85,
      "opacity": 1,
      "color": "#FFFFFF",
      "hidden": false
    },
    "nameLayout": {
      "anchor": "top-right",
      "x": 99.5,
      "y": 8.2,
      "scale": 0.85,
      "opacity": 1,
      "color": "#FFFFFF",
      "hidden": false
    },
    "individualLayoutsEnabled": false,
    "itemLayouts": {
      "voice": {
        "x": 85,
        "y": 2.5,
        "hidden": false
      },
      "identity": {
        "x": 81.5,
        "y": 6.2,
        "hidden": false
      },
      "serverId": {
        "x": 85.5,
        "y": 9.8,
        "hidden": false
      },
      "time": {
        "x": 90,
        "y": 9.8,
        "hidden": false
      },
      "job": {
        "x": 82,
        "y": 13.4,
        "hidden": false
      },
      "gang": {
        "x": 82,
        "y": 17,
        "hidden": false
      },
      "cash": {
        "x": 81,
        "y": 20.6,
        "hidden": false
      },
      "bank": {
        "x": 88.5,
        "y": 20.6,
        "hidden": false
      },
      "blackMoney": {
        "x": 91,
        "y": 24.2,
        "hidden": false
      }
    }
  },
  "vehicleHud": {
    "enabled": true,
    "presets": {
      "car": "concentric-rail",
      "bike": "concentric-rail",
      "bicycle": "cycle-computer",
      "boat": "boat-marine",
      "aircraft": "air-avionics",
      "train": "train-transit"
    },
    "showRpm": true,
    "showGear": true,
    "showFuel": true,
    "showEngineHealth": true,
    "showEngineTemperature": true,
    "showMileage": true,
    "showIndicators": true,
    "showSeatbelt": true,
    "showCruise": true,
    "showHandbrake": true,
    "showNitro": true,
    "showSpeedLimit": true,
    "overspeedAlert": true,
    "overspeedOffset": 10,
    "layout": {
      "anchor": "bottom-right",
      "x": 99.5,
      "y": 99.5,
      "scale": 0.95,
      "opacity": 0.96,
      "color": "#2857C8",
      "hidden": false
    },
    "categoryLayouts": {
      "bike": {
        "anchor": "bottom-right",
        "x": 99.5,
        "y": 99.5,
        "scale": 0.95,
        "opacity": 0.96,
        "color": "#2857C8",
        "hidden": false
      },
      "bicycle": {
        "anchor": "bottom-right",
        "x": 99.5,
        "y": 99.5,
        "scale": 0.95,
        "opacity": 0.96,
        "color": "#2857C8",
        "hidden": false
      },
      "boat": {
        "anchor": "bottom-right",
        "x": 99.5,
        "y": 99.5,
        "scale": 0.95,
        "opacity": 0.96,
        "color": "#2857C8",
        "hidden": false
      },
      "aircraft": {
        "anchor": "bottom-right",
        "x": 99.5,
        "y": 99.5,
        "scale": 0.95,
        "opacity": 0.96,
        "color": "#2857C8",
        "hidden": false
      },
      "train": {
        "anchor": "bottom-right",
        "x": 99.5,
        "y": 99.5,
        "scale": 0.95,
        "opacity": 0.96,
        "color": "#2857C8",
        "hidden": false
      }
    },
    "speedLimitLayout": {
      "anchor": "bottom-right",
      "x": 74,
      "y": 80,
      "scale": 1,
      "opacity": 0.96,
      "color": "#2857C8",
      "hidden": false
    }
  },
  "mapCompass": {
    "minimapEnabled": true,
    "minimapShape": "rectangular",
    "minimapStyle": "classic",
    "minimapVisibility": "always",
    "minimapScale": 0.9,
    "minimapZoom": 1100,
    "showNorthBlip": false,
    "moveCompassDownWhenHidden": true,
    "minimapLayout": {
      "anchor": "bottom-left",
      "x": 1.6,
      "y": 72,
      "scale": 1,
      "opacity": 0.92,
      "color": "#2857C8",
      "hidden": false
    },
    "compassEnabled": true,
    "compassStyle": "pill",
    "compassVisibility": "always",
    "compassFollowCamera": false,
    "compassBorderRadius": "pill",
    "compassBgColor": "#191A1B",
    "compassShowBg": true,
    "compassBgOpacity": 0.78,
    "showStreet": true,
    "showZone": true,
    "showPostal": true,
    "showPostalDistance": false,
    "compassLayout": {
      "anchor": "bottom-left",
      "x": 1.6,
      "y": 64,
      "scale": 0.95,
      "opacity": 0.94,
      "color": "#2857C8",
      "hidden": false
    }
  },
  "weaponHud": {
    "style": "classic",
    "enabled": true,
    "hideWhenUnarmed": true,
    "showAmmo": true,
    "showWeaponName": true,
    "showReloadIndicator": true,
    "borderRadius": "slightly-rounded",
    "bgColor": "#191A1B",
    "shadowColor": "#000000",
    "layout": {
      "anchor": "top-right",
      "x": 99.5,
      "y": 46,
      "scale": 0.9,
      "opacity": 0.95,
      "color": "#FFFFFF",
      "hidden": false
    }
  },
  "vehicleControls": {
    "enabled": true,
    "closeOnAction": false,
    "showUnavailableAsHidden": true
  },
  "performance": {
    "preset": "balanced"
  }
}
```
