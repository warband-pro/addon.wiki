# Contract wb1!

Law for addon Lua and web D1. Any field change bumps version and needs web importer update same day.

## Format

```
wb1! + base64url( raw-deflate( json ) )
```

No newline, single line. WoW EditBox is large but avoids whitespace.

- `wb0!` Camp DNA share URL, existing
- `wb1!` Inventory bundle (this repo v1): it also carries lockouts, gear, talents, vault rows, cooldowns, rested experience; additive rather than waiting on `wb2!`
- `wbc1!` Return direction, site to addon, added 1.4.0. One string since 1.8.0: clear-out list, gear setups, talent build assignments
- `wbg1!` Equip direction, added 1.6.0. The site stopped emitting it in 1.8.0 when its set folded into `wbc1!`; the addon still reads it so an old clipboard paste keeps working
- `wb2!` Reserved, unused

One envelope for 1 and 20 characters so decoder has no branch.

## Envelope v1

```json
{
  "v":1,
  "addon":"1.4.0",
  "exportedAt":1724001234,
  "gameVersion":"12.1.0",
  "interface":120100,
  "bundle":{"count":3,"freshestSeenAt":1724001200,"oldestSeenAt":1723980000},
  "warbandBank":{"seenAt":1723999000,"seenByGuid":"Player-...","seenByName":"Vocnar","gold":12345,"tabs":[[{"id":211493,"count":20}]]},
  "characters":[ ... ]
}
```

Each character carries guid, name, realm slug, faction, class, race file token (example `NightElf` not "Night Elf"), level, gold, bags and bank and reagent bank, mail and auctions, currencies and professions, instances and bosses (killed boolean in encounter order plus name), world bosses, keystone and runs and score, weekly vault map with rows, consumables rolled up (phial, potion, food, rune), gear and talents, plus seenAt stamps.

All `_at` times are Unix seconds UTC from `time()` (not milliseconds). Null if never seen. Web converts once in `deriveFacts()`.

- Bank never opened: `free=null`, `items=[]` -> unknown versus empty. UI prints "Not opened" not "0 free".
- Warband bank sits at payload root, not per character. Repeating five tabs across six characters cost about 22 KB because deflate 32 KB window cannot fold copies (measured). Each character still carries `seenAt.warbank` for dots, and `seenByName` is credit line "Warband Bank 1h ago (by Vocnar)". On clear or optimize, tabs and gold remain, attribution cleared so UI never names missing GUID.
- `currencies.maxQuantity` 0 = no cap, `weeklyMax` 0 = not weekly-capped. `earnedThisWeek` is how much of `weeklyMax` earned so far, gated on web weekly reset clock before trust.
- Consumables derived cache for Tonight Plan speed (fast lookup, no scan). Absent = unknown not zero, prevents hard block on 0 Phials when we did not look. `healthPotion` and `tempPotion` absent until id table filled.
- Items inventory only, no bonus IDs, no enchant, no sockets. `gear[]` carries that detail. Link optional behind `includeLinks`.
- `race` is `UnitRace` file token, not localized display. `NightElf` not "Night Elf", `Scourge` not "Undead".

## Gear and talents 1.1.0

Equipped gear needs no addon for enchants and bonus IDs. Blizzard Profile API already returns them. `gear[]` fills gap API cannot see: bag and bank items, plus equipped again so both halves compare from same snapshot.

```json
{"slot":1,"where":"equipped","id":212018,"ilvl":639,"s":"item:212018::::::::80:250::9:6:...:::"}
```

- `s` is item string verbatim, `|H`...`|h`, same substring SimC addon exports. Not decomposed. Full order in `docs/CONTRACT.md`.
- `where`: `equipped` | `bag` | `bank` | `warbank`. Never `reagent`.
- `slot`: 1-19, shirt 4 and tabard 19 excluded. Bag/bank items collapse pairs to one representative: ring to 11, trinket to 13, off-hand family to 17.
- Duplicates `{id,count}` stack in `bags[]` on purpose. Cheap after deflate.
- `talents{activeSpecID, specs[]}`. Only active spec loadout readable, so `specs[]` accumulates across switches. `loadout` is `C_Traits.GenerateImportString`, same as in-game Copy button.
- `/warband gear on|off` toggles export only. Stored data untouched.

## Gear 1.3.0 fields

Additive on `wb1!`, optional, bag/bank/warbank entries only. Equipped entries do not carry them because Profile API already has name and quality.

