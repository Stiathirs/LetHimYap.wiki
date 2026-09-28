# Datapacks

Let Him Yap supports runtime dialogue pools through commands.

This allows datapacks to:

* add custom dialogue pools
* add custom dialogue lines
* create conditional dialogue
* create immersive scripted events
* integrate with vanilla commands/NBT

without writing a Java mod.

Note that runtime pools aren't as powerful as modded pools. If you need more advanced functionality, you'll need to create a mod instead.

---

# How do clients modify the dialogues?

Players can modify the dialogues provided by the datapack. They can modify them with the Server Dialogue button in the config menu.

Note that you must be connected to a single-player world or server to edit its corresponding dialogues. The button is disabled on the main menu.

---

# Runtime Pools

Runtime pools are temporary server-side dialogue pools created through commands.

They:

* exist only while the server is running
* are rebuilt on `/reload`
* are not written into server configs
* can sync default lines to clients automatically

This system is primarily intended for:

* datapacks
* command block systems
* adventure maps
* lightweight customization

---

# Runtime Pool Commands

All runtime commands use:

```mcfunction
/yap-runtime
```

Operator permission level 2 is required.

## Registering An Always Pool

Always pools are always eligible for dialogue selection.

Example:

```mcfunction
/yap-runtime pool always mypack.thoughts.idle mypack.thoughts 1 20 true false
```

Arguments:

```text
<poolId>
<group>
<tier>
<weight>
<important>
<forcedOnly>
```

Example breakdown:

```text
poolId     = mypack.thoughts.idle
group      = mypack.thoughts
tier       = 1
weight     = 2
important  = true
forcedOnly = false
```

## Registering An NBT Number Pool

NBT number pools compare a numeric NBT value.

Example:

```mcfunction
/yap-runtime pool nbt_number mypack.slot.slot6 mypack.slot 1 4 true false Root.SelectedItemSlot equal 6
```

Arguments:

```text
<poolId>
<group>
<tier>
<weight>
<important>
<forcedOnly>
<nbtPath>
<compare>
<value>
```

### NBT Paths

NBT paths should begin with:

```text
Root.
```

Examples:

```text
Root.SelectedItemSlot
Root.Health
Root.Air
Root.ForgeData.custom_value
Root.ForgeCaps.examplemod:data.value
```

## Comparison Modes

Supported comparison modes:

```text
equal
not_equal
above
above_or_equal
below
below_or_equal
```

Examples:

```text
equal 6
below 25
above_or_equal 10
```

## Adding Dialogue Lines

Runtime pools do not automatically contain dialogue lines.

Add lines using:

```mcfunction
/yap-runtime line add <poolId> <line>
```

Example:

```mcfunction
/yap-runtime line add mypack.slot.slot6 This slot feels lucky.
```

Multiple lines can be added:

```mcfunction
/yap-runtime line add mypack.slot.slot6 I switched to slot 7.
yap-runtime line add mypack.slot.slot6 This slot feels lucky.
yap-runtime line add mypack.slot.slot6 I've selected the seventh slot. I feel lucky.
```

Clients randomly select from these lines.


## Bonus Tip!

Remember that you can always use

```mcfunction
/yap-debug force_player <player> <poolId>
```

to forcefully trigger dialogue. Useful for events in an adventure map.

---

# Runtime Pool Cooldowns

Runtime datapack pools can optionally define cooldown ranges.

Cooldown-aware runtime commands:

```mcfunction
/yap-runtime pool always_cooldown ...
/yap-runtime pool nbt_number_cooldown ...
```

These behave the same as the normal runtime pool commands, but additionally let you configure

* normal dialogue cooldowns
* forced dialogue cooldowns

from their default values.

## `always_cooldown`

Registers an always-valid runtime pool with custom cooldowns.

```mcfunction
/yap-runtime pool always_cooldown <id> <group> <tier> <weight> <important> <forcedOnly> <cooldownMinTicks> <cooldownMaxTicks> <forcedCooldownMinTicks> <forcedCooldownMaxTicks>
```

Example:

```mcfunction
/yap-runtime pool always_cooldown mypack.ambient.idle mypack.ambient 0 2 false false 6000 12000 0 0
```

This creates an ambient pool with:

```text
normal cooldown = 6000-12000 ticks
forced cooldown = disabled
```

## `nbt_number_cooldown`

Registers an NBT-number condition pool with custom cooldowns.

```mcfunction
/yap-runtime pool nbt_number_cooldown <id> <group> <tier> <weight> <important> <forcedOnly> <nbtPath> <compare> <value> <cooldownMinTicks> <cooldownMaxTicks> <forcedCooldownMinTicks> <forcedCooldownMaxTicks>
```

Example:

```mcfunction
/yap-runtime pool nbt_number_cooldown mypack.sanity.low mypack.sanity 1 20 true false ForgeData.mypack_sanity below 25 3600 7200 0 0
```

This creates a sanity dialogue pool with a random cooldown between:

```text
3-6 minutes
```

after normal selection.

## Cooldown Behavior

Normal cooldowns apply to random dialogue selection.

Forced cooldowns apply only to forced dialogue.

These cooldowns don't interact with each other.

Higher-tier pools within the same group may bypass lower-tier cooldowns.

---

# Multiplayer Dialogue Profiles

Runtime dialogue lines are stored separately from the player's global dialogue config.

Server-specific dialogue files are stored in:

```text
config/lethimyap/multiplayer/
```

Each server/world receives its own profile folder.

Example:

```text
config/lethimyap/multiplayer/play.example.com_a1b2c3d4/
```

This allows:

* per-server personalities
* per-server roleplay styles
* datapack-specific dialogue customization

without modifying the player's global dialogue config.

---

# Runtime Pool Reload Behavior

Runtime pools are temporary.

When the server reloads:

```mcfunction
/reload
```

runtime pools are cleared and rebuilt from datapacks.

Datapacks should therefore register their runtime pools from:

```text
load.json
```

or other reload-triggered function systems.

---

# Recommended Usage

Runtime dialogue is best suited for:

* RPG datapacks
* horror/adventure maps
* immersive survival packs
* vanilla+ roleplay systems
* scripted events
* faction systems
* sanity/corruption systems
* custom player states

without requiring Java mod development.

---

# Notes

* Runtime pools are server-side.
* Runtime dialogue lines sync automatically to clients.
* Existing customized client dialogue is preserved whenever possible.
* Runtime dialogue lines are stored separately per server/world.
* Runtime pools are not written into normal server configs.
* Runtime pools are rebuilt on reload.
