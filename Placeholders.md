# Placeholders

EliteEssentials supports placeholders in all configurable messages. This allows for dynamic, context-aware messages and full localization support.

## PlaceholderAPI Integration

EliteEssentials integrates with PlaceholderAPI (PAPI) for Hytale, allowing cross-plugin placeholder support.

### Using External Placeholders

When PlaceholderAPI is installed, you can use placeholders from other plugins in your chat format:

```json
"groupFormats": {
  "default": "{prefix}{player}{suffix}&r: {message} &7[%vault_eco_balance%]"
}
```

Config option: `chatFormat.placeholderapi` (default: true) - Toggle PAPI processing

### EliteEssentials Placeholders for Other Plugins

Other plugins can use these EliteEssentials placeholders:

| Placeholder | Description |
|-------------|-------------|
| `%eliteessentials_balance%` | Player's wallet balance |
| `%eliteessentials_economy_enabled%` | Whether economy is enabled |
| `%eliteessentials_currency_name%` | Currency name |
| `%eliteessentials_god%` | Whether player is in god mode |
| `%eliteessentials_vanished%` | Whether player is vanished |
| `%eliteessentials_homes_num%` | Number of homes player has |
| `%eliteessentials_homes_max%` | Max homes player can have |
| `%eliteessentials_homes_names%` | Comma-separated list of home names |
| `%eliteessentials_all_kits_num%` | Total number of kits |
| `%eliteessentials_allowed_kits_names%` | Kits player can access |
| `%eliteessentials_kit_<id>_cooldown%` | Cooldown remaining for a kit |
| `%eliteessentials_all_warps_num%` | Total number of warps |
| `%eliteessentials_allowed_warps_names%` | Warps player can access |
| `%eliteessentials_warp_<name>_coords%` | Coordinates of a warp |

## Using Placeholders

Placeholders are wrapped in curly braces: `{placeholder}`

Example:
```json
"onCooldown": "You must wait {seconds} seconds before using this command again."
```

## Available Placeholders

### General Placeholders

| Placeholder | Description | Example |
|-------------|-------------|---------|
| `{player}` | Player name | `Steve` |
| `{seconds}` | Time in seconds | `30` |
| `{time}` | Formatted time | `5m 30s` |
| `{name}` | Home/warp/kit name | `base` |
| `{count}` | Current count | `2` |
| `{max}` | Maximum allowed | `3` |
| `{location}` | Formatted coordinates | `X: 100, Y: 64, Z: -200` |
| `{world}` | World name | `default` |
| `{attempts}` | Number of attempts | `10` |
| `{list}` | Comma-separated list | `shop, spawn, arena` |
| `{permission}` | Permission level | `all` or `op` |
| `{value}` | Input value | `invalid` |
| `{sleeping}` | Players sleeping | `3` |
| `{needed}` | Players needed | `5` |
| `{balance}` | Player balance | `1500.00` |
| `{amount}` | Transaction amount | `100` |
| `{currency}` | Currency name | `coins` |
| `{cost}` | Command cost | `50` |
| `{rank}` | Leaderboard rank | `1` |
| `{kit}` | Kit name | `starter` |
| `{reward}` | Reward name | `Hourly Bonus` |
| `{date}` | Formatted date | `2026-01-15` |
| `{preview}` | Message preview | `Hey, want to...` |
| `{number}` | Mail number | `3` |
| `{total}` | Total count | `10` |
| `{unread}` | Unread count | `5` |
| `{message}` | Message content | `Hello!` |
| `{killer}` | Killer name | `Zombie` |
| `{server}` | Server name | `My Server` |
| `{playercount}` | Online players | `15` |
| `{speed}` | Fly speed | `50` |
| `{group}` | Group name / LuckPerms primary group | `Admin` |
| `{groups}` | Available groups | `admin, vip` |
| `{description}` | Warp description | `Welcome!` |
| `{prefix}` | LuckPerms prefix | `[Admin] ` |
| `{suffix}` | LuckPerms suffix | ` (Staff)` |

### Time and Date Placeholders (Chat Format Only)

In chat format strings, `{time}` and `{date}` render the current clock time and date:

| Placeholder | Description | Example |
|-------------|-------------|---------|
| `{time}` | Current time, using `chatFormat.timeFormat` | `14:35` |
| `{date}` | Current date, using `chatFormat.dateFormat` | `2026-08-01` |

Configured under `chatFormat` in `config.json`:

