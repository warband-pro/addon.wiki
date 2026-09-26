# Import

## Location

- Left rail `$ import` field (280px rail, not route, not overlay)
- Top-right `[ Sync / Import ]` -> `Import addon (wb1!)`
- Settings -> Import (same decoder)
- Hotkey `i` anywhere. Opens rail tab if collapsed.

## Flow

1. Click Import or press `i`. Must be user gesture for `navigator.clipboard.readText()`.
2. If clipboard is `wb1!` length >10 -> auto-fill preview. Zero paste needed.
3. Otherwise text area focused "Paste wb1! here Ctrl+V".
4. **A paste is the whole gesture, since 2026-08-31.** The paste submits itself; Enter still works for a corrected string. The preview is a sentence, not a table: "6 characters, 1 over 3 days". A warband larger than one bundle names the remedy: "21 more characters not in that paste · run `/warband copy 2` in game and paste that too".
5. `POST /api/addon/import` `{ bundle:"wb1!..." }` -> D1 `character_addon_cache` and `warband_bank_cache` upsert per `user_id` + `char_key`. Pages accumulate: the 20-character cap is per bundle, and the import path upserts by `char_key` and never deletes a row a bundle omits.
6. Receipt: one line per character, printed in waves like `$` output, held 6 seconds, decayed in 4 steps, removed. **Since 2026-09-01 it reports progress, not arrival**: `raid vault slot 1 · level 79 -> 80`, at most two clauses, ranked so a vault slot outranks a gold delta. Gold is the fallback when nothing moved.
7. Nothing reloads. Only the block's own freshness line is stamped. Reload would discard the receipt (what the overlay version did).

## Paste First

Pasting before a camp is picked is the order the addon itself teaches: install, copy, paste, then pick. The import stores under the account either way, and three surfaces acknowledge it so the paste never reads as wasted.

- The setup card's third step renders done once an export has landed, and flips live on `wb:import` while the card is on screen.
- The import hint routes a camp-less paste onward to `/characters`.
- The `/characters` first-run line says the export is in.

With no camp, nothing can rank, so each note points onward to the camp.

## The Answer Goes Back

One `wbc1!` string, three sections per character, four since 1.15.0. The site answers the question the import raised, and the addon acts on it in game under the player's click.

- **Clear-out list** (`items`). `/gear` audits owned gear and emits the verdicts: `sell`, `de`, `del` with reasons `gap`, `unusable`, `dupe` (already wearing this exact item, every bag copy is surplus), `dominated` (another item in the same bags beats it on item level and every stat at once). The addon resolves verdicts against live bags by item string and offers Sell and Disenchant. Verdicts compute in the browser over data already on the page, so a threshold change recomputes with no round trip.
- **Gear setups** (`gear`). Best-in-bags is `/gear`'s third view: owned gear ranked by your spec's stats, one setup per spec solved. The set rides home in the same string, one entry per spec, and the addon's Import tab draws it slot by slot with where each piece is right now (`worn` / `in bags` / `in your bank`) and each piece's estimated gain. One `[Equip N & save set]` equips what is ready and saves an Equipment Manager set under the spec's own name. The site stopped emitting the standalone `wbg1!` equip string in 1.8.0; the addon still reads it so an old paste keeps working.
- **Talent builds** (`builds`). Named saved loadouts per spec go out on `wb1!`; the player assigns raid / mythic+ / delve per spec on the site, and only the three config ids cross back. The addon resolves them against its own capture.
- **Shopping list** (`shop`). Since 1.15.0: gems and enchants the player still has to buy, with quantity and which slots want each one. The gear panel appends the list under the set it is for; one click while the auction house is open browses for the item by name. Display only: nothing the addon owns yet, nothing it can act on.

Wire details for all three live in [[Contract]] under the return direction. `src/lib/cleanup.ts` holds verdicts pure and `encodeCleanupString()` canonical, so the `wbc1-min` vector is byte-identical to what the site emits.

## Validation

Client-side before D1 write. Since app 2.41.0 every rejection names the side to fix: the addon, the paste, or the site.

- Wrong box: a `wbc1!` or `wbg1!` string is told it belongs to the addon's From warband.pro tab (`/warband import`), not this box, which takes the export the addon makes (`wb1!`). A `wb0!` is told it is a camp share link, not an addon bundle.
- Wire ahead of the site: a newer bundle version than this site reads (`wb2!`) is told the site is behind the addon and will read it after its next update, never "update the addon". Only a wire older than the site reads points at the addon.
- Empty or damaged pastes say so and point at `/warband`: "paste the string from /warband first", "copy it again in game with /warband". A bundle with no characters says "log in on a character, then /warband".
- Over 20 characters or over 1 MB decoded: "Too large, try /warband copy current".
- Missing characters not deleted -> keeps old snapshot aging red. Staleness lowers confidence, never deletes.
- One character 39 KB JSON 8.6 KB wire, 6 154 KB / 26 KB, 20 cap 474 KB / 73 KB. 4-7 KB figure is slim with no per-item lists.

