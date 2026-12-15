# Forms, Animations and Models

Back to [Home](README.md)

## Animations

Each animation is a file in `animations/<name>.json`. Keyframes are set per bone, and each keyframe has its own easing curve:

```json
{
  "length": 14,
  "loop": false,
  "mode": "replace",
  "bones": {
    "right_arm": [
      { "t": 0, "rot": [0, 0, 0], "pos": [0, 0, 0], "ease": "in_out" },
      { "t": 4, "rot": [-40, 30, 20], "ease": "out" },
      { "t": 7, "rot": [-95, -12, 0], "pos": [0, 0, -2], "ease": "in" }
    ]
  }
}
```

| Field | Meaning |
|---|---|
| `length` | Length in ticks (20 = 1 s). |
| `loop` | Repeat. |
| `mode` | `replace` overrides the pose. `add` is added on top of the current pose. |
| `t` | Key time in ticks. |
| `rot` | Rotation in degrees `[x, y, z]`. |
| `pos` | Offset in model pixels. |
| `scale` | Scale. |
| `bend` | Elbow or knee bend, on arms and legs. |
| `ease` | Curve to the next key: `linear`, `in`, `out`, `in_out`, `overshoot` or `hold`. |
| `curve` | Optional `[x1, y1, x2, y2]` cubic-bezier easing to the next key (x values 0–1). When present it overrides `ease`; the Studio animation editor has sliders for it (1.9.0). |
| `events` | Optional list of server-driven timeline marks: `{ "t": 6, "kind": "graph"\|"sfx"\|"fx", "ref": "...", "every_lap": false }`. |

Channels (bones): `head`, `body`, `right_arm`, `left_arm`, `right_leg`, `left_leg`, `torso` (the upper body turns around the waist and carries the head and arms), `root` (the whole body), and any model group name.

Animations are evaluated at render-frame time, so they stay smooth at any frame rate.

### Timeline events (1.6.0)

Every animation clip can carry `events` marks that run on the **server** at their exact tick:
- **`graph`**: fires `on_clip_mark` with `mark`, `clip`, `play_id`, `look`, and `position` data outputs so a power graph executes damage, area checks, projectiles, or costs right on the animation beat.
- **`sfx`** / **`fx`**: plays a pack sound or visual effect anchored to the caster.
- **`loop` & `every_lap`**: for hold/toggle abilities, a looping clip repeats until release; marks with `every_lap: true` fire on every lap, otherwise once per use.
- **Cancelling & late joiners**: releasing the key, stun, death, hero/form swap, another clip taking over, or pack reload cancels pending marks cleanly and stops looping clips for all watching players; players entering range mid-clip sync to the current tick without replaying past bursts.

### Assigning animations to states

```json
"animations": { "idle": "float_idle", "walk": "guard_walk", "sprint": "", "sneak": "", "jump": "", "fall": "", "fly": "", "swim": "" }
```

Switching between states blends over 220 ms. A move plays an animation with the `animation` node; the clip blends in and out.

## Models

Extra cube geometry goes in `models/<name>.json`, attached to body parts:

```json
{
  "texture": "my_heroes:textures/ember_helmet.png",
  "texture_size": [32, 32],
  "glow": false,
  "groups": [ { "name": "crest", "parent": "head", "pivot": [0, -8, 0], "rot": [0, 0, 0] } ],
  "cubes": [
    { "bone": "head", "group": "crest", "from": [-1, -11, -2], "size": [2, 3, 6], "uv": [0, 0], "inflate": 0, "rot": [0, 0, 0], "pivot": [0, 0, 0] }
  ]
}
```

- Coordinates are in model pixels, measured from the pivot of the chosen body part.
- `glow` renders the model at full brightness.
- `emissive` (2.0.0) is an optional emissive texture path (`pack:textures/...`) drawn at full brightness on top of the model.
- `idle_animation` (2.0.0) names an animation clip to play while the model is shown (the Studio Model Editor exposes both fields).
- `groups` nest under a body part or under another group, and can be animated by name.
- A cube can use `faces` for UVs per face (`north`, `south`, `east`, `west`, `up`, `down`), each with `uv: [u0, v0, u1, v1]` and `rotation`.