| Option | Default | Description |
|--------|---------|-------------|
| `timeFormat` | `HH:mm` | Java DateTimeFormatter pattern for `{time}` |
| `dateFormat` | `yyyy-MM-dd` | Java DateTimeFormatter pattern for `{date}` |
| `timeZone` | `""` | Zone ID for both, e.g. `America/New_York`. Empty uses the server's zone |

```json
"groupFormats": {
  "default": "&8[&7{time}&8] &7{player}&r: {message}"
}
```

Note that `{time}` in the general table above is a *duration* (`5m 30s`) used by cooldown and playtime messages. The clock-time meaning applies only to chat format strings, which never use the duration form. See [Chat Formatting](Chat-Formatting) for details.

### LuckPerms Placeholders (Chat Format Only)

These placeholders work in chat format strings and require LuckPerms:

| Placeholder | Alias | Description |
|-------------|-------|-------------|
| `%luckperms_prefix%` | `{prefix}` | Player's LuckPerms prefix |
| `%luckperms_suffix%` | `{suffix}` | Player's LuckPerms suffix |
| `%luckperms_primary_group%` | `{group}` | Player's primary group |

**Example chat format using LuckPerms placeholders:**
```json
"groupFormats": {
  "admin": "{prefix}{player}{suffix}&r: {message}",
  "default": "&7{player}&r: {message}"
}
```

**Setting prefixes in LuckPerms:**
```
/lp group admin meta setprefix 100 "&c[Admin] "
/lp group vip meta setsuffix 50 " &6[VIP]"
```

## Complete Message Reference

### General Messages

| Message Key | Default Value | Placeholders |
|-------------|---------------|--------------|
| `prefix` | `[EliteEssentials] ` | None |
| `noPermission` | `You don't have permission to use this command.` | None |
| `playerNotFound` | `Player '{player}' is not online.` | `{player}` |
| `commandDisabled` | `This command is disabled.` | None |
| `onCooldown` | `You must wait {seconds} seconds before using this command again.` | `{seconds}` |
| `warmupStarted` | `Teleporting in {seconds} seconds. Don't move!` | `{seconds}` |
| `warmupCancelled` | `Teleport cancelled - you moved!` | None |
| `warmupCountdown` | `Teleporting in {seconds}...` | `{seconds}` |
| `teleportInProgress` | `You already have a teleport in progress!` | None |
| `couldNotGetPosition` | `Could not get your position.` | None |

### TPA Messages

| Message Key | Default Value | Placeholders |
|-------------|---------------|--------------|
| `tpaRequestSent` | `Teleport request sent to {player}.` | `{player}` |
| `tpaRequestReceived` | `{player} wants to teleport to you.` | `{player}` |
| `tpaRequestInstructions` | `Type /tpaccept to accept or /tpdeny to deny.` | None |
| `tpaSelfRequest` | `You cannot teleport to yourself.` | None |
| `tpaAlreadyPending` | `You already have a pending request to this player.` | None |
| `tpaNoPending` | `You have no pending teleport requests.` | None |
| `tpaExpired` | `Teleport request has expired.` | None |
| `tpaPlayerOffline` | `{player} is no longer online.` | `{player}` |
| `tpaAccepted` | `Teleport request accepted! {player} will teleport to you shortly.` | `{player}` |
| `tpaAcceptedRequester` | `{player} accepted your teleport request!` | `{player}` |
| `tpaRequesterWarmup` | `Teleporting to {player} in {seconds} seconds... Stand still!` | `{player}`, `{seconds}` |
| `tpaDenied` | `Teleport request from {player} denied.` | `{player}` |
| `tpaDeniedRequester` | `{player} denied your teleport request.` | `{player}` |

### TPAHERE Messages

| Message Key | Default Value | Placeholders |
|-------------|---------------|--------------|
| `tpahereRequestSent` | `Teleport request sent to {player}. They will teleport to you if they accept.` | `{player}` |
| `tpahereRequestReceived` | `{player} wants you to teleport to them.` | `{player}` |
| `tpahereAcceptedTarget` | `Teleporting to {player}...` | `{player}` |
| `tpahereAcceptedRequester` | `{player} accepted your request and is teleporting to you!` | `{player}` |

### TPHERE Messages

| Message Key | Default Value | Placeholders |
|-------------|---------------|--------------|
| `tphereSuccess` | `Teleported {player} to your location.` | `{player}` |
| `tphereTeleported` | `You have been teleported to {player}.` | `{player}` |
| `tphereSelf` | `You cannot teleport yourself to yourself!` | None |

