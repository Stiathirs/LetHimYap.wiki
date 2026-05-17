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
    implementation fg.deobf("curse.maven:let-him-yap-1544173:8102816")
}
```

---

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

# Registering Dialogue Pools

## NBT Number Pool

```java
LetHimYapApi.registerNbtNumberPool(
        "mymod.corruption.high",      // String id
        "mymod.corruption",           // String group
        2,                            // int tier
        25,                           // int weight
        true,                         // boolean important
        false,                        // boolean forcedOnly
        "ForgeData.mymod.corruption", // String nbtPath
        "above",                      // String compare
        75.0f                         // float value
);
```

Parameters:

```text
String id
The unique pool ID.

String group
The pool group used for tier comparison.

int tier
The severity tier within the group.

int weight
Weighted selection chance relative to other pools.

boolean important
Whether this pool can become last words.

boolean forcedOnly
Whether this pool can only trigger through forced dialogue calls.

String nbtPath
The NBT path to read from the player.

String compare
The comparison type used against the NBT value.

float value
The comparison value.
```

Supported comparisons:

```text
below
above
equal
not_equal
```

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

## Fear Event Example:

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

A simple compatibility addon usually does two things:

```java
public MyCompatMod() {
    LetHimYapApi.registerNbtNumberPool(
            "mymod.condition.low",
            "mymod.condition",
            1,
            20,
            true,
            false,
            "ForgeData.mymod.value",
            "below",
            25.0f
    );

    LetHimYapApi.registerClientDefaultLines(
            "mymod.condition.low",
            "Something feels off...",
            "I don't feel right."
    );

    ...
}
```

## When A Mod Does Not Expose Useful NBT

Some mods do not expose useful player data directly through persistent NBT.

Instead, they may expose:

* capabilities
* attachment systems
* managers
* helper APIs
* static getter methods

In those cases, compat mods can still use Let Him Yap's generic dialogue pool system by exposing their own synchronized NBT values.

Example workflow:

1. Read the external mod's data using its API.
2. Store a simplified value on the player using persistent NBT.
3. Point Let Him Yap pools at that NBT path.

Example:

```java
@SubscribeEvent
public static void onPlayerTick(TickEvent.PlayerTickEvent event) {
    if (event.phase != TickEvent.Phase.END) return;
    if (!(event.player instanceof ServerPlayer player)) return;

    float sanity = ExternalSanityApi.getSanity(player);

    player.getPersistentData().putFloat(
            "mymod_sanity",
            sanity
    );
}
```

Then register a pool using that value:

```java
LetHimYapApi.registerNbtNumberPool(
        "mymod.sanity.low",
        "mymod.sanity",
        1,
        20,
        true,
        false,
        "ForgeData.mymod_sanity",
        "below",
        25.0f
);
```

This approach has several advantages:

* keeps Let Him Yap integration simple
* avoids custom pool condition systems
* allows server-side pool overrides to work normally
* keeps addon behavior compatible with future pool systems
* allows debugging through normal NBT inspection tools

---

# Best Practices

* Use namespaced pool IDs.
* Use namespaced suppression keys.
* Prefer `forceDialoguePool` over `forceSpeech`.
* Use `YapPriority.CRITICAL` sparingly.
* Use hard blacklists only when necessary.
* Add default client lines for every pool you register.
* Avoid directly touching Let Him Yap internals.