- `n`: display name, off same hyperlink `s` came from. Website has no item-id-to-name lookup, so without this cleanup row renders as bare id.
- `q`: numeric quality 0 Poor to 5 Legendary
- `b`: soulbound, emitted only when true, absence means not bound, matching `bags[].isBound`. BoE guard depends on that reading.
- `cls`: item class id, 2 Weapon, 4 Armor, `GetItemInfoInstant` position 6
- `sub`: item subclass id, `GetItemInfoInstant` position 7, verbatim and uninterpreted. For armor it is 1 Cloth to 4 Plate on eight slots that have weight, and cloak reports 1 as well which is not weight and not claim only cloth wearers may equip. Necks, rings, trinkets report 0. With `cls` this lets site call item unwearable by this class, and slot says whether question is answerable.

Sub is subclass, not armor weight, and slot is what tells them apart. Subclass 1 means Cloth on head, shoulders, chest, waist, legs, feet, wrists, hands. On slot 15 it means cloak, item every class wears. Addon sends what `GetItemInfoInstant` returned and interprets neither. Consumer that tests subclass against class proficiency must first check slot is one of eight, or it will call every cloak in plate wearer bags unwearable. Warband.pro did exactly that until 2026-08-23; verdict rides `wbc1!` back as disenchant, cost is destroyed item rather than wrong row.

Correction 2026-08-23: bag, bank, warbank gear never reached wire between 1.1.0 and 1.3.0. `ns.itemInfo` read icon where it meant equipLoc, so `EQUIPLOC_SLOT` missed every item and `Gear.Visit` returned early every time. Equipped gear unaffected, which is why nobody noticed. Fixed in 1.3.0 and pinned by `tools/gear-test.lua` (fixture puts valid equipLoc string in icon position).

## Weekly vault rows 1.2.0

Bucket carries summary, rows carry truth. Additive on `wb1!`, absent from every bundle before 1.2.0.

```json
"weeklyVault":{"raid":{"progress":2,"threshold":4,"unlocked":1,"slots":3,"rows":[{"t":2,"p":2,"l":14,"d":"Normal"},{"t":4,"p":2,"l":0},{"t":6,"p":2,"l":0}]}}
```

- `unlocked` is how many of three slots earned, `threshold` is next still reachable and absent once all three earned.
- Bucket keys from `Enum.WeeklyRewardChestThresholdType` as client shipped it, unknown types dropped.
- `rows[]`: `{t}` threshold, `{p}` progress, `{l}` level raw, `{d}` difficulty resolved. Three per bucket, about 90 bytes before deflate.
- Rules:
  - `l` means different per row: keystone level on `mplus`, difficulty id on `raid`. Do not compare across buckets.
  - `d` sent for `raid` only, and only when `GetDifficultyInfo` answered. Missing `d` is client declining, never assume LFR. Not sent on `mplus` because `GetDifficultyInfo(14)` returns "Normal" whether 14 is raid difficulty or +14 key; plausible wrong is worse than none.
  - `level` on `raid` bucket no longer sent. Max across rows whose ordering it does not own is wrong for difficulty ids: LFR 17 sorts above Mythic 16, so best could be worst. `rows[].d` is what reader wanted.

Vectors: `v1-vault.json` / `v1-vault.wb1` round-trip 705 B JSON to 476 B wire.

## Return direction wbc1! 1.4.0

Everything warband.pro has to say, since 1.8.0. Three sections per character (a fourth, `shop`, joined in 1.15.0, see Additions): `items` is the clear-out list, `gear` is the setups best-in-bags picked, `builds` is which saved talent build the player assigned to which kind of night. The prefix is `wbc1!` for history (it was the cleanup wire when named), and each section is saved by its own function, which skips a character whose section is absent rather than clearing it. Pasting a string that carries gear and no verdicts must not delete a clear-out list the player still wanted.

Until 1.8.0 the site handed back two strings from two pages: a `wbc1!` cleanup list and a `wbg1!` equip string, and a player doing half the trip ended up with a set and no cleanup list and nothing saying so. One button, one paste now. The addon's box already read either prefix, and the old client reads `items` exactly as before and never learns the rest exists.

Envelope identical to `wb1!` reversed: canonical JSON (no whitespace, keys sorted), raw deflate (no zlib header), base64url no padding, prefix `wbc1!`.

Payload:

```json
{
  "v":1,
  "generatedAt":1724000000,
  "chars":[{"guid":"Player-1-TEST","name":"Vocnar","items":[
    {"k":"de","id":221151,"s":"item:221151::...","r":"unusable","ilvl":610},
    {"k":"de","id":215135,"s":"item:215135::...","r":"gap","g":56,"ilvl":570}
  ]}]
}
```

