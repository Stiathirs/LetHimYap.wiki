# Commands

Let Him Yap includes two commands:

```text
/yap
/yap-debug
```

`/yap` is intended for normal players.

`/yap-debug` is intended for testing, debugging, datapacks, and addon development.

---

# `/yap`

Client-side roleplay dialogue command.

```mcfunction
/yap <message>
```

Example:

```mcfunction
/yap I don't like the look of this place.
```

This sends dialogue through the normal Let Him Yap dialogue system.

The message:

* uses the player's configured dialogue color
* appears in floating overhead text
* appears on the HUD
* uses typewriter rendering
* obeys interruption rules
* obeys dialogue suppression rules
* uses `YapPriority.EVENT`

## Maximum Length

`/yap` obeys the server-configured maximum dialogue length.

Configured in:

```text
config/lethimyap/server_messages.toml
```

under:

```toml
[general]
maxDialogueLength = 120
```

Long messages are automatically truncated.

---

# `/yap-debug`

Operator-only debug and testing commands.

These commands are mainly intended for:

* testing dialogue pools
* debugging addon behavior
* scripting
* datapacks
* development

## `trigger`

Triggers the normal dialogue selection process for yourself.

```mcfunction
/yap-debug trigger
```

This does not target a specific pool.

Instead, it asks the server to choose from whatever pools are currently available for you, using the same pool selection logic used by normal gameplay.

Useful for testing:

* current pool eligibility
* pool weights
* pool tiers
* condition behavior
* ambient/random dialogue selection

## `trigger_player`

Triggers the normal dialogue selection process for another player.

```mcfunction
/yap-debug trigger_player <player>
```

Example:

```mcfunction
/yap-debug trigger_player Steve
```

This asks the server to choose from whatever pools are currently available for that player.

## `force`

Forces a dialogue selection from a specific pool on yourself.

```mcfunction
/yap-debug force <pool>
```

Example:

```mcfunction
/yap-debug force health.near_death
```

The client selects a random line from the given pool ID.

This is useful for testing whether a specific pool exists and has client-side dialogue lines.

## `force_player`

Forces a dialogue selection from a specific pool on another player.

```mcfunction
/yap-debug force_player <player> <pool>
```

Example:

```mcfunction
/yap-debug force_player Alex damage.fire
```

The target player's client selects a random line from the given pool ID.

## `force_pain`

Forces a dialogue selection from a specific pool as though through a damage event.

```mcfunction
/yap-debug force_pain <pool>
```

Example:

```mcfunction
/yap-debug force_pain damage.fire
```

This uses pain interruption behavior.

Useful for testing:

* damage reactions
* fear yelps
* interruption logic
* priority behavior
* last words behavior

## `say`

Directly sends debug dialogue.

```mcfunction
/yap-debug say <message>
```

Example:

```mcfunction
/yap-debug say Testing 1 2 3
```

Unlike `/yap`, this command:

* overrides the player's configured dialogue color
* is intended purely for debugging/testing
* bypasses normal player customization behavior

This command is mainly useful for:

* visual testing
* screenshots
* debugging rendering behavior

## `pools`

Lists registered pool IDs.

```mcfunction
/yap-debug pools
```

Useful for checking whether built-in, addon, or compatibility pools were registered correctly.

## `availablepools`

Lists the pools that are currently eligible for you.

```mcfunction
/yap-debug availablepools
```

This shows the pool IDs and weights that could be selected if normal dialogue triggered right now.

Useful for debugging:

* condition matching
* pool overrides
* weights
* tiers
* source conditions
* addon pools

## `damagepools`

Lists registered damage reaction pools.

```mcfunction
/yap-debug damagepools
```

This shows registered damage pools and their current settings.

Useful for debugging:

* damage reaction registration
* minimum damage values
* trigger chances
* excluded damage types
* exclusive damage types

## `poolstatus`

Lists detailed pool status for yourself.

```mcfunction
/yap-debug poolstatus
```

This shows all registered normal pools, including whether they match your current state and whether cooldowns allow them to trigger.

Useful for debugging:

* condition matching
* cooldown behavior
* group cooldowns
* pool tiers
* forced-only pools
* pool overrides

## `clearcooldowns`

Clears your Let Him Yap pool cooldowns.

```mcfunction
/yap-debug clearcooldowns
```

Useful for testing dialogue cooldown behavior without waiting for cooldowns to expire naturally.

## `clearcooldowns_player`

Clears another player's Let Him Yap pool cooldowns.

```mcfunction
/yap-debug clearcooldowns_player <player>
```

Example:

```mcfunction
/yap-debug clearcooldowns_player Steve
```

Useful for testing another player's dialogue cooldown behavior.

## `reload`

Reloads server-side Let Him Yap configs.

```mcfunction
/yap-debug reload
```

This reloads:

```text
config/lethimyap/server_messages.toml
config/lethimyap/server_pool_overrides.toml
```

Client dialogue config reloads automatically when edited.

---

# Pool IDs

Many debug commands use pool IDs.

Examples:

```text
health.light
health.hurt
health.near_death
damage.fire
damage.lava
event.wake_up
event.fear_yelp
```

Addon mods may add their own pools dynamically.

---

# Notes

* `/yap` is client-side.
* `/yap-debug` is server/operator-side.
* Suppressed players cannot use `/yap`.
* `/yap` respects player dialogue color preferences.
* `/yap-debug say` intentionally ignores player color preferences.
* Forced dialogue still obeys interruption rules unless using sufficiently high priority.
