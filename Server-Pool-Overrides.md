# Server Pool Overrides

Server pool overrides control individual dialogue pools after they are registered.

This file is stored at:

```text id="nvz5w6"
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

```text id="vb1rj9"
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

# Pool Conditions

Dialogue pools now use a unified condition system.

Pools can contain:

* one condition
* multiple conditions
* no conditions at all

Conditions determine whether a pool is currently valid.

Example:

```text id="jlwmu4"
health below 40%
AND
hunger below 8
```

or:

```text id="t0ncl0"
temperature high
OR
thirst high
```

This allows addon pools and built-in pools to use the same runtime condition system.

---

# Condition Modes

Multiple conditions are combined using a condition mode.

Supported modes:

```text id="ljlwmq"
AND
OR
XOR
```

---

## `AND`

All conditions must match.

Example:

```text id="6hb1im"
low health
AND
low hunger
```

Both conditions must be true.

---

## `OR`

At least one condition must match.

Example:

```text id="mow7v5"
high temperature
OR
high thirst
```

Either condition can make the pool valid.

---

## `XOR`

Exactly one condition must match.

This is mainly useful for advanced addon logic.

---

# Normal Dialogue Pools

Normal dialogue pools appear under:

```toml id="6r1st0"
[pools]
```

Example:

```toml id="cd6h2y"
[pools.health.light]
enabled = true
weight = 10
tier = 1
important = true
forcedOnly = false
conditionMode = "AND"

[[pools.health.light.conditions]]
type = "healthPercent"
compare = "below_or_equal"
value = 80.0
```

---

## `enabled`

Controls whether this pool can be used.

```toml id="mxmxzc"
enabled = true
```

If set to `false`, the pool is disabled entirely.

This is useful if you want to remove a category without deleting client dialogue lines.

---

## `weight`

Controls how likely this pool is to be chosen compared to other eligible pools.

Higher weight means more likely.

Example:

```toml id="zr90x6"
weight = 50
```

A pool with weight `50` is more likely than a pool with weight `10`.

A weight of `0` means the pool cannot be randomly selected, though it may still be usable if forced.

---

## `tier`

Controls priority within the same pool group.

Only the best matching tier from each group is usually considered.

Example:

```text id="kx6qq0"
health.light       tier 1
health.hurt        tier 2
health.near_death  tier 3
```

If the player qualifies for multiple health pools, the highest matching tier wins.

This prevents weaker messages from being chosen when a more severe condition applies.

---

## `important`

Controls whether this pool can become last words.

```toml id="4i1vgs"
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

```toml id="5pl5mx"
forcedOnly = true
```

Forced-only pools are not selected by normal random dialogue.

Example:

```toml id="3vq3li"
[pools.air.drowning]
forcedOnly = true
```

This means drowning dialogue only appears when the air threshold forces it, not randomly while walking around.

---

## `conditionMode`

Controls how multiple conditions are combined.

Example:

```toml id="pjr53r"
conditionMode = "AND"
```

Supported values:

```text id="g0x2t5"
AND
OR
XOR
```

---

# Conditions

Conditions appear under:

```toml id="9ah9k4"
[[pools.<poolId>.conditions]]
```

Example:

```toml id="73mwrs"
[[pools.health.hurt.conditions]]
type = "healthPercent"
compare = "below_or_equal"
value = 40.0
```

Pools can contain multiple conditions.

---

## Built-In Condition Types

Common built-in condition types include:

```text id="lkk7ne"
health
healthPercent
hunger
air
always
nbtNumber
sourceNumber
```

Addon mods may also register additional condition source types dynamically.

---

## `compare`

Controls how the condition compares values.

Example:

```toml id="k0x5a9"
compare = "below_or_equal"
```

Supported values:

```text id="45ruq0"
below
below_or_equal
above
above_or_equal
equal
not_equal
```

---

## `value`

Numeric comparison target.

Example:

```toml id="j7kvjq"
value = 25.0
```

Meaning depends on the condition type.

Examples:

* health percentage
* raw health
* hunger level
* air supply
* temperature
* thirst
* addon-defined runtime values

---

# Source Conditions

`sourceNumber` conditions use runtime condition sources registered by addon mods.

Example:

```toml id="92ms1j"
[[pools.lethimsweat.cold_2.conditions]]
type = "sourceNumber"
source = "lethimsweat:body_temperature"
compare = "below_or_equal"
value = -50.0
```

Unlike older NBT integrations, source conditions evaluate directly against live runtime values.

This avoids:

* temporary NBT synchronization
* duplicated player data
* unnecessary compatibility storage

Examples of source-based addon systems:

* temperature
* thirst
* sanity
* corruption
* faction reputation

---

# Always Conditions

Always conditions are permanently valid.

Example:

```toml id="n9c7eg"
[[pools.ambient.idle.conditions]]
type = "always"
```

These are mainly useful for:

* ambient chatter
* idle thoughts
* low-priority neutral dialogue

Always pools should generally use low weights.

---

# Pool Groups

Pools are organized into groups internally.

Examples:

```text id="yc5k7n"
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

```toml id="npn8br"
[damagePools]
```

Example:

```toml id="jwrqk2"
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

```toml id="t16h3x"
enabled = true
```

---

## `minDamage`

Minimum damage required for this pool.

Example:

```toml id="f7pmw3"
minDamage = 4.0
```

If the player takes less than 4 damage, this pool is ignored.

When multiple damage pools match, the highest `minDamage` usually wins.

---

## `chance`

Chance for this damage reaction to actually trigger.

Range:

```text id="7f7ydp"
0.0 = never
1.0 = always
```

Example:

```toml id="8u7m9j"
chance = 0.65
```

means the pool has a 65% chance to trigger once selected.

---

## `important`

Controls whether this damage dialogue can become last words.

Most damage pools default to:

```toml id="n7s8r5"
important = false
```

This prevents short pain barks like `Ow!` from replacing more meaningful last words.

---

## `excludedDamageTypes`

Damage types that should never trigger this specific pool.

Example:

```toml id="jlwm1q"
excludedDamageTypes = ["minecraft:fall"]
```

This means the pool will not trigger from fall damage.

---

## `exclusiveDamageTypes`

Damage types that this pool is exclusively for.

Example:

```toml id="zjlwmx"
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

```toml id="o4ybr1"
[damagePools.damage.lava]
exclusiveDamageTypes = ["minecraft:lava"]
```

Even if lava is globally blacklisted from generic pain reactions, it can still trigger the dedicated lava pool.

This keeps generic pain dialogue quiet while allowing special reactions.

---

# Global Damage Blacklist

The global damage blacklist appears under:

```toml id="z4j62f"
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

```toml id="pj1jzw"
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

```text id="5m7hz0"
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

```toml id="49grr5"
[pools.hunger.peckish]
enabled = false
```

---

## Make Near-Death Dialogue Very Likely

```toml id="9u65li"
[pools.health.near_death]
weight = 1000000
```

---

## Disable Generic Small Fall Reactions

```toml id="rtvjlwm"
[damagePools.damage.small]
excludedDamageTypes = ["minecraft:fall"]
```

---

## Make Explosion Reactions Always Trigger

```toml id="hf31jq"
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