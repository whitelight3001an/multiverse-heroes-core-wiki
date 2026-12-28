# Hero File

Back to [Home](README.md)

Each hero is one file: `heroes/<hero_id>.json`. Every field is optional except the ones a hero needs to be useful: a name and at least one move. Fields the core does not know are kept as they are when the Studio saves.

## Overview

```json
{
  "name": "my_heroes.hero.ember_knight",
  "description": "my_heroes.hero.ember_knight.description",
  "color": "FF7A2E",
  "tags": [],
  "appearance": { },
  "stats": { },
  "animations": { },
  "forms": [ ],
  "morphs": [ ],
  "appendages": [ ],
  "substance": { },
  "bars": [ ],
  "vars": [ ],
  "powers": [ ],
  "skills": [ ],
  "passive": { "nodes": [], "links": [] },
  "passives": [ ],
  "functions": [ ],
  "grant": { },
  "hud": [ ],
  "hud_layout": { },
  "bosses": [ ],
  "achievements": [ ],
  "synergies": [ ],
  "team_ups": [ ],
  "threat": { },
  "tests": [ ]
}
```

`name` and `description` can be plain text or translation keys from `assets/<pack>/lang/*.json`. `color` is a hex color. It is used for the HUD panel, Studio accents and the health bar.

## Appearance

```json
"appearance": {
  "mode": "skin",
  "texture": "my_heroes:textures/ember_knight.png",
  "slim": false,
  "hide": ["head"],
  "models": ["ember_helmet_model"],
  "body": { "bend": true, "face": false, "hair": false, "cape": false }
}
```

