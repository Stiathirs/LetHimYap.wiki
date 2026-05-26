# Let Him Yap Wiki

Welcome to the official wiki for **Let Him Yap**.

Directly inspired by Casualties: Unknown, Let Him Yap is a Minecraft Forge mod that gives players dynamic spoken thoughts, reactions, panic responses, and customizable roleplay dialogue through a lightweight server/client dialogue system.

The mod is designed around three core ideas:

* **Immersion**
* **Player customization**
* **Addon compatibility**

Players customize *what* their character says.

Servers control *when* dialogue happens.

Addon mods can hook into the system through a public API.

---

# Core Features

## Dynamic Dialogue

Players can react to:

* low health
* hunger
* drowning
* damage
* fear events
* sleep deprivation
* waking up
* food quality

…and more.

## Typewriter Dialogue Rendering

Dialogue appears gradually using a configurable typewriter effect.

Speech speed dynamically changes based on:

* health
* adrenaline
* temporary slowdown effects
* addon-controlled modifiers

When underwater, dialogue becomes obscured to simulate muffled, garbled speech. This is negated by a helmet enchanted with Aqua Affinity, or if the player has the Water Breathing effect.

## Floating Overhead Speech

Dialogue appears:

* above the player's head
* on the HUD
* on the death screen as "last words"

Rendering behavior is highly configurable client-side.

## Fully Customizable Dialogue

Every player can customize:

* dialogue lines
* colors
* rendering positions
* visual behavior

through:

```text
config/lethimyap/client_dialogue.toml
```

---

# Server Configuration

Server owners can configure:

* timing
* typewriter behavior
* adrenaline
* sound behavior
* event reactions
* fear settings
* dialogue limits
* damage reactions

through:

```text
config/lethimyap/server_messages.toml
```

---

# Pool Overrides

Dialogue pools are runtime-driven and fully moddable.

Server owners can override:

* built-in pools
* compat mod pools
* addon pools
* damage reaction pools

through:

```text
config/lethimyap/server_pool_overrides.toml
```

This system works automatically with addon mods.

---

# Datapack Runtime Dialogue

Let Him Yap includes a runtime dialogue framework for datapacks and command systems.

Datapacks can:

* register runtime dialogue pools
* add conditional dialogue
* add custom dialogue lines
* create immersive scripted events
* synchronize multiplayer dialogue profiles

through:

```mcfunction
/yap-runtime
```

Runtime dialogue lines are stored separately per server/world to preserve player customization across different servers and modpacks.

---

# Addon API

Let Him Yap includes a public addon API for:

* forcing dialogue
* registering custom dialogue pools
* adding damage reactions
* dialogue suppression
* speech slowdowns
* adrenaline control
* fear event integration
* runtime pool registration

Main API file:

```text
com.lethimyap.api.LetHimYapApi
```

---

# Philosophy

Let Him Yap is intentionally designed to avoid:

* hardcoded personalities
* lore assumptions
* forced roleplay

Instead, the system acts as a flexible framework:

* lightweight for vanilla-style immersion
* expandable for survival mods
* powerful for roleplay packs
* safe for addon compatibility

The player decides what their character says, and the server decides when they say it.

This separation allows servers, modpacks, and addons to add immersive dialogue logic without overriding player expression.