# Averis — Artisan System v1.0.0 (Foundry VTT v14)

Version 1.0.0 is the first feature release. Foundry runtime acceptance testing is still required; do not treat it as a verified stable release. Back up the world before updating.


**Development preview, not production-ready.** Target: Foundry VTT v14, D&D 5e 5.3.3. English UI, dark fantasy/gold. Do not enable in your only copy of a live campaign. No Foundry runtime was available to run integration tests. Nine pure JavaScript rule/catalog tests passed; this does not verify the Foundry APIs, sheet hooks, or D&D item schema.

## Install via Foundry Manifest URL

In Setup → Add-on Modules → Install Module, paste:

```text
https://raw.githubusercontent.com/Daikaze/Crafting/v14/module.json
```

Versioned source archive: https://github.com/Daikaze/Crafting/archive/refs/heads/v1.0.0-v14.zip. Install in a test world first. Remote installation has not been runtime-tested.

## Install locally
1. Back up your world. Stop Foundry. Extract the `averis-artisan-system` folder into your Foundry User Data `Data/modules/` directory. On a typical Windows default install this is `%LOCALAPPDATA%/FoundryVTT/Data/modules/`, but check your actual User Data path.
2. Start a **test copy** of your world using Foundry v13 and dnd5e 5.3.3. Enable **Averis — Artisan System** from Manage Modules. Refresh after enabling.
3. As GM, open **Artisan GM** in scene controls if available. A fallback **Script** macro (works independently of the sheet/control hooks once the module initializes):

```js
game.modules.get("averis-artisan-system")?.api?.openGM();
```

Player/selected actor fallback Script macro:

```js
const actor = canvas.tokens.controlled[0]?.actor ?? game.user.character;
game.modules.get("averis-artisan-system")?.api?.openActor(actor);
```

If neither opens, open F12 > Console and look for `averis-artisan-system` errors. Check that the module is enabled and the GM is active.

## First test: Stormforged Blade

- GM → **Actors**: select an owned test actor. Assign 240+ minutes of downtime, grant Forge workshop access and save. Confirm Smith's Tools proficiency on the actual actor sheet.
- GM → **Recipes**: find `Stormforged Blade`, click Unlock for actor. Link a correctly configured D&D Item using its UUID (from the item sheet or compendium). The result is copied from that template, **not** automatically given a Storm Ore damage activity. Configure the linked item yourself in this preview.
- GM → **Compendiums**: create materials pack, verify its visibility, then drag 2 Iron Ore and 1 Storm Ore into actor inventory (adjust quantities). Give the actor at least 15 GP. Or use existing matching items/links.
- Player: use actor macro, choose Recipes → Stormforged Blade → Start Crafting. Under Projects, add 4 hours, then Crafting Check. The GM resolves which materials are lost on failure. Cancel a different test project to check material returns.
- GM → Regions: Seed Journal Regions or create a region and add resource patches. Set its in-game day; assign a region to the actor under Actors. Gather from that region. Advance day manually to test regrowth.
- All new actors start with zero unlocked recipes, zero downtime, and no workshop access. Unlock content manually.

## Implemented in the preview

- Parsed 267 recipes: 160 Hybrid Crafting (including 24 rune recipes), 48 Enchanting, 59 Cooking. 171 unique materials (72 field resources + 12 ores + 87 pantry ingredients), 84 gathering/mining records. Source requirements and descriptions retained in `data/catalog.json`. The four input journals are not modified.
- Player overview, recipe list and detail panes, gathering, inventory materials, recipe scrolls, prepared meals, projects, history, NPC order list. GM dashboard, request queue, recipe editor (basic form), actor settings, regions, workshops, projects, NPC orders, and catalog import/export.
- Recipe unlock/revoke, scroll creation and learning, proficiency/workshop checks, manual work time, one active project, pause/resume/cancel, material escrow, gold payment, outcome resolution, Smart Approval, GM-assigned regions, shared patch depletion and day-based regrowth. GM-only private Journal is authoritative; actor views are derived from it, and requests are validated in a serialized primary-GM queue. A connected GM is required for player actions.
- Cooking creates servings as inventory items. Eating consumes one serving, spends 10 minutes from the actor's budget and records the meal benefit. Basic temporary HP and a descriptive timed Active Effect are implemented; conditional meal bonuses are manual. Temporary HP cleanup and rest hook must be tested, and no existing temporary HP is automatically removed on timer expiry to avoid deleting HP from unrelated sources.
- Enchanting and rune engraving record an occupied slot and append the effect text to the existing item. **No automatic combat effect is applied yet**. Item eligibility checks are broad and need stricter D&D schema verification. Attunement and active-pair enforcement are future work. Do not use on valuable live items.
- NPC equipment/Alchemy orders with player-supplied materials, configurable fee and capacity, GM progress, NPC roll/guaranteed success, collection. Failure returns materials; this is a preview decision. NPC-supplied materials, training, cancellation and item-modification services are not implemented.
- World Item compendiums for material and scroll templates are created by GM command, not prebuilt module database packs. Output weapons/armor/potions/tools are linked manually to existing Items; prepared food is generated automatically. Verify world pack permissions before giving access.

