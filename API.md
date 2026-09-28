# API

Let Him Yap includes a public API for addon and compatibility mods.

Use the API when your mod wants to:

* register new dialogue pools
* add default client dialogue lines
* force a player to speak
* add custom damage reactions
* suppress dialogue
* register new voices
* slow speech temporarily
* modify adrenaline
* refer to fear event values and trigger the cooldown

ModID is `lethimyap`

Main API class:

```java
com.lethimyap.api.LetHimYapApi
```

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
    implementation fg.deobf("curse.maven:let-him-yap-1544173:9001183")
}
```

Once your mod is ready for release, you may use compileOnly instead.

```gradle
dependencies {
    compileOnly fg.deobf("curse.maven:let-him-yap-1544173:9001183")
}
```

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

# Registering Dialogue Pools

The recommended way to register dialogue pools is the builder-style API:

```java
LetHimYapApi.pool("mymod.condition.low")
        .group("mymod.condition")
        .tier(1)
        .weight(20)
        .important(true)
        .forcedOnly(false)
        .conditionMode(PoolConditionMode.AND)
        .condition(LetHimYapApi.sourceNumberCondition(
                "mymod:condition",
                "below_or_equal",
                25.0
        ))
        .cooldowns(3600, 7200)
        .forcedCooldowns(0, 0)
        .defaultLines(
                "Something feels off...",
                "I don't feel right."
        )
        .register();
```

Pool builders intentionally fail safely.

Invalid values are automatically corrected where possible and will generate warnings in the log explaining the resulting behavior.

## Builder Methods

```text
pool(String id)
Creates a new pool builder for the given pool ID.

group(String group)
Sets the pool group. Pools in the same group use tier comparison and group cooldown behavior.

tier(int tier)
Sets the pool tier. Higher tiers override lower matching tiers within the same group.

weight(int weight)
Sets random selection weight. A weight of 0 prevents normal random selection.

important(boolean important)
Controls whether dialogue from this pool can become last words.

forcedOnly(boolean forcedOnly)
Prevents the pool from being selected randomly. Forced-only pools must be triggered directly.

conditionMode(PoolConditionMode mode)
Controls how multiple conditions are combined.

condition(PoolCondition condition)
Adds one condition.

conditions(PoolCondition... conditions)
Adds multiple conditions.

cooldowns(int minTicks, int maxTicks)
Sets the normal random-selection cooldown range.

forcedCooldowns(int minTicks, int maxTicks)
Sets the forced-dialogue cooldown range.

defaultLines(String... lines)
Registers default client-side dialogue lines for this pool.

register()
Builds and registers the pool.
```

## Builder Defaults

If a setter is not called, Let Him Yap will automatically use the following defaults:

```text
group                 = pool ID
tier                  = 0
weight                = 10
important             = true
forcedOnly            = false
conditionMode         = AND

cooldownMinTicks      = 3600
cooldownMaxTicks      = 3600

forcedCooldownMinTicks = 0
forcedCooldownMaxTicks = 0
```

Example:

```java
LetHimYapApi.pool("mymod.example")
        .register();
```

Internally behaves similarly to:

```java
LetHimYapApi.pool("mymod.example")
        .group("mymod.example")
        .tier(0)
        .weight(10)
        .important(true)
        .forcedOnly(false)
        .conditionMode(PoolConditionMode.AND)
        .cooldowns(3600, 3600)
        .forcedCooldowns(0, 0)
        .register();
```

A warning may be logged when certain defaults are used automatically.

This is intended to help addon developers avoid accidentally creating pools that behave differently than expected.


# Compare Modes

All built-in condition helpers support the standard compare modes:

```text
below
below_or_equal
above
above_or_equal
equal
not_equal
```

# Built-In Vanilla Condition Helpers

Let Him Yap includes several built-in helper methods for common vanilla conditions.

These are the same condition types used internally by the mod itself.

## Health Percentage

Evaluates against the player's current health percentage.

```java
LetHimYapApi.healthPercentCondition(
        "below_or_equal",
        40.0
)
```

A value of `40.0` means `40%` health.

## Raw Health

Evaluates against the player's current health value directly.

```java
LetHimYapApi.healthCondition(
        "below_or_equal",
        8.0
)
```

A value of `8.0` equals `4` hearts.

## Hunger

Evaluates against the player's food level.

```java
LetHimYapApi.hungerCondition(
        "below_or_equal",
        8.0
)
```

Minecraft hunger ranges from `0` to `20`.

## Air

Evaluates against the player's remaining air supply.

```java
LetHimYapApi.airCondition(
        "below_or_equal",
        120.0
)
```

Useful for drowning or suffocation dialogue.

# Source Conditions

For most compat mods, use source-number conditions.

Source conditions let Let Him Yap read values directly from your mod instead of requiring temporary NBT syncing.

## Register a Source

```java
LetHimYapApi.registerNumberConditionSource(
        "mymod:condition",
        player -> (double) MyModApi.getCondition(player)
);
```

Parameters:

```text
String sourceId
Unique namespaced identifier for the source.

