# Commands and Settings

Back to [Home](README.md)

## Commands

Commands marked **op** need operator rights. In singleplayer the world owner is an operator.

### Packs

| Command | What it does | |
|---|---|---|
| `/mvhc reload [heroes\|items\|animations\|models\|fx\|sfx\|recipes\|quests\|dialogues\|nodes\|powers\|sounds\|textures\|lang]` | Reloads every pack, or only one part | op |
| `/mvhc issues` | Lists every load problem with the file and the reason | op |
| `/mvhc list` | Lists the loaded packs and heroes | |
| `/mvhc docs` | Writes node, condition and field docs into `mvhc/_docs/` | op |
| `/mvhc starter` | Adds the six starter heroes as a normal pack (2.1.0) | op |
| `/mvhc example [archetype]` | Generates a starter example hero draft in your packs folder | op |
| `/mvhc pack info <pack>` | Shows a pack's seal state, author, license and origin | |
| `/mvhc pack verify <pack>` | Re-checks a sealed pack's files and signature | op |
| `/mvhc profile [start [seconds] [pack]\|stop\|report]` | **2.0.5:** records how much server time graphs use for up to 600 s and lists packs and the slowest hero powers (runs, steps, step-budget hits); see [Custom Nodes](Custom-Nodes.md#graph-profiling) | op |
| `/mvhc perf start\|stop\|reset\|report\|runtimes` | Measures hero graph time, HUD frame time, and MVHC network traffic; `runtimes` prints the `RuntimePerf` tick-scope stats (zones, shields, speedster, time_magic, portals, weathers, charms, decoys, pack_entities, appendages, disguise, combat_tempo and registered scopes) | op |
| `/mvhc policy unsealed\|block\|unblock ...` | Manages server rules for unsealed packs and blocked packs/nodes | op |
| `/mvhc policy pvp [block\|allow <move>]` | Lists moves that are off in PvP, or turns one off or on (2.1.0) | op |
| `/mvhc codex` | Opens the 3D Hero Codex (powers, stats, weaknesses and pack recipes) | |
| `/mvhc share export <pack:hero> [file]` | Exports one hero with its suit, recipes, records and assets as a signed `.mvhchero` file into `mvhc/_exports` | op |
| `/mvhc share import <file>` | Imports a `.mvhchero` file from `mvhc/_exports` as a new pack | op |
| `/mvhc export bedrock <pack> [path]` | Writes the whole pack as a Bedrock add-on. Without a path it goes to `.minecraft/mvhc/_exports/` | op |
| `/mvhc export mod <pack>` | Writes the pack as a mod `.jar` for Fabric, NeoForge and Forge (2.0.7) | op |
| `/mvhc packtest start\|stop\|status` | Records pack test baselines and checks the hero's `tests` list | |
| `/mvhc threat` | Shows your current Threat Director heat and band | |

### Heroes

| Command | What it does | |
|---|---|---|
| `/mvhc hero query <player>` | Shows a player's active hero | op |
| `/mvhc origin list <player>` | Lists a player's active and unlocked origins | op |
| `/mvhc origin grant\|revoke <player> <hero>` | Grants or revokes a hero origin on a player | op |
| `/mvhc limit status` | Shows per-hero world player limits and current counts | op |
| `/mvhc limit set <hero> <max>` / `reset <hero>` | Sets or resets the max concurrent players for a hero | op |
| `/mvhc limit global <max>` | Overrides all hero limits globally (`-1` disables all limits) | op |
| `/mvhc pedestal place <hero>` / `summon` | Places a 3D Hall of Armor Suit Pedestal or summons its suit | op |
| `/mvhc dummy` / `/mvhc dummy clear` | Spawns or clears a combat Test Dummy with live DPS metrics | op |
| `/mvhc accessory list\|equip\|unequip` | Lists, equips, or unequips hero accessories (`ring`, `amulet`, `belt`, `cape`, `wrist`) | |
| `/mvhc form <player> <form\|auto>` | Forces a form, or goes back to automatic forms | op |
| `/mvhc mob <targets> <id>\|clear` | Gives a hero to mobs | op |
| `/mvhc xp <amount>` | Gives hero XP | op |
| `/mvhc bar <player> <bar> get\|set <n>\|add <n>` | Reads or changes a bar | op |
| `/mvhc var <player> <var> get\|set <n>\|add <n>` | Reads or changes a variable | op |
| `/mvhc ability lock\|unlock <player> <move>` | Locks a move. The lock is saved; a locked active move switches off. | op |
| `/mvhc status <targets> <status> <seconds> [level]` | Applies a status | op |
| `/mvhc status <targets> clear [status]` | Clears statuses | op |
| `/mvhc passive list` / `/mvhc passive <name> on\|off` | Switches your own passives on or off | |
| `/mvhc mastery <player>` | Lists mastery level and points for a player's heroes | op |
| `/mvhc mastery <player> <hero> xp\|level\|points <n>` | Sets mastery values (`xp` grants XP, `level` sets level and awards points, `points` sets unspent points) | op |
| `/mvhc mastery <player> <hero> complete\|refund\|reset` | Completes current objectives, refunds spent nodes, or resets that hero's mastery | op |

### Items

| Command | What it does | |
|---|---|---|
| `/mvhc item list` | Lists pack items | |
| `/mvhc item give <player> <pack:item> [count]` | Gives a pack item | op |

### Config

| Command | What it does | |
|---|---|---|
| `/mvhc config get [key]` | Shows a setting | op |
| `/mvhc config set <key> <value>` | Changes a setting | op |
| `/mvhc config reload` | Reloads `config.json` | op |

## Bedrock add-on commands

The Bedrock port uses its own command namespace (`/mvhc:...`). From the 2.0.0 add-on source: `act`, `menu`, `skills`, `gear`, `heroskin`, `hero`, `xp`, `refresh`, `origin`, `quest`, `notice`, `codex`, `help`, `loadout`, `skillcode`, `dummy`, `packtest`, `accessibility`, `photo`, and since 1.1.0 `pvpmove`. The `accessibility` command (`reduce_motion` or `colorblind`, `on|off|toggle`) exists only on Bedrock; Java exposes these as client settings instead. See [Bedrock Parity](Bedrock-Parity.md).

## Server config (`.minecraft/mvhc/config.json`)

```json
{ "pvp_damage": 1, "move_damage_cap": 0, "status_duration": 1, "particle_range": 96, "free_select": true, "allow_commands": true, "gore": true, "allow_world_edit": true, "threat_director": false }
```

| Key | Range | Meaning |
|---|---|---|
| `pvp_damage` | 0–10 | Multiplier for damage from hero players to players |
| `move_damage_cap` | 0–10000 | Highest damage one move hit can deal; 0 means no cap |
| `status_duration` | 0–10 | Multiplier for status durations |
| `particle_range` | 8–512 | How far status particles are sent |
| `free_select` | true/false | When false, only operators can assign heroes |
| `allow_commands` | true/false | When false, the `command` node is skipped |
| `gore` | true/false | When false, dismemberment effects are off on the server |
| `allow_world_edit` | true/false | When false, world-edit graph nodes (for example `set_block`, `break_block`, `summon`) are skipped and explosions no longer break blocks |
| `threat_director` | true/false | Enables the Threat Director bands declared in hero `threat` data (default false) |

If the file is missing, it is written with the defaults. If it is broken, the file is left untouched, the defaults are used, and operators get a warning when they join. A single bad key falls back to its own default only. Version 2.0.0 adds no new `config.json` keys; the nine keys above are the full set (`allow_world_edit` also gates `structure`, `structure_file`, `quake`, `construct`, `surface`, `melt`, `lightning_strike` and `telekinesis_blocks`).

## Client settings

Open them from the **Settings** button on the Hero select screen. They are saved per player:

| Setting | Values |
|---|---|
| Gore | `full`, `low` or `off` |
| Combat marks | on/off (wounds, cuts, scorch marks) |
| Damage numbers | on/off (flying hit numbers; normal, critical, heavy, blocked) |
| Colour-blind friendly | on/off (pattern strips on status chips, safe colours in the skill tree) |
| Large text | on/off (bigger damage numbers) |
| Reduce motion | on/off (zeroes screen shake, screen flash and impact feel; turns off HUD smoothing and hit shake) |
| Screen effects | 0–100% (capped at 80%) |
| Screen shake | 0–100% (capped at 60%) |
| Impact feel | 0–100% |
| Particles | 0–100% |
| Sound effects | 0–100% |
| HUD scale | 0.5–2.0 |
| Notifications (`Home` → Settings) | Per-source mode (`normal`, `history only`, `muted`), reading time, reduced motion, notice volume |

### Looks, origins and scenes

| Command | What it does | |
|---|---|---|
| `/heroskin hero\|player` | Uses the hero's own look, or your skin with the suit on top | |
| `/heromask` | Puts the mask on or off | |
| `/mvhc origin mode [mode]` | Shows the origin mode; changing it needs op | |
| `/mvhc scene play <name> [targets]` | Plays a cutscene | op |
| `/mvhc scene stop <targets>` | Stops the cutscene those players are watching | op |
| `/mvhc scene preview <name> [tick]` | Previews a cutscene for you, from a given tick | op |
| `/mvhc scene record start\|key <curve>\|cut\|clear\|save <name>` | Records camera keys from where you stand and saves them as a scene | op |
| `/mvhc scene list` | Lists the scenes | |

Camera curves: `smooth`, `linear`, `in`, `out`, `wind_up`, `snap`, `overshoot`, `anticipate`, `settle`, `hold`.

## Keys

| Key | Action |
|---|---|
| R F C X V | Powers 1–5 |
| G (hold) | Radial Ability Wheel |
| B | Power list |
| [ | Switch power set |
| ] | Skill tree |
| \ | Hero select |
| F7 | HUD Designer |
| F8 | MVHC Studio |
| F9 | Photo Mode |
| Home | Notification Center |
| Mouse 4 (hold) | Guard: blocks attacks from the front; raising it just before a hit parries |
| Caps Lock | Lock on to a target |
| H | Aim while carrying something |
| Z | Reload a weapon |
| N | Switch the weapon's fire mode |
| M | Mask on or off, for heroes that have one |
| , | Switch between your own skin and the hero's look |
| . | Custom or vanilla movement animations |
| Up / Down | Speed gear up / down |

The **Direct powers** category also has 11 unbound keys, one for each power slot.

Change them in Options → Controls.

## Moves that are off in PvP

Run `/mvhc policy pvp block <move>`, or add move ids to `pvp_disabled_moves` in `.minecraft/mvhc/_config/policy.json` (`"blast"` for every hero, `"pack:hero/blast"` for one hero). Those moves do not hurt other players. The rule also covers what the move leaves behind: projectiles, damage zones, time fields and fire walls. When PvP is off on the server, zones and fire walls do not put harmful effects on other players either. On Bedrock use `/mvhc:pvpmove list|block|allow|clear [move]`; the world PvP rule applies there too.

If `policy.json` cannot be read, the last working rules stay active and the broken file is copied to `policy.json.bad` (2.1.1).
