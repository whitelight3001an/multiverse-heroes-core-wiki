# Moves and Graphs

Back to [Home](README.md) · [Node Reference](Node-Reference.md) · [Conditions Reference](Conditions-Reference.md)

## Move fields

```json
{
  "id": "storm_form",
  "name": "Storm Form",
  "icon": "bolt",
  "mode": "toggle",
  "input": "key",
  "cooldown": 100,
  "level": 0,
  "requires_skill": "",
  "cost": { "bar": "chi", "amount": 15 },
  "requires": { "not": "in_water" },
  "while_active": {
    "modifiers": [ { "attribute": "speed", "amount": 0.25, "operation": "multiply_base" } ],
    "immune": [ "fall", "lightning" ],
    "slow_fall": true,
    "drain": { "bar": "chi", "per_second": 5 }
  },
  "graph": { "nodes": [], "links": [] }
}
```

| Field | Meaning |
|---|---|
| `mode` | `press` (default) runs `on_use` and `on_release`. `toggle` switches on with one press and off with the next. `hold` stays on while the input is held. |
| `input` | `key` (power keys, default), `attack` (left click), `use` (right click), `jump` (second press in the air), `sneak` (double press). |
| `cooldown` | Ticks (20 = 1 second). For toggle and hold moves it starts when the move ends. Cooldowns survive logout, death and hero switching. |
| `level` | Hero level needed. |
| `requires_skill` | Skill id that unlocks the move. |
| `cost` | Bar cost. If the bar is too low, the move does not run. |
| `requires` | A [condition](Conditions-Reference.md). While it is false, the move does not run and shows as unavailable on the HUD. |
| `while_active` | Effects that last while a toggle or hold move is on (below). |

Left and right click moves only cancel the vanilla action when the move actually fires. Use `requires` (for example `"empty_hand"`) to avoid conflicts with held items.

### while_active

- `modifiers`: `attribute` is one of `speed jump damage attack_speed armor toughness health scale gravity step reach block_reach knockback_resistance safe_fall swim_speed oxygen mining_speed`. `operation` is `add`, `multiply_base` or `multiply_total`. They are applied as temporary attribute modifiers, with no potions.
- `immune`: `fire fall drowning explosion freezing lightning projectile`
- flags: `slow_fall`, `walk_on_fluids`, `invisible`, `glowing`, `glide`, `wall_climb`, `hover`, `phase` (2.0.0: pass through entities and ignore projectiles while moving)
- `flight`: `true` or `{ "speed": 0.01–0.5, "sprint": 1–6, "start": true }`
- `drain`: `{ "bar", "per_second" }`

An active move switches itself off, and every modifier is removed, when:

- its bar runs dry or its `requires` turns false
- it gets locked or removed from the set
- the player dies, respawns, changes hero, puts on a suit or logs out

Graph events: `on_start` when it turns on, `on_tick` (with `every`) while it is on, and `on_stop` when it turns off.

## Graphs

A graph is a list of **nodes** and the **links** between them:

```json
"graph": {
  "nodes": [
    { "id": "n1", "type": "on_use", "x": 20, "y": 30, "params": {} },
    { "id": "n2", "type": "melee", "x": 140, "y": 30, "params": { "damage": 7 } }
  ],
  "links": [ { "from": "n1", "port": "out", "to": "n2" } ]
}
```

- `x` and `y` only set the position on the Studio canvas.
- An **event** node starts the run, for example `on_use`, `on_tick` or `on_hit`.
- A **link** says which node runs next. Most nodes have one `out` port. Some have more: `branch` has `yes` and `no`, `repeat` has `each` and `done`, `projectile` has `out` and `hit`, and `spend` has `out` and `fail`.
- Targets flow along the run. `melee`, `cone` or `beam` set the targets, and the next nodes act on them, for example `particles` with `"at": "targets"`.

