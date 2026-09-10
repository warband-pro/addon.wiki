# Staleness

Site shows per-character dot and hover. Freshness lives per-section inside payload not on D1 row, because bundle pasted this minute can carry 9-day-old bank.

## Thresholds mirroring addon ns.dot() in init.lua

From `src/lib/warband-import.ts` same numbers both sides. If thresholds move, move both.

- Green fresh under 6 hours
- Yellow aging under 3 days
- Red stale beyond 3 days
- Grey never (stamp absent)

`character_addon_cache.fetched_at_ms` is "when user last pasted". Section dot is "how current is this section".

`seenAt.{lastSeen,bag,bank,reagentBank,warbank,currency,instance,vault,mail,auctions,profession,professionCooldown,gear,talents}` Unix seconds WoW `time()` and `GetServerTime()`. Web converts to milliseconds exactly once in `deriveFacts()`. Every consumer downstream holds ms and uses `freshnessMs()`. Mistake reading seconds as milliseconds lands in 1970 all stale. Milliseconds as seconds lands in year 56000 all fresh forever. Tests assert both.

Consumers share one map `freshnessVar()`. Rail receipt and roster columns agree what fresh looks like. Never is muted not warning because unknown is quiet. Painting it red would say wrong about bank nobody opened.

`currenciesNearCap()` only reads account-wide currencies and dedupes by id. Freshest reading wins. Weekly caps need reset gate `lastResetMs`. Lifetime cap reads from any stamp because wallet does not empty on Tuesday.

## Ui

- Site Inspector "Addon import" section
- Hover "Bags 2h ago, Bank 5d (open bank to refresh), Warbank 14d, Gear 3d, Talents 2h"
- Tonight Plan
  - 0 Phials fresh 20 minutes -> hard block "Hit auction house before raid"
  - 0 Phials 5 days old -> grey "Per last import 5 days ago verify" not block
- Preview table on import keeps old snapshot if character missing from bundle -> aging red, never deleted. Missing not gone.
- `/characters` level column uses `resolveLevel` max across API, camp snapshot, addon. Addon authoritative exactly once after ding before logout.

## Unknown versus zero

- Bank never opened -> omit -> UI "Not opened" not "0 free" (0 free reads as full, sends player to clear space they have)
- Consumables unknown until ID table filled -> absent not zero (Tonight Plan would hard block on 0)
- Gear never sent -> `gearCount:null` not 0. Gear empty but key present never occurs, addon omits key when none.
- Talents never seen -> absent, not empty array. Addon encoder emits empty table as `[]`, `normalizeTalents` treats non-object as absent.
- Vault rows null -> bundle older than field, never `[]`. Row with no threshold dropped.
- Rested experience -> `restXP` absent with `xpMax` present is a real zero, not unknown. The one exception: off the client `restXP` is nil whenever the character is not rested, so once the denominator exists the fraction is computable and empty means empty.

Data never deletes, stale lowers confidence.

## Warband bank trust

- Warbank seen 1 hour ago by Vocnar still present even if you exported from Voctara who did not open bank -> shared account-wide tabs.
- Dots "Warbank 1h (by Vocnar)" credit line.
- The root stamp is the walk past the banker, not the age of the contents: the client streams tab data one tab at a time, so a walk that delivered one tab of five stamps the whole vault just-checked unless each tab carries its own `seenAt`. The vault's age is its oldest tab, and the site says "3 of 5 tabs read" rather than one number.
- `partial` is true when an owned tab was never read; `tabsOwned` absent means the client would not say how many tabs the account bought, and then the site makes no completeness claim at all rather than guessing.
- Tabs account-wide `warband_bank_cache` one row per user, character `seenAt.warbank` per character for who last stood at banker.

## Freshness line why sink matters

Top-right `[ Sync / Import ]` bottom small `API 12m · Addon 2h · Warbank 1d (by Vocnar)` is immediate trust signal.

## Addon panel freshness

Export header `6 characters · freshest 12m · Warbank 1h (by Vocnar)` so you know before copying if content is stale.

## Sync consideration

Battle.net side `$ sync` refreshes roster, vitals, lockouts and reloads (deliberate, rail `$ sync` block is server-rendered, in-place would leave freshness readout stale). Addon import never reloads, only line stamped.

## Tested

- Vectors `v1-min.json` sanity, `v1-gear` with new fields, `v1-vault` rows, `wbc1-min` golden
- Manual: open bank -> export -> paste -> hover shows bank now fresh green, gear count updates, talents spec appears after switch
