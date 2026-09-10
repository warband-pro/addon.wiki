# Troubleshooting

## Addon list missing

- Folder `_retail_/Interface/AddOns/WarbandPro/` has `WarbandPro.toc` with 17 files. Interface 120100 Retail Midnight.
- Keep folder `WarbandPro` for SavedVariables `WarbandProDB` orphan-free. TOC Title wins display: the addon list shows `Warband.pro`.

## /warband does nothing

- `/reload` (restart if TOC changed)
- `/warband status` for debug, shows gear line on or off, bundle size, last seen per section

## Panel will not open in combat

Expected. `InCombatLockdown()` blocks to avoid taint.

- Export tab: red bar "Cannot export in combat", queues reopen after `PLAYER_REGEN_ENABLED`
- Import tab: closes on combat, refused if you try to switch to it mid-fight. Secure buttons hold bag positions, position that moved is wrong item. Export tab stays because it holds no secure state.

## String empty length 0

Run `/warband status` first. It names reason on `bundle:` line.

**`bundle error: LibDeflate missing`** - affects v1.0.0 and v1.0.1, fixed after. Nothing you can configure around it. Panel says "Could not build the bundle" and box stays empty even with characters stored.

Cause: another addon registered LibDeflate through LibStub before ours loaded, so vendored copy returned early and never handed itself to addon. Common, LibDeflate ships inside lot of addons. Update to newest release.

**`bundle: wb1! 0 bytes`, characters stored 0** - nothing captured yet. Log character, open bags, bank, vault once. Snapshots are event-driven, throttled 0.5s, not timer.

## Curseforge 404

Project 1660174 uploaded successfully, page stays 404 until moderation clears after first upload. Use [GitHub Releases](https://github.com/warband-pro/addon/releases) meanwhile.

## Minimap button

Exists since 1.5.0, on by default. Click for the export string, right click for the Options tab, drag to move it round the ring. Off in the Options tab or `/warband minimap off`; the addon compartment entry stays as the way back in.

If it is missing: `/warband minimap on`, or the option got turned off. If it will not move, drag from the ring border, not the face.

## Warbank never refreshes

Need to open account bank frame on any alt to snapshot. Shared one row per account, tabs repeated avoided.

## Bank 0 free confused

Unknown versus empty: before fix empty reported 0 free (reads as full). Now "Not opened" if never opened. Open bank once.

## Toast "does not look like wb1!"

- You copied Camp DNA `wb0!` -> use Share tab import
- You copied cleanup `wbc1!` -> paste into `/warband junk`, not site import
- Otherwise re-copy `/warband` ensure highlighted -> `Ctrl+C` not drag

## Too large

Over 20 characters or over 1 MB decoded -> try `/warband copy current` single-character for stream test.

## No auto-upload

Trust. No network calls ever. Check TOC, verify code. Copy-only, you paste to own account.

## Freshness always red

App versus addon time mismatch. Addon Unix seconds WoW `time()`, web converts. PC clock skewed off UTC drifts. Check system clock.

## Warbank 1 hour by vocnar but exporting from voctara did it save

Yes, intentional. Shared account-wide. Seeing 1 hour by Vocnar valid when exporting from Voctara who did not open bank.

## 4-7 kb versus 26 kb

4-7 KB circulating is slim with no per-item lists. v1 full single 8.6 KB, 6 26 KB. Do not trust old README. Measured table in Contract doc.

## Heavy

No OnUpdate scanner only 0.5s scope-only. Saved under 200 KB for 6 characters. Memory under 2 MB.

## Gear missing from export

- `/warband gear off` was run at some point, check `/warband status`, gear line shows "(off)". `/warband gear on` restores it in next copy, no rescan needed, nothing captured was lost while off.
- Addon 1.1.0 to 1.2.x bug: no bag, bank, warbank gear reached wire at all. Bundles from those versions carry gear that is 100 percent `where:"equipped"`. Update addon, site detects pair `gearCount` non-zero plus `ownedGearCount` 0 and says addon needs update.
- Equipped gear already has enchants and bonus IDs from Blizzard Profile API, no addon needed for what is worn. Bag and bank gap is what addon closes.

## Cloak called cloth

Fixed 2026-08-23 both sides. Addon sent subclass raw, site read it as weight. Cloak reports subclass 1 but is not cloth, every class wears cloaks. Site now checks slot is one of eight armor slots before testing proficiency. If you saw plate character flagged with cloak unwearable, update app.

## Level wrong after ding

Fixed 2026-08-22 both sides. Addon scanned identity only on login and entering world, so leveling in open world and pasting without zoning exported old level. Now listens to `PLAYER_LEVEL_UP` and `PLAYER_LEVEL_CHANGED`. Site had no level on facts, `previewRows` only had it on confirm screen, so roster read stale API level. Facts now carry level, `resolveLevel` takes max across three stores.

## Cleanup string rejected

- `wbc1!` pasted into site import -> site says "paste into /warband junk, not here"
- `wb1!` pasted into addon Import tab -> addon says not valid, rejects, points at site import
- Grey rows: vendor trash found live, not sent. Website copy is as old as last paste.

## Sell button dark

Expected away from merchant. Row that changes shape when you walk up to vendor is harder to read than one that lights up. Dark means merchant not open. `Junk.Sell` checks merchant flag again on click, outside merchant would use item instead of selling.

## Disenchant button missing

Only for enchanters, only secure. Pool built once at first open, attributes re-baked out of combat. Nothing created during fight. If character is not enchanter, button absent.

## Auto junk at merchant did not open

`autoJunk` is off by default. Enable in Options tab or `/warband` options. Never auto-opens in combat, never over window already open, closes at `MERCHANT_CLOSED` unless you switched tabs meanwhile.

## Clipboard permission denied

HTTPS user gesture required. Click Import button inside click, not Enter auto. Firefox and Safari stricter -> fallback to text area `Ctrl+V`.

## Bag clean when addon never described it

Fixed 2026-08-22. Site called bag clean when addon never sent `gear[]` for that character, so it had no way to know if better piece was in bags. Now stands down when owned gear count is absent, distinct from 0.

## Upgrade column merging nothing better with bags never sent

Fixed. Upgrade column had two reasons to be empty, "nothing better" and "bags never described", collapsed into same empty. Now separate.

## Tests fail on node 18 deflate raw

Fixed. Node 18 does not ship `DecompressionStream('deflate-raw')` in test environment. Polyfill in `src/__tests__/setup-deflate.ts` via `pako.inflateRaw`.