Reusable graphs for a whole pack: see [Custom Nodes](Custom-Nodes.md) (2.0.5). All 396 nodes are listed in the [Node Reference](Node-Reference.md): the 271 nodes of 1.9.0 grouped as event, flow, combat, move, self, show, logic, math, var, entity, hero, text and world, plus a 2.0.0 section with 104 additions grouped by family (power layer V191, entity/world layer V192, mimicry/pack entities/structures V210, appendages/disguise/substance V220, quests/dialogue/world V230, and movement/senses/combat/duels V240) and the 2.0.2 system events and world objects (V202).

### Data wires (format 3+)

Besides the run order, nodes can pass **values** through typed pins: `NUMBER`, `BOOL`, `TEXT`, `ENTITY`, `POINT`, `LIST` and `ANY`. Pure nodes, such as `get_var`, `entities_in_radius` and the math nodes, compute a value only when another node asks for it.

```json
"format": 3,
"wires": [ { "from": "n2", "pin": "list", "to": "n3", "input": "list" } ]
```

In the Studio, drag from a colored pin to an input of the same type.

### Expressions

Any number parameter can be an expression that starts with `=`:

```json
"seconds": "=1 + local.count * 0.25"
```

- Operators: `+ - * / %`, comparisons `< <= > >= == !=`, `&& || !` and parentheses.
- Names: `health`, `max_health`, `food`, `level`, `targets` (target count), `pi`.
- Prefixes: `var.<name>`, `local.<name>`, `bar.<id>`, `bar_max.<id>`, `event.<value>` (a value the event gave, e.g. `event.amount`), `in.<input>` (another input of this node, wired or set).
- Functions: `abs floor ceil round sqrt`, `sin cos atan2`, `min max pow random(lo, hi)`, `clamp(x, lo, hi)`, `lerp(a, b, t)`, `smoothstep(low, high, x)`, `if(condition, yes, no)`.

Division by zero gives 0.

### Script node

`script` runs up to 16 lines. Each line is either `set var.<name> = <expression>`, `set local.<name> = <expression>` or `fail if <expression>`. A `fail` line sends the run to the `fail` port.

```
set local.power = bar.chi / 10
set var.charge = min(var.charge + 1, 3)
fail if var.charge < 1
```

### Variables and scopes

`set_var`, `add_var` and `get_var` take a `scope`:

| Scope | Lives on |
|---|---|
| `hero` | the player's hero variables (declared in `vars`) |
| `local` | this one run of the graph |
| `entity` | any entity (pass it in `entity`) |
| `world` | the whole world |

### Custom events

`emit_event` fires a named event, and `on_custom_event` listens for it. `on_attack`, `on_before_hurt` and `on_block_break` can cancel or change what happens.

### Limits

A graph runs at most 256 steps per tick and 4096 in one run, with up to 256 waiting `delay` nodes per run. If a node throws an error, the run stops and the error is logged once; the server keeps running. Graph topology caches (LRU) and coalesced network packets are part of the 2.0.0 performance work; the step limits are unchanged.

### New events in 2.0.0

- `on_dialogue_action`, `on_dialogue_end`, `on_quest_start`, `on_quest_complete`, `on_quest_failed` (quest/dialogue engine; data outputs listed in the Node Reference).
- Existing item/custom/form/combo/skill/achievement events are unchanged. Event nodes are passive/active/press-capable as before.

### Build your own systems (2.0.2)

Your hero does not need a built-in system for its idea. Three tools let a heropack change the built-in systems or build new ones from nodes only (Java and Bedrock):

- **Watch a system:** `on_system` fires when a built-in system (shield, zone, portal, grapple, mount, weather and every other system with `fx_*` fields) starts (`open`), runs (`loop`, at most twice a second) or ends (`close`). Filter with `system` and `moment`.
- **Change or replace a system:** `on_system_before` runs just before a built-in system node starts. It gets every parameter of that node as an event value.
  - `set_event_value` changes any of them for that one run.
  - `cancel_event` stops the built-in system, so your own graph can do the job instead.
