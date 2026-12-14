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

The final damage is: type → resist/weak → `vulnerable` status → PvP and weakness-source multipliers → reaction → (hero players hitting players: PvP multiplier, server setting). Move damage can also be capped with `move_damage_cap`.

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
- The library in `Reactions.library()` holds eight ready presets. Copy them into your `pack.json`:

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
