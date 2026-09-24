# Warband.pro

Addon for [warband.pro](https://warband.pro). Answers "who do I play tonight" with real data.

Problem: Blizzard API gives 14 fields per character. No bags, bank, Warband bank, gold, currencies, vault, lockouts. This addon reads them in-game, exports one string, Warband.pro imports it. Return direction `wbc1!` brings the answer back: the clear-out list, the gear setups best-in-bags picked, and which saved talent build goes with which kind of night.

Retail Midnight 12.1 only. No network calls. Lightweight.

## Download

- GitHub Releases: [warband-pro/addon Releases](https://github.com/warband-pro/addon/releases) - works now
- CurseForge: [Warband.pro Companion](https://www.curseforge.com/wow/addons/warband-pro-companion) (ID 1660174) - uploaded, page 404s until moderation clears
- Wago: [Warband.pro Companion](https://addons.wago.io/addons/warband-pro-companion) (ID RNLkzbGo) - project exists, upload lands with next release
- WoWInterface: no project yet

```
Install -> Log characters -> /warband -> Ctrl+C -> Warband.pro Import -> Done
```

## Install

GitHub Releases -> `WarbandPro-v1.x.x.zip` -> unzip to `_retail_/Interface/AddOns/`

Store links above are the goal, not the current state. Use Releases until CurseForge moderation clears.

## Use

- `/warband` opens panel on To warband.pro tab, auto-selected
- `Ctrl+C` copies `wb1!...` (4-7 KB slim, 26 KB full for 6 characters)
- Warband.pro: hotkey `i` or click `[ Sync / Import ]` -> paste submits itself -> receipt names what moved
- `/warband import` opens From warband.pro tab, paste the `wbc1!` string back, sell or disenchant, equip a set with one click, `/warband equip` without the window

Single-character: `[ This character ]` button on the To warband.pro tab (1.19.0), or `/warband copy current`
Debug: `/warband status`, `/warband help`, `/warband clear <name>`

## What it captures

Bags, bank bags, reagent bank, Warband bank, gold, currencies with caps and earned this week, professions with trade-skill cooldowns, rested experience with the level it is a fraction of, mail count, auctions count, lockouts per boss, keystone, vault rows since 1.2.0, consumables cache, gear (equipped plus bag, bank, warbank with item string, ilvl, name, quality, bind state, class and subclass), talent loadout per spec with named saved builds.

Skipped: mounts, pets, toys full list, full recipe list, guild bank, best-in-bags ranking (site-side, not built into the addon; the site sends the answer back).

## Why multi by default

You play normally. Addon snapshots on bag, bank, currency, vault events, throttled 0.5 seconds, scope-only so bag move does not rewalk bank. No extra step. Saturday you paste once, get 6 current. Missing characters stay stale, not deleted.

## How the site uses it

Import decodes in browser, submits itself on paste, confirms to D1, then reads back as facts:

- Vault progress behind weekly reset gate, now with rows that name threshold and difficulty, the generated offer since 1.22.0, key in bag, phial count on raid line in Tonight Plan
- Gold, free bag and bank slots as sortable columns on `/characters`
- Warband gold total and bank credit line in camp inspector
- Account-wide currencies near cap warnings
- Item search: "where is my stuff" resolves name to ids against Blizzard Game Data, then matches locally. Numeric query works when Game Data is down
- Gear: owned gear flat list plus cleanup verdicts, reads `n` name because app has no id to name lookup, reads `cls` `sub` because addon does not filter by wearability, reads slot to decide if subclass question is answerable. Best-in-bags is the third view, ranked by your spec's stats; one `wbc1!` paste sends its setups, the clear-out list, and the talent build assignments back together.

Every value keeps its own section freshness. Fresh under 6 hours, aging under 3 days, stale beyond, never when section never seen.

## Files

Eighteen Lua files: `WarbandPro.toc`, `Init.lua`, `Store.lua`, `Scan.lua`, `Instances.lua`, `Cooldowns.lua`, `Gear.lua`, `Perf.lua`, `Bundle.lua`, `Export.lua`, `Import.lua`, `Junk.lua`, `GearSet.lua`, `Roster.lua`, `Theme.lua`, `UI.lua`, `Core.lua`, `Vendor/LibDeflate.lua`

## More

- Install details -> [[Installation]]
- In-game UI -> [[Usage]]
- Second-monitor flow -> [[Warband-Integration]]
- Site import -> [[Import]]
- Wire spec -> [[Contract]]
- Staleness -> [[Staleness]]
- FAQ -> [[Troubleshooting]]