- **Build a new system:** `instance_spawn` places a world object with a position, lifetime, radius, follow target, its own variables and start/loop/end effects. Its graph runs through `on_instance_tick`, `on_instance_enter`, `on_instance_exit` and `on_instance_end`; `instance_set` / `instance_get` keep its state.

Example: every shield of this hero lasts 30 seconds, and its zones are replaced by a pack-built field.

```json
"passive": {
  "nodes": [
    { "id": "b", "type": "on_system_before", "params": { "system": "shield" } },
    { "id": "v", "type": "set_event_value", "params": { "key": "seconds", "value": 30 } },
    { "id": "z", "type": "on_system_before", "params": { "system": "zone" } },
    { "id": "c", "type": "cancel_event", "params": {} },
    { "id": "f", "type": "instance_spawn", "params": { "name": "field", "seconds": 8, "radius": 5, "tick_every": 10 } },
    { "id": "t", "type": "on_instance_enter", "params": { "name": "field" } },
    { "id": "h", "type": "damage", "params": { "amount": 2 } }
  ],
  "links": [ { "from": "b", "to": "v" }, { "from": "z", "to": "c" }, { "from": "c", "to": "f" }, { "from": "t", "to": "h" } ]
}
```

Limits: 64 objects per hero, 30 minutes per object; objects end when the owner dies, leaves or changes hero, and are not saved with the world.

## Cancelling abilities (2.2.0)

- On a `press` ability, put the shot on `on_release` and the clean-up on `on_cancel`. With an `on_cancel` node, a cut-short press does not fire. Without one, it runs `on_release` as before.
- On a `hold` or `toggle` ability, read the `reason` of `on_stop`. Fire only when it is `release`.

| `reason` | What happened |
|---|---|
| `release` | the key was let go |
| `toggle` | a toggle ability was pressed again |
| `cancel` | a screen was opened or Java cancelled it |
| `list_changed` | the power list changed |
| `status` | a status such as stun or silence cut it |
| `energy`, `requires`, `locked` | out of energy, condition no longer true, ability locked |
| `hero`, `reload` | suit or hero changed, packs reloaded |
| `death`, `respawn`, `disconnect` | the player died, respawned or left |

Controls has eleven optional keys, **Use slot 1 directly** to **11**. They use a power of the active set without opening the wheel and are not bound by default. A power picked on the wheel stays pressed while the key is held.

## Clean-up and targets (2.2.0)

- Taking the suit off, changing hero or dying ends that hero's shields, absorb pools, zones, grabs and projectiles.
- `end_effects` closes only the effects of the ability it runs in (`kind`: `all`, `shields`, `absorb`, `zones`, `projectiles`, `telekinesis`).
- Target filters of `filter_entities`, `zone` and `projectile_advanced`: `all`, `players`, `enemies`, `animals`, `mobs`, `hostile`, `rivals`, `allies`, `pets`, `villagers`, `passive`, `bosses`.
- `telekinesis_grab` cannot grab through walls, gives the grabbed entity as `target` and uses `fail` when it grabs nothing.
- `slam` with `ground_only: false` also works in the air; `drop` sets the pull to the ground.
- Damage nodes: `hit_zones: false` turns off the head and leg multipliers, `vanilla_knockback: false` turns off knockback.
- `projectile_advanced` has a `hit` output and `end_on_cancel`.
- `portal_place` and `portal_open` take `pass`: `all`, `allies`, `owner`, `targets`.

## Native actions

The `native` node calls a Java move registered by another mod with `HeroApi.registerAction`. See [Developer API](Developer-API.md).

## Running commands

The `command` node runs one command line, up to 256 characters, as the player at the player's position, with permission level 2 and no chat feedback. Server owners can turn it off with `"allow_commands": false` in `mvhc/config.json`.
