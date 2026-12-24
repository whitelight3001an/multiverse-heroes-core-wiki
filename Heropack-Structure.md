# Heropack Structure

Back to [Home](README.md)

## Folder layout

A heropack is a folder in `.minecraft/mvhc/`. The folder name is the **pack id**: lowercase `a-z`, `0-9` and `_`. Folders whose name starts with `.` or `_` are skipped.

```
.minecraft/mvhc/<pack_id>/
  pack.json
  heroes/<hero>.json         heroes
  items/<item>.json          armor, weapons, gadgets
  animations/<name>.json     keyframe animations
  models/<name>.json         extra cube models
  fx/<name>.json             visual effects
  sfx/<name>.json            layered sound events
  recipes/<name>.json        crafting recipes for pack items (1.9.0)
  quests/<id>.json           quest definitions (2.0.0)
  dialogues/<id>.json        dialogue trees (2.0.0)
  structures/<id>.json       structure templates for `structure_file` (2.0.0)
  powers/<id>.json           powers shared by several heroes (2.0.7, see Addons-and-Shared-Powers.md)
  nodes/<id>.json            custom nodes for every hero in the pack (2.0.5, see Custom-Nodes.md)
  heads/<name>.json          hair / head parts
  assets/<pack_id>/
    textures/...             skins, model textures, icons
    sounds/...               .ogg files
    sounds.json              optional, generated from sfx/ when missing
    lang/<language>.json     translations, e.g. en_us.json
```

A folder without `pack.json` is skipped. The `assets/` folder is loaded as a resource pack automatically. The mod also generates item models, equipment files and `sounds.json` entries in memory, so you do not have to write them. Files you write by hand always win.

Packs load once while Minecraft starts (joining a world does not reload them). `/mvhc reload` refreshes everything, and `/mvhc reload <part>` reloads only one part: `heroes`, `items`, `animations`, `models`, `fx`, `sfx`, `recipes`, `quests`, `dialogues`, `nodes`, `sounds`, `textures` or `lang`. In game, F8 → **Reload Resources** (or Ctrl+R) does the same. Recipes are picked up when the server recipe manager loads, so rejoin the world after editing `recipes/`. Structure templates in `structures/` are read when a `structure_file` node runs, so no separate reload step is needed.

## pack.json

```json
{
  "id": "my_heroes",
  "name": "My Heroes",
  "format": 4,
  "version": "1.2.0",
  "mvhc_min": "1.0.0",
  "author": "You",
  "description": "What the pack contains.",
  "requires": [ { "pack": "base_pack", "min_version": "1.0" }, "other_pack" ],
  "damage_types": [ { "id": "rime", "name": "Rime", "parent": "ice", "color": "A8DCFF" } ],
  "creative_tabs": [ { "id": "my_tab", "name": "My Heroes", "icon_item": "my_heroes:ember_helmet", "order": 10 } ],
  "reactions": [ { "id": "shatter", "status": "freeze", "type": "physical", "damage_mult": 1.5, "clear": true, "cooldown": 20 } ],
  "events": [ { "id": "night_raid", "name": "Night Raid", "time": "night", "mob": "minecraft:pillager", "count": 2, "xp": 15 } ],
  "statuses": [ { "id": "fear", "name": "Fear", "stack": "longest", "max_level": 3, "max_ticks": 200, "speed": 0.85, "damage_taken": { "psychic": 1.25 }, "particle": "minecraft:angry_villager" } ],
  "custom_blocks": [ { "id": "storm_altar", "name": "Storm Altar", "family": "altar", "hardness": 6, "light": 10, "texture": "my_heroes:textures/block/storm_altar.png" } ],
  "entities": { "sentinel": { "base": "minecraft:iron_golem", "name": "Sentinel", "health": 80, "damage": 6, "speed": 1.0, "scale": 1.1, "ai": "guard", "persistent": true, "boss": false } }
}
```

