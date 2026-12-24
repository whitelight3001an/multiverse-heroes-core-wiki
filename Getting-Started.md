# Getting Started

Back to [Home](README.md)

## Install

1. Install a loader for your Minecraft version:

   | Minecraft | Loaders | Java |
   |---|---|---|
   | 26.3 / 26.4 / 26.4.1 | Fabric Loader 0.20.1+ (with Fabric API), NeoForge 26.3+ / 26.4+ | 25 |
   | 1.21.1 | Fabric Loader 0.15+ (with Fabric API), NeoForge 21.1+, Forge 52+ | 21 |
   | 1.20.1 | Fabric Loader 0.15+ (with Fabric API), Forge 47+ | 17 |

2. Put `multiverseheroes-core-<loader>-<minecraft>-<version>.jar` (and Fabric API on Fabric) into `.minecraft/mods/`. Heropacks are the same on every version.
3. Start the game and open a world.

On the first launch the mod creates `.minecraft/mvhc/`, which holds `GUIDE_<language>.txt`, a short guide in your language. The world uses `mvhc/config.json` for [server settings](Commands-and-Settings.md).

## Starter heroes

The mod adds **no heroes by itself**. For six ready heroes, press **`\`** and click **Get the starter heroes**, or run `/mvhc starter` as an operator. You get Volt Strider, Titan Vanguard, Astral Weaver, Aegis Drone, Solar Sentinel and Storm Monk: at least five powers each, a skill tree, a craftable suit and their own animations. It is a normal pack in `.minecraft/mvhc/`, so you can open it in the Studio, change it or delete it.

To make your own hero, create one in F8 (**Wizard** / **New pack**, see [Your First Hero](Your-First-Hero.md)), or as an operator run `/mvhc example [archetype]` to generate a starter pack such as `ex_prism_wake` (archetypes: `prism_wake`, `cinder_stride`, `flint_bastion`, `knot_circle`, `rime_verse`, `keel_circuit`).

Put a heropack folder or `.mvhcpack` archive in `.minecraft/mvhc/` before opening a singleplayer world. Pack textures, item icons, and creative tabs load automatically; you do not need to run `/reload`.

**2.0.x notes:** the mod has 399 graph nodes (including shields, zones, summons, weather/time/portals, pack entities, quests, appendages, disguises, duels) and loads extra pack data from `pack.json` (`statuses`, `custom_blocks`, `entities`) and `quests/`, `dialogues/`, `structures/`. A separate Bedrock add-on port is built from the same packs with `/mvhc:...` commands; see [Bedrock Parity](Bedrock-Parity.md). If a 2.0 pack does not load, `/mvhc issues` names the file and field.

## Pick a hero

Press **`\`** (backslash) to open **Hero select**, choose your hero and press select. The hero panel appears in the top-left corner. It shows:

- health, energy, food and XP
- your power cards and their keys
- every custom bar of the hero (for example the Storm Monk example hero has **Chi**)
- speed gears and extra bars inside the same panel; **F7** opens the HUD designer if you want a different layout

Vanilla hearts, hunger and XP bars are hidden while you are a hero.

To stop being a hero, use **Hero select** again or run `/mvhc hero clear`.

## Default keys

| Key | Action |
|---|---|
| R F C X V | Powers 1–5 |
| B | Power list: choose which move sits on which key |
| [ | Switch power set |
| ] | Skill tree |
| \ | Hero select |
| F7 | HUD designer |
| F8 | MVHC Studio |
| F9 | Photo Mode |

All keys can be changed in Options → Controls. Some moves use other inputs instead of a power key, such as left click, right click, double jump or double sneak. The HUD shows the input next to the move.

## Levels and skills

A hero gains XP from kills and from the `xp` node. Level is `floor(sqrt(xp / 25))`, up to 50, and each level gives one skill point. Open the skill tree with **]** to spend points on stat bonuses or to unlock moves.

## Next steps

- [Your First Hero](Your-First-Hero.md): make your own pack
- [MVHC Studio](MVHC-Studio.md): edit heroes in-game
- [Commands and Settings](Commands-and-Settings.md): server setup
