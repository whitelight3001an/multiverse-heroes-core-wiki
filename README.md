# Multiverse Heroes Core — Wiki

Multiverse Heroes Core (mod id `mvhc`) is a data-driven superhero framework for **Fabric & NeoForge, Minecraft 26.3 and 26.4**. You build heroes as **heropacks**: folders of JSON, textures and sounds. You can also build them in-game with **MVHC Studio** (F8), no Java needed.

This wiki covers everything a pack author, a server owner and a mod developer needs.

## Start here

| Page | What you learn |
|---|---|
| [Getting Started](Getting-Started.md) | Install the mod, play the example heroes, the default keys |
| [Your First Hero](Your-First-Hero.md) | Step-by-step: a new pack with one hero and one move, by hand and in the Studio |
| [MVHC Studio](MVHC-Studio.md) | The in-game editor: Simple Mode, pixel editor, creative tab editor, and Expert Mode tab by tab |
| [Changelog](CHANGELOG.md) | What changed in each version (latest: **1.6.0**) |

## Making heropacks

| Page | What you learn |
|---|---|
| [Heropack Structure](Heropack-Structure.md) | Folders, `pack.json`, versions, dependencies, `.mvhcpack` archives |
| [Hero File](Hero-File.md) | Name, look, stats, bars, variables, skills, passives, grants, HUD entries |
| [Moves and Graphs](Moves-and-Graphs.md) | Power sets, move modes and inputs, costs, node graphs, data wires, expressions, scripts, functions |
| [Conditions Reference](Conditions-Reference.md) | Every condition test for `requires`, `branch` and forms |
| [Node Reference](Node-Reference.md) | All 260 nodes with their parameters and outputs |
| [Forms, Animations and Models](Forms-Animations-Models.md) | Transformations, curve-based animation, extra model parts, capes, faces, hair, Blockbench import |
| [Items and Armor](Items-and-Armor.md) | Wearable suits that grant a hero, weapons, gadgets, icons, creative tabs |
| [VFX and SFX](VFX-and-SFX.md) | 19 effect layer types and layered sounds |
| [Combat and Status Effects](Combat-and-Status.md) | Damage types, resistances, weaknesses and the 10 status effects |
| [Field Reference](Field-Reference.md) | A short list of every field |

## Running a server

| Page | What you learn |
|---|---|
| [Commands and Settings](Commands-and-Settings.md) | Every `/mvhc` command, `config.json`, client settings |
| [Sharing and Pack Protection](Sharing-and-Protection.md) | Multiplayer sync, sealed packs, author keys, remix permission |

## For mod developers

| Page | What you learn |
|---|---|
| [Developer API](Developer-API.md) | Java events, native actions, damage hooks |

## Quick facts

- Requirements: Minecraft **26.3** or **26.4** (**Fabric** Loader 0.20.1+ + Fabric API, or **NeoForge** 26.3+/26.4+), Java 25.
- Packs live in `.minecraft/mvhc/<pack_id>/` and load on every world load (with no 16 MB asset cap). Run `/mvhc reload` to reload them while playing.
- A broken pack never stops other packs from loading. `/mvhc issues` tells you the file and the reason.
- The mod ships with one original example pack, `mvhc_example`, with 6 showcase heroes: **Storm Monk**, **Solar Sentinel**, **Volt Strider**, **Titan Vanguard**, **Astral Weaver**, and **Aegis Drone**. Open it in the Studio or browse it in the 3D Hero Codex.
