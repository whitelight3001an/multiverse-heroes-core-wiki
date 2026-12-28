# Bedrock Parity

Back to [Home](README.md) · [Changelog](CHANGELOG.md)

Multiverse Heroes Core ships a Bedrock add-on port under `bedrock/` (core-only Script API add-on, target 1.26.60 by the project docs). It is a separate implementation from the Java mod. Since 1.0.4, heropacks can also ship as their own add-ons and load at runtime (see [Bedrock Heropacks](Bedrock-Heropacks.md)), and some Java features are intentionally approximate or not present. This page summarizes what the 2.0.0 parity waves cover and where the gaps are.

> **Current Bedrock add-on: 1.1.1** (first release 1.0.0 on 2026-12-16; still an early build). The add-on has its own version number (the Java mod is 2.2.0). New to it? Start with the [Hero Tutorial](Hero-Tutorial.md#part-2-bedrock-edition). Expect bugs and rough edges, and please report every issue you find.

## Numbers at a glance

| Item | Value | Note |
|---|---|---|
| Bedrock node spec (`node_spec.json`) | **399** | 218 action + 137 pure + 44 events |
| Handlers wired in `nodes.ts` | **340 / 340** action+pure | 0 missing; every spec event has a trigger (35/35) |
| Java node total in this tree | **399** | Matches the Bedrock spec entry for entry |
| Java nodes not in the Bedrock spec | **0** | V230/V240 parity landed: duels, companions, move 2.4, tempo, quakes, possession, vision/stealth/scan, constructs, pockets |
| Parity test suites | **394 tests PASS** | Run for 1.1.1 on 2026-12-24 |
| BDS simulation (`tools/bds_sim.py`) | **43 / 43 PASS** | Executed for final 2.0.0 verification on 2026-12-16 |
| Build | `tools/build.py` PASS (package 757 KB, 774,800 bytes) | Executed for final 2.0.0 verification on 2026-12-16 |

These numbers come from the source tree: `bedrock/src/core/generated/node_spec.json` was counted directly (399 entries: 218 action, 137 pure, 44 events, as of 1.0.6), the Java node library has the same 399, and the Bedrock test count comes from the 1.1.1 test run on 2026-12-24.

## What is ported

- **Graph engine and expressions:** `expr.ts` matches Java `Expr.java` (16 functions, lazy `if`, smoothstep, limits), and `conditions.ts` covers all **79** Java condition leaves with live `Facts` providers in `hero.ts`/`factmath.ts`.
- **Node families:** legacy 1.5 nodes, 1.6–1.9 additions, V191 Part 1 (shields, absorb, zones, senses, allies, revives, telekinesis/carry/grapple, advanced projectiles, pack statuses), V192 Part 2 (speedster, stretch, mounts, time, portals, weather, charm, decoys), V210 (mimicry, pack entities, structures), V220 (appendage attack, disguise, substance) and V230/V240 (combat tempo, quakes, element constructs, possession, vision/stealth/scan, pocket arenas, companions, duels and move 2.4: `tempo.ts`, `quakes.ts`, `constructs.ts`, `possession.ts`, `vision.ts`, `pockets.ts`, `companions.ts`, `duels.ts`, `move240.ts`).
- **Combat and systems:** damage chain with pack statuses, typed reactions, weaknesses, shields/absorbers, zones tick, senses/danger sense, allies, revive/heal area, advanced projectiles, bosses (phases, boss bar, hazards, loot), combos, achievements, synergies, origins, quests (core `quests.ts`; advanced multi-objective 2.0 quest engine is Java-only), notices with priority/merge/history, accessories (`accessory_slot` right-click equip/unequip), loadouts and skill codes (`MVHCB1.`), training dummy and pack tests, skill tree 3.0 UI pieces.
- **Content generation:** `tools/gen_content.py` (called from `gen_bedrock.py`) reads `pack.json` `custom_blocks` (up to 256; families stone/metal/glass/wood/ore/light/altar/pedestal) and `entities` (map or list; vanilla base, name, health/damage/speed/scale clamps, AI, persistent, boss, mount, model) and generates Bedrock behavior/resource pack block and entity JSON, geometry (model or fallback), textures and language entries. `customcontent.ts` mirrors the same id/validation rules at runtime, so nodes resolve generated ids with vanilla fallbacks.
- **HUD and UI:** custom HUD layout subset, quest tracker panel, custom HUD slots, boss bars (custom color/phase from `bosses`), notices, codex/notice center/dialogue/help ActionForm screens, menu forms, skill tree form, photo/screenfx overlay wire fields.
- **Photo and screen effects:** `photo.ts` (free camera, move/turn/fov/roll, filters sepia/noir/warm/cold/vignette, metadata, clean view) and `screenfx.ts` (vignette, tint, scanlines, speed_lines, chromatic, radial_flash with easing and alpha buckets), wired to hud/UI and `/mvhc:photo`.
- **Accessibility:** `/mvhc:accessibility reduce_motion|colorblind on|off|toggle`; reduced motion resets shake/flash; colorblind mode adds text markers. Screen shake/flash are capped in `fx.ts`.
- **Clip marks:** `CLIP_INFO.marks` generated from animation events; clip playback fires `on_clip_mark` and `fx`/`sfx` marks.

## New in 1.1.1

- **Names:** effect and sound names are looked up in the hero's own pack first. Two heropacks can both have an effect called `boom`. `pack:boom` still points to one exact pack.
- **Sounds:** a layer can use `file` or `files`, with or without `.ogg` and `sounds/`, and `delay` or `delay_ticks`, as on Java.
- **Saving:** progress is written before the player has left the world.
- **Heroes** with `abilities` directly on the hero get one power set, as on Java.

## New in 1.1.0

- **Effects:** beam, shockwave, smoke, lightning and spiral layers are built from the pack's shapes, colors and sizes. Before, most of them were one vanilla particle.
- **Vanilla sounds and particles:** every vanilla Java sound id and particle id used in a heropack now plays its closest Bedrock match (for example `minecraft:entity.zombie.hurt` or `minecraft:dripping_honey`). Before, most of them were silent or invisible on Bedrock.
- **Vanilla names:** Java names of mobs, blocks, items and effects are translated when the pack loads (for example `minecraft:evoker` becomes `minecraft:evocation_illager`). When a name exists on both sides with a different meaning, such as `minecraft:snow`, the Java meaning is used. No Bedrock match exists for the effects `glowing`, `luck`, `unluck` and `dolphins_grace`, or for display, marker, interaction, item frame and painting entities.
- **Suit-up and celebrations:** `suit_up`, `suit_down`, `level_up`, `skill_unlock` and `mastery_up` play with their color, effect and sound. The suit does not appear pixel by pixel as on Java.
- **Elements:** the same block reactions as Java. Copper bulbs and lightning rods go as far as the game allows.
- **Temporary blocks:** changes from quakes, telekinesis, weather and structures are saved with the world and restored after a restart or when the area loads again.
- **World edit switch:** there are no claim mods on Bedrock, so only `allow_world_edit` protects blocks.
- **Zones** have `at` and `pull`, effects have the `ground` anchor, and `on_release` follows the Java rule.

## Bedrock commands

`/mvhc:act`, `/mvhc:menu`, `/mvhc:skills`, `/mvhc:gear`, `/mvhc:heroskin`, `/mvhc:hero`, `/mvhc:xp`, `/mvhc:refresh`, `/mvhc:origin`, `/mvhc:quest`, `/mvhc:notice`, `/mvhc:codex`, `/mvhc:help`, `/mvhc:loadout`, `/mvhc:skillcode`, `/mvhc:dummy`, `/mvhc:packtest`, `/mvhc:accessibility`, `/mvhc:photo`, `/mvhc:pvpmove`. (Java has no `/mvhc:accessibility` command; its equivalent lives in client settings.)

## Known limits (honest status)

- **Node coverage:** every Java node (399) is in the Bedrock node spec and wired in `nodes.ts` (`ACTIONS` + `PURES`), including the V230/V240 modules listed above. Parity tests cover the pure math and handler behavior; runtime details can still differ from Java in edge cases.
- **Client visuals:** faces/eyes/eyebrows, bending limbs/fingers, hair/beard pieces, suit tear/burn layers, first-person action arm, full gore/limb dismemberment, and surface blood flow are missing or partial. `fx.ts` covers shockwave/emitter/beam/ring as particle layers; custom shaders are not available; camera roll and real screen shaders are approximated or absent.
- **Pack content:** pack loading happens at add-on build time; there is no in-game `/mvhc reload` of new packs. Custom block/entity/geometry support is generated, but Bedrock-specific runtime limitations remain (e.g. no script-driven custom entity components beyond generated JSON).
- **Mechanics approximations:** some systems are labelled "approximate" in the compatibility matrix: `senses` (no xray/thermal layer), `ally`/`summon_ally` (vanilla mob base, no custom model), mount/scale ranges in generated component groups (`SCALES` 1.00–3.00 vs Java 0.05–16.0), `wall_run`/`slide`/`phase`/`flight_profile` (instant impulse, limited persistent hero state), jump stat, armor/resist approximation, statuses (11 fixed + vanilla effects).
- **Verification scope:** Java counts were verified from source; the Bedrock build (package 757 KB), all 27 test suites (276 tests) and the BDS simulation (43/43) passed on 2026-12-16. Real Bedrock client check (2026-12-16): the 1.0.0 add-on joined a real Bedrock client (1.26.60) in 31 s with no script errors; the core HUD, power cards, resource bars and rage health were checked on screenshots, and powers were triggered and filmed in-game. Late-wave features (V230/V240 nodes) and Bedrock multiplayer were not tried on the real client yet.

## Java 2.2.0 features without a Bedrock version

The nodes `on_incoming`, `on_cancel`, `reflect_damage`, `end_effects`, `lose_target`, `refund_cost` and the portal option `pass: targets` work on Java only. **Export to Bedrock** lists them as warnings.
