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

Players can modify the dialogues provided by the datapack. They can run

```mcfunction
/yap-config server
```

for a link to open the file containing the respective dialogues.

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
