# Items and Armor

Back to [Home](README.md)

Pack items are defined in `items/<id>.json`. They reload with `/mvhc reload` and the Studio **Build** button, with no game restart: the core registers five generic carrier items (`mvhc:suit_head`, `mvhc:suit_chest`, `mvhc:suit_legs`, `mvhc:suit_feet` and `mvhc:pack_item`), and the pack data decides what each one is.

## A wearable suit piece

```json
{
  "id": "storm_helmet",
  "name": "mvhc_example.item.storm_helmet",
  "lore": [ "mvhc_example.item.storm_set.lore" ],
  "lore_color": "67CAFF",
  "kind": "armor",
  "slot": "head",
  "creative_tabs": [ "mvhc_example:storm_solar" ],
  "stack_size": 1,
  "durability": 0,
  "unbreakable": true,
  "rarity": "rare",
  "glint": false,
  "hero": "mvhc_example:storm_monk",
  "suit_grant": "full",
  "armor": {
    "defense": 3,
    "toughness": 2,
    "knockback_resistance": 0.1,
    "equip_sound": "minecraft:item.armor.equip_diamond",
    "render_mode": "skin",
    "texture": "mvhc_example:textures/storm_monk.png",
    "inflate": 0.25,
    "hide_layers": []
  },
  "icon": { "mode": "texture", "texture": "mvhc_example:textures/item/storm_helmet.png", "scale": 1.0 }
}
```

## Fields

| Field | Meaning |
|---|---|
| `kind` | `armor`, `item`, `weapon` or `gadget`. |
| `slot` | `head`, `chest`, `legs`, `feet` or `none`. |
| `creative_tab` / `creative_tabs` | Where the item appears: your own tab (`pack:tab`), a vanilla tab (`minecraft:combat`) or any other mod's tab. |
| `stack_size`, `durability`, `unbreakable`, `rarity`, `glint` | Standard item properties. `rarity` is `common`, `uncommon`, `rare` or `epic`. |
| `hero` | The hero this item belongs to. |
| `suit_grant` | `full` gives the hero when every piece is worn. `any` gives it when one piece is worn. `piece` makes each piece count by itself. `none` gives nothing. |
| `attributes` | Attribute modifiers while held or worn. |
| `use_graph`, `equip_graph`, `attack_graph` | Node graphs that run on right click, on equip and on hit. |
| `accessory_slot` | Makes the item an accessory: `ring`, `amulet`, `belt`, `cape` or `wrist`. |

### Accessories (1.9.0)

An item with `"accessory_slot": "ring"` (or `amulet`, `belt`, `cape`, `wrist`) is worn in that slot:

- **Right-click** to equip it: one item is consumed and any accessory already in that slot is returned to your inventory (or dropped when the inventory is full).
- Right-click with the same accessory while it is equipped to take it off; the item stays in your hand.
- `/mvhc accessory list|equip|unequip`, the `has_accessory` node and hero granting through accessories (`hero` + `suit_grant`) use the same slots.
- An unknown slot value is reported by validation; the **Items/Armor** tab in F8 has the same five slot choices.

### armor

| Field | Meaning |
|---|---|
| `defense`, `toughness`, `knockback_resistance` | Armor values. |
| `equip_sound` | Sound when put on. |
| `render_mode` | `skin` draws the suit as a body skin layer, with bending limbs and inflate. `model` uses model bones. `vanilla` uses the normal armor renderer. `none` is invisible. |
| `texture`, `equipment_asset`, `models`, `inflate` | What to draw. |
| `camera_overlay` | Optional first-person overlay id. |
| `hide_layers` | Body layers to hide while worn: `hair hat head body right_arm left_arm right_leg left_leg`. |

### Suit durability 2.0 and typed resist (2.0.0)

