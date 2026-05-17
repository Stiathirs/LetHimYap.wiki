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
* reuse fear-event settings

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
    implementation fg.deobf("curse.maven:let-him-yap-1544173:8100735")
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

---

## Important Dialogue

Important dialogue can become last words.

Use `important = true` for meaningful dialogue.

Use `important = false` for short barks like:

```text
Ow!
Ah!
```

---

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
        player,
        "mymod.example_pool",
        true,
        false
);
```

This lets the player's client choose the actual line.

---

## Force a Pool With Priority

```java
LetHimYapApi.forceDialoguePool(
        player,
        "mymod.panic",
        true,
        true,
        YapPriority.PAIN
);
```

Use this when you need exact control over interruption behavior.

---

## Force Exact Speech

```java
LetHimYapApi.forceSpeech(
        player,
        "Something is wrong...",
        true,
        false
);
```

This bypasses client-side pool selection.

Prefer pool-based dialogue when possible so players can customize their lines.

---

# Registering Dialogue Pools

## NBT Number Pool

```java
LetHimYapApi.registerNbtNumberPool(
        "mymod.corruption.high",
        "mymod.corruption",
        2,
        25,
        true,
        false,
        "ForgeData.mymod.corruption",
        "above",
        75.0f
);
```

Parameters:

```text
id          = pool ID
group       = group used for tier comparison
tier        = severity within that group
weight      = random selection weight
important   = can become last words
forcedOnly  = only usable when forced
nbtPath     = NBT path to read
compare     = comparison type
value       = comparison value
```

Supported comparisons:

```text
below
above
equal
not_equal
```

---

## Add Default Client Lines

```java
LetHimYapApi.registerClientDefaultLines(
        "mymod.corruption.high",
        "Something feels wrong...",
        "I don't feel like myself.",
        "My thoughts feel twisted..."
);
```

These lines are added to `client_dialogue.toml` if the pool does not already exist.

Multiple mods can contribute lines to the same pool.

---

# Damage Pools

Damage pools react to incoming damage.

## Register or Merge a Damage Pool

```java
LetHimYapApi.registerOrMergeDamagePool(
        "mymod.damage.acid",
        1.0f,
        1.0,
        false
);
```

Parameters:

```text
id         = damage pool ID
minDamage  = minimum damage required
chance     = trigger chance from 0.0 to 1.0
important  = can become last words
```

---

## Add Exclusive Damage Types

```java
LetHimYapApi.addDamagePoolExclusives(
        "mymod.damage.acid",
        "mymod:acid"
);
```

If a damage pool has exclusives, it only triggers for those damage types.

---

## Add Excluded Damage Types

```java
LetHimYapApi.addDamagePoolExclusions(
        "damage.small",
        "minecraft:fall"
);
```

Excluded damage types cannot trigger that specific pool.

---

## Add Lines for the Damage Pool

```java
LetHimYapApi.registerClientDefaultLines(
        "mymod.damage.acid",
        "It burns!",
        "My skin is burning!",
        "What is this stuff?!"
);
```

---

# Global Damage Blacklists

Note that exclusive pools override these blacklists. This means you can exclude a damage source from all but (a) specific pool(s).

## Configurable Blacklist

```java
LetHimYapApi.addGlobalDamageBlacklist(
        "mymod:environmental_damage"
);
```

These entries are written to `server_pool_overrides.toml`.

Server owners can remove or edit them.

Use this when the blacklist is recommended, but not required.

---

## Hard Blacklist

```java
LetHimYapApi.addHardGlobalDamageBlacklist(
        "mymod:scripted_damage"
);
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

```java
LetHimYapApi.suppressDialogue(
        player,
        "mymod:unconscious",
        5,
        true
);
```

Parameters:

```text
player            = target player
key               = unique namespaced key
ticks             = duration
interruptCurrent  = whether to clear current speech
```

For active effects, call this every tick with a short duration like `5`.

---

## Clear a Suppression

```java
LetHimYapApi.clearDialogueSuppression(
        player,
        "mymod:unconscious"
);
```

---

## Check Suppression

```java
boolean suppressed =
        LetHimYapApi.isDialogueSuppressed(player);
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

```java
LetHimYapApi.addSpeechSlowdown(
        player,
        "mymod:groggy",
        100,
        3.0
);
```

This starts at `3x` slower and returns to normal over `100` ticks.

Multiple slowdowns can exist at once.

The highest active slowdown wins.

---

## Clear Speech Slowdown

```java
LetHimYapApi.clearSpeechSlowdown(
        player,
        "mymod:groggy"
);
```

---

# Adrenaline

Adrenaline reduces typewriter slowdown.

Addons can directly adjust adrenaline.

## Add Adrenaline

```java
LetHimYapApi.addAdrenaline(player, 25.0);
```

## Remove Adrenaline

```java
LetHimYapApi.removeAdrenaline(player, 25.0);
```

## Set Adrenaline

```java
LetHimYapApi.setAdrenaline(player, 0.0);
```

---

# Fear Events

Let Him Yap exposes fear settings so addons can match server configuration.

## Get Fear Radius

```java
double radius = LetHimYapApi.getFearEventRadius();
```

## Get Fear Cooldown

```java
int cooldownTicks = LetHimYapApi.getFearEventCooldownTicks();
```

Example:

```java
double radius = LetHimYapApi.getFearEventRadius();
double radiusSqr = radius * radius;

for (ServerPlayer player : level.players()) {
    if (player.distanceToSqr(x, y, z) <= radiusSqr) {
        LetHimYapApi.forceDialoguePool(
                player,
                "mymod.fear.creepy_noise",
                true,
                true,
                YapPriority.PAIN
        );
    }
}
```

---

# State Checks

## Is Let Him Yap Enabled?

```java
boolean enabled = LetHimYapApi.isEnabled();
```

## Are Event Dialogues Enabled?

```java
boolean eventsEnabled =
        LetHimYapApi.isEventDialoguesEnabled();
```

## Are Damage Reactions Enabled?

```java
boolean damageEnabled =
        LetHimYapApi.isDamageReactionsEnabled();
```

## Is The Player Speaking?

```java
boolean speaking =
        LetHimYapApi.isPlayerCurrentlySpeaking(player);
```

## Can This Priority Start?

```java
boolean canStart =
        LetHimYapApi.canPlayerStartDialogue(
                player,
                YapPriority.PAIN
        );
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