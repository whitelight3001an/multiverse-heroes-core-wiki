# Node Reference

Every node the graph editor offers, generated from the mod itself (`/mvhc docs` writes the same list into `.minecraft/mvhc/_docs/`). Back to [Home](README.md) · [Moves and Graphs](Moves-and-Graphs.md)


Listed from `Graphs.TYPES` by `/mvhc docs`. A move graph runs at most 256 steps per trigger.

## event

| node | name | outputs | parameters | data outputs |
|---|---|---|---|---|
| `on_use` | Key pressed: Runs when the move's key is pressed | out | - | - |
| `on_release` | Key released: Runs when the move's key is let go | out | - | - |
| `on_tick` | Every N ticks: Runs again and again, every N ticks (20 ticks = 1 second) | out | `every` (number 1…1200, 20) | - |
| `on_hit` | I hit something: Runs when you hit something; the hit thing becomes the target | out | - | `target` (entity), `amount` (number), `damage_type` (text) |
| `on_hurt` | I got hurt: Runs when you take damage; the attacker becomes the target | out | - | `source` (entity), `amount` (number), `damage_type` (text) |
| `on_activate` | Hero activated: Runs once when the hero is put on | out | - | - |
| `on_deactivate` | Hero removed: Runs once when the hero is taken off | out | - | - |
| `on_start` | Move switched on: Runs when a toggle or hold move switches on | out | - | - |
| `on_stop` | Move switched off: Runs when a toggle or hold move switches off | out | - | - |
| `on_attack` | Before I hit: Runs just before your hit lands; can cancel it or change the damage | out | - | `target` (entity), `amount` (number), `damage_type` (text) |
| `on_before_hurt` | Before I get hurt: Runs just before you take damage; can cancel it or change the damage | out | - | `source` (entity), `amount` (number), `damage_type` (text) |
| `on_kill` | I killed something: Runs when you kill a creature; it becomes the target | out | - | `target` (entity) |
| `on_death` | I died: Runs when you die | out | - | `source` (entity), `damage_type` (text) |
| `on_respawn` | I respawned: Runs after you respawn | out | - | - |
| `on_jump` | I jumped: Runs when you jump from the ground | out | - | - |
| `on_land` | I landed: Runs when you land after a fall; gives the fall height | out | - | `fall_distance` (number) |
| `on_block_break` | I broke a block: Runs before you break a block; can cancel it | out | - | `point` (point), `block` (text) |
| `on_bar_empty` | Bar ran out: Runs when a bar reaches zero; leave the bar empty for any bar | out | `bar` (text) | `bar` (text) |
| `on_level_up` | Hero levelled up: Runs when the hero reaches a new level | out | - | `level` (number) |
| `on_call` | Function start: Start of a function; gives the values the call passed in | out | - | `a` (any), `b` (any), `c` (any), `target` (entity) |
| `on_item_use` | Item used: Runs when a heropack item is right-clicked | out | `item` (text) | `item` (text), `count` (number) |
| `on_item_attack` | Item attacked: Runs when hitting an entity with a heropack item | out | `item` (text) | `item` (text), `target` (entity), `count` (number) |
| `on_weapon_fire` | Weapon fired (2.0.7): Runs on every shot of a heropack weapon | out | `item` (text) | `item` (text), `count` (number) |
| `on_weapon_hit` | Weapon hit (2.0.7): Runs when a bullet of a heropack weapon damages an entity | out | `item` (text) | `item` (text), `target` (entity), `count` (number) |
| `on_weapon_reload` | Weapon reload (2.0.7): Runs when a reload starts | out | `item` (text) | `item` (text), `count` (number) |
| `on_equip` | Armor equipped: Runs when a heropack armor piece is put on | out | `item` (text) | `item` (text), `slot` (text) |
| `on_unequip` | Armor unequipped: Runs when a heropack armor piece is removed | out | `item` (text) | `item` (text), `slot` (text) |
| `on_form_change` | Form changed: Runs when the hero switches form | out | - | `from` (text), `to` (text) |
| `on_clip_mark` | Clip mark: Runs when a server-driven animation timeline graph mark fires | out | `mark` (text) | `mark` (text), `clip` (text), `play_id` (number), `look` (point), `position` (point) |
| `on_custom_event` | Custom event: Runs when a matching custom event is emitted | out | `event` (text) | `event_name` (text), `payload` (any) |
| `on_achievement` | Achievement earned: Runs when the hero completes an achievement | out | `achievement` (text) | `achievement` (text) |
| `on_combo_finisher` | Combo finisher ready: Runs when a combo chain reaches its max count | out | - | `count` (number) |
| `on_skill_unlock` | Skill unlocked: Runs when a hero skill is unlocked or upgraded | out | `skill` (text) | `skill` (text), `rank` (number) |

## flow

| node | name | outputs | parameters | data outputs |
|---|---|---|---|---|
| `delay` | Wait: Waits some ticks, then continues. The rest of the graph does not stop | out | `ticks` (number 1…600, 10)* | - |
| `branch` | If: Checks a condition and continues on yes or no | yes, no | `test` (choice on_ground/in_air/sneaking/sprinting/in_water/flying/health_below/health_above/hit_something/level_at_least/empty_hand/chance/night/raining, on_ground), `value` (number 0…1000, 0)*, `condition_pin` (bool, false)*, `condition` (condition, optional, replaces test) | - |
| `repeat` | Repeat: Runs 'each' several times with a gap, then 'done' | each, done | `count` (number 1…64, 3)*, `interval` (number 0…200, 5)* | - |
| `cooldown` | Set cooldown: Puts this move on cooldown for some ticks | out | `ticks` (number 0…12000, 40)* | - |
| `spend` | Spend from bar: Takes an amount from a bar; goes to 'not enough' if the bar is too low | out, fail | `bar` (text), `amount` (number 0…100000, 10)* | - |
| `gain` | Fill bar: Adds an amount to a bar | out | `bar` (text), `amount` (number -100000…100000, 10)* | - |
| `sequence` | In order: Runs outputs 1, 2, 3 and 4 one after another | 1, 2, 3, 4 | - | - |
| `switch` | Switch: Goes to the output whose text equals the value, else default | c1, c2, c3, c4, default | `value` (any)*, `c1` (text), `c2` (text), `c3` (text), `c4` (text) | - |
| `while` | While: Runs each again and again while the condition is true, at most max times | each, done | `condition` (bool, false)*, `max` (number 1…256, 16)* | - |
| `for_each_target` | For each target: Runs each once for every entity in the list; inside it that entity is the target | each, done | `list` (list, targets)* | `target` (entity), `index` (number) |
| `wait_until` | Wait until: Waits until the condition is true, or goes to timeout | out, timeout | `condition` (bool, false)*, `timeout` (number 1…1200, 100)* | - |
| `once` | Only once: Lets the flow through only the first time in this run | out | - | - |
| `stop` | Stop: Ends this branch | - | - | - |
| `call` | Call function: Runs one of the hero's functions and gives back its result | out | `function` (text), `a` (any)*, `b` (any)*, `c` (any)*, `target` (target, target)* | `result` (any) |
| `return` | Return: Ends the function and gives back the value | - | `value` (any)* | - |
| `cancel_event` | Cancel event: Stops the event from happening (only after events that allow it) | out | - | - |
| `set_event_value` | Change event value: Changes a value of the event, such as the damage amount | out | `key` (choice amount, amount), `value` (number 0…1000000, 0)* | - |
| `script` | Run script: Run up to 16 lines: set var.name or local.name, or fail if an expression is true. | out, fail | `source` (text) | - |
| `emit_event` | Emit custom event: Fires a named custom event with payload | out | `event` (text), `payload` (any)*, `scope` (choice self/targets, self) | - |

## combat