- A pack armor piece takes wear when the wearer is hurt if `durability > 0` and `unbreakable` is false: wear is `ceil(damage × 0.25 × (1 - min(0.6, toughness × 0.04)))` (at least 1). At zero durability the piece breaks off with sound, particles, a warning notice and the `SuitDurability.BROKEN` Java listener (no drop). Damage that bypasses armor or creative players do not wear it.
- `SuitDurability.repair(player, amount)`, `repairAll(player)` and `repairItem(stack, amount)` are Java API hooks; 2.0.0 does not register a repair command or anvil recipe for suits.
- **Resist tables:** add top-level `"resist": { "fire": 0.5 }` or put `resist` under `armor`. Worn pieces combine typed reductions (capped at 90%), stack with the hero's `stats.resist` and temporary typed buffs, and are reduced by an attacker's `stats.penetration`. Validation checks known damage types and 0–1 values.

### icon

| `mode` | Result |
|---|---|
| `texture` | A 16×16 PNG. |
| `model` | A pack model. |
| `suit_2d` | A 2D armor icon generated from the hero skin. |
| `suit_3d` | A small 3D render of the suit piece. |
| `vanilla` | Uses a vanilla item (`vanilla_item`). |

`scale`, `rotation` and `translation` adjust the icon. In the Studio, **Gen 16x16 Icon** paints a 16×16 helmet, chestplate, leggings or boots icon from the hero's 64×64 skin.

## Which hero wins

1. A suit from another mod that uses the core comes first.
2. Then a pack suit worn with `suit_grant`.
3. Then a hero picked by hand.

Putting on and taking off pack armor runs the `on_equip` and `on_unequip` events.

## Creative tabs

In `pack.json`:

```json
"creative_tabs": [ { "id": "storm_solar", "name": "Storm & Solar", "icon_item": "mvhc_example:storm_chestplate", "icon_texture": "", "order": 10 } ]
```

The core has one default tab (`mvhc:heropacks`) and 16 slots for pack tabs. Empty slots stay hidden. Tabs, names and icons update straight after a reload.

Since 1.2.0 a tab can also have a `layout`: a list of item ids in the order they appear in the creative inventory. Ids without a pack prefix belong to the tab's own pack. Items in the tab that are not in the list follow after it, and unknown ids are reported by validation. Packs without a `layout` keep their old order.

```json
"creative_tabs": [ { "id": "storm_solar", "name": "Storm & Solar", "icon_item": "mvhc_example:storm_chestplate", "order": 10,
                     "layout": [ "storm_helmet", "storm_chestplate", "solar_boots" ] } ]
```

You do not have to write this by hand: the **Creative tab editor** in the Studio (see [MVHC Studio](MVHC-Studio.md)) saves it for you when you drag items around.

## Custom blocks (2.0.0)

Packs can declare custom blocks in `pack.json` `custom_blocks` (list or id-keyed map, up to 256). They use the eight families `stone`, `metal`, `glass`, `wood`, `ore`, `light`, `altar`, `pedestal`, each with built-in hardness/light/sound defaults, hardness 0–1000, light 0–15, optional `texture` (`pack:textures/block/name.png`, family vanilla texture fallback) and optional `on_use_ability` that runs a hero ability on right-click.

- **Carriers:** the core registers 32 generic carrier blocks/items per family (`mvhc:pack_<family>_<slot>`). Each declared block claims a carrier slot; a second pack overflowing the same family slot is reported as a collision warning by validation.
- **Item and drops:** each block has a matching block item; breaking the block drops that item carrying a `mvhc:pack_block_data` component (`pack`, `id`) so it places the same block back and keeps the declared name. Carriers are registered at load/reload; the item picks its display name from the component or current pack entry.
- **Using it in graphs:** reference the block as `pack:block_id` in `place_block`, in inline `structure` palettes (`"A=my_heroes:storm_altar"`) and in `structures/*.json` template palettes. Validation rejects unknown ids, bad texture paths, light/hardness out of range and missing ability ids.
- **Bedrock:** `gen_content.py` generates Bedrock block/item JSON, textures and language entries from the same `custom_blocks` data (see [Bedrock Parity](Bedrock-Parity.md)).

## Pack entities as models (2.0.0)