## Library

`src/lib/warband-import.ts` is pure, testable via Vitest, no DOM or D1:

- `WIRE_PREFIX='wb1!'`, `DNA_PREFIX='wb0!'`, `CLEANUP_PREFIX='wbc1!'`, `MAX_CHARACTERS=20`, `MAX_DECODED_BYTES=1_048_576`
- Base64url -> bytes -> `DecompressionStream('deflate-raw')` not `deflate` (zlib header addon does not emit, use raw or `pako.inflateRaw`)
- Throws on invalid input.

Web tests `src/__tests__/warband-import.test.ts`. Addon vectors `docs/contract/vectors/v1-min.wb1`, `v1-gear.wb1`, `v1-vault.wb1`, `wbc1-min.wbc1`.

## Facts Projection

Preview is rail-width decision about a paste that has not happened. Facts are what app reads after paste.

`warband-import.ts` exports:

- `freshness(seenSec, nowMs)` -> dot from seconds stamp.
- `freshnessMs(seenMs, nowMs)` -> same question from already converted milliseconds. `deriveFacts()` converts once so downstream holds ms only.
- `freshnessVar(dot)` -> token map. One map so rail receipt and roster columns agree.
- `deriveFacts(CharacterObject)` -> `AddonFacts` with level, gold, free slots, keystone, vault buckets with optional rows, consumables, currencies, gear counts, and `seenMs` in ms. Conversion seconds to ms happens exactly once here.
- `purse(facts, bankGold)` -> summed character gold plus bank gold with reported count.
- `currenciesNearCap(facts, {lastResetMs})` -> account-wide only, deduped by id, freshest reading wins, weekly caps dropped if before last reset.
- `findItems(characters, warbank, ids)` -> every stack of ids by character and container. Bank counted once, hit stamped from containers actually matched.

`lib/addon-cache.ts` is only D1 reader: `readAddonSnapshot(db, userId)` -> map of CharacterObject, warbank, importedAtMs. Degrades to empty on schema drift, never throws for drift. `GET /api/addon/data` returns facts, never calls Blizzard, never 401s.

Facts carry no policy. Whether nine day old vault may be shown is consumer decision. `tonight.ts` discards vault before reset, roster dots age and shows anyway. Both correct for surface.

### Vault Rows

Since addon 1.2.0, `weeklyVault` buckets carry optional `rows[]`. Each row is `{t}` threshold, `{p}` progress, `{l}` level raw, `{d}` difficulty name for raid only. Absent from every bundle before 1.2.0, so decoder treats null as older than field, never empty array. Row with no threshold dropped. Consumer must not resolve `l` itself, and must not compare `l` across buckets. Missing `d` is client declining, not unknown. This lets Tonight Plan say "one more heroic boss raises slot you already have" without hardcoded `[2,4,6]`.

### Generated Vault Choices

Since addon 1.22.0, characters also carry `vaultChoices[]` and `vaultClaimedAt` (types `AddonVaultChoice` in `warband-import.ts`). This is the actual generated offer after the player opened the Great Vault post-reset, one entry per offer (at most nine), shaped like a gear entry plus `b` naming the offering bucket. `vaultChoices` present with `vaultClaimedAt` absent means generated and unclaimed: the recommender's input. Offers absent with `vaultClaimedAt` set means claimed; both absent means never opened this week. Like every weekly field, gate it on the reset. Since app #313 the character page ranks these choices and names the pick; the example `r` on vault rows is for planning only and must not be ranked.

### Gear

Since addon 1.1.0, `gear[]` flat array per character, each entry `{slot, where, id, ilvl, s, n, q, b, cls, sub}`. Last five added 1.3.0, bag/bank/warbank only, optional. `n` is name because app has no item-id-to-name lookup. `cls` `sub` let site judge wearability because addon sends everything equip location allows. Sub is raw subclass, slot says whether it is armor weight. Cloak reports 1 but is not cloth.

Correction 2026-08-23: no bag/bank/warbank gear reached wire between 1.1.0 and 1.3.0. Bundles from those versions carry gear that is 100 percent `where:"equipped"`. Site detects that pair and tells addon needs update.

`previewRows()` reports `gearCount` and `ownedGearCount`. Null when key absent, distinct from 0. Pair of `gearCount` non-zero and `ownedGearCount` 0 is signature of 1.1.0-1.2.x bug.

`b` absent on 1.3.0 bundle means not bound, BoE case worth money. Guard dates bundle by `cls`, sent unconditionally on every bag entry by 1.3.0, so presence proves dialect in which missing `b` is statement.

