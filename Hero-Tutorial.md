# Hero Tutorial: Java and Bedrock

**Language:** **English** · [Türkçe](tr/Hero-Tutorial.md) · [Español](es/Hero-Tutorial.md) · [Português (BR)](pt-br/Hero-Tutorial.md) · [Deutsch](de/Hero-Tutorial.md) · [Русский](ru/Hero-Tutorial.md) · [简体中文](zh-cn/Hero-Tutorial.md)

Back to [Home](README.md)

This page takes you from a fresh install to playing your own hero. Part 1 is Minecraft **Java Edition** (Fabric, NeoForge or Forge; Minecraft 26.3, 26.4, 26.4.1, 1.21.1 or 1.20.1), where you make heroes in-game with the mouse. Part 2 is Minecraft **Bedrock Edition**, where you play heroes with the add-on.

| | Java Edition (mod 2.1.1) | Bedrock Edition (add-on 1.1.1) |
|---|---|---|
| Make a new hero in-game | Yes: MVHC Studio (F8) | No: make a Bedrock heropack as files (part 2, step 6) |
| Play heroes | Yes | Yes: the six example heroes |
| Powers, HUD, skill tree | Yes | Yes |

> **The Bedrock add-on is still an early build.** Expect bugs and rough edges, and please report every issue you find on the CurseForge page.

---

## Part 1: Java Edition

### 1. Install

1. Install **Minecraft 26.3, 26.4 or 26.4.1** (Fabric Loader 0.20.1+ with Fabric API, or NeoForge; Java 25), **1.21.1** (Fabric with Fabric API, NeoForge or Forge; Java 21) or **1.20.1** (Fabric with Fabric API, or Forge; Java 17).
2. Put the Multiverse Heroes Core jar for your Minecraft version and loader (and Fabric API on Fabric) into `.minecraft/mods/`.
3. Start the game and open a **singleplayer world**.

