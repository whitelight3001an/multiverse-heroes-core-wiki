# VFX and SFX

Back to [Home](README.md)

## Your own look for every system (Looks, 2.0.1)

Since 2.0.1, every core power system can use your pack's effects and sounds instead of the built-in vanilla ones. 63 nodes take the same eight fields, including shields, zones, telekinesis, carrying, grapple and web swing, wall crawl and wall run, flight and hover, speedster, stretch, time magic, pockets, constructs, charms, decoys, quakes, senses, team-ups and both portal systems.

| Field | When it plays |
|---|---|
| `fx_open` / `sfx_open` | when the power starts |
| `fx_loop` / `sfx_loop` | while it runs (every half second for lasting systems, or on each pass, such as walking through a portal) |
| `fx_close` / `sfx_close` | when it ends, breaks or expires |
| `look_color` | tint passed to the effect (hex, such as `#7FD3FF`) |
| `look_scale` | size of the effect (0.05–8, default 1) |

- `fx_*` takes an effect name from `fx/` (`my_shield_pop` or `mypack:my_shield_pop`).
- `sfx_*` takes a sound name from `sfx/`.
- Leave a field empty and the built-in look plays for that moment, so older packs look exactly the same.
- Example: a shield that opens with your own sound but keeps the built-in ring: set only `sfx_open`.

## Effects (`fx/<name>.json`)

An effect is a stack of **layers** that play together on a timeline:

```json
{
  "layers": [
    { "kind": "shockwave", "anchor": "point", "start_radius": 0.4, "end_radius": 3.6, "thickness": 0.35, "color": "67CAFF", "color_end": "FFFFFF", "duration": 14, "ease": "out" },
    { "kind": "emitter", "anchor": "point", "sprite": "spark", "shape": "sphere", "radius": 0.8, "count": 28, "speed": 0.3,
      "color": "67CAFF", "color_end": "FFF08A", "size": 0.35, "size_end": 0.05, "life": 18, "duration": 6 },
    { "kind": "beam", "anchor": "body", "length": 8.0, "width": 0.28, "color": "67CAFF", "core_color": "FFFFFF", "duration": 8, "additive": true },
    { "kind": "burst", "anchor": "point", "particle": "minecraft:electric_spark", "start": 3, "count": 16 },
    { "kind": "sound", "sfx": "storm_burst", "volume": 0.7, "pitch": 1.1 },
    { "kind": "fov", "scale": 0.4, "duration": 14 }
  ]
}
```

Play it from a graph with the `play_fx` node, which takes `fx`, `at`, `target`, `scale` and `color`. A form transition can also play one (`transition.fx`), and the Studio has a **Preview in world** button. Effects work on players and on mobs that have a hero.

### Layer kinds (19)

| Kind | What it draws |
|---|---|
| `burst` | Vanilla particles, all at once |
| `line` | Particles along a line |
| `ring` | Particles in a ring |
| `sphere` | Particles on a sphere |
| `trail` | Particles spread over time |
| `tint` | Screen color tint |
| `fov` | Field-of-view kick |
| `shake` | Camera shake |
| `sound` | A sound or a pack `sfx`, with `pitch`, `pitch_variance`, `volume`, `volume_variance` |
| `emitter` | Custom sprite particles with physics |
| `beam` | A 3D volumetric beam with a core, pulse and sparks |
| `ribbon` | A 3D trail ribbon attached to a bone |
| `shockwave` | An expanding 3D ring; `axis` is `y`, `x`, `z` or `look` |
| `smoke` | Tinted smoke with block bits |
| `model_vfx` | A layer on the character itself: `glow`, `tint` or `flash` |
| `helix` | A 3D spiral energy beam with intertwining ribbons, bright core and traveling rings |
| `lightning` | A jagged animated 3D lightning arc with branching forks |
| `spikes` | Ground shatter / crystal impact spikes bursting upward around the anchor |
| `wisp` | Swirling organic telekinesis / chaos-magic energy ribbons flowing from hands or body |

Common fields: `anchor` (`point body head feet right_arm left_arm right_leg left_leg target block_face between ground`; `ground` is the floor below the effect point (up to 12 blocks down, 2.1.0), `target` and `block_face` use the hit point, `between` is halfway between the hero and it), `start` (delay in ticks), `duration`, `count`, `color`, `scale`, `hidden` (optional boolean to mute a layer in Studio).