Function<ServerPlayer, Double> provider
Runtime callback used whenever Let Him Yap evaluates dialogue pools.
```

## Use the Source in a Pool

```java
LetHimYapApi.pool("mymod.condition.low")
        .group("mymod.condition")
        .tier(1)
        .weight(20)
        .condition(LetHimYapApi.sourceNumberCondition(
                "mymod:condition",
                "below_or_equal",
                25.0
        ))
        .defaultLines(
                "Something feels off...",
                "I don't feel right."
        )
        .register();
```

The callback should return the current numeric value for that player.

If you want `true`/`false` values, return `1.0` or `0.0`, then check if the value is equal to `1.0`.

# NBT Conditions

NBT conditions are still supported, but they are now just one condition type.

```java
LetHimYapApi.pool("mymod.sanity.low")
        .group("mymod.sanity")
        .tier(1)
        .weight(20)
        .condition(LetHimYapApi.nbtNumberCondition(
                "Root.ForgeData.mymod_sanity",
                "below_or_equal",
                25.0
        ))
        .defaultLines(
                "Something feels wrong...",
                "I don't feel right."
        )
        .register();
```

Use NBT conditions when the target value already exists in player NBT.

Make sure to start NBT paths with `Root.`

Do not create fake NBT values just for Let Him Yap unless there is no cleaner option.

# Multiple Conditions

Pools can require multiple conditions.

```java
LetHimYapApi.pool("mymod.cold_and_hungry")
        .group("mymod.survival")
        .tier(2)
        .weight(30)
        .important(true)
        .conditionMode(PoolConditionMode.AND)
        .conditions(
                LetHimYapApi.sourceNumberCondition(
                        "mymod:temperature",
                        "below_or_equal",
                        -20.0
                ),
                LetHimYapApi.hungerCondition(
                        "below_or_equal",
                        8.0
                )
        )
        .defaultLines(
                "I'm freezing and starving...",
                "I need warmth and food..."
        )
        .register();
```

## Condition Modes

```text
PoolConditionMode.AND
All conditions must match.

PoolConditionMode.OR
At least one condition must match.

PoolConditionMode.XOR
Exactly one condition must match.
```

If no mode is provided internally, `AND` is used.

# Always Conditions

Use an always condition for ambient or idle dialogue.

```java
LetHimYapApi.pool("mymod.ambient.idle")
        .group("mymod.ambient")
        .tier(0)
        .weight(2)
        .important(false)
        .condition(LetHimYapApi.alwaysCondition())
        .cooldowns(6000, 12000)
        .defaultLines(
                "I wonder what I should do next...",
                "It's quiet. Too quiet.",
                "I should keep moving."
        )
        .register();
```

Give `always` pools low weight and longer cooldowns so they do not overwhelm contextual dialogue.

# Existing Pool Modification

Most integrations should configure cooldowns directly through the pool builder:

```java
LetHimYapApi.pool("mymod.ambient.idle")
        .group("mymod.ambient")
        .tier(0)
        .weight(2)
        .condition(LetHimYapApi.alwaysCondition())
        .cooldowns(6000, 12000)
        .forcedCooldowns(0, 0)
        .defaultLines(
                "I wonder what I should do next...",
                "It's quiet. Too quiet.",
                "I should keep moving."
        )
        .register();
