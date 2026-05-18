# Architecture

This page explains how Let Him Yap is structured internally and why certain design decisions exist.

This is mainly intended for:

* addon developers
* compatibility mod authors
* datapack/scripting developers
* advanced server owners

---

# Core Philosophy

Let Him Yap intentionally separates:

```text
WHEN dialogue happens
```

from:

```text
WHAT the player says
```

The server controls:

* conditions
* timing
* priorities
* interruption rules
* forced events
* damage reactions

The client controls:

* actual dialogue lines
* dialogue colors
* rendering preferences

This separation is the foundation of the entire mod.

---

# Why Dialogue Lines Are Client-Side

Dialogue text is stored in:

```text
config/lethimyap/client_dialogue.toml
```

This allows:

* player personality customization
* roleplay freedom
* language customization
* accessibility tweaks
* addon compatibility

without requiring servers to distribute dialogue packs.

The server never dictates exact personality.

Instead, it requests categories such as:

```text
health.hurt
damage.fire
event.wake_up
```

The client then chooses one configured line from that pool.

---

# Dialogue Pools

Pools are named dialogue categories.

Examples:

```text
health.light
health.near_death
damage.lava
event.insomnia_warning
```

Pools exist because they allow:

* server logic abstraction
* client customization
* addon interoperability
* runtime expansion

without hardcoding dialogue lines into gameplay logic.

---

# Pool Conditions

Dialogue pools now use a unified condition system.

Pools can contain:

* one condition
* multiple conditions
* no conditions at all

Conditions can be combined using:

```text
AND
OR
XOR
```

Examples:

```text
health below 40%
AND
hunger below 8
```

or:

```text
temperature high
OR
thirst high
```

This allows complex contextual dialogue behavior without hardcoded special-case logic.

---

# Condition Sources

Condition sources are the preferred modern addon integration system.

Instead of storing temporary compatibility values into synchronized player NBT, addons can expose runtime values directly through lightweight provider callbacks.

Example:

```java
LetHimYapApi.registerNumberConditionSource(
        "mymod:sanity",
        player -> (double) SanityApi.getSanity(player)
);
```

Pools can then evaluate directly against those values:

```java
LetHimYapApi.sourceNumberCondition(
        "mymod:sanity",
        "below_or_equal",
        25.0
)
```

This approach:

* avoids unnecessary NBT syncing
* avoids cluttering persistent player data
* keeps runtime values authoritative
* simplifies compatibility addons
* reduces synchronization overhead
* allows cleaner future expansion

NBT conditions are still fully supported when appropriate.

---

# Pool Groups and Tiers

Normal dialogue pools are grouped internally.

Example:

```text
Group: health

health.light       tier 1
health.hurt        tier 2
health.near_death  tier 3
```

Only the highest matching tier within a group is considered eligible.

This prevents weaker dialogue from overriding more severe conditions.

Example:

If a player qualifies for:

* `health.light`
* `health.hurt`
* `health.near_death`

only `health.near_death` is considered.

---

# Weighted Selection

After the best pool from each group is selected, weighted random selection chooses between them.

Example:

```text
health.near_death weight 100
hunger.starving   weight 20
```

Near-death dialogue is much more likely to trigger.

This creates:

* variety
* contextual weighting
* scalable addon behavior

without complicated scripting.

---

# Forced Dialogue

Some dialogue bypasses normal random pool selection.

Examples:

* drowning
* wake-up dialogue
* fear yelps
* `/yap`
* scripted addon events

These use:

* explicit pool forcing
* direct speech forcing
* dialogue priorities

---

# Client/Server Split

## Server Responsibilities

The server handles:

* dialogue conditions
* pool evaluation
* condition evaluation
* runtime condition sources
* timing
* cooldowns
* priorities
* interruption rules
* damage processing
* fear processing
* adrenaline
* speech slowdown
* suppression logic

## Client Responsibilities

The client handles:

* line selection
* rendering
* colors
* floating text visuals
* HUD positioning
* death screen placement
* underwater garbling
* local customization

This split minimizes:

* network traffic
* synchronization issues
* server-side personality enforcement

