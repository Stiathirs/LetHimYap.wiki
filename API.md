# API

Let Him Yap includes a public API for addon and compatibility mods.

Use the API when your mod wants to:

* register new dialogue pools
* add default client dialogue lines
* force a player to speak
* add custom damage reactions
* suppress dialogue
* slow speech temporarily
* modify adrenaline
* refer to fear event values and trigger the cooldown

Main API class:

```java
com.lethimyap.api.LetHimYapApi
```

---

# Adding Let Him Yap as a Dependency

## CurseMaven

Add CurseMaven to `repositories`:

```gradle
repositories {
    maven {
        url = "https://cursemaven.com"
    }
}
```

Add Let Him Yap to `dependencies`:

```gradle
dependencies {
    implementation fg.deobf("curse.maven:let-him-yap-1544173:8158398")
}
```

Once your mod is ready for release, you may use compileOnly instead.

```gradle
dependencies {
    compileOnly fg.deobf("curse.maven:let-him-yap-1544173:8158398")
}
```

---

# Required Imports

Most addon integrations will need these imports:

```java
import com.lethimyap.api.LetHimYapApi;
import com.lethimyap.messages.PoolConditionMode;
import com.lethimyap.messages.YapPriority;
```

Optional Forge utility import for optional compatibility loading:

```java
import net.minecraftforge.fml.ModList;
```

## What These Are Used For

### `LetHimYapApi`

Main public API entrypoint.

Used for:

* registering pools
* registering condition sources
* forcing dialogue
* suppression
* slowdown
* adrenaline
* damage pools
* fear utilities

### `PoolConditionMode`

Controls how multiple pool conditions are combined.

Examples:

```java
PoolConditionMode.AND
PoolConditionMode.OR
PoolConditionMode.XOR
```

### `YapPriority`

Controls interruption priority.

Examples:

```java
YapPriority.NORMAL
YapPriority.EVENT
YapPriority.PAIN
YapPriority.CRITICAL
```

### `ModList`

Used for optional compatibility loading.

Example:

```java
if (ModList.get().isLoaded("lethimyap")) {
    LetHimYapCompat.init();
}
```

# Basic Concepts

## Pool ID

A pool ID is the name of a dialogue category.

Examples:

```text
health.light
damage.fire
event.fear_yelp
mymod.corruption.high
```

The server requests a pool ID.

The client picks a random line from that pool in `client_dialogue.toml`.

## Important Dialogue

Important dialogue can become last words.

Use `important = true` for meaningful dialogue.

Use `important = false` for short barks like:

```text
Ow!
Ah!
```

## Pain Dialogue

Pain dialogue uses pain interruption rules.

Use `pain = true` for:

* damage reactions
* fear yelps
* panic reactions
* sudden danger

---

# Dialogue Priority

Dialogue priority controls interruption behavior.

```java
YapPriority.NORMAL
YapPriority.EVENT
YapPriority.PAIN
YapPriority.CRITICAL
```

Priority order:

```text
NORMAL < EVENT < PAIN < CRITICAL
```

Lower-priority dialogue cannot interrupt higher-priority dialogue.

Same-priority dialogue can replace same-priority dialogue.

---

# Forcing Dialogue

## Force a Pool

Preferred method:

```java
LetHimYapApi.forceDialoguePool(
        player,                // ServerPlayer player
        "mymod.example_pool",  // String poolId
        true,                  // boolean important
        false                  // boolean pain
);
```

Parameters:

```text
ServerPlayer player
The player who should speak.

String poolId
The dialogue pool ID the client should choose from.

boolean important
Whether this dialogue can become last words.

boolean pain
Whether this dialogue should use pain interruption behavior.
```

This lets the player's client choose the actual line.

## Force a Pool With Priority

```java
LetHimYapApi.forceDialoguePool(
        player,             // ServerPlayer player
        "mymod.panic",      // String poolId
        true,               // boolean important
        true,               // boolean pain
        YapPriority.PAIN    // YapPriority priority
);
```

Parameters:

```text
ServerPlayer player
The player who should speak.

String poolId
The dialogue pool ID the client should choose from.

boolean important
Whether this dialogue can become last words.

boolean pain
Whether this dialogue should use pain interruption behavior.

YapPriority priority
Controls interruption behavior and whether this dialogue can replace existing dialogue.
```

Use this when you need exact control over interruption behavior.

## Force Exact Speech

```java
LetHimYapApi.forceSpeech(
        player,                   // ServerPlayer player
        "Something is wrong...",  // String message
        true,                     // boolean important
        false                     // boolean pain
);
```

Parameters:

```text
ServerPlayer player
The player who should speak.

String message
The exact text the player should say.

boolean important
Whether this dialogue can become last words.

boolean pain
Whether this dialogue should use pain interruption behavior.
```

This bypasses client-side pool selection.

Prefer pool-based dialogue when possible so players can customize their lines.

## Force Exact Speech With Priority

```java
LetHimYapApi.forceSpeech(
        player,                // ServerPlayer player
        "GET DOWN!",           // String message
        true,                  // boolean important
        true,                  // boolean pain
        YapPriority.CRITICAL   // YapPriority priority
);
```

Parameters:

```text
ServerPlayer player
The player who should speak.

String message
The exact text the player should say.

boolean important
Whether this dialogue can become last words.

boolean pain
Whether this dialogue should use pain interruption behavior.

YapPriority priority
Controls interruption behavior and whether this dialogue can replace existing dialogue.
```

Use `YapPriority.CRITICAL` sparingly. It can interrupt anything.

---

# Registering Condition Pools

`registerNbtNumberPool(...)` and `registerSourceNumberPool(...)` have been deprecated.

Use `registerConditionPool(...)` instead.

This is the preferred way for addons to add dialogue pools.

```java
LetHimYapApi.registerConditionPool(
        "mymod.condition.low",                 // String id
        "mymod.condition",                     // String group
        1,                                    // int tier
        20,                                   // int weight
        true,                                 // boolean important
        false,                                // boolean forcedOnly
        PoolConditionMode.AND,                // PoolConditionMode conditionMode
        LetHimYapApi.sourceNumberCondition(
                "mymod:condition",            // String source
                "below_or_equal",             // String compare
                25.0                          // double value
        )
);
```

## Compare Modes

All built-in condition helpers support the standard compare modes:

```text
below
below_or_equal
above
above_or_equal
equal
not_equal
```

## Built-In Vanilla Condition Helpers

Let Him Yap includes several built-in helper methods for common vanilla conditions.

These are the same condition types used internally by the mod itself.

### Health Percentage

Evaluates against the player's current health percentage.

Example:

```java
LetHimYapApi.healthPercentCondition(
        "below_or_equal",  // String compare
        40.0               // double value
)
```

A value of `40.0` means `40%` health.

### Raw Health

Evaluates against the player's current health value directly.

Example:

```java
LetHimYapApi.healthCondition(
        "below_or_equal",  // String compare
        8.0                // double value
)
```

A value of `8.0` equals `4` hearts.

### Hunger

Evaluates against the player's food level.

Example:

```java
LetHimYapApi.hungerCondition(
        "below_or_equal",  // String compare
        8.0                // double value
)
```

Minecraft hunger ranges from `0` to `20`.

### Air

Evaluates against the player's remaining air supply.

Example:

```java
LetHimYapApi.airCondition(
        "below_or_equal",  // String compare
        120.0              // double value
)
```

Useful for drowning or suffocation dialogue. Vanilla 

## Mods: Source Conditions

This is where the real meat and potatoes are. For most compat mods, use source-number conditions.

### Register a source

```java
LetHimYapApi.registerNumberConditionSource(
        "mymod:condition",                                // String sourceId
        player -> (double) MyModApi.getCondition(player)  // Function<ServerPlayer, Double> provider
);
```

Parameters:

```text
String sourceId
    Unique namespaced identifier for the source.

Function<ServerPlayer, Double> provider
    Runtime callback used whenever Let Him Yap evaluates dialogue pools.
```

Once you've registered your source, you can use it as a condition with `sourceNumberCondition`

### Use the source in a condition