### Visual VFX Studio & Presets (1.4.0)

Open **F8 → VFX → VFX Studio** to author effects visually without closing the Studio:
- Live animated preview stage (drag horizontally to rotate yaw), Play/Pause, Loop, clickable timeline scrubber, **Hidden** and **Solo** toggles per layer, and **Play in World**.
- **8 one-click presets** (`telekinesis`, `spiral_beam`, `forked_lightning`, `ground_shatter`, `energy_orb`, `fire_comet`, `slash_wave`, `aura_burst`) plus **Recolor All** to re-tint every layer at once.

**Emitter** fields:

| Field | Values |
|---|---|
| `sprite` | `glow core streak flare ink flame smoke ring shard bubble drop slime wisp hourglass bolt arc soul circuit splat shock ember crack scale spark star lightning slash plasma dust` |
| `shape` | `point sphere cube ring cone line` |
| `render_mode` | `add` or `blend` |
| motion | `speed`, `velocity`, `gravity`, `drag`, `spin`, `stretch`, `rate` |
| over a particle's life | `color` → `color_end`, `alpha` → `alpha_end`, `size` → `size_end`, `life` |

Limits: 24 layers, 400 ticks, 512 particles per effect. Players can turn particles, screen effects and shake down in the client settings.

### 2.0.0 effect notes

- **LOD and caps (P07):** distant particle effects reduce their particle counts and share a common FX cap. Client settings still scale particles 0–100%, screen effects are capped at 80% and screen shake at 60%; **Reduce motion** zeroes shake, flash and impact feel.
- **Model effects:** pack models can add an `emissive` overlay texture and an `idle_animation` clip (see [Forms, Animations and Models](Forms-Animations-Models.md)).
- **Hit feel (D02/M20):** heavy hits trigger `hitstop` frames and camera recoil/kick, first-person hand sway/trail and a hit marker (Java client); the `hitstop` node lets graphs request ticks/strength.
- **Photo Mode 2.0 (F9):** filters/lens FOV/roll, pose timeline playback, NPC freeze and ready-frame presets on the Java client; the Bedrock port exposes filters/overlays through `/mvhc:photo` and `screenfx` (vignette, tint, scanlines, speed lines, chromatic, radial flash) on its HUD layer.
- **Blood/gore 2.0 (D05):** surface flow, dripping and decaying puddles coloured by damage type; the server `gore` setting still controls dismemberment and the client **Gore** setting controls visual level.

## Sounds (`sfx/<name>.json`)

A sound event can mix up to 16 layers:

```json
{
  "category": "players",
  "subtitle": "Storm burst",
  "volume": 0.9, "volume_variance": 0.1,
  "pitch": 1.1, "pitch_variance": 0.12,
  "range": 24,
  "loop": false,
  "layers": [
    { "files": [ "minecraft:entity.breeze.wind_burst" ], "volume": 0.85, "pitch": 1.2, "delay_ticks": 0, "probability": 1.0, "weight": 1 },
    { "files": [ "minecraft:block.amethyst_block.chime" ], "volume": 0.65, "pitch": 1.45, "delay_ticks": 2, "probability": 1.0, "weight": 1 }
  ]
}
```

| Field | Meaning |
|---|---|
| `category` | `players hostile ambient master weather blocks neutral voice` |
| `files` | Vanilla sound ids, or your own `.ogg` files in `assets/<pack>/sounds/`. Entries in `sounds.json` are generated for you. |
| `delay_ticks` | Start the layer later. |
| `probability` | Chance that the layer plays. |
| `weight` | Picks between files. |
| `loop` | Loops on the entity until stopped with `stop_sfx`. |
| `subtitle` | Shown by vanilla subtitles. Plain text is wrapped in a generated key `mvhc.subtitle.<pack>.<sfx>` and written to `assets/<pack>/lang/en_us.json` (1.9.0); a dotted translation key is used as-is. |

Play it with the `play_sfx` node, or from an effect's `sound` layer. Custom `.ogg` files should be **mono**: Minecraft plays stereo files without position.

In the Studio **VFX & SFX** tab you can edit layers on a timeline and preview them live in the world.
