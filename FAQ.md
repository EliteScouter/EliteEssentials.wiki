# Frequently Asked Questions

## General Questions

### What is EliteEssentials?

EliteEssentials is a server-side essentials mod for Hytale that provides teleportation commands (homes, warps, TPA, RTP, back, spawn), utility features (kits, economy, mail), and server management tools for survival multiplayer servers.

### What Hytale version is required?

EliteEssentials requires Hytale Server version 0.5.1 or higher (the plugin manifest declares the version range as `^0.5.1`, so any 0.5.x release works).

### Is EliteEssentials client-side or server-side?

EliteEssentials is entirely server-side. Players do not need to install anything to use the features.

### Does EliteEssentials work with other mods?

Yes, EliteEssentials is designed to work alongside other server mods. It uses standard Hytale APIs and does not modify core game behavior. It also integrates with VaultUnlocked for cross-plugin economy support.

## Installation

### Where do I put the mod file?

Place the `EliteEssentials.jar` file in your server's `mods` folder.

### How do I know if it installed correctly?

Check your server logs on startup. You should see messages like:
```
EliteEssentials is setting up...
EliteEssentials setup complete.
EliteEssentials started successfully!
```

### The mod is not loading, what should I check?

1. Verify the JAR file is in the correct `mods` folder
2. Check that your Hytale server version meets the requirements
3. Look for error messages in the server logs
4. Ensure the JAR file is not corrupted (re-download if needed)

## Commands

### Why does a command say "This command is disabled"?

The command has been disabled in `config.json`. To enable it, set `enabled: true` for that command section and run `/eliteessentials reload`.

### Why am I getting "You don't have permission"?

In Simple Mode (default):
- Check if the command requires Admin access
- Admins need OP status or `eliteessentials.admin.*` permission

In Advanced Mode:
- Verify you have the specific permission node for that command
- Check with your server admin about your permissions

### How do I make a command instant (no warmup)?

Set `warmupSeconds: 0` for that command in `config.json`:
```json
"homes": {
  "warmupSeconds": 0
}
```

### How do I remove cooldowns from a command?

Set `cooldownSeconds: 0` for that command in `config.json`:
```json
"rtp": {
  "cooldownSeconds": 0
}
```

### Can I disable specific commands?

Yes, set `enabled: false` for any command section:
```json
"rtp": {
  "enabled": false
}
```
Disabled commands still work for admins but are hidden from regular players.

## Homes

### How many homes can players have?

By default, 3 homes. This is controlled by `homes.maxHomes` in config.json.

In Advanced Mode, you can grant different limits via permissions:
- `eliteessentials.command.home.limit.5` for 5 homes
- `eliteessentials.command.home.limit.unlimited` for unlimited homes

### Can players have homes in different worlds?

Yes, homes store the world name and work across dimensions.

### What characters are allowed in home names?

Home names must be alphanumeric: letters (a-z, A-Z), numbers (0-9), underscore (_), and dash (-). Maximum 32 characters.

### Are home names case-sensitive?

No, home names are stored and matched case-insensitively. "Base", "BASE", and "base" all refer to the same home.

## Warps

### What is the difference between ALL and OP warps?

- **ALL** warps can be used by any player with warp permission
- **OP** warps can only be used by admins/OPs

### How do I create a warp for everyone?

```
/warpadmin create shopname
```
Warps default to ALL permission.

### How do I create an admin-only warp?

```
/warpadmin create adminarea
/warpsetperm adminarea op
```

### Can I change a warp's permission after creating it?

Yes, use `/warpsetperm <name> <all|op>` to update it.

## Teleport Requests (TPA)

### How long do TPA requests last?

By default, 30 seconds. Configure with `tpa.timeoutSeconds` in config.json.

### Can I have multiple pending requests?

Yes, you can receive multiple TPA requests from different players. `/tpaccept` accepts the most recent one, or you can open the TPA GUI to choose.

### What happens if I log out with a pending request?

The request is automatically cancelled when either player logs out.

## Random Teleport (RTP)

### RTP keeps failing to find a location, why?

Possible causes:
1. `maxRange` is too small for your world
2. `minSurfaceY` is too high for your terrain
3. Most of the world is water or unsuitable terrain

Try increasing `maxRange` or decreasing `minSurfaceY` in config.json.

### Can I set different RTP ranges per world?

Yes! Use the `worldRanges` option:
```json
"rtp": {
  "minRange": 100,
  "maxRange": 5000,
  "worldRanges": {
    "explore": {"minRange": 500, "maxRange": 10000},
    "hub": {"minRange": 50, "maxRange": 500}
  }
}
```

