# Combat and Status Effects

Back to [Home](README.md)

## Damage types

Built-in types: `physical`, `slash`, `fire`, `ice`, `electric`, `energy`, `explosion`, `poison`, `sonic`, `psychic`, `magic`.

You can add your own in `pack.json`, up to 32 per pack:

```json
"damage_types": [ { "id": "rime", "name": "Rime", "parent": "ice", "color": "A8DCFF" } ]
```

- Inside the pack the type is called `rime`. From other packs it is `frost_pack:rime`.
- A type inherits from its `parent`, up to 8 steps. A hero with no entry for `rime` uses its `ice` entry.

Combat nodes (`melee`, `slam`, `sweep`, `beam`, `cone`, `projectile`) take an optional `damage_type`:

```json
{ "id": "b", "type": "beam", "params": { "damage": 5, "damage_type": "rime" } }
```

Vanilla damage is sorted into types automatically:

| Vanilla damage | Type |
|---|---|
| fire and lava | `fire` |
| freezing | `ice` |
| lightning | `electric` |
| explosions | `explosion` |
| magic, thorns, dragon breath | `magic` |
| wither | `poison` |
| sonic boom | `sonic` |
| sword and axe hits | `slash` |
| falls, arrows, mobs | `physical` |

## Resistances and weaknesses

In the hero's `stats`:

```json
"resist": { "ice": 0.6, "rime": 1 },
"weak":   { "fire": 1.5 }
```

- `resist` is 0–1. Damage taken is multiplied by `1 − resist`.
- `weak` is a multiplier from 0 to 10.

The final damage is: type → resist/weak → `vulnerable` status → PvP and weakness-source multipliers → reaction → (hero players hitting players: PvP multiplier, server setting). Move damage can also be capped with `move_damage_cap`. In 2.0.0 the full `DamageFlow.modify` order is: type factor (typed resist/weak + penetration) → pack status damage-taken multiplier → vulnerable/PvP/weakness-source multipliers → hit-zone multiplier → perfect dodge/parry window (`CombatTempo.incoming`) → shields → absorb pools → reactions → counter-damage window (`CombatTempo.outgoing`) → blood/log → vanilla armor penetration.

### Typed armor, penetration and damage log (2.0.0)

- **Armor resist tables:** pack item JSON can declare `"resist": { "fire": 0.5 }` or `"armor": { "resist": { ... } }`. Worn armor pieces combine their per-type reductions (capped at 90%), and stack with the hero's `stats.resist` and temporary typed resist buffs.
- **`stats.penetration`** (0–1, default 0): an attacker's hits reduce the victim's typed resist by that fraction and partially pierce vanilla armor. It sums with skill/form `penetration` bonuses.
- **`stats.resist_requires_armor`** (boolean, default false): makes the hero's own `stats.resist` table apply only while armor is worn.
- **Damage log:** `DamageLog` keeps a per-entity ring of the last 32 typed hit entries with time, attacker, type, raw and final amounts; tests and debugging hooks read it through Java API.

### Shields and absorb pools (2.0.0)

- `shield` creates a damage shield (up to 8 per owner) around the caster with radius, duration, absorb capacity, damage-type filter (`all` or comma list / wildcards), ally coverage and follow flag. Shields intercept damage before absorb pools and reactions; remaining capacity and expiry are tracked per shield.
- `absorb_energy` intercepts incoming typed damage up to a cap, optionally converting absorbed damage into healing (`heal` per point, capped at max health) and into a hero bar (`bar` + `gain` per point). Absorbers run after shields; reactions then see whatever damage remains.

### Defense order (2.2.0)

A hit on a player enters a queue before any defense spends a charge. A higher `priority` answers first.

| Order | Step |
|---|---|
| above 0 | `on_incoming` nodes (default 100) and defenses added with `Defense.register` |
| 0 | the general guard of the core |
| below 0 | defenses placed behind the guard |
| then | parry, `shield`, `absorb_energy`, `on_before_hurt`, resistances and armor |

- `on_incoming` gives `source`, `direct`, `direction`, `amount`, `damage_type`, `hit_kind` (`melee`, `projectile`, `area`, `reflected`, `other`) and `reflected`. `cancel_event` stops the hit; `set_event_value` with `key` `amount` sets the remaining damage.
- `reflect_damage` sends `amount` × `percent` / 100 back to the attacker. Reflected damage cannot be reflected again.
- A hit the game would ignore anyway (hit cooldown, fire resistance) uses up no defense.
- A fully absorbed hit causes no red flash, knockback or hurt sound.
- Damage that bypasses invulnerability, such as `/kill`, does not enter the queue.

A counter and a barrier, in the hero's `passive` graph. The barrier stays a normal `shield` node and runs at the end of the queue:

