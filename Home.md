# Warband.pro Companion

Addon for [warband.pro](https://warband.pro). Answers "who do I play tonight" with real data.

Problem: Blizzard API gives 14 fields per character. No bags, bank, Warband bank, gold, currencies, vault, lockouts. This addon reads them in-game, exports one string, Warband.pro imports it. Return direction `wbc1!` brings a cleanup list back.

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

- `/warband` opens panel on Export tab, auto-selected
- `Ctrl+C` copies `wb1!...` (4-7 KB slim, 26 KB full for 6 characters)
- Warband.pro: hotkey `i` or click `[ Sync / Import ]` -> preview -> confirm
- `/warband junk` opens Import tab, paste `wbc1!` cleanup list, sell or disenchant

Single-character: `/warband copy current`
Debug: `/warband status`, `/warband clear <name>`

## What it captures

Bags, bank bags, reagent bank, Warband bank, gold, currencies with caps and earned this week, professions, mail count, auctions count, lockouts per boss, keystone, vault rows since 1.2.0, consumables cache, gear (equipped plus bag, bank, warbank with item string, ilvl, name, quality, bind state, class and subclass), talent loadout per spec.

Skipped: mounts, pets, toys full list, full recipe list, guild bank, best-in-bags ranking (site-side, not built).

## Why multi by default

You play normally. Addon snapshots on bag, bank, currency, vault events, throttled 0.5 seconds, scope-only so bag move does not rewalk bank. No extra step. Saturday you paste once, get 6 current. Missing characters stay stale, not deleted.

## How the site uses it

Import decodes in browser, confirms to D1, then reads back as facts:

- Vault progress behind weekly reset gate, now with rows that name threshold and difficulty, key in bag, phial count on raid line in Tonight Plan
- Gold, free bag and bank slots as sortable columns on `/characters`
- Warband gold total and bank credit line in camp inspector
- Account-wide currencies near cap warnings
- Item search: "where is my stuff" resolves name to ids against Blizzard Game Data, then matches locally. Numeric query works when Game Data is down
- Cleanup: `/gear` audits owned gear and emits `wbc1!` list, addon resolves live bags and offers Sell and Disenchant

Every value keeps its own section freshness. Fresh under 6 hours, aging under 3 days, stale beyond, never when section never seen.

## Files

Fourteen Lua files: `WarbandPro.toc`, `Init.lua`, `Store.lua`, `Scan.lua`, `Instances.lua`, `Gear.lua`, `Perf.lua`, `Bundle.lua`, `Export.lua`, `Import.lua`, `Junk.lua`, `UI.lua`, `Core.lua`, `Vendor/LibDeflate.lua`

## More

- Install details -> [[Installation]]
- In-game UI -> [[Usage]]
- Second-monitor flow -> [[Warband-Integration]]
- Site import -> [[Import]]
- Wire spec -> [[Contract]]
- Staleness -> [[Staleness]]
- FAQ -> [[Troubleshooting]]
