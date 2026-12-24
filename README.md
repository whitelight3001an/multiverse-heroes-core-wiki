# Multiverse Heroes Core — Wiki

**Hero Tutorial in your language:** [English](Hero-Tutorial.md) · [Türkçe](tr/Hero-Tutorial.md) · [Español](es/Hero-Tutorial.md) · [Português (BR)](pt-br/Hero-Tutorial.md) · [Deutsch](de/Hero-Tutorial.md) · [Русский](ru/Hero-Tutorial.md) · [简体中文](zh-cn/Hero-Tutorial.md)

> **New in 2.1.0:** six optional [starter heroes](Getting-Started.md#starter-heroes), [suit-up looks and level-up effects](Hero-File.md#suit-up-and-level-up-looks), powers that [react with the world](Combat-and-Status.md#elements-and-the-world), and Studio drafts that survive a crash. **2.1.1** fixes bugs and makes it easier to [publish your heropack](Addons-and-Shared-Powers.md#publish-on-curseforge). The current Bedrock add-on is **1.1.1**. Please report every issue you find.

Multiverse Heroes Core (mod id `mvhc`) is a data-driven superhero framework for **Fabric, NeoForge and Forge: Minecraft 26.3, 26.4, 26.4.1, 1.21.1 and 1.20.1**. You build heroes as **heropacks**: folders of JSON, textures and sounds. You can also build them in-game with **MVHC Studio** (F8), no Java needed.

Version **2.1.1** fixes blocks, effects and sharing, and writes a page text when you export a heropack as a mod. Version **2.1.0** adds optional starter heroes, suit-up looks, level-up effects and element reactions. Version **2.0.8** fixes crashes and lost items and adds undo and redo to the Studio. Version **2.0.7** adds ranged weapons, add-on mods, shared powers and hero inheritance, a new web swing and full Bedrock export (399 nodes total). Version **2.0.6** ports the mod to Minecraft 1.21.1 and 1.20.1 (every node, the Studio, HUD, effects and sounds; packs need no changes) and fixes HUD label overlap and the codex preview. Version **2.0.5** adds [custom nodes](Custom-Nodes.md): save a graph once in your heropack and use it in every power, plus `/mvhc profile` to see which pack and power uses how much server time (396 nodes total). Version **2.0.4** brings [Bedrock heropacks](Bedrock-Heropacks.md): make and load your own heroes on Bedrock, no Java needed, plus a stability pass for Java and Bedrock. Version **2.0.3** adds [tuning](Tuning.md): 97 gameplay values per pack or hero (395 nodes total). Version **2.0.2** lets heropacks watch, change or replace the built-in systems and build their own from nodes (392 nodes total). Version **2.0.1** added Portal 2.0, body-part attack origins and custom effects/sounds for every system. Version **2.0.0** added 104 graph nodes, the power/entity/world flexibility layers from the 200-hero audit (shields, zones, senses, allies, pack entities, structures, power mimicry, quests/dialogues, appendages, disguises, duels and more), the 50-item performance/systems/mechanics release, and a Bedrock add-on port with 375 node spec entries.

This wiki covers everything a pack author, a server owner and a mod developer needs.

## Start here

| Page | What you learn |
|---|---|
| [Hero Tutorial](Hero-Tutorial.md) | **Start here.** Make and play a hero step by step, with pictures: Java (Simple Mode, mouse only) and Bedrock (add-on 1.1.1). In 7 languages |
| [Getting Started](Getting-Started.md) | Install the mod, make your first hero, the default keys |
| [Your First Hero](Your-First-Hero.md) | Step-by-step: a new pack with one hero and one move, by hand and in the Studio |
| [MVHC Studio](MVHC-Studio.md) | The in-game editor: Simple Mode, pixel editor, creative tab editor, and Expert Mode tab by tab |
| [Custom HUD and Boss Bars](Custom-HUD-and-Boss-Bars.md) | Design your own HUD (F7), per-hero layouts, HUD behaviors, custom boss bars, boss designer, training dummy |
| [Changelog](CHANGELOG.md) | What changed in each version (latest: **2.1.1**) |
| [Bedrock Heropacks](Bedrock-Heropacks.md) | Make and install your own heropacks on Bedrock: template, skin slots, items, sounds, limits |
| [Bedrock Parity](Bedrock-Parity.md) | The Bedrock add-on port: node/spec coverage, tests, supported features and honest limits |

## Making heropacks

| Page | What you learn |
|---|---|
| [Heropack Structure](Heropack-Structure.md) | Folders, `pack.json`, custom blocks, pack entities, structures, quests, dialogues, `.mvhcpack` archives |
| [Hero File](Hero-File.md) | Name, look, stats, bars, variables, skills, passives, grants, HUD entries, achievements, synergies, team-ups, threat, pack tests |
| [Tuning](Tuning.md) | **2.0.3:** change how the built-in systems feel (98 keys: flight, web swing, combat, mounts, allies...) per pack, per hero or from a graph |
| [Moves and Graphs](Moves-and-Graphs.md) | Power sets, move modes and inputs, costs, node graphs, data wires, expressions, scripts, functions |
| [Conditions Reference](Conditions-Reference.md) | Every condition test for `requires`, `branch` and forms |
| [Custom Nodes](Custom-Nodes.md) | **2.0.5:** make your own reusable nodes in a pack's `nodes` folder, and find slow powers with `/mvhc profile` |
| [Node Reference](Node-Reference.md) | All 399 nodes with their parameters and outputs (2.0.0 additions grouped at the end) |
| [Forms, Animations and Models](Forms-Animations-Models.md) | Transformations, morphs, appearance layers, appendages, curve-based animation, extra model parts, capes, faces, hair, Blockbench import |
| [Items and Armor](Items-and-Armor.md) | Wearable suits that grant a hero, weapons, gadgets, accessories, custom blocks, recipes, icons, creative tabs |
| [Ranged Weapons](Weapons.md) | **2.0.7:** guns and other ranged weapons with ammo, reloading, recoil, aiming and parts |
| [Add-on Mods and Shared Powers](Addons-and-Shared-Powers.md) | **2.0.7:** publish a pack as its own mod, write a power once for many heroes, `extends` |
| [VFX and SFX](VFX-and-SFX.md) | 19 effect layer types and layered sounds |
| [Combat and Status Effects](Combat-and-Status.md) | Damage types, typed armor/penetration, shields, reactions, the Threat Director, pack statuses and conditions |
| [Field Reference](Field-Reference.md) | A short list of every field |

## Running a server

| Page | What you learn |
|---|---|
| [Commands and Settings](Commands-and-Settings.md) | Every `/mvhc` command, `config.json`, client settings, Bedrock commands |
| [Sharing and Pack Protection](Sharing-and-Protection.md) | Multiplayer sync, sealed packs, author keys, remix permission, single-hero `.mvhchero` share files |

## For mod developers

| Page | What you learn |
|---|---|
| [Developer API](Developer-API.md) | Java events, native actions, damage hooks, 2.0 runtime APIs |

## 2.0.0 at a glance

- **Power layer (Part 1, 20 nodes):** `shield`, `absorb_energy`, `zone`, `sense`/`danger_sense`, `summon_ally`/`dismiss_allies`, `second_wind`/`heal_area`, telekinesis/carry/grapple nodes, `projectile_advanced`, pack status nodes, `while_active.phase`, scale 0.05–16.
- **Entity and world layer (Part 2, 21 nodes):** speedster, stretch, mounts, decoys, charm, weather/surface/plant growth, time stop/chrono field/rewind, portals.
- **Final 2.0.0 additions (4 nodes):** `power_drain`/`mimic_hero` (power mimicry), `spawn_pack_entity` (data-driven pack entities and bosses), `structure` (inline structure templates).
- **50-item release (59 further nodes across V220–V240):** appendages, disguise/substance, quests and dialogues (2.0 quest engine, events), weather strikes/melting, `structure_file`, ally commands, charm/decoy variants, melee hit zones, typed armor/penetration/damage log, suit durability, blood 2.0, boss AI 2.0 (phases, telegraphs, enrage, hazards, loot), perfect dodge/parry, quake, constructs, pocket arenas, wall crawl, web swinging, aerial combat, vision modes, stealth, possession, companions, mounts and duels.
- **Performance (P01–P12):** `RuntimePerf` tick scopes and `/mvhc perf runtimes`, adaptive scan pruning, sync deduplication, queue caps, graph/render/HUD caches, packet coalescing and leak cleanup.
- **Bedrock parity:** Bedrock Edition add-on **1.1.1** (early build: expect bugs) with a 399-entry node spec (355 handlers + 44 events, 0 missing), 394 tests, custom block/entity generation, boss bar, photo/screenfx, accessibility, plus V230/V240 parity (duels, companions, move 2.4, tempo, quakes, possession, vision/stealth/scan, constructs, pockets). See [Bedrock Parity](Bedrock-Parity.md) for the gap list (client visuals remain partly approximate; the real Bedrock client check passed on 2026-12-16).

## Quick facts

- Requirements: Minecraft **26.3**, **26.4** or **26.4.1** (**Fabric** + Fabric API or **NeoForge**, Java 25), **1.21.1** (**Fabric** + Fabric API, **NeoForge** or **Forge** 52+, Java 21) or **1.20.1** (**Fabric** + Fabric API or **Forge** 47+, Java 17). Download the file whose name matches your Minecraft version and loader.
- Packs live in `.minecraft/mvhc/<pack_id>/` (with no 16 MB asset cap). They load once while Minecraft starts; after changing a pack run `/mvhc reload` (or F8 → Reload Resources, Ctrl+R).
- A broken pack never stops other packs from loading. `/mvhc issues` tells you the file and the reason.
- The mod adds **no heroes by itself**. Build your own in F8, get the six [starter heroes](Getting-Started.md#starter-heroes) with `/mvhc starter`, or run `/mvhc example [archetype]` (operator) to generate a starter pack for one of the six archetypes: `prism_wake`, `cinder_stride`, `flint_bastion`, `knot_circle`, `rime_verse`, `keel_circuit`.
- Hard limits commonly hit by 2.0 data: 16 forms/morphs, 16 appendages per hero/form, 32 appearance layers, 64 pack statuses per pack, 256 custom blocks per pack, 512 blocks per structure placement, 9×9 inline patterns, 16 pack entities per owner (8 per cast), 79 condition leaves.
