# Changelog

Back to [Home](README.md)

Downloads: [CurseForge](https://www.curseforge.com/minecraft/mc-mods/multiverse-heroes-core/files)

## 1.5.0 — 2026-12-11

### Multi-Loader & Platform
- **4 Native Targets:** Full support for **Fabric 26.3**, **NeoForge 26.3**, **Fabric 26.4**, and **NeoForge 26.4**.
- **Unlimited Heropack Assets:** Removed the 16 MB heropack asset cap for large cinematic packs.

### Major Features & Gameplay Systems
- **3D Hologram Skin, Armor & Emissive Painting Studio:** Rotatable 3D character painter inside F8 (`Pixel Editor → 3D Hologram Paint`) with Body/Outer Overlay toggles, Emissive glow layer, 6-part isolation, Brush/Eraser/Fill/Picker/Shade/Mirror, HSV sliders, 16-color palette, and Undo/Redo.
- **3D Hero Codex & Showcase:** 3-column encyclopedia (`F8 Guide → Hero Codex`) with pack tabs, search across lore and media appearances, auto-rotating 3D preview, powers, base stats, and unlock origin info.
- **Unlimited Flexible Hero Origin Engine:** Unlock heroes via `equipment`, `injection` (serums), `ritual`, `event`, `quest`, or Node Graphs (`grant_origin`, `revoke_origin`, `has_origin`, `/mvhc origin grant|revoke|list`).
- **World Hero Player Limits (`max_players`):** Limit how many players can wear a hero per world, overridable or disableable via `/mvhc limit status|set|global|reset`.
- **Real-World Debris Destruction & Auto-Regen (`WorldRegen`):** `debris_burst` launches real blocks and restores them block-by-block while protecting bedrock, chests, and block entities.
- **Dynamic Hero Scale Engine (No Pehkui Needed):** Smooth `0.15x–6.0x` scaling with reach, step height, and fall scaling (`set_scale`, `reset_scale`, `get_scale`).
- **Advanced Movement, Camera FX & Screen Overlays:** `wall_run`, `slide`, `phase`, 4 `flight_profile` modes (`hover`, `jet`, `glide`, `rocket`), `camera_fx` (zoom/roll/ease), and `screen_fx` (`vignette`, `speed_lines`, `scanlines`, `chromatic`, `radial_flash`).
- **Accessory Slot System:** Dedicated `ring`, `amulet`, `belt`, `cape`, `wrist` slots with `/mvhc accessory list|equip|unequip`, `has_accessory` node, and F8 `Items` slot selector.
- **Suit Pedestal, First-Person Visor HUD & Radial Ability Wheel:** Full-armed 3D Hall of Armor pedestals (`/mvhc pedestal place|summon`), 1st-person visor HUD with live target scanner, and hold **`G`** Radial Ability Wheel.
- **NPC/Boss & Branching Dialogue/Quest Engine:** First-meet vs repeat greetings, random variants, conditional entry rules (night/day/origin/quest), weighted random branches, and persistent quest rewards.
- **Test Dummy & Server Policy:** Spawn DPS training dummies (`/mvhc dummy`, `/mvhc dummy clear`) and configure server pack/node policies (`/mvhc policy unsealed|block|unblock`).
- **24 New Nodes (250 Total):** `telekinesis_grab`, `telekinesis_throw`, `throw_return`, `grapple_swing`, `beam_clash`, `time_field`, `combat_portal`, `team_up`, `mirror_dimension`, `combo_step`, `debris_burst`, `set_scale`, `reset_scale`, `get_scale`, `wall_run`, `slide`, `phase`, `flight_profile`, `camera_fx`, `screen_fx`, `has_accessory`, `grant_origin`, `revoke_origin`, `has_origin`.

### MVHC Studio (F8) & Example Pack
- **Block Family & Origin Serum Creator** (8 vanilla block families + serum items in `Items → Block & Serum Creator`).
- **In-Game Community Pack Browser** (`Guide → Discover Community Packs`, HTTPS + SHA-256) + **Open Wiki** shortcut + `/mvhc example [archetype]`.
- **Studio Auto-Save & Crash Recovery**, **Interactive Guided Tour**, **Prefab Library**, and **Co-op Studio Sync**.
- **Graph Editor `Tidy` & `Clean`** (topological auto-layout and unused orphan node pruning).
- **Model Editor** emissive texture and idle animation selectors + expanded GeckoLib/Bedrock/Blockbench animation import.
- **`mvhc_example` expanded to 6 heroes:** Storm Monk, Solar Sentinel, Volt Strider, Titan Vanguard, Astral Weaver, and Aegis Drone.

### Fixes & Performance
- Fixed 2D helmet sprite rendering above player & armor stand heads (`LivingHeadArmorMixin`) and missing arms on Suit Pedestals.
- Removed `/mvhc hero <id>` and `/mvhc give` manual equip bypass commands.
- Full disconnect/shutdown memory-leak cleanup, bounded active zone/regen queues, revision-cached origin checks (`0.000376 ms/player-tick` in 20-hero benchmark), and **2,556 localization keys across 21 languages**.

## 1.4.0 — 2026-12-11

### Visual VFX Studio (F8)
- **Live VFX Studio (`F8 → VFX → VFX Studio`):** Dedicated visual studio with a live animated preview stage inside F8, drag-to-rotate camera, clickable multi-layer timeline scrubber, Play/Pause, Loop, per-layer **Hidden** / **Solo**, and one-click **Play in World**.
- **8 One-Click VFX Presets + Recolor All:** `Telekinesis Swirl`, `Spiral Energy Beam`, `Forked Lightning`, `Ground Shatter`, `Orbital Energy Orb`, `Fire Comet`, `Energy Slash Wave`, `Power Aura Burst`.
- **4 New Stylized 3D Layer Kinds:** `wisp` (swirling telekinesis / chaos energy ribbons), `helix` (spiral energy beams with rings), `lightning` (forked jagged arcs), and `spikes` (ground shatter / crystal spikes).

### Advanced Animation Studio (F8)
- **8 One-Click Animation Presets:** `Telekinesis Cast`, `Beam Channel`, `Power Charge`, `Punch Combo`, `Hover Float`, `Hero Landing`, `Guard Block`, `Slash Swing`.
- **Faster Keyframing:** `Mirror L/R` limbs, keyframe Copy/Paste, multi-bone timeline alignment ticks, direct Blockbench `.animation.json` / `.bbmodel` import, and timed **VFX / SFX event markers** (`events`) on the timeline.

## 1.3.0 — 2026-12-10

- **NeoForge 26.3** and **Fabric 26.4** support via a clean loader platform layer.
- Fixed hero panel text piling up on small windows (including 854×480) and GUI scale 1.

## 1.2.0 — 2026-12-10

### New: make a hero without knowing anything

- **Simple Mode** is now what F8 opens. A six-step "My Hero" screen (name and color, appearance, suit and items, powers, creative tab, try it) builds a playable hero with the mouse only: no JSON, no nodes. The full Studio is one click away as **Expert Mode**, and you can switch back at any time. See [MVHC Studio](MVHC-Studio.md#simple-mode).
- **Pixel editor** inside the game: paint the hero skin, suit textures, item and creative tab icons, and effect textures. Pen, erase, fill, color pick, mirror drawing, top and base layers, a body part guide, undo and redo, and a live 3D preview.
- **Creative tab editor**: drag items into the slots you want, drag tabs to reorder them, and set each tab's name, icon and order. You can have several tabs per pack. The layout is saved in the pack (`creative_tabs[].layout`, see [Items and Armor](Items-and-Armor.md#creative-tabs)) and shows up in that order in the creative inventory. Old packs without a layout keep working unchanged.
- **Reload Resources** button in the Studio top bar (also `Ctrl+R`): saves, reloads packs and client resources, and reports the result in a single notice card.

### HUD

- All HUDs now use the same vanilla look as the Studio: flat dark panels, 1 px outlines and the Minecraft font.
- The power bar always shows the power icons side by side with their keys underneath, also on small windows. The narrow-screen list layout is gone; the panel shrinks to stay left of the crosshair instead.
- Extra bars (speed gears, focus and the like) are drawn inside the hero panel rather than as separate boxes. The colored accent strips on panels and notices are removed.
- Unbound power keys show "-" instead of a squeezed "Not Bound".
- Messages a heropack sends to the action bar now appear as notice cards on the right. Vanilla and other mods' action bar messages are untouched.

### Multiplayer and packs

- A local pack no longer hides a different server copy with the same id; the content hash decides.
- Asset downloads retry after a failed transfer.
- Files over 16 MB give a clear warning instead of being cut silently.
- Pack validation now checks that a hair model file exists and warns about unknown names in graph expressions.

### Tools

- `/mvhc perf start|stop|reset|report` measures graph time per hero, HUD time per frame (split into panel, notices, bars and powers) and mvhc network traffic. Operator only; it costs nothing when it is off.

### Internal

- Core Java packages moved from `com.avengers.core` and `com.avengers.client` to `mvhc`. Java addons that imported core classes need to update their imports; heropacks are not affected.

## 1.1.0 and 1.0.0

See the file pages on [CurseForge](https://www.curseforge.com/minecraft/mc-mods/multiverse-heroes-core/files).
