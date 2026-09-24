# Usage

## Copy

```
/warband                # panel, To warband.pro tab
/warband roster          # panel, Roster tab, the grid
/warband import          # panel, From warband.pro tab, clear-out list plus gear sets (also junk)
/warband options        # panel, Options tab
/warband equip          # equip stored set for current spec, no window
/warband equip raid|mplus|delve   # the set for that kind of night
/warband help           # this list, in game
/warband copy           # bundle wb1! multi-character default
/warband copy 2         # next twenty, for warbands over 20 characters
/warband copy current   # one character
/warband status         # counts, bundle size, per-section ages, failures
/warband clear <name>
/warband optimize        # prune characters not seen 90d
/warband gear on|off     # export gear or not, captured data kept either way
/warband perf            # scan timing, containers and slots walked, cache stats
```

Flow: `/warband` -> auto-focused and highlighted -> `Ctrl+C`. `Esc` closes.

## UI

One frame, `WarbandProFrame`, four tabs under a title band: Roster, To warband.pro, From warband.pro, Options. The middle two still do what their old names said: export and import. `/warband` and the compartment open To warband.pro, `/warband roster` opens Roster, `/warband import` (also `junk`) opens From warband.pro, `/warband options` opens Options. Since 1.25.0 the toggle keybind closes the window as well as opening it, even while a text box has the caret. Esc closes via `UISpecialFrames`, window drags, clamps to screen.

Since 1.23.0 the window wears a flat Plumber-style look: near-black warm-brown ground, thin bronze hairlines, a 30px title band with the tab row under it, text-only tabs (white active with an underline bar, gold idle), plaque section headers, a gold divider under the header, flat buttons and checkboxes that light under the mouse. All drawn from Blizzard textures, font objects, and this addon's own `Theme.lua` builders. No Plumber art or code ships. The templates still drive behavior (`ButtonFrameTemplate` for chrome, `PanelTabButtonTemplate`, `InputBoxTemplate`, `UIPanelScrollFrameTemplate`); `Theme.lua` hides their box art and draws flat over it, so a Blizzard rename costs the paint and never the widget. Inherits UI scale and font scale.

No Ace, no LibStub registration. Minimap button since 1.5.0, hand-built with no library. Mixin calls guarded.

### Roster Tab

Added 1.9.0. The grid: every character across the top, the rows answer the question the grid exists for: which character to swap to, for what activity. Groups in order: this week (vault buckets, keystone, m+ score), lockouts, currencies, cooldowns, from warband.pro, with the warbank line as the footer.

Professions and pockets lost their rows in 1.20.1. A skill number and a bag count do not answer the swap question, and seventeen of them pushed the groups that do below the fold. Both are still captured and both still go out on `wb1!`; the site reads them, the grid no longer draws them. Gold survives as the column header figure, where it costs no row.

Characters are columns and tracked things are rows, because the question is which of them still has this, and that reads across. Absent draws an empty cell, never a zero: a blank column means nobody looked, not nothing there. A row nobody has a value for is not drawn, with one exception: the season's currencies are pinned past that test, so a coffer key row reads `0` instead of disappearing. Zero coffer keys before a delve night is itself the signal. Every number went through `ns.safe` on the way into the DB, so the grid cannot throw in the middle of a raid.

Click a group's label and its rows fold away, header stays with the count it is holding. Since 1.21.1 labels are grey and values are white: the number in the cell is the brightest thing in the frame, and the words around it step out of the way. Group headers draw in grey with the stripe carrying the separation, which reads as structure rather than as data or something switched off. Numbers sit right-justified in their cells, labels stay left, so a column of lockout counts reads straight down. Digits are tabular, in the client's own number face. Currency rows are this season's, at cap is red. Since 1.19.1 the group leads with what you are losing: a currency at its cap goes first, then the warnings (90% of a cap, this week's allowance already earned), then the rest in name order. The header counts them, `currencies · 2 at cap`, so the question of whether to go spend something is answered by the label rather than a scan down the column. An option shows every currency instead; the header counts those left out too (`currencies · 2 at cap · 4 hidden`). The minimap hover shows the same grid. Cooldown rows treat an expired stamp as the useful state: a `readyTime` in the past means ready.

`/warband` opens the window at 680x520, eight columns. It drags from a corner grip, size and position remembered.

**Roster sidebar** (1.24.0): the tab keeps a persistent left sidebar, All plus one row per character with class color, class icon, compact vault and keystone status, then the account-wide resource rows. Clicking a row narrows the grid to that character; the selected character gets Great Vault slot buttons (`n/m`, locked dimmed gray, unlocked full white). A row's hover is the grid column header's tooltip, so the two cannot disagree. The grid itself, its rules (absent-is-not-zero, collapsible groups, no live reads), and the warbank footer are unchanged.