```json
{
  "nodes": [
    {"id": "counter", "type": "on_incoming", "params": {"priority": 200}},
    {"id": "back", "type": "reflect_damage", "params": {"amount": 5}},
    {"id": "stop", "type": "cancel_event", "params": {}}
  ],
  "links": [
    {"from": "counter", "port": "out", "to": "back"},
    {"from": "back", "port": "out", "to": "stop"}
  ]
}
```

### Weakness sources (1.9.0)

Besides the damage-type `weak` table, a hero can be weakened by what they carry or where they stand:

```json
"stats": {
  "weak_items": [ "minecraft:iron_sword", "#minecraft:swords", "frost_pack:*" ],
  "weak_biomes": [ "minecraft:desert", "#minecraft:is_badlands" ],
  "weak_mult": 0.5
}
```

- `weak_items`: an item id, an `#item tag` or a namespace wildcard `ns:*`. Both hands and the whole inventory are checked.
- `weak_biomes`: a biome id or a `#biome tag` at the player's position.
- `weak_mult` (0.05–1, default 0.5): multiplier on all outgoing damage while exposed.
- Validation (`/mvhc issues`) rejects entries that are not ids or `#tags`, and values outside 0.05–1.

## Status effects

Statuses are not potions. They live on the server, are synced to clients and show as chips under the hero panel.

| Status | Effect | Max level / time | Stacking | Works on mobs |
|---|---|---|---|---|
| `stun` | No moving, jumping, moves or melee; active moves switch off | 1 / 5 s | longest | yes |
| `stagger` | Knockback; active and pending move steps are cancelled; moves locked | 1 / 1 s | longest | no |
| `blind` | White flash and ringing sound | 3 / 10 s | strongest | no |
| `cripple` | −15% speed per level | 4 / 30 s | strongest | yes |
| `vulnerable` | Damage taken × (1 + 0.15 × level) | 5 / 30 s | strongest | yes |
| `bleed` | 0.5 × level damage every second | 5 / 20 s | levels add up | yes |
| `freeze` | −12% speed per level, icy screen edge | 5 / 20 s | levels add up | yes |
| `emp` | Moves and melee locked for `tech` heroes | 1 / 20 s | longest | no |
| `root` | No flying (pack flight, survival flight, elytra) and no jumping | 1 / 10 s | longest | no |
| `heal_block` | No healing | 1 / 30 s | longest | no |
| `silence` | Moves locked, melee still allowed | 1 / 30 s | longest | no |

Speed losses add up to at most 90%. Statuses clear on death, respawn, logout, size change and server stop. Durations are multiplied by the server setting `status_duration`.

Apply a status with the `status` node:

```json
{ "id": "c", "type": "status", "params": { "on": "targets", "status": "freeze", "seconds": 3, "level": 2 } }
```

Test for one in a condition with `{ "test": "status", "status": "stun" }`. Operators can use `/mvhc status <targets> <status> <seconds> [level]` and `/mvhc status <targets> clear [status]`.