The mod adds no heroes by itself. You make them, which is what the rest of this part is about. To look at finished ones first, get the six [starter heroes](Getting-Started.md#starter-heroes) with `/mvhc starter`.

### 2. Open Simple Mode

Press **F8**. The Studio opens on **My Hero** (Simple Mode): six cards that each turn **Ready** when they are done. The 3D preview on the right shows your hero as you change it. You never need to type JSON or touch nodes here.

![Simple Mode: six cards and a live 3D preview](images/tutorial/java_simple_mode.jpg)

### 3. Card 1: Name & Color

Type the hero's name and pick a main color.

### 4. Card 2: Appearance

Choose one of three looks:

- **Your own skin:** the hero keeps your Minecraft skin.
- **Import a PNG:** a 64×64 skin file.
- **Paint one:** opens the pixel editor. Use **Mirror** to paint both sides at once, **Guide** to see which part of the texture is which body part, and the two layers (base and overlay) to add a jacket or a mask.

![Pixel editor with mirror, body-part guide, layers and 3D preview](images/tutorial/java_pixel_editor.jpg)

### 5. Card 3: Suit & Items

Add suit pieces: helmet, chestplate, leggings and boots. **Wearing the suit is what turns a player into your hero**, so add at least one piece. Each piece gets its own icon, which you can also paint.

### 6. Card 4: Powers

Pick the ready-made power cards you want. To make a new one, open **Power Recipe** and choose four cards:

1. **Comes from:** hand, held item, ground or eyes.
2. **Shape:** beam, ring around you, projectile, cone or burst ahead.
3. **Motion:** instant, travels, homing or orbit.
4. **Effect:** damage, knockback, stun, fire or heal yourself.

Click a card to change it (right-click goes back). Then set the color, damage, cooldown and range and press **Apply recipe**.

![Power Recipe: four cards make a playable power](images/tutorial/java_power_recipe.jpg)

### 7. Card 5: Creative Tab

Choose the creative tab your suit and items appear in. Drag items into the order you want. You can add more tabs and give each one a name and an icon.

![Creative tab editor](images/tutorial/java_creative_tabs.jpg)

### 8. Card 6: Try It

The last card checks that everything is ready. Press **Save & Wear Suit**: the pack is saved to `.minecraft/mvhc/<your pack>/`, loaded into the world straight away, and the suit is put on you. **Save Only** saves without wearing it.

### 9. Play your hero

The hero panel appears in the top-left corner with health, energy, your power cards and their keys, and any custom bars.

![Hero HUD panel](images/tutorial/java_hud.jpg)

| Key | Action |
|---|---|
| **R F C X V** | Powers 1 to 5 |
| **B** | Power list: choose which power sits on which key |
| **[** | Switch power set |
| **]** | Skill tree |
| **\\** | Hero select |
| **F7** | HUD designer |
| **F8** | MVHC Studio |
| **F9** | Photo Mode |

You can change every key in Options → Controls. Heroes without a suit can also be picked from **Hero select** (`\`).

![Hero select](images/tutorial/java_hero_select.jpg)

### 10. Going further

- **Hero Wizard** (F8 → Wizard): start from one of six archetypes (flying energy, speed, tank, fighter, elementalist, technology) and get a playable hero in a few clicks.

  ![Hero Wizard](images/tutorial/java_wizard.jpg)

- **Expert Mode** (the **Expert** button): every power is a node graph. Connect *Key pressed* → *Punch* → *Particles* → *Play sound* and you have a move. See [MVHC Studio](MVHC-Studio.md) and [Node Reference](Node-Reference.md).

  ![Node editor](images/tutorial/java_node_editor.jpg)

- **By hand:** a heropack is a folder of JSON files. [Your First Hero](Your-First-Hero.md) builds the same hero in a text editor.
- **Share it:** your pack is a normal folder in `.minecraft/mvhc/`. Zip it or export a sealed `.mvhcpack` (see [Sharing and Pack Protection](Sharing-and-Protection.md)).
- **Something wrong?** Run `/mvhc issues`: it names the file and the reason. After editing files by hand, use F8 → **Reload** (or **Ctrl+R**, or `/mvhc reload`).

---

## Part 2: Bedrock Edition

### 1. Install the add-on

1. Download **MultiverseHeroesCore-Bedrock-1.1.1.mcaddon** from the CurseForge **Files** tab. You need Minecraft Bedrock **1.26.60 or newer**.
2. Open the file. Minecraft starts and imports the behavior pack and the resource pack.
3. Create a world (or edit one), open **Behavior Packs** and activate **Multiverse Heroes Core**. The resource pack comes with it.
4. Turn on cheats if you want to use `/give` or the operator commands. Creative mode is the easiest way to get the suits.

When you join, a **Controls** screen explains the inputs (more in step 4).

### 2. Get a suit

The Bedrock add-on comes with six heroes: **Aegis Drone, Astral Weaver, Solar Sentinel, Storm Monk, Titan Vanguard** and **Volt Strider**. In the creative inventory, search for the hero's name to find its suit pieces.

![Creative inventory search: the Storm Monk suit](images/tutorial/bedrock_inventory.jpg)

### 3. Become the hero

Put on the suit pieces the hero needs, or let the menu do it:

1. Run **`/mvhc:menu`**. The **Hero Equipment** screen lists every hero.
2. Click a hero. The right side shows its stats and which suit pieces you have (for example *Equipped: 0 / 4 required*).
3. Press **Wear from inventory**. When every piece is on, the hero is marked **Current hero**.

![Hero Equipment: pick a hero](images/tutorial/bedrock_menu.jpg)

![All four pieces on: Storm Monk is the current hero](images/tutorial/bedrock_menu_worn.jpg)

### 4. Controls

Add-ons cannot add new keys, so powers use the normal inputs:

| Input | Action |
|---|---|
| Swing with an empty hand (not hitting anything) | Use the selected power |
| Sneak + swing | Select the next power |
| Double sneak | Use the selected power (hold the second sneak for held powers) |
| Jump while in the air | The hero's jump power |
| `/mvhc:act p1` … `/mvhc:act p9` | Use power 1 to 9 |
| `/mvhc:act next` | Select the next power |
| `/mvhc:menu` | Hero menu |
| `/mvhc:skills` | Skill tree |

Tip: bind `/mvhc:act p1` … `p5` to the macro keys in the game's keyboard settings and you get power keys like on Java.

![The Controls screen in game](images/tutorial/bedrock_controls.jpg)

### 5. Play

The hero panel shows your health, the power cards (the selected one is highlighted) and the hero's bars, such as **Chi** for Storm Monk.

![Storm Monk using Palm Strike, with the hero panel](images/tutorial/bedrock_hud_power.jpg)

More commands: `/mvhc:skills` (skill tree), `/mvhc:photo` (photo mode), `/mvhc:accessibility reduce_motion on` (calmer screen effects). The full list is in [Commands and Settings](Commands-and-Settings.md).

### 6. Your own heroes on Bedrock

Since add-on 1.0.4 you can make and load your own heropacks on Bedrock, no Java needed. A Bedrock heropack is its own add-on (a behavior pack and a resource pack) that uses the same hero JSON as Java. Start from the template and follow [Bedrock Heropacks](Bedrock-Heropacks.md). What works on Bedrock and what is still different from Java is listed in [Bedrock Parity](Bedrock-Parity.md).

### Reporting bugs

The Bedrock add-on is still an early build. If something breaks, please report it on the CurseForge page with your Bedrock version, the hero and power you used, and what happened. A screenshot helps a lot.
