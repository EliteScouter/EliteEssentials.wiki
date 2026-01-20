# EliteEssentials Wiki

Welcome to the official wiki for **EliteEssentials**, a server-side essentials mod for Hytale that provides essential teleportation and utility commands for survival multiplayer servers.

**Author:** EliteScouter  
**Mod URL:** [https://github.com/EliteScouter/EliteEssentials](https://github.com/EliteScouter/EliteEssentials)  
**Wiki URL:** [https://github.com/EliteScouter/EliteEssentials/wiki](https://github.com/EliteScouter/EliteEssentials/wiki)

## Table of Contents

- [Getting Started](Getting-Started)
- [Commands](Commands)
- [Configuration](Configuration)
- [Permissions](Permissions)
- [Placeholders](Placeholders)
- [Data Storage](Data-Storage)
- [FAQ](FAQ)

## Features Overview

EliteEssentials provides a comprehensive set of features for Hytale servers:

### Teleportation System
- **Home System** - Players can set, teleport to, and manage multiple named home locations
- **Warps** - Server-wide warp points with permission-based access control
- **Random Teleport (RTP)** - Teleport to random safe locations with water/lava avoidance
- **Teleport Requests** - Request to teleport to players (`/tpa`) or request them to you (`/tpahere`)
- **Back Command** - Return to your previous location (including death location)
- **Spawn** - Teleport to the world spawn point with spawn protection

### Server Utilities
- **Kit System** - Configurable item kits with GUI, cooldowns, and one-time restrictions
- **God Mode** - Toggle invincibility for admins
- **Heal** - Restore full health
- **Flight** - Toggle creative flight with adjustable speed (`/fly` and `/flyspeed`)
- **Top** - Teleport to the highest block at your position
- **Private Messaging** - Send private messages with `/msg` and `/reply`
- **Communication** - MOTD system with color codes, placeholders, and clickable URLs
- **Rules** - Display server rules with color formatting
- **Discord** - Display server discord info with clickable invite link
- **Broadcast** - Send server-wide announcements
- **Auto Broadcast** - Automatic scheduled announcements with multi-line support
- **Clear Inventory** - Clear all items from inventory (admin)
- **Group-Based Chat Formatting** - Customize chat appearance by player group with priority system
- **Join Messages** - Customizable join messages with first-join tracking
- **Sleep Percentage** - Configure what percentage of players must sleep to skip the night
- **Death Messages** - Customizable death messages with killer and cause information
- **Spawn Protection** - Protect spawn area from building/breaking, PvP, and all damage
- **Full Localization** - All 60+ player-facing messages are configurable

### Permission System
- **Simple Mode** - Commands are either available to Everyone or Admin only
- **Advanced Mode** - Full granular permission nodes for fine-tuned access control
- **Bypass Permissions** - Allow specific players to bypass cooldowns and warmups

## Quick Start

1. Download the latest release from the [releases page](https://github.com/EliteScouter/EliteEssentials/releases)
2. Place the JAR file in your server's `mods` folder
3. Start your server to generate the default configuration
4. Edit `mods/EliteEssentials/config.json` to customize settings
5. Use `/eliteessentials reload` to apply changes without restarting

## Requirements

- Hytale Server version 2026.1.0 or higher

## Support

If you encounter issues or have questions:
- Check the [FAQ](FAQ) page
- Open an issue on [GitHub](https://github.com/EliteScouter/EliteEssentials/issues)

## License

EliteEssentials is open source software. See the repository for license details.