### Held Key

`heldKeyLine(facts, lastResetMs)` prints the key the character is holding as a row draws it: `key +7 Dawnbreaker`, or `key +7` when the addon read a level but no dungeon name. It returns null three ways, deliberately the same answer on screen: no keystone in the bundle, no instance stamp behind it, or a stamp from before the last weekly reset. An absent `keystone` on the wire is a fact, not a gap: the addon answers the owned keystone, and the weekly reset hands every character a new one, so last week's +7 is a claim about a key that no longer exists. The two stamps behind "no key" (never scanned versus looked and found nothing) must both stay null, never drawn as a key.

## Item Search

Where is my stuff is feature per-item lists exist for, and reason `MAX_DECODED_BYTES` is 1 MB.

Addon stores `{id, count}` with no name. Name search is two steps, only first touches network:

1. Resolve words to ids against `/data/wow/search/item` on ClientCredentials token. Region independent on oauth.battle.net.
2. Match ids against stored bags, bank, reagent bank, warbank tabs via `findItems()`. Pure, in `warband-import.ts`.

Resolving query not inventory is why it is affordable. Full warband holds thousands of stacks across hundreds of ids. Resolving inventory would be one call per item. Resolving query is one per search and does not grow with warband.

Numeric query skips step one. That is degradation path. When Game Data unreachable route returns `nameSearch: 'unavailable'` and UI says "name lookup unavailable, search by item id" rather than empty warband.

Counting rules:

- Warbank counted once, not per character. One vault, same reason it has own table.
- Hit stamped from containers matched in. Bank-only hit takes `seenAt.bank` never borrows bag stamp.

Filter composes with other predicates on `/characters`. `held` is SortKey excluded from persisted sort keys so restoring sort over absent column cannot show every row reading 0.

## Cleanup Return

Covered in The Answer Goes Back above. Site sends one entry per distinct item string, duplicates collapsed. Addon matches on `s` only, walks live bags at display time, never carries coordinates. `wbc1!` 40 KB input cap, 512 KB decoded, JSON depth 16.

### Warbank

The root `warbandBank.seenAt` answers "when did somebody last stand at the banker", not how fresh the tabs are. The client streams tab data one tab at a time, so the first walk after a banker opens can deliver one tab of five. `vaultCoverage()` in `warband-import.ts` projects three additive fields: `tabs[].seenAt` (when that tab was read), `tabsOwned` (how many the account bought; absent means the client would not say), and `partial` (true when an owned tab was never read). The vault's age is its oldest tab. The import receipt says "3 of 5 tabs read", and `/data`'s item search qualifies a miss with it: "no phials anywhere in the warband" about a vault whose tabs were never opened is the same class of lie as reporting an empty warband when name lookup is down.

### Rested

Since addon 1.12.0 the wire carries `xp`, `restXP`, and `xpMax` as one field in three parts. `restXP` is a fraction wearing an absolute number (experience per level is not constant), so `xpMax` is the denominator and `restXP / xpMax` is rested in levels. `restXP` is nil off the client whenever the character is not rested, so with `xpMax` present an absent `restXP` is a real zero: the one place in this projection where absent is empty.

### Talents and Professions Merge

An import upserts by `char_key`; merging two observations of the same section follows the data, not the bundle. Talents merge by newest observation, professions by max. The site no longer claims equipped gear carries what the wire sends. The claim was retracted because `gear[]` is the source, not Blizzard's equipment document.

## Announce

Rail dispatches `wb:import` on success and surfaces that read facts re-fetch. Nothing reloads still holds for block, but camp plan left showing pre-import advice is worse than reorder. This is one moment reorder under cursor is not surprise. It is what user pressed enter to cause. Announced not reached for, because rail has no business knowing which surface is mounted.

## Parser Hazard

Any element whose raw text begins with `//` inside Astro expression is deleted from output silently. Compiler reads `//` as line comment. No error.

Fix: never write literal `//` in `.cmt` text. Mark is `.cmt::before` CSS. Literal doubles when rendered and deletes when absent. Always defect.

## Clipboard

- HTTPS and user gesture required. Warband.pro is HTTPS so Chrome and Edge work.
- Never polling `readText`, only inside click.
- Do not auto-submit. User confirms after seeing staleness.
- Firefox and Safari stricter -> fallback to text area `Ctrl+V`.

## Tonight Plan

After confirm, scorer re-reads consumables rollup (`tonight.ts`, `warband-import.ts` types). Freshness changes block to grey text. Vault rows let it name which slot grows on next boss, and warn when API vault is pull behind. Gear owned count and cleanup warnings feed gear view.

Level from addon is only store that can know about ding before logout, authoritative exactly once, never on own. `resolveLevel` max across three stores.
