# Developer API

Back to [Home](README.md)

Other Fabric mods can add to the core from Java. Add `multiverseheroes-core` as a dependency, mod id `mvhc`. Everything below is server-side and lives in `mvhc.api.HeroApi` unless another class is named.

`HeroApi` and `HeroEvents` stay compatible between versions (see [What stays the same between versions](Addons-and-Shared-Powers.md#what-stays-the-same-between-versions)).

## Reading hero state

```java
String hero = HeroApi.heroOf(entity);
JsonObject def = HeroApi.defOf(entity);
double chi = HeroApi.bar(player, "chi");
double charge = HeroApi.var(player, "charge");
boolean on = HeroApi.active(player, "storm_form");
```

- `heroOf` returns the full id, such as `mvhc_example:storm_monk`, or an empty string.
- `defOf` returns the hero JSON.

## Native actions

Native actions let a pack call Java code through the `native` node:

```java
HeroApi.registerAction(ActionDescriptor.of(
    "mymod:ground_pound",
    ctx -> { ServerPlayer p = ctx.player(); },
    Component.literal("Ground Pound"),
    Component.literal("Slams the ground"),
    "combat",
    "impact"));
```

The shorter form is `HeroApi.nativeAction(id, (player, pressed) -> { ... })`. `HeroApi.actionIds()` and `HeroApi.actions()` list what is registered. Registered actions also appear in the Studio's node search.

## Events

```java
HeroApi.onMoveUsed((player, hero, move) -> { });
HeroApi.onMoveToggled((player, hero, move, on, reason) -> { });
HeroApi.onHeroChanged((player, from, to) -> { });
HeroApi.onBarChanged((player, hero, bar, from, to) -> { });
```

- `onMoveToggled` gives a `reason`: `start`, `toggle`, `release`, `ended`, `locked`, `death`, `respawn`, `hero` or `disconnect`.
- `onBarChanged` fires on spend, gain and commands. It does not fire on per-second regen or drain.
- If a listener throws, the error is caught and logged.

## Built-in packs

A mod can ship heroes as a built-in pack that is not on disk:

```java
HeroApi.builtinPack("mymod", "My Mod Heroes", () -> content);
```

## Damage hooks (`mvhc.combat`)

| Hook | What it does |
|---|---|
| `DamageKinds.define(id, parent, color, name)` | Adds a damage type from Java. |
| `DamageFlow.KINDS` | Gives a vanilla damage source a type. Return `null` to keep the default. |
| `DamageFlow.PROFILES` | Gives an entity resist/weak values (`DamageMath.Profile`). |
| `DamageFlow.HITS` | Listens to typed hits. |
| `DamageFlow.hurt(target, source, amount, type)` | Deals typed damage. |
| `mvhc.combat.Reactions.library()` | The eight preset reaction JSON objects (`List<JsonObject>`). |
| `mvhc.runtime.WorldRegen.PROTECT` | List of `WorldRegen.Protector` callbacks: return `true` to keep `debris_burst` / `break_blocks` from removing a block (claim hooks). |

## Status hooks (`mvhc.status`)

| Hook | What it does |
|---|---|
| `Statuses.TECH` | Marks an entity as tech, so `emp` affects it. |
| `Statuses.INTERRUPTS` | Called when a move lock starts, so your own channelled powers can stop. |

## Passives for Java heroes (`mvhc.passive`)

| Hook | What it does |
|---|---|
| `Passives.register(hero, id, name, description)` | Lists a passive so players can switch it off. |
| `Passives.enabled(player, hero, id)` | Checks whether the player has it on. |

## 2.0.0 runtime APIs

Server-side helpers added in 2.0.0; all are plain static entry points unless noted:

| Class (package) | Useful calls |
|---|---|
| `mvhc.core.appendage.Appendages` / `AppendageMath` | `checkHero(hero)`, `attack(owner, appendageId, range, damage, damageType, pull, stunTicks)`, `AppendageMath.parse(hero)`, `TYPES`, `BONES` |
| `mvhc.runtime.Substances` / `SubstanceState` | `start(owner, types, projectilePass, fallImmune, liquid, seconds)`, `end(owner)`, `blocks(victim, source)`, `hasFlag(entity, flag)`, `immuneTypes(entity)`, `SubstanceState.parse(json)` |
| `mvhc.runtime.Disguises` / `DisguiseState` | `disguise(owner, target, seconds, copyName[, morph, skin])`, `end(owner)`, `active(owner)`, `state(entity)` |
| `mvhc.runtime.PackEntities` | `resolve(ref, defaultPack)`, `parseDef(pack, id, json)`, `entries(meta)`, `modelFor(fullId)`, `checkPack(meta)` |
| `mvhc.block.PackBlocks` | `readEntry(pack, id)`, `entries(pack, meta)`, `checkPack(meta)`, `triggerUseAbility(player, def)`, `reload()`, `BLOCK_DATA` component |
| `mvhc.runtime.Structures` | `place(...)`, `placeTemplate(owner, packRef, templateRef, ...)`, `parseTemplate(text, defaultName)`, `loadTemplate(packRef, templateRef)`, `flush(server)`, `pendingCount()` |
| `mvhc.combat.TypedArmor` | `add(player, type, reduction, seconds)`, `totalResist(victim, base, chain)`, `itemResist(victim, chain)`, `penetrate(attacker)`, `combineResist(a, b)` |
| `mvhc.combat.DamageLog` | `recent(entity, limit)`, `last(entity)`, `record(entity, entry)`, `Entry` ring (32 per entity) |
| `mvhc.combat.Reactions` | `library()` (8 legacy), `libraryAll()` (20 presets), `chainBonus(count)`, `chainStatusSeconds(seconds, count)` |
| `mvhc.core.combat.SuitDurability` | `wear(entity, source, amount)`, `repair(player, amount)`, `repairAll(player)`, `BROKEN` listener list |
| `mvhc.core.combat.BurnStages` | `stage(material, progress)`, `advance(...)`, `cool(...)`, `ignites(...)` |
| `mvhc.core.gore.HitZones` | `multiplier(victim, source)`, `last(entity)`, `Zone` enum (HEAD/TORSO/ARM/LEG), `CUTTERS` |
| `mvhc.runtime.CombatTempo` | `dodge(...)`, `parry(...)`, `incoming(victim, source, amount)`, `outgoing(attacker, victim, amount)` |
| `mvhc.perf.RuntimePerf` / `PerfMeter` | `scope(name)`, `measure(scope, body)`, `listen(name, tick)`, `lines()`, `REQUIRED` scopes; `PerfMeter` start/stop/reset/log |

- **Bedrock parity:** the Bedrock add-on (`bedrock/`) is a separate TypeScript Script API project; it mirrors node ids/parameters through `node_spec.json` rather than exposing Java APIs. See [Bedrock Parity](Bedrock-Parity.md).
- **Damage-listener note:** `DamageFlow.HITS` now fires after shields/absorb/reactions, with the final hit amount. `DamageFlow.KINDS`, `PROFILES` and `WorldRegen.PROTECT` still work as before; 2.0.0 world-edit nodes (`quake`, `construct`, `structure`, `structure_file`, `surface`, `melt`, `lightning_strike`, `telekinesis_blocks`) all check `allow_world_edit`.

## 2.2.0 additions

| Call | What it does |
|---|---|
| `mvhc.api.Defense.register(id, priority, listener)` | Adds a defense to the queue. Return `Verdict.PASS`, `STOP`, `ABSORB` or `Verdict.reduce(rest)`. |
| `Defense.reflect(player, hit, amount)` | Sends damage back once. |
| `Defense.stages()` | The registered order. |
| `HeroApi.press` / `release` / `cancel` / `stop` | Uses or ends an ability by id, whatever page is open. Cooldown, energy, condition and hero are still checked. |
| `HeroApi.onMoveEnded(listener)` | Every reason an ability ended. |
| `HeroApi.onHealthRestored(listener)` | Saved health was put back. |

```java
Defense.register("mymod:counter", 200, hit ->
    !hit.reflected() && counterReady(hit.victim()) && Defense.reflect(hit.victim(), hit, hit.amount())
        ? Defense.Verdict.STOP : Defense.Verdict.PASS);
```

`mvhc.pack.PackCheck` checks a pack without starting the game and exits with code 1 on an error:

```groovy
tasks.register('checkPack', JavaExec) {
    classpath = sourceSets.main.runtimeClasspath
    mainClass = 'mvhc.pack.PackCheck'
    args file('src/main/resources/mvhc/mypack').absolutePath
}
```

## Generated docs

`/mvhc docs` writes `nodes`, `conditions` and `fields` Markdown files into `.minecraft/mvhc/_docs/`, in English or Turkish depending on the player's language. They always match the installed version.