### Minimap Button

Added 1.5.0, on by default. Click for the export string, right click for the Options tab, drag to move it round the ring. The face is the void crystal, the same texture the window wears as its portrait. Toggle in Options tab or `/warband minimap off`. The compartment entry stays as well, for the player who turned this button off.

Hover is the read: the full warband grid since 1.18.0, the same content the Roster tab draws, in the style of the SavedInstances hover. Since 1.25.0 clicking the hover opens the Roster tab. The hover reads; the tab acts.

### Export Tab

- Header: freshness line "6 characters, freshest 12m ago, warband bank 1h ago (by Vocnar)" so you know before copying. Plaque headers (1.23.0) name the string each tab holds; the export plaque follows the slice scope.
- **The slice row** (1.19.0): `[ Whole warband ] [ This character ]`, and on the right the pager. The slice used to live behind `/warband copy current`, a command a player mid-dungeon does not type, so it is one click now. Since 1.24.0 the scope you are on is marked selected (bronze ground, bright edges) rather than disabled, which on this ground reads as broken. The choice does not survive a close: the tab reopens on the whole warband, so a smaller export cannot leak into the next window.
- **The pager** (1.19.0), when the warband is larger than one bundle holds: `page 1 of 3  [ < ] [ > ]`, replacing the header line "page 1 of 3 — /warband copy 2 for the next 20". The arrows belong to the warband scope only; one character never pages. Both slash commands still work and are unchanged.
- Character rows with traffic-light dots, then string in ScrollFrame plus multiline EditBox inside inset well:
  - `SetMaxLetters(0)`, `HighlightText` plus focus on 0-second timer after show, so `Ctrl+C` works with no drag, `[ Select all ]` recovers if you clicked elsewhere
  - `OnTextChanged` reverts typing, this box is copy from, broken paste must never reach site. Since 1.25.0 a site string (`wbc1!` or `wbg1!`) pasted here is handed to the From warband.pro reader instead of reverting, and a refused paste stays selected so the next replaces it.
- Footer: wire name, bytes on wire from bytes of JSON, and past `ns.SOFT_BYTES` the word "large" plus a `[ Just this character ]` button beside `[ Select all ]` (1.19.0). It is the same offer as the slice row's second button, and a second door onto it at the moment the warning lands. Hidden in the smaller scope, where the cap is not in play.

### Import Tab

Everything warband.pro sends back in one box, one string. Native `InputBoxTemplate` paste field at top. Decodes on paste and clears itself. Rejections print decoder sentence.

**Gear-set row**, between the paste field and the junk list, since 1.6.0:

- One status line: `3 to equip · 1 already worn · 1 missing (1 in your bank) · set from 2h ago`, plus each item's estimated gain since 1.14.0 (`+2.1% est.` per piece, summed in the status line).
- One row per item on the wire since 1.10.0, in slot order: icon, slot (`ring 2`, `main hand`), name in quality color with item level, and where it is right now: `worn`, `in bags` (the button will equip it), `in your bank` or `not in your bags` (an errand first). Hovering a row opens the client's own item tooltip off the wire's item string.
- One `[Equip N & save set]` button. Counts come from a resolve at render time, so it never promises an equip it cannot find. The equip runs under the player's click, the server verifies it, and only then the Equipment Manager set saves. The set is named for the spec with the spec's icon since 1.11.0 (`Protection`, not a branded name).
- One setup per spec since 1.8.0. Switching spec switches which set the row offers, no dropdown. When the setup belongs to another spec the row says so and names the count stored for others. `/warband equip` is the same button without the window, bindable to an action bar. Since 1.15.0 a spec can carry one setup per kind of night (`raid`, `mplus`, `delve`): `/warband equip` uses the default, `/warband equip raid` reads the raid kit. A night with no set answers nothing rather than falling back to another. The equip receipt ends by asking for a fresh export, because the site cannot see the equip until one lands (1.25.0).

Junk rows under it: one row per resolved item with quality-colored name, item level, reason (`cannot wear` / `N behind` / `grey` / `already wearing one` / `you own a better one`), then `[Sell]` and, for enchanters, secure `[Disenchant]`.

Rows are real Buttons, disenchant row is `SecureActionButtonTemplate`. Pool built once at first open, attributes re-baked out of combat on redraw. Nothing created during fight.

Combat closes this tab only. `PLAYER_REGEN_DISABLED` hides window when Import tab is up, `PLAYER_REGEN_ENABLED` brings it back. Switching to tab mid-fight is refused. Export tab holds no secure state, so string stays through ready-check.