- `v` format version 1, hard reject on different value
- `generatedAt` unix seconds, no expiry
- `chars[].guid` match key, `name` display only
- `items[].k` verdict: `sell`, `de`, `del`
- `items[].id` display and sanity check
- `items[].s` identity key, verbatim item string as addon sent it
- `items[].r` why: `gap` far below equipped, `unusable` wrong armor class, `dupe` already wearing this exact item (every copy in the bag is surplus), `dominated` another item in the same bags beats it on item level and on every stat at once. An unknown value displays as no reason at all, never rejected, so the site may add one without an addon release.
- `items[].g` item levels below equipped it would replace, only when `r` is `gap`. Not the same field as the gear set's `g` below.
- `items[].ilvl` own level, optional

**`gear`: the setups, since 1.8.0.** Nested, because `items` at character level has meant the clear-out list since 1.4.0 and one word must not mean two things:

```json
{"guid":"Player-1-TEST","name":"Vocnar",
 "items":[ ...the clear-out list... ],
 "gear":{
   "spec":103,"set":"Feral","items":[ ...the Feral setup... ],
   "sets":[
     {"spec":103,"set":"Feral","items":[ ... ]},
     {"spec":105,"set":"Restoration","items":[ ... ]}
   ]}}
```

One entry per spec the site solved; switching spec in game switches which set the Import tab offers. Inside, the shape is a `wbg1!` character entry verbatim, read by the same functions on both sides. A `gear` entry names real inventory slots (1-17 minus 4, uncollapsed, so `12` means finger 2: the one deliberate asymmetry with outbound `gear[]`, where the site solves exactly which twin a ring fills). Only slots that change ride the wire; everything already worn joins the Equipment Manager set for free at save time. Each item carries the site's estimated gain in tenths of a percent (`21` prints as `+2.1% est.`, display only, added 2026-09-07). The set is saved under the spec's own name with the spec's icon since 1.11.0.

