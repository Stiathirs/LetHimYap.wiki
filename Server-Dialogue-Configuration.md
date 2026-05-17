# Server Dialogue Configuration

Server-side configuration controls the rules and timing behind dialogue.

This file controls **when** players speak, how often they speak, how fast dialogue types out, and how event-based dialogue behaves.

Server configuration is stored in:

```text
config/lethimyap/server_messages.toml
```

Unlike the client config, this file is controlled by the server.

Players do **not** customize this file individually on multiplayer servers.

---

# General Settings

```toml
[general]
enabled = true
maxDialogueLength = 120
```

## `enabled`

Master toggle for the dialogue system.

If set to `false`, Let Him Yap stops normal dialogue behavior.

## `maxDialogueLength`

Maximum number of characters allowed in a dialogue line.

Longer dialogue is automatically truncated.

Default:

```toml
maxDialogueLength = 120
```

If this value is set to `0` or lower, the mod falls back to its default value of `120`.

---

# Timing

```toml
[timing]
minTicksBetweenMessages = 400
maxTicksBetweenMessages = 1200
```

Controls how often random condition dialogue can happen.

Minecraft runs at 20 ticks per second.

Examples:

```text
400 ticks  = 20 seconds
1200 ticks = 60 seconds
```

The client chooses a random time between these two values.

This helps prevent every player from speaking at the same exact interval.

---

# Floating Text

```toml
[floating]
floatingMessageTicks = 80
floatingMessageDeathTicks = 60
floatingMessageFadeTicks = 20
```

## `floatingMessageTicks`

How long normal floating dialogue remains visible after being displayed.

## `floatingMessageDeathTicks`

How long interrupted death dialogue remains visible after the player dies.

## `floatingMessageFadeTicks`

How long the fade-out lasts near the end of the message display time.

---

# Typewriter Settings

```toml
[typewriter]
enabled = true
minDelayTicks = 1
maxDelayTicks = 7
healthSlowdownPower = 3.0
slowdownStartHealthPercent = 40.0
```

## `enabled`

Enables or disables the character-by-character typewriter effect.

If disabled, dialogue appears instantly.

## `minDelayTicks`

Fastest delay between characters.

## `maxDelayTicks`

Slowest delay between characters.

## `healthSlowdownPower`

Controls how aggressively low health slows down typing.

Higher values make slowdown more dramatic near death.

## `slowdownStartHealthPercent`

Health percentage where health-based slowdown begins.

Example:

```toml
slowdownStartHealthPercent = 40.0
```

means typing speed only starts slowing below 40% health.

---

# Adrenaline

```toml
[adrenaline]
enabled = true
max = 100.0
gainPerDamage = 6.0
decayPerTick = 0.05
maxSlowdownReduction = 0.85
```

Adrenaline temporarily reduces typewriter slowdown after taking damage.

## `enabled`

Enables or disables adrenaline.

## `max`

Maximum adrenaline value.

## `gainPerDamage`

How much adrenaline is gained per point of damage taken.

## `decayPerTick`

How quickly adrenaline fades each tick.

## `maxSlowdownReduction`

Maximum amount of typewriter slowdown adrenaline can reduce.

Example:

```toml
maxSlowdownReduction = 0.85
```

means adrenaline can reduce up to 85% of slowdown at maximum adrenaline.

---

# Sound

```toml
[sound]
enabled = true
volume = 1.5
pitchMin = 0.9
pitchMax = 1.15
```

Controls the small typewriter sound played as characters appear.

## `enabled`

Enables or disables typewriter sounds.

## `volume`

Volume of the typewriter sound.

The default value is tuned so the sound can be heard from up to roughly 24 blocks away.

## `pitchMin`

Minimum random pitch.

## `pitchMax`

Maximum random pitch.

Each typed character chooses a pitch between these two values.

---

# Death & Last Words

```toml
[death]
interruptEnabled = true
interruptSuffix = "-"
partialMinCharsToSave = 8
```

## `interruptEnabled`

If enabled, unfinished dialogue can be interrupted when the player dies.

Example:

```text
I don't feel so-
```

## `interruptSuffix`

Text added when dialogue is cut off.

Default:

```toml
interruptSuffix = "-"
```

## `partialMinCharsToSave`

Minimum number of visible characters required before interrupted dialogue can become last words.

This prevents useless last words like:

```text
-
```

or very short fragments.

---

# Event Settings

```toml
[events]
damageReactionsEnabled = true
eventDialoguesEnabled = true
neutralFoodDialogueChance = 0.5
insomniaWarningsEnabled = true
insomniaWarningTicks = 60000
insomniaRepeatTicks = 6000
fearEventRadius = 8.0
fearEventCooldownTicks = 100
forcedAirMessagesEnabled = true
forcedAirThreshold = 120
```

---

## `damageReactionsEnabled`

Enables or disables pain dialogue from taking damage.

This affects damage reaction pools such as:

```text
damage.small
damage.medium
damage.heavy
damage.lethal
damage.fire
damage.lava
damage.lightning
damage.explosion
```

Damage pool details are controlled separately in:

```text
config/lethimyap/server_pool_overrides.toml
```

---

## `eventDialoguesEnabled`

Enables or disables event-based dialogue.

This includes things like:

* waking up
* eating food
* fear yelps
* insomnia warnings

---

## `neutralFoodDialogueChance`

Chance for neutral food dialogue to trigger after eating ordinary food.

Value range:

```text
0.0 = never
1.0 = always
```

Example:

```toml
neutralFoodDialogueChance = 0.5
```

means neutral food dialogue has a 50% chance to trigger.

---

## `insomniaWarningsEnabled`

Enables or disables insomnia warning dialogue.

---

## `insomniaWarningTicks`

How long a player must go without sleeping before insomnia warnings can begin.

Default:

```toml
insomniaWarningTicks = 60000
```

At 20 ticks per second, this is 50 minutes.

---

## `insomniaRepeatTicks`

How often insomnia warnings can repeat after the first warning.

Default:

```toml
insomniaRepeatTicks = 6000
```

At 20 ticks per second, this is 5 minutes.

---

## `fearEventRadius`

Radius, in blocks, for fear reactions caused by events such as explosions or lightning.

Example:

```toml
fearEventRadius = 8.0
```

---

## `fearEventCooldownTicks`

Cooldown between fear reactions.

Default:

```toml
fearEventCooldownTicks = 100
```

At 20 ticks per second, this is 5 seconds.

---

## `forcedAirMessagesEnabled`

Enables or disables forced drowning/low-air dialogue.

Unlike normal random dialogue, low-air dialogue can be forced when the player reaches the configured air threshold.

---

## `forcedAirThreshold`

Air level where forced drowning dialogue can trigger.

Default:

```toml
forcedAirThreshold = 120
```

Vanilla Minecraft has a default max Air level of 300.

---

# What This File Does Not Control

This file does **not** control:

* the actual dialogue lines players say
* each player's dialogue color
* HUD position
* overhead text scale
* last words screen position
* individual pool weights or damage pool filters

Those are handled by:

```text
config/lethimyap/client_dialogue.toml
config/lethimyap/server_pool_overrides.toml
```

---

# Recommended Editing Tips

* Restart the server after changing this file.
* Keep timing values above `0`.
* Use `server_pool_overrides.toml` for individual pool tuning.
* Use `client_dialogue.toml` for actual dialogue text.
* If a setting behaves strangely, delete the generated config and let it regenerate.