### Why do I take fall damage after RTP?

RTP includes invulnerability protection by default (5 seconds). If you are still taking damage:
1. Check that `invulnerabilitySeconds` is not set to 0
2. The protection may have expired before you landed

## Permissions

### What is the difference between Simple and Advanced mode?

- **Simple Mode** (default): Commands are either for Everyone or Admin only. No setup required.
- **Advanced Mode**: Full granular permission nodes for fine-tuned control. Requires LuckPerms or similar.

### How do I enable Advanced permissions?

Set `advancedPermissions: true` in config.json and reload. Then set up permissions using LuckPerms.

See the [LuckPerms Setup Guide](LuckPerms-Setup) for ready-to-use commands.

### Do I need a permission plugin?

For Simple Mode, no. For Advanced Mode, you need LuckPerms or Hytale's built-in permission system.

### What permission do admins need?

Admins need either:
- OP status (`hytale.command.op.*`)
- The `eliteessentials.admin.*` permission
- The `eliteessentials.admin` permission (without wildcard also works)

### Players can see warps but can't teleport to them

This is the warp permission system working as intended:
- `warp.list` - Can see the warp list/GUI
- `warp.use` - Can teleport to ALL public warps
- `warp.<name>` - Can teleport to ONLY that specific warp

Give players `warp.use` for all warps, or `warp.<name>` for specific warps.

### /eehelp shows no commands for a player

The player needs:
1. `eliteessentials.command.misc.eehelp` permission to use the command
2. Permissions for the commands they want to see listed

### How do I give VIP players more homes?

In Advanced Mode, use home limit permissions:
```
/lp group vip permission set eliteessentials.command.home.limit.10 true
```

### How do I let players bypass cooldowns?

Use bypass permissions:
```
/lp group vip permission set eliteessentials.command.tp.bypass.cooldown true
```

Or for specific commands:
```
/lp group vip permission set eliteessentials.command.tp.bypass.cooldown.rtp true
```

## Configuration

### How do I reload the config without restarting?

Run `/eliteessentials reload` as an admin.

### My config changes are not applying, why?

1. Make sure you saved the file
2. Run `/eliteessentials reload`
3. Check for JSON syntax errors in server logs
4. Validate your JSON with an online validator

### How do I reset to default configuration?

1. Stop the server
2. Delete `mods/EliteEssentials/config.json`
3. Start the server (a new default config will be generated)

### Can I translate all messages?

Yes, all 100+ player-facing messages are configurable in `messages.json`. See the [Placeholders](Placeholders) page for details.

## Economy

### How do I enable the economy system?

Set `"economy": { "enabled": true }` in config.json and reload.

### How do I charge players for commands?

Set costs in config.json:
```json
"homes": {
  "cost": 5.0,
  "setHomeCost": 25.0
},
"rtp": {
  "cost": 10.0
}
```

### How do VIP players bypass costs?

Give them the bypass permission:
```
/lp group vip permission set eliteessentials.bypass.cost true
```

Or for specific commands:
```
/lp group vip permission set eliteessentials.bypass.cost.rtp true
```

### Can I set different costs per group?

Yes! Use permission-based costs:
```
/lp group default permission set eliteessentials.cost.rtp.50 true
/lp group vip permission set eliteessentials.cost.rtp.10 true
```

### Can other mods use the economy?

Yes! Use the public API at `com.eliteessentials.api.EconomyAPI`:
```java
EconomyAPI.getBalance(playerUUID);
EconomyAPI.withdraw(playerUUID, amount);
EconomyAPI.deposit(playerUUID, amount);
```

### How do I use an external economy plugin?

Set `useExternalEconomy: true` in the economy config. This requires VaultUnlocked and another economy plugin (like Ecotale) to be installed.

## Mail System

### How does the mail system work?

Players can send mail to each other even when offline:
- `/mail send <player> <message>` - Send mail
- `/mail` or `/mail list` - View your mail
- `/mail read [number]` - Read a specific message
- `/mail clear` - Delete all mail

### Is there spam protection?

Yes, there's a configurable cooldown between sending mail to the same player (default: 30 seconds).

### What's the mailbox limit?

Default is 50 messages per player. Configure with `mail.maxMailPerPlayer`.

## PlayTime Rewards

### How do I set up playtime rewards?

1. Enable in config: `"playTimeRewards": { "enabled": true }`
2. Edit `playtime_rewards.json` to define rewards
3. Reload with `/ee reload`

### Can rewards run LuckPerms commands?

Yes! Rewards can execute LuckPerms commands like:
- `lp user {player} group set vip`
- `lp user {player} promote ranks`

