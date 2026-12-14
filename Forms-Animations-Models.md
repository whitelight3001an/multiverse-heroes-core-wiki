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
- A form's `appearance` is written over the base appearance. Keys of `body` are merged one by one.
- Test the current form in a condition with `{ "test": "form", "form": "rage" }`.
- `on_form_change` runs with `from` and `to` when the form changes.

### Transitions

A form change is never an instant swap:

- `stats` and `scale` blend along the transition curve, every tick, on the server.
- The skin swaps at `swap` (0–1 of the way through), with the other skin fading as an overlay.
- Models that exist in only one form grow or shrink along the curve.
- The `animation` clip and the `fx` effect play during the change.

The hero-wide default transition is `form_transition` (10 ticks, `in_out`). The form does not change again while a transition is running.
