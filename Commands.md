# Commands

All commands use the `/zpp` root command.

Commands that only display information are available to regular players. Changing settings, manual spawning, events, presets, and reloading require OP level 2.

When using the server console, omit the leading `/`.

## Basic commands

| Command | Description |
|---|---|
| `/zpp` | Show the current status |
| `/zpp help` | Show command help |
| `/zpp status` | Show the mod and wave status |
| `/zpp toggle` | Enable or disable the mod |
| `/zpp enabled <true\|false>` | Set the mod state |
| `/zpp day` | Show the current world day |
| `/zpp stats [player]` | Show kill statistics |
| `/zpp announcements <true\|false>` | Enable or disable announcements |

## Wave settings

| Command | Description |
|---|---|
| `/zpp dayspawn [amount]` | Set the number of daytime mobs per wave |
| `/zpp nightspawn [amount]` | Set the number of nighttime mobs per wave |
| `/zpp dayburn <true\|false>` | Enable or disable sunlight burning |
| `/zpp babies <true\|false>` | Allow baby variants |
| `/zpp babies chance <0..100>` | Set the baby variant chance |

Wave amounts range from `0` to `64`.

## Mob variants

| Command | Description |
|---|---|
| `/zpp variants` | Show the current mob variants |
| `/zpp variants list` | List mob variants and their weights |
| `/zpp variants <type> <weight>` | Change the weight of a default type |
| `/zpp variants add <entity_id> <weight>` | Add a registered mob |
| `/zpp variants remove <entity_id>` | Remove a mob from the list |

Default variants:

- `zombie`
- `drowned`
- `husk`
- `zombie_villager`

Weights range from `0` to `1000`. A weight of `0` disables a mob in random waves.

Example:

```mcfunction
/zpp variants zombie 65
/zpp variants drowned 10
/zpp variants husk 15
/zpp variants zombie_villager 10
/zpp variants add minecraft:skeleton 5
```

## Spawn settings

| Command | Range | Description |
|---|---:|---|
| `/zpp spawn interval <seconds>` | 2–3600 | Time between waves |
| `/zpp spawn cap <amount>` | 1–256 | Local ZPP mob limit |
| `/zpp spawn globalcap <amount>` | 1–4096 | Global loaded ZPP mob limit |
| `/zpp spawn distance <min> <max>` | 8–96 / 9–112 | Spawn distance |
| `/zpp spawn attempts <amount>` | 1–32 | Position search attempts |
| `/zpp spawn maxlight <0..15>` | 0–15 | Maximum block light |
| `/zpp spawn opensky <true\|false>` | — | Require open sky |
| `/zpp spawn grace <days>` | 0–365 | Initial grace period |
| `/zpp spawn cooldown <seconds>` | 0–3600 | Wave cooldown after player death |

## Manual spawning

```mcfunction
/zpp spawn <type> <amount>
/zpp spawn <type> <amount> <player>
```

The amount must be between `1` and `64`.

Examples:

```mcfunction
/zpp spawn zombie 5
/zpp spawn drowned 3 Steve
/zpp spawn minecraft:skeleton 4
```

Manual spawning ignores the grace period, death cooldown, and normal day/night amounts, but still respects mob caps, difficulty, `doMobSpawning`, and spawn placement checks.

## Day-based scaling

| Command | Description |
|---|---|
| `/zpp scaling <true\|false>` | Enable or disable scaling |
| `/zpp scaling days <days>` | Day when maximum scaling is reached |
| `/zpp scaling health <value>` | Maximum health bonus |
| `/zpp scaling damage <value>` | Maximum damage bonus |
| `/zpp scaling speed <value>` | Maximum speed bonus |
| `/zpp scaling natural <true\|false>` | Also scale naturally spawned mobs |

## Hordes

| Command | Description |
|---|---|
| `/zpp horde` | Show the current horde status |
| `/zpp horde enabled <true\|false>` | Enable the horde system |
| `/zpp horde every <days>` | Set the horde interval |
| `/zpp horde duration <seconds>` | Set the horde duration |
| `/zpp horde multiplier <value>` | Set the wave multiplier |
| `/zpp horde start [seconds]` | Start a horde manually |
| `/zpp horde stop` | Stop the current horde |

## Blood moons

| Command | Description |
|---|---|
| `/zpp bloodmoon` | Show the current blood moon status |
| `/zpp bloodmoon enabled <true\|false>` | Enable the blood moon system |
| `/zpp bloodmoon chance <0..100>` | Set the blood moon chance |
| `/zpp bloodmoon multiplier <value>` | Set the wave multiplier |
| `/zpp bloodmoon start` | Start a blood moon |
| `/zpp bloodmoon stop` | Stop the current blood moon |

## Presets

Built-in presets:

```mcfunction
/zpp preset casual
/zpp preset standard
/zpp preset hardcore
```

Saved preset management:

```mcfunction
/zpp preset list
/zpp preset save <name>
/zpp preset load <name>
/zpp preset delete <name>
```

## Configuration

```mcfunction
/zpp config
/zpp reload
```

`config` displays the path to the configuration file.

`reload` reloads `zpp.json` without restarting the server.
