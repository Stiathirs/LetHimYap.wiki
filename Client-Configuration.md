# Client Configuration

Client-side configuration controls:

* dialogue lines
* dialogue colors
* HUD rendering
* floating text rendering
* death screen positioning

All client configuration is stored in:

```text
config/lethimyap/client_dialogue.toml
```

You can edit the file with the config menu in-game. Run

```mcfunction
/yap-config
```
to open the in-game config menu. You can also open it through the Mods menu.

Servers may add content through datapacks. These appear in the Server Dialogue menu.

**Note:** For the sake of consistency, the actual contents of the file will be referenced. However, everything mentioned on this page can be changed in the in-game config menu.

Client configs are entirely local to each player.

Servers do **not** control:

* dialogue text
* colors
* HUD positioning
* overhead rendering

This is intentional so players can customize their own character personality and presentation.

# Dialogue Color

```toml
[client]
dialogueColor = "white"
```

Controls the color of:

* HUD dialogue
* overhead floating text
* death screen last words

Valid colors:

```text
white
red
gold
yellow
green
aqua
blue
purple
```

Invalid colors default to `white`.

---

# HUD & Floating Text Rendering

```toml
[rendering]
hudAnchor = "bottom"
hudEdgeDistance = 68
overheadYOffset = 0.75
overheadScale = 0.025
```

## `hudAnchor`

Controls where HUD dialogue anchors on the screen.

Valid values:

* `"top"`
* `"bottom"`

---

## `hudEdgeDistance`

Distance from the selected screen edge.

Examples:

```toml
hudAnchor = "bottom"
hudEdgeDistance = 68
```

places dialogue above the hotbar.

```toml
hudAnchor = "top"
hudEdgeDistance = 24
```

places dialogue near the top of the screen.

---

## `overheadYOffset`

Controls how high floating dialogue appears above the player.

Higher values move the text upward.

Example:

```toml
overheadYOffset = 0.85
```

This will move it slightly higher above the name tag.

---

## `overheadScale`

Controls floating text size.

Lower values:

* smaller text
* less screen clutter

Higher values:

* larger text
* easier long-distance readability

---

# Last Words Positioning

```toml
[lastWords]
anchor = "center"
offset = -20
```

Controls the position of death screen "last words."

---

## `anchor`

Valid values:

* `"center"`
* `"top"`
* `"bottom"`

---

## `offset`

Controls vertical offset. If last words overlap other elements, you may need to adjust this value.

Behavior:

* positive values move downward
* negative values move upward

Example:

```toml
offset = -20
```

moves the text slightly upward from center.

---

# Dialogue Pools

Dialogue lines are organized into named pools.

Example:

```toml
[pools.health.light]
messages = [
    "I'm a bit beat up.",
    "Ow... I need to watch myself."
]
```

The server requests a pool ID.

The client selects one configured line from that pool.

This means:

* servers control *when* dialogue happens
* players control *what* their character says

---

# Pool Structure

Pool IDs follow a hierarchical naming style:

```text
health.light
health.hurt
damage.fire
event.wake_up
```

Addon mods may also add their own pools.

---

# Missing Pools

If a pool does not exist client-side:

* the player simply says nothing
* no errors occur
* addon compatibility remains safe

This allows players to:

* remove dialogue categories they dislike
* completely rewrite dialogue tone
* selectively disable immersion categories

---

# Important Notes

## Client Configs Are Personal

Changing dialogue lines only affects:

* your own character
* your own client

Other players continue using their own dialogue configs.

---

## Pools Are Runtime Expandable

Addon mods can automatically add:

* new pools
* new default lines
* new categories

without replacing the player's config.

---

## Config Generation

The config automatically generates:

* when joining a world
* when new addon pools are registered

Existing custom messages are preserved whenever possible.