## Decisions and limitations to review

- For gathering, Field Guide rules are used in preference to the contradictory old herbalism rules, and creature yields remain one by default. Current search/harvest uses Survival; other skills, tool selection, assistance, seasons/hazards and specific harvesting times are not fully automated. GM can adjust patches manually. Rare searches and mining require Smart Approval; Very Rare regions should be configured by GM.
- Missing required tool proficiency blocks crafting; Arcana requirements are checked directly on the actor. Assistant/Help logic is not implemented. Manual project time doesn't advance the Foundry world clock. Resource day is manually managed separately; no calendar integration yet.
- Cooking partial failure consumes the entire batch ingredients (not explicitly quantified by the source); severe failure consumes half, rounded up. Cooking is classified Common for approval/filtering only; actual difficulty uses source DC. Some recipes may require a specific kitchen or different ability; edit recipe fields to suit. NPC fee payment is spent, not credited to a separate merchant cashbox. Some special recipes need hand verification before use.
- Unknown recipes and DCs are withheld in the normal player UI, but the shipped catalog is a static module asset and is **not confidential against a player inspecting the module files**. Do not add private story content to the distributed catalog. Actor owners can also alter their displayed actor flags; the GM database remains authoritative. The preview has not been security-audited.
- No multi-document transactional rollback or recovery journal for interrupted writes yet; operation queue reduces simultaneous requests, but crashes or manual inventory/target edits can still cause inconsistency. Use only a test world. Item flags do not enforce non-transferability of reserved enchantment targets.
- Deferred: actual native combat Activities for all 160 crafted items, 48 enchantments and 24 runes, Midi-QOL/DAE integrations, complete item-slot tab, full stacking and attunement enforcement, automatic recipe experiments, drag/drop links, favorites, advanced filtering, item sheet navigation, complete service orders, UI state persistence, Tidy Classic verification, true confidential catalog storage, robust transaction rollback. Blacksmith Refinements was not supplied and remains outside scope.
- The database is a GM-only Journal `Averis Artisan — GM Database (do not delete)`. Back it up alongside your world; don't edit it manually. Uninstalling does not delete this world data or created Items.

## Development
`node --test tests/rules.test.mjs` tests the independent rules and parsed catalog. `node --check scripts/main.js` checks syntax. `tools/build_data.py /path/to/journal-exports` regenerates the catalog (Python + beautifulsoup4). The four source filenames must contain `hybrid`, `gathering`, `enchanting`, `cooking` respectively. Import into a GM-managed test world and test all action flows before a release. Do not overwrite the GM database by updating the package; use the catalog import UI only after backing up. Version 0.1.0 is intentionally not marked verified in its manifest.

Repository: https://github.com/Daikaze/Crafting. The original v0.1.0 preview source is published here; the manifest points to a versioned source archive.

## v14 compatibility preview
Main windows now extend ApplicationV2; existing dialogs use the documented v14 legacy namespace. Actor header controls and scene controls have been adapted. Existing data, recipes and unfinished feature limitations remain unchanged. D&D 5e minimum remains 5.3.3; install a system version supported by your v14 build. Foundry runtime and Tidy Classic have not been tested. The v13 version remains on main.

## v0.2.0
- Dashboard card heights corrected, Gathering category filters, human-readable hours/minutes.
- Recipe scrolls now have a Learn Recipe utility activity; old scrolls have a direct Learn action on supported sheets and remain usable through Artisan > Materials.
- GM > Compendiums > Build all Artisan packs creates world Item packs for materials, scrolls, equipment, alchemy, meals, rune and enchantment references. Uses installed SRD bases where found and preserves existing custom links. Custom conditional mechanics or missing base templates are marked manual review. Generated templates do not assert fully automated combat effects. Existing worlds are not reset. Test on a copy.

## v0.2.1
GM Projects and the Dashboard project count now include only character actors assigned to, or owned by, non-GM users (including offline users). NPCs and GM-only actors remain available in Actor Management and NPC Orders. No projects or actor records are deleted. Recipe learning is unchanged.

