# Ranged Weapons (2.0.7)

Back to [Home](README.md)

Any heropack item can be a ranged weapon: add a `weapon` block to a file in `items/`. Damage, ammo, reloading, spread, recoil, aiming, sounds, tracers and weapon parts all come from that block, so a weapon pack needs no code. The server decides every shot. Your own game shows it at once, so firing feels instant.

The mod includes one example pack, **MVHC Arsenal** (`mvhc_arsenal`): the Kestrel Sidearm, its rounds and an optic, in their own creative tab. A weapon does not need a hero, and heroes can use weapons too.

## Controls

| Action | Java | Bedrock |
|---|---|---|
| Fire | Attack (hold for automatic) | Hold use |
| Aim | Hold use | Sneak |
| Reload | `Z` | Swing (attack) |
| Fire mode | `N` | Sneak + swing |
| Attach a part | In the inventory, pick the part up and right-click the weapon with it | Hold the part and use it: it goes on the first hotbar weapon that fits |
| Remove a part | Right-click the weapon with an empty cursor | Sneak and use any part of the same slot |

An empty magazine reloads by itself when you press fire.

## A small weapon

`items/spark_pistol.json`:

```json
{
  "id": "spark_pistol",
  "name": "Spark Pistol",
  "creative_tabs": ["my_pack:gear"],
  "icon": { "mode": "model", "model": "my_pack:item/spark_pistol" },
  "weapon": {
    "hold": "pistol",
    "fire": { "modes": ["semi", "auto"], "rpm": 360 },
    "bullet": { "damage": 5, "range": 60, "falloff": [[20, 1], [50, 0.6]], "headshot": 1.8 },
    "ammo": { "magazine": 14, "item": "spark_cell" },
    "reload": { "tactical": 1.4, "empty": 1.9 },
    "sounds": { "fire": "spark_fire", "reload": "spark_reload" },
    "attachments": ["scope", "muzzle"]
  }
}
```

You can also turn an item into a weapon in Studio (F8): Expert Mode → Items → **Ranged weapon**.

## Fields

Everything is optional. Times are in seconds, angles in degrees, distances in blocks.

| Field | Default | Meaning |
|---|---|---|
| `hold` | `pistol` | `pistol`, `rifle` or `heavy`: how the arms hold it |
| `move_speed` | 1 | Walking speed while held |
| `draw` | 0.35 | Time before the first shot after switching to it |
| `silent` | false | Uses the `silenced` sound and hides the flash |
| `fire.modes` | `["semi"]` | Any of `semi`, `burst`, `auto` |
| `fire.rpm` | 300 | Shots per minute, 6 to 2400 |
| `fire.burst` | 3 | Shots in one burst |
| `fire.pellets` | 1 | Bullets per shot, up to 24 |
| `bullet.damage` | 5 | Damage of one bullet |
| `bullet.type` | `physical` | A [damage type](Combat-and-Status.md) |
| `bullet.range` | 64 | Up to 192 |
| `bullet.falloff` | none | Up to 8 `[distance, multiplier]` pairs |
| `bullet.headshot`, `bullet.limbs` | 1.5, 0.85 | Damage multipliers by body part |
| `bullet.pierce` | 0 | How many targets a bullet goes through |
| `bullet.knockback`, `bullet.ignite`, `bullet.self_push` | 0 | Push, seconds of fire, and recoil push on the shooter |
| `bullet.explosion`, `bullet.explosion_damage` | 0 | Blast radius and damage. The blast does not break blocks |
| `bullet.speed`, `bullet.gravity` | 0 | 0 hits at once. A higher speed makes the bullet travel, and gravity makes it drop |
| `ammo.magazine` | 10 | 0 means no magazine: it fires straight from the inventory |
| `ammo.item` | none | Item used as ammo. Empty means endless reserve |
| `ammo.per_shot` | 1 | Rounds used per shot |
| `reload.type` | `magazine` | `magazine`, `shell` (one by one, fire to stop) or `none` |
| `reload.tactical`, `reload.empty`, `reload.insert` | 1.6, 2.08, 0.5 | Reload with rounds left, reload when empty, time per single round |
| `spread.hip`, `spread.aim` | 2.5, 15% of hip | Spread from the hip and while aiming |
| `spread.move`, `spread.air`, `spread.sneak` | 1.3, 2, 0.75 | Multipliers |
| `spread.per_shot`, `spread.max`, `spread.recover` | 0.3, 4, 0.25 | Growth per shot, limit, and recovery per tick |
| `recoil.pitch`, `recoil.yaw`, `recoil.recover`, `recoil.kick` | 1.5, 0.4, 0.6, 0.5 | Camera kick up and sideways, how much comes back, and how far the gun moves |
| `aim.time`, `aim.zoom`, `aim.speed` | 0.2, 1.25, 0.7 | Time to aim, zoom, walking speed while aiming |
| `aim.offset`, `aim.scope` | `[0,0,0]`, false | Moves the gun while aiming; `scope` draws a scope view |
| `look.muzzle`, `look.flash`, `look.flash_fx` | `[0,0,-0.6]`, true, none | Where the flash appears, and your own effect from `fx/` |
| `look.tracer`, `look.tracer_color`, `look.tracer_width`, `look.casing` | true, `FFE2A0`, 1, true | Tracer line and ejected casings |
| `sounds` | none | `fire`, `silenced`, `empty`, `reload`, `insert`, `ready`, `draw`, `mode`: an id from `sfx/` or a vanilla sound such as `minecraft:block.lever.click` |
| `attachments` | none | Part slots this weapon has: `scope`, `muzzle`, `grip`, `magazine`, `stock` |