| node | name | outputs | parameters | data outputs |
|---|---|---|---|---|
| `melee` | Punch: Punches what is in front of you; they become the targets | out | `reach` (number 0.5…16, 3)*, `radius` (number 0.3…8, 1.4)*, `damage` (number 0…200, 6)*, `knockback` (number 0…8, 0.6)*, `damage_type` (text) | `targets` (list), `point` (point) |
| `slam` | Ground slam: Hits everything around a point and lifts it | out | `reach` (number 0…16, 0)*, `radius` (number 0.5…24, 4)*, `damage` (number 0…200, 8)*, `knockback` (number 0…8, 1)*, `lift` (number 0…4, 0.5)*, `damage_type` (text) | `targets` (list), `point` (point) |
| `sweep` | Sweep: Hits everything in an arc in front of you | out | `reach` (number 0.5…24, 4)*, `arc` (number 10…360, 120)*, `damage` (number 0…200, 5)*, `knockback` (number 0…8, 0.8)*, `damage_type` (text) | `targets` (list), `point` (point) |
| `beam` | Beam: Fires a straight beam that hurts what it touches | out | `range` (number 1…96, 24)*, `thickness` (number 0.1…4, 0.6)*, `damage` (number 0…200, 6)*, `pull` (number 0…4, 0)*, `particle` (particle, minecraft:end_rod), `pierce_blocks` (bool, false)*, `damage_type` (text) | `targets` (list), `point` (point) |
| `cone` | Cone blast: Hurts everything in a cone in front of you | out | `range` (number 1…48, 8)*, `arc` (number 5…180, 60)*, `damage` (number 0…200, 4)*, `knockback` (number 0…8, 0.5)*, `damage_type` (text) | `targets` (list), `point` (point) |
| `projectile` | Projectile: Shoots a projectile; 'hit' runs where it lands | out, hit | `speed` (number 0.1…6, 1.6)*, `gravity` (number 0…0.3, 0.03)*, `radius` (number 0.1…3, 0.4)*, `life` (number 5…400, 60)*, `damage` (number 0…200, 6)*, `particle` (particle, minecraft:flame), `damage_type` (text) | `targets` (list), `point` (point) |
| `explosion` | Explosion: Makes an explosion at the point or at you | out | `at` (choice point/self, point), `power` (number 0.5…8, 2)*, `fire` (bool, false)*, `break_blocks` (bool, false)*; also `fx_open`, `sfx_open`, `look_color`, `look_scale` for your own look (2.1.0) | - |
| `lightning` | Lightning: Calls down lightning | out | `at` (choice point/self/targets, point) | - |
| `ignite` | Set on fire: Sets the targets on fire | out | `seconds` (number 1…60, 4)* | - |
| `effect` | Potion effect: Gives a potion effect to you or the targets | out | `on` (choice self/targets, self), `effect` (effect, minecraft:slowness), `seconds` (number 1…600, 5)*, `level` (number 1…10, 1)* | - |
| `launch_targets` | Launch targets: Throws the targets up and away from you | out | `up` (number -4…4, 0.8)*, `away` (number -4…4, 0.4)* | - |
| `status` | Apply status: Gives a status such as stun to you or the targets | out | `on` (choice targets/self, targets), `status` (choice stun/stagger/blind/cripple/vulnerable/bleed/freeze/emp/root/heal_block/silence, stun), `seconds` (number 0.5…30, 3)*, `level` (number 1…5, 1)* | - |
| `summon` | Summon: Spawns creatures at the point or at you | out | `entity` (entity, minecraft:wolf), `count` (number 1…8, 1)*, `at` (choice point/self, point) | `entity` (entity) |
| `telekinesis_grab` | Telekinesis grab: Grabs a target entity in front of you and holds it mid-air | out | `range` (number 2…32, 12)*, `distance` (number 2…12, 4.5)*, `duration` (number 10…400, 80)* | - |
| `telekinesis_throw` | Telekinesis throw: Launches the currently grabbed target forward with impact damage | out | `speed` (number 0.5…5, 2)*, `damage` (number 0…60, 8)* | - |
| `throw_return` | Throw & return: Throws a boomerang/shield projectile that ricochets between targets and returns | out | `range` (number 3…48, 16)*, `damage` (number 0…60, 8)*, `bounces` (number 1…8, 3)* | - |
| `beam_clash` | Beam clash: Fires a beam that can lock into a power struggle against opposing beams | out | `range` (number 4…64, 20)*, `power` (number 1…100, 10)*, `damage` (number 0…100, 14)* | - |
| `team_up` | Team-up attack: Combines energy with a nearby partner hero for a boosted AoE strike | out | `partner` (text)*, `radius` (number 4…32, 10)*, `damage` (number 0…120, 18)* | - | 
| `combo_step` | Combo step: Advances and returns the player's current melee combo step within the time window | pure | `max_steps` (number 2…6, 3)*, `window_ticks` (number 5…100, 30)* | `value` (number) |

## move

| node | name | outputs | parameters | data outputs |
|---|---|---|---|---|
| `dash` | Dash: Pushes you fast where you look | out | `speed` (number 0.1…6, 1.6)*, `up` (number -2…3, 0.1)* | - |
| `leap` | Leap: Jumps you forward and up | out | `power` (number 0.1…6, 1.2)*, `up` (number 0…4, 0.8)* | - |
| `flight` | Flight: Turns flying on or off | out | `mode` (choice toggle/on/off, toggle), `speed` (number 0.02…0.5, 0.08)* | - |
| `teleport` | Teleport: Teleports you to where you look | out | `range` (number 1…96, 16)* | - |
| `pull_self` | Pull to point: Pulls you towards where you look | out | `range` (number 1…96, 32)*, `speed` (number 0.1…6, 1.8)* | - |

## self

| node | name | outputs | parameters | data outputs |
|---|---|---|---|---|
| `heal` | Heal: Heals you | out | `amount` (number 0.5…200, 4)*, `entity` (target, self)* | - |
| `feed` | Feed: Fills your hunger | out | `food` (number 1…20, 4)* | - |
| `xp` | Give hero XP: Gives hero XP | out | `amount` (number 1…1000, 5)* | - |
| `native` | Built-in move: Runs a move written in Java by a mod | out | `action` (text) | - |
| `command` | Run command: Runs a server command. Needs permission on servers | out | `command` (text) | - |
| `get_food` | Food level: Read the selected player's food level from zero to twenty. | pure | `entity` (target, self)* | `value` (number) |
| `get_saturation` | Saturation: Read the selected player's food saturation. | pure | `entity` (target, self)* | `value` (number) |
| `get_xp_level` | Experience level: Read the player's vanilla experience level, not hero mastery. | pure | `entity` (target, self)* | `value` (number) |
| `set_food` | Set food level: Set food points and clamp saturation to the new food level. | out | `entity` (target, self)*, `food` (number 0…20, 20)* | - |
| `give_xp` | Give experience: Give vanilla experience points to the selected player. | out | `entity` (target, self)*, `amount` (number 0…1000, 5)* | - |
| `has_item_in_hand` | Holding item?: Check the chosen hand for the exact registered item. | pure | `entity` (target, self)*, `item` (text, minecraft:stick), `hand` (choice main/offhand/either, main) | `value` (bool) |
| `give_pack_item` | Give pack item: Gives a custom heropack item to the player | out | `entity` (target, self)*, `item` (text), `count` (number 1…64, 1)* | - |
| `give_item` | Give item: Gives any vanilla or modded item by id | out | `entity` (target, self)*, `item` (text, minecraft:apple), `count` (number 1…64, 1)* | - |
| `take_item` | Take item: Removes matching items from inventory | out | `entity` (target, self)*, `item` (text), `count` (number 1…64, 1)* | `removed` (number) |
| `equip_item` | Equip item: Equips a pack or vanilla item into a slot | out | `entity` (target, self)*, `item` (text), `slot` (choice head/chest/legs/feet/main/off, head) | - |
| `damage_item` | Damage item: Damages durability of an item in a slot | out | `entity` (target, self)*, `slot` (choice main/off/head/chest/legs/feet, main), `amount` (number 1…1000, 1)* | - |
| `get_item_in_slot` | Item in slot: Reads item id or pack item ref in a slot | pure | `entity` (target, self)*, `slot` (choice main/off/head/chest/legs/feet, main) | `value` (text) |
| `get_item_count` | Item count: Counts matching items in entity inventory | pure | `entity` (target, self)*, `item` (text) | `value` (number) |

## show

