# Bedrock Parity

Back to [Home](README.md) · [Changelog](CHANGELOG.md)

Multiverse Heroes Core ships a Bedrock add-on port under `bedrock/` (core-only Script API add-on, target 1.26.60 by the project docs). It is a separate implementation from the Java mod: heropacks are compiled into the add-on at build time, and some Java features are intentionally approximate or not present. This page summarizes what the 2.0.0 parity waves cover and where the gaps are.

## Numbers at a glance

| Item | Value | Note |
|---|---|---|
| Bedrock node spec (`node_spec.json`) | **321** | 166 action + 125 pure + 30 events |
| Handlers wired in `nodes.ts` | **291 / 291** action+pure | 0 missing; every spec event has a trigger |
| Java node total in this tree | **375** | 271 (1.9.0) + 45 (Part 1/Part 2/final) + 59 (V220–V240) |
| Java nodes not in the Bedrock spec | **54** | All V230 and V240 nodes (quests/dialogues extras, weather, ally/decoy variants, movement, senses, combat 2.0, world, companions, weakness, duels) |
| Parity test suites | **25 suites / 241 tests PASS** | Executed for final 2.0.0 verification on 2026-12-15 |
| BDS simulation (`tools/bds_sim.py`) | **43 / 43 PASS** | Executed for final 2.0.0 verification on 2026-12-15 |
| Build | `tools/build.py` PASS (package 705 KB) | Executed for final 2.0.0 verification on 2026-12-15 |

These numbers come from the source tree: `bedrock/src/core/generated/node_spec.json` was counted directly (321 keys: 166 action, 125 pure, 30 events), the Java node scan found 375 ids, and the Bedrock test counts come from the test files. The Java counts were verified from source; the Bedrock build, all 25 suites (241 tests) and the BDS simulation were executed for the final 2.0.0 verification on 2026-12-15.

## What is ported

- **Graph engine and expressions:** `expr.ts` matches Java `Expr.java` (16 functions, lazy `if`, smoothstep, limits), and `conditions.ts` covers all **79** Java condition leaves with live `Facts` providers in `hero.ts`/`factmath.ts`.
- **Node families:** legacy 1.5 nodes, 1.6–1.9 additions, V191 Part 1 (shields, absorb, zones, senses, allies, revives, telekinesis/carry/grapple, advanced projectiles, pack statuses), V192 Part 2 (speedster, stretch, mounts, time, portals, weather, charm, decoys), V210 (mimicry, pack entities, structures) and V220 (appendage attack, disguise, substance).
- **Combat and systems:** damage chain with pack statuses, typed reactions, weaknesses, shields/absorbers, zones tick, senses/danger sense, allies, revive/heal area, advanced projectiles, bosses (phases, boss bar, hazards, loot), combos, achievements, synergies, origins, quests (core `quests.ts`; advanced multi-objective 2.0 quest engine is Java-only), notices with priority/merge/history, accessories (`accessory_slot` right-click equip/unequip), loadouts and skill codes (`MVHCB1.`), training dummy and pack tests, skill tree 3.0 UI pieces.
- **Content generation:** `tools/gen_content.py` (called from `gen_bedrock.py`) reads `pack.json` `custom_blocks` (up to 256; families stone/metal/glass/wood/ore/light/altar/pedestal) and `entities` (map or list; vanilla base, name, health/damage/speed/scale clamps, AI, persistent, boss, mount, model) and generates Bedrock behavior/resource pack block and entity JSON, geometry (model or fallback), textures and language entries. `customcontent.ts` mirrors the same id/validation rules at runtime, so nodes resolve generated ids with vanilla fallbacks.
- **HUD and UI:** custom HUD layout subset, quest tracker panel, custom HUD slots, boss bars (custom color/phase from `bosses`), notices, codex/notice center/dialogue/help ActionForm screens, menu forms, skill tree form, photo/screenfx overlay wire fields.
- **Photo and screen effects:** `photo.ts` (free camera, move/turn/fov/roll, filters sepia/noir/warm/cold/vignette, metadata, clean view) and `screenfx.ts` (vignette, tint, scanlines, speed_lines, chromatic, radial_flash with easing and alpha buckets), wired to hud/UI and `/mvhc:photo`.
- **Accessibility:** `/mvhc:accessibility reduce_motion|colorblind on|off|toggle`; reduced motion resets shake/flash; colorblind mode adds text markers. Screen shake/flash are capped in `fx.ts`.
- **Clip marks:** `CLIP_INFO.marks` generated from animation events; clip playback fires `on_clip_mark` and `fx`/`sfx` marks.

## Bedrock commands

`/mvhc:act`, `/mvhc:menu`, `/mvhc:skills`, `/mvhc:gear`, `/mvhc:heroskin`, `/mvhc:hero`, `/mvhc:xp`, `/mvhc:refresh`, `/mvhc:origin`, `/mvhc:quest`, `/mvhc:notice`, `/mvhc:codex`, `/mvhc:help`, `/mvhc:loadout`, `/mvhc:skillcode`, `/mvhc:dummy`, `/mvhc:packtest`, `/mvhc:accessibility`, `/mvhc:photo`. (Java has no `/mvhc:accessibility` command; its equivalent lives in client settings.)

## Known limits (honest status)

- **Node coverage:** the 54 V230/V240 Java nodes are not in the Bedrock node spec, so quest-engine 2.0, dialogue action/events, `structure_file`, `lightning_strike`, `melt`, companion/duel/mount-attack nodes, scan_target, quake, construct, pocket arena, web swing, wall crawl, aerial dash/hover/lock, vision_mode, stealth, disguise_morph, possession, perfect_dodge/parry, ally_command, charm_mode, decoy_variant/decoy_trigger and async quest events do not work on Bedrock yet.
- **Client visuals:** faces/eyes/eyebrows, bending limbs/fingers, hair/beard pieces, suit tear/burn layers, first-person action arm, full gore/limb dismemberment, and surface blood flow are missing or partial. `fx.ts` covers shockwave/emitter/beam/ring as particle layers; custom shaders are not available; camera roll and real screen shaders are approximated or absent.
- **Pack content:** pack loading happens at add-on build time; there is no in-game `/mvhc reload` of new packs. Custom block/entity/geometry support is generated, but Bedrock-specific runtime limitations remain (e.g. no script-driven custom entity components beyond generated JSON).
- **Mechanics approximations:** some systems are labelled "approximate" in the compatibility matrix: `senses` (no xray/thermal layer), `ally`/`summon_ally` (vanilla mob base, no custom model), mount/scale ranges in generated component groups (`SCALES` 1.00–3.00 vs Java 0.05–16.0), `wall_run`/`slide`/`phase`/`flight_profile` (instant impulse, limited persistent hero state), jump stat, armor/resist approximation, statuses (11 fixed + vanilla effects).
- **Verification scope:** Java counts were verified from source; the Bedrock build (package 705 KB), all 25 test suites (241 tests) and the BDS simulation (43/43) passed in the final 2.0.0 verification on 2026-12-15. Real Bedrock client verification of late-wave features (boss bar, photo/screenfx, custom content, HUD quest tracker) was not performed.