### Home Messages

| Message Key | Default Value | Placeholders |
|-------------|---------------|--------------|
| `homeNoHomes` | `You have no homes set. Use /sethome to create one.` | None |
| `homeListHeader` | `Your homes ({count}/{max}):` | `{count}`, `{max}` |
| `homeNotFound` | `Home '{name}' not found.` | `{name}` |
| `homeNoHomeSet` | `You don't have a home set. Use /sethome first.` | None |
| `homeTeleported` | `Teleported to home '{name}'.` | `{name}` |
| `homeWarmup` | `Teleporting to home '{name}' in {seconds} seconds... Stand still!` | `{name}`, `{seconds}` |
| `homeSet` | `Home '{name}' has been set!` | `{name}` |
| `homeLimitReached` | `You have reached your home limit ({max}).` | `{max}` |
| `homeInvalidName` | `Invalid home name.` | None |
| `homeDeleted` | `Home '{name}' has been deleted.` | `{name}` |
| `homeRenamed` | `Home renamed to '{name}'.` | `{name}` |
| `homeNameTaken` | `A home named '{name}' already exists.` | `{name}` |
| `cannotSetHomeInInstance` | `You cannot set a home in a temporary instance world!` | None |

### Warp Messages

| Message Key | Default Value | Placeholders |
|-------------|---------------|--------------|
| `warpNoWarps` | `No warps available.` | None |
| `warpListHeader` | `Available warps: ` | None |
| `warpNotFound` | `Warp '{name}' not found. Available: {list}` | `{name}`, `{list}` |
| `warpNoPermission` | `You don't have permission to use this warp.` | None |
| `warpTeleported` | `Teleported to warp '{name}'.` | `{name}` |
| `warpWarmup` | `Teleporting to warp '{name}' in {seconds} seconds... Stand still!` | `{name}`, `{seconds}` |
| `warpCreated` | `Created warp '{name}' for {permission} at {location}.` | `{name}`, `{permission}`, `{location}` |
| `warpUpdated` | `Updated warp '{name}' for {permission} at {location}.` | `{name}`, `{permission}`, `{location}` |
| `warpDeleted` | `Deleted warp '{name}'.` | `{name}` |
| `warpLimitReached` | `Warp limit reached! ({count}/{max})` | `{count}`, `{max}` |
| `cannotSetWarpInInstance` | `You cannot set a warp in a temporary instance world!` | None |

### Back Messages

| Message Key | Default Value | Placeholders |
|-------------|---------------|--------------|
| `backNoLocation` | `No previous location to go back to.` | None |
| `backTeleported` | `Teleported to your previous location.` | None |
| `backWarmup` | `Teleporting back in {seconds} seconds... Stand still!` | `{seconds}` |

### Spawn Messages

| Message Key | Default Value | Placeholders |
|-------------|---------------|--------------|
| `spawnNoSpawn` | `No spawn point set. An admin must use /setspawn first.` | None |
| `spawnTeleported` | `Teleported to spawn!` | None |
| `spawnWarmup` | `Teleporting to spawn in {seconds} seconds... Stand still!` | `{seconds}` |

### RTP Messages

| Message Key | Default Value | Placeholders |
|-------------|---------------|--------------|
| `rtpSearching` | `Searching for a safe location...` | None |
| `rtpPreparing` | `Preparing random teleport... Stand still for {seconds} seconds!` | `{seconds}` |
| `rtpTeleported` | `Teleported to {location}.` | `{location}` |
| `rtpTeleportedWorld` | `Teleported to {location} in world {world}.` | `{location}`, `{world}` |
| `rtpFailed` | `Could not find a safe location after {attempts} attempts. Try again.` | `{attempts}` |

### Economy Messages

