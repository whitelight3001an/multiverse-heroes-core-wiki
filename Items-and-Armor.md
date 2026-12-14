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
| `hide_layers` | Body layers to hide while worn: `hair hat head body right_arm left_arm right_leg left_leg`. |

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

## Item nodes

`give_pack_item`, `give_item`, `take_item`, `equip_item`, `damage_item`, `get_item_in_slot`, `get_item_count` and `has_armor_set`. See the [Node Reference](Node-Reference.md).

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