```

However, existing pools can also be modified after registration.

## Set Pool Cooldowns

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

Useful for:

* modifying pools registered by another mod
* modifying pools after registration
* maintaining compatibility with older integrations

Normal cooldowns apply to regular random dialogue selection.

Forced cooldowns apply only to forced pool dialogue.

These cooldowns do not interact with each other.

Higher-tier pools within the same group may bypass lower-tier cooldowns.

Values below `0` are treated as `0`.

Maximum values below minimum values are automatically raised to the minimum value.

# Legacy Pool Registration

The following method still exists for compatibility, but new integrations should prefer `LetHimYapApi.pool(...)`.

```java
LetHimYapApi.registerConditionPool(...);
```

Deprecated, but not currently marked for removal.

Use builder conditions instead:

```java
LetHimYapApi.pool("mymod.condition.low")
        .group("mymod.condition")
        .tier(1)
        .weight(20)
        .condition(LetHimYapApi.sourceNumberCondition(
                "mymod:condition",
                "below_or_equal",
                25.0
        ))
        .defaultLines(
                "Something feels off...",
                "I don't feel right."
        )
        .register();
```

# Dialogue Placeholders

Placeholders allow dialogue lines to contain dynamic server-resolved values.

Example client line:

```text
"My {first_aid:limb_damaged} feels broken..."
```

When the player says the line, the server resolves the placeholder before replicating the final dialogue.

Example result:

```text
"My arm feels broken..."
```

## Register a Placeholder

```java
LetHimYapApi.registerPlaceholder(
        "first_aid:limb_damaged",
        player -> FirstAidCompat.getMostDamagedLimbName(player)
);
```

Parameters:

```text
String id
The namespaced placeholder ID.

YapPlaceholderResolver resolver
Server-side callback that returns the replacement value.
```

Resolver return values are converted to strings.

This means placeholders may return:

```text
String
int
double
boolean
```

or any other value with a useful `toString()` result.

## Placeholder Format

Placeholders are written with braces:

```text
{namespace:path}
```

Examples:

```text
{first_aid:limb_damaged}
{mymod:temperature}
{mymod:status}
```

Unknown placeholders are left unchanged.

Null placeholder results are left unchanged.

Placeholder replacement happens server-side before dialogue is truncated and replicated to other players.

## Example

```java
LetHimYapApi.registerPlaceholder(
        "mymod:health",
        player -> Math.round(player.getHealth())
);
```

Client dialogue line:

```text
"I only have {mymod:health} health left..."
```

Possible result:

```text
"I only have 6 health left..."
```

# Text Mutations

Text mutations allow addon mods to modify dialogue immediately before it is replicated to nearby players.

Unlike placeholders, which replace individual values, mutations can transform the entire dialogue message.

Mutations are processed after resolving placeholders.

## Register a Text Mutation

```java
LetHimYapApi.registerTextMutation(
        "mymod:shaky",
        100,
        player -> (player.getHealth() <= 10.0F || player.getFoodData().getFoodLevel() <= 4),
        (player, message) -> message.replace(" ", "... ")
);
```

Parameters:

```text
String id
Unique namespaced identifier for the mutation.

int priority
Controls the order mutations are applied.
Lower priorities run first.

Function<ServerPlayer, Boolean> condition
Runtime callback used whenever Let Him Yap processes dialogue.
Return true if this mutation should be applied.

Function<ServerPlayer, String, String> mutator
Runtime callback that receives the player and current dialogue.
Return the modified dialogue.
```

## Mutation Priorities

Let Him Yap provides several common priority constants:

```java
YapMutationPriority.EARLY
YapMutationPriority.NORMAL
YapMutationPriority.LATE
```

These are equivalent to:

```text
EARLY   = 0
NORMAL  = 100
LATE    = 1000
```

Lower priorities execute first. If priority matches that of another mod/addon, the modId is used as a tiebreaker.

### Required Imports

If you're using mutations in your mod/addon, and want to use `YapMutationPriority` constants rather than directly providing an `int`, you'll need to import it.

```java
import com.lethimyap.api.YapMutationPriority;
```

## Multiple Mutations

Multiple mutations can be active at the same time.

Each mutation receives the output of the previous mutation.

For example:

```text
Original
↓
"I don't feel good."

Mutation A
↓
"I-I don't feel good."