`pack.json` `entities` can set `model` to a pack model id (`models/<name>.json`); the Java client renders that model over the vanilla base entity (through `PackEntityModels`, with `glow`/`emissive` support), and `mount: true` lets the `mount` node spawn and ride that pack entity. `spawn_pack_entity` spawns them and returns the entity. Full field list: [Heropack Structure](Heropack-Structure.md#pack-entities-200).

## Item nodes

`give_pack_item`, `give_item`, `take_item`, `equip_item`, `damage_item`, `get_item_in_slot`, `get_item_count` and `has_armor_set`. 2.0.0 adds `place_block` custom-block placement support, `structure`/`structure_file` pack block palettes, and item `resist` tables. See the [Node Reference](Node-Reference.md).

## Recipes for pack items (1.9.0)

Put recipe files in `recipes/<id>.json` inside the pack:

```json
{ "type": "crafting_shaped", "pattern": [ " I ", "ISI", " I " ],
  "key": { "I": "minecraft:iron_ingot", "S": "minecraft:stick" },
  "result": "my_heroes:ember_blade", "count": 1 }
```

```json
{ "type": "crafting_shapeless", "ingredients": [ "minecraft:gold_ingot", [ "minecraft:iron_ingot", "minecraft:copper_ingot" ] ],
  "result": { "id": "my_heroes:ember_core", "count": 2 } }
```

| Field | Meaning |
|---|---|
| `type` | `crafting_shaped` or `crafting_shapeless` (other types are reported by validation). |
| `pattern` | 1–3 rows of 1–3 characters; a space is an empty slot. |
| `key` | Maps each pattern character to an ingredient: one id, `#tag`, or a list of alternatives. |
| `ingredients` | Shapeless: 1–9 entries, each an id, `#tag` or a list of alternatives. |
| `result` | Item id or `{ "id", "count" }`. A pack id gives the pack item with its components; `minecraft:` gives a normal vanilla item. |
| `count` | 1–64 (default 1). |

- Ingredients may be vanilla ids (`minecraft:iron_ingot`; a bare vanilla id such as `iron_ingot` works too), pack items (`pack:id`, matched by the pack item reference, not just the carrier item), or `#item` tags. A bare id that exists in the pack's own items resolves to that pack item first.
- Recipes are injected into the server recipe manager when it loads and work in the crafting table. They are special recipes with no display, so they do not appear in the recipe book, recipe viewers or auto-place.
- Because of that, after adding or changing `recipes/`, rejoin the world (or restart the server) so the recipe manager picks them up; `/mvhc reload recipes` only reloads the pack files.
- Validation (`/mvhc issues` and Studio **Build**) reports bad ids, unknown keys, bad counts and unsupported recipe types.

### Bedrock export (1.9.0)

`/mvhc export bedrock <pack> <path>` (operators) converts a pack into a `.mcaddon` file (a zip holding a behavior pack and a resource pack):

- `mvhc_<pack>_bp/`: `manifest.json`, `items/<id>.json` (format 1.21.60 item components, `minecraft:icon`, display name, stack size, wearable + protection for armor slots) and `recipes/<id>.json` (Bedrock shaped/shapeless, format 1.20.10).
- `mvhc_<pack>_rp/`: `manifest.json`, `textures/items/*.png`, `textures/item_texture.json` and `texts/en_US.lang`.
- UUIDs are deterministic from the pack id. Only items, recipes, item icons and names are converted; graphs, animations, entities and custom blocks are not. For alternative ingredient lists only the first option is written.
- The result opens as a Bedrock add-on; it is a data-only subset and was checked structurally (zip, JSON, manifests), not in a Bedrock client.

## Commands

- `/mvhc item list`
- `/mvhc item give <player> <pack:item> [count]`
- `/mvhc export bedrock <pack> <path>` (operators)

In the Studio **Items/Armor** tab, **Get Item** and **Equip** test an item in-game straight away, and **+ Armor Set (4)** creates a whole set in one click.
