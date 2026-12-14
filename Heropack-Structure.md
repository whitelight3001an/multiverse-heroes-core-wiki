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
  heads/<name>.json          hair / head parts
  assets/<pack_id>/
    textures/...             skins, model textures, icons
    sounds/...               .ogg files
    sounds.json              optional, generated from sfx/ when missing
    lang/<language>.json     translations, e.g. en_us.json
```

A folder without `pack.json` is skipped. The `assets/` folder is loaded as a resource pack automatically. The mod also generates item models, equipment files and `sounds.json` entries in memory, so you do not have to write them. Files you write by hand always win.

Packs load once while Minecraft starts (joining a world does not reload them). `/mvhc reload` refreshes everything, and `/mvhc reload <part>` reloads only one part: `heroes`, `items`, `animations`, `models`, `fx`, `sfx`, `recipes`, `sounds`, `textures` or `lang`. In game, F8 → **Reload Resources** (or Ctrl+R) does the same. Recipes are picked up when the server recipe manager loads, so rejoin the world after editing `recipes/`.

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
  "events": [ { "id": "night_raid", "name": "Night Raid", "time": "night", "mob": "minecraft:pillager", "count": 2, "xp": 15 } ]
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

## Errors

When a pack fails, every player sees *Heropack could not be loaded: <pack>*. Only operators see the file and the line. `/mvhc issues` lists every problem. A broken pack never stops other packs from loading. A bad numeric value (NaN, infinity) is ignored instead of crashing.
