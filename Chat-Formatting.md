# Chat Formatting

EliteEssentials provides a powerful group-based chat formatting system that allows you to customize how chat messages appear based on player groups. This works seamlessly with both LuckPerms and the simple permission system.

## Quick Reference: Color Codes

EliteEssentials uses `&` followed by a code for colors and formatting. These work in:
- Chat formatting (group prefixes and messages)
- MOTD (Message of the Day)
- Rules
- Broadcast messages
- Join messages

**Colors:**
`&0` Black, `&1` Dark Blue, `&2` Dark Green, `&3` Dark Aqua, `&4` Dark Red, `&5` Dark Purple, `&6` Gold, `&7` Gray, `&8` Dark Gray, `&9` Blue, `&a` Green, `&b` Aqua, `&c` Red, `&d` Light Purple, `&e` Yellow, `&f` White

**Hex Colors (NEW!):**
Use `&#RRGGBB` for precise colors. Example: `&#FF5500` for orange.
- Per-character gradients: `&#FF0000H&#FF5500e&#FFAA00l&#FFFF00l&#AAFF00o`
- Mix with standard codes: `&#FF0000Red &aGreen &#0000FFBlue`

**Formatting:**
`&l` Bold, `&r` Reset (back to normal)

> **Note:** Only `&l` (bold) works in Hytale chat. Other formatting codes like `&o` (italic), `&m` (strikethrough), and `&n` (underline) are not supported by Hytale's chat system.

**Labeled Links (NEW!):**
Use `[display text](url)` to create clickable text that opens a URL when clicked:
- `[DISCORD](https://discord.gg/yourlink)` - Shows "DISCORD" as a clickable link
- `&b[Click Here](https://example.com)` - Colored clickable text
- `[&b&lClick Here](https://example.com)` - Color codes inside the display text work too

This works everywhere color codes work: MOTD, rules, discord, autobroadcasts, broadcast command, join messages, and more. Plain URLs like `https://discord.gg/xyz` are still auto-detected and made clickable as before.

**Examples:**
- `&cRed text` - Red text
- `&l&6Bold gold text` - Bold gold text
- `&a[&lVIP&r&a] {player}` - Green VIP tag with bold VIP text
- `&7Join us: &b[DISCORD](https://discord.gg/invite)` - Gray text with clickable aqua "DISCORD" link

**Note:** Unicode symbols (★, ✦, →, etc.) are NOT supported in Hytale chat. Use only alphanumeric characters and basic punctuation.

## Overview

The chat formatting system allows you to:
- Define custom chat formats for different player groups
- Use color codes and formatting
- Set priorities when players belong to multiple groups
- Support both LuckPerms groups and simple OP/Admin permissions
- Easily add new custom groups

## Configuration

Chat formatting is configured in `mods/EliteEssentials/config.json` under the `chatFormat` section:

```json
{
  "chatFormat": {
    "enabled": true,
    "groupFormats": {
      "Owner": "&4[Owner] {player}&r: {message}",
      "Admin": "&c[Admin] {player}&r: {message}",
      "Moderator": "&9[Mod] {player}&r: {message}",
      "OP": "&c[OP] {player}&r: {message}",
      "VIP": "&6[VIP] {player}&r: {message}",
      "Player": "&a{player}&r: {message}",
      "Default": "&7{player}&r: {message}"
    },
    "groupPriorities": {
      "Owner": 100,
      "Admin": 90,
      "Moderator": 80,
      "OP": 75,
      "VIP": 50,
      "Player": 10,
      "Default": 0
    },
    "defaultFormat": "&7{player}&r: {message}"
  }
}
```

## Group Formats

The `groupFormats` section defines the chat format for each group. The format string supports:

### Placeholders

| Placeholder | Description | Example |
|-------------|-------------|---------|
| `{player}` | Player's username | `Steve` |
| `{displayname}` | Player's display name (for future nickname support) | `Steve` |
| `{message}` | The actual chat message | `Hello everyone!` |
| `{time}` | Current time, rendered with `timeFormat` | `14:35` |
| `{date}` | Current date, rendered with `dateFormat` | `2026-08-01` |

### Time and Date

`{time}` and `{date}` are resolved when the message is sent. Three config options control them:

| Option | Default | Description |
|--------|---------|-------------|
| `timeFormat` | `HH:mm` | Pattern for `{time}` |
| `dateFormat` | `yyyy-MM-dd` | Pattern for `{date}` |
| `timeZone` | `""` | Zone for both. Empty uses the server machine's zone |

Patterns use [Java DateTimeFormatter](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/time/format/DateTimeFormatter.html) syntax:

