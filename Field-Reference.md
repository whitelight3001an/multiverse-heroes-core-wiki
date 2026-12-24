# Field Reference

Compact list of every heropack field, generated from the mod. Back to [Home](README.md)


## pack.json

- `format`: 4 (older formats still load)
- `version`: "1.2.0"
- `requires`: [{"pack": "other_pack", "min_version": "1.0"}] a pack whose needs are missing is not loaded
- `mvhc_min`: "1.0.0" lowest core version
- `damage_types`: [{"id", "name", "parent", "color"}] at most 32; custom damage types (built-in: `physical` `slash` `fire` `ice` `electric` `energy` `explosion` `poison` `sonic` `psychic` `magic`)
- `reactions`: [{"id", "name", "status", "type", "damage_mult", "bonus_damage", "clear", "apply_status", "status_seconds", "status_level", "cooldown", "notify"}] at most 64; status + damage type reaction (1.9.0)
- `events`: [{"id", "name", "time", "biome", "biomes", "weight", "cooldown", "mob", "count", "radius", "health", "boss", "xp", "message"}] at most 32; weighted street events (1.9.0)
- `statuses`: [{"id", "name", "stack": "longest|strongest|add", "max_level", "max_ticks", "mobs", "damage_per_second", "speed", "jump", "attack", "damage_taken": {"type": mult}, "particle"}] at most 64; pack statuses (2.0.0)
- `custom_blocks`: list or id-keyed map, at most 256: {"id", "name", "family": "stone|metal|glass|wood|ore|light|altar|pedestal", "hardness", "light", "texture", "on_use_ability"} (2.0.0)
- `entities`: map or list of {"id", "base", "name", "health", "damage", "speed", "scale", "ai": "melee|ranged|flying|stationary|guard", "persistent", "boss", "model", "mount"} (2.0.0)
- `creative_tabs`: [{"id", "name", "icon_item", "icon_texture", "order", "layout"}] custom creative inventory tabs for pack items; `layout` is an ordered list of item ids (1.2.0+)
- `items/<id>.json`: custom wearable armor, weapons, gadgets, icons, creative_tabs, use_graph/equip_graph/attack_graph, `resist` {"type": 0-1} (top-level or under `armor`), `armor.camera_overlay`, and `accessory_slot` (`ring` `amulet` `belt` `cape` `wrist`; right-click equip/unequip, 1.9.0; typed resist 2.0.0)
- `recipes/<id>.json`: {"type": "crafting_shaped"|"crafting_shapeless", "pattern"/"ingredients", "key", "result", "count"} crafting recipes for pack items (1.9.0)
- `quests/<id>.json`: {"id", "title", "objectives": [{"id", "type", "target", "count"}], "time_limit_seconds"/"time_limit", "rewards": {"items", "xp", "bar", "bar_amount", "origin", "hero", "notice"}, "next"} (2.0.0)
- `dialogues/<id>.json`: {"id"/"npc", "speaker", "first_meet", "repeat", "random_greetings", "entry_rules": [{"node", "require_origin", "require_quest_active", "require_quest_done", "time"}], "typewriter": {"cps", "punctuation_ms", "skippable"}, "nodes": [{"id", "speaker", "text", "variants", "choices": [{"label", "next", "random_next", "grant_origin", "start_quest", "reward_xp", "require_*", "once"}], "branches", "actions"}]} (2.0.0)
- `structures/<id>.json`: {"name", "pattern"/"rows", "palette", "size", "offset"} max 9×9, 512 blocks per placement (2.0.0)
- `powers/<id>.json`: {"params": {"name": default}, "powers": [], "stats", "bars", "passives", ...} shared by any hero through `use`; see [Shared powers](Addons-and-Shared-Powers.md#shared-powers)
- `nodes/<id>.json`: {"name", "description", "inputs": {}, "graph"} your own node; see [Custom Nodes](Custom-Nodes.md)
- `sfx/<id>.json`: custom layered sound events with volume/pitch variance, loop and .ogg files

## Hero

- `extends`: "hero" or "pack:hero"; starts from another hero, your own fields win
- `use`: ["power", {"power": "pack:power", "with": {"setting": 3}}] adds shared powers
- `stats`: {"health", "armor", "damage", "no_fall_damage", "resist": {"fire": 0.5}, "weak": {"sonic": 1.5}, "weak_items": [], "weak_biomes": [], "weak_mult": 0.5, "penetration": 0.25, "resist_requires_armor": false} (weakness sources 1.9.0; penetration/resist_requires_armor 2.0.0)
- `appendages`: [{"id", "type": "tendril|arm|wing|hair|tail|branch|tentacle", "bone", "anchor", "segments", "length", "thickness", "color", "physics", "sway", "grab", "damage", "reach"}] at most 16 (2.0.0)
- `suit_up`, `suit_down`: {"style": "sweep|nano|plates|burn|glitch|flash|fade|none", "ticks", "ease", "color", "animation", "fx"} or false (2.1.0)
- `level_up`, `skill_unlock`, `mastery_up`: {"fx", "sfx", "animation", "color"} or false (2.1.0)
- `substance`: {"immune_types": [], "projectile_pass", "fall_immune", "liquid"} hero or form level (2.0.0)
- `morphs`: list or object of form-like presets merged with `forms` (2.0.0)
- `mastery_talents`: {"ability_id"|"*": [{"level", "cooldown_mult", "damage_mult", "cost_mult", "range_mult", "extra"}]} (2.0.0)
- `bars`: [{"id", "name", "max", "color", "regen", "delay", "start", "show"}] at most 8; regen per second, delay in seconds after spending
- `vars`: [{"id", "default", "min", "max", "persistent", "sync"}] at most 32
- `grant`: {"when": {"test":"marked_item","mark":"storm_suit"}, "priority": 0, "override": false} gives the hero while the condition holds and takes it back when it stops; a vanilla item gets a mark with `/give @s iron_chestplate[custom_data={mvhc:"storm_suit"}]`; a hero the player picked by hand is kept unless `override`
- `hud`: [{"type": "var|active|text|icon", "var", "ability", "text", "texture", "name", "color", "max", "style": "bar|number|pips", "when"}] at most 8; drawn under the hero bars; a var needs "sync": true
- `tags`: ["tech"] a tech hero loses its moves under emp
- `passives`: [{"id", "name", "description", "graph"}] at most 16; toggleable per player (`on_activate`, `on_deactivate`, `on_tick`, `on_hit`, `on_hurt`)
- `hud_layout`: template name or {"template", "clear_template", "replace_core", "elements": [{"type": "text|bar|powers|image|box", "anchor", "x", "y", "w", "h", "scale", "color", "back", "text", "value", "style", "texture", "fill_texture", "gap", "shadow", "when", "anim", "ghost", "hit", "ring"}]} (anim/ghost/hit/ring 1.9.0; `value`/`when` accept `var:name` and `bar:name`)
- `bosses`: [{"id", "name", "health", "color", "bar": {"style", "color", "back", "width", "height", "text_color", "frame", "fill", "marks"}, "phases": [{"at", "id", "title", "color", "damage", "message", "fx"}]}] at most 8 phases (1.8.0)
- `achievements`: [{"id", "name", "goal": {"type": "uses|level|skills|kills|synergies", "ability", "count", "value"}, "xp"}] (1.8.0)
- `synergies`: [{"id", "name", "skills": [], "ability", "cooldown_mult", "damage_mult", "unlock_abilities": []}] (1.8.0)
- `team_ups`: [{"id", "name", "with": [], "radius": 10, "cooldown_mult", "damage_mult", "unlock_abilities": [], "finisher": {"window", "duration", "cooldown", "damage_mult", "pose", "anim", "ability", "partner_ability", "event"}}] (1.8.0; finisher 2.0.0)
- `threat`: {"enabled", "per_damage", "decay", "bands": [{"at", "name", "count", "mobs": [], "counter"}]} at most 8 bands; needs `threat_director` in config.json (1.9.0)
- `tests`: [{"id", "dummy_damage_min", "dummy_damage_max", "dummy_hits_min", "dummy_hits_max", "bar", "bar_min", "bar_max", "var", "var_min", "var_max"}] at most 32 (1.9.0)

## Forms

- `forms`: [{"id", "name", "when", "priority", "appearance", "scale", "stats", "animations", "transition", "appendages", "substance"}] at most 16 (with `morphs`); the highest priority form whose `when` holds is shown, a form without `when` only comes from `set_form` or `/mvhc form`
- `transition`: {"ticks", "ease", "swap", "style", "animation", "fx"} `style` as in `suit_up` (2.1.0); ease: `linear` `in` `out` `in_out` `overshoot` `hold`; the hero default is `form_transition`
- `appearance.layers`: at most 32 {"id", "when", "models": [], "hide": [], "body": {}, "color", "opacity"} (2.0.0)
- `appearance.body`: {"bend", "face", "hair", "cape"} true/false or an object; a form changes single keys
  - `bend`: {"arms", "legs", "torso"}; `face`: {"layout": "calm|default|{...}", "expression", "look"}; `hair`: {"file": "pack:heads/x.json", "hide_with_helmet"}; `cape`: {"texture", "width", "length"}
  - expressions: `neutral` `determined` `angry` `effort` `pain` `surprised` `smile` `blow` `sad` `fury` `roar` `clench` `breath` `tired`
- model: `groups` [{"name", "parent", "pivot", "rot"}], cube `group`, `faces` {"north": {"uv": [u0,v0,u1,v1], "rotation"}}, `glow`, `emissive`, `idle_animation` (2.0.0)
- animation channels: `head` `body` `right_arm` `left_arm` `right_leg` `left_leg` `torso` `root` and model group names; key fields `rot` `pos` `scale` `bend` `ease` `curve` ([x1,y1,x2,y2], 1.9.0)

## Move

- `mode`: `press` `toggle` `hold`
- `input`: `key` `attack` `use` `jump` `sneak` (key = the power keys)
- `cost`: {"bar": "energy", "amount": 20}
- `requires`: a condition
- `while_active`: {"modifiers": [{"attribute", "amount", "operation"}], "immune": [], "slow_fall", "walk_on_fluids", "invisible", "glowing", "glide", "wall_climb", "hover", "phase", "flight": {"speed", "sprint", "start"}, "drain": {"bar", "per_second"}}

### while_active

- attribute: `speed` `jump` `damage` `attack_speed` `armor` `toughness` `health` `scale` `gravity` `step` `reach` `block_reach` `knockback_resistance` `safe_fall` `swim_speed` `oxygen` `mining_speed`
- operation: `add` `multiply_base` `multiply_total`
- immune: `fire` `fall` `drowning` `explosion` `freezing` `lightning` `projectile`
- flags: `slow_fall` `walk_on_fluids` `invisible` `glowing` `glide` `wall_climb` `hover` `phase` (2.0.0)
- flight: `true` or {"speed": 0.01–0.5, "sprint": 1–6.0, "start": true} lets the player fly while the move is on; sprint multiplies flying speed

A toggle or hold move switches off by itself when its bar runs dry, its requires turns false, the player dies or respawns, the hero changes or a suit is worn; every modifier is removed.
