# Contract wb1!

Law for addon Lua and web D1. Any field change bumps version and requires web importer update same day.

## Format

```
wb1! + base64url( raw-deflate( json ) )
```

No newline, single line. WoW EditBox is large but avoids whitespace.

- `wb0!` Camp DNA share URL, existing
- `wb1!` Inventory, lockouts, gear, talents, vault rows, this repo v1
- `wb2!` Reserved, unused

One envelope for 1 and 20 characters so decoder has no branch.

## Envelope v1

```json
{
  "v":1,
  "addon":"1.2.0",
  "exportedAt":1724001234,
  "gameVersion":"12.1.0",
  "interface":120100,
  "bundle":{"count":3,"freshestSeenAt":1724001200,"oldestSeenAt":1723980000},
  "warbandBank":{"seenAt":1723999000,"seenByGuid":"Player-...","seenByName":"Vocnar","gold":12345,"tabs":[[{"id":211493,"count":20}]]},
  "characters":[ ... ]
}
```

Character fields: guid, name, realm slug, faction, class, race file token, level, gold, bags[], bank[], reagentBank, mail, auctions, currencies[], professions[], instances[], bosses killed boolean in encounter order plus name, world bosses[], keystone{}, runs[], score, weekly Vault map with rows, consumables rolled up phial/potion/food/rune, gear[], talents{}, seenAt stamps.

All `_at` times are Unix seconds UTC from `time()`, not milliseconds. Null if never seen. Web converts once in `deriveFacts()`.

- Bank never opened: `free=null`, `items=[]` -> unknown versus empty. UI prints "Not opened" not "0 free".
- Warband bank sits at payload root, not per character. Repeating five tabs across six characters cost about 22 KB because deflate 32 KB window cannot fold copies. Each character still carries `seenAt.warbank` for dots, and `seenByName` is the credit line "Warband Bank 1h ago (by Vocnar)". On `/warband clear` or `/warband optimize`, tabs and gold remain, attribution is cleared so UI never names a GUID that no longer has a snapshot.
- `currencies.maxQuantity` 0 = no cap, `weeklyMax` 0 = not weekly-capped. `earnedThisWeek` is how much of `weeklyMax` earned so far, gated on web weekly reset clock before trust.
- Consumables derived cache for Tonight Plan speed. Absent = unknown not zero, prevents hard block on 0 Phials when we did not look. `healthPotion` and `tempPotion` absent until id table filled.
- Items inventory only, no bonus IDs, no enchant, no sockets. `gear[]` carries that detail. Link optional behind `includeLinks`.
- `race` is `UnitRace` file token, not localized display. `NightElf` not "Night Elf", `Scourge` not "Undead".

## Gear and talents (1.1.0)

Equipped gear needs no addon for enchants and bonus IDs. Blizzard Profile API already returns them. `gear[]` fills the gap the API cannot see: bag and bank items, plus equipped again so both halves compare from same snapshot.

```json
{"slot":1,"where":"equipped","id":212018,"ilvl":639,"s":"item:212018::::::::80:250::9:6:...:::"}
```

- `s` is item string verbatim, `|H`...`|h`, same substring SimC addon exports. Not decomposed. Full order in `docs/CONTRACT.md`.
- `where`: `equipped` | `bag` | `bank` | `warbank`. Never `reagent`.
- `slot`: 1-19, shirt 4 and tabard 19 excluded. Bag/bank items collapse pairs to one representative: ring to 11, trinket to 13, off-hand family to 17.
- Duplicates `{id,count}` stack in `bags[]` on purpose. Cheap after deflate.
- `talents{activeSpecID, specs[]}`. Only active spec loadout readable, so `specs[]` accumulates across switches. `loadout` is `C_Traits.GenerateImportString`, same as in-game Copy button.
- `/warband gear on|off` toggles export only. Stored data untouched.

## Weekly vault rows (1.2.0)

Bucket carries summary, rows carry truth. Additive on `wb1!`, absent from every bundle before 1.2.0.

```json
"weeklyVault":{"raid":{"progress":2,"threshold":4,"unlocked":1,"slots":3,"rows":[{"t":2,"p":2,"l":14,"d":"Normal"},{"t":4,"p":2,"l":0},{"t":6,"p":2,"l":0}]}}
```

- `unlocked` is how many of three slots earned, `threshold` is next still reachable and absent once all three earned.
- Bucket keys from `Enum.WeeklyRewardChestThresholdType` as client shipped it, unknown types dropped.
- `rows[]`: `{t}` threshold, `{p}` progress, `{l}` level raw, `{d}` difficulty resolved. Three per bucket, about 90 bytes before deflate.
- Summary fields are summary of rows, and collapse was lossy: bucket only carries next threshold, so thresholds of earned slots were gone, and "one more heroic boss raises slot you already have" could not be said without hardcoded `[2,4,6]`.
- Rules:
  - `l` means different per row: keystone level on `mplus`, difficulty id on `raid`. Do not compare across buckets.
  - `d` sent for `raid` only, and only when `GetDifficultyInfo` answered. Missing `d` is client declining, never assume LFR. Not sent on `mplus` because `GetDifficultyInfo(14)` returns "Normal" whether 14 is raid difficulty or +14 key, plausible wrong is worse than none.
  - `level` on `raid` bucket no longer sent. Max across rows whose ordering it does not own is wrong for difficulty ids: LFR 17 sorts above Mythic 16, so best could be worst. `rows[].d` is what reader wanted.

Vectors: `v1-vault.json` / `v1-vault.wb1` round-trip 705 B JSON to 476 B wire.

## Implementation gotchas

1. Not `LibDeflate:EncodeForPrint`. That uses own 6-bit alphabet neither Base64 nor Base64url, swap `+/` for `-_` cannot make `atob` readable. Addon carries real RFC 4648 Section 5 encoder.
2. Raw deflate not zlib. `CompressDeflate` emits bare stream no header, `DecompressionStream('deflate')` rejects. Must use `'deflate-raw'` or `pako.inflateRaw`.

## Caps

- 20 characters max.
- 1 MB decoded not 25 KB. Measured: 1 full 39 KB JSON 8.6 KB wire, 6 154 KB / 26 KB, 20 474 KB / 73 KB. Enforced chunk-by-chunk during inflate not after.
- Validated `v==1`, array 1..20, each guid plus name plus `seenAt.lastSeen`.

Wire: LibDeflate level 9 to base64url strip `=` to prefix.

## Absent versus empty

- Section absent means never seen means unknown means grey, not delete.
- Character missing from bundle means not gone, old snapshot aging red.
- Consumables absent until id table filled means absent not zero.
- `rows` null means bundle older than field, never `[]`. Row with no threshold dropped, not defaulted to 0. Empty set becomes null again.

## Vectors

- `docs/contract/vectors/v1-min.json` / `v1-min.wb1`
- `v1-gear.json` / `v1-gear.wb1` - one character, gear and 2-spec talents
- `v1-vault.json` / `v1-vault.wb1` - vault rows, three per bucket
- All checked by `node tools/vector.mjs`, regenerate with `--write`

## Warbank split

Root plus `warband_bank_cache` one row per user. Each character `seenAt.warbank` for dots. `seenByName` credit line. Clear or optimize drops attribution, not tabs.

## Versioning

Single `wb1!` version strict. Any field change bumps prefix and breaks paste if sides disagree. Web checks prefix first. Minor is new optional field, still reads old. Patch is addon only, shape same.

Spec lives in addon repo, enforced in app `src/lib/warband-import.ts`.