| Pattern | Result |
|---------|--------|
| `HH:mm` | `14:35` (24 hour) |
| `h:mm a` | `2:35 PM` (12 hour) |
| `HH:mm:ss` | `14:35:07` |
| `yyyy-MM-dd` | `2026-08-01` |
| `MM/dd/yyyy` | `08/01/2026` |
| `dd MMM` | `01 Aug` |

Set `timeZone` when the host machine's clock is not in your community's zone (most hosts run UTC). Accepts IDs like `America/New_York`, `Europe/London`, or `UTC`.

```json
"chatFormat": {
  "timeFormat": "h:mm a",
  "dateFormat": "MM/dd",
  "timeZone": "America/New_York",
  "groupFormats": {
    "Admin": "&8[&7{time}&8] &c[Admin] {player}&r: {message}"
  }
}
```
Result: `[2:35 PM] [Admin] Steve: Hello!`

An invalid pattern or an unknown zone falls back to the default and logs a warning once, rather than breaking chat.

Timestamps are also available in group chat (`/gc`) when `groupChat.useChatFormatting` is enabled, and can be used in `groupChat.formattedMessageFormat`.

> **Note:** In `messages.json`, `{time}` means something different (a duration, like `5m 30s`, used by cooldown and playtime messages). The clock-time meaning applies only to chat format strings.

### Color Codes

Use `&` followed by a code for colors and formatting:

| Code | Color/Format | Hex Value | Example |
|------|--------------|-----------|---------|
| `&0` | Black | `#000000` | `&0Black text` |
| `&1` | Dark Blue | `#0000AA` | `&1Dark blue text` |
| `&2` | Dark Green | `#00AA00` | `&2Dark green text` |
| `&3` | Dark Aqua | `#00AAAA` | `&3Dark aqua text` |
| `&4` | Dark Red | `#AA0000` | `&4Dark red text` |
| `&5` | Dark Purple | `#AA00AA` | `&5Dark purple text` |
| `&6` | Gold | `#FFAA00` | `&6Gold text` |
| `&7` | Gray | `#AAAAAA` | `&7Gray text` |
| `&8` | Dark Gray | `#555555` | `&8Dark gray text` |
| `&9` | Blue | `#5555FF` | `&9Blue text` |
| `&a` | Green | `#55FF55` | `&aGreen text` |
| `&b` | Aqua | `#55FFFF` | `&bAqua text` |
| `&c` | Red | `#FF5555` | `&cRed text` |
| `&d` | Light Purple | `#FF55FF` | `&dLight purple text` |
| `&e` | Yellow | `#FFFF55` | `&eYellow text` |
| `&f` | White | `#FFFFFF` | `&fWhite text` |
| `&l` | Bold | - | `&lBold text` |
| `&r` | Reset | - | `&cRed&r Normal` |

> **Note:** Only `&l` (bold) and `&r` (reset) work for formatting. Italic (`&o`), strikethrough (`&m`), and underline (`&n`) are not supported by Hytale's chat system.
| `&#RRGGBB` | Hex Color | Any | `&#FF5500Orange text` |

**Hex Color Support (NEW!):**
Use `&#RRGGBB` format for any RGB color:
- `&#FF0000` = Pure Red
- `&#00FF00` = Pure Green
- `&#0000FF` = Pure Blue
- `&#FF5500` = Orange
- `&#AA00FF` = Purple

**Gradient Example:**
```
&#FF0000A&#FF3300d&#FF6600m&#FF9900i&#FFCC00n
```
Creates a red-to-yellow gradient effect on "Admin".

### Format Examples

```json
"Owner": "&4[Owner] {player}&r: {message}"
```
Result: `[Owner] Steve: Hello!` (with red prefix)

```json
"VIP": "&6&l[VIP] &r&e{player}&r: {message}"
```
Result: `[VIP] Steve: Hello!` (bold gold VIP, yellow name)

```json
"Player": "&a{player}&r: {message}"
```
Result: `Steve: Hello!` (green name, white message)

## Group Priorities

The `groupPriorities` section determines which format is used when a player belongs to multiple groups. **Higher numbers = higher priority.**

### How Priorities Work

1. The system checks all groups the player belongs to
2. For each group, it looks up the priority number
3. The group with the **highest priority** is used for formatting
4. If no matching group is found, the `Default` format is used

### Priority Examples

**Example 1: Player has VIP and Player groups**
- VIP priority: 50
- Player priority: 10
- **Result:** VIP format is used (50 > 10)

**Example 2: Player has Admin and VIP groups**
- Admin priority: 90
- VIP priority: 50
- **Result:** Admin format is used (90 > 50)

**Example 3: Player has Owner, Admin, and VIP groups**
- Owner priority: 100
- Admin priority: 90
- VIP priority: 50
- **Result:** Owner format is used (100 is highest)

