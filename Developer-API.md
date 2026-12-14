# Developer API

Back to [Home](README.md)

Other Fabric mods can add to the core from Java. Add `multiverseheroes-core` as a dependency, mod id `mvhc`. Everything below is server-side and lives in `mvhc.api.HeroApi` unless another class is named.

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

## Generated docs

`/mvhc docs` writes `nodes`, `conditions` and `fields` Markdown files into `.minecraft/mvhc/_docs/`, in English or Turkish depending on the player's language. They always match the installed version.
