# Installation

## Stable (recommended)

Search "Warband.pro Companion" in your manager:

- **CurseForge** — ID `1660174` → [warband-pro-companion on CurseForge](https://www.curseforge.com/wow/addons/warband-pro-companion)
- **Wago** — set once project created (X-Wago-ID)
- **WoWI** — set once (X-WoWI-ID)

Managers that read CurseForge: CurseForge App, WowUp (CurseForge + Wago), Ajour, instawow.

Example with instawow:

```bash
instawow install https://www.curseforge.com/wow/addons/warband-pro-companion
# or while pre-release
instawow install github warband-pro/addon
```

## Manual zip (pre-release / CI artifact)

1. GitHub → repo `warband-pro/addon` → Actions → CI → latest green run on main
2. Artifacts → `WarbandPro-<sha>.zip` (54-58KB)
3. Unzip into `_retail_/Interface/AddOns/` → folder `WarbandPro`
4. In-game `/reload` (full restart needed if `WarbandPro.toc` changed)

## From source

```bash
git clone https://github.com/warband-pro/addon.git WarbandPro
mv WarbandPro _retail_/Interface/AddOns/
# then /reload in game
```

## Verify

- Addon list shows **Warband.pro Companion** (Toc Title wins, folder stays `WarbandPro` for SavedVariables)
- `/warband status` prints counts / len / lastSeen
- No minimap button by default — use Addon Compartment (top-right minimap) click, or `/warband`

## Updates

CurseForge app / WowUp auto-update. Manual installs: re-download zip. No settings to migrate — `WarbandProDB` stays.
