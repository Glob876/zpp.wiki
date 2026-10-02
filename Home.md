# Zombie Apocalipse++

Zombie Apocalipse++ is a server-side mod for creating a configurable zombie apocalypse.

The mod adds extra mob waves around players, hordes, blood moons, day-based mob scaling, kill statistics, and many gameplay settings.

## Supported versions

- Minecraft 1.21.1 + Fabric
- Minecraft 1.20.1 + Fabric
- Minecraft 1.21.1 + NeoForge

ZPP is installed only on the server. Players do not need the mod on their clients.

## Quick start

1. Install the required loader and Java version.
2. Put the mod into the server's `mods/` folder.
3. Start the server.
4. Run:

```mcfunction
/zpp toggle
/zpp status
```

ZPP is disabled by default.

## Main features

- Day and night mob waves.
- Configurable mob types and wave sizes.
- Hordes and blood moons.
- Health, damage, and speed scaling by world day.
- Custom mobs by registry ID.
- Difficulty presets.
- Spawn and kill statistics.
- Configuration changes without restarting the server.

Each world's settings are stored in its `zpp.json` file.

See [Commands](Commands.md) for the complete command reference.