| Field | Meaning |
|---|---|
| `format` | Pack format. The current one is 4; formats 1–3 still load unchanged. |
| `version` | Your pack version. Other packs can require a minimum version. |
| `mvhc_min` | The lowest core version the pack needs. |
| `requires` | Other packs this pack needs. If one is missing or too old, this pack is not loaded and the report says why, for example *needs the pack 'x' 1.0 or newer, found 0.9*. |
| `damage_types` | Up to 32 custom damage types. See [Combat and Status Effects](Combat-and-Status.md). |
| `creative_tabs` | Custom creative inventory tabs for pack items. See [Items and Armor](Items-and-Armor.md). |
| `reactions` | Status + damage type combos, up to 64. See [Combat and Status Effects](Combat-and-Status.md#reactions-190). |
| `events` | Weighted street events, up to 32. See below. |
| `statuses` | Custom pack statuses, up to 64. See [Pack statuses (2.0.0)](#pack-statuses-200). |
| `custom_blocks` | List or map of custom blocks, up to 256. See [Custom blocks (2.0.0)](#custom-blocks-200). |
| `entities` | Map or list of data-driven pack entities and bosses. See [Pack entities (2.0.0)](#pack-entities-200). |

## Street events (1.9.0)

`pack.json` can declare world events that fire for players using a hero from this pack (up to 32):

```json
"events": [
  { "id": "night_raid", "name": "Night Raid", "time": "night", "biomes": [ "minecraft:plains", "#minecraft:is_forest" ],
    "weight": 10, "cooldown": 6000, "mob": "minecraft:pillager", "count": 3, "radius": 6, "xp": 15,
    "message": "Raiders are coming!" }
]
```

| Field | Meaning |
|---|---|
| `id` | a–z, 0–9, `_`; unique. |
| `name` / `message` | Notice title and optional notice text. |
| `time` | `any` (default), `day` or `night`. Day is `gameTime % 24000` in 0–11999. |
| `biome` / `biomes` | Optional biome id or `#biome tag` filter (any match passes). |
| `weight` | Relative pick chance (1–1000, default 10). |
| `cooldown` | Ticks before the same event can fire for the same player again (100–240000, default 6000). |
| `mob`, `count`, `radius` | Entity id, 1–12 mobs (default 1), spawn radius 2–32 (default 6). |
| `health`, `boss` | Optional max health (up to 2048); `boss: true` tags the mob `mvhc_boss` and shows its name. |
| `xp` | Hero XP reward (0–100000). |

Every 5 seconds each hero checks its own pack's events. Eligible, off-cooldown events are picked by weight; the event spawns its mobs (tags `mvhc_event`, `mvhc_event=<id>`), grants XP, shows a notice and fires `on_street_event` with `event` (`pack:id`), `spawned` and `mob`.

## Pack statuses (2.0.0)

`pack.json` can declare custom statuses in `statuses[]` (up to 64 per pack). They live on the server next to the 11 built-in statuses, apply through the `status` condition and chips, and combine with damage-type multipliers:

```json
"statuses": [
  { "id": "fear", "name": "Fear", "stack": "longest", "max_level": 3, "max_ticks": 200,
    "mobs": true, "damage_per_second": 0, "speed": 0.85, "jump": 1.0, "attack": 0.9,
    "damage_taken": { "psychic": 1.25 }, "particle": "minecraft:angry_villager" }
]
```

| Field | Meaning |
|---|---|
| `id` | a–z, 0–9, `_`; referenced locally as `fear` or from other packs as `pack:fear`. |
| `name` | Display name (defaults to the id). |
| `stack` | `longest` (default), `strongest` or `add` (levels add). |
| `max_level` | 1–10 (default 1). |
| `max_ticks` | 20–2400 (default 200). |
| `mobs` | Whether the status can apply to non-player mobs (default `true`). |
| `damage_per_second` | Damage-over-time base (0–100 per level per second). |
| `speed`, `jump`, `attack` | Attribute multipliers per level (0–4, default 1; cumulative at most ±95%/+800%). |
| `damage_taken` | Map of damage type → multiplier (0–10) on incoming damage. |
| `particle` | Optional particle id shown around afflicted entities. |

Use `apply_pack_status`, `remove_pack_status` and `pack_status_level` in graphs, or the `status` condition test. The damage pipeline applies pack status `damage_taken` multipliers before shields/absorb and reactions.

## Custom blocks (2.0.0)

`pack.json` can declare up to 256 custom blocks in `custom_blocks` as a list (each with `id`) or as an object keyed by id:

```json
"custom_blocks": {
  "storm_altar": { "name": "Storm Altar", "family": "altar", "hardness": 6, "light": 10,
                   "texture": "my_heroes:textures/block/storm_altar.png", "on_use_ability": "storm_blessing" }
}
```

| Field | Meaning |
|---|---|
| `id` | a–z, 0–9, `_`; unique in the pack. |
| `family` | `stone` (default), `metal`, `glass`, `wood`, `ore`, `light`, `altar`, `pedestal`. Controls base hardness, light, sound and tool hints. |
| `name` | Display name (literal; defaults to id). |
| `hardness` | 0–1000 (default from family). |
| `light` | Whole number 0–15 (default from family light). |
| `texture` | Optional `pack:textures/block/name.png`; missing paths fall back to the family's vanilla texture. |
| `on_use_ability` | Optional ability id run when a player right-clicks the block. |

- **Carriers and limits:** the core registers a pool of generic carrier blocks/items per family (32 carrier slots per family); each declared block claims a carrier slot. Two packs that overflow the same family/slot collide and validation reports a warning.
- **Item and drops:** every custom block has a matching block item (`PackBlockItem`) carrying a `mvhc:pack_block_data` component with its pack/id; breaking a block drops the item stack that re-places the same block and shows the declared name.
- **Referencing:** use `pack:block_id` in `place_block`, in structure palettes (both `structure` and `structure_file` templates accept `pack:block_id`), and from Bedrock export. Inline `structure` palette example: `"palette": "A=my_heroes:storm_altar"`. Validation (`/mvhc issues`) checks ids, names, hardness/light ranges, texture paths and that the block exists.
- **Studio:** the Items → Block Creator in F8 creates these entries (family picker, texture, light/hardness).

## Pack entities (2.0.0)

`pack.json` `entities` (object map or list with `id`) declares data-driven mobs/bosses built on a vanilla base entity:

```json
"entities": {
  "sentinel": { "base": "minecraft:iron_golem", "name": "Sentinel", "health": 80, "damage": 6,
                "speed": 1.0, "scale": 1.1, "ai": "guard", "persistent": true, "boss": false,
                "model": "sentinel_model", "mount": false }
}
```

| Field | Meaning |
|---|---|
| `base` | Vanilla entity id (`minecraft:` or bare id). Required. |
| `name` | Custom display name (defaults to id). |
| `health` | 1–1024 (default 20). |
| `damage` | 0–1000 (default 0). |
| `speed` | 0.1–5 movement speed attribute (default 1.0). |
| `scale` | 0.0625–16 attribute scale (default 1.0). |
| `ai` | `melee` (default), `ranged`, `flying`, `stationary` or `guard`. `stationary` uses `setNoAi`, `flying` uses no-gravity, `guard` follows its owner every 20 ticks. |
| `persistent` / `mount` | Mark the entity persistent; `mount: true` also marks it persistent and lets the `mount` node spawn and ride this pack entity. |
| `boss` | Tags the entity `mvhc_boss` and shows its name as a boss. |
| `model` | Optional pack model (`models/<name>.json`) rendered in place of the vanilla base (Java client + Bedrock generated geometry; falls back to vanilla when missing). |

Spawn with the `spawn_pack_entity` node (`entity` accepts a local id or `pack:id`, returns the spawned entity). Spawned entities get tags `mvhc_pack_entity`, `mvhc_pack_entity_def=<pack>:<id>`, and `mvhc_boss` when `boss: true`; they are owned per player (8 per cast, 16 active per owner) and cleaned up on owner death/disconnect/server stop. Bosses also use the hero's `bosses` designer data and can be driven by `BossEncounter` phases/telegraphs/hazards/loot (see [Combat and Status](Custom-HUD-and-Boss-Bars.md#boss-ai-20-200)).

## Structure templates (2.0.0)

Structure templates live in `structures/<id>.json` and are placed with the `structure_file` node (`pack`, `template`, `distance`, `rotation`, `mirror`, `seconds`, `revert`):

```json
{
  "name": "Storm Gate",
  "rows": [ "AAA", "A.A", "AAA" ],
  "palette": { "A": "my_heroes:storm_altar" },
  "size": [ 5, 7 ],
  "offset": [ 0, 1, 0 ]
}
```

| Field | Meaning |
|---|---|
| `pattern` / `rows` | 3D `pattern` string (`AAA/ABA/AAA`, rows separated by `/`, `;` or newline) or `rows` string array. Max 9 rows × 9 columns; `.` and spaces are skipped. A vertical pattern is placed as one layer; `size` can expand to wider/taller empty margins. |
| `palette` | Map char → block ref (`minecraft:` or `pack:custom_block`) or `A=stone,B=glass` string/list form. Required. |
| `size` | Optional `[width, height]` or `{width,height}` expansion (max 9×9). |
| `offset` | Optional `[x,y,z]` offset from the placement anchor. |
| `name` | Optional template name used for lookup by `template` in addition to the file id. |

- Placement faces the caster (yaw rounded to 4 directions) and supports 90° rotations and a mirror flag. Block budget is **512** per placement; `revert: true` uses the `DueQueue` regen queue and is flushed safely on chunk unload/server stop.
- Both `structure_file` and the inline `structure` node require `allow_world_edit` in `config.json`; custom block refs need the target pack loaded.
- `structures/` files are read on demand when a node runs, unlike the loaded sections.

## Quests and dialogue files (2.0.0)

Both folders are loaded and validated as pack data (`quests/<id>.json`, `dialogues/<id>.json`).

### `quests/<id>.json`

```json
{
  "id": "storm_trial",
  "title": "Storm Trial",
  "objectives": [
    { "id": "raid", "type": "kill", "target": "minecraft:drowned", "count": 3 },
    { "id": "visit", "type": "reach", "target": "storm_altar", "count": 1 }
  ],
  "time_limit_seconds": 300,
  "rewards": { "items": [ { "item": "my_heroes:storm_core", "count": 1 } ], "xp": 50,
               "bar": "chi", "bar_amount": 20, "origin": "my_heroes:storm_monk", "hero": "", "notice": "Quest complete!" },
  "next": "storm_trial_2"
}
```

| Field | Meaning |
|---|---|
| `objectives` | Up to 64 objectives: `id`, `type` (objective kind, e.g. `kill`), `target` (typed match), `count`/`goal`. Legacy single-objective shorthand `goal`/`count` + `objective_type` + `objective_target` still works. |
| `time_limit_seconds` / `time_limit` / `timer` | Optional limit; expiry fails the quest with reason `expired`. |
| `rewards` | `items` (array of ids or `{item,count}`), `xp`, `bar` + `bar_amount`/`bar_value`, `origin`/`grant_origin`, `hero`/`hero_unlock`, `notice`. Top-level `reward_*` aliases are also accepted. |
| `next` / `next_quest` | Follow-up quest id or inline quest object (depth limit 8). |

Start/advance/fail/complete from graphs with `start_quest_spec`, `advance_quest_typed`, `fail_quest`, `complete_quest`; read state with `quest_failed`, `quest_remaining`, `quest_progress`, `quest_goal`, `quest_active`, `quest_done`. Events: `on_quest_start`, `on_quest_complete`, `on_quest_failed` (data: `quest`, `title`, `progress`, `goal`, `status`, plus `reason` on failure).

### `dialogues/<id>.json`

```json
{
  "id": "storm_keeper",
  "speaker": "Keeper",
  "first_meet": "intro",
  "repeat": "again",
  "random_greetings": [ "The storm listens." ],
  "entry_rules": [ { "node": "returned", "require_origin": "my_heroes:storm_monk", "require_quest_done": "storm_trial", "time": "night" } ],
  "typewriter": { "cps": 75, "punctuation_ms": 120, "skippable": true },
  "nodes": [
    { "id": "intro", "speaker": "Keeper", "text": "You feel it?",
      "choices": [ { "label": "Yes", "next": "again", "grant_origin": "my_heroes:storm_monk", "reward_xp": 10 },
                   { "label": "Later", "next": "" } ] }
  ]
}
```

- Tree fields: `id`/`npc`, `speaker`, `first_meet`, `repeat`, `random_greetings`, `entry_rules` (`node`, `require_origin`, `require_quest_active`, `require_quest_done`, `time`), global `typewriter`, `nodes` (each with `id`, `speaker`, `text`, `variants`, up to 4 `choices`, optional `branches` and actions) and optional end actions.
- Choice fields include `label`, `next`, `random_next`, `grant_origin`, `start_quest`, `reward_xp`, `require_origin`, `require_quest`, conditional fields from `DialogueMath.Condition`, and `once`. Choices can also carry `require_flag`/`forbid_flag`/`require_item`/`time` and action callbacks.
- Start with `start_dialogue` (`npc` id or inline JSON `spec`) and pick choices with `dialogue_choice` (`npc`, `node`, `index` 0–3). Events: `on_dialogue_action` (`npc`, `node`, `choice`, `action`, `target`, `amount`, `text`) and `on_dialogue_end` (`npc`, `node`, `choice`, `reason`).

## Ids and references

- Inside its own pack, a thing is called by its short id, such as `storm_ring`.
- From another pack, use the full id `pack:id`, such as `mvhc_example:storm_ring`.
- Textures use the resource path: `my_heroes:textures/ember_knight.png` points at `assets/my_heroes/textures/ember_knight.png`.
- A hero's full id is `pack:hero`, for example `mvhc_example:storm_monk`.

## .mvhcpack archives

The Studio can export a pack as one file, `<pack>-<version>.mvhcpack`. Drop it into `.minecraft/mvhc/` and it loads straight from the file, with no unpacking. The pack id comes from the file's contents, not its name, so a download renamed to `Alpha (1).mvhcpack` still works. If a folder with the same id exists, the folder wins. See [Sharing and Pack Protection](Sharing-and-Protection.md).

## Limits

| Limit | Value |
|---|---|
| JSON file size | 16 MB |
| Cubes per model | 4096 |
| Texture imported from Blockbench | 2 MB |
| Files in a `.mvhcpack` | 4096 (16 MB each, 64 MB total) |
| Graph steps | 256 per tick, 4096 per run |
| Pack statuses | 64 per pack (2.0.0) |
| Custom blocks | 256 per pack, 32 carriers per family (2.0.0) |
| Pack entities | 8 per cast, 16 active per owner, 256 owners (2.0.0) |
| Structure placement | 9×9 pattern, 512 blocks per placement (2.0.0) |

## Errors

When a pack fails, every player sees *Heropack could not be loaded: <pack>*. Only operators see the file and the line. `/mvhc issues` lists every problem. A broken pack never stops other packs from loading. A bad numeric value (NaN, infinity) is ignored instead of crashing.
