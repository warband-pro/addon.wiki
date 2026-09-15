# Warband.pro Integration

Blizzard Profile API: 14 fields. Warbandeer OpenAPI confirms 0 paths for vault, currency, gold, lockout, mail, bank, bag. Addon is the only source.

Goal: Warband.pro answers "who to play tonight" with location of gear, gold and consumables, usable lockouts, and cap warnings.

## Real use

Not once a month. Four to ten times per night, ambient.

1. Log out -> glance at second monitor -> `$ sync` -> API 1 minute fresh
2. Loot Spark / open Vault 3/8 to 4/8 / Warband bank 200 Crests / AH mail 20 Phials -> addon snaps in 0.5s, scope-only so bag move does not rewalk bank, no extra step
3. Tap to import -> game on primary monitor, web on second, press `i` or click Import. If clipboard holds `wb1!` from 10 seconds ago (you just did `/warband` `Ctrl+C`) -> auto-grab via `navigator.clipboard.readText()` inside click -> the paste submits itself, zero `Ctrl+V`. Otherwise the text area is focused and the paste you drop in submits itself too. Preview is a sentence, receipt reports what moved.
4. D1 upserts per character, missing characters stay stale, and a warband larger than one bundle names the remedy: "run `/warband copy 2` in game and paste that too". Pages accumulate, upsert never deletes.
5. Tonight Plan updates using fresh consumables and vault rows. Gear view shows owned upgrades and cleanup list; best-in-bags is its third view, ranked by your spec's stats.
6. The answer comes back -> one `wbc1!` string carries the clear-out list, the gear setups, and the talent build assignments. You paste it into the Import tab, the addon resolves live bags and offers Sell and Disenchant, draws each setup slot by slot, and equips under your click into an Equipment Manager set named for the spec. `/warband equip` without the window.

Saturday push: play Monday to Saturday, paste once before +12, all 6 current.

## What consumes it

After `wb1!` hits D1, `lib/addon-cache.ts` provides only D1 reader and `deriveFacts()` projects one CharacterObject to facts every surface reads:

- Tonight Plan: vault progress behind last reset gate, now with rows that name which slot grows and audit versus API, key in bag, phial count on raid line, level when ahead of API
- `/characters`: gold, free bag slots, free bank slots as sortable columns, each dotted from its own `seenAt`, level raises row data-level
- Character page bags section: mail row beside gold and bank. Items waiting, gold pending, soonest expiry, warn under 72 hours. A mailbox never opened reads "not opened yet", not empty. The wire carried mail since the first version; the character page is the first surface to read it.
- Camp inspector: warband gold with count it covers, warbank credit line "1h ago (by Vocnar)", account-wide currencies near cap
- Item search: per-item lists via `/api/addon/search`, rendered as filter on roster
- Gear: owned gear flat list plus cleanup verdicts, reads `n` name because app has no id to name lookup, reads `cls` `sub` because addon does not filter by wearability, reads slot to decide if subclass question is answerable. Owned gear carries its stat values so the site can rank it for best-in-bags; a suggested two-hander warns when it would empty the off hand.
- Talent builds: named saved loadouts per spec go out on the wire; the player assigns raid / mythic+ / delve per spec on the site and only the config ids cross back, resolved against the addon's own capture.

Facts never judge freshness. Consumer does. Tonight Plan discards vault before weekly reset. Roster still shows it dotted stale. Both correct for surface.

Vault rows since 1.2.0 are additive: absent from every bundle before, null means older than field. Rows let Tonight Plan say "one more heroic boss raises slot you already have" without hardcoded `[2,4,6]`, and catch API behind client.

Gear 1.3.0 additive: `n` `q` `b` `cls` `sub` on bag/bank/warbank entries only. `n` matters because app has no item lookup. `cls` `sub` exist because addon sends gear character cannot wear, site decides. Sub is subclass, slot says whether it is weight. Cloak reports 1 but is not cloth.

Correction 2026-08-23: no bag, bank, warbank gear reached wire between 1.1.0 and 1.3.0 because addon read icon where it meant equipLoc. Bundles from those versions carry gear that is 100 percent `where:"equipped"`. Site now detects that pair and tells addon needs update.

### Item search

Per-item lists `{id, count}` exist for this feature and explain why `MAX_DECODED_BYTES` is 1 MB not 25 KB.

Search resolves query not inventory:

1. Resolve words to ids against `/data/wow/search/item` on ClientCredentials token.
2. Match ids locally via `findItems()` pure.

Resolving query is one call per search and does not grow with warband. Resolving inventory would be one call per distinct id. Numeric query skips step one and is degradation path when Game Data unreachable.

Warbank counted once not per character. Hit stamped from containers matched in so bank-only hit uses `seenAt.bank`.

After import, rail dispatches `wb:import` and surfaces re-fetch. Block line stamped in place, receipt survives.

Warbank prune: `/warband clear` or `/warband optimize` keeps tabs and gold, drops `seenByGuid` and `seenByName` so UI never names a GUID that no longer has snapshot. Web keeps vault row under `warband_bank_cache`, attribution moves to next seer.

### The answer comes back

One `wbc1!` string from the site, pasted into the Import tab. It carries the clear-out list, the gear setups best-in-bags picked, and the talent build assignments.

Computes verdicts in browser over data already on the page, so threshold change recomputes with no round trip. No migration, preferences live in localStorage beside filter state.

Emits canonical JSON so fixture is golden vector. `wbc1!` is one entry per distinct item string, duplicates collapsed, because two items with same string are same item in every respect game exposes including uniqueID.

Addon matches on `s` only, walks live bags at display time. Verdict applies to every live match. String from another account matches nothing. Reader caps 40 KB input, 512 KB decoded.

## Sink

Top-right `MenuBar` `[ Sync / Import ]` on every route. Not tucked in Settings.

Mirrors ghost sync buttons inside blocks. Same `data-sync-all` handler found by `keys.ts` so they never disagree.

Bottom line: `API 12m · Addon 2h · Warbank 1d (by Vocnar)` is trust signal.

## Hotkeys

`1-4` routes, `i` import anywhere, `?` help. Scripts initialize from `astro:page-load` because `ClientRouter` does not re-execute.

## When data matters

- 0 Phials fresh -> hard block "hit auction house before raid"
- 0 Phials 5 days old (yellow) -> grey "per last import 5 days ago, verify" not block
- Vault addon often fresher than API if you just opened Vault on alt that API has not fetched, and rows audit difficulty when API disagrees
- Crests near cap -> warning
- Warband bank scattered, 47 Sparks across 3 characters -> consolidate
- 120 Phials in Warbank from Vocnar -> do not block Vocgrim +12, just "consolidate first"
- Level addon sees ding before logout, API does not until logout. `resolveLevel` takes max across three stores.

## Why not auto-upload

Trust. You paste to your own account. No background network. Streamer mode planned to collapse gold to dots.

## App files that reference this

- App `.wiki/wiki/topics/addon-import.md`
- `src/lib/warband-import.ts` pure decoder plus facts projection
- `src/lib/addon-cache.ts` only D1 reader
- `src/lib/cleanup.ts` verdicts pure, `encodeCleanupString` canonical
- `/api/addon/data` returns facts, never 401s
- `/api/addon/search` item search
- `src/components/Sync.astro` notes reload versus in-place
- `shell-model.md` section 10 explains why import was route, then overlay, now rail field