| Field | Meaning |
|---|---|
| `mode` | `player` keeps the player's own skin. `skin` uses a 64×64 texture. `model` uses the texture plus extra cube models. |
| `texture` | Skin texture path. |
| `slim` | Slim (3 px) arms. |
| `hide` | Vanilla body parts to hide: `head`, `body`, `right_arm`, `left_arm`, `right_leg`, `left_leg`. |
| `models` | Extra cube models from `models/`. See [Forms, Animations and Models](Forms-Animations-Models.md). |
| `body` | Body systems: bending limbs, animated face, hair parts, cloth cape. See [Forms, Animations and Models](Forms-Animations-Models.md#body-systems). |
| `layers` | Conditional appearance layers (2.0.0): up to 32 `{id, when, models, hide, body, color, opacity}` objects merged when their condition holds. Forms may also redefine layers. See [Forms, Animations and Models](Forms-Animations-Models.md#appearance-layers-200). |

## Suit-up and level-up looks

Since 2.1.0 a hero can decide how the suit appears and how progress is celebrated.

```json
"suit_up": { "style": "nano", "ticks": 26, "ease": "in_out", "color": "42F0E0", "animation": "suit_up", "fx": "aegis_shell" },
"suit_down": { "style": "fade", "ticks": 12 },
"level_up": { "fx": "gold_spiral", "sfx": "level_chime", "color": "FFD86B" },
"skill_unlock": false
```

- `suit_up` and `suit_down` styles: `sweep`, `nano`, `plates`, `burn`, `glitch`, `flash`, `fade`, `none`. Without `suit_down` the suit-up plays backwards. A hero without `suit_up` gets an 18-tick `sweep`.
- `level_up`, `skill_unlock` and `mastery_up` take `fx`, `sfx`, `animation` and `color`. Without them the built-in look plays.
- `false` turns any of them off.
- Form [transitions](Forms-Animations-Models.md#transitions) accept the same `style`.

On Bedrock the suit-up is a color and particle sweep; the suit does not appear pixel by pixel.

## Appendages, morphs and substance (2.0.0)

- **`appendages`** (hero-level, or overridden per form): up to 16 extra limbs/tendrils/wings/hair/tails/branches/tentacles rendered from rig definitions and used by `appendage_attack`. See [Forms, Animations and Models](Forms-Animations-Models.md#appendages-200).
- **`morphs`** (array or object keyed by id): additional transformation presets merged with `forms` (the total is capped at 16). They use the same fields as forms (`id`, `name`, `when`, `appearance`, `scale`, `stats`, `animations`, `transition`, `appendages`, `substance`) and are what `disguise_morph` (`morph` parameter) selects as a preset.
- **`substance`** (hero-level and optionally per form, merged): flags and damage immunities applied while a `substance` node is active or permanently declared:
  ```json
  "substance": { "immune_types": [ "fire", "ice" ], "projectile_pass": true, "fall_immune": true, "liquid": false }
  ```
  `immune_types` accepts built-in/custom type ids, comma strings or `all`/`any`/`*`; `projectile_pass` ignores projectiles, `fall_immune` ignores fall damage, `liquid` prevents drowning, restores air and extinguishes fire. The `substance` graph node adds timed flags, and `end_substance` clears them.

## Stats

Stats change the player directly, with no potions:

```json
"stats": {
  "health": 10, "armor": 4, "toughness": 2, "damage": 3,
  "walk_speed": 0, "sprint_speed": 40, "jump": 30, "scale": 0,
  "knockback_resistance": 20, "step": 0, "reach": 0, "safe_fall": 12,
  "no_fall_damage": false,
  "resist": { "fire": 0.5 },
  "weak": { "ice": 1.5 },
  "weak_items": [ "#minecraft:swords" ],
  "weak_biomes": [ "minecraft:desert" ],
  "weak_mult": 0.5,
  "penetration": 0.25,
  "resist_requires_armor": false
}
```

- `health`, `armor`, `toughness`, `damage`, `step`, `reach` and `safe_fall` are added to the vanilla value. `health: 10` means 5 extra hearts.
- `walk_speed`, `sprint_speed`, `jump`, `scale` and `knockback_resistance` are percentages. `sprint_speed` only applies while sprinting, so normal walking stays at vanilla speed.
- `resist` and `weak` change damage per damage type. See [Combat and Status Effects](Combat-and-Status.md).
- `penetration` (2.0.0, 0–1, default 0) reduces the target's typed resist and vanilla armor effectiveness; it stacks with `penetration` bonuses from skills/forms.
- `resist_requires_armor` (2.0.0, default false): when true, the hero's `stats.resist` table only applies while wearing armor (armor points > 0 or a pack armor piece).
- `weak_items`, `weak_biomes` and `weak_mult` (1.9.0) weaken the hero's outgoing damage while they carry a listed item (`#tag` or `ns:*` allowed) or stand in a listed biome (`#tag` allowed). See [Combat and Status Effects](Combat-and-Status.md#weakness-sources-190).

## Bars

Custom resources such as Chi, Energy or Heat. A hero can have up to 8.

```json
"bars": [ { "id": "chi", "name": "Chi", "max": 100, "color": "67CAFF", "regen": 8, "delay": 1.5, "start": 60, "show": true } ]
```

- `regen`: amount refilled per second. It can be negative, so the bar drains over time.
- `delay`: seconds to wait after spending before refilling starts.
- `start`: the value when the hero is first activated.
- `show`: draw the bar in the hero panel.

Values are saved per player and per hero. Moves spend from bars with `cost`, `spend` or `drain`. If a cost is too high, the bar flashes red; no chat message appears.

## Variables

```json
"vars": [ { "id": "charge", "default": 0, "min": 0, "max": 3, "persistent": true, "sync": true } ]
```

You can have up to 32. A `persistent` variable is saved with the player. A non-persistent one resets every time the hero is activated. A `sync` variable is sent to the client, so the HUD can show it. Graphs read and write variables with `set_var`, `add_var`, `get_var` or `=var.charge` expressions.

## Powers

A hero has one or more **power sets**, and each set has moves:

```json
"powers": [
  { "id": "main", "name": "Storm", "abilities": [ { "id": "palm_strike", "name": "Palm Strike", "icon": "fist", "cooldown": 20, "graph": { } } ] }
]
```

The player switches sets with **[**. Up to 11 key moves fit in a set. The same move id can appear in several sets, but not twice in one set. Move fields are described in [Moves and Graphs](Moves-and-Graphs.md).

`icon` is a built-in power icon: `armor beam blade blast bolt burst clap claw climb cloud core crystal cube dash disc drop eye fist flame frost gear guard hammer hand heal impact jaws jump lock mind missile omni radar ring roar sand shield snare spikes star stealth swap swirl target tentacle throw vine wave web wing`. You can also give a texture from your pack.

## Skills

```json
"skills": [
  { "id": "iron_body", "name": "Iron Body", "description": "+3 hearts", "x": 0, "y": 1, "cost": 1, "level": 1, "requires": [], "bonus": { "health": 6 } },
  { "id": "swift_feet", "name": "Swift Feet", "description": "Faster sprint", "x": 1, "y": 0, "cost": 1, "level": 2, "requires": ["iron_body"], "bonus": { "sprint_speed": 30 } }
]
```

- `x` and `y` set the position in the skill tree grid.
- `level` is the hero level needed.
- `cost` is the skill points needed.
- `requires` lists skills that must be unlocked first.
- `bonus` adds stats.
- `max_rank` (1–10) makes a multi-rank skill; `modifiers` can hold `cooldown_mult`, `cost_mult`, `damage_mult`, `range_mult`, `ability`, `fx` and `unlock_abilities`.
- `exclusive_group`: only one skill of the same group can be owned.
- `icon`: an item id (`minecraft:feather`) or a pack texture (`mypack:textures/icons/dash.png`). `badge`: a short corner tag.
- `size` (0.6–1.8) scales the skill button.
- `hidden: true` shows `???` until every skill in `requires` is owned.

The tree has no fixed direction: place skills anywhere and pipes follow. Hero-level options:

```json
"skill_style": { "owned": "#4FB55A", "open": "#E3B341", "locked": "#5A5F66" },
"skill_zones": [ { "name": "Body", "x": 0, "y": 1, "w": 2, "h": 2, "color": "#D9534F" } ],
"mastery": true
```

- `skill_style` recolours the three states (unlocked / unlockable / locked).
- `skill_zones` draws named, coloured areas behind branches (in F8: *Zone from this branch*).
- `mastery` (default on): each power gains levels I–V at 20/60/140/280/500 uses, +3% damage and −2% cooldown per level. Set `false` to turn it off.
- **`mastery_talents`** (2.0.0): per-ability talent list keyed by ability id, plus `"*"` applied to every ability. Each entry unlocks at a mastery level (1–5) and multiplies parameters:
  ```json
  "mastery_talents": {
    "storm_palm": [
      { "level": 2, "cooldown_mult": 0.9, "damage_mult": 1.1, "cost_mult": 0.9, "range_mult": 1.1, "extra": { } }
    ],
    "*": [ { "level": 5, "damage_mult": 1.2 } ]
  }
  ```
  `cooldown_mult`, `damage_mult`, `cost_mult` and `range_mult` stack multiplicatively; `extra` is passed through as data for custom consumers. Invalid/non-positive multipliers are ignored.

In game: type to search, arrows move, Enter unlocks, Home resets the view, respec asks twice. The F8 Skill Tree editor adds skills by clicking empty cells, moves them by dragging and can auto-arrange the tree (top to bottom, bottom to top, left to right, right to left, from the centre, star, zigzag).

A move with `"requires_skill": "<skill id>"` stays locked until that skill is bought. Hero level is `floor(sqrt(xp / 25))`, up to 50, with one point per level.

Inside the skill tree screen, **Save** switches the **A** / **B** buttons between loading and saving two loadouts per hero (loading resets the tree and buys the saved skills back in order). **Code** copies the current tree as a `MVHC1.…` code; Ctrl+C copies it and Ctrl+V applies a pasted code for the same hero.

## Passives

`passive` is one graph that always runs. Events: `on_activate`, `on_deactivate`, `on_tick`, `on_hit` and `on_hurt`.

`passives` is a list of up to 16 **toggleable** passives. Each player can turn them on or off with `/mvhc passive <name> on|off`. A disabled passive's graph never runs. Turning one off runs `on_deactivate` once, and turning it on runs `on_activate` once.

```json
"passives": [ { "id": "cold_aura", "name": "Cold Aura", "description": "Slows nearby enemies", "graph": { "nodes": [ { "id": "t", "type": "on_tick", "params": { "every": 40 } } ], "links": [] } } ]
```

## Functions

Graphs you can reuse inside one hero. A function starts with `on_call`, ends with `return`, and is run from any graph with the `call` node (inputs `a`, `b`, `c` and `target`, output `result`).

```json
"functions": [ { "id": "solar_charge", "params": [], "graph": { "format": 3, "nodes": [ ], "links": [ ] } } ]
```

## Grant

Gives the hero automatically while a condition holds, and takes it away when the condition stops:

```json
"grant": { "when": { "test": "marked_item", "mark": "storm_suit" }, "priority": 0, "override": false }
```

A vanilla item gets a mark with `/give @s iron_chestplate[custom_data={mvhc:"storm_suit"}]`. A hero the player picked by hand is kept unless `override` is true. For full pack armor, see [Items and Armor](Items-and-Armor.md).

## HUD entries

Up to 8 extra rows under the hero bars:

```json
"hud": [ { "type": "var", "var": "charge", "name": "Charge", "color": "FFD040", "max": 3, "style": "pips" } ]
```

- `type`: `var`, `active`, `text` or `icon`.
- `style`: `bar`, `number` or `pips`.
- `when`: optional condition.

A `var` entry needs a variable with `"sync": true`.

For a full custom HUD (or a per-hero layout), see [Custom HUD and Boss Bars](Custom-HUD-and-Boss-Bars.md): `hud_layout` may be a template name or an object of elements.

## Bosses

```json
"bosses": [ { "id": "storm_warden", "name": "Storm Warden", "health": 300, "color": "blue",
              "bar": { "color": "33CCFF", "width": 220, "height": 8, "marks": true },
              "phases": [ { "at": 0.5, "title": "Phase II", "color": "red", "damage": 1.5, "message": "The storm rises!" } ] } ]
```

Up to 8 phases per boss (threshold `at` 0.01–0.99, optional `fx`, `damage` boost, `message`, `color`). Spawn one from a graph with `spawn_boss` (`boss` = id) or from the Boss Designer's **Test** button. Bar fields are described in [Custom HUD and Boss Bars](Custom-HUD-and-Boss-Bars.md#custom-boss-bars).

## Achievements (1.8.0)

```json
"achievements": [
  { "id": "first_blood", "name": "First Blood", "goal": { "type": "kills", "count": 1 }, "xp": 50 },
  { "id": "palm_master", "name": "Palm Master", "goal": { "type": "uses", "ability": "palm_strike", "count": 50 }, "xp": 100 },
  { "id": "level_ten", "name": "Level 10", "goal": { "type": "level", "value": 10 }, "xp": 200 },
  { "id": "pair", "name": "Synergy", "goal": { "type": "synergies", "count": 2 }, "xp": 100 }
]
```

- `goal.type`: `uses` (ability id in `ability`, target in `count`), `level` (`value`), `skills` (`count` of unlocked skills), `kills` (`count` of player kills) or `synergies` (`count` of active synergies).
- When reached the achievement is marked done once: `xp` (0–100000) is granted, a gold notice is shown and `on_achievement` fires with `achievement`.

## Synergies and team-ups (1.8.0)

```json
"synergies": [ { "id": "storm_echo", "name": "Storm Echo", "skills": [ "iron_body", "swift_feet" ],
                 "ability": "", "cooldown_mult": 0.8, "damage_mult": 1.2, "unlock_abilities": [ "thunder_clap" ] } ],
"team_ups": [ { "id": "storm_pair", "name": "Storm Pair", "with": [ "other_pack:hero" ],
                "radius": 10, "cooldown_mult": 0.85, "damage_mult": 1.15, "unlock_abilities": [] } ]
```

- A **synergy** is active while every skill in `skills` is owned. Active synergies multiply cooldown and damage (`cooldown_mult`, `damage_mult`; `ability` empty = every move, otherwise that move id) and `unlock_abilities` makes moves usable without their skill.
- A **team-up** works like a synergy while another hero player whose hero id is in `with` (`*` or empty = any hero) stands within `radius` (1–48, default 10). It is checked every 10 ticks and shows a notice when it turns on.
- **Team finisher (2.0.0):** add a `finisher` object (or `true`) to a team-up. The `team_up` node then arms a two-player finisher instead of plain bonus damage:
  ```json
  "team_ups": [ { "id": "storm_pair", "with": [ "other_pack:hero" ], "radius": 10,
    "finisher": { "window": 40, "duration": 30, "cooldown": 200, "damage_mult": 1.5,
                  "pose": "team_finisher", "anim": "pair_strike", "ability": "", "partner_ability": "",
                  "event": "team_finisher" } } ]
  ```
  The first activation arms the pair (`window` ticks, 1–200), the partner's activation within the window starts the finisher for `duration` ticks (1–200) with `damage_mult` (0.1–10) and a shared `cooldown` (0–72000). `pose`/`anim` name the cinematic pose/clip, `ability`/`partner_ability` restrict which moves can trigger (`partner_ability` defaults to `ability`), and `event` names the custom event fired on completion.
- Both feed the `team_ups`/`synergies` fields used by `skill`/`requires` checks and the `synergies` achievement goal.

## Threat (1.9.0)

`"threat": { "enabled": true, "per_damage": 1, "decay": 0.05, "bands": [ ... ] }` — the optional Threat Director. See [Combat and Status Effects](Combat-and-Status.md#threat-director-190).

## Pack tests (1.9.0)

```json
"tests": [
  { "id": "palm_hits_dummy", "dummy_damage_min": 8, "dummy_hits_min": 1, "bar": "energy", "bar_max": 20 },
  { "id": "charge_rises", "var": "charge", "var_min": 1 }
]
```

- `dummy_damage_min` / `dummy_damage_max`, `dummy_hits_min` / `dummy_hits_max`: total damage and hit count on all training dummies within 64 blocks between `/mvhc packtest start` and `stop`.
- `bar` with `bar_min` / `bar_max`, `var` with `var_min` / `var_max`: the current bar / graph variable value at `stop`.
- Up to 32 tests. `stop` reports each result as a notice and fires `on_packtest` with `passed`, `failed` and `tests`.

## Tags

`"tags": ["tech"]` marks a technological hero. Tech heroes lose their moves under the `emp` status.

## Health when the maximum changes (2.2.0)

`"health_scaling": "ratio"` in the hero file keeps the share of health when the maximum health changes (10/20 becomes 50/100 and back). The default, `keep`, works as before.