### Recommended Priority Ranges

- **100+**: Server Owner/Founder
- **80-99**: Admin/Manager
- **60-79**: Moderator/Helper
- **40-59**: VIP/Donator ranks
- **10-39**: Special roles
- **1-9**: Default players
- **0**: Fallback/Default

## Adding Custom Groups

To add a new group, simply add it to both `groupFormats` and `groupPriorities`:

### Example: Adding a "Bamboozle" Group

```json
{
  "chatFormat": {
    "enabled": true,
    "groupFormats": {
      "Owner": "&4[Owner] {player}&r: {message}",
      "Admin": "&c[Admin] {player}&r: {message}",
      "Moderator": "&9[Mod] {player}&r: {message}",
      "OP": "&c[OP] {player}&r: {message}",
      "VIP": "&6[VIP] {player}&r: {message}",
      "Bamboozle": "&d[Bamboozle] {player}&r: {message}",
      "Player": "&a{player}&r: {message}",
      "Default": "&7{player}&r: {message}"
    },
    "groupPriorities": {
      "Owner": 100,
      "Admin": 90,
      "Moderator": 80,
      "OP": 75,
      "VIP": 50,
      "Bamboozle": 45,
      "Player": 10,
      "Default": 0
    },
    "defaultFormat": "&7{player}&r: {message}"
  }
}
```

**Important Notes:**
- Group names are **case-sensitive** and must match exactly with LuckPerms group names
- Always add the group to both `groupFormats` AND `groupPriorities`
- Choose a priority that makes sense relative to other groups
- Use `/ee reload` to apply changes without restarting the server

## LuckPerms Integration

When LuckPerms is installed, the chat formatting system automatically:
1. Detects all groups the player belongs to (including inherited groups)
2. Checks each group against your configured formats
3. Selects the highest priority group that has a format defined
4. Falls back to simple permission system if no LuckPerms groups match

### LuckPerms Placeholders

EliteEssentials supports LuckPerms placeholders in chat formats, allowing you to display prefixes, suffixes, and group names set in LuckPerms:

| Placeholder | Alias | Description |
|-------------|-------|-------------|
| `%luckperms_prefix%` | `{prefix}` | Player's LuckPerms prefix |
| `%luckperms_suffix%` | `{suffix}` | Player's LuckPerms suffix |
| `%luckperms_primary_group%` | `{group}` | Player's primary group name |

**Setting Prefixes/Suffixes in LuckPerms:**
```
/lp group admin meta setprefix 100 "&c[Admin] "
/lp group vip meta setprefix 50 "&6[VIP] "
/lp group admin meta setsuffix 100 " &7(Staff)"
```

**Using Placeholders in Chat Format:**
```json
"groupFormats": {
  "admin": "{prefix}{player}{suffix}&r: {message}",
  "vip": "{prefix}&e{player}&r: {message}",
  "default": "&7{player}&r: {message}"
}
```

**Result Examples:**
- Admin player: `[Admin] Steve (Staff): Hello!`
- VIP player: `[VIP] Steve: Hello!`
- Default player: `Steve: Hello!`

This approach lets you manage all your prefixes/suffixes in LuckPerms while EliteEssentials handles the chat formatting. Changes to LuckPerms prefixes take effect immediately without needing to edit EliteEssentials config.

### Example LuckPerms Setup

If you have these LuckPerms groups:
- `default` (inherited by everyone)
- `vip` (donator rank)
- `moderator` (staff rank)
- `admin` (senior staff)

Your config should include:

```json
"groupFormats": {
  "admin": "&c[Admin] {player}&r: {message}",
  "moderator": "&9[Mod] {player}&r: {message}",
  "vip": "&6[VIP] {player}&r: {message}",
  "default": "&7{player}&r: {message}"
},
"groupPriorities": {
  "admin": 90,
  "moderator": 80,
  "vip": 50,
  "default": 0
}
```

**Note:** Group names must match your LuckPerms group names exactly (usually lowercase).

## Simple Permission System

If LuckPerms is not installed, the system falls back to simple permissions:
- Players with OP status get the "OP" or "Admin" format (whichever has higher priority)
- All other players get the "Default" format

## Player Chat Colors and Formatting

By default, only admins can use color codes and formatting in their chat messages. You can allow regular players to use these features:

**Configuration in config.json:**
```json
"chatFormat": {
  "allowPlayerColors": false,
  "allowPlayerFormatting": false
}
```

- `allowPlayerColors` - When `true`, all players can use color codes (`&a`, `&c`, etc.) in chat
- `allowPlayerFormatting` - When `true`, all players can use formatting codes (`&l` bold) in chat