## v0.2.2 — Learning System
- Player Learning: instant Recipe Scrolls, reusable Recipe Books, NPC Training, active/paused lessons. Direct GM Unlock remains available in GM Learning and Actors. No learning rolls. Proficiency is required for scrolls, book study, and training; direct GM unlock overrides learning prerequisites, not crafting requirements.
- NPC training defaults: Common 10 GP / 2h; Uncommon 35 GP / 4h; Rare 100 GP / 8h; Very Rare 300 GP / 16h. GM configures each NPC's eligible students, teachable recipes (must already be learned by NPC), rates and duration. NPC must have required proficiency. Fees paid once at start; cancel does not refund. Book study is free, takes 1/2/4/8h, requires book in inventory, and never consumes book. Both use manual downtime budget and share one active project slot with crafting; paused lessons allowed. Smart approval applies to book study and NPC training, scrolls remain immediate.
- GM → Learning → Create Recipe Book creates an item directly in selected actor inventory; configure NPC training after giving NPC recipes and proficiency. Existing data retained. Foundry runtime not tested.

## v0.3.0 — Rarity organization & Advanced Gathering
- Recipe browsers and material inventory group by rarity; recipes/gathering have rarity filters. GM → Compendiums → Organize existing packs by rarity moves module-tagged entries into numbered rarity folders, preserving IDs and links. Build packs also organizes. Untagged items are untouched. Source materials without a stated rarity go into Unclassified.
- Gathering has selectable Survival/Nature/relevant tools, mining STR/Survival methods, per-patch GM conditions, hidden patches, reset search, configurable attempts, regrowth days, approved one-use advantage, creature duration and large-specimen yield. Search is 30 min, harvest 10 min (creatures 15–30), mining 30 min. GM adjudicates hazards, seasons and access, logs private DC/results. A failed search requires GM reset; depleted creature/Very Rare sources require manual reset. Mining ore-unit cap (optional) requires explicit GM replenishment when exhausted. Rare and Very Rare checks follow Smart Approval. Existing data retained. No automatic damage or poison effects from gathering hazards; no automatic salvage. Foundry runtime not tested.

## v0.4.0 — Cooking and UI fixes
- Recipe entries now have automatic height, padding and gaps; rarity displayed at group heading rather than repeated. One window per actor UUID and one GM window; repeated open focuses the existing window. Removed duplicate legacy header hook on ApplicationV2 and dual scene callback.
- Cooking tab lists learned recipes, servings and prepared meals. Cooked meals are consumables with Eat Serving activity; old loot meals continue via Cooking/Materials. Share servings to player character inventories, with validation of quantity and recipients. Eating consumes one serving and 10 minutes of downtime. One special benefit per Long Rest, 4h world time or earlier when GM advances artisan day; no stacking temporary HP. Meal-granted temporary HP tracked on actor update, expires only if tracked remainder matches current HP (same-value replacement cannot be detected). Fresh/Warming/Festival +1 are one-use, manually applied to eligible rolls via Use Bonus chat action (no permanent effect). Comfort Food +1 HP uses rest result dhd when provided by system; runtime verification required. Legacy meals with no tracked grant retain existing temp HP until normal rules remove it. No automatic food spoilage. GM must adjudicate clean prep/quiet meal, ingredient substitutions and cooking help manually; those are not fully automated. Existing world data retained. Foundry runtime not tested.

## v0.5.0 — GM Gathering + Enchanting / Runecrafting
GM Gathering tab includes player region assignment, resource patch controls and logs (Regions remains an alias). Dedicated Enchanting and Runecrafting player tabs; 48 enchantments and 24 runes. Compatible target filters, separate slots, item description records, original item retained, rarity raised and attunement required as appropriate. Existing magic targets require GM approval; GM can mark external enchantments and restricted items. Enchanting uses Arcana skill total and mandatory tool proficiency; runes use INT + tool PB and Arcana proficiency. Select up to two equipped/attuned items per slot after rest; GM can unlock or recharge manually. Player rest requests require GM confirmation for modifications. Use Power tracks one charge and posts instructions; situational combat effects and damage rider limits remain manual. Rune removal takes 1h, recorded original DC where available, failure costs 5 GP. No material refund; rarity/attunement deliberately not downgraded automatically on removal. Missing Blacksmith Refinements rules require manual GM review. Foundry runtime not tested.