### Will existing players get catch-up rewards?

By default, no. The `onlyCountNewPlaytime` option prevents a flood of rewards when enabling the system on an existing server.

## Aliases

### How do I create a command alias?

Use `/alias create <name> <command>`:
```
/alias create explore warp explore
```

Now `/explore` executes `/warp explore`.

### How do I make an alias silent (no teleport messages)?

Edit `aliases.json` and add `"silent": true`:
```json
{
  "explore": {
    "command": "warp explore",
    "permission": "everyone",
    "silent": true
  }
}
```

### Can I chain multiple commands in an alias?

Yes, use `;` to separate commands:
```
/alias create prep warp spawn; heal; fly
```

## Vanish

### How does vanish work?

`/vanish` hides you from other players:
- Hidden from player list
- Hidden from world map
- Fake leave message sent
- Persists across reconnects (configurable)

### Do vanished players show join/quit messages?

By default, no. Real join/quit messages are suppressed for vanished players, and fake messages are sent when toggling vanish.

## AFK

### How does AFK work?

`/afk` toggles your AFK status. When AFK, an `[AFK]` prefix appears before your name in the tab list. Moving automatically removes AFK status. There is also an auto-AFK feature that marks players as AFK after a configurable period of inactivity.

### Can I disable the AFK broadcast?

Yes, set `afk.broadcastAfk` to `false` in config.json to stop broadcasting when players go AFK or return.

### Does AFK affect playtime rewards?

By default, yes. When `afk.excludeFromRewards` is `true` (the default), AFK players do not accumulate reward time.

## Nicknames

### How do I enable nicknames?

Set `nick.enabled` to `true` in config.json and reload. Nicknames are disabled by default.

### Can players use colors in nicknames?

By default, anyone who can use `/nick` can use color codes. To restrict this, set `nick.requireColorPermission` to `true` and grant `eliteessentials.command.misc.nick.color` only to players who should have color access.

### How do I find a player's real name?

Use `/realname <nickname>` to look up who is behind a nickname. This requires the `eliteessentials.command.misc.nickname.lookup` permission.

## Bans

### How do I ban a player?

Use `/ban <player> [reason]` for a permanent ban, `/tempban <player> <time> [reason]` for a temporary ban, or `/ipban <player> [reason]` to ban their IP address.

### What time formats does /tempban support?

Use `s` for seconds, `m` for minutes, `h` for hours, `d` for days. Examples: `30m`, `2h`, `7d`.

### How do I unban a player?

Use `/unban <player>` to remove a regular ban, or `/unipban <player>` to remove an IP ban.

## Freeze

### How does freeze work?

`/freeze <player>` prevents a player from moving. Run the command again to unfreeze them. Useful for moderation situations like investigating a player.

## Group Chat

### How do I set a default group chat?

Use `/gcset <chat>` to set your preferred chat channel. After that, `/gc <message>` sends to that channel by default without needing to specify it each time. Use `/gcset` with no argument to see your current default.

### How do I spy on group chats?

Admins can use `/gcspy` to toggle spy mode. When enabled, you see all group chat messages from all channels, even ones you are not a member of.

## Flight Cost-Per-Minute

### How do I charge players for flight?

Set `fly.costPerMinute` to a value greater than 0 in config.json (requires economy enabled). Each `/fly` use charges the player and enables flight for `fly.costPerMinuteDurationSeconds` seconds (default 60). Flight auto-disables when time runs out.

### Can VIP players bypass the fly cost?

Yes, grant them the `eliteessentials.bypass.cost.fly` permission.

## Chat Formatting

### How do I customize chat formats per group?

Edit the `chatFormat` section in config.json:
```json
"chatFormat": {
  "enabled": true,
  "groupFormats": {
    "Admin": "&c[Admin] {player}&r: {message}",
    "VIP": "&6[VIP] {player}&r: {message}"
  }
}
```

### Can players use colors in chat?

By default, no. Enable with `allowPlayerColors: true` in the chatFormat config, or give players the `eliteessentials.chat.color` permission.

### What color codes are supported?

- Standard: `&0-9`, `&a-f`
- Formatting: `&l` (bold), `&o` (italic), `&r` (reset)
- Hex colors: `&#RRGGBB` (e.g., `&#FF5500`)
- Labeled links: `[display text](https://url)` (e.g., `[DISCORD](https://discord.gg/invite)`)

### How do I make clickable text that opens a URL?

Use the labeled link syntax: `[display text](url)`