Mutation B
↓
"I-I do... n't feel good."
```

The final dialogue is then replicated to all nearby players.

## Error Handling

Mutations are designed to fail safely.

If:

* the condition throws an exception
* the mutator throws an exception
* the mutator returns `null`

Let Him Yap logs a warning and continues processing the remaining mutations without interrupting dialogue.

# Dialogue Voices

Dialogue voices control the sound used while a player's dialogue is being typed.

Let Him Yap ships several voices by default. Addons may register additional voices with their own sounds and base pitches.

## Register a Voice

```java
LetHimYapApi.registerVoice(
        "mymod:radio",
        "Radio",
        "A crackly radio-like voice.",
        "mymod:radio",
        0.85F
);
```

Parameters:

```text
String id
The namespaced voice ID.

String displayName
The name shown for the voice in the Voice selection menu.

String description
The description shown when hovering over the voice.

String soundId
The namespaced ID of the SoundEvent used by the voice.

float basePitch
The base pitch multiplier applied to the voice.
```

The voice ID and sound ID do not need to be the same.

For example, this is an actual implementation from the mod:

```java
LetHimYapApi.registerVoice(
        "lethimyap:deep_click",
        "Deep Click",
        "Same as the basic Click, just pitched down.",
        "lethimyap:click",
        0.65F
);
```

This registers a separate voice named Deep Click using Let Him Yap's existing click sound at a lower base pitch.

## Base Pitch

`basePitch` is multiplied by Let Him Yap's normal randomized typewriter pitch.

For example, with a server pitch range of `0.9` to `1.15`:

```text
basePitch = 1.0
Final pitch range: 0.9 - 1.15

basePitch = 0.65
Final pitch range: 0.585 - 0.7475
```

A base pitch of `1.0F` plays the sound at its normal configured pitch range.

Values below `1.0F` make the voice deeper, while values above `1.0F` make it higher.

`basePitch` must be finite and greater than `0`.

## Sound Registration

The `soundId` must refer to a registered Minecraft `SoundEvent`.

Let Him Yap does not register addon sounds automatically.

For example, if your addon registers:

```text
mymod:radio
```

you can use it when registering the voice:

```java
LetHimYapApi.registerVoice(
        "mymod:radio",
        "Radio",
        "A crackly radio-like voice.",
        "mymod:radio",
        1.0F
);
```

The corresponding sound files and `sounds.json` are provided by your addon as normal.

## Voice Selection

Registered voices automatically appear in the Voice selection menu.

Voices are grouped by the mod namespace that registered them.

If a player's selected voice is no longer registered, such as when an addon is removed, Let Him Yap preserves the selected voice ID and displays it as unavailable.

Dialogue falls back to the default `lethimyap:click` voice until the selected voice becomes available again.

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

# Recommended Addon Pattern

A simple compatibility addon usually does three things:

```java
public MyCompatMod() {

    LetHimYapApi.registerNumberConditionSource(
            "mymod:condition",
            player -> (double) MyModApi.getCondition(player)
    );

    LetHimYapApi.pool("mymod.condition.low")
            .group("mymod.condition")
            .tier(1)
            .weight(20)
            .important(true)
            .condition(LetHimYapApi.sourceNumberCondition(
                    "mymod:condition",
                    "below_or_equal",
                    25.0
            ))
            .cooldowns(3600, 7200)
            .defaultLines(
                    "Something feels off...",
                    "I don't feel right."
            )
            .register();
}
```

This is the foundation of most compatibility mods and direct mod integrations.

For more advanced integrations, addons can also register placeholders:

```java
LetHimYapApi.registerPlaceholder(
        "mymod:condition_name",
        player -> MyModApi.getWhateverCondition(player)
);
```

Then client dialogue can use:

```text
"My {mymod:condition_name} feels wrong..."
```

This keeps dialogue customizable while allowing addon mods to provide dynamic values.

# Best Practices

* Use namespaced pool IDs.
* Use namespaced source IDs.
* Use namespaced suppression keys.
* Use namespaced placeholder keys.
* Prefer condition sources over temporary NBT syncing.
* Prefer `forceDialoguePool` over `forceSpeech`.
* Use `YapPriority.CRITICAL` sparingly.
* Use hard blacklists only when necessary.
* Add default client lines for every pool you register.
* Avoid directly touching Let Him Yap internals.