A wrong field name or value is listed by `/mvhc issues` and by Studio's Build check.

## Weapon parts

A part is an item with an `attachment` block. `modify` changes any weapon field by its path:

```json
{
  "id": "spark_optic",
  "name": "Spark Optic",
  "icon": { "mode": "model", "model": "my_pack:item/spark_optic" },
  "attachment": {
    "slot": "scope",
    "modify": {
      "aim.zoom": { "set": 2.5 },
      "aim.scope": { "set": true },
      "recoil.pitch": 0.85,
      "ammo.magazine": { "add": 4 }
    }
  }
}
```

A plain number multiplies. `set` replaces, `mul` multiplies and `add` adds. `"silent": true` in `attachment` makes the weapon silent.

### Where the part is drawn (2.1.0)

Attached parts are drawn on the 3D weapon in first and third person, in the scope view and in the Studio preview. The weapon says where each slot is, and the part can add its own correction:

```json
"weapon": {
  "mounts": {
    "forward": "north",
    "scope": { "at": [8, 11, 7], "scale": 1 },
    "muzzle": { "at": [8, 9, 0] }
  }
}
```

- `forward`: the side the barrel points to in the model (`north`, `south`, `east` or `west`).
- `at`: the point in model pixels (0 to 16) where the part sits.
- In the part, `attachment.model` picks a model for the mounted look, and `attachment.mount` takes the same `at` and `scale`.

## Weapon events

| Event node | Runs | Item graph |
|---|---|---|
| `on_weapon_fire` | On every shot | `fire_graph` |
| `on_weapon_hit` | When a bullet damages an entity; gives `target` | `hit_graph` |
| `on_weapon_reload` | When a reload starts | `reload_graph` |

Use the node in a hero's graph to react to weapons, or put a graph straight into the item so it works for everyone who holds it.

## On Bedrock

Weapons are converted together with the pack ([Bedrock Heropacks](Bedrock-Heropacks.md)). Damage, falloff, body parts, piercing, blasts, ammo, reloading, fire modes, parts and item graphs work there. These are different: every bullet hits at once (`speed` and `gravity` are ignored), recoil is a small camera shake, the first-person model is a flat icon in the hand, and there is no scope picture.