Packs can add up to 64 **pack statuses** in `pack.json` `statuses[]` (2.0.0): stack mode, max level/ticks, `damage_per_second`, speed/jump/attack multipliers, per-type `damage_taken`, `mobs` flag and particle. They apply and clear with `apply_pack_status`/`remove_pack_status`, are read with `pack_status_level` and the `status` condition, and use local ids (`fear`) or cross-pack ids (`pack:fear`). See [Heropack Structure](Heropack-Structure.md#pack-statuses-200) for fields.

## Reactions (1.9.0)

A pack can declare `reactions` in `pack.json` (up to 64). Each reaction watches for a status on the victim plus the incoming damage type and changes the hit:

```json
"reactions": [
  { "id": "shatter", "name": "Shatter", "status": "freeze", "type": "physical",
    "damage_mult": 1.5, "bonus_damage": 2, "clear": true,
    "apply_status": "stun", "status_seconds": 1.5, "status_level": 1, "cooldown": 20 }
]
```

| Field | Meaning |
|---|---|
| `id` | a–z, 0–9, `_`; unique in the pack. |
| `name` | Optional display name (defaults to the id). |
| `status` | The status the victim must have (`freeze`, `bleed`, ...). |
| `type` | Damage type that triggers it, or `*` / `any` for every type. Inherited types match their parent (an `ice` child matches `ice`). |
| `damage_mult` | Multiplier on the hit (0–10, default 1). |
| `bonus_damage` | Flat damage added after the multiplier (0–1000, default 0). |
| `clear` | `true` removes `status` from the victim. |
| `apply_status`, `status_seconds`, `status_level` | Status applied on top (0.5–60 s, level clamped to the status maximum). |
| `cooldown` | Ticks before the same reaction can fire again on the same victim (0–2400). |
| `notify` | Default `true`: sends a notice to the attacker. |

- The first matching reaction in pack order wins; one reaction per hit.
- When the attacker is a player, the graph event `on_reaction` fires with `reaction` (`pack:id`), `target` and `amount`.
- **Reaction chains (2.0.0):** alternating reaction ids on the same victim from the same caster within 100 ticks build a chain up to 5 links. Each extra link adds +15% reaction damage and +25% applied status duration (capped at 60 s); `Reactions.libraryAll()` holds **20** presets (the 8 legacy ones plus 12 new: `shatter_slash`, `cauterize`, `stun_crush`, `hex_blind`, `echo_break`, `cripple_smash`, `root_burst`, `mind_shatter`, `power_surge`, `stagger_cut`, `toxin_lock`, `ice_shard`). The first eight:

```json
"reactions": [
  { "id": "shatter", "status": "freeze", "type": "physical", "damage_mult": 1.5, "bonus_damage": 2, "clear": true, "apply_status": "stun", "status_seconds": 1.5, "cooldown": 20 },
  { "id": "steam_burst", "status": "freeze", "type": "fire", "bonus_damage": 1, "clear": true, "apply_status": "blind", "status_seconds": 3, "cooldown": 20 },
  { "id": "chain_shock", "status": "vulnerable", "type": "electric", "damage_mult": 1.25, "bonus_damage": 2, "apply_status": "stun", "status_seconds": 1, "cooldown": 20 },
  { "id": "sonic_stagger", "status": "bleed", "type": "sonic", "bonus_damage": 2, "clear": true, "apply_status": "stun", "status_seconds": 2, "cooldown": 30 },
  { "id": "magma_bind", "status": "root", "type": "fire", "damage_mult": 1.25, "bonus_damage": 3, "cooldown": 30 },
  { "id": "cryo_crack", "status": "freeze", "type": "explosion", "damage_mult": 1.75, "clear": true, "apply_status": "stagger", "status_seconds": 2, "cooldown": 40 },
  { "id": "overload", "status": "emp", "type": "electric", "bonus_damage": 3, "apply_status": "stun", "status_seconds": 1, "cooldown": 30 },
  { "id": "blood_chill", "status": "bleed", "type": "ice", "apply_status": "cripple", "status_seconds": 4, "cooldown": 30 }
]
```

## Zones and senses (2.0.0)

- **Pulling zones (2.1.0):** `pull` on the `zone` node drags targets to its center. Knockback resistance weakens it.
- **Zones:** the `zone` node creates an aura (`Zones`) that ticks every 10 ticks for its duration, optionally following the caster, affecting enemies, allies or everyone. Each pulse can deal typed damage, apply a pack-defined status, and/or apply a vanilla potion effect.
- **Senses:** `sense` scans a radius (optionally through walls, hostile-only), marks revealed entities with glowing for `mark_seconds` and returns them as `targets`/`target`. `danger_sense` arms a chance to dodge the next incoming hits.
- **Weakness exploit:** `scan_target` inspects a target for weaknesses and remembers the discovered damage types for 30 s (5–120 s). Subsequent hits of a discovered type deal a bonus (via `Weakness.exploitBonus`) until the scan expires; `types` returns a comma list and `count` how many were found.

## Hit zones and combat feel (2.0.0)

- **Hit zones:** melee and projectile hits are matched against the victim's hitbox: `HEAD` ×1.6, `TORSO` ×1.0, `ARM` ×0.8, `LEG` ×0.75. Cutting attackers can mark a hit as cutting for gore effects. (`HitZones`, D01.)
- **Combat tempo:** heavy hits drive `hitstop` frames, camera kick and damage-number integration (`CombatTempo`). The graph `hitstop` node controls ticks/strength.
- **Perfect dodge and parry:** `perfect_dodge` and `parry` open a short timing window (`window_ticks` 8, `slow_ticks` 20/10, `counter_mult` 1.5, `counter_ticks` 20). A hit inside the window triggers slow-time on the attacker (Slowness), a HUD notice/screen effect and a counter-damage bonus window: a perfect dodge negates the hit (×0 damage), while a parry reduces it to ×0.25. The next outgoing hit within `counter_ticks` is multiplied by `counter_mult`.
- **Quake:** `quake` (M11) shakes the ground in a radius for typed damage and knock-up, converting up to `max_blocks` blocks into debris with a `regen_ticks` restore queue; it respects `allow_world_edit`.
- **Constructs:** `construct` builds an ice, fire or earth wall (length/height/seconds) with durability and optional world-edit gating; fire constructs ignite/burn nearby non-owner entities, earth blocks are sturdier.
- **Gore / blood 2.0 (D05):** `BloodFlow` adds surface flow direction, dripping intervals, puddle radius/decay and damage-type-based colours (plus puddle caps and cleanup); the server `gore` setting still gates dismemberment.
- **Suit durability 2.0 (D03):** pack armor with `durability > 0` and `unbreakable: false` wears by `ceil(damage × 0.25 × (1 - min(0.6, toughness × 0.04)))` per hit. A piece that reaches its max damage breaks with sound, particles, a notice and a `SuitDurability.BROKEN` listener callback. `SuitDurability.repair/repairAll` are exposed on the Java API; the server durability system does not expose a repair command in 2.0.0.
- **Burn stages (D04):** suit pieces track scorch (25%), char (60%) and ignite (100% for burn-weak materials) progress with idle cooling back to normal; `BurnStages` drives the client overlay.
- **Boss AI 2.0 (M17):** boss definitions under `bosses[]` can declare `phases` with enrage thresholds (`enrage`/`enrage_at`, `enrage_damage`, `enrage_speed`), telegraphed `attacks` (`windup`/`telegraph`, `cooldown`, `radius`, `damage`, `phase`, statuses/effects, `fx`, `strike_fx`, particle/sound), `hazards` (zone/lightning/particles with `every`, `warning`, `duration`, `interval`, target arena/player/boss, damage/status) and `loot` (`items` with `min`/`max`/`chance`, plus `xp`). `BossEncounter` ticks attacks/hazards and drops loot on death.

## Mounts, companions and weather (2.0.0)

- **Mounts:** `mount` spawns a rideable vanilla base (default horse) with owner tags and speed multiplier; `dismount` removes it, and mounts are cleaned up after their lifetime or when the owner leaves. `mount_attack` performs a radius attack while mounted (hits return count); `mount_boost` gives a jump/boost with its own cooldown.
- **Companions:** `companion_summon` creates a persistent named companion that follows at `follow_distance` and revives after `revive_seconds` when killed; `companion_command` accepts `follow`, `stay`, `attack` or `recall`; `companion_dismiss` removes it.
- **Allies vs companions:** `summon_ally` spawns short-lived AI-tagged allies (`follow`/`guard`/`attack`, `lifetime`); `ally_command` issues orders (`follow`, `guard`, `attack`, `hold`, `recall`) with an optional search radius.
- **Weather interactions:** rain makes entities `wet` (`Weathers.wet`), which lowers fire resistance; `melt` removes snow/ice with optional revert; `lightning_strike` calls down 1–4 typed (`electric`) lightning strikes at a target/point with optional fire and `allow_world_edit` checks.
- **Arena duels:** `duel_challenge`/`duel_accept`/`duel_decline`/`duel_cancel` manage a challenged duel with optional XP wager, reward item/count, radius and teleport anchor; `duel_active`, `duel_phase` and `duel_remaining` report state.

## Threat Director (1.9.0)

An optional, data-driven answer to hero power. It is off by default; enable it in `config.json` with `"threat_director": true`.

```json
"threat": {
  "enabled": true, "per_damage": 1.0, "decay": 0.05,
  "bands": [
    { "at": 20, "name": "First Response", "count": 2, "mobs": [ "minecraft:zombie", "minecraft:skeleton" ], "counter": "sonic" },
    { "at": 50, "count": 4, "mobs": [ "minecraft:pillager" ] }
  ]
}
```

- Every point of damage the hero deals adds `min(100, amount) × per_damage` attention (default 1).
- Crossing a band's `at` value spawns its team 8–14 blocks around the hero: `count` mobs (1–16, default = number of mobs, cycled) from `mobs`, persistent, tagged `mvhc_threat` and `mvhc_counter=<type>`.
- `counter` is the damage type their hits are treated as (resolved like any damage type). Empty means the hero's highest `stats.weak` type. Their hits are typed through the damage-kind hook, so normal resist/weak applies.
- Attention decays by `decay` every second (default 0.05); a band steps back down when heat falls below half of its threshold.
- Up to 8 bands. `/mvhc threat` shows the current heat and band. The `on_threat` graph event fires with `band`, `count` and `type`.

## Heroes on mobs

`/mvhc mob <targets> <hero>|clear` gives a hero to the selected mobs, or removes it.

## Elements and the world

Since 2.1.0 beams, projectiles, cones, melee moves and weapon shots react with the first block they hit, by damage type:

| Type | Reaction |
|---|---|
| `fire` | Lights candles and campfires, primes TNT, melts ice and snow |
| `ice` | Puts out fire, campfires and candles, turns water into ice for a while |
| `electric` | Charges lightning rods, toggles copper bulbs, primes TNT |
| `sonic` | Rings bells |

Custom damage types use the element of their `parent`. Sculk sensors hear every hit. Set the [tuning](Tuning.md) key `elements.touch` to 0 to turn this off; `elements.freeze_radius` sets how much water freezes.

Blocks change only where the player may change them: `allow_world_edit`, adventure mode, spawn protection and claim mods all apply. Bedrock has only the `allow_world_edit` switch.