| Message Key | Default Value | Placeholders |
|-------------|---------------|--------------|
| `walletBalance` | `Your balance: {balance} {currency}` | `{balance}`, `{currency}` |
| `walletBalanceOther` | `{player}'s balance: {balance} {currency}` | `{player}`, `{balance}`, `{currency}` |
| `walletSet` | `Set {player}'s balance to {balance}.` | `{player}`, `{balance}` |
| `walletAdded` | `Added {amount} to {player}'s wallet. New balance: {balance}` | `{amount}`, `{player}`, `{balance}` |
| `walletRemoved` | `Removed {amount} from {player}'s wallet. New balance: {balance}` | `{amount}`, `{player}`, `{balance}` |
| `walletInvalidAmount` | `Invalid amount. Must be a positive number.` | None |
| `walletInsufficientFunds` | `{player} doesn't have enough funds.` | `{player}` |
| `paySent` | `Sent {amount} to {player}.` | `{amount}`, `{player}` |
| `payReceived` | `Received {amount} from {player}.` | `{amount}`, `{player}` |
| `payInvalidAmount` | `Amount must be greater than 0.` | None |
| `payMinimum` | `Minimum payment is {amount}.` | `{amount}` |
| `paySelf` | `You cannot pay yourself.` | None |
| `payInsufficientFunds` | `Insufficient funds. Your balance: {balance}` | `{balance}` |
| `baltopHeader` | `=== Richest Players ===` | None |
| `baltopEntry` | `{rank}. {player} - {balance}` | `{rank}`, `{player}`, `{balance}` |
| `baltopYourBalance` | `Your balance: {balance}` | `{balance}` |
| `costCharged` | `-{cost} {currency}` | `{cost}`, `{currency}` |
| `costInsufficientFunds` | `Insufficient funds. Cost: {cost} {currency}, Balance: {balance} {currency}` | `{cost}`, `{currency}`, `{balance}` |

### Mail Messages

| Message Key | Default Value | Placeholders |
|-------------|---------------|--------------|
| `mailEmpty` | `You have no mail.` | None |
| `mailSent` | `Mail sent to {player}.` | `{player}` |
| `mailReceived` | `You received new mail from {player}! Type /mail read to view.` | `{player}` |
| `mailSendSelf` | `You cannot send mail to yourself.` | None |
| `mailPlayerNotFound` | `Player '{player}' has never joined this server.` | `{player}` |
| `mailOnCooldown` | `Please wait {seconds} seconds before sending mail to this player again.` | `{seconds}` |
| `mailRecipientFull` | `{player}'s mailbox is full.` | `{player}` |
| `mailMessageTooLong` | `Message too long. Maximum {max} characters.` | `{max}` |
| `mailListHeader` | `=== Your Mail ({count} total, {unread} unread) ===` | `{count}`, `{unread}` |
| `mailListEntry` | `{status}{number}. {date} {player}: {preview}` | `{status}`, `{number}`, `{date}`, `{player}`, `{preview}` |
| `mailReadHeader` | `=== Mail {number}/{total} ===` | `{number}`, `{total}` |
| `mailReadFrom` | `From: {player} on {date}` | `{player}`, `{date}` |
| `mailReadContent` | `{message}` | `{message}` |
| `mailNotFound` | `Mail not found.` | None |
| `mailCleared` | `Cleared {count} mail messages.` | `{count}` |
| `mailClearedRead` | `Cleared {count} read mail messages.` | `{count}` |
| `mailDeleted` | `Mail deleted.` | None |
| `mailNotifyLogin` | `You have {count} unread mail message(s). Type /mail to view.` | `{count}` |

### Kit Messages

| Message Key | Default Value | Placeholders |
|-------------|---------------|--------------|
| `kitNoKits` | `No kits are available.` | None |
| `kitNotFound` | `Kit not found.` | None |
| `kitNoPermission` | `You don't have permission to use this kit.` | None |
| `kitOnCooldown` | `This kit is on cooldown. {time} remaining.` | `{time}` |
| `kitAlreadyClaimed` | `You have already claimed this one-time kit.` | None |
| `kitClaimed` | `You received the {kit} kit!` | `{kit}` |

### Vanish Messages

| Message Key | Default Value | Placeholders |
|-------------|---------------|--------------|
| `vanishEnabled` | `You are now vanished. Other players cannot see you.` | None |
| `vanishDisabled` | `You are now visible to other players.` | None |
| `vanishReminder` | `>> YOU ARE STILL VANISHED <<` | None |
| `vanishFakeLeave` | `{player} left the server.` | `{player}` |
| `vanishFakeJoin` | `{player} joined the server.` | `{player}` |

### Fly Messages

| Message Key | Default Value | Placeholders |
|-------------|---------------|--------------|
| `flyEnabled` | `Flight mode enabled! Double-tap jump to fly.` | None |
| `flyDisabled` | `Flight mode disabled.` | None |
| `flySpeedSet` | `Fly speed set to {speed}x.` | `{speed}` |
| `flySpeedReset` | `Fly speed reset to default.` | None |
| `flySpeedInvalid` | `Invalid speed value. Use a number (10-100) or 'reset'.` | None |
| `flySpeedOutOfRange` | `Speed must be between 10 and 100, or use 'reset'.` | None |