Add a model to a hero with `appearance.models`, and hide the vanilla parts it replaces with `appearance.hide`.

### Blockbench import

In the Studio model editor, use **Import** to read:

- `.bbmodel` files, with the embedded PNG texture
- Bedrock `.geo.json` geometry
- Bedrock `.animation.json` animations

Groups named `head`, `body`, `right_arm` and so on (biped names too) attach to those body parts. Other groups become model groups. Animation keys are merged and the gaps are filled with `linear`, `in_out` or `hold` curves. Molang expressions are not supported; they are reported as warnings. Limits: 4096 cubes, 2 MB texture, 64 animations.

## Body systems

`appearance.body` turns on core body systems, either with `true` or with an object:

| Key | What it does | Options |
|---|---|---|
| `bend` | Limbs bend at the elbow and knee: two box halves with a mitred joint, and the texture stretches | `arms`, `legs`, `torso` |
| `face` | Animated face with eyes, eyelids, brows and mouth; blinks and follows where the player looks | `layout` (`calm`, `default` or a 13-field pixel layout), `expression`, `look` |
| `hair` | Real hair/head geometry that sways with movement and wind | `file` (`pack:heads/name.json`), `hide_with_helmet` |
| `cape` | Cloth-simulated cape that collides with the body | `texture` (left half outside, right half inside), `width` 2–24, `length` 4–40 |

Face expressions: `neutral determined angry effort pain surprised smile blow sad fury roar clench breath tired`.

## Forms

Forms are transformations, such as a rage form, a powered-up suit or a giant form. A hero can have up to 16.

```json
"forms": [
  {
    "id": "rage",
    "name": "Rage Form",
    "when": { "any": [ { "test": "health_percent", "op": "<", "value": 40 }, { "test": "active", "ability": "storm_form" } ] },
    "priority": 1,
    "appearance": { "texture": "mvhc_example:textures/storm_monk_rage.png", "body": { "cape": { "texture": "mvhc_example:textures/rage_cape.png", "width": 9, "length": 18 } } },
    "scale": 1.15,
    "stats": { "damage": 3, "armor": 4, "knockback_resistance": 20 },
    "animations": { "idle": "rage_idle" },
    "transition": { "ticks": 14, "ease": "out", "swap": 0.5, "animation": "rage_roar", "fx": "storm_ring" }
  }
]
```

