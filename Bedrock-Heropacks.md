# Bedrock Heropacks

Since Bedrock add-on **1.0.4** (Java 2.0.4), you can make and load your own heropacks on Bedrock. You don't need Java for this.

On Java a heropack is a folder in `.minecraft/mvhc/`. On Bedrock a heropack is its own add-on: a **behavior pack** and a **resource pack**, usually shipped together as one `.mcaddon` file. When the world opens, the core add-on finds every heropack add-on and loads it. The hero data uses the **same JSON as Java**, so everything in [Heropack Structure](Heropack-Structure.md) and the [Hero Tutorial](Hero-Tutorial.md) also applies here.

## Install a heropack

1. Install the **Multiverse Heroes Core** Bedrock add-on (1.0.4 or newer).
2. Install the heropack by opening its `.mcaddon` file. Or unzip it and copy the two folders yourself:
   - `<id>_BP` goes into `com.mojang/development_behavior_packs/`
   - `<id>_RP` goes into `com.mojang/development_resource_packs/`
3. In the world settings, turn on both the core add-on and the heropack. In the resource pack list, put the **heropack above the core**, so its skins replace the core's empty slots.
4. Join the world and run `/scriptevent mvhc:packs`. This lists every loaded heropack with its heroes, warnings and the skin slots it uses. The heroes also appear in the hero menu (`/mvhc:menu`).

Operators get a notice when a heropack has problems. Other players don't see it.

## Make your own (start from the template)

Download the template: [MVHC-Heropack-Template.mcaddon](downloads/MVHC-Heropack-Template.mcaddon). It has two heroes (Volt Strider and Storm Monk), a wearable suit, an emblem, effects and sounds. Unzip it and edit the copy.

### 1. Give it your own id and UUIDs

- In `<id>_BP/scripts/heropack.js`, change `pack.id`. Use 1-32 characters: `a-z`, `0-9` or `_`. `mvhc` and `minecraft` are reserved. Also rename both folders to match.
- In both `manifest.json` files, replace every `uuid` with a new one (any UUID generator works). In the behavior pack's `dependencies`, put the resource pack's new header UUID, and in the resource pack's `dependencies`, put the behavior pack's new header UUID. Two packs with the same UUID cannot be installed together.

### 2. Edit the heroes

Everything lives in `<id>_BP/scripts/heropack.js`. The file starts with `export default`, followed by one JSON object:

| Key | What it is |
|---|---|
| `pack` | the contents of a Java `pack.json` (`id`, `name`, `version`, `tuning`, `statuses`, `reactions`, ...) |
| `heroes` | one entry per hero, `"hero_id": { ...hero JSON... }`, the same as a file in Java's `heroes/` folder |
| `items` | suit and accessory items, like Java's `items/` folder |
| `fx`, `sfx` | effects and layered sounds, like Java's `fx/` and `sfx/` folders |
| `quests`, `dialogues`, `structures` | like the Java folders of the same name |
| `lang` | text per language: `{"en_us": {"key": "text"}, "tr_tr": {...}}` |
| `bedrock` | the Bedrock-only part: which skin and cape slot each texture uses (see below) |

Powers, node graphs, bars, forms, skills, passives, tuning and quests work just as they do on Java. Every one of the 399 nodes is available on Bedrock, and a heropack's `nodes` folder works too ([Custom Nodes](Custom-Nodes.md)).

### 3. Skins and capes

Bedrock fixes the list of player textures when an add-on is built, so the core keeps **64 empty skin slots** and **32 empty cape slots** for heropacks:

- Skin: a 64×64 PNG at `<id>_RP/textures/mvhc/ext/s<N>.png`, where N is 0-63.
- Cape: a 20×20 PNG at `<id>_RP/textures/mvhc/ext/c<N>.png`, where N is 0-31.
- Link each texture to its slot in `bedrock.skins` / `bedrock.capes`, using the same texture name as the hero's `appearance.texture`:

```json
"bedrock": {
  "skins": { "mypack:textures/blaze_runner.png": 5 },
  "capes": { "mypack:textures/blaze_cape.png": 2 }
}
```

All heropacks in one world share these slots. If two packs claim the same slot, the second one gets the plain grey default skin and operators get a notice. Pick other numbers to fix it. `/scriptevent mvhc:packs` shows which slots each pack uses.

### 4. Items

For each item there is:
- a file in `<id>_BP/items/`,
- an icon in `<id>_RP/textures/mvhc/items/`,
- an entry in `<id>_RP/textures/item_texture.json`.

The item id is always `mvhc:<pack id>_<item id>`. Copy one of the template's suit pieces and rename it. The `mvhc:hero/<pack>/<hero>` tag decides which hero the suit gives you.

### 5. Sounds

Put `.ogg` files under `<id>_RP/sounds/` and list them in `<id>_RP/sounds/sound_definitions.json` as `mvhc.sfx.<sound id>.<layer>`, the same way the template does. Sound names are shared by the whole world, so start your sound ids with your pack id (for example `mypack_zap`). Then two heropacks cannot replace each other's sounds. The Java export does this for you since 2.1.1.

## From Java to Bedrock

Since 2.0.7 the Java mod does this for you:

1. Build your pack in Studio, or put its folder in `.minecraft/mvhc/`.
2. Studio (F8) → Build → **Export for Bedrock (.mcaddon)**, or run `/mvhc export bedrock <pack>`.
3. Open the `.mcaddon` from `.minecraft/mvhc/_exports/` with Minecraft Bedrock. Turn it on in a world together with the core add-on **1.1.1** or newer, and put it above the core.

The export covers heroes, powers, graphs, forms, skills, quests, dialogues, structures, custom nodes, skins, capes, 3D models, animations, items, [weapons](Weapons.md), recipes, effects, sounds and every translation. [Shared powers](Addons-and-Shared-Powers.md) and `extends` are written out, so the add-on does not need the other pack. Anything left out or different on Bedrock is listed in the Studio's export report and in the command's answer.

## Limits

| Feature | On Bedrock heropacks |
|---|---|
| 3D models | Yes, 32 different model sets for all heropacks in a world |
| Animations | Yes, 96 clips and 16 walking/idle sets for all heropacks in a world. Curves are played with Bedrock's own smoothing |
| Skins and capes | 64 skins and 32 capes for all heropacks in a world |
| Items without an icon file | The icon is drawn from the hero's skin |
| Weapons | See [Ranged Weapons](Weapons.md#on-bedrock) |
| `equip_graph` in items | Yes, since 1.1.0 |
| Custom blocks and pack entities | Not in heropacks |
| Custom HUD power icons | Picked from the core's icon set by name, otherwise the default icon |
| Sealed `.mvhcpack` archives | Only when the author allows remixing |
| Size | 32 heropacks per world, 64 heroes and 128 items per pack, 512 KB of data per pack |
The heroes built into the core add-on are protected. A heropack cannot replace them, and it gets an error if it uses the same hero id.

## Troubleshooting

- **The pack is not in `/scriptevent mvhc:packs`:** make sure the heropack's behavior pack is turned on in this world, then check the content log for `[mvhc heropack <id>]` lines.
- **"rejected: hero ... already exists":** pick a different pack id.
- **"node ... is not available on Bedrock":** that node is skipped and the rest of the graph still runs.
- **The hero has a plain grey skin:** the slot isn't linked in `bedrock.skins`, the PNG isn't at `textures/mvhc/ext/s<N>.png`, the heropack's resource pack is below the core in the list, or another pack already uses that slot.
