# Server Pool Overrides

Server pool overrides control individual dialogue pools after they are registered.

This file is stored at:

```text
config/lethimyap/server_pool_overrides.toml
```

Unlike `server_messages.toml`, this file is generated from whatever pools currently exist.

That includes:

* built-in Let Him Yap pools
* damage reaction pools
* addon mod pools
* compatibility mod pools

This file is mainly for server owners and modpack makers who want to tune how dialogue behaves without editing code.

---

# What Are Pools?

A pool is a named dialogue category.

Examples:

```text
health.light
health.hurt
hunger.starving
air.drowning
damage.fire
damage.lava
```

The server decides which pool should trigger.

The client decides what exact line to say from that pool.

---

# Normal Dialogue Pools

Normal dialogue pools appear under:

```toml
[pools]
```

Example:

```toml
[pools.health.light]
enabled = true
weight = 10
tier = 1
important = true
forcedOnly = false
```

---

## `enabled`

Controls whether this pool can be used.

```toml
enabled = true
```

If set to `false`, the pool is disabled entirely.

This is useful if you want to remove a category without deleting client dialogue lines.

---

## `weight`

Controls how likely this pool is to be chosen compared to other eligible pools.

Higher weight means more likely.

Example:

```toml
weight = 50
```

A pool with weight `50` is more likely than a pool with weight `10`.

A weight of `0` means the pool cannot be randomly selected, though it may still be usable if forced.

---

## `tier`

Controls priority within the same pool group.

Only the best matching tier from each group is usually considered.

Example:

```text
health.light       tier 1
health.hurt        tier 2
health.near_death  tier 3
```

If the player qualifies for multiple health pools, the highest matching tier wins.

This prevents weaker messages from being chosen when a more severe condition applies.

---

## `important`

Controls whether this pool can become last words.

```toml
important = true
```

Important dialogue may be saved if:

* the player finishes saying it
* the player dies while saying it
* the dialogue is interrupted after enough characters appear

Pain barks are usually not important.

Near-death thoughts usually are.

---

## `forcedOnly`

Controls whether a pool can only trigger through forced logic.

```toml
forcedOnly = true
```

Forced-only pools are not selected by normal random dialogue.

Example:

```toml
[pools.air.drowning]
forcedOnly = true
```

This means drowning dialogue only appears when the air threshold forces it, not randomly while walking around.

---

# Pool Groups

Pools are organized into groups internally.

Examples:

```text
health
hunger
air
```

Within a group, the highest matching tier is selected.

Then weighted selection chooses between the best eligible pools from different groups.

Example:

If the player is both hurt and hungry, the server may choose between:

* best matching health pool
* best matching hunger pool

using their weights.

---

# Damage Pools

Damage reaction pools appear under:

```toml
[damagePools]
```

Example:

```toml
[damagePools.damage.medium]
enabled = true
minDamage = 4.0
chance = 0.85
important = false
excludedDamageTypes = []
exclusiveDamageTypes = []
```

Damage pools are used when the player takes damage.

---

## `enabled`

Controls whether this damage reaction pool can trigger.

```toml
enabled = true
```

---

## `minDamage`

Minimum damage required for this pool.

Example:

```toml
minDamage = 4.0
```

If the player takes less than 4 damage, this pool is ignored.

When multiple damage pools match, the highest `minDamage` usually wins.

---

## `chance`

Chance for this damage reaction to actually trigger.

Range:

```text
0.0 = never
1.0 = always
```

Example:

```toml
chance = 0.65
```

means the pool has a 65% chance to trigger once selected.

---

## `important`

Controls whether this damage dialogue can become last words.

Most damage pools default to:

```toml
important = false
```

This prevents short pain barks like `Ow!` from replacing more meaningful last words.

---

## `excludedDamageTypes`

Damage types that should never trigger this specific pool.

Example:

```toml
excludedDamageTypes = ["minecraft:fall"]
```

This means the pool will not trigger from fall damage.

---

## `exclusiveDamageTypes`

Damage types that this pool is exclusively for.

Example:

```toml
exclusiveDamageTypes = ["minecraft:lava"]
```

If this list is not empty, the pool can only trigger from listed damage types.

This is useful for special reactions such as:

* fire
* lava
* lightning
* explosions

---

# Exclusive Damage Pools

Exclusive damage pools are checked before the global damage blacklist.

This means a globally blacklisted damage type can still trigger a dedicated exclusive pool.

Example:

```toml
[damagePools.damage.lava]
exclusiveDamageTypes = ["minecraft:lava"]
```

Even if lava is globally blacklisted from generic pain reactions, it can still trigger the dedicated lava pool.

This keeps generic pain dialogue quiet while allowing special reactions.

---

# Global Damage Blacklist

The global damage blacklist appears under:

```toml
[globalDamageBlacklist]
damageTypes = [
    "minecraft:freeze",
    "minecraft:starve",
    "minecraft:wither"
]
```

Damage types in this list do not trigger generic damage reaction dialogue.

This is useful for environmental or survival damage that should not constantly produce normal pain barks.

---

# Global Blacklist vs Exclusive Pools

The blacklist only suppresses generic damage pools.

It does not block matching exclusive damage pools.

Example:

```toml
[globalDamageBlacklist]
damageTypes = ["minecraft:lava"]

[damagePools.damage.lava]
exclusiveDamageTypes = ["minecraft:lava"]
```

In this setup:

* generic pain dialogue will not trigger from lava
* the dedicated lava pool can still trigger

---

# Addon Pools

Addon mods can register new pools at runtime.

When they do, those pools can appear in this file automatically.

Examples:

```text
lethimsweat.cold_1
lethimsweat.hot_3
lethimdrink.thirst.dehydrated
mymod.corruption.high
```

Server owners can tune addon pools the same way as built-in pools.

---

# Missing or New Pools

If an addon adds a new pool:

* Let Him Yap can add it to this file automatically
* existing custom settings are preserved when possible
* deleting this file regenerates the current pool list

If a pool no longer exists:

* old config entries may remain harmlessly
* they simply do nothing

---

# When To Delete This File

Delete and regenerate this file if:

* new addon pools are not showing up
* you updated Let Him Yap and want new defaults
* you want to reset all pool tuning
* damage pools changed after an update

The file will regenerate when the server starts.

---

# Common Examples

## Disable a Pool

```toml
[pools.hunger.peckish]
enabled = false
```

---

## Make Near-Death Dialogue Very Likely

```toml
[pools.health.near_death]
weight = 1000000
```

---

## Disable Generic Small Fall Reactions

```toml
[damagePools.damage.small]
excludedDamageTypes = ["minecraft:fall"]
```

---

## Make Explosion Reactions Always Trigger

```toml
[damagePools.damage.explosion]
chance = 1.0
exclusiveDamageTypes = [
    "minecraft:explosion",
    "minecraft:player_explosion"
]
```

---

# Important Notes

* This file controls pool behavior, not dialogue text.
* Dialogue text is controlled by `client_dialogue.toml`.
* Global blacklist only blocks generic damage reactions.
* Exclusive damage pools can still trigger for blacklisted damage types.
* Addon mods can add pools dynamically.
* Server owners can safely tune addon pools here.