### Group Chat Messages

| Message Key | Default Value | Placeholders |
|-------------|---------------|--------------|
| `groupChatNoAccess` | `You don't have access to any chat channels.` | None |
| `groupChatUsage` | `Usage: /gc <message>` | None |
| `groupChatUsageMultiple` | `Usage: /gc [chat] <message> - Chats: {groups}` | `{groups}` |
| `chatsHeader` | `=== Your Chat Channels ({count}) ===` | `{count}` |
| `chatsFooter` | `Use /gc [chat] <message> or /g [chat] <message> to chat.` | None |

### PlayTime Rewards Messages

| Message Key | Default Value | Placeholders |
|-------------|---------------|--------------|
| `playTimeRewardReceived` | `[Reward] You received: {reward}` | `{reward}` |
| `playTimeMilestoneBroadcast` | `[Milestone] {player} reached {reward} ({time} playtime)!` | `{player}`, `{reward}`, `{time}` |

### Join/Quit Messages

| Message Key | Default Value | Placeholders |
|-------------|---------------|--------------|
| `joinMessage` | `{player} joined the server.` | `{player}` |
| `firstJoinMessage` | `{player} joined the server for the first time! Welcome!` | `{player}` |
| `quitMessage` | `{player} left the server.` | `{player}` |
| `worldJoinMessage` | `{player} entered {world}` | `{player}`, `{world}` |
| `worldLeaveMessage` | `{player} left {world}` | `{player}`, `{world}` |

### Death Messages

| Message Key | Default Value | Placeholders |
|-------------|---------------|--------------|
| `deathByEntity` | `{player} was killed by {killer}` | `{player}`, `{killer}` |
| `deathByPlayer` | `{player} was killed by {killer}` | `{player}`, `{killer}` |
| `deathByFall` | `{player} fell to their death` | `{player}` |
| `deathByFire` | `{player} burned to death` | `{player}` |
| `deathByLava` | `{player} burned to death` | `{player}` |
| `deathByDrowning` | `{player} drowned` | `{player}` |
| `deathBySuffocation` | `{player} suffocated` | `{player}` |
| `deathByVoid` | `{player} fell into the void` | `{player}` |
| `deathGeneric` | `{player} died` | `{player}` |

### Seen Messages

| Message Key | Default Value | Placeholders |
|-------------|---------------|--------------|
| `seenOnline` | `{player} is currently online.` | `{player}` |
| `seenLastSeen` | `{player} was last seen {time}.` | `{player}`, `{time}` |
| `seenNeverJoined` | `{player} has never joined this server.` | `{player}` |

## Localization Examples

### Spanish Translation

```json
{
  "prefix": "[EliteEssentials] ",
  "noPermission": "No tienes permiso para usar este comando.",
  "playerNotFound": "Jugador no encontrado.",
  "commandDisabled": "Este comando esta deshabilitado.",
  "onCooldown": "Debes esperar {seconds} segundos antes de usar este comando de nuevo.",
  "warmupStarted": "Teletransportando en {seconds} segundos. No te muevas!",
  "warmupCancelled": "Teletransporte cancelado - te moviste!",
  "homeSet": "Casa '{name}' ha sido establecida!",
  "homeTeleported": "Teletransportado a casa '{name}'."
}
```

### German Translation

```json
{
  "prefix": "[EliteEssentials] ",
  "noPermission": "Du hast keine Berechtigung, diesen Befehl zu verwenden.",
  "playerNotFound": "Spieler nicht gefunden.",
  "commandDisabled": "Dieser Befehl ist deaktiviert.",
  "onCooldown": "Du musst {seconds} Sekunden warten, bevor du diesen Befehl erneut verwenden kannst.",
  "warmupStarted": "Teleportiere in {seconds} Sekunden. Nicht bewegen!",
  "warmupCancelled": "Teleport abgebrochen - du hast dich bewegt!",
  "homeSet": "Zuhause '{name}' wurde gesetzt!",
  "homeTeleported": "Zu Zuhause '{name}' teleportiert."
}
```

## Custom Message Tips

1. **Keep placeholders intact** - Always include the required placeholders or the message may not make sense
2. **Test your messages** - After changing messages, test each command to ensure they display correctly
3. **Use colors** - Messages support color codes (`&a`, `&c`, etc.) and hex colors (`&#RRGGBB`)
4. **Prefix is optional** - Set `prefix` to an empty string `""` to remove the prefix from all messages
