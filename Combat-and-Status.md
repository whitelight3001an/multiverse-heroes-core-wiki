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

The final damage is: type → resist/weak → `vulnerable` status → the PvP multiplier (server setting, hero players hitting players only). Move damage can also be capped with `move_damage_cap`.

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

## Heroes on mobs

`/mvhc mob <targets> <hero>|clear` gives a hero to the selected mobs, or removes it.