```java
LetHimYapApi.sourceNumberCondition(
    "mymod:condition",  // String source
    "below_or_equal",   // String compare
    25.0                // double value
)
```

The callback should return the current numeric value for that player.

If you want `true`/`false` values, turn them into a value of `1.0` or `0.0` respectively, then simply check if it's equal to `1.0`.

### Why are pools no longer NBT-based?

Unlike older NBT-based integrations, condition sources do not store temporary compatibility values in persistent player data.

Instead, Let Him Yap requests the value directly from the provider whenever dialogue pools are evaluated. This avoids storing temporary compatibility values in player NBT.

## NBT Conditions

NBT conditions are still supported, but they are now just one condition type.

```java
LetHimYapApi.nbtNumberCondition(
    "Root.ForgeData.mymod_sanity",  // String nbtPath
    "below_or_equal",               // String compare
    25.0                            // double value
)
```

Use NBT conditions when the target value already exists in player NBT.

Make sure to start NBT paths with `Root.`

Do not create fake NBT values just for Let Him Yap unless there is no cleaner option.

## Multiple Conditions

Pools can now require multiple conditions.

```java
LetHimYapApi.registerConditionPool(
        "mymod.cold_and_hungry",
        "mymod.survival",
        2,
        30,
        true,
        false,
        PoolConditionMode.AND,
        LetHimYapApi.sourceNumberCondition(
                "mymod:temperature",
                "below_or_equal",
                -20.0
        ),
        LetHimYapApi.hungerCondition(
                "below_or_equal",
                8.0
        )
);
```

## Condition Modes

`PoolConditionMode.AND`

All conditions must match.

`PoolConditionMode.OR`

At least one condition must match.

`PoolConditionMode.XOR`

Exactly one condition must match.

If no mode is provided internally, `AND` is used.

## Always Conditions

Use an always condition for ambient or idle dialogue.

```java
LetHimYapApi.registerConditionPool(
        "mymod.ambient.idle",
        "mymod.ambient",
        0,
        2,
        false,
        false,
        PoolConditionMode.AND,
        LetHimYapApi.alwaysCondition()
);
```

Give `always` pools low weight so they do not overwhelm contextual dialogue.

## Add Default Client Lines

```java
LetHimYapApi.registerClientDefaultLines(
        "mymod.corruption.high",       // String poolId
        "Something feels wrong...",    // String... lines
        "I don't feel like myself.",
        "My thoughts feel twisted..."
);
```

Parameters:

```text
String poolId
The pool ID these lines belong to.

String... lines
Default client dialogue lines for that pool.
```

These lines are added to `client_dialogue.toml` if the pool does not already exist.

Multiple mods can contribute lines to the same pool.

## Set Pool Cooldowns

Pool cooldowns control how often a dialogue pool can be selected.

```java
LetHimYapApi.setPoolCooldowns(
        "mymod.ambient.idle",  // String poolId
        6000,                  // int cooldownMinTicks
        12000,                 // int cooldownMaxTicks
        0,                     // int forcedCooldownMinTicks
        0                      // int forcedCooldownMaxTicks
);
```

Parameters:

```text
String poolId
The pool ID to configure cooldowns for.

int cooldownMinTicks
Minimum cooldown after this pool is selected through normal random dialogue.

int cooldownMaxTicks
Maximum cooldown after this pool is selected through normal random dialogue.

int forcedCooldownMinTicks
Minimum cooldown after this pool is selected through forced dialogue.

int forcedCooldownMaxTicks
Maximum cooldown after this pool is selected through forced dialogue.
```

Normal cooldowns apply to regular random dialogue selection.

Forced cooldowns apply only to forced pool dialogue.

These cooldowns do not interact with each other.

Higher-tier pools within the same group may bypass lower-tier cooldowns.

Example:

```java
LetHimYapApi.registerConditionPool(
        "mymod.ambient.idle",
        "mymod.ambient",
        0,
        2,
        false,
        false,
        PoolConditionMode.AND,
        LetHimYapApi.alwaysCondition()
);

LetHimYapApi.setPoolCooldowns(
        "mymod.ambient.idle",
        6000,
        12000,
        0,
        0
);

LetHimYapApi.registerClientDefaultLines(
        "mymod.ambient.idle",
        "I wonder what I should do next...",
        "It's quiet. Too quiet.",
        "I should keep moving."
);
```

