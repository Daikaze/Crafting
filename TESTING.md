# Foundry v14 acceptance checklist — 1.0.0

Use a cloned world. Export GM backup from Settings and create a Foundry world backup before upgrading. Use the D&D 5e version compatible with your Foundry build.

| Area | Expected behavior |
| --- | --- |
| Installation | Manifest displays 1.0.0; module loads without console errors. |
| Migration | Learned recipes, regions, budgets, active/paused projects, links and orders survive. |
| Player access | Only owned world actors open; GM Projects lists player characters only; no duplicate windows. |
| Recipe browser | Grouped rarity, favorites, craftable filters, no overlapping buttons. |
| Learning | Scroll consumed only on success; book reusable; NPC training charges once; downtime decrements. |
| Crafting | Insufficient requirements blocked, materials reserved, GP charged, one active slot, success output and failure loss. Cancel returns materials, not gold. |
| Gathering | GM assigns regions; test search failure/reset, harvest, mining, day regrowth and hidden DC in UI. |
| Cooking | Full/partial servings, share, eat, temp HP, no stacking, long-rest reset. |
| Runes and enchantments | Compatible target, separate slots, attunement, two selected each, charges, rest. |
| NPC orders | Customer/NPC stock, price, approval, progress, result, cancellation and failure. |
| Recovery | In test world only, unlink a result before finishing; restore link, then GM Settings > Recovery queue; verify one output. Never retry if a prior output/refund was moved or merged. |
| Integrations | Test native effect UUID; DAE on/off; Midi single-target GM workflow only. Confirm damage does not double. |
| Multiplayer | Connect separate player client, test approvals, inventory updates, offline character, primary GM switch. |
| Tidy | Check standard and Tidy headers, NPC and item panels. |
| Performance | Measure load and scene FPS with module disabled/enabled; no measured benchmark included. |

Run source-only Node tests with `node --test tests/*.mjs`. These are not a Foundry runtime simulation. No automatic restoration of a GM database backup: use a complete Foundry world backup when inventory consistency matters.

### 1.0.2 rest regression
Connect a player and active GM; complete native short rest and long rest as the player in both Smart and Manual Approval modes. Verify no modRest entry is created, selection unlocks, long-rest charges restore and meals reset, and a pending crafting request remains. Restart GM with old pending modRest requests; verify only those entries are removed without replay. Check GM-initiated rests too. Source tests do not replace multiplayer testing.

### 1.0.3 request transport regression
From a separate player account perform two consecutive Short Rests, then Long Rest and repeated identical Artisan actions. Check no 'Invalid operation' whisper or rest approval. Start a craft that requires approval, verify its payload and that it remains in Approvals. Verify two queued requests retain independent payloads and no request is replayed on an unrelated Actor update. Test nonce-only legacy updates. No failed historical actions are replayed by this update.

### 1.0.4 GM project controls
Start an Iron Shield project from a player, approve if needed, then GM Dashboard > Projects. Add progress at zero downtime; verify exact progress and no budget deduction. Set progress to zero and duration; test pause/resume and standard Crafting Check. Force Complete on a second project; verify normal quantity, consumed escrow, no second gold charge, no masterwork, no duplicate output on repeated click. Cancel a separate project and check material refund but no gold refund. Test missing result link and occupied modification slot. Test player requests cannot call GM operations. Source tests are not a live Foundry session.