| node | name | outputs | parameters | data outputs |
|---|---|---|---|---|
| `animation` | Play animation: Plays one of the hero's animations | out | `animation` (animation), `entity` (target, self)* | - |
| `sound` | Play sound: Plays a sound | out | `sound` (sound, minecraft:entity.player.attack.strong), `volume` (number 0…4, 1)*, `pitch` (number 0.5…2, 1)* | - |
| `particles` | Particles: Shows particles | out | `particle` (particle, minecraft:crit), `at` (choice self/eyes/feet/point/targets, self), `count` (number 1…400, 12)*, `spread` (number 0…8, 0.4)*, `speed` (number 0…2, 0.05)* | - |
| `message` | Action bar text: Shows a short text on the action bar | out | `text` (text)*, `entity` (target, self)* | - |
| `shake` | Screen shake: Shakes the screen of players nearby | out | `strength` (number 0…3, 0.5)*, `radius` (number 1…64, 12)* | - |
| `play_sound` | Play sound at point: Play a positional sound at the nearby input point. | out | `at` (point, point)*, `sound` (sound, minecraft:entity.player.attack.strong), `volume` (number 0…4, 1)*, `pitch` (number 0.5…2, 1)* | - |
| `particle_burst` | Particle burst: Emit up to 256 particles at a nearby point with the selected spread and speed. | out | `particle` (particle, minecraft:crit), `count` (number 0…256, 24)*, `at` (point, point)*, `spread` (number 0…8, 0.4)*, `speed` (number 0…2, 0.05)* | - |
| `particle_line` | Particle line: Distribute up to 256 particles along a line between two nearby points. | out | `particle` (particle, minecraft:crit), `count` (number 0…256, 24)*, `from` (point, eyes)*, `to` (point, point)* | - |
| `particle_ring` | Particle ring: Draw a ring of particles around the selected axis. | out | `particle` (particle, minecraft:crit), `count` (number 0…256, 24)*, `at` (point, point)*, `radius` (number 0…64, 2)*, `axis` (choice y/x/z, y) | - |
| `particle_sphere` | Particle sphere: Spread particles across the surface of a sphere around the point. | out | `particle` (particle, minecraft:crit), `count` (number 0…256, 24)*, `at` (point, point)*, `radius` (number 0…64, 2)* | - |
| `play_fx` | Play pack effect: Play an effect from the pack at a point. | out | `fx` (text), `at` (point, self)*, `target` (point, point)*, `scale` (number 0.05…8, 1)*, `color` (text)* | - |
| `play_sfx` | Play custom SFX: Plays a pack sfx/*.json multi-layer sound event | out | `sfx` (text), `at` (point, self)*, `volume` (number 0…4, 1)*, `pitch` (number 0.25…4, 1)* | - |
| `stop_sfx` | Stop custom SFX: Stops a looping custom SFX sound | out | `sfx` (text), `entity` (target, self)* | - |
| `show_title` | Show title / text: Shows text in actionbar, chat, title, or subtitle | out | `entity` (target, self)*, `mode` (choice actionbar/chat/title/subtitle, actionbar), `text` (text)*, `fade_in` (number 0…200, 10)*, `stay` (number 1…600, 40)*, `fade_out` (number 0…200, 10)* | - |
| `camera_fx` | Camera FX: Smoothly animates client camera FOV zoom and roll | out | `zoom` (number -40…40, -10)*, `roll` (number -30…30, 0)*, `duration` (number 1…200, 14)*, `ease` (choice out/linear/in/in_out/overshoot/hold, out) | - |
| `screen_fx` | Screen overlay FX: Plays a timed full-screen visual overlay on the client | out | `mode` (choice vignette/speed_lines/scanlines/chromatic/radial_flash, vignette), `color` (text, FF2255)*, `alpha` (number 0.05…1, 0.55)*, `duration` (number 1…200, 16)*, `ease` (choice out/linear/in/in_out/overshoot/hold, out) | - | 
| `hitstop` | Impact hitstop: Sends a short impact hitstop and camera feel cue | out | `ticks` (number 1…10, 3)*, `strength` (number 0.1…2, 1)* | - |

## logic

| node | name | outputs | parameters | data outputs |
|---|---|---|---|---|
| `and` | And: True when both are true | pure | `a` (bool, false)*, `b` (bool, false)* | `value` (bool) |
| `or` | Or: True when at least one is true | pure | `a` (bool, false)*, `b` (bool, false)* | `value` (bool) |
| `not` | Not: Turns true into false and false into true | pure | `value` (bool, false)* | `value` (bool) |
| `xor` | Exclusive OR: True if exactly one input is true. | pure | `a` (bool, false)*, `b` (bool, false)* | `value` (bool) |
| `equals` | Equal values: Compare two values, including numeric text, points and ordered lists. | pure | `a` (any)*, `b` (any)* | `value` (bool) |
| `select` | Select value: When the condition is true return A; otherwise return B. | pure | `when` (bool, false)*, `a` (any)*, `b` (any)* | `value` (any) |
| `is_null` | Missing or empty: True for a missing value, empty text or empty list, but not for zero or false. | pure | `value` (any)* | `value` (bool) |
| `exists` | Entity exists: True if the entity is present and alive. | pure | `entity` (target, target)* | `value` (bool) |
| `condition` | Test JSON condition: Evaluate a heropack condition using the actor and current targets; no condition means true. | pure | - | `value` (bool) |

## math

| node | name | outputs | parameters | data outputs |
|---|---|---|---|---|
| `number` | Number: A fixed number | pure | `value` (number -1000000000…1000000000, 0)* | `value` (number) |
| `add` | Add: a + b | pure | `a` (number -1000000000…1000000000, 0)*, `b` (number -1000000000…1000000000, 0)* | `value` (number) |
| `subtract` | Subtract: a - b | pure | `a` (number -1000000000…1000000000, 0)*, `b` (number -1000000000…1000000000, 0)* | `value` (number) |
| `multiply` | Multiply: a × b | pure | `a` (number -1000000000…1000000000, 0)*, `b` (number -1000000000…1000000000, 0)* | `value` (number) |
| `divide` | Divide: a ÷ b (0 when b is 0) | pure | `a` (number -1000000000…1000000000, 0)*, `b` (number -1000000000…1000000000, 0)* | `value` (number) |
| `random` | Random number: A random number from min to max | pure | `min` (number -1000000000…1000000000, 0)*, `max` (number -1000000000…1000000000, 1)*, `whole` (bool, false)* | `value` (number) |
| `clamp` | Limit: Keeps the value between min and max | pure | `value` (number -1000000000…1000000000, 0)*, `min` (number -1000000000…1000000000, 0)*, `max` (number -1000000000…1000000000, 1)* | `value` (number) |
| `compare` | Compare: Compares two numbers | pure | `a` (number -1000000000…1000000000, 0)*, `op` (choice lt/le/gt/ge/eq/ne, lt), `b` (number -1000000000…1000000000, 0)* | `value` (bool) |
| `min` | Minimum: Return the smaller of A and B. | pure | `a` (number -1000000000…1000000000, 0)*, `b` (number -1000000000…1000000000, 0)* | `value` (number) |
| `max` | Maximum: Return the larger of A and B. | pure | `a` (number -1000000000…1000000000, 0)*, `b` (number -1000000000…1000000000, 0)* | `value` (number) |
| `abs` | Absolute value: Return the distance of the number from zero. | pure | `value` (number -1000000000…1000000000, 0)* | `value` (number) |
| `round` | Round: Round to the nearest integer; half steps round toward positive infinity. | pure | `value` (number -1000000000…1000000000, 0)* | `value` (number) |
| `floor` | Round down: Return the greatest integer not above the input. | pure | `value` (number -1000000000…1000000000, 0)* | `value` (number) |
| `ceil` | Round up: Return the least integer not below the input. | pure | `value` (number -1000000000…1000000000, 0)* | `value` (number) |
| `sign` | Sign: Return −1, 0 or 1 according to the sign of the number. | pure | `value` (number -1000000000…1000000000, 0)* | `value` (number) |
| `sqrt` | Square root: Return the square root, or zero for a negative input. | pure | `value` (number -1000000000…1000000000, 0)* | `value` (number) |
| `modulo` | Modulo: Return the remainder with the sign of B; zero if B is zero. | pure | `a` (number -1000000000…1000000000, 0)*, `b` (number -1000000000…1000000000, 0)* | `value` (number) |
| `power` | Power: Raise A to the power B; non-finite results give zero. | pure | `a` (number -1000000000…1000000000, 0)*, `b` (number -1000000000…1000000000, 0)* | `value` (number) |
| `sin` | Sine (degrees): Return the sine of an angle in degrees. | pure | `degrees` (number -1000000000…1000000000, 0)* | `value` (number) |
| `cos` | Cosine (degrees): Return the cosine of an angle in degrees. | pure | `degrees` (number -1000000000…1000000000, 0)* | `value` (number) |
| `lerp` | Linear interpolation: At T = 0 return A, at T = 1 return B; other values follow the same line. | pure | `a` (number -1000000000…1000000000, 0)*, `b` (number -1000000000…1000000000, 1)*, `t` (number -1000000000…1000000000, 0.5)* | `value` (number) |
| `map_range` | Map range: Map a value between two ranges; a zero-width input range returns the output start. | pure | `value` (number -1000000000…1000000000, 0)*, `from_min` (number -1000000000…1000000000, 0)*, `from_max` (number -1000000000…1000000000, 1)*, `to_min` (number -1000000000…1000000000, 0)*, `to_max` (number -1000000000…1000000000, 100)*, `clamp` (bool, true)* | `value` (number) |
| `random_int` | Random integer: Pick a whole number between the inclusive bounds; if none fits, round the lower bound up. | pure | `min` (number -1000000000…1000000000, 0)*, `max` (number -1000000000…1000000000, 10)* | `value` (number) |
| `point` | Make point: Build a world point from X, Y and Z coordinates. | pure | `x` (number -1000000000…1000000000, 0)*, `y` (number -1000000000…1000000000, 0)*, `z` (number -1000000000…1000000000, 0)* | `point` (point) |
| `point_x` | X coordinate: Read the X coordinate of a point. | pure | `point` (point, point)* | `value` (number) |
| `point_y` | Y coordinate: Read the Y coordinate of a point. | pure | `point` (point, point)* | `value` (number) |
| `point_z` | Z coordinate: Read the Z coordinate of a point. | pure | `point` (point, point)* | `value` (number) |
| `offset` | Offset point: Add X, Y and Z offsets to the input point. | pure | `point` (point, point)*, `x` (number -1000000000…1000000000, 0)*, `y` (number -1000000000…1000000000, 0)*, `z` (number -1000000000…1000000000, 0)* | `point` (point) |
| `distance` | Distance: Measure the straight-line distance between two points in blocks. | pure | `a` (point, self)*, `b` (point, target)* | `value` (number) |
| `direction` | Direction vector: Return a unit vector from start to end, or zero for coincident points. | pure | `from` (point, self)*, `to` (point, target)* | `point` (point) |
| `midpoint` | Midpoint: Return the point halfway between A and B. | pure | `a` (point, self)*, `b` (point, target)* | `point` (point) |
| `look_point` | Point along look: Start at the entity's eyes and move the given distance along its look direction. | pure | `entity` (target, self)*, `distance` (number 0…256, 5)* | `point` (point) |

## var

| node | name | outputs | parameters | data outputs |
|---|---|---|---|---|
| `set_var` | Set variable: Sets a variable to a value | out | `var` (text), `value` (any, 0)*, `scope` (choice hero/local/entity/world, hero), `type` (choice number/bool/text/point/entity, number), `entity` (target, self)* | - |
| `add_var` | Add to variable: Adds an amount to a variable (negative takes away) | out | `var` (text), `amount` (number -1000000…1000000, 1)*, `scope` (choice hero/local/entity/world, hero), `entity` (target, self)* | - |
| `get_var` | Get variable: Reads a variable | pure | `var` (text), `scope` (choice hero/local/entity/world, hero), `type` (choice number/bool/text/point/entity, number), `entity` (target, self)* | `value` (any) |
| `context` | Context: Gives me, the target, the attacker, the point or the target list | pure | `key` (choice self/target/source/point/targets, self) | `value` (any) |
| `event_value` | Event value: Reads a value the event gave, such as amount | pure | `key` (text, amount) | `value` (any) |
| `list_create` | Create list: Creates a generic list from up to 4 inputs | pure | `a` (any)*, `b` (any)*, `c` (any)*, `d` (any)* | `list` (list) |
| `list_add` | Add to list: Returns a copy of a list with an item appended | pure | `list` (list, none)*, `item` (any)* | `list` (list) |
| `list_contains` | List contains: Checks if a list contains a value | pure | `list` (list, none)*, `item` (any)* | `value` (bool) |

## entity

| node | name | outputs | parameters | data outputs |
|---|---|---|---|---|
| `list_size` | Entity count: Count entities among the first 1024 entries. | pure | `list` (list, targets)* | `value` (number) |
| `list_get` | Entity at index: Indices start at zero; −1 selects the last entity. Missing indices give no entity. | pure | `list` (list, targets)*, `index` (number -1024…1023, 0)* | `entity` (any) |
| `list_first` | First entity: Return the first entity or no entity if the list is empty. | pure | `list` (list, targets)* | `entity` (any) |
| `nearest` | Nearest entity: Select the entity closest to the reference point; ties use list order. | pure | `list` (list, targets)*, `from` (point, self)* | `entity` (entity) |
| `farthest` | Farthest entity: Select the entity farthest from the reference point; ties use list order. | pure | `list` (list, targets)*, `from` (point, self)* | `entity` (entity) |
| `filter_by_type` | Filter entities by type: Keep only entities of the selected group, preserving list order. | pure | `list` (list, targets)*, `filter` (choice all/players/enemies/animals, all) | `list` (list) |
| `exclude_self` | Exclude actor: Return the list without the acting entity; do not change the source list. | pure | `list` (list, targets)* | `list` (list) |
| `random_pick` | Random entity: Pick a random entity or no entity if the list is empty. | pure | `list` (list, targets)* | `entity` (any) |
| `get_health` | Health: Health of an entity | pure | `entity` (target, self)* | `value` (number) |
| `get_position` | Position: Where an entity stands | pure | `entity` (target, self)* | `value` (point) |
| `entities_in_radius` | Entities around: Living entities within the radius of a point, nearest first | pure | `center` (point, self)*, `radius` (number 0.5…64, 4)*, `include_self` (bool, false)*, `limit` (number 1…64, 16)* | `list` (list) |
| `set_targets` | Set targets: Makes a list the targets for the next nodes | out | `list` (list, targets)* | - |
| `get_max_health` | Maximum health: Read the selected living entity's health limit. | pure | `entity` (target, self)* | `value` (number) |
| `get_health_percent` | Health percentage: Read current health as a percentage of maximum health. | pure | `entity` (target, self)* | `value` (number) |
| `get_velocity` | Velocity: Read movement in blocks per tick along each axis. | pure | `entity` (target, self)* | `value` (point) |
| `get_eye_position` | Eye position: Read the world position of the selected entity's eyes. | pure | `entity` (target, self)* | `value` (point) |
| `get_look` | Look direction: Read the unit vector along the selected entity's gaze. | pure | `entity` (target, self)* | `value` (point) |
| `get_name` | Entity name: Read the selected entity's name as text. | pure | `entity` (target, self)* | `value` (text) |
| `get_type` | Entity type: Read the registry identifier of the selected entity type. | pure | `entity` (target, self)* | `value` (text) |
| `is_on_ground` | On ground?: Check whether the entity touches the ground. | pure | `entity` (target, self)* | `value` (bool) |
| `is_in_water` | In water?: Check whether the entity is in water. | pure | `entity` (target, self)* | `value` (bool) |
| `is_burning` | Burning?: Check whether the selected entity is on fire. | pure | `entity` (target, self)* | `value` (bool) |
| `is_sneaking` | Sneaking?: Check whether the selected entity is sneaking. | pure | `entity` (target, self)* | `value` (bool) |
| `is_sprinting` | Sprinting?: Check whether the selected entity is sprinting. | pure | `entity` (target, self)* | `value` (bool) |
| `is_player` | Player?: Test whether the selected entity is a player. | pure | `entity` (target, self)* | `value` (bool) |
| `is_hostile` | Hostile?: Test whether the selected entity is a hostile mob. | pure | `entity` (target, self)* | `value` (bool) |
| `is_mob` | Mob?: Test whether the selected entity is a mob. | pure | `entity` (target, self)* | `value` (bool) |
| `is_alive` | Alive?: Test whether the entity exists and is alive. | pure | `entity` (target, self)* | `value` (bool) |
| `get_armor` | Armor points: Read the living entity's total armor points. | pure | `entity` (target, self)* | `value` (number) |
| `distance_to` | Distance to entity: Measure the distance between two entities in blocks. | pure | `entity` (target, self)*, `other` (target, target)* | `value` (number) |
| `line_of_sight` | Line of sight?: Test whether the first living entity can see the second entity. | pure | `entity` (target, self)*, `other` (target, target)* | `value` (bool) |
| `has_status` | Has status?: Test the selected living entity for a core combat status. | pure | `entity` (target, self)*, `status` (choice stun/stagger/blind/cripple/vulnerable/bleed/freeze/emp/root/heal_block/silence, stun) | `value` (bool) |
| `damage` | Deal damage: Damage one living entity with the configured type and server cap. | out | `entity` (target, target)*, `amount` (number 0…200, 4)*, `damage_type` (text), `credit_attacker` (bool, true)* | - |
| `push` | Push entity: Add an impulse away from the caster, along their gaze or along a vector. | out | `entity` (target, target)*, `mode` (choice away/look/vector, away), `x` (number -8…8, 0)*, `y` (number -8…8, 0)*, `z` (number -8…8, 0)*, `power` (number -8…8, 1)*, `up` (number -8…8, 0.2)* | - |
| `pull_to` | Pull to point: Move the selected entity toward a nearby point at the given speed. | out | `entity` (target, target)*, `to` (point, self)*, `speed` (number 0…8, 1)* | - |
| `set_velocity` | Set velocity: Replace the entity's velocity; total speed is capped at eight blocks per tick. | out | `entity` (target, target)*, `x` (number -8…8, 0)*, `y` (number -8…8, 1)*, `z` (number -8…8, 0)* | - |
| `launch_up` | Launch upward: Add upward velocity to the selected entity. | out | `entity` (target, target)*, `up` (number 0…8, 1)* | - |
| `safe_teleport` | Safe teleport: Find safe footing in a loaded, collision-free space or follow the failure port. | out, fail | `entity` (target, target)*, `to` (point, point)*, `range` (number 0…64, 16)* | - |
| `set_on_fire` | Set on fire: Set the selected entity on fire for the specified duration. | out | `entity` (target, target)*, `seconds` (number 0…60, 4)* | - |
| `extinguish` | Extinguish: Remove fire from the selected entity. | out | `entity` (target, target)* | - |
| `apply_status` | Apply combat status: Apply a core combat status to one living entity. | out | `entity` (target, target)*, `status` (choice stun/stagger/blind/cripple/vulnerable/bleed/freeze/emp/root/heal_block/silence, stun), `seconds` (number 0.5…30, 3)*, `level` (number 1…5, 1)* | - |
| `remove_status` | Remove combat status: Clear the selected combat status without removing other statuses. | out | `entity` (target, target)*, `status` (choice stun/stagger/blind/cripple/vulnerable/bleed/freeze/emp/root/heal_block/silence, stun) | - |
| `raycast_entity` | Raycast entity: Casts a ray and returns the first hit entity and point | pure | `origin` (point, eyes)*, `direction` (point, point)*, `range` (number 0.5…64, 24)*, `exclude_self` (bool, true)* | `entity` (entity), `hit_point` (point), `hit` (bool) |
| `entities_in_cone` | Entities in cone: Finds all entities inside a 3D cone | pure | `origin` (point, eyes)*, `direction` (point, point)*, `range` (number 0.5…64, 12)*, `angle` (number 1…360, 60)*, `exclude_self` (bool, true)*, `limit` (number 1…64, 16)* | `list` (list) |
| `entities_on_line` | Entities on line: Finds all entities along a line segment | pure | `start` (point, eyes)*, `end` (point, point)*, `radius` (number 0.1…16, 1)*, `exclude_self` (bool, true)*, `limit` (number 1…64, 16)* | `list` (list) |
| `filter_entities` | Filter entities: Filters an entity list by type, status, or self | pure | `list` (list, targets)*, `filter_type` (choice all/players/enemies/animals/mobs, all), `entity_type` (text)*, `status` (choice any/stun/stagger/blind/cripple/vulnerable/bleed/freeze/emp/root/heal_block/silence, any), `exclude_self` (bool, false)* | `list` (list) |

## hero

| node | name | outputs | parameters | data outputs |
|---|---|---|---|---|
| `get_bar` | Bar value: How full a bar is | pure | `bar` (text) | `value` (number) |
| `set_cooldown` | Set move cooldown: Puts a move on cooldown; empty move means this move | out | `move` (text), `ticks` (number 0…12000, 40)* | - |
| `set_bar` | Set bar: Set a defined hero bar to an absolute value within its capacity. | out | `bar` (text), `amount` (number 0…100000, 10)* | - |
| `get_bar_max` | Bar capacity: Read the maximum value of the named hero bar. | pure | `bar` (text) | `value` (number) |
| `get_cooldown` | Remaining cooldown: Read remaining cooldown ticks; an empty move selects the current move. | pure | `move` (text) | `value` (number) |
| `reset_cooldown` | Reset cooldown: Clear the move's remaining cooldown immediately. | out | `move` (text) | - |
| `lock_moves` | Lock or unlock moves: Leave move blank to silence all moves for a duration. A named move stays locked until unlocked. | out | `move` (text), `locked` (bool, true)*, `entity` (target, self)*, `ticks` (number 1…600, 40)* | - |
| `trigger_move` | Trigger move: Try another press move once per run using normal costs and locks; chained triggers are rejected. | out, fail | `move` (text) | - |
| `get_level` | Hero level: Read the caster's hero mastery level. | pure | - | `value` (number) |
| `get_hero_id` | Hero ID: Read the active heropack hero ID or empty text when inactive. | pure | `entity` (target, self)* | `value` (text) |
| `is_hero_active` | Hero active?: Check for an active, non-dormant heropack hero. | pure | `entity` (target, self)* | `value` (bool) |
| `set_form` | Set form: Switches the hero to a form; empty goes back to automatic forms | out | `form` (text) | - |
| `get_form` | Current form: The id of the form the hero is in, empty for the base look | pure | - | `form` (text) |
| `has_armor_set` | Has armor set: Checks if entity wears a hero's armor set | pure | `entity` (target, self)*, `hero` (text) | `value` (bool) |
| `set_scale` | Set scale: Smoothly scales the hero (`0.15x–6.0x`) with optional reach and step scaling | out | `scale` (number 0.15…6, 1.5)*, `duration` (number 1…200, 12)*, `scale_reach` (bool, true)*, `scale_step` (bool, true)* | - |
| `reset_scale` | Reset scale: Smoothly returns the hero to normal 1.0x scale | out | `duration` (number 1…200, 10)* | - |
| `get_scale` | Current scale: Reads the hero's current scale multiplier | pure | - | `value` (number) |
| `wall_run` | Wall run: Propels the hero along an adjacent wall | out | `speed` (number 0.1…2.5, 0.7)*, `lift` (number -0.2…0.6, 0.06)* | - |
| `slide` | Slide: Performs a low momentum slide forward | out | `speed` (number 0.15…3, 1.15)* | - |
| `phase` | Phase: Phases through thin walls ahead up to the given distance | out | `distance` (number 1…12, 4)* | - |
| `flight_profile` | Flight profile: Applies a flight movement profile | out | `profile` (choice hover/jet/glide/rocket, hover), `speed` (number 0.1…3.2, 0.9)* | - |
| `grapple_swing` | Grapple swing: Anchors to a nearby point for pendulum swinging | out | `range` (number 6…64, 24)*, `boost` (number 0.2…3, 0.9)*, `duration` (number 15…200, 60)* | - |
| `has_accessory` | Has accessory: Checks if an accessory is equipped in the given slot | pure | `slot` (choice ring/amulet/belt/cape/wrist, ring) | `value` (bool) |
| `grant_origin` | Grant origin: Unlocks and activates a hero origin on the player | out | `hero` (text)* | - | 
| `revoke_origin` | Revoke origin: Revokes a hero origin from the player | out | `hero` (text)* | - | 
| `has_origin` | Has origin?: Checks whether the player has unlocked a hero origin | pure | `hero` (text)* | `value` (bool) | 
| `notice_create` | Create notice: Sends a new custom notice card to the player | out | `notice_id` (text, main)*, `title` (text)*, `notice_body` (text)*, `notice_icon` (text, i)*, `notice_sound` (text, off)*, `notice_bar` (text)*, `notice_life` (number 20…240, 70)*, `notice_value` (number 0…1000000, 0)*, `notice_goal` (number 0…1000000, 0)* | - | 
| `notice_update` | Update notice: Updates an existing notice card by id | out | `notice_id` (text, main)*, `title` (text)*, `notice_body` (text)*, `notice_icon` (text, i)*, `notice_sound` (text, off)*, `notice_bar` (text)*, `notice_life` (number 20…240, 70)*, `notice_value` (number 0…1000000, 0)*, `notice_goal` (number 0…1000000, 0)* | - | 
| `notice_close` | Close notice: Closes an active notice card by id | out | `notice_id` (text, main)*, `title` (text)*, `notice_body` (text)*, `notice_icon` (text, i)*, `notice_sound` (text, off)*, `notice_bar` (text)*, `notice_life` (number 20…240, 70)*, `notice_value` (number 0…1000000, 0)*, `notice_goal` (number 0…1000000, 0)* | - | 
| `start_quest` | Start quest: Starts a tracked quest for the player | out | `quest` (text)*, `title` (text)*, `goal` (number 1…1000000, 1)* | - | 
| `advance_quest` | Advance quest: Adds progress to a quest and grants optional XP/origin rewards on completion | out | `quest` (text)*, `amount` (number 1…1000000, 1)*, `reward_origin` (text)*, `reward_xp` (number 0…1000000, 0)* | - | 
| `quest_progress` | Quest progress: Reads the player's current progress on a quest | pure | `quest` (text)* | `value` (number) | 
| `quest_goal` | Quest goal: Reads the target goal of a quest | pure | `quest` (text)* | `value` (number) | 
| `quest_active` | Quest active?: Checks whether a quest is currently active and incomplete | pure | `quest` (text)* | `value` (bool) | 
| `quest_done` | Quest done?: Checks whether a quest has been completed | pure | `quest` (text)* | `value` (bool) | 
| `combo_advance` | Advance combo: Increments the player's combo counter within a tick window | out | `window` (number 5…200, 60)*, `max` (number 2…20, 4)* | - |
| `combo_count` | Combo count: Reads the player's current combo count | pure | - | `value` (number) |
| `combo_finisher_ready` | Finisher ready?: Checks if the player's combo finisher is ready | pure | - | `value` (bool) |
| `combo_reset` | Reset combo: Clears the player's active combo chain | out | - | - |
| `skill_rank` | Skill rank: Reads the player's current rank for a skill | pure | `skill` (text)* | `value` (number) |
| `spawn_boss` | Spawn boss: Summons a boss from this hero's Boss Designer list | out | `boss` (text)* | - |

## text

| node | name | outputs | parameters | data outputs |
|---|---|---|---|---|
| `translate` | Translate key: Look up a language key; return the key if no translation is available. | pure | `key` (text)* | `value` (text) |
| `to_text` | Number to text: Format a number with a fixed number of decimal places. | pure | `value` (number -1000000000…1000000000, 0)*, `decimals` (number 0…6, 0)* | `value` (text) |
| `length` | Text length: Count the UTF-16 units in the input text. | pure | `text` (text)* | `value` (number) |
| `contains` | Contains text: Test whether the text contains the search string, optionally ignoring case. | pure | `text` (text)*, `search` (text)*, `ignore_case` (bool, false)* | `value` (bool) |
| `uppercase` | Uppercase: Convert the text to uppercase without using a player locale. | pure | `text` (text)* | `value` (text) |
| `replace` | Replace text: Replace all literal matches; an empty search leaves the text unchanged. | pure | `text` (text)*, `find` (text)*, `with` (text)* | `value` (text) |
| `number_from_text` | Text to number: Read a finite number with a dot or comma decimal separator; otherwise use the fallback. | pure | `text` (text)*, `fallback` (number -1000000000…1000000000, 0)* | `value` (number) |
| `join` | Join text: a + separator + b | pure | `a` (text)*, `b` (text)*, `separator` (text)* | `value` (text) |
| `format` | Format text: Fills {a} {b} {c} {var:x} {bar:x} {health} {level} in the template | pure | `template` (text, {a})*, `a` (any)*, `b` (any)*, `c` (any)* | `value` (text) |

## world

| node | name | outputs | parameters | data outputs |
|---|---|---|---|---|
| `get_block` | Block at: The block id at a point | pure | `at` (point, point)* | `value` (text) |
| `set_block` | Place block: Places a block at a point (server setting allow_world_edit) | out | `at` (point, point)*, `block` (text, minecraft:stone) | - |
| `get_time` | Time of day: Read the dimension clock modulo 24000 ticks; zero if there is no clock. | pure | - | `value` (number) |
| `is_day` | Daylight?: Check whether the dimension is currently bright outside. | pure | - | `value` (bool) |
| `is_raining` | Raining?: Read the dimension's current rain state. | pure | - | `value` (bool) |
| `get_dimension` | Dimension ID: Read the caster's dimension identifier. | pure | - | `value` (text) |
| `get_biome` | Biome ID: Read the registered biome at a nearby loaded point. | pure | `at` (point, point)* | `value` (text) |
| `get_light` | Light level: Read the local light level at a nearby loaded block. | pure | `at` (point, point)* | `value` (number) |
| `raycast_block` | Raycast block: Cast along the entity's gaze and output the hit point and block ID, or follow miss. | out, miss | `entity` (target, self)*, `range` (number 0…64, 16)* | `point` (point), `block` (text) |
| `ground_below` | Ground below: Cast down from the point to find the nearest solid surface in range. | pure | `at` (point, feet)*, `range` (number 0…64, 16)* | `point` (point) |
| `break_block` | Break block: Break a nearby editable block, optionally dropping its items. | out | `at` (point, point)*, `drop_items` (bool, false)* | - |
| `place_block` | Place block: Place a registered block only into a replaceable nearby space. | out | `at` (point, point)*, `block` (text, minecraft:stone) | - |
| `spawn_entity` | Spawn vanilla entity: Spawn a summonable vanilla type at a safe point, up to eight per graph run. | out | `at` (point, point)*, `entity` (entity, minecraft:wolf), `count` (number 1…8, 1)* | `entity` (entity) |
| `debris_burst` | Debris burst: Launches real world blocks into the air and auto-regenerates them block-by-block | out | `radius` (number 1…6, 3.5)*, `power` (number 0.3…3, 1.2)*, `regen_ticks` (number 40…2400, 200)*, `quota` (number 1…128, 36)* | - | 
| `time_field` | Time field: Opens a zone that freezes projectiles and slows mobs | out | `radius` (number 4…32, 14)*, `duration` (number 20…400, 100)* | - |
| `combat_portal` | Combat portal: Opens a linked two-way portal ahead for instant traversal | out | `distance` (number 5…48, 16)*, `duration` (number 40…600, 160)* | - |
| `mirror_dimension` | Mirror dimension: Opens a localized pocket battle zone around the caster | out | `radius` (number 6…36, 18)*, `duration` (number 40…1200, 200)* | - |
| `break_blocks` | Break blocks (budgeted) | out | `radius` (number 1…8, 3)*, `quota` (number 1…128, 12)*, `regen_ticks` (number 40…2400, 200)* | - |

`*` marks inputs that take a data wire or an `=` expression (graph format 3). Pin types: `exec` #FFFFFF, `number` #4C8DF6, `bool` #2EC4B6, `text` #5BC85B, `entity` #F28C28, `point` #A66CFF, `list` #F2A65A, `any` #9AA0A6.
Limits per trigger: 1024 value reads, call depth 8, loops 256.

Events `on_start`, `on_tick` and `on_stop` drive toggle and hold moves; `on_use` and `on_release` drive press moves. Item events `on_item_use`, `on_item_attack`, `on_equip`, `on_unequip`, form event `on_form_change`, and signal `on_custom_event` / `emit_event` work across heroes and pack items. Combat nodes accept `damage_type` (built-in: `physical` `slash` `fire` `ice` `electric` `energy` `explosion` `poison` `sonic` `psychic` `magic` or `pack:id`).

## 2.0.0 additions (104 nodes)

The tables above list the 271 nodes of 1.9.0. Version 2.0.0 adds **104** more (node library total **375**; 2.0.1 adds `portal_place` and `portal_close_pair` for **377**; 2.0.2 adds 15 more for **392**; 2.0.3 adds 3 for **395**; 2.0.5 adds `custom_node` for **396**), extracted from `V191*Nodes.java` through `V240*Nodes.java`. `*` after a parameter marks a data-wire/expression input as before. Event nodes have no `out` port; their listed data outputs are event values.

### Part 1 — Power layer (20 nodes, V191)

| node | kind | purpose | parameters (default) | outputs / data |
|---|---|---|---|---|
| `shield` | action | Damage shield around the caster | `radius` 4 (1–32), `seconds` 8 (1–300), `absorb` 0 (0–10000), `types` "all", `allies` false, `follow` true | out |
| `absorb_energy` | action | Convert incoming typed damage to heal/bar up to a cap | `types` "all", `cap` 100 (1–10000), `seconds` 10 (1–300), `heal` 0 (0–2), `bar` "", `gain` 0 (0–10) | out |
| `zone` | action | Persistent aura applying damage, pack status and/or vanilla effect every 10 ticks | `radius` 5 (1–32), `seconds` 5 (1–120), `follow` true, `damage` 0 (0–50), `damage_type` "", `status` "", `status_seconds` 2, `effect` "", `effect_seconds` 5, `effect_level` 1, `targets` enemies/allies/all, `at` where the zone opens (self, target or the aimed point), `pull` 0 (0–4) drags targets to the center (2.1.0) | out |
| `sense` | action | Reveal nearby entities and mark them | `radius` 24 (2–96), `through_walls` true, `hostile_only` false, `mark` true, `mark_seconds` 5 (1–30) | out; `targets` list, `target` entity |
| `danger_sense` | action | Arm a dodge chance against the next hits | `seconds` 10 (1–120), `chance` 0.5 (0.05–1) | out |
| `summon_ally` | action | Spawn owned vanilla allies with AI and lifetime | `entity` "minecraft:wolf", `count` 1 (1–8), `radius` 3 (2–16), `ai` follow/guard/attack, `lifetime` 60 (5–600), `follow_distance` 6 (2–24) | out |
| `dismiss_allies` | action | Remove the caster's summoned allies | - | out |
| `second_wind` | action | Grant lethal-damage survival charges | `charges` 1 (1–3), `health` 6 (1–20) | out |
| `heal_area` | action | Heal and cleanse in a radius | `radius` 6 (1–24), `amount` 4 (0.5–200), `targets` all/allies/players, `cleanse` true | out |
| `telekinesis_field` | action | Hold up to N targets in the air | `radius` 8 (2–24), `max_targets` 4 (1–12), `seconds` 6 (1–20), `hold_distance` 4.5 (2–12) | out |
| `telekinesis_launch` | action | Launch held targets for typed damage | `speed` 2.5 (0.5–8), `damage` 10 (0–120), `damage_type` "" | out |
| `telekinesis_blocks` | action | Lift nearby blocks (budgeted, auto-regen) | `radius` 5 (2–12), `max_blocks` 6 (1–16), `regen_ticks` 200 (40–1200), `damage` 6 (0–40), `damage_type` ""; worldEdit | out |
| `carry_target` | action | Carry a target entity in front of the caster | `target` (target pin), `seconds` 10 (1–300), `distance` 2.5 (1–6), `up` 0.5 (0–4) | out |
| `launch_carried` | action | Throw the carried target | `speed` 2.5 (1–8), `damage` 8 (0–120), `damage_type` "" | out |
| `flight_aura` | action | Let nearby allies fly for a duration | `radius` 10 (2–24), `seconds` 10 (1–120), `speed` 0.08 (0.02–0.5) | out |
| `grapple` | action | Hook a surface/entity and pull | `range` 24 (6–64), `speed` 1.1 (0.2–3), `pull_self` true, `seconds` 5 (1–20) | out |
| `apply_pack_status` | action | Apply a pack-defined status | `status` "fear", `seconds` 3 (0.5–60), `level` 1 (1–10), `on` targets/self | out |
| `remove_pack_status` | action | Clear a pack-defined status | `status` "fear", `on` targets/self | out |
| `pack_status_level` | pure | Read a pack status level on an entity | `entity` target, `status` "fear" | `value` number |
| `projectile_advanced` | action | Configurable projectile (homing, pierce, ricochet, multishot, explode) | `speed` 2.0 (0.2–8), `gravity` 0.02 (0–0.3), `radius` 0.4, `life` 60 (5–400), `damage` 6 (0–200), `particle` flame, `damage_type` "", `homing` false, `turn` 0.25 (0–1), `pierce` 0, `ricochet` 0, `shots` 1 (1–8), `spread` 0 (0–90), `explode` 0 (0–8), `fire` false, `break_blocks` false | out |

### Part 2 — Entity and world layer (21 nodes, V192)

| node | kind | purpose | parameters (default) | outputs / data |
|---|---|---|---|---|
| `speedster` | action | Sprint speed boost, optional slow field and afterimage trail | `speed_mult` 3 (1–10), `seconds` 8 (1–120), `slow_radius` 0 (0–16), `slow_percent` 30 (0–90), `afterimage` true | out |
| `speed_field` | action | Slow enemies in a radius | `radius` 8 (1–24), `slow_percent` 40 (5–90), `seconds` 6 (1–120), `follow` true | out |
| `steal_speed` | action | Slow a target and speed up the caster | `target` "", `percent` 40 (5–90), `seconds` 6 (1–60) | out |
| `stretch_reach` | action | Extend interaction reach | `seconds` 8 (1–120), `reach_mult` 2 (1–8) | out |
| `stretch_grab` | action | Pull a target to the caster | `target` "", `range` 16 (2–48) | out |
| `spring_jump` | action | Springy jump along the look direction | `power` 1.5 (0.5–4), `up` 0.8 (0–2) | out |
| `mount` | action | Summon and ride a vanilla mount | `entity` "minecraft:horse", `speed_mult` 1.25 (0.5–3), `seconds` 60 (5–300) | out |
| `dismount` | action | Dismount and remove the mount | - | out |
| `decoy` | action | Spawn invulnerable decoys that pull aggro | `count` 1 (1–4), `seconds` 8 (1–30), `radius` 3 (1–8), `entity` "minecraft:zombie" | out |
| `decoy_clear` | action | Remove the caster's decoys | - | out |
| `charm` | action | Temporarily charm hostile mobs into allies | `radius` 8 (1–24), `max_targets` 4 (1–16), `seconds` 10 (1–120), `resist_chance` 0 (0–100) | out; `count` number |
| `charm_end` | action | Release charmed mobs | - | out |
| `time_stop` | action | Freeze mobs and optionally projectiles in a radius | `radius` 12 (2–32), `seconds` 5 (1–30), `freeze_projectiles` true | out |
| `chrono_field` | action | Percentage slow field with projectile freeze | `radius` 8 (2–24), `slow_percent` 50 (5–90), `seconds` 6 (1–60), `freeze_projectiles` true, `follow` true | out |
| `time_rewind` | action | Return to position/health from N seconds ago | `seconds` 2 (0.5–5) | out |
| `portal_mark` | action | Save the caster's position for a portal | - | out |
| `portal_open` | action | Open a two-way portal ahead of the caster | `distance` 12 (2–48), `radius` 1.5 (0.5–4), `seconds` 10 (1–120), `two_way` true | out |
| `portal_close` | action | Close the portal and clear the mark | - | out |
| `portal_place` | action | Portal 2.0: open portal A where you look, then portal B somewhere else; crossing the surface carries entities, velocity and view to the other side | `slot` auto/a/b, `distance` 24 (2–64), `width` 2 and `height` 3 (0.5–8), `shape` circle/oval/rect, `seconds` 0 (0–600, 0 = until closed), `two_way` true, `pass` all/allies/owner, `rim` sparks/glow/none, `see_through` true, `open_ticks` 14 (0–100), `color` #FF9A2E, plus the Looks fields | out |
| `portal_close_pair` | action | Close the caster's Portal 2.0 pair | - | out |
| `weather` | action | Change weather and restore it later | `mode` clear/rain/thunder, `seconds` 15 (1–120) | out |
| `surface` | action | Freeze water to ice or ignite air above solid ground | `kind` ice/fire, `radius` 6 (1–16), `max_blocks` 64 (1–256), `seconds` 20 (1–120), `revert` true; worldEdit | out |
| `plant_growth` | action | Grow vanilla plants on soil | `radius` 5 (1–16), `max_blocks` 32 (1–256); worldEdit | out |

### Final 2.0.0 — Mimicry, pack entities and structure templates (4 nodes, V210)

| node | kind | purpose | parameters (default) | outputs / data |
|---|---|---|---|---|
| `power_drain` | action | Typed damage target, self-heal, fill bar and optionally silence | `target` "", `damage` 6 (0–100), `damage_type` "", `heal` 3 (0–100), `bar` "", `gain` 10 (0–100), `silence_ticks` 0 (0–200) | out |
| `mimic_hero` | action | Temporarily copy another player's active hero | `target` "", `seconds` 10 (1–60) | out |
| `spawn_pack_entity` | action | Spawn a pack-defined entity/boss from `pack.json` `entities` | `entity` (pack:id), `count` 1 (1–8), `radius` 2 (1–8) | out; `entity` entity |
| `structure` | action | Build an inline pattern/palette wall | `pattern` "AAA/A.A/AAA" (max 9×9), `palette` "A=minecraft:stone", `distance` 3 (0–16), `rotation` 0/90/180/270, `seconds` 30 (1–300), `revert` true; worldEdit | out |

### V220 — Appendages, disguise and substance (5 nodes)

| node | kind | purpose | parameters (default) | outputs / data |
|---|---|---|---|---|
| `appendage_attack` | action | Strike with a configured appendage (cone/reach) | `appendage` "" (id), `range` 5 (1–16), `damage` 4 (0–50), `damage_type` "", `pull` 0 (0–1), `stun_ticks` 0 (0–100) | out |
| `disguise` | action | Disguise as a target (name copy, skin/prefix) | `target` "", `seconds` 10 (1–120), `copy_name` true | out |
| `end_disguise` | action | End the active disguise | - | out |
| `substance` | action | Become a fluid/body substance: damage immunity and pass-through flags | `immune_types` "", `projectile_pass` false, `fall_immune` false, `liquid` false, `seconds` 10 (1–300) | out |
| `end_substance` | action | End the active substance state | - | out |

### V230 — Quests, dialogue, weather, world and ally commands (20 nodes)

| node | kind | purpose | parameters (default) | outputs / data |
|---|---|---|---|---|
| `start_quest_spec` | action | Start a quest from an inline spec or registered quest id | `quest` "", `title` "", `spec` "" (JSON) | out |
| `advance_quest_typed` | action | Advance a typed objective and grant origin/XP rewards | `quest` "", `objective_type` "", `objective_target` "", `amount` 1, `reward_origin` "", `reward_xp` 0 | out |
| `fail_quest` | action | Fail a quest with a reason | `quest` "", `reason` "" | out |
| `complete_quest` | action | Mark a quest complete | `quest` "" | out |
| `quest_failed` | pure | Whether a quest failed | `quest` "" | `value` bool |
| `quest_remaining` | pure | Remaining quest time in ticks (0 if none) | `quest` "" | `value` number |
| `start_dialogue` | action | Open a dialogue tree (npc id or inline spec) | `npc` "", `spec` "" (JSON) | out |
| `dialogue_choice` | action | Pick a dialogue choice | `npc` "", `node` "", `index` 0 (0–3) | out |
| `on_dialogue_action` | event | A dialogue choice fired an action | - | `npc` text, `node` text, `choice` text, `action` text, `target` text, `amount` number, `text` text |
| `on_dialogue_end` | event | Dialogue closed | - | `npc`, `node`, `choice`, `reason` (text) |
| `on_quest_start` | event | Quest started | - | `quest` text, `title` text, `progress` number, `goal` number, `status` text |
| `on_quest_complete` | event | Quest completed | - | same as `on_quest_start` |
| `on_quest_failed` | event | Quest failed | - | same as `on_quest_start` + `reason` text |
| `lightning_strike` | action | Strike lightning at a target/point with typed damage | `target` "", `range` 24 (1–64), `damage` 5 (0–60), `fire` false, `count` 1 (1–4); worldEdit | out |
| `melt` | action | Melt snow/ice blocks with optional revert | `kind` all/snow/ice, `radius` 8 (1–16), `max_blocks` 64 (1–256), `seconds` 30 (1–120), `revert` true; worldEdit | out |
| `structure_file` | action | Place a `structures/<id>.json` template | `pack` "", `template` "", `distance` 3 (0–16), `rotation` 0/90/180/270, `mirror` false, `seconds` 30 (1–300), `revert` true; worldEdit | out |
| `ally_command` | action | Order summoned allies | `order` follow/guard/attack/hold/recall, `radius` 0 (0–32) | out; `count` number |
| `charm_mode` | action | Charm with behaviour mode and optional point | `mode` redirect/fear/attract/confuse, `radius` 8 (1–24), `max_targets` 4 (1–16), `seconds` 10 (1–120), `resist_chance` 0 (0–100), `point` self | out; `count` number |
| `decoy_variant` | action | Spawn decoy variants (explosive/illusion/trap) | `variant` base/explosive/illusion/trap, `count` 1 (1–4), `seconds` 8 (1–30), `radius` 3 (1–8), `entity` "minecraft:zombie", `copy_mode` name/owner/none | out; `spawned` number |
| `decoy_trigger` | action | Trigger the caster's trap decoys | - | out; `count` number |

### V240 — Movement, senses, disguise, combat, world, companions, weakness and duels (34 nodes)

| node | kind | purpose | parameters (default) | outputs / data |
|---|---|---|---|---|
| `web_swing_anchor` | action | Web-swing anchor with pendulum pull | `range` 24 (6–64), `pull` 1.0 (0–3), `seconds` 12 (1–30) | out |
| `web_swing_swap` | action | Swap swing anchor mid-swing | `range` 24, `pull` 1.0, `seconds` 12 | out |
| `web_swing_release` | action | Release swing with a boost | `boost` 0.45 (0–2) | out |
| `wall_crawl` | action | Wall/ceiling crawl | `seconds` 5 (0.5–30), `speed` 0.55 (0.1–2), `allow_ceiling` true | out |
| `aerial_dash` | action | Mid-air dash | `power` 2.2 (0.4–5) | out |
| `hover` | action | Hover in place | `seconds` 4 (0.5–30) | out |
| `lock_target` | pure | Find the best target in a look cone | `entity` self, `range` 24 (2–64), `cone` 35 (5–180) | `value` entity |
| `speedster_afterimage` | action | Afterimage trail effect | `seconds` 4 (0.5–30) | out |
| `vision_mode` | action | Thermal/x-ray/detective vision mode | `mode` thermal/xray/detective, `seconds` 15 (1–120), `radius` 24 (4–64), `mark` true | out |
| `stealth` | action | Stealth visibility/noise level | `seconds` 10 (1–120), `level` 0.5 (0–1) | out |
| `disguise_morph` | action | Disguise using a morph preset/skin | `target` "", `seconds` 10 (1–120), `copy_name` true, `morph` "", `skin` "" | out; `applied` bool |
| `possess_player` | action | Possess/move another player (allowed target) | `target` "", `seconds` 10 (1–60), `mode` walk/control, `speed` 1 (0.5–2) | out; `possessed` bool |
| `possess_end` | action | End possession | - | out; `released` bool |
| `perfect_dodge` | action | Timed dodge window with slow/counter bonus | `window_ticks` 8 (2–40), `slow_ticks` 20 (0–80), `counter_mult` 1.5 (1–5), `counter_ticks` 20 (5–80) | out |
| `parry` | action | Timed parry window with slow/counter bonus | `window_ticks` 8, `slow_ticks` 10, `counter_mult` 1.5, `counter_ticks` 20 | out |
| `quake` | action | Ground quake damage and block debris | `radius` 6 (2–12), `max_blocks` 24 (1–128), `damage` 10 (0–100), `damage_type` "", `knockup` 0.6 (0–2), `regen_ticks` 200 (40–2400); worldEdit | out |
| `construct` | action | Build an ice/fire/earth construct wall | `kind` ice/fire/earth, `distance` 4 (0–16), `length` 5 (1–12), `height` 3 (1–8), `seconds` 10 (1–120), `durable` true, `world_edit` true; worldEdit | out |
| `pocket_save` | action | Save a pocket arena at offset/radius | `distance` 0 (0–256), `height` 0 (-64–128), `radius` 8 (2–32) | out |
| `pocket_enter` | action | Enter the saved pocket arena | `ally_radius` 4 (0–16) | out |
| `pocket_exit` | action | Exit the pocket arena | `ally_radius` 4 (0–16) | out |
| `pocket_clear` | action | Clear the pocket, optionally return home | `return_home` true | out |
| `mount_attack` | action | Mount performs an area attack | `damage` 6 (1–30), `radius` 3 (1–8), `knockback` 0.6 (0–2) | out; `hits` number |
| `mount_boost` | action | Mount jump/boost with cooldown | `power` 1.2 (0.2–3), `lift` 0.5 (0–2), `cooldown` 2 (0.5–30) | out; `boosted` bool |
| `companion_summon` | action | Summon a persistent companion with revive | `entity` "minecraft:wolf", `name` "", `follow_distance` 6 (2–24), `revive_seconds` 5 (1–120) | out; `summoned` bool |
| `companion_command` | action | Order the companion | `order` follow/stay/attack/recall | out; `active` bool |
| `companion_dismiss` | action | Dismiss the companion | - | out; `dismissed` bool |
| `scan_target` | action | Scan a target's weaknesses for exploit bonus | `target` "", `range` 24 (1–64), `seconds` 30 (5–120) | out; `count` number, `types` text |
| `duel_challenge` | action | Challenge a player to a duel (wager/reward/teleport anchor) | `target` target pin, `seconds` 60 (5–600), `wager_xp` 0 (0–10000), `radius` 12 (0–64), `reward_item` "", `reward_count` 1, `teleport` false, `anchor` self | out, fail |
| `duel_accept` | action | Accept a pending duel | - | out, fail |
| `duel_decline` | action | Decline a pending duel | - | out, fail |
| `duel_cancel` | action | Cancel your duel | - | out, fail |
| `duel_active` | pure | Whether a duel is pending/countdown/active | `entity` self | `value` bool |
| `duel_phase` | pure | Current duel phase text | `entity` self | `value` text |
| `duel_remaining` | pure | Remaining duel ticks | `entity` self | `value` number |


### 2.0.2 — System events, before-hooks and pack-built world objects (15 nodes, V202)

| Node | Kind | What it does | Parameters | Outputs |
|---|---|---|---|---|
| `on_system` | event | A built-in system plays its start, running or end moment | `system` "" (empty or `*` = any, e.g. `shield`), `moment` any/open/loop/close | `system` text, `moment` text, `position` point |
| `on_system_before` | event | Runs just before a built-in system node starts; `cancel_event` stops it, `set_event_value` changes any of its values for that run | `system` "" | `system` text, `position` point, plus every parameter of that node |
| `instance_spawn` | action | Create a pack-built world object (turret, trap, totem, bubble) | `name` "", `at` self, `seconds` 10 (0–1800, 0 = until ended), `radius` 0 (0–32), `follow` none, `tick_every` 20 (1–200), `fx_*`/`sfx_*`/`look_color`/`look_scale` | out; `instance` number |
| `instance_end` | action | End one object, or every object with a name when `instance` is 0 | `instance` 0, `name` "" | out |
| `instance_move` | action | Move an object | `instance`, `at` | out |
| `instance_set` | action | Store a value on an object | `instance`, `key`, `value` | out |
| `instance_get` | pure | Read a stored value | `instance`, `key` | `value` any |
| `instance_position` | pure | Position of an object | `instance` | `value` point |
| `instance_alive` | pure | Whether an object still exists | `instance` | `value` bool |
| `instances_of` | pure | Your objects with a name | `name` | `list` list |
| `instance_count` | pure | How many objects with a name you have | `name` | `value` number |
| `on_instance_tick` | event | Every `tick_every` ticks of an object | `name` "" filter | `instance`, `name`, `position`, `age` |
| `on_instance_enter` | event | A living entity entered the object's radius | `name` "" filter | `instance`, `name`, `position`, `age`, `target` |
| `on_instance_exit` | event | A living entity left the object's radius | `name` "" filter | `instance`, `name`, `position`, `age`, `target` |
| `on_instance_end` | event | The object ended (lifetime, `instance_end`, follow target gone) | `name` "" filter | `instance`, `name`, `position`, `age` |

Limits: 64 objects per hero (the oldest ends first), 30 minutes per object; objects end when the owner dies, leaves or changes hero, and are not saved with the world. Node library total in 2.0.2: **392**.

### 2.0.3 — Tuning (3 nodes, V203)

| Node | Kind | What it does | Parameters | Outputs |
|---|---|---|---|---|
| `tuning_get` | pure | Current value of a tuning key for an entity | `key` (any of the 97 [tuning keys](Tuning.md)), `entity` self | `value` number |
| `tuning_set` | action | Override a tuning key on an entity; clamped to the key's range | `key`, `value`, `seconds` 0 (0–3600, 0 = until hero change or death), `entity` self | out |
| `tuning_reset` | action | Remove overrides; empty `key` removes all | `key` "", `entity` self | out |

Node library total in 2.0.3: **395**.

### 2.0.5 — Custom nodes (1 node, V205)

| Node | Kind | What it does | Parameters | Outputs |
|---|---|---|---|---|
| `custom_node` | action | Runs a [custom node](Custom-Nodes.md) from a pack's `nodes` folder; inputs not given use their defaults | `node` (id, or `pack:id`), any input by name, `a` `b` `c` `d` (fill the first four inputs), `target` target | out, `result` any |

### 2.2.0 — Defense, cancelling and cleanup (6 nodes)

| Node | Kind | What it does | Parameters | Outputs |
|---|---|---|---|---|
| `on_incoming` | event | A hit is coming, before any defense spends a charge | `priority` (-1000 to 1000, default 100) | out, `source`, `direct`, `direction`, `amount`, `damage_type`, `hit_kind`, `reflected` |
| `on_cancel` | event | A press ability was cut short | - | out, `reason` text |
| `reflect_damage` | action | Sends damage back to the attacker | `target`, `amount`, `percent`, `damage_type` | out, `fail` |
| `end_effects` | action | Ends the effects of this ability | `kind` | out, `count` number |
| `lose_target` | action | Mobs forget their target for a while | `list` or `radius`, `seconds`, `near` | out, `count` number |
| `refund_cost` | action | Gives back the cost that was paid | `clear_cooldown` | out, `fail` |

See [defense order](Combat-and-Status.md#defense-order-220) and [cancelling abilities](Moves-and-Graphs.md#cancelling-abilities-220). These nodes work on Java only.

Node library total in 2.0.7: **399** (2.0.5 had 396; 2.0.7 adds the three [weapon](Weapons.md) events).