This makes the ambient pool wait between `6000` and `12000` ticks before it can be selected normally again.

That is roughly `5` to `10` minutes.

Forced cooldowns are useful for pools that may be triggered directly by events:

```java
LetHimYapApi.setPoolCooldowns(
        "mymod.event.warning",
        3600,
        3600,
        100,
        100
);
```

This gives the pool:

```text
normal cooldown = 3600 ticks
forced cooldown = 100 ticks
```

Values below `0` are treated as `0`.

Maximum values below minimum values are automatically raised to the minimum value.

---

# Damage Pools

Damage pools react to incoming damage.

## Register or Merge a Damage Pool

```java
LetHimYapApi.registerOrMergeDamagePool(
        "mymod.damage.acid",   // String id
        1.0f,                  // float minDamage
        1.0,                   // double chance
        false                  // boolean important
);
```

Parameters:

```text
String id
The unique damage pool ID.

float minDamage
Minimum damage required before this pool becomes eligible.

double chance
Chance from 0.0 to 1.0 for this pool to trigger.

boolean important
Whether this damage dialogue can become last words.
```

## Add Exclusive Damage Types

```java
LetHimYapApi.addDamagePoolExclusives(
        "mymod.damage.acid",   // String poolId
        "mymod:acid"           // String... damageTypes
);
```

Parameters:

```text
String poolId
The target damage pool.

String... damageTypes
Damage types this pool should exclusively react to.
```

If a damage pool has exclusives, it only triggers for those damage types.

## Add Excluded Damage Types

```java
LetHimYapApi.addDamagePoolExclusions(
        "damage.small",        // String poolId
        "minecraft:fall"       // String... damageTypes
);
```

Parameters:

```text
String poolId
The target damage pool.

String... damageTypes
Damage types this pool should ignore.
```

Excluded damage types cannot trigger that specific pool.

## Add Lines for the Damage Pool

```java
LetHimYapApi.registerClientDefaultLines(
        "mymod.damage.acid",   // String poolId
        "It burns!",           // String... lines
        "My skin is burning!",
        "What is this stuff?!"
);
```

Parameters:

```text
String poolId
The pool ID these lines belong to.

String... lines
Default client dialogue lines for that pool.
```

---

# Global Damage Blacklists

Note that exclusive pools override these blacklists. This means you can exclude a damage source from all but (a) specific pool(s).

## Configurable Blacklist

```java
LetHimYapApi.addGlobalDamageBlacklist(
        "mymod:environmental_damage"   // String... damageTypes
);
```

Parameters:

```text
String... damageTypes
The damage type to add to the configurable global blacklist.
```

These entries are written to `server_pool_overrides.toml`.

Server owners can remove or edit them.

Use this when the blacklist is recommended, but not required.

## Hard Blacklist

```java
LetHimYapApi.addHardGlobalDamageBlacklist(
        "mymod:scripted_damage"   // String... damageTypes
);
```

Parameters:

```text
String... damageTypes
The damage type to permanently blacklist from generic damage dialogue.
```

Hard blacklist entries are not written to config.

Server owners cannot remove them through `server_pool_overrides.toml`.

Use this only when allowing generic damage dialogue would break your addon behavior.

---

# Disabling Built-In Dialogue Pools

Some mods may change how core mechanics of the game work. As such, there's some methods you can call during initialization to forcefully disable respective pools.

## Disable Built-In Health Pools

Disables Let Him Yap's default vanilla health dialogue pools.

Useful for mods that replace vanilla health systems, such as FirstAid.

```java
LetHimYapApi.disableDefaultHealthPools();
```

## Disable Built-In Hunger Pools

Disables Let Him Yap's default vanilla hunger dialogue pools.

Useful for mods that replace or heavily alter vanilla hunger behavior.

```java
LetHimYapApi.disableDefaultHungerPools();
```

