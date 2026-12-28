# Changelog

Back to [Home](README.md)

Downloads: [CurseForge](https://www.curseforge.com/minecraft/mc-mods/multiverse-heroes-core/files)

## 2.2.0 — 2026-12-29

An update for heropack and add-on makers, with better defenses, safer ability cancelling and new first person animations. Heropacks made for older versions keep working without changes.

**Defenses**
- New **Hit is coming** node: choose which defense answers first, before any shield, parry or guard spends its charge. It can stop the hit, lower it, or let it pass.
- New **Reflect damage** node. Reflected damage cannot be reflected again, so two players no longer bounce one hit forever.
- A hit that the game would ignore anyway (hit cooldown, fire resistance) no longer uses up a shield or a parry.
- A fully absorbed hit no longer causes a red flash, knockback or a hurt sound.

**Cancelling abilities**
- **Move switched off** and **Move cut short** now tell you why an ability ended: released, stunned, out of energy, suit removed, and more.
- Opening a screen or changing the power list cancels a held ability instead of firing it, if the ability has a **Move cut short** node.
- Eleven new optional keys (**Use slot 1 directly** and so on) use a power without opening the wheel. Set them in Controls. The power wheel now supports powers you hold down.

**Heroes**
- `"health_scaling": "ratio"` keeps your share of health when a suit changes your maximum health.
- Taking the suit off, changing hero or dying now ends that hero's shields, zones, grabs and projectiles.
- Ability animations show your arms in first person. Models of a suit or form can also be shown there.
- Animations blend smoothly into each other, and can follow game ticks so they no longer end early on a slow computer.

**More for creators**
- New nodes: **End this move's effects**, **Mobs lose their target** and **Refund cost**. More target filters, a hit output for advanced projectiles, wall checks for Telekinesis Grab, and portals that only let chosen targets through.
- A larger Java API for add-ons, and a pack checker that runs without starting the game.

- The new nodes work on Java only. The Bedrock export now lists the nodes that do nothing on Bedrock.

**Fixes**
- Ring effects fill the whole circle instead of gathering at a few angles.
- Long power names no longer run into the next box on small screens.
- An empty folder or file no longer passes the pack check.

Details: [defense order](Combat-and-Status.md#defense-order-220), [cancelling abilities](Moves-and-Graphs.md#cancelling-abilities-220), [new nodes](Node-Reference.md#220--defense-cancelling-and-cleanup-6-nodes), [Java API](Developer-API.md#220-additions).

## 2.1.1 and Bedrock 1.1.1 — 2026-12-24

A fix and polish update. No power works differently, and heropacks made for older versions work without changes.

- **Publishing a heropack** (see [Publish on CurseForge](Addons-and-Shared-Powers.md#publish-on-curseforge)): **Export as a mod** also writes a ready page text and the upload steps next to the `.jar`.
- **Compatibility** (see [What stays the same between versions](Addons-and-Shared-Powers.md#what-stays-the-same-between-versions)): every release is tested with the packs of 2.0.0, 2.0.8 and 2.1.0, and compared with the Java methods of older versions. Java methods that 2.1.0 had removed by mistake are back.
- **`abilities` written directly on a hero** are read as one power set called `main`. The example pack of 2.0.0 wrote them this way, and those heroes silently had no powers.
- **Copying one hero from another pack** keeps its suit-up, form and level-up animations, effects and sounds.
- **Hero share files** also bring the custom mob models and structure templates the hero uses (see [Sharing one hero](Sharing-and-Protection.md#sharing-one-hero-mvhchero-190)).
- **Bedrock export:** understands `file`, `files`, `.ogg`, `sounds/` and `delay` in sound layers, gives items with durability a stack size of 1, and reports custom nodes of other packs and recipe ingredients with several options.
- **World:** when two powers change the same block, the original block comes back once, in every order. Blocks that a power has just put back are not lost when the game crashes or is closed by force before the world is saved. A block, or water, that you put into a hole made by a power stays yours, and sand or gravel that fell into the hole moves up so the original block comes back under it. Temporary bridges and domes give back the grass, snow or water they replaced.
- **Adventure mode:** `summon` and `lightning` work again. In survival they still ask claim mods.
- **Servers:** a broken `policy.json` keeps the last working rules and is copied to `policy.json.bad`. `/mvhc reload` and building a pack no longer count warnings as problems.
- **Fixes:** effects with a very large burst no longer crash the game; the Hero Codex keeps the search box focused, lists powers and pages through many packs; the hero screen shows the starter heroes right after you add them.
- **Languages:** the hero screen, skill tree, codex and notifications are translated into 19 languages. The Simple Mode of the Studio is translated into German, Spanish, French, Brazilian Portuguese, Russian, Japanese and Chinese. The rest of the Studio is still in English and Turkish.
- **Bedrock 1.1.1:** two heropacks that use the same effect or sound name no longer mix, all sound spellings of the Java mod work, recipes have the unlock data Minecraft asks for (also in packs exported by the Studio), and progress is saved while a player is still leaving.

## 2.1.0 and Bedrock 1.1.0 — 2026-12-24

There is no 2.0.9: the 2.0.x versions were small fixes and this is a big feature update, so the number went to 2.1.0 (Bedrock: 1.0.7 to 1.1.0).

Old heropacks work without changes.

- **Starter heroes** (see [Getting Started](Getting-Started.md#starter-heroes)): six example heroes with animated powers, layered effects and sounds, skill trees and recipes. They are optional: use the button on the hero screen or `/mvhc starter`. The hero screen and the codex show suit recipes as a crafting grid, and **Wear** puts the suit on you.
- **Suit-up looks** (see [Hero File](Hero-File.md#suit-up-and-level-up-looks)): suits sweep, rise, assemble or burn onto the body. `suit_up` and `suit_down` set the style, time, color, animation and effect. Form transitions can use the same styles.
- **Level-up, skill unlock and mastery effects:** each has a short default celebration that a hero can replace or turn off.
- **Elements and the world** (see [Combat and Status Effects](Combat-and-Status.md#elements-and-the-world)): fire, ice, electric and sonic hits react with vanilla blocks.
- **World protection:** every power that changes blocks asks the same gate: `allow_world_edit`, adventure mode, spawn protection and claim mods. Blocks moved by quakes, telekinesis, weather and temporary structures are written to disk and come back after a crash.
- **Nodes:** `zone` has `at` (where it opens) and `pull` (drags targets to its center). `explosion` takes your own effect, sound and color. `hitstop` now holds the hero and the target, not only the camera. `beam` draws no particle line when `particle` is empty.
- **Effects:** new `ground` anchor, round shockwaves with soft edges, and colored effects that stay visible in daylight.
- **Weapons:** attached parts are drawn on the 3D weapon, in the game and in the Studio (see [Ranged Weapons](Weapons.md#weapon-parts)).
- **Studio:** drafts are written safely and offered again after a crash. Packs with unknown fields get a warning that suggests the right name. The Bedrock export shows a report.
- **Sharing a hero** (see [Sharing one hero](Sharing-and-Protection.md#sharing-one-hero-mvhchero-190)): the Studio makes a share file with one button, and a `.mvhchero` or `.mvhcpack` file can be dropped on the Studio window.
- **Servers:** `/mvhc policy pvp` turns single powers off in PvP. Bedrock: `/mvhc:pvpmove`.
- **Changed:** `on_release` on a `press` move runs only when the press was accepted. Before, letting go of the key could run it during a cooldown.
- **Fixes:** the server could freeze when a player left; pack recipes appear after a pack reload; several powers on one key no longer block each other; `/mvhc share export` accepts `pack:hero` ids and brings the suit and its recipes (see [Sharing one hero](Sharing-and-Protection.md#sharing-one-hero-mvhchero-190)); hero explosions no longer destroy dropped items; with PvP off, item and speed nodes no longer affect other players.
- **1.20.1 and 1.21.1:** smoother view angles, animated textures, item pickup events and recipe refresh now match 26.x.
- **Minecraft 26.4.1** is supported by the 26.4 files.
- **Bedrock 1.1.0:** all of the above that Bedrock allows, plus layered beam, shockwave, smoke, lightning and spiral effects in the pack's own colors. Every vanilla Java sound and particle plays its closest Bedrock match, and Java names of mobs, blocks, items and effects are translated. `equip_graph` works. See [Bedrock Parity](Bedrock-Parity.md) for what is still different.

## 2.0.8 and Bedrock 1.0.7 — 2026-12-22

- **Fixes:** server crash when a power's hit or kill created more projectiles, zones or traps; game crash on 26.x when a custom HUD bar was partly outside the screen; chests thrown with telekinesis keep their items; health is kept when you leave and rejoin.
- **Studio:** undo and redo, and drafts saved every 15 seconds.
- **1.20.1 and 1.21.1:** heroes, effects and 3D suit icons look closer to 26.x. On 1.20.1, size, reach, jump, gravity and swim stats work.
- **PvP:** with PvP off, powers no longer push, hold or weaken other players.
- **Bedrock 1.0.7:** damage, armor, status effects, projectiles and web swing work closer to Java, and powers follow the world's PvP setting.

## 2.0.7 and Bedrock 1.0.6 — 2026-12-21

- **Ranged weapons** (see [Ranged Weapons](Weapons.md)): any heropack item can be a gun or another ranged weapon, with fire modes, ammo and reloading, spread, recoil, aiming and scopes, damage by distance and body part, piercing, blasts, tracers and weapon parts. Edit it in Studio → Items. New events: `on_weapon_fire`, `on_weapon_hit`, `on_weapon_reload` (399 nodes total). The mod includes one example weapon, the Kestrel Sidearm.
- **Heropacks as mods** (see [Add-on Mods and Shared Powers](Addons-and-Shared-Powers.md)): export a pack as one `.jar` for Fabric, NeoForge and Forge, with no Java. Players put it in `mods/` next to the core.
- **Shared powers and inheritance:** write a power once in `powers/` and use it in many heroes with different settings; `extends` starts a hero from another one.
- **New web swing:** the rope keeps its length, you gain speed by pumping, jump pulls you up the rope and sneak lets you down. New tuning key `grapple.swing_reel`.
- **Bedrock export:** Studio → Build → Export for Bedrock (or `/mvhc export bedrock <pack>`) now converts the whole pack: heroes, powers, skins, capes, 3D models, animations, items, weapons, recipes, sounds and translations. Before, it only wrote items and recipes.
- **Fixes:** dashes, launches and grapple pulls started on the server did not always reach the player who used them. They do now.
- **Bedrock 1.0.6:** heropacks can have 3D models and animations, weapons, item graphs, shared powers and the new web swing.

## 2.0.6 — 2026-12-21

- **Minecraft 1.21.1 and 1.20.1:** new files for 1.21.1 (Fabric + Fabric API, NeoForge, Forge 52+; Java 21) and 1.20.1 (Fabric + Fabric API, Forge 47+; Java 17), next to 26.3 and 26.4. Heropacks are the same on every version.
- Everything from 26.x works there: heroes, powers and all 396 nodes, forms, animations, models, pack items and armor, MVHC Studio (F8) with Simple Mode and the pixel editor, the codex, skill trees, the hero HUD, custom health bars, notices, boss bars, pack recipes, photo mode and `/mvhc` commands. The helmet camera overlay is hidden while using a spyglass, as on 26.x.
- On 1.20.1, sounds and particles that only exist in 1.21+ (breeze, wind charge, mace, trial spawner and others) play as the closest 1.20.1 sound or particle, so packs need no changes.
- **Fixes (all versions):** long power names in the hero panel no longer overlap the next row at larger HUD scales; the codex preview shows the selected hero even while you wear another hero's armor; no more "missing model" log warnings for unused pack item slots.
- Bedrock: the current add-on is still 1.0.5.

## 2.0.5 and Bedrock 1.0.5 — 2026-12-19

- **Custom nodes** (see [Custom Nodes](Custom-Nodes.md)): a heropack can have a `nodes` folder; each `nodes/<id>.json` has inputs with default values and a graph that starts with `on_call`. The new `custom_node` node runs it: set inputs by name or wire `a`–`d` into the first four, and read its `return` value from `result`. Inside, inputs are `=event.<input>` or `event_value`. Every hero in the pack can use the pack's nodes; `pack:id` uses another pack's node, and `call` finds pack nodes too. Pack checks report a missing `on_call`, more than 16 inputs or bad input names. The Studio lists every usable node. Example: `shock_burst` and Titan Vanguard's Titan Shock. The node library grows from 395 to **396**.
- **Graph profiling:** `/mvhc profile start [seconds] [pack]`, `/mvhc profile` and `/mvhc profile stop` (operators) show server time per pack and the slowest hero powers with runs, steps and step-budget hits. Bedrock: `/scriptevent mvhc:profile start 30`, `/scriptevent mvhc:profile`.
- **Bedrock 1.0.5:** custom nodes and `call` work as on Java, in built-in packs and external heropacks; values passed to a function can also be read with `event_value`; external heropacks report custom node problems in `/scriptevent mvhc:packs`.

## 2.0.4 and Bedrock 1.0.4 — 2026-12-18

- **Bedrock heropacks, no Java needed** (see [Bedrock Heropacks](Bedrock-Heropacks.md)): a heropack is its own Bedrock add-on (behavior + resource pack) with the same hero JSON as Java. The core loads it when the world opens, keeps 64 skin and 32 cape slots for heropacks, and `/scriptevent mvhc:packs` lists loaded packs, warnings and slots. Template download: [MVHC-Heropack-Template.mcaddon](downloads/MVHC-Heropack-Template.mcaddon). Custom 3D models, animation clips and HUD icons are not available to Bedrock heropacks yet.
- **Stability (Java):** allies, companions, decoys, mounts and charms are cleaned up when the server stops, after world changes are saved; leftover summoned mobs are removed when their chunk loads. Graph projectiles are capped per owner (32); area/raycast queries cost more of the evaluation budget; `wait_until` checks every 2 ticks; graph text variables are capped at 256 characters. Homing scans every 4 ticks, and the `projectiles.homing_range` maximum is now 32 (was 64). Senses check the closest entities first (at most 128 line-of-sight checks).
- **Stability (Bedrock 1.0.4):** one shared graph step budget per tick (4096), nested calls included; per-owner limits for waiting steps (64), graph projectiles (32), zones, boomerangs, summons and time zones; radius/reach clamped to 32/64 blocks; the `command` node blocks dangerous commands (also inside `execute … run`) and runs at most 64 per tick; oversized saved data is reported once.

## 2.0.3 and Bedrock 1.0.3 — 2026-12-18

- **Tuning** (see [Tuning](Tuning.md)): 97 gameplay values that were fixed in code (flight hover and dash, web swing, parry/dodge, speedster, stretch, mounts, allies, companions, decoys, charms, stealth, weather lightning, possession, movement, homing) can now be set in `pack.json` or a hero file under `"tuning"`.
  - Priority: `tuning_set` override, hero file, `pack.json`, built-in default. Every value is clamped to a safe range; unknown keys are warnings, old packs still load.
  - New nodes `tuning_get`, `tuning_set` (temporary, e.g. a 10-second power-up) and `tuning_reset`.
- **Bedrock 1.0.3:** the same keys, priority and nodes; 79 of the 97 keys have a matching Bedrock system (the rest are accepted and ignored there).
- The node library grows from 392 to **395**.

## 2.0.2 and Bedrock 1.0.2 — 2026-12-17

- **Build your own systems, or change the built-in ones** (see [Moves and Graphs](Moves-and-Graphs.md#build-your-own-systems-202)):
  - `on_system` fires when a built-in system starts, runs or ends.
  - `on_system_before` runs just before a built-in system starts: `cancel_event` stops it, `set_event_value` changes any of its values for that one use.
  - `instance_spawn` and 12 more nodes let a pack build turrets, traps, totems or its own shields and portals from nodes only, with tick/enter/exit/end events, variables and effects.
- **Custom effects on 17 more Java nodes:** zone, mount, dismount, mount_attack, mount_boost, portal_mark, portal_close, weather, surface, plant_growth, lightning_strike, melt, appendage_attack, stealth, scan_target, projectile and projectile_advanced.
- **Bedrock 1.0.2:** the same events and world objects; the node spec is regenerated from Java (392 entries), and seven nodes now use the correct 64-block reach limit.
- The node library grows from 377 to **392**.

## 2.0.1 and Bedrock 1.0.1 — 2026-12-17

First small patch. From now on updates come as small, frequent patches (2.0.1 → 2.0.2 …); Java and Bedrock are updated together, and heropacks stay compatible across 2.0.x.

- **Everything customizable:**
  - 63 system nodes take your own start, loop and end effects and sounds, plus color and scale. See [VFX and SFX](VFX-and-SFX.md#your-own-look-for-every-system-looks-201).
  - Empty fields keep the built-in look.
  - A new build check stops core systems from hard-coding vanilla particles or sounds that packs cannot replace.
- **Portal 2.0 (`portal_place`, `portal_close_pair`):**
  - Look somewhere to open portal A, then look somewhere else to open portal B.
  - Portals sit flat on walls, floors and ceilings, or float in the air facing you.
  - Crossing happens at the surface. Velocity and view direction are turned through the portal.
  - Shape, size, lifetime, one-way or two-way, who can pass, rim style, opening time and color are all set per node.
  - Java draws an animated portal surface and spark rim. Bedrock uses particles.
  - Seeing the other side through the portal is planned for a later 2.0.x patch on Java; the `see_through` field is already there.
- **Body-part origins:**
  - Ten aimed nodes take `origin`, which can be `eye` (default), `main_hand`, `off_hand`, `both_hands`, `chest`, `back`, `feet` or `head`.
  - The nodes are `beam`, `projectile`, `projectile_advanced`, `beam_clash`, `telekinesis_grab`, `throw_return`, `grapple_swing`, `combat_portal`, `teleport` and `pull_self`.
  - Shots still go where the crosshair points.
  - `eye` keeps the old behavior.
- **Bosses and suit pedestals:** they accept the same `fx_*` / `sfx_*` / `look_color` / `look_scale` fields as power nodes.
- **Build check:** every core runtime system now passes the "no hard-coded vanilla effect" check.
- The node library grows from 375 to **377**. The old `portal_mark` / `portal_open` / `portal_close` nodes still work and accept the new effect fields.

## Bedrock Edition 1.0.0 — 2026-12-16 (first release)

The first Bedrock release of Multiverse Heroes Core, as a `.mcaddon` (behavior pack + resource pack) for Minecraft Bedrock 1.26.60 or newer. It has its own version number, separate from the Java mod.

- **Early build:** expect bugs and rough edges. Please report every issue on CurseForge.
- **Heroes:** the six example heroes (Aegis Drone, Astral Weaver, Solar Sentinel, Storm Monk, Titan Vanguard, Volt Strider) with their suits, powers and bars.
- **Same core as Java 2.0.0:** the full 375-entry node spec, the hero panel HUD, power cards, notices, boss bars, photo mode and accessibility settings. See [Bedrock Parity](Bedrock-Parity.md) for what is approximate or missing.
- **Controls:** add-ons cannot add keys, so powers use swing / sneak + swing / double sneak / air jump, plus `/mvhc:act p1`…`p9` for macro keys. A Controls screen explains them on join.
- **Not in 1.0.0:** making a hero or loading a heropack inside Bedrock; heroes are built into the add-on.
- **Checked:** add-on build PASS (757 KB), 27 parity suites (276 tests) PASS, and a real Bedrock client (1.26.60) joined with no script errors; the HUD, the hero menu and powers were checked in-game.
- How to start: [Hero Tutorial, Part 2](Hero-Tutorial.md#part-2-bedrock-edition).

## 2.0.0 — 2026-12-16

The 2.0.0 release combines the hero-flexibility waves (G01–G27), the 50-item performance/systems/mechanics plan and the final 2.0.0 additions (formerly tracked as 2.1). **104 new graph nodes** are added; the node library grows from 271 to **375**. Full Java source scan also confirms the 79 condition leaves are unchanged.

### Combat and power layer (Part 1 — 20 nodes)
- **Shields and absorb pools:** `shield` (radius, seconds, absorb, types, allies, follow) and `absorb_energy` (types, cap, seconds, heal, bar, gain) in `Shields`/`Absorbers`. Damage flows through type factor → pack status multiplier → weakness/vulnerable/PvP → shield → absorb → reactions.
- **Effect zones / auras:** `zone` applies damage, a pack status and/or a vanilla effect every 10 ticks to enemies, allies or everyone, optionally following the caster.
- **Senses:** `sense` reveals nearby entities (through walls, hostile-only, glowing mark) and returns `targets`/`target`; `danger_sense` arms a dodge chance against incoming hits.
- **Allies:** `summon_ally` spawns owned vanilla allies (`mvhc_ally` + owner tag) with follow/guard/attack AI and lifetime; `dismiss_allies` recalls them.
- **Revives and healing:** `second_wind` grants lethal-damage charges; `heal_area` heals and cleanses allies, players or everyone.
- **Telekinesis, carrying, grapple and flight aura:** `telekinesis_field`, `telekinesis_launch`, `telekinesis_blocks` (budgeted, regenerating), `carry_target`, `launch_carried`, `flight_aura`, `grapple`.
- **Advanced projectiles:** `projectile_advanced` supports gravity, homing/turn, pierce, ricochet, multi-shot, spread, explosion, fire and block breaking.
- **Pack statuses:** packs declare `statuses[]` in `pack.json` (stack mode, max level/ticks, per-type `damage_taken`, speed/jump/attack modifiers, damage-over-time, particle, mobs flag); `apply_pack_status`, `remove_pack_status`, `pack_status_level` and the `status` condition integrate with them.
- **Phase flag and scale range:** `while_active.phase` lets the hero pass through entities and ignore projectiles; hero scale now allows 0.05–16.0.

### Entity and world layer (Part 2 — 21 nodes)
- **Speedster (G03):** `speedster` (speed multiplier up to 10×, optional slow field, afterimage trail), `speed_field`, `steal_speed`.
- **Stretch (G04 gameplay):** `stretch_reach`, `stretch_grab`, `spring_jump`.
- **Mounts (G07):** `mount` (vanilla base, speed multiplier, owner tags, persistence) and `dismount`.
- **Decoys and charm (G09/G10):** `decoy`/`decoy_clear` spawn invulnerable aggro-pulling decoys; `charm`/`charm_end` convert hostile mobs into temporary allies with resistance rolls.
- **Weather and terrain (G20):** `weather` (clear/rain/thunder, restores previous weather), `surface` (ice/fire with block budget and revert), `plant_growth`.
- **Time manipulation (G21):** `time_stop`, `chrono_field`, `time_rewind`.
- **Portals (G22):** `portal_mark`, `portal_open`, `portal_close`.
- Visual/client layers for G04/G07/G09/G10 remain simplified (server state and particles).

### Final 2.0.0 additions (4 nodes)
- **Power mimicry and drain (G11):** `power_drain` (typed damage, self-heal, bar gain, player silence) and `mimic_hero` (temporarily copies another player's active hero through `Grants`, restores the original on expiry, disconnect or server stop, enforces hero player caps and rolls back on rejection).
- **Data-driven pack entities and bosses (G26):** `pack.json` `entities` (map or list) with vanilla `base`, `name`, `health` (1–1024), `damage`, `speed`, `scale` (0.0625–16), `ai` (`melee|ranged|flying|stationary|guard`), `persistent`, `boss`, `model`, `mount`; `spawn_pack_entity` with ownership tags, 8/cast and 16/owner budgets, guard follow and validation.
- **Structure templates (G23 partial):** `structure` builds inline pattern/palette walls (9×9, 0/90/180/270, 512-block budget, `allowWorldEdit`, revert queue, chunk-safe flush). Persistent custom blocks are still open.
- **Stability patch:** 14 review findings fixed (overlapping structure reverts, ghost revert entries, chunk-unload tracking, ownership/budget leaks on death/disconnect, mimicry restore order and cap checks, spectator/respawn handling, vanilla attribute limits).

### 50-item release: performance, systems and new mechanics (59 further nodes: V220–V240)
- **Performance P01–P12:** `RuntimePerf` scopes and `/mvhc perf runtimes`; adaptive zone/shield/sense scan pruning; sync deduplication (appearance layers, stretch, disguise); queue caps and unload-safe cleanup; `LruCache` graph topology cache; `RenderCache`/`FxLod`/`HudCache`; packet coalescing/throttling; chunk-load safety; leak cleanups and regression tests.
- **Systems D01–D15:** melee `HitZones` (head 1.6×, torso 1.0×, arm 0.8×, leg 0.75×); CombatTempo hitstop/kick and damage numbers; suit durability wear/break/repair; material burn stages; blood/gore 2.0 (surface flow, dripping, puddles, damage-type colors); weather wet/melt/`lightning_strike`; Threat Director 2.0; multi-wave street events; quest engine 2.0; dialogue 2.0; ally commands; charm/decoy variants; mount attack/boost/durability; time/portal 2.0; structure templates (`structure_file`, rotation, mirror, pack block support).
- **New mechanics M01–M23:** web swinging, wall/ceiling crawl, vision modes (thermal/xray/detective), stealth, disguise morphs, player possession, perfect dodge/parry, element constructs (ice/fire/earth), aerial dash/hover/lock, speedster afterimage, quake/debris, pocket arena, mastery talents (`mastery_talents`), team finisher config (`team_ups.finisher`), weakness scan/exploit (`scan_target`), 20-reaction library with chain bonus, boss AI 2.0 (phases, enrage, telegraphed attacks, hazards, loot), companions, typed armor/penetration/damage log, first-person feel, Photo Mode 2.0 (filters, lens, pose timeline, presets), pack test scenarios, and arena duels (`duel_*` nodes).
- **V220–V240 nodes:** `appendage_attack`; `disguise`, `end_disguise`, `substance`, `end_substance`; quest/dialogue nodes and 5 events (`on_dialogue_action`, `on_dialogue_end`, `on_quest_start`, `on_quest_complete`, `on_quest_failed`); `lightning_strike`, `melt`, `structure_file`, `ally_command`, `charm_mode`, `decoy_variant`, `decoy_trigger`; and the V240 movement/sense/disguise/combat/world/companion/weakness/duel set. See the [Node Reference](Node-Reference.md#200-additions-104-nodes).
- **Verification (final 2.0.0 run, 2026-12-16):** `gate.py --quick` — hygiene 5/5, 1146 core + 331 hero = **1477/1477** unit tests; full core GameTest suite PASS on Fabric 26.3 (BUILD SUCCESSFUL 5m 35s) and 26.4 (5m 30s) including V190–V240, V250Armor, V250FirstPerson and V260Gallery; NeoForge real client+server smoke PASS on 26.3 and 26.4 (singleplayer and 2-client multiplayer, 20 players, fails=0); 375 nodes confirmed by scanning `graph/nodes/*.java`.
- **Limits:** some client visuals (climbing pose, afterburner trail, speedster vibration layer, distant LOD endpoints) exist only as server state/particles; the real Bedrock client check passed on 2026-12-16.

### Bedrock parity waves
- **Node spec and handlers:** 375 entries (209 action + 131 pure + 35 events; 340 handlers + 35 events) with 0 missing handlers among spec entries. V230 and V240 parity landed: duels, companions, move 2.4, combat tempo, quakes, possession, vision/stealth/scan, constructs and pockets (`duels.ts`, `companions.ts`, `move240.ts`, `tempo.ts`, `quakes.ts`, `possession.ts`, `vision.ts`, `constructs.ts`, `pockets.ts`); `v240math.ts` helpers matched to Java.
- **Runtime:** systems for pack statuses, shields/absorb, zones, senses, allies, revives, advanced projectiles, V192 modules, reactions/weakness/synergies/achievements, recipes generator, accessories, notice center, loadouts/skill codes, training dummy/pack tests, skill tree 3.0, custom block/entity content generation, boss bars, photo mode and screenfx overlays, quest tracker and custom HUD slots, clip-mark fx/sfx, accessibility settings, combat tempo, quakes, element constructs, possession, vision/stealth/scan, pocket arenas, companions and duels.
- **Commands and screens:** `mvhc:act`, `menu`, `skills`, `gear`, `heroskin`, `hero`, `xp`, `refresh`, `origin`, `quest`, `notice`, `codex`, `help`, `loadout`, `skillcode`, `dummy`, `packtest`, `accessibility`, `photo`; ActionForm screens for codex, notice center, dialogue, help, menus.
- **Verification (final 2.0.0 run, 2026-12-16):** build PASS (package 757 KB / 774,800 bytes), **27 parity suites / 276 tests PASS**, BDS simulation **43/43 PASS**. `parity_v230.test.ts` (13 tests) and `parity_v240.test.ts` (22 tests) cover the V230/V240 modules. See [Bedrock Parity](Bedrock-Parity.md) for feature status and gaps.

## 1.9.0 — 2026-12-14

### Combat depth
- **Reactions** (`reactions` in `pack.json`): a status on the victim plus a damage type triggers a reaction — bonus damage, status apply or clear, a per-reaction cooldown and the `on_reaction` graph event. Eight ready reactions ship in the library (freeze + physical → shatter, freeze + fire → steam burst, bleed + sonic → stagger, ...).
- **Weakness sources:** heroes can declare `stats.weak_items` (item id, `#tag`, `ns:*`), `stats.weak_biomes` (biome id or `#tag`) and `stats.weak_mult`; carrying a weak item or standing in a weak biome lowers the hero's outgoing damage.
- **Threat Director** (`threat` in hero JSON, off by default via `config.json` `threat_director`): hero damage builds attention; crossing a band spawns the configured counter team and their hits are typed as the hero's weakness.
- **Street events** (`events` in `pack.json`): weighted, biome/time/cooldown-aware world events that spawn mobs or a boss, grant XP, show a notice and fire `on_street_event`.
- **Budgeted destruction:** `debris_burst` gains a `quota` parameter; a new `break_blocks` node breaks up to a quota inside a radius and restores the blocks later; Java protectors (`WorldRegen.PROTECT`) can block edits.

### Authors and Studio
- **Heropack recipes** (`recipes/*.json`): `crafting_shaped` and `crafting_shapeless` recipes using vanilla items, pack items (`pack:id`), `#tags` or alternative lists. They are injected into the server recipe manager and work in the crafting table.
- **Animation tools:** mirror the whole clip (`<id>_mirror`), per-key cubic-bezier `curve: [x1,y1,x2,y2]` with editor sliders, onion-skin previews of the previous/next key, and new `kick` and `dodge` presets (10 presets total).
- **Graph profile heat map:** debugger traces carry per-node nanoseconds; execution path rows show the duration of every visit and the hottest nodes light up from green to red on the canvas.
- **Single-hero share file (`.mvhchero`):** export one hero with its records and assets into one Ed25519-signed archive (`/mvhc share export`) and import it as a new pack (`/mvhc share import`).
- **HUD behaviors:** HUD elements support `anim` (smoothing seconds), `ghost` (lagging ghost bar), `hit` (shake + glow on hurt), `ring` (cooldown ring) and graph variable/bar bindings (`var:name`, `bar:name`); all four are editable in the HUD designer.
- **Pack tests:** heroes can declare `tests`; `/mvhc packtest start|stop` records a baseline and checks dummy damage/hits, bars and variables, firing `on_packtest`.
- **Bedrock export:** `/mvhc export bedrock <pack> <path>` converts heropack items, recipes, item textures and language files into a `.mcaddon` (behavior + resource pack).
- **Accessory slots:** items with `accessory_slot` can be equipped and unequipped by right-clicking; swapping returns the previous item.

### Accessibility and polish
- New **Reduce motion** setting; screen shake is capped at 60% and screen flash at 80%; Reduce motion zeroes shake, flash and impact feel.
- Colour-blind friendly pattern strips on status chips; plain-text SFX subtitles are converted to generated language keys so vanilla subtitles show them.
- **Photo Mode (F9):** pauses the single-player world, hides the HUD, switches to a third-person front camera with free camera movement (WASD/space/shift, drag to look, scroll for FOV), opens a pose library built from the animation presets (`[` `]` pose, `,` `.` pose time), `P` clean view, `R` reset. Closing restores camera type, HUD and poses.
- Hero Codex lists weaknesses and pack recipes; `/mvhc codex` opens it. `/mvhc threat` shows the current threat band.
- New graph nodes: `break_blocks`, `hitstop`, `spawn_boss`, `combo_advance`, `combo_reset`, `combo_count`, `combo_finisher_ready`, `on_combo_finisher`, `on_skill_unlock`, `skill_rank`, `on_achievement`.

### Fixes
- Key layout migration now includes the new Photo Mode key.
- The graph debugger panel keeps its compact height on small screens (timings live in the execution path list).

## 1.8.0 — 2026-12-13

### Custom HUD Designer (new)
- Press **F7** to open the HUD designer and build your own HUD instead of the core panel.
- Four starting templates: **Core panel**, **List** (text lines top-left), **Edges** (bars bottom-left, power icons on the right) and **Corner** (compact bottom-right block).
- Add text, bars, power lists, images and boxes; drag them anywhere. Elements snap to 9 screen anchors, so the layout keeps its place on every window size and GUI scale.
- Text supports placeholders such as `{hero}`, `{health}`, `{level}`, and elements can show only when a condition is true.
- Images and bar fills can use any texture from your heropack, including ones drawn in the pixel editor.
- Save the layout for yourself, or attach it to a hero (`hud_layout`) so everyone who plays that hero gets it.
- Undo (Ctrl+Z), arrow-key nudging, Delete, and a movable side panel.

### Custom Boss Bars (new)
- Bosses can use a custom bar: fill colour, width, height, optional frame and fill images, and phase notches.
- Set it in the Boss Designer with a live preview, or in JSON with `"bar": {...}`. `"style": "vanilla"` keeps the normal bar.

### Boss Designer (new)
- Create bosses with health, bar colour and up to 8 phases (threshold, title, colour, damage boost, message, effect).
- Test a boss in-world with one click. New `spawn_boss` graph node.

### Training Dummy (new)
- Spawn a 1000 HP training dummy from the Studio to test powers and see damage numbers. It heals itself.

### Node editor
- Press **H** for the undo history panel: every change is listed with a short label; click an entry to jump back to it.

### Pack loading
- Heropacks now load once while Minecraft starts, in the background. Joining a world no longer reloads anything.
- After changing a pack while the game is open, refresh with **F8 → Reload Resources**, **Ctrl+R**, or `/mvhc reload`. A notice reminds you when packs changed.

### Fixes and performance
- Thread-safe caches for pack items, creative tabs and grants.
- Text wrapping cache now respects the GUI scale (wrong line breaks after changing GUI scale).
- Boss bars without a `bar` field no longer turn into a custom bar by accident.

### Also in 1.8.0
- **Damage numbers:** flying hit numbers with normal, critical (falling hits), heavy and blocked colours; client setting `damage_numbers`.
- **Hero achievements** (`achievements`): goals on ability uses, level, skills, kills or active synergies; grants XP, a notice and the `on_achievement` event.
- **Synergies** (`synergies`) and **team-ups** (`team_ups`): owned-skill combinations and nearby-partner bonuses that change cooldown/damage and unlock moves.
- **Loadouts and skill codes:** save two skill builds (A / B) from the skill tree and copy/paste the tree as a `MVHC1.…` code (Ctrl+C / Ctrl+V).
- **HUD layouts, bosses and boss bars** are documented on [Custom HUD and Boss Bars](Custom-HUD-and-Boss-Bars.md).

## 1.7.0 — 2026-12-12
### Skill Tree, rebuilt
- **Any direction:** trees can grow top-down, bottom-up, sideways or out from the centre. Pipes bend along the main axis between two skills, so every layout reads correctly.
- **Three clear states:** green = unlocked, pulsing gold = can be unlocked now, grey with a padlock = locked (red for a blocked exclusive path). A legend sits under the tree and each hero can recolour the states with `skill_style`.
- **Ranks, modifiers and paths:** multi-rank skills (`0/3`), cooldown / cost / damage / **range** modifiers (range now really changes melee, cone, sweep, slam and beam reach), new abilities from skills, evolved effects at max rank, exclusive paths and respec.
- **Hidden skills:** `"hidden": true` shows `???` until the skills before it are owned.
- **Zones:** `skill_zones` split the tree into named, coloured areas (Attack, Defence, Movement…).
- **Unlock animation:** light runs down the pipe, the skill flashes and chimes.
- **Search and keyboard:** just type to search (matches glow, the rest fade), arrows move between skills, Enter unlocks, Home resets the view.
- **Mini map** for trees bigger than the window, and a **two-step respec** ("Sure?") so you never reset by accident.
- **Mastery:** every power levels up with use (I–V at 20/60/140/280/500 uses): +3% damage and −2% cooldown per level, a notice on level up and progress bars in the tree. Turn it off per hero with `"mastery": false`.

### Skill Tree Editor (F8)
- Click an empty cell to add a skill (linked to the selected one), drag to move, drop on another skill to swap.
- Per-skill **button size**, **icon picker** (every item plus your pack textures), hidden toggle, badge, rank, modifiers.
- **Auto layout** in 7 shapes: top to bottom, bottom to top, left to right, right to left, from the centre, star, zigzag.
- **Zone from this branch**, zone names and colours, state colours, copy / paste the whole tree. The grid grows with the window.

### Power tools
- **Power Recipe (Power DNA):** build a power from four cards (comes from / shape / motion / effect) plus colour, damage, cooldown and range. It writes a real, valid graph you can keep editing.
- **Copy / paste** abilities and whole skill trees through the clipboard, with safe unique ids.
- **Prefabs:** "Save as prefab" turns damage, range, ticks and other numbers into settings; "Insert prefab" opens a form with sliders.

### Feel and input
- **Combo chains and finishers:** `combo_advance`, `combo_reset`, `combo_count`, `combo_finisher_ready`, `on_combo_finisher`.
- **Hitstop / impact camera:** the `hitstop` node now gives a visible FOV kick and shake (Impact feel setting 0–100%).
- **Mouse wheel input:** `scroll_up` / `scroll_down` abilities.

### Bosses, quests, menus
- **Multi-phase bosses** with their own boss bar (title, colour, damage and effects change at health thresholds).
- **Pinned quest tracker** on the HUD, **NPC Dialogue 2.0** (portrait, typing text, 1–4 keys), **Ability Wheel 2.0** (live cooldown fill, active / passive look).
- Effects can attach to a **target**, a **block face** or **between** two points; the FX editor shows a live **cost meter**.

### Changes
- **The mod now ships with no heroes.** Create your own in F8, or get the starter pack with `/mvhc example`.
- Boss bars leave players who change dimension; notice cards keep space for vanilla toasts.
- Faster skill screen (skill points are counted once per frame).

## 1.6.0 — 2026-12-12

### Animation Timeline Events (server-driven)
- **Three event channels on every clip:** add **Graph**, **Sound (SFX)** and **Visual Effect (VFX)** marks on the animation timeline. Marks run on the server on the exact tick they are placed; the editor shows each mark as tick, seconds and frame (with an optional source FPS).
- **New `on_clip_mark` node:** a mark starts any power graph (damage, area checks, projectiles, costs) at that moment of the animation.
- **Clean cancelling:** releasing the key, stun, death, hero or form change, another clip taking over, leaving and pack reload all stop the clip. Future marks never fire, looping sounds stop, nothing already dealt is undone.
- **Looping clips for hold and toggle abilities:** a looping clip repeats while the ability is held and fades out on release. Each mark can run once per use or **every lap**.
- **Multiplayer correct:** players who join or walk into range mid-clip see it from the right moment, past bursts are not replayed, and the stop reaches every player who was watching.
- **Try in world & live trace:** one button plays the saved clip on your character (creative or pack admin). Next to every mark the editor shows what happened on the server: ran on tick N, or cancelled and why.
- **Editor workflow:** drag marks on the timeline, copy and remove them, undo with **Ctrl+Z** (32 steps). Pick an existing sound/effect or type a new name to create one: a new effect opens the FX editor and returns you to the same spot in the clip. **Uses** shows every clip sharing a sound or effect and can split off one clip's copy.

### Notification Center
- **Smarter notice cards:** each notice has its own identity, priority and overflow handling (4 visible, 8 waiting, the rest summarised with a count). Repeated gains merge ("Crystal ×12") and quest updates change the same card instead of spamming new ones.
- **Live quest cards:** real progress as a number and a filling bar, a result view on completion, and a clear look for cancelled quests.
- **Notification Center (Home key):** the last 100 notices of the session, filters (unread, source, type), full text, pinned quests, clear history, and **Open details** to jump to the quest, item or Studio error.
- **Notice Designer in F8:** icon, translatable title, `{value}/{goal}` placeholders, progress bar, sound and duration, with a rehearsal that never touches the real history.
- **Player preferences:** per source normal / history only / muted, reading time, reduced motion and volume. Vanilla toasts keep their own space next to MVHC cards.
- **New nodes:** `notice_create`, `notice_update`, `notice_close`.

### Quests, Expressions & Feedback
- **Quest nodes:** `start_quest`, `advance_quest`, `quest_progress`, `quest_goal`, `quest_active`, `quest_done` with XP and origin rewards (no overflow, no double rewards).
- **New expression functions:** `sin`, `cos`, `atan2`, `if(condition, yes, no)` and `smoothstep(low, high, x)`.
- **Why did my ability fail?** A rejected ability now tells you its failed condition, and the low-energy warning leads to the Energy & Abilities page.
- Origin, quest and hero-limit messages moved from chat to notice cards.

### Studio
- **Crash recovery review:** compare the last working version, your draft and the differences side by side before restoring.
- **Co-op editing:** edits to different fields of the same pack are both kept; edits to the same field are shown as a conflict instead of silently overwriting.

### Fixes & Performance
- **NeoForge 26.4:** fixed a crash on dedicated server / world start caused by command permission checks (this also affected the 1.5.0 NeoForge 26.4 file).
- **World regen:** repairs in unloaded chunks retry instead of being lost; a full queue stops new debris instead of dropping old repairs.
- **Hero scale:** smooth per-tick scale transitions; temporary scale no longer survives relog or respawn.
- **Suit Pedestal:** summoning swaps your armor with the pedestal instead of duplicating or losing items.
- Test Dummy and Suit Pedestal names are now translated; the animation blend mode selector shows readable labels.
- Faster hero-limit checks, one-pass skill bonuses, cached origin parsing, a single ritual scan per check and a rolling DPS window for the dummy.
- Pack installs stream to disk and swap atomically (the previous install stays if a download fails); the Pack Browser only shows the latest refresh.
- **260 nodes** in total (10 new). Localization: **2,663 keys across 21 languages**.

## 1.5.0 — 2026-12-11

### Multi-Loader & Platform
- **4 Native Targets:** Full support for **Fabric 26.3**, **NeoForge 26.3**, **Fabric 26.4**, and **NeoForge 26.4**.
- **Unlimited Heropack Assets:** Removed the 16 MB heropack asset cap for large cinematic packs.

### Major Features & Gameplay Systems
- **3D Hologram Skin, Armor & Emissive Painting Studio:** Rotatable 3D character painter inside F8 (`Pixel Editor → 3D Hologram Paint`) with Body/Outer Overlay toggles, Emissive glow layer, 6-part isolation, Brush/Eraser/Fill/Picker/Shade/Mirror, HSV sliders, 16-color palette, and Undo/Redo.
- **3D Hero Codex & Showcase:** 3-column encyclopedia (`F8 Guide → Hero Codex`) with pack tabs, search across lore and media appearances, auto-rotating 3D preview, powers, base stats, and unlock origin info.
- **Unlimited Flexible Hero Origin Engine:** Unlock heroes via `equipment`, `injection` (serums), `ritual`, `event`, `quest`, or Node Graphs (`grant_origin`, `revoke_origin`, `has_origin`, `/mvhc origin grant|revoke|list`).
- **World Hero Player Limits (`max_players`):** Limit how many players can wear a hero per world, overridable or disableable via `/mvhc limit status|set|global|reset`.
- **Real-World Debris Destruction & Auto-Regen (`WorldRegen`):** `debris_burst` launches real blocks and restores them block-by-block while protecting bedrock, chests, and block entities.
- **Dynamic Hero Scale Engine (No Pehkui Needed):** Smooth `0.15x–6.0x` scaling with reach, step height, and fall scaling (`set_scale`, `reset_scale`, `get_scale`).
- **Advanced Movement, Camera FX & Screen Overlays:** `wall_run`, `slide`, `phase`, 4 `flight_profile` modes (`hover`, `jet`, `glide`, `rocket`), `camera_fx` (zoom/roll/ease), and `screen_fx` (`vignette`, `speed_lines`, `scanlines`, `chromatic`, `radial_flash`).
- **Accessory Slot System:** Dedicated `ring`, `amulet`, `belt`, `cape`, `wrist` slots with `/mvhc accessory list|equip|unequip`, `has_accessory` node, and F8 `Items` slot selector.
- **Suit Pedestal, First-Person Visor HUD & Radial Ability Wheel:** Full-armed 3D Hall of Armor pedestals (`/mvhc pedestal place|summon`), 1st-person visor HUD with live target scanner, and hold **`G`** Radial Ability Wheel.
- **NPC/Boss & Branching Dialogue/Quest Engine:** First-meet vs repeat greetings, random variants, conditional entry rules (night/day/origin/quest), weighted random branches, and persistent quest rewards.
- **Test Dummy & Server Policy:** Spawn DPS training dummies (`/mvhc dummy`, `/mvhc dummy clear`) and configure server pack/node policies (`/mvhc policy unsealed|block|unblock`).
- **24 New Nodes (250 Total):** `telekinesis_grab`, `telekinesis_throw`, `throw_return`, `grapple_swing`, `beam_clash`, `time_field`, `combat_portal`, `team_up`, `mirror_dimension`, `combo_step`, `debris_burst`, `set_scale`, `reset_scale`, `get_scale`, `wall_run`, `slide`, `phase`, `flight_profile`, `camera_fx`, `screen_fx`, `has_accessory`, `grant_origin`, `revoke_origin`, `has_origin`.

### MVHC Studio (F8) & Example Pack
- **Block Family & Origin Serum Creator** (8 vanilla block families + serum items in `Items → Block & Serum Creator`).
- **In-Game Community Pack Browser** (`Guide → Discover Community Packs`, HTTPS + SHA-256) + **Open Wiki** shortcut + `/mvhc example [archetype]`.
- **Studio Auto-Save & Crash Recovery**, **Interactive Guided Tour**, **Prefab Library**, and **Co-op Studio Sync**.
- **Graph Editor `Tidy` & `Clean`** (topological auto-layout and unused orphan node pruning).
- **Model Editor** emissive texture and idle animation selectors + expanded GeckoLib/Bedrock/Blockbench animation import.
- **`mvhc_example` expanded to 6 heroes:** Storm Monk, Solar Sentinel, Volt Strider, Titan Vanguard, Astral Weaver, and Aegis Drone.

### Fixes & Performance
- Fixed 2D helmet sprite rendering above player & armor stand heads (`LivingHeadArmorMixin`) and missing arms on Suit Pedestals.
- Removed `/mvhc hero <id>` and `/mvhc give` manual equip bypass commands.
- Full disconnect/shutdown memory-leak cleanup, bounded active zone/regen queues, revision-cached origin checks (`0.000376 ms/player-tick` in 20-hero benchmark), and **2,556 localization keys across 21 languages**.

## 1.4.0 — 2026-12-11

### Visual VFX Studio (F8)
- **Live VFX Studio (`F8 → VFX → VFX Studio`):** Dedicated visual studio with a live animated preview stage inside F8, drag-to-rotate camera, clickable multi-layer timeline scrubber, Play/Pause, Loop, per-layer **Hidden** / **Solo**, and one-click **Play in World**.
- **8 One-Click VFX Presets + Recolor All:** `Telekinesis Swirl`, `Spiral Energy Beam`, `Forked Lightning`, `Ground Shatter`, `Orbital Energy Orb`, `Fire Comet`, `Energy Slash Wave`, `Power Aura Burst`.
- **4 New Stylized 3D Layer Kinds:** `wisp` (swirling telekinesis / chaos energy ribbons), `helix` (spiral energy beams with rings), `lightning` (forked jagged arcs), and `spikes` (ground shatter / crystal spikes).

### Advanced Animation Studio (F8)
- **8 One-Click Animation Presets:** `Telekinesis Cast`, `Beam Channel`, `Power Charge`, `Punch Combo`, `Hover Float`, `Hero Landing`, `Guard Block`, `Slash Swing`.
- **Faster Keyframing:** `Mirror L/R` limbs, keyframe Copy/Paste, multi-bone timeline alignment ticks, direct Blockbench `.animation.json` / `.bbmodel` import, and timed **VFX / SFX event markers** (`events`) on the timeline.

## 1.3.0 — 2026-12-10

- **NeoForge 26.3** and **Fabric 26.4** support via a clean loader platform layer.
- Fixed hero panel text piling up on small windows (including 854×480) and GUI scale 1.

## 1.2.0 — 2026-12-10

### New: make a hero without knowing anything

- **Simple Mode** is now what F8 opens. A six-step "My Hero" screen (name and color, appearance, suit and items, powers, creative tab, try it) builds a playable hero with the mouse only: no JSON, no nodes. The full Studio is one click away as **Expert Mode**, and you can switch back at any time. See [MVHC Studio](MVHC-Studio.md#simple-mode).
- **Pixel editor** inside the game: paint the hero skin, suit textures, item and creative tab icons, and effect textures. Pen, erase, fill, color pick, mirror drawing, top and base layers, a body part guide, undo and redo, and a live 3D preview.
- **Creative tab editor**: drag items into the slots you want, drag tabs to reorder them, and set each tab's name, icon and order. You can have several tabs per pack. The layout is saved in the pack (`creative_tabs[].layout`, see [Items and Armor](Items-and-Armor.md#creative-tabs)) and shows up in that order in the creative inventory. Old packs without a layout keep working unchanged.
- **Reload Resources** button in the Studio top bar (also `Ctrl+R`): saves, reloads packs and client resources, and reports the result in a single notice card.

### HUD

- All HUDs now use the same vanilla look as the Studio: flat dark panels, 1 px outlines and the Minecraft font.
- The power bar always shows the power icons side by side with their keys underneath, also on small windows. The narrow-screen list layout is gone; the panel shrinks to stay left of the crosshair instead.
- Extra bars (speed gears, focus and the like) are drawn inside the hero panel rather than as separate boxes. The colored accent strips on panels and notices are removed.
- Unbound power keys show "-" instead of a squeezed "Not Bound".
- Messages a heropack sends to the action bar now appear as notice cards on the right. Vanilla and other mods' action bar messages are untouched.

### Multiplayer and packs

- A local pack no longer hides a different server copy with the same id; the content hash decides.
- Asset downloads retry after a failed transfer.
- Files over 16 MB give a clear warning instead of being cut silently.
- Pack validation now checks that a hair model file exists and warns about unknown names in graph expressions.

### Tools

- `/mvhc perf start|stop|reset|report` measures graph time per hero, HUD time per frame (split into panel, notices, bars and powers) and mvhc network traffic. Operator only; it costs nothing when it is off.

### Internal

- Core Java packages moved from `com.avengers.core` and `com.avengers.client` to `mvhc`. Java addons that imported core classes need to update their imports; heropacks are not affected.

## 1.1.0 and 1.0.0

See the file pages on [CurseForge](https://www.curseforge.com/minecraft/mc-mods/multiverse-heroes-core/files).
