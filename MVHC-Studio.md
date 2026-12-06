# MVHC Studio

Back to [Home](README.md)

Press **F8** to open the Studio, the in-game editor for heropacks. While it is open the GUI scale goes down a little so everything fits; it goes back when you close it.

## Home screen

- **My heropacks**: every pack in `.minecraft/mvhc/`. In singleplayer this includes folders that have not been loaded yet. Packs with problems get a badge.
- On the right: the selected pack's summary and its hero list. Click a hero to open the pack with that hero.
- **New pack** starts an empty pack. **From hero** copies an existing hero, or a whole pack, as a template.
- If you left a draft open, **Continue draft** brings it back.

The Studio saves losslessly. Fields it does not know stay as they are, and files you did not change are not rewritten.

## Pack editor

At the top, the **hero switcher** changes the hero you are editing. It also has **+ New Hero**, **Duplicate** and **Remove**. On the left, the **Explorer** lists the pack's heroes, items, graphs, effects, sounds, animations and models. On small screens it becomes a drawer.

| Tab | What you edit |
|---|---|
| **Hero** | Pack info, version, dependencies, damage types, creative tabs; the hero's name, color, tags, grant and HUD entries |
| **Look** | Skin, PNG import, hidden body parts, models, body systems (bend, face, hair, cape). The **Forms** sub-tab edits forms and their transitions. |
| **Items/Armor** | Every `items/*.json`; **+ Armor Set (4)**; **Get Item** and **Equip** to test in-game; creative tab picker; appearance and hidden layers; **Gen 16x16 Icon** from the skin; item graphs |
| **Stats** | Stats, resist/weak, bars and variables |
| **Nodes** | Moves, passives and functions; **Open Node Editor** |
| **Animations** | State assignment, clip editor, Blockbench import |
| **VFX & SFX** | Effect layers on a timeline with live preview; sound layers with `.ogg` import and live listening |
| **Build** | Validation, **Build heropack** (save and hot-reload), sealing and export, and **Source JSON** for power users |

## Node editor

- **Add a node**: press Space, or right-click the canvas, and search by name. Starter templates such as *Hit when the key is pressed* build common graphs for you.
- **Link**: drag from an output port to a node. **Wire data**: drag from a colored pin to an input of the same type.
- **Zoom** with the mouse wheel and **pan** with the middle mouse button. **Focus** frames the whole graph.
- The **Palette** (all nodes by category) and the **Inspector** (parameters of the selected node) can be collapsed.
- The status line shows problems live, for example *No problems* or a missing link.

## Animation editor

The timeline shows keys per bone. Click the strip to move the time; yellow marks are keys. Each key has its own easing curve. The model preview plays the clip on the hero.

## Model editor

Cubes are placed in body-part space. You can pick the bone, position, size, UV, inflate and rotation, and import Blockbench or Bedrock models.

## Build

The Build tab lists every problem, with the file and the field. When it is clean, **Build heropack** writes the pack back into its own folder and reloads it for everyone on the server.

- In multiplayer, only operators can build.
- Packs sealed by another author open read-only, or not at all. See [Sharing and Pack Protection](Sharing-and-Protection.md).