## Disable Built-In Air Pools

Disables Let Him Yap's default vanilla air/drowning dialogue pools.

Useful for mods that replace vanilla air or breathing systems.

```java
LetHimYapApi.disableDefaultAirPools();
```

---

# Dialogue Suppression

Dialogue suppression prevents a player from speaking.

This is useful for:

* unconsciousness
* stun effects
* cutscenes
* possession effects
* silence effects

Suppressions are keyed so multiple mods do not conflict.

## Suppress Dialogue

```java
LetHimYapApi.suppressDialogue(
        player,                  // ServerPlayer player
        "mymod:unconscious",     // String key
        5,                       // int ticks
        true                     // boolean interruptCurrent
);
```

Parameters:

```text
ServerPlayer player
The player to suppress.

String key
Unique namespaced suppression key.

int ticks
How long the suppression should remain active.

boolean interruptCurrent
Whether current dialogue should immediately stop.
```

For active effects, call this every tick with a short duration like `5`.

## Clear a Suppression

```java
LetHimYapApi.clearDialogueSuppression(
        player,                  // ServerPlayer player
        "mymod:unconscious"      // String key
);
```

Parameters:

```text
ServerPlayer player
The target player.

String key
The suppression key to remove.
```

## Check Suppression

```java
boolean suppressed =
        LetHimYapApi.isDialogueSuppressed(
                player // ServerPlayer player
        );
```

Parameters:

```text
ServerPlayer player
The player to check.
```

---

# Temporary Speech Slowdown

Speech slowdown makes dialogue type out slower, then gradually return to normal.

This is useful for:

* waking up
* being stunned
* being drugged
* magical confusion
* heavy fatigue

## Add Speech Slowdown

```java
LetHimYapApi.addSpeechSlowdown(
        player,              // ServerPlayer player
        "mymod:groggy",      // String key
        100,                 // int ticks
        3.0                  // double multiplier
);
```

Parameters:

```text
ServerPlayer player
The target player.

String key
Unique namespaced slowdown key.

int ticks
How long the slowdown lasts.

double multiplier
Starting slowdown multiplier.
Values above 1.0 slow dialogue.
```

This starts at `3x` slower and returns to normal over `100` ticks.

Multiple slowdowns can exist at once.

The highest active slowdown wins.

## Clear Speech Slowdown

```java
LetHimYapApi.clearSpeechSlowdown(
        player,              // ServerPlayer player
        "mymod:groggy"       // String key
);
```

Parameters:

```text
ServerPlayer player
The target player.

String key
The slowdown key to remove.
```

---

# Adrenaline

Adrenaline reduces typewriter slowdown.

Addons can directly adjust adrenaline.

## Add Adrenaline

```java
LetHimYapApi.addAdrenaline(
        player,      // ServerPlayer player
        25.0         // double amount
);
```

Parameters:

```text
ServerPlayer player
The target player.

double amount
How much adrenaline to add.
```

## Remove Adrenaline

```java
LetHimYapApi.removeAdrenaline(
        player,      // ServerPlayer player
        25.0         // double amount
);
```

Parameters:

```text
ServerPlayer player
The target player.

double amount
How much adrenaline to remove.
```

## Set Adrenaline

```java
LetHimYapApi.setAdrenaline(
        player,      // ServerPlayer player
        0.0          // double amount
);
```

Parameters:

```text
ServerPlayer player
The target player.

double amount
The exact adrenaline value to set.
```

---

# Fear Events

Let Him Yap exposes fear settings and cooldown helpers so addons can share the built-in fear reaction system.

## Get Fear Radius

```java
double radius = LetHimYapApi.getFearEventRadius();
```

Returns:

```text
double
Configured fear event radius in blocks.
```

## Get Current Fear Cooldown

```java
int cooldownTicks =
        LetHimYapApi.getFearEventCooldownTicks(
                player // ServerPlayer player
        );
```

Parameters:

```text
ServerPlayer player
The player to check.
```

Returns:

```text
int
The player's current remaining fear event cooldown in ticks.
```

## Check Fear Cooldown

