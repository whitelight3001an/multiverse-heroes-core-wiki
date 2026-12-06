# MVHC Studio

Back to [Home](README.md)

Press **F8** to open the Studio, the in-game editor for heropacks. While it is open the GUI scale goes down a little so everything fits; it goes back when you close it.

## Home screen

- **My heropacks**: every pack in `.minecraft/mvhc/`. In singleplayer this includes folders that have not been loaded yet. Packs with problems get a badge.
- On the right: the selected pack's summary and its hero list. Click a hero to open the pack with that hero.
- **New pack** starts an empty pack. **Wizard** starts with an original archetype. **From hero** copies an existing hero, or a whole pack, as a template.
- If you left a draft open, **Continue draft** brings it back.

The Studio saves losslessly. Fields it does not know stay as they are, and files you did not change are not rewritten.

## Hero Wizard

1. Press **F8 → Wizard**. Enter a name and a hex color, or use the archetype defaults.
2. Choose from **Prism Wake** (flying energy), **Cinder Stride** (speed), **Flint Bastion** (tank), **Knot Circle** (fighter), **Rime Verse** (elementalist), or **Keel Circuit** (technology). Leave at least one power checked.
3. Keep your own Minecraft skin or drop in a 64×64 PNG, up to 2 MB. You can also paste the file path.
4. Set power from 80% to 120%. Higher values increase damage and shorten cooldowns without changing movement speed or resource costs.
5. Click **Create**, then **Build heropack** to save and load the draft. Select the hero in the hero picker and press **R** to try the first move with default controls. The result is a regular heropack; you can change every part of it in Studio. Multiplayer build permissions still apply.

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

### Debug a graph

1. Build the pack, open the graph, and click **Debug → Record graph**. Moving nodes on the canvas does not require another build.
2. To pause before an action, right-click it and choose **Add breakpoint**. Click **Try in world**, trigger the graph, and press **F8** to return to it.
3. The debugger shows the last eight runs. Green marks the path taken, red marks runtime errors, and data wires show the last value actually read. **Execution path** lists visits in order with each exit port. The panel reports warnings and the step budget.
4. While paused, read the local values and targets, then choose **Step**, **Continue**, or **Stop**. Only that run waits. **Stop** discards pending actions without undoing effects that have already happened. A pause resumes on the first server tick at or after 200 game ticks or 10 seconds, whichever comes first. Events that must return a decision to Minecraft immediately and other synchronous calls can be traced but cannot be paused mid-call.

The server records only your own runs. Operators can trace open packs. For a sealed pack, the server must verify that you are its author, even if you are an operator. In multiplayer, only operators can set breakpoints.

**End recording**, closing the Debug panel, or leaving the editor ends the trace. **Try in world** keeps it active. After a pack reload or a change to the graph logic or pack seal, start recording again.

## Animation editor

The timeline shows keys per bone. Click the strip to move the time; yellow marks are keys. Each key has its own easing curve. The model preview plays the clip on the hero.

## Model editor

Cubes are placed in body-part space. You can pick the bone, position, size, UV, inflate and rotation, and import Blockbench or Bedrock models.

## Build

The Build tab lists every problem, with the file and the field. When it is clean, **Build heropack** writes the pack back into its own folder and reloads it for everyone on the server.

- In multiplayer, only operators can build.
- Packs sealed by another author open read-only, or not at all. See [Sharing and Pack Protection](Sharing-and-Protection.md).
