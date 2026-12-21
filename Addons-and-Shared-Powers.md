# Add-on Mods and Shared Powers (2.0.7)

Back to [Home](README.md)

## Publish a heropack as its own mod

You can turn a heropack into a normal mod file and publish it like any other mod. You do not write Java.

1. Build the pack in Studio, or finish its folder in `.minecraft/mvhc/<pack>/`.
2. Studio (F8) → Build → **Export as a mod (.jar)**, or run `/mvhc export mod <pack>`.
3. The file appears in `.minecraft/mvhc/_exports/`.

Players put that one `.jar` in `mods/` next to Multiverse Heroes Core. The same file works on Fabric, NeoForge and Forge. The name, version, author, description and license come from `pack.json`, and `icon.png` in the pack folder becomes the mod icon.

If you prefer to build the jar yourself, put the pack at `heropacks/<pack id>/pack.json` inside any mod jar and the core finds it.

- If the same pack id is also in `.minecraft/mvhc/`, that folder is used and the copy inside the mod is ignored. `/mvhc issues` tells you.
- Players cannot edit an add-on's pack in Studio.

## Shared powers

A power file in `powers/<id>.json` is written once and used by as many heroes as you like, in your pack or in another one.

`powers/dash.json`:

```json
{
  "params": { "force": 1.2, "cooldown": 40 },
  "powers": [
    { "id": "dash", "name": "Dash", "abilities": [
      { "id": "dash", "name": "Dash", "cooldown": "$cooldown",
        "graph": { "nodes": [
          { "id": "start", "type": "on_use" },
          { "id": "go", "type": "dash", "params": { "speed": "$force" } }
        ], "links": [ { "from": "start", "to": "go" } ] } }
    ] }
  ]
}
```

A hero uses it by name and can change its settings:

```json
{ "name": "Runner", "use": [ "dash", { "power": "other_pack:bolt", "with": { "force": 3 } } ] }
```

- `"$name"` becomes the setting's value and keeps its type. `"${name}"` works inside a longer text, for example in an expression: `"2*${force}"`.
- A power file can also hold `stats`, `bars`, `passives` and other hero fields. They are added to the hero.
- To use another pack's power, both packs must be installed. Sealed packs need remix permission.

## Heroes that extend another hero

```json
{ "name": "Runner Mk II", "extends": "runner", "stats": { "health": 30 } }
```

The new hero starts with everything the other one has, except its name and description. What you write wins:

- Objects are merged field by field.
- Lists whose entries have an `id` (powers, abilities, forms, skills) are merged by `id`. `{ "id": "dash", "remove": true }` takes one out.
- Other lists, and every `graph`, are replaced as a whole.
- `null` removes a field.

The order is: `extends`, then `use`, then the hero's own file. Loops and missing links are listed in `/mvhc issues`, and only that hero is skipped.