```java
boolean onCooldown =
        LetHimYapApi.isFearEventOnCooldown(
                player // ServerPlayer player
        );
```

Parameters:

```text
ServerPlayer player
The player to check.
```

Returns:

```text
boolean
Whether the player currently has an active fear event cooldown.
```

## Trigger Fear Cooldown

```java
LetHimYapApi.triggerFearEventCooldown(
        player // ServerPlayer player
);
```

Parameters:

```text
ServerPlayer player
The player whose fear cooldown should be started.
```

Starts the player's fear event cooldown using the configured server value.

## Get Configured Fear Cooldown

```java
int configuredCooldown =
        LetHimYapApi.getConfiguredFearEventCooldownTicks();
```

Returns:

```text
int
The configured maximum fear event cooldown in ticks.
```

Use this only when you need the configured cooldown duration, not the player's current cooldown state.

---

## Fear Event Example

```java
double radius = LetHimYapApi.getFearEventRadius();
double radiusSqr = radius * radius;

for (ServerPlayer player : level.players()) {
    if (player.distanceToSqr(x, y, z) > radiusSqr) continue;
    if (LetHimYapApi.isFearEventOnCooldown(player)) continue;

    LetHimYapApi.forceDialoguePool(
            player,
            "mymod.fear.creepy_noise",
            true,
            true,
            YapPriority.PAIN
    );

    LetHimYapApi.triggerFearEventCooldown(player);
}
```

---

# State Checks

## Is Let Him Yap Enabled?

```java
boolean enabled = LetHimYapApi.isEnabled();
```

Returns:

```text
boolean
Whether Let Him Yap is globally enabled.
```

## Are Event Dialogues Enabled?

```java
boolean eventsEnabled =
        LetHimYapApi.isEventDialoguesEnabled();
```

Returns:

```text
boolean
Whether event dialogue processing is enabled.
```

## Are Damage Reactions Enabled?

```java
boolean damageEnabled =
        LetHimYapApi.isDamageReactionsEnabled();
```

Returns:

```text
boolean
Whether damage reaction dialogue is enabled.
```

## Is The Player Speaking?

```java
boolean speaking =
        LetHimYapApi.isPlayerCurrentlySpeaking(
                player // ServerPlayer player
        );
```

Parameters:

```text
ServerPlayer player
The player to check.
```

Returns:

```text
boolean
Whether the player is currently speaking.
```

## Can This Priority Start?

```java
boolean canStart =
        LetHimYapApi.canPlayerStartDialogue(
                player,              // ServerPlayer player
                YapPriority.PAIN     // YapPriority priority
        );
```

Parameters:

```text
ServerPlayer player
The target player.

YapPriority priority
The priority to test against current dialogue.
```

Returns:

```text
boolean
Whether dialogue with this priority can currently start.
```

---

# Recommended Addon Pattern

A simple compatibility addon usually does three things:

```java
public MyCompatMod() {

    LetHimYapApi.registerNumberConditionSource(
            "mymod:condition",
            player -> (double) MyModApi.getCondition(player)
    );

    LetHimYapApi.registerConditionPool(
            "mymod.condition.low",
            "mymod.condition",
            1,
            20,
            true,
            false,
            PoolConditionMode.AND,

            LetHimYapApi.sourceNumberCondition(
                    "mymod:condition",
                    "below_or_equal",
                    25.0
            )
    );

    LetHimYapApi.registerClientDefaultLines(
            "mymod.condition.low",
            "Something feels off...",
            "I don't feel right."
    );

    ...
}
```

This is the foundation of almost every compatibility mod or direct mod integration you can think of. It's designed to be able to be assembled in only a few minutes.

---

# Best Practices

* Use namespaced pool IDs.
* Use namespaced source IDs.
* Use namespaced suppression keys.
* Prefer condition sources over temporary NBT syncing.
* Prefer `forceDialoguePool` over `forceSpeech`.
* Use `YapPriority.CRITICAL` sparingly.
* Use hard blacklists only when necessary.
* Add default client lines for every pool you register.
* Avoid directly touching Let Him Yap internals.