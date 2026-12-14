# Multiverse Heroes Core — Wiki

Multiverse Heroes Core (mod id `mvhc`) is a data-driven superhero framework for **Fabric & NeoForge, Minecraft 26.3 and 26.4**. You build heroes as **heropacks**: folders of JSON, textures and sounds. You can also build them in-game with **MVHC Studio** (F8), no Java needed.

This wiki covers everything a pack author, a server owner and a mod developer needs.

## Start here

| Page | What you learn |
|---|---|
| [Getting Started](Getting-Started.md) | Install the mod, make your first hero, the default keys |
| [Your First Hero](Your-First-Hero.md) | Step-by-step: a new pack with one hero and one move, by hand and in the Studio |
| [MVHC Studio](MVHC-Studio.md) | The in-game editor: Simple Mode, pixel editor, creative tab editor, and Expert Mode tab by tab |
| [Custom HUD and Boss Bars](Custom-HUD-and-Boss-Bars.md) | Design your own HUD (F7), per-hero layouts, HUD behaviors, custom boss bars, boss designer, training dummy |
| [Changelog](CHANGELOG.md) | What changed in each version (latest: **1.9.0**) |

## Making heropacks

| Page | What you learn |
|---|---|
| [Heropack Structure](Heropack-Structure.md) | Folders, `pack.json`, versions, dependencies, `.mvhcpack` archives |
| [Hero File](Hero-File.md) | Name, look, stats, bars, variables, skills, passives, grants, HUD entries, achievements, synergies, team-ups, threat, pack tests |
| [Moves and Graphs](Moves-and-Graphs.md) | Power sets, move modes and inputs, costs, node graphs, data wires, expressions, scripts, functions |
| [Conditions Reference](Conditions-Reference.md) | Every condition test for `requires`, `branch` and forms |
| [Node Reference](Node-Reference.md) | All 271 nodes with their parameters and outputs |
| [Forms, Animations and Models](Forms-Animations-Models.md) | Transformations, curve-based animation, extra model parts, capes, faces, hair, Blockbench import |
| [Items and Armor](Items-and-Armor.md) | Wearable suits that grant a hero, weapons, gadgets, accessories, recipes, icons, creative tabs |
| [VFX and SFX](VFX-and-SFX.md) | 19 effect layer types and layered sounds |
| [Combat and Status Effects](Combat-and-Status.md) | Damage types, resistances, weaknesses, reactions, the Threat Director and the 11 status effects |
| [Field Reference](Field-Reference.md) | A short list of every field |

## Running a server

| Page | What you learn |
|---|---|
| [Commands and Settings](Commands-and-Settings.md) | Every `/mvhc` command, `config.json`, client settings |
| [Sharing and Pack Protection](Sharing-and-Protection.md) | Multiplayer sync, sealed packs, author keys, remix permission, single-hero `.mvhchero` share files |

## For mod developers

| Page | What you learn |
|---|---|
| [Developer API](Developer-API.md) | Java events, native actions, damage hooks |

## Quick facts

- Requirements: Minecraft **26.3** or **26.4** (**Fabric** Loader 0.20.1+ + Fabric API, or **NeoForge** 26.3+/26.4+), Java 25.
- Packs live in `.minecraft/mvhc/<pack_id>/` (with no 16 MB asset cap). They load once while Minecraft starts; after changing a pack run `/mvhc reload` (or F8 → Reload Resources, Ctrl+R).
- A broken pack never stops other packs from loading. `/mvhc issues` tells you the file and the reason.
- The mod ships with **no heroes**. Build your own in F8, or run `/mvhc example [archetype]` (operator) to generate a starter pack for one of the six archetypes: `prism_wake`, `cinder_stride`, `flint_bastion`, `knot_circle`, `rime_verse`, `keel_circuit`.