while maximizing player freedom.

---

# Dialogue Priorities

Dialogue uses a layered priority system.

```text
NORMAL
EVENT
PAIN
CRITICAL
```

Priority determines whether new dialogue can interrupt existing dialogue.

---

## NORMAL

Ambient/status dialogue.

Examples:

* hunger
* low health
* random thoughts

Lowest priority.

---

## EVENT

Forced contextual events.

Examples:

* wake-up dialogue
* eating dialogue
* `/yap`

Can interrupt normal dialogue.

---

## PAIN

Danger or panic dialogue.

Examples:

* damage reactions
* fear yelps
* drowning panic

Can interrupt event and normal dialogue.

---

## CRITICAL

Reserved for addon-controlled emergency overrides.

Can interrupt anything.

Should be used sparingly.

---

# Pain Dialogue

Pain dialogue is intentionally treated differently from normal dialogue.

Pain dialogue:

* interrupts aggressively
* bypasses some normal timing behavior
* is usually not considered important
* prioritizes responsiveness over readability

This keeps panic reactions feeling immediate.

---

# Important Dialogue

Important dialogue can become:

* saved last words
* interrupted last words

Examples:

* near-death thoughts
* emotional events
* important addon dialogue

Most short pain barks are intentionally not important.

---

# Dialogue Suppression

Suppression prevents a player from speaking entirely.

Used for:

* unconsciousness
* cutscenes
* stun effects
* magical silence
* scripted states

Suppressions are keyed:

```text
mymod:unconscious
mymod:cutscene
mymod:stunned
```

---

# Why Suppressions Are Keyed

Multiple mods may suppress dialogue simultaneously.

A single global suppression flag would create conflicts.

Keyed suppressions allow:

* independent ownership
* safe coexistence
* predictable cleanup
* addon compatibility

Dialogue only resumes once all active suppressions expire or are cleared.

---

# Speech Slowdowns

Speech slowdown is separate from suppression.

Instead of preventing speech entirely, it temporarily slows typewriter speed.

Examples:

* waking up
* fatigue
* confusion
* drug effects
* magical effects

Slowdowns are also keyed.

The highest active slowdown multiplier wins.

---

# Adrenaline

Adrenaline counteracts typewriter slowdown temporarily.

The system exists to make panic dialogue feel more responsive during combat.

Without adrenaline:

* near-death dialogue can become extremely slow

With adrenaline:

* combat reactions remain readable and reactive

Adrenaline:

* increases from damage
* decays over time
* reduces slowdown dynamically

---

# Damage Pools

Damage reactions are handled separately from normal dialogue pools.

This allows:

* environmental filtering
* exclusive reactions
* blacklist handling
* special damage behaviors

Examples:

* lava-only reactions
* lightning reactions
* explosion reactions

---

# Global Damage Blacklist

Some damage types should never trigger generic pain dialogue.

Examples:

* starvation
* freeze damage
* environmental tick damage

The global blacklist suppresses generic damage reactions.

However:

* exclusive damage pools can still trigger

This allows:

* quiet generic behavior
* specialized environmental reactions

at the same time.

---

# Runtime Pool Registration

Pools are registered dynamically at runtime.

This means addon mods can:

* add new dialogue systems
* add new condition sources
* add new damage reactions
* merge into existing pools
* contribute default dialogue lines

without modifying Let Him Yap itself.

Examples:

* temperature dialogue
* thirst dialogue
* corruption systems
* sanity systems
* faction systems

---

# Config Generation

Client dialogue config generation is merge-based.

When new pools appear:

* missing pools can be added automatically
* existing player customization is preserved whenever possible

Server pool override generation works similarly.

This allows addon mods to integrate cleanly into existing worlds.

---

# Why The System Is Structured This Way

The architecture is designed to support:

* vanilla immersion
* heavy survival modpacks
* multiplayer RP
* addon ecosystems
* player customization
* server-side control
* future expansion

without requiring:

* resource packs
* scripting engines
* hardcoded personalities
* server-distributed dialogue packs

The result is a dialogue framework rather than a fixed character system.