**`builds`: which build for which night, since 1.8.0.** Three numbers, not three talent strings (the addon already holds every loadout's name and import string; what it does not know is which one the player calls their raid build):

```json
"builds":[{"spec":103,"raid":7,"mplus":8,"delve":9},{"spec":105,"raid":11}]
```

`raid` / `mplus` / `delve` are the config ids of the saved talent build, as `talents.specs[].loadouts[].id` sent them out. Absent means unassigned. An unknown key is ignored, not rejected.

Matching is by item string and nothing else. Wire carries no bag coordinates deliberately. Bag position captured at export time is stale by time string comes back. `C_Container.UseContainerItem` on slot that moved sells whatever is there now. Only way to be sure is to never carry coordinate.

`Junk.Resolve()` walks live bags at display time and matches on `s`. Verdict finds item it was written about, or finds nothing and panel says how many are no longer in bags. Coordinates come from walk that just happened, never from storage.

Verdict applies to every live match of its `s`. Website sends one entry per distinct string, duplicates collapsed before encoding, because two items with same item string are same item in every respect game exposes, including uniqueID field string itself carries.

String from another account matches nothing, panel says so. Guid simply does not appear in `WarbandProDB.chars`.

Reader caps: input wire 40 KB, decoded 512 KB, JSON nesting depth 16. `Import.JSONDecode` is hand-rolled strict, accepts exactly grammar `Bundle.JSON` emits, rejects trailing garbage, does not use `loadstring` (tools validate build fails if present).

Vectors: `wbc1-min.json` / `wbc1-min.wbc1` golden, byte-identical to what `cleanup.ts` emits. `wbg1-min` covers the equip-only wire.

## Equip direction wbg1!, 1.6.0

The gear set best-in-bags picked for a character, before 1.8.0 folded it into `wbc1!`. The site stopped emitting it in 1.8.0; the addon still reads it, so a string from a clipboard, a note, or a guild-chat scrollback from last week keeps working. Same envelope as everything else, its own prefix, versioning independently.

Payload is one set per character, exactly the shape now nested under `wbc1!`'s `gear` section above: `spec`, `set`, `items[]` with `slot` (real inventory slot, 1-17 minus 4, uncollapsed), `s` (the identity key, verbatim item string), `id`, `w` (where the site last saw it; powers the "in your bank" line when the item is not in the carried bags), and `g` (gain in tenths of a percent, display only).

## Additions since 1.8.0

All additive on `wb1!`. Absent means older than the field, never empty.

- **Pages.** The 20-character cap is per bundle, not per warband. `/warband copy` is the newest twenty, `/warband copy 2` the twenty before those. Since 1.19.0 the Export tab's `[ < ] [ > ]` arrows walk the same pages from the window; the slash commands are unchanged. `bundle.droppedOverCap` is how many characters are not in this bundle (absent, not zero, when it holds the whole warband). `bundle.page` / `bundle.pages` name the twenty and the count. The site upserts by `char_key` and never deletes a row a bundle omits, so pages accumulate into one roster.
- **Warbank tabs.** The root `warbandBank.seenAt` is the walk past the banker, not the age of the contents. The client streams tab data one tab at a time, so 1.8.0 merges tabs by `bagID` and adds `tabs[].seenAt` (when that tab was read), `tabsOwned` (how many the account bought; absent when the client would not say), and `partial` (`true` when an owned tab was never read; absent, never `false`). The vault's age is its oldest tab.
- **Stamp split.** `seenAt.reagentBank` split from `seenAt.bank` in 1.8.0: either container loading used to mark both fresh. `seenAt.professionCooldown` covers the trade-skill cooldown scan.
- **Profession cooldowns.** `professionCooldowns[]` is one row per recipe the client has told us has a cooldown. `readyTime` is absolute unix seconds like every other stamp, never a remaining count. A `readyTime` in the past means READY, which is the state worth reporting. `charges` / `maxCharges` ride charge-based cooldowns (the alchemy transmutes); `charges > 0` means usable now even while `readyTime` is still in the future. The list merges per `skillLineID`, not replaced, because the client answers for whichever profession window is open.
- **Rested experience.** `xp`, `restXP`, `xpMax` added in 1.12.0 as one field in three parts. `restXP` alone is a fraction wearing an absolute number (experience per level is not constant), so `xpMax` (`UnitXPMax`) is the denominator: `restXP / xpMax` is rested in levels, capped at 1.5 by the game. `restXP` is nil off the client whenever the character is not rested, so with `xpMax` present an absent `restXP` is a real zero, the one place absent is empty.
- **Item set id.** `gear[]` entries carry `set` since 1.15.0: the item's set id from `C_Item.GetItemInfo` position 16, on the five tier slots only (slot 1, 3, 5, 7, 10) and bag/bank/warbank entries only. Absence means not read (uncached item, older addon, or item in no set), never not tier. This is the only place the wire sees tier membership on items the character is not wearing, which is what lets the site offer a tier piece out of the bags.
- **Content-keyed setups.** `sets[].c` since 1.15.0: `raid`, `mplus` or `delve`, one key per kind of night. A spec can carry several setups because the site's sim walks price each kind of night separately and a raid kit and a key kit genuinely disagree. Omitted means the default entry for the spec (every string before 1.15.0). `/warband equip` with no argument uses the default; `/warband equip raid` (or `mplus`, `delve`) reads that night's kit and answers nothing rather than a different night's kit.
- **Shopping list.** `shop[]` since 1.15.0, the fourth section on `wbc1!`. Unlike the other three it names things the player does not own yet: gems and enchants to go and get, one row per gem or enchant with item id or enchantment id, count, the site's words for it, and the slots that want it. The addon can only ever display them, so a wrong match can take no action and the list needs none of the item-string discipline of the rest of the wire. Left click while the auction house is open browses for the item by name.
- **Trading post and housing decor at the payload root.** `tradingPost` since 1.15.0, `decor` since 1.16.0. Both are account-wide like `warbandBank`, so they sit beside it rather than on every character. `tradingPost` carries the tender balance (readable anywhere) plus the month's shelf and Traveler's Log activities (only once the trading post frame has been opened), stamped with `month` in `YYYY-MM`: the shelf is replaced wholesale on the first, so a stored list from another month reads as no offerings seen this month. `decor` carries `owned` (item ids, ascending and deduped) plus `unmatched` (owned entries the client gave no item id for, never counted as unowned). No Battle.net endpoint publishes decor ownership, so the client is the only source: a bad write cannot be refetched, and the site never blanks a paste that carries no sighting.
- **Vault reward items.** `weeklyVault` rows carry `r` since 1.15.0: the item the slot is offering, shaped like a `gear[]` entry but with no `where`. A vault reward is not something you own yet, so it must never reach the best-in-bags candidate pool. Sent only for a slot that is actually paying (`p >= t`); absent whenever the client declines. Since 1.22.0 the actual generated offer lives in `vaultChoices` below, and `r` is the example standing in for planning.
- **Two-handed weapons.** Owned gear flags two-handers so the site warns when a suggested weapon would empty the off hand.
- **Currency icons.** `currencies[].icon` since 1.17.0: the client's own icon file id for the currency, stored so the in-game grid can draw the icon the way the currency frame does. It is a file id, not a path, and means nothing off the WoW client; web ignores it. Additive in 1.17.0, absent from every entry an older version wrote.
- **Lockout rows name their difficulty.** `instances[]` rows carry `difficultyName` and `isRaid` since 1.17.1. `difficultyName` is the client's own localized label ("Heroic" on an English client); join on the numeric `difficulty`, never on this string. `isRaid` marks raid saves, the split a consumer otherwise cannot derive without a table of its own.
- **Keystone contract corrected.** Corrected 1.17.1: the document showed `keystone` with `where` and `itemID`, and `mythicPlusRuns[]` rows with `chestCount` and `completedAt`. None ever crossed the wire. `keystone` carries only `level`, `dungeonID`, `dungeonName`, and is absent when the character holds no key. `mythicPlusRuns[]` rows carry `mapID`, `level`, `timed`, `thisWeek`; `timed` is the client's own completed flag, not a comparison against the dungeon timer.
- **Consumables stopped splitting potions.** Since 1.21.2 health and temporary potions ride inside `potion`: the buckets are `Scan.Consumables` subclasses (flask, potion, food-drink, item-enhancement), and the contract names only what the scan actually emits. The old promise that `healthPotion` and `tempPotion` were absent until an id table was filled is retired; a reader never meets a field that stays "unknown".
- **Generated vault choices.** `vaultChoices[]` plus `vaultClaimedAt` since 1.22.0: what the Great Vault actually offered once the player opened it post-reset, read through `C_WeeklyRewards.GetItemHyperlink` from each activity's `rewards`, the same resolution the client's own frame uses. One entry per offer, at most nine, shaped like `rows[].r` with one field more: `b` names the bucket whose slot offered it. Three states: offers present and `vaultClaimedAt` absent means generated and unclaimed (the recommender's input); offers absent with `vaultClaimedAt` set means claimed (the addon clears the offers on the pass that observes the claim, an empty read alone destroys nothing); both absent means never opened this week. Item rewards only, no `where`, no currency, no keystone. Additive on `wb1!`; gate on the weekly reset like every other weekly field.

## Implementation gotchas

1. Not `LibDeflate:EncodeForPrint`. That uses own 6-bit alphabet neither Base64 nor Base64url, so swapping `+/` for `-_` cannot make `atob` readable. Addon carries real RFC 4648 Section 5 encoder (verified byte-for-byte against Node).
2. Raw deflate not zlib. `CompressDeflate` emits bare stream no header, `DecompressionStream('deflate')` rejects. Must use `'deflate-raw'` or `pako.inflateRaw` (six bytes difference if you switch to `CompressZlib`).

## Caps

- 20 characters max.
- 1 MB decoded not 25 KB. Measured: 1 full 39 KB JSON 8.6 KB wire, 6 154 KB / 26 KB, 20 474 KB / 73 KB. Enforced chunk-by-chunk during inflate not after (bomb guard).
- Validated `v==1`, array 1..20, each guid plus name plus `seenAt.lastSeen`.

Wire: LibDeflate level 9 to base64url strip `=` to prefix.

## Absent versus empty

- Section absent means never seen means unknown means grey, not delete.
- Character missing from bundle means not gone, old snapshot aging red.
- Consumables absent until the scan ran means absent not zero, preventing a hard block on a character never opened.
- `rows` null means bundle older than field, never `[]`. Row with no threshold dropped, not defaulted to 0. Empty set becomes null again.
- `b` absent on 1.3.0 bundle means not bound, BoE case worth money, cleanup must not quietly vendor. Guard dates bundle by `cls`, sent unconditionally on every bag entry by 1.3.0, so presence proves dialect in which missing `b` is statement; guard stands down for older bundle rather than guessing.

## Vectors

- `docs/contract/vectors/v1-min.json` / `v1-min.wb1`
- `v1-gear.json` / `v1-gear.wb1` one character, gear and 2-spec talents, now with `n` `q` `b` `cls` `sub`
- `v1-vault.json` / `v1-vault.wb1` vault rows, three per bucket
- `wbc1-min.json` / `wbc1-min.wbc1` cleanup return direction golden
- All checked by `node tools/vector.mjs`, regenerate with `--write`

## Warbank split

Root plus `warband_bank_cache` one row per user. Each character `seenAt.warbank` for dots. `seenByName` credit line. Clear or optimize drops attribution, not tabs.

## Versioning

Single `wb1!` version strict. Any field change bumps prefix and breaks paste if sides disagree. Web checks prefix first. Minor is new optional field, still reads old. Patch is addon only, shape same. `wbc1!` versions independently.

Spec lives in addon repo, enforced in app `src/lib/warband-import.ts`.
