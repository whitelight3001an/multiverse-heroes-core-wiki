# Tuning (2.0.3)

Every built-in system has numbers that decide how it feels: how fast a hover slows down, how strong web-swing gravity is, how much damage gets through a parry, how close allies follow. Since 2.0.3 a heropack can change **97** of them, per pack, per hero, or for a while from a graph.

## Where you set them

**For the whole pack:** add "tuning" to pack.json. It applies to every hero of the pack.

```json
{ "id": "mypack", "name": "My Pack", "format": 3, "version": "1.0.0",
  "tuning": { "grapple.swing_gravity": 0.09, "flight.hover_damp": 0.25 } }
```

**For one hero:** add "tuning" to the hero file. It wins over the pack value.

```json
{ "name": "Swinger", "tuning": { "grapple.swing_gravity": 0.04, "grapple.max_swing_speed": 7 } }
```

**For a while, from a graph:** the `tuning_set` node changes one key on an entity (default: you) for `seconds` seconds; `0` keeps it until the hero changes or the entity dies. `tuning_reset` removes overrides (empty key = all of them), and `tuning_get` reads the current value. Example: a power-up that doubles dash speed for 10 seconds.

## Which value wins

1. An override from `tuning_set`.
2. The hero file's "tuning".
3. The pack's pack.json "tuning".
4. The built-in default (the value before 2.0.3).

Every value is always clamped to the key's **Min..Max**, so a typo can not break physics or crash the server. An unknown key or a non-number value shows as a pack **warning**; the pack still loads.

Server-safety limits (how many shields/zones/objects one player can have, scan periods) are not tunable on purpose. Node parameters such as a shield's seconds were already set per node and stay there.

## All keys

"Bedrock: no" means the Bedrock add-on has no matching system yet, so the key is accepted but has no effect there.

