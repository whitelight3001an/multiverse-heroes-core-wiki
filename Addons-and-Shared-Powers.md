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

## Publish on CurseForge

Since 2.1.1 the export writes two more files next to the `.jar`:

- `<name>-page.md`: a page text with your heroes, their powers, the items and the requirements, in English. Paste it into the project description (switch the editor to Markdown first) and change what you like. Good `description` fields on heroes and powers make a better page.
- `<name>-upload.txt`: the upload steps.

What matters most when you upload:

1. Add **Multiverse Heroes Core** as a **Required Dependency** under Related Projects. Without the core your file does nothing.
2. Tick only the Minecraft versions and loaders you tested. The same `.jar` works on Fabric, NeoForge and Forge.
3. For an update, raise `version` in `pack.json`, export again and upload the new file.

## What stays the same between versions

You do not have to export your pack again when the core gets an update.

- The heropack format, its folder names, field names and node names stay. New fields are always optional, and a pack that does not use them behaves as before.
- Every release is tested with the packs of older versions (2.0.0, 2.0.8 and 2.1.0 today). They must load without errors.
- Mods that use `mvhc.api.HeroApi` or `mvhc.api.HeroEvents` keep working. Other Java classes are internal: we compare them with older versions before a release, but use the API when you can.
- A pack needs the core version it was exported with, or a newer one. If players have older cores, export with the oldest version you support.

If an update breaks your pack, please report it. We treat that as a bug.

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