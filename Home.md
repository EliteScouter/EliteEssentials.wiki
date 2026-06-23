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
- [LuckPerms Setup](LuckPerms-Setup)
- [Admin UI Panel](Admin-UI)
- [Placeholders](Placeholders)
- [Data Storage](Data-Storage)
- [Chat Formatting](Chat-Formatting)
- [FAQ](FAQ)

## Features Overview

EliteEssentials provides a comprehensive set of features for Hytale servers:

### Teleportation System
- **Home System** - Players can set, teleport to, and manage multiple named home locations with clickable GUI
- **Warps** - Server-wide warp points with clickable GUI, descriptions, and permission-based access control
- **Player Warps** - Players can create, share, and teleport to each other's warp locations with public/private visibility, per-group limits, and GUI
- **Random Teleport (RTP)** - Teleport to random safe locations with water/lava avoidance and per-world ranges
- **Teleport Requests** - Request to teleport to players (`/tpa`) or request them to you (`/tpahere`)
- **Back Command** - Return to your previous location (including death location)
- **Spawn** - Teleport to the world spawn point with per-world spawn support, multi-spawn (nearest/random), and first-join spawn
- **Top** - Teleport to the highest block at your position

### Server Utilities
- **Kit System** - Configurable item kits with clickable GUI, cooldowns, one-time restrictions, command execution on claim, per-rank cooldown overrides, inventory space checking, and admin/console give (`/kit <player> <kit>`)
- **God Mode** - Toggle invincibility for admins
- **Heal** - Restore full health
- **Flight** - Toggle creative flight with adjustable speed (`/fly` and `/flyspeed`), optional cost-per-minute for paid flight
- **Console Support** - `/repair`, `/heal`, `/god`, `/fly`, `/flyspeed`, `/clearinv`, `/rtp`, `/spawn`, `/warp`, and `/kit` can target specific players from console or NPCs (e.g. `/spawn <player>`, `/warp <warpname> <player>`, `/kit <player> <kit>`)
- **Vanish** - Hide from other players with fake join/leave messages
- **Repair** - Repair items in hand or all items
- **Inventory Viewer** - View and optionally modify other players' inventories (`/invsee`)
- **Private Messaging** - Send private messages with `/msg` and `/reply`
- **Communication** - MOTD system with color codes, placeholders, and clickable URLs
- **Per-World MOTDs** - Configure unique welcome messages for each world
- **Rules** - Display server rules with color formatting
- **Discord** - Display server discord info with clickable invite link
- **Broadcast** - Send server-wide announcements
- **Auto Broadcast** - Automatic scheduled announcements with multi-line support
- **Clear Inventory** - Clear all items from inventory (admin)
- **Trash** - Open a disposal window to permanently delete unwanted items
- **Help Command** - `/eehelp` shows commands based on player permissions
- **Player Info** - `/seen` shows player join date, last seen, and play time; `/joindate` and `/playtime` with separate self/others permissions; `/playerinfo` for detailed player stats
- **Nearby Players** - `/near` (alias `/nearby`) lists online players within a configurable radius, sorted closest first with distances in blocks
- **AFK System** - Toggle AFK status with `/afk`, auto-AFK on inactivity, tab list prefix, broadcast notifications, excluded from sleep percentage count
- **Nickname System** - Set display nicknames with `/nick`, look up real names with `/realname`, optional color/formatting permissions

### Chat & Communication
- **Group-Based Chat Formatting** - Customize chat appearance by player group with priority system
- **LuckPerms Prefix/Suffix** - Display LuckPerms prefixes and suffixes in chat with `{prefix}`, `{suffix}`, `{group}` placeholders
- **PlaceholderAPI Integration** - Use placeholders from other plugins, and provide EE placeholders to other plugins
- **Group Chat Channels** - Private chat channels for groups, permission-based access, or range-limited proximity chat
- **Default Group Chat** - Set your preferred chat channel with `/gcset` so `/gc` sends there by default
- **Group Chat Spy** - Admins can monitor all group chat channels with `/gcspy`
- **Join Messages** - Customizable join messages with first-join tracking
- **Quit Messages** - Customizable leave messages
- **Death Messages** - Customizable death messages with killer and cause information (fully configurable in messages.json)
- **Player Colors** - Optional color code support in player chat
- **Clear Chat** - Admin command to clear chat for all players (`/clearchat`)
- **Ignore System** - Block messages from specific players with `/ignore`

