# Your First Hero

Back to [Home](README.md)

This page makes a small pack with one hero and two moves. It shows two ways to do it: in the Studio, and by hand in JSON. Both give the same files.

## Way 1: in MVHC Studio

1. Open a singleplayer world and press **F8**.
2. Press **New pack**, give it the id `my_heroes` and a name.
3. In the **Hero** tab, set the hero name and a color.
4. In **Look**, keep **Player skin** for now, or import a 64×64 PNG skin.
5. In **Nodes**, press **Open Node Editor** on the first move:
   - right-click the canvas and add **Key pressed**
   - add **Punch** and drag a link from Key pressed `out` to Punch
   - add **Particles** and **Play sound** after it
6. Open the **Build** tab. When it shows no problems, press **Build heropack**. The pack is written to `.minecraft/mvhc/my_heroes/` and reloaded straight away.
7. Press **`\`**, pick your hero and press **R**.

## Way 2: by hand

Create these files:

```
.minecraft/mvhc/my_heroes/
  pack.json
  heroes/ember_knight.json
```

**pack.json**

```json
{
  "id": "my_heroes",
  "name": "My Heroes",
  "format": 4,
  "version": "1.0.0",
  "mvhc_min": "1.0.0",
  "author": "You"
}
```

**heroes/ember_knight.json**

```json
{
  "name": "Ember Knight",
  "description": "Hits hard, dashes through fire.",
  "color": "FF7A2E",
  "appearance": { "mode": "player" },
  "stats": { "health": 6, "armor": 2, "damage": 2, "sprint_speed": 25, "resist": { "fire": 0.5 } },
  "bars": [ { "id": "heat", "name": "Heat", "max": 100, "color": "FF7A2E", "regen": 10, "delay": 1, "start": 100 } ],
  "powers": [
    {
      "id": "main",
      "name": "Ember",
      "abilities": [
        {
          "id": "ember_punch",
          "name": "Ember Punch",
          "icon": "fist",
          "cooldown": 20,
          "graph": {
            "nodes": [
              { "id": "n1", "type": "on_use", "x": 20, "y": 30, "params": {} },
              { "id": "n2", "type": "melee", "x": 140, "y": 30, "params": { "reach": 3.5, "damage": 7, "knockback": 1.2, "damage_type": "fire" } },
              { "id": "n3", "type": "particles", "x": 260, "y": 30, "params": { "particle": "minecraft:flame", "at": "targets", "count": 20 } },
              { "id": "n4", "type": "sound", "x": 380, "y": 30, "params": { "sound": "minecraft:entity.blaze.shoot" } }
            ],
            "links": [
              { "from": "n1", "port": "out", "to": "n2" },
              { "from": "n2", "port": "out", "to": "n3" },
              { "from": "n3", "port": "out", "to": "n4" }
            ]
          }
        },
        {
          "id": "fire_dash",
          "name": "Fire Dash",
          "icon": "dash",
          "cooldown": 40,
          "cost": { "bar": "heat", "amount": 30 },
          "graph": {
            "nodes": [
              { "id": "n1", "type": "on_use", "x": 20, "y": 30, "params": {} },
              { "id": "n2", "type": "dash", "x": 140, "y": 30, "params": { "speed": 2.0, "up": 0.2 } },
              { "id": "n3", "type": "particles", "x": 260, "y": 30, "params": { "particle": "minecraft:flame", "at": "feet", "count": 24 } }
            ],
            "links": [
              { "from": "n1", "port": "out", "to": "n2" },
              { "from": "n2", "port": "out", "to": "n3" }
            ]
          }
        }
      ]
    }
  ]
}
```

Then, in the game:

1. Run `/mvhc reload`. You need to be an operator; in singleplayer the world owner is one.
2. If something is wrong, `/mvhc issues` lists the file and the reason.
3. Press **`\`** and pick **Ember Knight**. **R** is Ember Punch and **F** is Fire Dash. Fire Dash spends 30 Heat, and the Heat bar shows inside the hero panel.

## What to try next

- Give the hero a skin. Put a 64×64 PNG at `assets/my_heroes/textures/ember_knight.png` and use `"appearance": { "mode": "skin", "texture": "my_heroes:textures/ember_knight.png" }`.
- Add an idle animation and a form that turns on below 30% health. See [Forms, Animations and Models](Forms-Animations-Models.md).
- Make a wearable suit that gives the hero. See [Items and Armor](Items-and-Armor.md).
- Add a skill tree. See [Hero File](Hero-File.md#skills).
- Translate names. Put `name` keys like `my_heroes.hero.ember_knight` in the JSON and the text in `assets/my_heroes/lang/en_us.json`.
- Add a 2.0.0 power layer: try `shield` or `zone` for a defensive aura, `summon_ally` for companions, or `projectile_advanced` for a homing/ricochet shot. See the [2.0.0 additions](Node-Reference.md#200-additions-104-nodes).
- Go beyond one hero: declare a `quests/storm_trial.json` + `dialogues/keeper.json`, a `structures/storm_gate.json` template, or a custom block in `pack.json` `custom_blocks` (see [Heropack Structure](Heropack-Structure.md)).