## v0.9.0 — combined phases 0.6–0.9
- NPC Services: per-NPC professions, learned recipes, allowed customers, flat fee, markup on listed GP supplies, customer or NPC material inventory, guaranteed/rolled outcome, queue capacity. All seven crafting categories including Cooking, Runecrafting and Enchanting. Orders always require GM approval; price/time/mode frozen at approval, manual work progress, pause/resume, cancellation (materials returned, no fee refund), GM-selected failure losses, collect results. Modifications reserve customer item and bind at completion. Existing orders remain usable with legacy defaults. NPC training remains independent.
- Optional integrations (GM Settings, off by default): Midi-QOL single-hit damage-rune prompt on GM-executed linked-actor weapon attacks, using DamageOnlyWorkflow after explicit GM confirmation. Only simple damage runes supported; no automation for player-local workflows, multi-target or complex triggers. Native/DAE: link GM-authored self ActiveEffect UUID per recipe, apply on Use Power, preserving DAE flags only when DAE is active. GM must configure duration and effect changes; no blanket conversion of 72 patterns, no automatic damage-rider enforcement across manual effects. Do not link target effects as self effects.
- Tidy 5e header integration via official registerActorHeaderControls API (if present); standard header fallback. Item sheet summary, Favorites, Craftable Only filter, missing-requirement messages, result-item drag/drop and sticky navigation. Existing unique windows preserved. Standard sheet / Tidy runtime not tested.
- Performance: publish player-owned actors and open actor panels instead of all NPCs, batch inventory event refreshes, debounce rendering, count materials in one pass, preserve existing state. GM Settings diagnostics and full GM backup export. No actual FPS or multiplayer benchmark; test on a copy. Player-originated rest updates now require one GM approval request for meals and modifications, preventing direct charge-reset requests. Known limits: source catalog is a client-readable module asset, so hidden DCs/recipes are UI restrictions rather than absolute secrecy. Item and currency operations are not fully atomic under server disconnect. Blacksmith Refinements source not included. Conditional and custom effects still require GM review. This is a development release, not 1.0.

## v1.0.0 — release hardening
- Database schema 1 migration fills missing fields without resetting actor knowledge, budget, projects, regions, orders or links. New primary GM reloads persisted state. Linked world actors only: unlinked synthetic token actors are intentionally blocked to avoid mixing inventory/state records.
- Material requirements are aggregated by stable ID; partial ordinary material reservation failures attempt rollback. Project and NPC order settlement checkpoint outcomes and chosen losses before output/refund; transaction tags prevent duplicate grants on retry while the original tagged item remains in inventory. GM Settings > Recovery queue retries unresolved projects/orders. Check inventory before retrying: transfers, deleted/merged items, server disconnects and incomplete initial reservations may still require manual repair. This is not an atomic database transaction.
- GM Settings > Validate catalog verifies recipe and material IDs, resources and references to active records; import rejects catalogs that would remove referenced data. Rebuild player views and GM backup export available. Public recipe views use an explicit field allowlist and redact DCs from text. Bundled catalog remains readable by clients; hidden recipes/DC are not absolute secrecy. Existing custom Items and compendiums unchanged.
- Optional MIDI/DAE integrations retain v0.9 restrictions. Not every homebrew conditional effect has automatic combat resolution. Missing Blacksmith Refinements remains outside bundled rules. Native Foundry v14, D&D 5e, Tidy and multiplayer acceptance checks must be performed by GM; no runtime or FPS benchmark performed here. See TESTING.md.

## 1.0.2 — Automatic rest synchronization (Foundry v14)
Short and Long Rest no longer generate GM approval entries. The initiating player's completed D&D5e rest is forwarded through the existing owner-checked request channel to the active primary GM, which automatically applies meal/rest updates and unlocks modification selection (long rests also restore charges). No manual approval or extra success toast is required. The native rest itself is unchanged. On database load, pending modRest entries are removed without replaying old rests; all other requests, history, projects and inventory data are preserved. An active GM is still required for Artisan state synchronization. Crafting, gathering, cooking, enchanting, runecrafting, learning, order and material-loss approvals retain their existing policy. This is automatic owner-triggered synchronization, not additional anti-cheat validation of rest events.

## 1.0.3 — Player request transport hotfix (Foundry v14)
Foundry may deliver only changed document fields, such as a new request nonce without the unchanged operation or payload. Player requests now use one JSON string flag (requestEnvelope), so every operation carries its complete independent payload. Older clients' object requests are resolved from the merged actor flag only when the changed nonce matches. Requests are snapshotted before queuing; owner permission checks and existing nonce deduplication are retained. The change applies to all Artisan actions, including repeated Short/Long Rest. No new rest approvals, no automatic replay of failed requests, and no changes to crafting rules, database schema, projects or materials. Unknown operations now identify the operation in the error. Both GM and players should reload after updating; legacy support is transitional. Live Foundry multiplayer testing remains required.

## 1.0.4 — GM Project Controls
GM Dashboard > Projects now shows progress bars and direct controls for each player character's crafting projects. Add 15/30/60 minutes, remaining time or custom work; set absolute progress; pause/resume, perform the ordinary Crafting Check, cancel or Force Complete. GM progress adjustments do not spend or refund downtime. Force Complete grants a normal successful result, bypasses time/roll/tools/workshop checks, consumes reserved materials and retains already-paid gold. It does not award masterwork or extra servings. Item links and modification compatibility are still checked. Existing loss/recovery projects cannot be overwritten by Force Complete; use Resolve / retry. The existing completion transaction keys and cancellation refund flow are reused. GM-only dispatch is serialized and is not exposed through player requests. Learning projects remain read-only in this tab; NPC orders have their existing controls. Live Foundry testing remains required.
