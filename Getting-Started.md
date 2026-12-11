# Getting Started

Back to [Home](README.md)

## Install

1. Install **Fabric Loader 0.20.1+** (with **Fabric API**) or **NeoForge 26.3+ / 26.4+** for **Minecraft 26.3** or **26.4**. Java 25 is required.
2. Put `multiverseheroes-core-<version>.jar` (and Fabric API on Fabric) into `.minecraft/mods/`.
3. Start the game and open a world.

On the first launch the mod creates `.minecraft/mvhc/`, which holds:

- `mvhc_example/`: the example heropack (**Storm Monk**, **Solar Sentinel**, **Volt Strider**, **Titan Vanguard**, **Astral Weaver**, and **Aegis Drone**)
- `GUIDE_<language>.txt`: a short guide in your language

The world uses `mvhc/config.json` for [server settings](Commands-and-Settings.md).

Put a heropack folder or `.mvhcpack` archive in `.minecraft/mvhc/` before opening a singleplayer world. Pack textures, item icons, and creative tabs load automatically; you do not need to run `/reload`.

## Pick a hero

Press **`\`** (backslash) to open **Hero select**, choose **Storm Monk** and press select. The hero panel appears in the top-left corner. It shows:

- health, energy, food and XP
- your power cards and their keys
- every custom bar of the hero (Storm Monk has **Chi**)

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
| F8 | MVHC Studio |

All keys can be changed in Options → Controls. Some moves use other inputs instead of a power key, such as left click, right click, double jump or double sneak. The HUD shows the input next to the move.

## Levels and skills

A hero gains XP from kills and from the `xp` node. Level is `floor(sqrt(xp / 25))`, up to 50, and each level gives one skill point. Open the skill tree with **]** to spend points on stat bonuses or to unlock moves.

## Next steps

- [Your First Hero](Your-First-Hero.md): make your own pack
- [MVHC Studio](MVHC-Studio.md): edit heroes in-game
- [Commands and Settings](Commands-and-Settings.md): server setup