- The server checks the forms every 2 ticks and shows the highest-`priority` form whose `when` condition is true.
- A form without `when` only comes from the `set_form` node or `/mvhc form <player> <form|auto>`.
- A form's `appearance` is written over the base appearance. Keys of `body` are merged one by one; `appearance.layers` from the form add to base layers.
- Forms may also set `appendages` (overrides the hero list while active) and `substance` (merged with the hero's base substance).
- Test the current form in a condition with `{ "test": "form", "form": "rage" }`.
- `on_form_change` runs with `from` and `to` when the form changes.

### Transitions

A form change is never an instant swap:

- `stats` and `scale` blend along the transition curve, every tick, on the server.
- The skin swaps at `swap` (0–1 of the way through), with the other skin fading as an overlay.
- Models that exist in only one form grow or shrink along the curve.
- The `animation` clip and the `fx` effect play during the change.

The hero-wide default transition is `form_transition` (10 ticks, `in_out`). The form does not change again while a transition is running.

| `transition` field | Meaning |
|---|---|
| `ticks` | Blend length in ticks (default 10, max 200). |
| `ease` | `linear`, `in`, `out`, `in_out`, `overshoot` or `hold`. |
| `swap` | Point along the curve (0–1) where the skin flips. |
| `animation` | Clip played during the transition. |
| `fx` | Pack effect played at the hero's position when the form changes. |

## Morphs (2.0.0)

`morphs` is a second list (or object keyed by id) of transformation presets that is merged with `forms` and counts toward the 16-form limit. A morph uses the same fields as a form (`id`, `name`, `when`, `priority`, `appearance`, `scale`, `stats`, `animations`, `transition`, `appendages`, `substance`), so it can be automatic or forced with `set_form`/`/mvhc form`.

`disguise_morph` looks up its `morph` parameter first in the caster's morphs/forms and then in the target hero's morphs/forms; the matched form's skin becomes the disguise skin. The `disguise` node uses plain target appearance/name copy without a morph preset.

## Appearance layers (2.0.0)

`appearance.layers` (and `forms.<id>.appearance.layers`) adds conditional overlays without duplicating whole forms. Up to 32 layers are allowed across the hero and its forms:

```json
"appearance": {
  "layers": [
    { "id": "charged_glow", "when": { "test": "bar_percent", "bar": "chi", "op": ">=", "value": 80 },
      "models": [ "lightning_crest" ], "hide": [ "cape" ], "color": "67CAFF", "opacity": 0.85,
      "body": { "cape": { "texture": "my_heroes:textures/charged_cape.png", "width": 9, "length": 18 } } }
  ]
}
```

| Field | Meaning |
|---|---|
| `id` | Unique layer id (a–z, 0–9, `_`). |
| `when` | Optional condition; evaluated with the hero's live facts. Missing means always active. |
| `models` | Extra models added while the layer is active. |
| `hide` | Vanilla body parts to hide: `head`, `body`, `right_arm`, `left_arm`, `right_leg`, `left_leg`. |
| `body` | Body-system keys merged like a form's `body` (bend/face/hair/cape). |
| `color` | Optional tint colour (6 or 8 hex digits). |
| `opacity` | 0–1 layer alpha (default 1). |

Active layer ids are synced to clients only when they change; during form transitions the previous form's layers stay synced so the client can blend them. A disguise suppresses layers while active.

## Appendages (2.0.0)

`appendages` (array, or object keyed by id) defines extra rigged limbs rendered around the hero and used by `appendage_attack`. The hero-level list is used normally; a form's `appendages` replaces it while that form is active. Limit 16 per scope.

```json
"appendages": [
  { "id": "left_tendril", "type": "tendril", "bone": "body", "anchor": [ -0.1, 0.12, 0.12 ],
    "segments": 6, "length": 2.0, "thickness": 0.18, "color": "1A1A22",
    "physics": true, "sway": 0.5, "grab": false, "damage": 0, "reach": 5 }
]
```

| Field | Meaning |
|---|---|
| `id` | a–z, 0–9, `_` (defaults to `appendage_<index>`). |
| `type` | `tendril` (default), `arm`, `wing`, `hair`, `tail`, `branch`, `tentacle`. Each has its own width/taper/droop/stiffness profile and rest direction. |
| `bone` | Attach point: `head`, `body` (default), `right_arm`, `left_arm`, `right_leg`, `left_leg`. |
| `anchor` | Optional `[x, y, z]` offset in bone space; omitted uses the type/bone default. |
| `segments` | 2–16 chain segments (default 6). |
| `length` | 0.5–8 blocks total length (default 2). |
| `thickness` | 0.05–0.6 base thickness (default 0.18). |
| `color` | Hex colour `RRGGBB`/`#RRGGBB` (default `1A1A22`). |
| `physics` | Sway with movement/wind/droop (default true). |
| `sway` | 0–1 sway amplitude (default 0.5). |
| `grab` | Whether the appendage is flagged as a grabber (default false; used as definition metadata). |
| `damage` | 0–50 base damage metadata (default 0; the `appendage_attack` node's own `damage` parameter deals the hit). |
| `reach` | 1–12 reach metadata (default 5; the node's own `range` parameter drives the hit cone). |

`appendage_attack` finds the nearest valid living target in a 65° look cone up to `range`, applies typed damage, optional `pull` (0–1) and `stun_ticks` (0–100), and starts a 10–20 tick strike on the named appendage (or every active appendage when `appendage` is empty). Client rendering is done by the appendage layer from the synced state; Bedrock has server-side strike logic only.