| Key | What it changes | Default | Min | Max | Bedrock |
|---|---|---|---|---|---|
| `flight.hover_damp` | Flight: hover damping | 0.15 | 0 | 0.9 | yes |
| `flight.hover_lift` | Flight: hover lift | 0.06 | 0 | 0.5 | yes |
| `flight.hover_fall_factor` | Flight: hover fall factor | 0.25 | 0 | 1 | yes |
| `flight.dash_carry` | Flight: dash momentum carry | 0.35 | 0 | 1 | yes |
| `flight.dash_max_speed` | Flight: dash top speed | 6 | 1 | 10 | yes |
| `flight.dash_trail_seconds` | Flight: dash trail seconds | 2 | 0.5 | 30 | yes |
| `grapple.stop_distance` | Grapple: stop distance | 2.5 | 0.5 | 8 | yes |
| `grapple.swing_gravity` | Grapple: swing gravity | 0.06 | 0 | 0.5 | yes |
| `grapple.swing_tangent` | Grapple: swing steering | 0.05 | 0 | 0.3 | yes |
| `grapple.swing_pull_accel` | Grapple: swing rope pull | 0.04 | 0 | 0.3 | yes |
| `grapple.swing_reel` | Grapple: rope length change per tick while jump or sneak is held (2.0.7) | 0.3 | 0 | 1.5 | yes |
| `grapple.max_swing_speed` | Grapple: swing release top speed | 5 | 1 | 10 | yes |
| `speedster.afterimage_lifetime_ticks` | Speedster: afterimage lifetime | 12 | 1 | 100 | no |
| `speedster.afterimage_window_gap` | Speedster: afterimage spacing | 3 | 1 | 20 | yes |
| `speedster.multi_hit_max` | Speedster: most extra hits | 5 | 1 | 20 | no |
| `speedster.speed_hit_unit` | Speedster: speed per extra hit | 0.8 | 0.1 | 5 | no |
| `speedster.multi_hit_bonus` | Speedster: extra hit damage share | 0.35 | 0 | 2 | no |
| `speedster.vibration_ref_speed` | Speedster: vibration reference speed | 1.5 | 0.1 | 10 | no |
| `combat.dodge_incoming` | Combat: damage taken while dodging | 0 | 0 | 1 | yes |
| `combat.parry_incoming` | Combat: damage taken while parrying | 0.25 | 0 | 1 | yes |
| `combat.slow_amplifier` | Combat: attacker slow level | 3 | 0 | 10 | yes |
| `stretch.grab_distance` | Stretch: grab pull distance | 1.5 | 0.5 | 6 | yes |
| `stretch.near_distance` | Stretch: too-close distance | 1.5 | 0.5 | 6 | yes |
| `mounts.collision_speed_threshold` | Mounts: collision min speed | 0.25 | 0.05 | 2 | no |
| `mounts.collision_full_speed` | Mounts: full collision speed | 1 | 0.1 | 4 | no |
| `mounts.collision_min_damage` | Mounts: collision min damage | 2 | 0 | 40 | no |
| `mounts.collision_max_damage` | Mounts: collision max damage | 10 | 0 | 60 | no |
| `mounts.collision_radius` | Mounts: collision radius | 1.5 | 0.5 | 6 | no |
| `mounts.collision_cooldown_ticks` | Mounts: collision cooldown | 10 | 1 | 100 | no |
| `mounts.stamina_regen_per_second` | Mounts: stamina regen per second | 5 | 0 | 50 | yes |
| `mounts.boost_stamina_cost` | Mounts: boost stamina cost | 10 | 0 | 100 | yes |
| `mounts.attack_cooldown_ticks` | Mounts: attack cooldown | 8 | 1 | 100 | yes |
| `mounts.attack_speed_bonus` | Mounts: attack speed damage bonus | 2.5 | 0 | 10 | yes |
| `mounts.attack_knockback_speed_bonus` | Mounts: attack speed knockback bonus | 0.4 | 0 | 4 | yes |
| `mounts.attack_arc_cos` | Mounts: attack arc cosine | 0.5 | 0 | 1 | yes |
| `allies.guard_range` | Allies: guard range | 8 | 2 | 32 | yes |
| `allies.attack_range` | Allies: attack range | 16 | 2 | 48 | yes |
| `allies.hold_tolerance` | Allies: hold drift tolerance | 0.75 | 0.1 | 4 | yes |
| `allies.hold_speed` | Allies: hold return speed | 1 | 0.1 | 2.5 | yes |
| `companions.follow_speed` | Companions: follow speed | 1.2 | 0.2 | 3 | yes |
| `companions.attack_range` | Companions: attack range | 16 | 2 | 48 | yes |
| `companions.stay_tolerance` | Companions: stay drift tolerance | 0.75 | 0.1 | 4 | yes |
| `companions.stay_speed` | Companions: stay return speed | 1 | 0.1 | 2.5 | yes |
| `companions.recall_ring` | Companions: recall distance | 1.5 | 0.5 | 6 | yes |
| `companions.spawn_ring` | Companions: spawn distance | 1.2 | 0.5 | 6 | yes |
| `decoys.explosion_radius` | Decoys: explosion radius | 4.5 | 1 | 16 | yes |
| `decoys.explosion_damage` | Decoys: explosion damage | 10 | 0 | 100 | yes |
| `decoys.trap_range` | Decoys: trap trigger range | 3 | 0.5 | 16 | yes |
| `decoys.trap_radius` | Decoys: trap radius | 4.5 | 1 | 16 | yes |
| `decoys.trap_damage` | Decoys: trap damage | 4 | 0 | 100 | yes |
| `decoys.trap_ticks` | Decoys: trap slow duration | 80 | 0 | 1200 | yes |
| `decoys.trap_slow_amplifier` | Decoys: trap slow level | 2 | 0 | 10 | yes |
| `decoys.illusion_min_ticks` | Decoys: illusion min duration | 20 | 1 | 600 | yes |
| `decoys.illusion_max_ticks` | Decoys: illusion max duration | 60 | 1 | 1200 | yes |
| `decoys.illusion_speed_amplifier` | Decoys: illusion speed level | 1 | 0 | 10 | yes |
| `charms.redirect_range` | Charms: redirect range | 16 | 2 | 48 | yes |
| `charms.fear_distance` | Charms: flee distance | 8 | 2 | 32 | yes |
| `charms.fear_cower_range` | Charms: cower range | 2.5 | 0.5 | 8 | yes |
| `charms.fear_speed` | Charms: flee speed | 1.35 | 0.2 | 3 | yes |
| `charms.fear_cower_ticks` | Charms: cower slow duration | 20 | 1 | 200 | yes |
| `charms.fear_cower_amplifier` | Charms: cower slow level | 1 | 0 | 10 | yes |
| `charms.attract_stop_distance` | Charms: attract stop distance | 1.5 | 0.5 | 8 | yes |
| `charms.attract_speed` | Charms: attract speed | 1.2 | 0.2 | 3 | yes |
| `charms.confuse_range` | Charms: confuse range | 12 | 2 | 32 | yes |
| `stealth.hidden_threshold` | Stealth: hidden threshold | 0.35 | 0 | 1 | yes |
| `stealth.light_floor` | Stealth: light floor | 0.2 | 0 | 1 | yes |
| `stealth.sneak_mult` | Stealth: sneak multiplier | 0.6 | 0 | 2 | yes |
| `stealth.sprint_mult` | Stealth: sprint multiplier | 1.3 | 0 | 3 | yes |
| `stealth.noise_weight` | Stealth: noise weight | 0.5 | 0 | 2 | yes |
| `stealth.bonus_relief` | Stealth: bonus relief | 0.8 | 0 | 1 | yes |
| `stealth.detect_range` | Stealth: detect range | 24 | 4 | 64 | yes |
| `stealth.noise_ticks` | Stealth: noise memory | 100 | 1 | 400 | yes |
| `stealth.ai_loss_radius` | Stealth: target loss radius | 24 | 4 | 64 | no |
| `senses.vision_mark_seconds` | Senses: vision mark duration | 1.6 | 0.2 | 10 | yes |
| `portals.min_pair_distance` | Portals: min pair distance | 0.25 | 0.1 | 8 | yes |
| `weather.strike_spacing` | Weather: lightning spacing | 1 | 0.5 | 8 | yes |
| `weather.lightning_radius` | Weather: lightning radius | 3 | 0.5 | 12 | yes |
| `weather.lightning_height` | Weather: lightning height | 6 | 1 | 16 | yes |
| `weather.lightning_fire_seconds` | Weather: lightning ignite time | 8 | 0 | 60 | yes |
| `weather.lightning_fire_limit` | Weather: lightning fire blocks | 5 | 0 | 5 | yes |
| `weather.splash_wet_ticks` | Weather: splash wetness | 200 | 0 | 600 | no |
| `weather.water_wet_gain` | Weather: water wetness gain | 4 | 0 | 40 | no |
| `weather.rain_wet_gain` | Weather: rain wetness gain | 2 | 0 | 40 | no |
| `weather.evaporation_rate` | Weather: evaporation rate | 4 | 1 | 40 | no |
| `weather.wet_fire_multiplier` | Weather: wet fire damage multiplier | 0.65 | 0 | 1 | no |
| `constructs.fire_radius` | Constructs: fire radius | 0.45 | 0.1 | 3 | yes |
| `constructs.fire_ignite_seconds` | Constructs: fire ignite time | 3 | 0 | 30 | yes |
| `possession.base_step` | Possession: base step | 0.18 | 0.02 | 0.5 | yes |
| `possession.max_step` | Possession: max step | 0.35 | 0.05 | 0.7 | yes |
| `possession.slow_seconds` | Possession: slow duration | 2 | 0.5 | 10 | yes |
| `possession.slow_refresh_ticks` | Possession: slow refresh | 20 | 1 | 100 | yes |
| `time.edge_slow_factor` | Time: zone edge slow factor | 0.5 | 0 | 1 | no |
| `movement.crawl_wall_reach` | Movement: crawl wall reach | 1.35 | 0.5 | 4 | yes |
| `movement.crawl_ceiling_reach` | Movement: crawl ceiling reach | 1.8 | 0.5 | 4 | yes |
| `movement.crawl_surface_reach` | Movement: crawl surface reach | 1.6 | 0.5 | 4 | yes |
| `movement.crawl_stick` | Movement: crawl stick force | 0.12 | 0 | 0.5 | yes |
| `movement.crawl_lift` | Movement: crawl lift | 0.08 | 0 | 0.3 | yes |
| `projectiles.homing_range` | Projectiles: homing range | 16 | 2 | 32 | yes |