Sell is dark away from merchant rather than hidden. Row that changes shape when you walk up to vendor is harder to read than one that lights up. `Junk.Sell` checks merchant flag again on click. `UseContainerItem` outside merchant uses item instead of selling.

**Sell list button** (1.20.0): the panel is for picking, the vendor window is for selling. A `Sell list (N)` button hangs off Blizzard's own merchant window, only while a merchant is open and this character has a live sell row. It sells exactly what the panel offers, because it asks the same function. The plan is rebuilt at the confirm, not read off the label: bags move between opening the vendor and pressing the button, and a bag position from that walk is a stale coordinate. The confirm states the count and the take, and names the twelve-slot buyback tab, because buyback is the only way back. No timer, no auto-sell: the confirm click is the one hardware event that drives the loop. A chat line says what sold and for how much when it is done.

Greys found here, not sent. Website copy is as old as last paste, vendor trash only worth listing if current.

**Talent builds** ride the same string: the assignments the player made on the site (raid / mythic+ / delve per spec) resolve against the addon's named loadouts, per spec since 1.8.0. A build deleted in game stops being exported (1.12.1); the site stops offering what the client no longer holds.

### Options Tab

A setting is one click since 1.24.0: the row and its box are two targets for the same toggle. Three panes under section headings, parted by hairlines: Data / Automation / Display nav on the left, checkbox rows in the middle, the hovered or last-clicked option's name and description on the right. Same controls over the same `WarbandProDB.opts` the slash commands write:

- Capture gear (`includeGear`), rescans immediately when turned on
- Include item links (`includeLinks`), debug toggle previously only in SavedVariables
- Open clear-out list at merchants (`autoJunk`, off by default), at `MERCHANT_SHOW` if resolved list has rows, opens Import tab by itself and closes at `MERCHANT_CLOSED` unless player switched tabs. Never auto-opens in combat, never over existing window.
- Show the minimap button (`minimap`, on by default), same switch as `/warband minimap on|off`.
- Show every currency in the Roster grid (`allCurrencies`, off by default), the escape hatch: off, the grid lists what the game is still metering and its header counts what it left out.

No UI-scale option. Window inherits player scale by being built from client parts.

## Snapshotting

No OnUpdate scanner. Container and gear and talent events mark scope dirty and one 0.5s flush walks everything marked.

- `BAG_UPDATE` -> bags plus bag gear plus bag consumables
- `BANKFRAME_OPENED` -> bank plus warband bank tabs plus their gear and consumables
- `ACCOUNT_BANK_TAB_*` -> warband bank tabs, shared
- `CURRENCY_DISPLAY_UPDATE` -> currencies
- `PLAYER_MONEY`, `MAIL_INBOX_UPDATE`, `AUCTION_HOUSE_SHOW`
- `INSTANCE_LOCK_UPDATE`, vault events, `CHALLENGE_MODE_COMPLETED`
- `PLAYER_EQUIPMENT_CHANGED`, `PLAYER_AVG_ITEM_LEVEL_UPDATE` -> equipped gear
- `TRAIT_CONFIG_UPDATED`, `ACTIVE_COMBAT_CONFIG_CHANGED`, `PLAYER_SPECIALIZATION_CHANGED` -> talents
- `PLAYER_LEVEL_UP`, `PLAYER_LEVEL_CHANGED` -> identity

Stored account-wide `WarbandProDB` guid-keyed. Under 200 KB for 6 characters. Under 2 MB memory.

`/warband perf` reports scan timing, containers and slots walked, item-info cache hit rate, memory. `/warband perf reset` zeroes counters.

Vault rows since 1.2.0: each vault slot carries its own threshold, progress, raw level and resolved difficulty. About 90 bytes before deflate, additive on `wb1!`.

Gear 1.3.0: bag, bank, warbank entries carry name, quality, bind state, class and subclass. Subclass is raw from `GetItemInfoInstant`, not interpreted. Slot says whether it is armor weight. Cloak reports 1 but is not cloth.

`/warband clear` and `/warband optimize` keep warband bank tabs and gold, drop `seenByGuid` and `seenByName` so UI never names a GUID that no longer has snapshot.

## Safety

- Combat: panel blocks, red bar "cannot export in combat", queues reopen after `PLAYER_REGEN_ENABLED`
- Combat: container and gear and talent scans hold off same way and flush when combat ends
- No network calls. Ever. Check TOC, 18 files.
- Copy-only. You paste to your own account.

## Copy Difficulty

WoW chat EditBox truncates, linkifies, loses selection. This panel is one shortcut versus chat friction. Web side needs zero paste if clipboard permission succeeds.
