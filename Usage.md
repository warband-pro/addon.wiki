# Usage

## Copy

```
/warband                # panel, Export tab
/warband junk           # panel, Import tab, cleanup list
/warband options        # panel, Options tab
/warband copy           # bundle wb1! multi-character default
/warband copy current   # one character
/warband status         # counts, bundle size, per-section ages, failures
/warband clear <name>
/warband optimize        # prune characters not seen 90d
/warband gear on|off     # export gear or not, captured data kept either way
/warband perf            # scan timing, containers and slots walked, cache stats
```

Flow: `/warband` -> auto-focused and highlighted -> `Ctrl+C`. `Esc` closes.

## UI

One frame, `WarbandProFrame`, with Blizzard tabs: Export, Import, Options. `/warband` and compartment open Export, `/warband junk` opens Import, `/warband options` opens Options. Esc closes via `UISpecialFrames`, window drags, clamps to screen.

Built from Blizzard templates: `ButtonFrameTemplate` for chrome, `PanelTabButtonTemplate` plus `PanelTemplates_*` for tabs, `InputBoxTemplate` for paste field, `InsetFrameTemplate` for text wells, `UIPanelButtonTemplate` and `UICheckButtonTemplate` for controls. Looks like the client and inherits UI scale, font scale, colorblind text.

No Ace, no LibStub registration, no minimap button. Compartment only. Mixin calls guarded.

### Export Tab

- Header: freshness line "6 characters, freshest 12m ago, warband bank 1h ago (by Vocnar)" so you know before copying
- Character rows with traffic-light dots, then string in ScrollFrame plus multiline EditBox inside inset well:
  - `SetMaxLetters(0)`, `HighlightText` plus focus on 0-second timer after show, so `Ctrl+C` works with no drag, `[ Select all ]` recovers if you clicked elsewhere
  - `OnTextChanged` reverts typing, this box is copy from, broken paste must never reach site
- Footer: wire name, bytes on wire from bytes of JSON, warning past soft bytes pointing at `/warband copy current`

### Import Tab

Clear-out list, string warband.pro sends back (`wbc1!`), decoded by Import.lua, resolved against live bags by Junk.lua:

- Native `InputBoxTemplate` paste field at top. Decodes on paste and clears itself. Rejections print decoder sentence.
- One row per resolved item: quality-colored name, item level, reason (cannot wear, N behind, grey), then `[Sell]` and, for enchanters, secure `[Disenchant]`.

Rows are real Buttons, disenchant row is `SecureActionButtonTemplate`. Pool built once at first open, attributes re-baked out of combat on redraw. Nothing created during fight.

Combat closes this tab only. `PLAYER_REGEN_DISABLED` hides window when Import tab is up, `PLAYER_REGEN_ENABLED` brings it back. Switching to tab mid-fight is refused. Export tab holds no secure state, so string stays through ready-check.

Sell is dark away from merchant rather than hidden. Row that changes shape when you walk up to vendor is harder to read than one that lights up. `Junk.Sell` checks merchant flag again on click. `UseContainerItem` outside merchant uses item instead of selling.

Greys found here, not sent. Website copy is as old as last paste, vendor trash only worth listing if current.

### Options Tab

Native checkboxes over same `WarbandProDB.opts` slash commands write:

- Capture gear (`includeGear`), rescans immediately when turned on
- Include item links (`includeLinks`), debug toggle previously only in SavedVariables
- Open clear-out list at merchants (`autoJunk`, off by default), at `MERCHANT_SHOW` if resolved list has rows, opens Import tab by itself and closes at `MERCHANT_CLOSED` unless player switched tabs. Never auto-opens in combat, never over existing window.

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
- No network calls. Ever. Check TOC, 14 files.
- Copy-only. You paste to your own account.

## Copy Difficulty

WoW chat EditBox truncates, linkifies, loses selection. This panel is one shortcut versus chat friction. Web side needs zero paste if clipboard permission succeeds.