For example, in your `discord.json`, `motd.json`, `rules.json`, `autobroadcast.json`, or `/broadcast` command:
```
&7Join our Discord: &b[CLICK HERE](https://discord.gg/yourlink)
```
This shows "CLICK HERE" in aqua as clickable text. When clicked, it opens the URL. Color codes work both outside and inside the brackets. Plain URLs like `https://discord.gg/xyz` are still auto-detected and clickable too.

## Troubleshooting

### Commands are not registering

Check server logs for registration errors. Common causes:
- Conflicting command names with other mods
- Missing dependencies
- Corrupted JAR file

### Players cannot use commands but admins can

This usually means:
- The command is disabled (admins bypass this)
- In Advanced Mode, players lack the permission node

### Server crashes on startup

1. Check for full error stack trace in logs
2. Verify Hytale server version compatibility
3. Try removing other mods to isolate the issue
4. Re-download EliteEssentials in case of corruption

### High memory usage

For servers with many players:
- Per-player data files help reduce memory usage
- Consider reducing `back.maxHistory`
- Periodically clean up inactive player data

## Feature Requests

### How do I request a new feature?

Open an issue on the [GitHub repository](https://github.com/EliteScouter/EliteEssentials/issues) with the "feature request" label.

## Admin UI Panel

### How do I open the admin panel?

Use `/eeadmin` in-game. You need admin status (OP or `eliteessentials.admin.*`) in simple mode, or the `eliteessentials.admin.adminui` permission in advanced mode.

### Can I give someone access to the admin panel without giving them full admin?

Yes, in advanced mode. Grant `eliteessentials.admin.adminui` to open the panel, then grant only the specific action permissions they need (e.g., `eliteessentials.admin.kick` for kick, `eliteessentials.admin.ban` for bans). They can browse the panel but will see "No Permission" for actions they lack permission for.

### Does the admin panel check the same permissions as chat commands?

Yes, each action in the panel checks its own permission node. For example, clicking "Ban" in the panel checks `eliteessentials.admin.ban`, the same permission required for the `/ban` chat command. One difference: the admin UI does not check the config "enabled" flag for features, so a ban action works even if `ban.enabled` is false in config.

### What is the Activity Log?

The Activity tab in the admin panel shows an audit trail of all admin actions (bans, kicks, mutes, warns, economy changes, etc.) performed through both the UI and chat commands. It stores up to 200 entries in `activity_log.json` or the `ee_activity_log` SQL table.

## SQL Database Storage

### How do I switch from JSON to SQL?

1. Set `storage.storageType` to `"sqlite"` (embedded) or `"mysql"` (external) in `config.json`
2. If using MySQL, configure the `mysql` connection settings (host, port, database, username, password)
3. Restart the server
4. Run `/eemigration sql` to transfer your existing JSON data to the SQL database
5. Run `/eemigration cleanup` to move old JSON files into a `backup/` folder

### What is the difference between SQLite and MySQL?

**SQLite** is an embedded database that runs inside the plugin. No external software needed. Good for single-server setups that want SQL performance and integrity over flat JSON files.

**MySQL/MariaDB** is an external database server. Required for multi-server networks where player data needs to be shared across servers.

> **Note on H2:** Older versions of EliteEssentials used H2 as the embedded SQL backend. H2 was replaced with SQLite in 2.0.6 (which auto-migrates H2 data) and removed entirely in 2.0.7. If you are upgrading from a pre-2.0.6 build that used H2, install 2.0.6 first so your data is migrated, then update to a current release.

### Do I need to create the database tables manually?

No. EliteEssentials creates all tables and indexes automatically on first startup. Schema versioning ensures future updates can migrate the database structure without manual intervention.

### Can I switch back to JSON after using SQL?

Yes. Set `storage.storageType` back to `"json"` and restart. Your original JSON files are not modified during migration, so they serve as a backup. However, any data changes made while using SQL will not be reflected in the JSON files.

### What happens if the database connection fails?

Read failures return safe defaults (null/empty) without crashing. Write failures are logged and retried on the next save cycle. If the database is completely unreachable on startup, the plugin falls back to JSON storage and logs an error.

### Can multiple servers share the same MySQL database?

Yes. Configure each server with the same MySQL connection settings. Use the same `tablePrefix` so they share tables. Player data is loaded fresh from the database on each join to avoid stale caches across servers.

### How do I configure the connection pool?

The `connectionPool` section under `mysql` controls HikariCP settings:
- `maximumPoolSize` (default 10) — max concurrent connections
- `minimumIdle` (default 2) — minimum idle connections kept open
- `connectionTimeout` (default 30000) — milliseconds to wait for a connection before timing out
