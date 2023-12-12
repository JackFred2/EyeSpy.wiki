![A GIF showing the player pinging blocks and entities, with a flashing hazard ping on a creeper.](https://i.imgur.com/HgB8rsS.gif)

Players can ping blocks and entities within range, which will show to nearby players. This is done by pressing the 'Swap Item With Offhand' hotkey, default `F`. 

## Client Install

Version: 1.2.0+

Players can install Eye Spy locally to gain a dedicated keybind instead, default `Z`. This disables the swap hand override keybind for them.

# Single Press

A single press of this button will display a static highlight on the block or entity being looked at. This highlight will change colour depending on the target; for blocks, it will be a lightened version of the block's map colour, while for entities it will depend on the category of the mob. For example, vehicles will be light blue, while hostile mobs red.

# Double Press

Double pressing the button within a short time period will show a flashing red highlight on the given block or entity.

# Config

#### `$.ping.enabled`

Whether ping functionality is enabled.

- Options: `true`, `false`
- Default: `true`
- Commands:
  - `/eyespy config ping enabled` - Check if pinging is enabled.
  - `/eyespy config ping enabled <true|false>` - Change whether pinging is enabled.

#### `$.ping.requiresZoomIn`

Whether a player needs to be zoomed in to ping with a spyglass, or whether just holding one will allow functionality.

- Options: `true`, `false`
- Default: `true`
- Commands:
  - `/eyespy config ping requiresZoomIn` - Check if being zoomed in is required.
  - `/eyespy config ping requiresZoomIn <true|false>` - Change whether being zoomed in is required.

#### `$.ping.notifyRangeBlocks`

The maximum distance within which nearby players will also be shown the ping.

- Options: `[8, 256]`
- Default: `64`
- Commands:
  - `/eyespy config ping notifyRangeBlocks` - Check the current player notify range.
  - `/eyespy config ping notifyRangeBlocks <new range>` - Change the player notify range.

#### `$.ping.lifetimeTicks`

How long ping highlights will last, in game ticks.

- Options: `[60, 400]` [3 seconds, 20 seconds]
- Default: `160` (8 seconds)
- Commands:
  - `/eyespy config ping lifetimeTicks` - Check the current ping lifetime.
  - `/eyespy config ping lifetimeTicks <new range>` - Change the ping lifetime.

#### `$.ping.maxPings`

Version: 1.2.0+

The maximum amount of pings a given player can have out at a given time.

- Options: `[1, 32]`
- Default: `5` 
- Commands:
  - `/eyespy config ping maxPings` - Check the current maximum ping count.
  - `/eyespy config ping maxPings <new max>` - Change the current maximum ping count.

### Ping Text

![Text describing what was pinged, and their distance](https://i.imgur.com/9kHi72t.png)

Version: 1.3.0+

Pings can have text displayed above the target, showing the same information as the [[Rangefinder]] feature.

#### `$.ping.showDescriptionText`

Whether to show the description of the target (entity or block name) as a line of text on pings.

- Options: `true, false`
- Default: `false`
- Commands:
  - `/eyespy config ping showDescriptionText` - Check if description text is added to pings.
  - `/eyespy config ping showDescriptionText <true|false>` - Change whether description text is added to pings.

#### `$.ping.showDistanceText`

Whether to the distance from the player's eyes to the target is shown on pings.

- Options: `true, false`
- Default: `true`
- Commands:
  - `/eyespy config ping showDistanceText` - Check if the distance to the player is added to pings.
  - `/eyespy config ping showDistanceText <true|false>` - Change whether the distance to the player is added to pings.