**Permission-Based Control (Advanced Mode):**
In advanced permission mode, you can grant these permissions to specific players or groups:
- `eliteessentials.chat.color` - Allow using color codes in chat
- `eliteessentials.chat.format` - Allow using formatting codes in chat

This allows fine-grained control - for example, VIP players could use colors while regular players cannot.

## Disabling Chat Formatting

To disable chat formatting entirely, set `enabled` to `false`:

```json
{
  "chatFormat": {
    "enabled": false,
    ...
  }
}
```

Then reload with `/ee reload`.

## Troubleshooting

### My custom group isn't working

1. **Check group name spelling** - Must match LuckPerms exactly (case-sensitive)
2. **Verify both sections** - Group must be in both `groupFormats` AND `groupPriorities`
3. **Check priority** - Make sure the priority is higher than other groups the player has
4. **Reload config** - Use `/ee reload` after making changes
5. **Enable debug** - Set `debug: true` in config to see which format is being applied

### Player has wrong format

1. **Check all their groups** - Use `/lp user <player> info` to see all groups
2. **Compare priorities** - The highest priority group wins
3. **Verify format exists** - Make sure all their groups have formats defined
4. **Check inheritance** - LuckPerms inherited groups are also checked

### Colors not showing

1. **Use `&` not `§`** - EliteEssentials uses `&` for color codes
2. **Use `&r` to reset** - Always reset formatting after colored sections
3. **Check syntax** - Make sure color codes are properly formatted

## Advanced Examples

### Gradient Effect (Multiple Colors)

```json
"VIP": "&6[&eV&6I&eP&6] &e{player}&r: {message}"
```
Result: Alternating gold/yellow VIP tag

### Bold Prefix with Colored Name

```json
"Admin": "&c&l[ADMIN]&r &c{player}&r: {message}"
```
Result: Bold red ADMIN tag, red name, white message

### Minimal Format

```json
"Player": "{player}: {message}"
```
Result: No colors, just `Steve: Hello!`

### Fancy Format with Multiple Styles

```json
"Owner": "&4&l[&c&lOWNER&4&l]&r &4{player}&r: &f{message}"
```
Result: Bold dark red/red OWNER tag, dark red name, white message

## Performance Notes

- Chat formatting is applied in real-time for every message
- The system is optimized to cache group lookups
- No noticeable performance impact even with many players
- LuckPerms group queries are efficient and cached

## See Also

- [Configuration](Configuration) - General configuration guide
- [Permissions](Permissions) - Permission system documentation
- [Placeholders](Placeholders) - All available placeholders

## Where Else Can I Use Colors and Links?

Color codes and labeled links work in many places throughout EliteEssentials:

### MOTD (Message of the Day)
Edit `mods/EliteEssentials/motd.json`:
```json
[
  "&7&l=====================================",
  "&a&lWelcome to &c&lMyServer",
  "&7&l=====================================",
  "&fWe're glad you're here, &e{player}&f!",
  "&7Check out our website: &b[WEBSITE](https://example.com)",
  "&aHave fun!"
]
```

### Rules
Edit `mods/EliteEssentials/rules.json`:
```json
[
  "&6&l===== Server Rules =====",
  "&e1. &fBe respectful to all players",
  "&e2. &fNo cheating or hacking",
  "&e3. &fNo griefing or stealing",
  "&e4. &fHave fun!",
  "&7Full rules: &b[READ HERE](https://example.com/rules)"
]
```

### Discord
Edit `mods/EliteEssentials/discord.json`:
```json
[
  "&b&l========================================",
  "&e&l         JOIN OUR DISCORD!",
  "&b&l========================================",
  "&7Join our community: &b[CLICK HERE](https://discord.gg/yourlink)",
  "&7Or use the link: &bhttps://discord.gg/yourlink"
]
```

### Auto Broadcasts
Edit `mods/EliteEssentials/autobroadcast.json`:
```json
{
  "messages": [
    "&5&l[Discord]&7 - Join our community!\n&7Join: &b[CLICK HERE](https://discord.gg/yourlink)",
    "&6&l[Tip]&7 - Need help? Type &e/help"
  ]
}
```

### Broadcast Messages
Use color codes and labeled links directly in the command:
```
/broadcast &l&6Server restart in 5 minutes!
/bc &cImportant: &fCheck &b[OUR SITE](https://example.com) &ffor details
```

### Join Messages
Edit in `config.json`:
```json
"joinMsg": {
  "joinMessage": "&e{player} &7joined the server.",
  "firstJoinMessage": "&a&l[+] &e{player} &7joined for the first time!"
}
```

### Config Messages
Most messages in `config.json` support color codes:
```json
"messages": {
  "homeTeleported": "&aYou have been teleported to &e{name}&a!",
  "noPermission": "&cYou don't have permission to use this command."
}
```
