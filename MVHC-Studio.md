# MVHC Studio

Back to [Home](README.md)

Press **F8** to open the Studio, the in-game editor for heropacks. While it is open the GUI scale goes down a little so everything fits; it goes back when you close it.

Since 1.2.0, F8 opens **Simple Mode** first. The full editor described further down is **Expert Mode**; the **Expert** button in the top bar switches to it, and Expert Mode has a button to go back.

## Simple Mode

The "My Hero" screen builds a playable hero with the mouse only: no JSON, no nodes, no technical terms. Six cards, each marked *Ready* when it is done:

1. **Name & Color**: the hero's name and main color.
2. **Appearance**: keep your own skin, import a PNG, or paint one in the pixel editor.
3. **Suit & Items**: suit pieces and items, with their icons.
4. **Powers**: ready-made power cards; pick the ones you want.
5. **Creative Tab**: the tab your items appear in, and their order (opens the creative tab editor).
6. **Try It**: checks that everything is ready, then **Save & Wear Suit** saves the pack, loads it into the world and puts the suit on you (you need at least one suit piece from step 3; **Save Only** just saves). **Make a share file** puts the saved hero into one file for a friend (see [Sharing one hero](Sharing-and-Protection.md#sharing-one-hero-mvhchero-190)).

The live 3D preview on the right shows the hero as you change it. **Reload** saves and reloads everything.

## Pixel editor

Paint skins, suit textures, item and tab icons and effect textures without leaving the game.

- Tools: pen, erase, fill and color pick, plus a color palette with your own colors.
- **Mirror** draws on both sides of the body at once.
- **Guide** shows which part of the texture belongs to which body part; **Body Parts** limits painting to one part.
- **Layers**: the top (overlay) layer and the base layer can be shown or hidden separately.
- Undo and redo, zoom, and a live 3D preview.

## Creative tab editor

Opened from Simple Mode step 5, or with **Arrange Tab Items** in the Hero tab of Expert Mode.

- Drag items from the tray at the bottom into the grid, or move them inside the grid. The order is saved as the tab's `layout` (see [Items and Armor](Items-and-Armor.md#creative-tabs)).
- Drag tabs in the tab row to change their order. **New Tab** adds another tab to the pack.
- **Tab Settings**: the tab's name, icon item and order. **Add All Items**, **Close Gaps** and **Delete Tab**.
- Undo and redo. The creative inventory shows the same order after a build.

## Reload Resources

The **Reload** button in the top bar (also **Ctrl+R**) saves your work, reloads the packs and the client resources, and reports the result in one notice card.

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
| **Items/Armor** | Every `items/*.json`; **+ Armor Set (4)**; **Get Item** and **Equip** to test in-game; creative tab picker; appearance and hidden layers; **Gen 16x16 Icon** from the skin; item graphs; `accessory_slot` selector |
| **Recipes** | `<pack>/recipes/*.json` are pack files; edit them as JSON (for example with the **Source JSON** view on the Build tab). There is no grid editor for recipes yet. |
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

### Node editor history

Press **H** in the node editor to open the undo history panel: every change is listed with a short label and you can click any entry to jump back to that state.

### Debug a graph

1. Build the pack, open the graph, and click **Debug → Record graph**. Moving nodes on the canvas does not require another build.
2. To pause before an action, right-click it and choose **Add breakpoint**. Click **Try in world**, trigger the graph, and press **F8** to return to it.
3. The debugger shows the last eight runs. Green marks the path taken, red marks runtime errors, and data wires show the last value actually read. **Execution path** lists visits in order with each exit port and the time that visit took (µs). On the canvas, visited nodes are framed from green (cheapest) to red (hottest) by their total time relative to the slowest node; times include nested steps. The panel reports warnings and the step budget.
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

## Visual VFX Studio (1.4.0)

From the **VFX** tab, click **VFX Studio** to open a dedicated live preview editor inside F8:
- **Live Preview Stage:** Watch every layer animate in real time on a hero silhouette without closing the screen; drag horizontally to rotate the view.
- **Interactive Timeline:** Click any layer bar to select it and scrub the playhead; toggle **Hidden** or **Solo** on individual layers.
- **One-Click Presets & Recolor:** Pick from 8 multi-layer presets (`Telekinesis Swirl`, `Spiral Energy Beam`, `Forked Lightning`, `Ground Shatter`, `Orbital Energy Orb`, `Fire Comet`, `Energy Slash Wave`, `Power Aura Burst`) and recolor the entire effect with **Recolor All**.

## Advanced Animation Studio (1.4.0, extended in 1.9.0)

The **Animation Editor** now includes:
- **10 Animation Presets:** Apply ready hero poses (`Telekinesis Cast`, `Beam Channel`, `Power Charge`, `Punch Combo`, `Hover Float`, `Hero Landing`, `Guard Block`, `Slash Swing`, `Kick`, `Dodge`) in one click.
- **Mirror L/R & whole clip (1.9.0):** Mirror limb tracks between left and right arms/legs, or use **Mirror whole clip** to create `<clip>_mirror` with every left/right pair swapped and yaw/roll/X position mirrored.
- **Cubic-bezier curves (1.9.0):** Each key can carry `curve: [x1, y1, x2, y2]`; turn it on for the selected key and move the four bezier sliders. When present it replaces `ease`.
- **Onion skin (1.9.0):** Toggle **Onion skin** to see the previous and next key poses in two small previews above the model while paused.
- **Keyframe Copy/Paste:** Copy and paste keyframes across ticks and bones.
- **Direct Blockbench Import:** Paste a `.animation.json` or `.bbmodel` path directly inside the Animation Editor to import clips.
- **Timeline Events (Graph, SFX, VFX) (1.6.0):** Attach **Graph** (`on_clip_mark`), **Sound (SFX)**, and **Visual Effect (VFX)** marks on the animation timeline. Marks run on the server on their exact tick; looping clips support per-mark **Every lap** firing. Drag marks on the strip, copy/remove them, undo with **Ctrl+Z** (32 steps), inspect **Uses** (and split off a clip's copy), create new effects directly into the FX Studio and return, and test live with **Try in world** + per-mark server trace.

## 1.5.0 Studio & Creator Upgrades

- **3D Hologram Skin, Armor & Emissive Painting Studio (`Pixel Editor → 3D Hologram Paint`):** Paint directly on a rotatable 3D Minecraft character model with separate Body/Outer Overlay toggles, Emissive glow layer painting, 6-part isolation, Brush/Eraser/Fill/Picker/Shade/Mirror, HSV sliders, 16-color quick palette, and Undo/Redo.
- **3D Hero Codex & Showcase (`Guide → Hero Codex`):** 3-column encyclopedia with pack tabs, search across lore and media appearances (`appearances`), auto-rotating 3D preview, power list, base stats, and unlock origin info.
- **Custom Block Family & Origin Serum Creator (`Items → Block & Serum Creator`):** Create custom blocks from 8 vanilla families (`stone`, `metal`, `glass`, `wood`, `ore`, `light`, `altar`, `pedestal`) or origin serum items directly inside F8.
- **In-Game Community Pack Browser (`Guide → Discover Community Packs`):** Browse and install verified HTTPS sealed `.mvhcpack` archives with SHA-256 verification, plus a one-click **Open Wiki** button.
- **Studio Auto-Save & Crash Recovery Review (1.6.0):** Automatically snapshots active Studio drafts and lets you compare the last working version, your draft, and field differences side by side before restoring.
- **Crash recovery (2.1.0):** drafts are written so that a crash cannot leave a half file, and older versions are kept. After a crash the Studio offers the last good draft of every pack, once per game session, until you restore or discard it.
- **Typo warnings (2.1.0):** a field the mod does not know gets a warning with the closest right name.
- **Drafts in every editor:** changes in the animation, model, graph, effect and other editors are written to the draft every 15 seconds, so a crash costs you seconds of work.
- **Interactive In-Game Studio Tour:** Guided step-by-step walkthrough right inside F8.
- **Prefab Library:** Insert reusable power and effect templates in one click.
- **Co-op Studio Sync & Field Merge (1.6.0):** Tracks multi-editor presence and merges edits to different fields of the same pack automatically, surfacing only true same-field conflicts.
- **Notice Designer (1.6.0):** Design custom notice cards inside F8 with icon, translatable title, `{value}/{goal}` placeholders, progress bar, sound, duration, and a live rehearsal that never touches real history.
- **Graph Editor `Tidy` & `Clean`:** Topological auto-layout (`Tidy`) and unused orphan node pruning (`Clean`).
- **Model & Item Upgrades:** Emissive texture and idle animation selectors in `Model Editor`, `accessory_slot` selector in `Items`, and expanded GeckoLib/Bedrock/Blockbench external animation import.

## Skill Tree editor

- Click an empty cell to add a skill (it is linked to the selected skill), drag to move, drop on another skill to swap.
- Each skill: name, description, icon (Pick icon: every item plus pack textures), button size, cost, level, max rank, badge, exclusive group, modifiers, bonus, *Hidden until unlocked*.
- Tree settings (nothing selected): auto layout in 7 shapes, copy / paste the tree, state colours and zones (*Zone from this branch* on a skill).

## Power Recipe, sharing and prefabs

- **Power recipe** on an ability: pick four cards (comes from, shape, motion, effect) plus colour, damage, cooldown and range; Apply writes a normal graph.
- **Copy / Paste** puts an ability or a skill tree on the clipboard as JSON; pasting keeps ids unique.
- **Save as prefab** turns numeric node settings (damage, range, ticks…) into prefab settings; **Insert prefab** opens a form with a slider per setting.

## 2.0.0 authoring notes

- **New node families in the palette:** the node editor palette/search automatically includes the 104 new 2.0.0 nodes (shields, zones, senses, summons, telekinesis, advanced projectiles, pack status nodes, speedster/stretch/mount/decoy/charm/weather/time/portal, mimicry, pack entities, structures, appendage/disguise/substance, quests/dialogue, movement/senses/combat/world/companions/duels). Their parameters are validated by the same Build tab checks.
- **Custom blocks and entities:** the Items → Block Creator writes `pack.json` `custom_blocks` entries; `pack.json` `entities`, `statuses`, `structures/`, `quests/` and `dialogues/` are pack files edited as JSON (Build tab → Source JSON). The Studio keeps unknown fields losslessly, as before.
- **Look data:** `appearance.layers`, `morphs[]` and `appendages[]` are stored in the hero JSON and preserved by Studio saves; the Look and Model sub-tabs cover forms/transitions and model `glow`/`emissive`/`idle_animation`. The 3D preview renders skins and models; appendage rigs are server-synced and best previewed in-world.
- **Recipes/quests/dialogues/structures:** still JSON files rather than grid editors (Recipes tab note applies); validation runs on Build and `/mvhc issues`.
- **Bedrock:** Build → **Export for Bedrock** writes the whole pack as an add-on and shows a report: heroes, items, recipes and images written, file size, and what will look or work differently. See [From Java to Bedrock](Bedrock-Heropacks.md#from-java-to-bedrock).
