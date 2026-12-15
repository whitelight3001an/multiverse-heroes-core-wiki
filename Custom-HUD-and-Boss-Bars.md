# Custom HUD and Boss Bars

Back to [Home](README.md)

Since 1.8.0 you do not have to use the core hero panel. Every player can design their own HUD, and every hero can ship one.

## HUD Designer (F7)

Press **F7** in a world to open the designer. The current screen stays visible behind it, so you edit the HUD live.

| Control | What it does |
|---|---|
| Template buttons | Start from **Core panel**, **List**, **Edges** or **Corner** |
| Add text / bar / powers / image / box | Adds a new element in the middle of the screen |
| Drag | Moves the element; it snaps to the nearest of 9 anchors and a 2 px grid |
| Arrow keys | Move the selected element by 1 px |
| Delete | Removes the selected element |
| Ctrl+Z | Undo (50 steps) |
| P | Moves the side panel to the other side |
| Save | Saves the layout for you only (`config/mvhc_hud_layouts.json`) |
| Add to hero | Writes the layout into the open hero as `hud_layout` |
| Core panel | Goes back to the normal panel for this hero |

### Templates

- **List:** text lines stacked top-left with a power list under them.
- **Edges:** health and XP bars bottom-left, power icons in a column on the right edge.
- **Corner:** a compact block bottom-right: name, health and XP bars, power list.

## `hud_layout` in a hero file

```json
"hud_layout": {
  "template": "list",
  "replace_core": true,
  "elements": [
    { "type": "text", "anchor": "top_left", "x": 4, "y": 4, "text": "{hero} · Lv {level}", "color": "{accent}", "shadow": true },
    { "type": "bar", "anchor": "bottom_left", "x": 4, "y": 30, "w": 90, "h": 5, "value": "health", "color": "E0443A" },
    { "type": "powers", "anchor": "right", "x": 4, "w": 20, "h": 200, "style": "icons" },
    { "type": "image", "anchor": "top_right", "x": 4, "y": 4, "w": 32, "h": 32, "texture": "mypack:hud/emblem", "when": "flying" }
  ]
}
```

`hud_layout` may also be a plain template name (`"edges"`) or `"core"`.

| Field | Meaning |
|---|---|
| `template` | Starting template; `elements` are added on top of it |
| `clear_template` | `true` = use only your own elements |
| `replace_core` | `true` = hide the core panel (default when a layout exists) |
| `type` | `text`, `bar`, `powers`, `image`, `box` |
| `anchor` | `top_left`, `top`, `top_right`, `left`, `center`, `right`, `bottom_left`, `bottom`, `bottom_right` |
| `x`, `y` | Offset from the anchor, measured inwards |
| `w`, `h`, `scale` | Size and text scale |
| `color`, `back` | Hex colour, or `{accent}` for the hero colour |
| `text` | Text with placeholders: `{hero}`, `{level}`, `{xp}` (%), `{health}`, `{max_health}`, `{armor}`, `{food}`, `{meter0}` (%) and `{meter0_name}`, `{power0}` and `{power0_status}` (0 = first meter / power) |
| `value` | For bars: `health`, `food`, `armor`, `air`, `xp`, `meter:N`, `power:N` (cooldown) |
| `style` | For powers: `icons`, `text`, `list` |
| `texture`, `fill_texture` | Any pack texture (pixel-editor images too) |
| `gap`, `shadow` | Spacing for lists, text shadow |
| `when` | Show only when the value is set: `flying`, `sneaking`, `hurt`, `power0_ready`…; `!` negates (`"!sneaking"`) |

A player's own saved layout wins over the hero's layout.

## HUD behaviors (1.9.0)

Four optional fields bring an element to life. All four can be toggled in the HUD designer while an element is selected:

| Field | Value | Meaning |
|---|---|---|
| `anim` | seconds, 0–10 | Smooths bar values toward their target (`1 - e^(-dt / anim)`). The designer cycles 0 / 0.25 / 0.5 / 1 s. |
| `ghost` | true/false | When a bar drops, a pale ghost segment lingers and drains away (0.25 per second). |
| `hit` | true/false | While the player is hurt the element shakes and flashes a white outline. |
| `ring` | true/false | For `powers` with `style: "icons"`: draws a cooldown ring around each cooling icon. |

Graph variable binding:

- `value` accepts `var:<name>` (the number) and `bar:<name>` (the bar value divided by its `max`, 0–1; unknown bars are returned as-is).
- `when` accepts those same keys. A numeric value is true unless it is 0 (`0.0` is off too); `!` negates.

With the **Reduce motion** client setting on, `anim` smoothing and `hit` shake are disabled.

## Custom boss bars

Bosses made in the **Boss Designer** (Studio → Node editor → *Bosses*) can use a custom bar:

```json
"bosses": [{
  "id": "storm_warden", "name": "Storm Warden", "health": 300, "color": "blue",
  "bar": { "color": "33CCFF", "width": 220, "height": 8, "frame": "mypack:hud/boss_frame", "fill": "mypack:hud/boss_fill", "marks": true },
  "phases": [ { "at": 0.5, "title": "Phase II", "color": "red", "damage": 1.5, "message": "The storm rises!" } ]
}]
```

| Field | Meaning |
|---|---|
| `style` | `"vanilla"` keeps the normal bar |
| `color`, `back` | Fill and background colour |
| `width` (40–400), `height` (3–12 drawn) | Bar size |
| `frame`, `fill` | Optional images; the fill image is clipped to the current health |
| `marks` | Draw a notch at every phase threshold |

Spawn a boss with the `spawn_boss` node or the *Test* button in the Boss Designer.

## Training dummy

Studio → Node editor → *Dummy* spawns a 1000 HP training dummy in front of you. It does not move, heals every 2 seconds and shows damage numbers, so you can tune powers. In 2.0.0 the `/mvhc dummy` command, pack test scenarios and the Java `TestDummy` runtime back the `tests` flow; Bedrock provides the same training dummy and pack tests through `/mvhc:dummy` and `/mvhc:packtest`.

## Boss AI 2.0 (2.0.0)

Boss definitions under `bosses[]` now drive runtime encounters (`BossEncounter`): `phases` support enrage thresholds and damage/speed boosts, `attacks` are telegraphed with windup, cooldown, radius, damage, optional statuses/effects/fx/particles/sounds, and `hazards` spawn timed zone/lightning/particle hazards. `loot` entries (`item`, `min`, `max`, `chance`) and `loot_xp` drop on death. Pack entities with `boss: true` (from `pack.json` `entities`) use the same visual/tagging path and can also be registered with a boss definition.

## Bedrock HUD additions

The Java HUD designer and boss bars above are unchanged from 1.9.0 apart from the boss encounter hooks. The Bedrock add-on implements a JSON-UI HUD with the hero panel, notices, boss bar rows (`boss_show`, `bossN_name`, `bossN_phase`, `bossN_fill`, `bossN_color`, `bossN_on`), a quest tracker panel (`quest_show`, `quest_title`, `quest_line`, `quest_fill`) and configurable custom HUD slots; notice cards support priority, merge keys and a 50-entry persistent history, and the photo/screenfx overlays add their own wire fields. See [Bedrock Parity](Bedrock-Parity.md) for the limits (custom HUD layout support is a subset of Java).