### Economy System (Optional)
- **Wallet** - View and manage player balances
- **Pay** - Transfer money between players
- **Baltop** - Leaderboard of richest players
- **Eco** - Admin economy management commands
- **Command Costs** - Charge players for using teleport commands
- **Permission-Based Costs** - Different costs per group via permissions
- **Economy API** - Public API for other mods to integrate
- **VaultUnlocked Integration** - Cross-plugin economy support (provider or consumer)

### Mail System
- **Offline Mail** - Send messages to players even when they're offline
- **Login Notifications** - Players are notified of unread mail on login
- **Spam Protection** - Cooldown between sending mail to the same player
- **Mailbox Limits** - Configurable max messages per player

### PlayTime Rewards
- **Repeatable Rewards** - Trigger every X minutes of playtime (e.g., hourly bonus)
- **Milestone Rewards** - One-time rewards at specific playtime thresholds
- **LuckPerms Integration** - Execute group/permission/track commands via API
- **Economy Integration** - Grant currency rewards automatically
- **Custom Messages** - Configurable messages per reward
- Works without LuckPerms installed

### Protection & Security
- **Spawn Protection** - Protect spawn area from building/breaking, PvP, and all damage
- **Per-World Spawn Protection** - Each world with `/setspawn` is protected
- **Ban System** - Permanent bans (`/ban`), temporary bans (`/tempban`), and IP bans (`/ipban`) with reasons
- **Freeze** - Freeze players in place for moderation (`/freeze`)
- **Mute** - Prevent players from chatting (`/mute`)
- **Warning System** - `/warn`, `/warnings`, `/clearwarnings` with optional auto-punish (ban/tempban) at configurable threshold
- **IP History** - Player IP addresses are tracked with timestamps for moderation and alt detection

### Permission System
- **Simple Mode** - Commands are either available to Everyone or Admin only
- **Advanced Mode** - Full granular permission nodes for fine-tuned access control
- **Bypass Permissions** - Allow specific players to bypass cooldowns, warmups, and costs
- **Permission-Based Limits** - Home limits, warp limits, and cooldowns per group
- **LuckPerms Integration** - Full support for LuckPerms permission management

### Admin UI Panel
- **Graphical Dashboard** - Full admin panel accessible via `/eeadmin` command
- **Player Management** - View online players, kick, heal, freeze, teleport from the UI
- **Ban/Mute/Warn Management** - Ban, tempban, IP ban, mute, and warn players through the panel
- **Server Stats** - Live TPS, memory, uptime, and player count
- **Activity Log** - Audit trail of all admin actions (bans, kicks, mutes, economy changes, etc.)
- **Economy Management** - Check, set, add, remove player balances with top balance leaderboard
- **Teleport Management** - View, teleport to, and delete warps and spawns
- **Player Data Viewer** - Look up player homes, back history, and kit claims with management actions
- **Granular Permissions** - Each action in the panel checks its own permission node

### Command Aliases
- **Custom Aliases** - Create shortcut commands (e.g., `/explore` -> `/warp explore`)
- **Command Chains** - Execute multiple commands with one alias
- **Silent Mode** - Suppress teleport messages for cleaner experience

### SQL Database Storage
- **Three storage backends** - JSON (default), SQLite (embedded), or MySQL/MariaDB (external)
- **Zero-setup SQLite** - Embedded database with no external software required
- **Multi-server MySQL** - Share player data across multiple servers
- **`/eemigration sql` command** - Migrate existing JSON data to SQL, `/eemigration cleanup` to move old files into backup/
- **Automatic schema management** - Tables created on first startup with versioned migrations
- **Async writes** - SQL writes on background thread, in-memory cache for online players
- **Graceful shutdown** - Pending writes flushed before connection pool closes

### Full Localization
- All 500+ player-facing messages are configurable
- Color code support throughout
- Hex color support (&#RRGGBB format)

## Quick Start

1. Download the latest release from [CurseForge](https://www.curseforge.com/hytale/mods/eliteessentials)
2. Place the JAR file in your server's `mods` folder
3. Start your server to generate the default configuration
4. Edit `mods/EliteEssentials/config.json` to customize settings
5. Use `/eliteessentials reload` to apply changes without restarting

## Requirements

- Hytale Server version 0.5.1 or higher (compatible with 0.5.x via SemverRange)

## Support

If you encounter issues or have questions:
- Check the [FAQ](FAQ) page
- Open an issue on [GitHub](https://github.com/EliteScouter/EliteEssentials/issues)

## License

EliteEssentials is open source software. See the repository for license details.
