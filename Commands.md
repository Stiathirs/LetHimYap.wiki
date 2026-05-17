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

---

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

---

## `trigger`

Triggers a dialogue pool on yourself.

```mcfunction
/yap-debug trigger <pool>
```

Example:

```mcfunction
/yap-debug trigger health.near_death
```

The client selects a random line from that pool.

---

## `trigger_player`

Triggers a dialogue pool on another player.

```mcfunction
/yap-debug trigger_player <player> <pool>
```

Example:

```mcfunction
/yap-debug trigger_player Steve damage.fire
```

---

## `force`

Forces an exact dialogue line on yourself.

```mcfunction
/yap-debug force <message>
```

Example:

```mcfunction
/yap-debug force Something feels wrong here...
```

This bypasses client-side pool selection.

---

## `force_player`

Forces an exact dialogue line on another player.

```mcfunction
/yap-debug force_player <player> <message>
```

Example:

```mcfunction
/yap-debug force_player Alex Get behind me!
```

---

## `force_pain`

Forces pain-priority dialogue.

```mcfunction
/yap-debug force_pain <message>
```

Example:

```mcfunction
/yap-debug force_pain IT BURNS!
```

This uses pain interruption behavior.

Useful for testing:

* damage reactions
* fear yelps
* interruption logic
* priority behavior

---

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

---

# Pool IDs

Most debug commands use pool IDs.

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