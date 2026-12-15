# Conditions

Back to [Home](README.md) · [Moves and Graphs](Moves-and-Graphs.md)


Used by `branch` (`params.condition`), a move's `requires` and while-active checks. Empty means always true.

The 2.0.0 source still has the same **79 condition leaves** (verified against `Condition.java` / `/mvhc docs`; no new tests were added in 2.0.0). Notes for 2.0.0 data: `status` also accepts pack-defined status ids (`fear` or `pack:fear`), `form` matches both `forms` and `morphs`, and `mastery_level` compares the core mastery-tree level for the referenced hero (`{"test":"mastery_level","hero":"pack:hero","op":">=","value":5}`).

- `{"all": [ ... ]}` every part is true (a plain list means the same)
- `{"any": [ ... ]}` at least one part is true
- `{"not": { ... }}` the part is false
- `"sneaking"` a flag test can be written as a bare string

Operators: `<` `<=` `>` `>=` `=` `!=` (default `>=`). Nesting is limited to 16.

| test | fields | example |
|---|---|---|
| `on_ground` | - | `"on_ground"` |
| `in_air` | - | `"in_air"` |
| `in_water` | - | `"in_water"` |
| `in_lava` | - | `"in_lava"` |
| `on_fire` | - | `"on_fire"` |
| `sneaking` | - | `"sneaking"` |
| `sprinting` | - | `"sprinting"` |
| `swimming` | - | `"swimming"` |
| `flying` | - | `"flying"` |
| `gliding` | - | `"gliding"` |
| `empty_hand` | - | `"empty_hand"` |
| `day` | - | `"day"` |
| `night` | - | `"night"` |
| `raining` | - | `"raining"` |
| `thundering` | - | `"thundering"` |
| `hit_something` | - | `"hit_something"` |
| `health` | op, value | `{"test":"health","op":"<","value":6}` |
| `health_percent` | op, value | `{"test":"health_percent","op":"<","value":6}` |
| `food` | op, value | `{"test":"food","op":"<","value":6}` |
| `level` | op, value | `{"test":"level","op":"<","value":6}` |
| `size` | op, value | `{"test":"size","op":"<","value":6}` |
| `armor` | op, value | `{"test":"armor","op":"<","value":6}` |
| `xp_level` | op, value | `{"test":"xp_level","op":"<","value":6}` |
| `health_below` | value | `{"test":"health_below","value":5}` |
| `health_above` | value | `{"test":"health_above","value":5}` |
| `level_at_least` | value | `{"test":"level_at_least","value":5}` |
| `bar` | bar, op, value | `{"test":"bar","bar":"energy","op":">=","value":20}` |
| `bar_percent` | bar, op, value | `{"test":"bar_percent","bar":"energy","op":">=","value":20}` |
| `var` | var, op, value | `{"test":"var","var":"rage","op":">","value":2}` |
| `holding` | item \| tag, hand (main/off/any) | `{"test":"holding","tag":"minecraft:swords"}` |
| `cooldown_ready` | ability | `{"test":"cooldown_ready","ability":"blast"}` |
| `active` | ability | `{"test":"active","ability":"blast"}` |
| `skill` | skill | `{"test":"skill","skill":"iron_body"}` |
| `chance` | value | `{"test":"chance","value":5}` |
| `status` | status (stun/stagger/blind/cripple/vulnerable/bleed/freeze/emp/root/heal_block/silence) | `{"test":"status","status":"stun"}` |
| `form` | form | `{"test":"form","form":"rage"}` |
| `climbing` | - | `"climbing"` |
| `riding` | - | `"riding"` |
| `sleeping` | - | `"sleeping"` |
| `underwater` | - | `"underwater"` |
| `using_item` | - | `"using_item"` |
| `blocking` | - | `"blocking"` |
| `invisible` | - | `"invisible"` |
| `in_powder_snow` | - | `"in_powder_snow"` |
| `sky_visible` | - | `"sky_visible"` |
| `rain_at_position` | - | `"rain_at_position"` |
| `creative` | - | `"creative"` |
| `spectator` | - | `"spectator"` |
| `airborne_ticks` | op, value | `{"test":"airborne_ticks","op":"<","value":6}` |
| `fall_speed` | op, value | `{"test":"fall_speed","op":"<","value":6}` |
| `horizontal_speed` | op, value | `{"test":"horizontal_speed","op":"<","value":6}` |
| `fall_distance` | op, value | `{"test":"fall_distance","op":"<","value":6}` |
| `glide_ticks` | op, value | `{"test":"glide_ticks","op":"<","value":6}` |
| `air_supply` | op, value | `{"test":"air_supply","op":"<","value":6}` |
| `frozen_ticks` | op, value | `{"test":"frozen_ticks","op":"<","value":6}` |
| `item_use_ticks` | op, value | `{"test":"item_use_ticks","op":"<","value":6}` |
| `absorption` | op, value | `{"test":"absorption","op":"<","value":6}` |
| `saturation` | op, value | `{"test":"saturation","op":"<","value":6}` |
| `light` | op, value | `{"test":"light","op":"<","value":6}` |
| `sky_light` | op, value | `{"test":"sky_light","op":"<","value":6}` |
| `block_light` | op, value | `{"test":"block_light","op":"<","value":6}` |
| `moon_phase` | op, value | `{"test":"moon_phase","op":"<","value":6}` |
| `recent_damage_taken` | op, value | `{"test":"recent_damage_taken","op":"<","value":6}` |
| `recent_damage_dealt` | op, value | `{"test":"recent_damage_dealt","op":"<","value":6}` |
| `nearby_hostile_count` | op, value | `{"test":"nearby_hostile_count","op":"<","value":6}` |
| `target_health` | op, value | `{"test":"target_health","op":"<","value":6}` |
| `hero_xp` | op, value | `{"test":"hero_xp","op":"<","value":6}` |
| `skill_points` | op, value | `{"test":"skill_points","op":"<","value":6}` |
| `biome` | - | `"biome"` |
| `dimension` | - | `"dimension"` |
| `key_held` | - | `"key_held"` |
| `height_range` | - | `"height_range"` |
| `world_time_range` | - | `"world_time_range"` |
| `armor_slot` | - | `"armor_slot"` |
| `item_count` | - | `"item_count"` |
| `var_compare` | - | `"var_compare"` |
| `cooldown_ticks` | - | `"cooldown_ticks"` |
| `mastery_level` | - | `"mastery_level"` |
| `marked_item` | mark, slot (any/head/chest/legs/feet/main/off) | `{"test":"marked_item","mark":"storm_suit","slot":"chest"}` |
