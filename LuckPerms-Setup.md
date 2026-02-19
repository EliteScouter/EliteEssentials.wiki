# LuckPerms Setup Guide

This guide provides ready-to-use LuckPerms commands to quickly set up permissions for EliteEssentials.

## Prerequisites

1. Install LuckPerms on your Hytale server
2. Enable Advanced Permissions mode in EliteEssentials config:
   ```json
   "advancedPermissions": true
   ```
3. Reload EliteEssentials: `/ee reload`

## Quick Setup (Copy and Paste)

### Step 1: Set Up Default Group (All Players)

Copy and paste these commands into your server console:

```
/lp group default permission set eliteessentials.command.home.home true
/lp group default permission set eliteessentials.command.home.sethome true
/lp group default permission set eliteessentials.command.home.delhome true
/lp group default permission set eliteessentials.command.home.homes true
/lp group default permission set eliteessentials.command.home.limit.3 true
/lp group default permission set eliteessentials.command.tp.tpa true
/lp group default permission set eliteessentials.command.tp.tpahere true
/lp group default permission set eliteessentials.command.tp.tpaccept true
/lp group default permission set eliteessentials.command.tp.tpdeny true
/lp group default permission set eliteessentials.command.tp.rtp true
/lp group default permission set eliteessentials.command.tp.back true
/lp group default permission set eliteessentials.command.tp.back.ondeath true
/lp group default permission set eliteessentials.command.warp.list true
/lp group default permission set eliteessentials.command.spawn.use true
/lp group default permission set eliteessentials.command.misc.msg true
/lp group default permission set eliteessentials.command.misc.reply true
/lp group default permission set eliteessentials.command.misc.groupchat true
/lp group default permission set eliteessentials.command.misc.chats true
/lp group default permission set eliteessentials.command.misc.motd true
/lp group default permission set eliteessentials.command.misc.rules true
/lp group default permission set eliteessentials.command.misc.discord true
/lp group default permission set eliteessentials.command.misc.list true
/lp group default permission set eliteessentials.command.kit.use true
/lp group default permission set eliteessentials.command.kit.gui true
/lp group default permission set eliteessentials.command.kit.starter true
/lp group default permission set eliteessentials.command.misc.eehelp true
/lp group default permission set eliteessentials.command.misc.seen true
/lp group default permission set eliteessentials.command.economy.wallet true
/lp group default permission set eliteessentials.command.economy.pay true
/lp group default permission set eliteessentials.command.economy.baltop true
/lp group default permission set eliteessentials.command.mail.use true
/lp group default permission set eliteessentials.command.mail.send true
```

This gives all players:
- 3 homes
- Basic teleport commands (tpa, rtp, back, spawn)
- Warp list access (but NOT warp.use - see warp permissions below)
- Kit GUI with starter kit access
- Communication commands (msg, motd, rules, discord, list)
- Group chat and chat channel listing
- Help command to see available commands
- Economy commands (wallet, pay, baltop)
- Mail system access

### Step 2: Set Up Warp Permissions

Warps have a two-tier permission system:

Option A: Give access to ALL public warps
```
/lp group default permission set eliteessentials.command.warp.use true
```

Option B: Give access to SPECIFIC warps only
```
/lp group default permission set eliteessentials.command.warp.spawn true
/lp group default permission set eliteessentials.command.warp.shop true
```

This lets players see the warp list but only teleport to warps they have specific permission for.

### Step 3: Set Up Admin Group

Option A: Use Wildcard (Recommended)

```
/lp creategroup admin
/lp group admin permission set eliteessentials.admin.* true
/lp group admin parent add default
```

The `eliteessentials.admin.*` wildcard gives access to ALL admin commands.

Option B: Individual Permissions (Granular Control)

```
/lp creategroup admin
/lp group admin parent add default
/lp group admin permission set eliteessentials.admin.reload true
/lp group admin permission set eliteessentials.command.spawn.set true
/lp group admin permission set eliteessentials.command.warp.set true
/lp group admin permission set eliteessentials.command.warp.delete true
/lp group admin permission set eliteessentials.command.warp.admin true
/lp group admin permission set eliteessentials.command.warp.setperm true
/lp group admin permission set eliteessentials.command.warp.setdesc true
/lp group admin permission set eliteessentials.command.kit.create true
/lp group admin permission set eliteessentials.command.kit.delete true
/lp group admin permission set eliteessentials.command.misc.god true
/lp group admin permission set eliteessentials.command.misc.heal true
/lp group admin permission set eliteessentials.command.misc.fly true
/lp group admin permission set eliteessentials.command.misc.flyspeed true
/lp group admin permission set eliteessentials.command.misc.vanish true
/lp group admin permission set eliteessentials.command.misc.invsee true
/lp group admin permission set eliteessentials.command.misc.invsee.modify true
/lp group admin permission set eliteessentials.command.misc.repair true
/lp group admin permission set eliteessentials.command.misc.broadcast true
/lp group admin permission set eliteessentials.command.misc.clearinv true
/lp group admin permission set eliteessentials.command.misc.sleeppercent true
/lp group admin permission set eliteessentials.command.tp.top true
/lp group admin permission set eliteessentials.command.tp.tphere true
/lp group admin permission set eliteessentials.command.spawn.protection.bypass true
/lp group admin permission set eliteessentials.admin.alias true
/lp group admin permission set eliteessentials.admin.sendmessage true
/lp group admin permission set eliteessentials.admin.rtp true
/lp group admin permission set eliteessentials.command.economy.wallet.admin true
```

### Step 4: Add Users to Groups

```
/lp user <username> parent add admin
```

## Understanding Warp Permissions

EliteEssentials has a flexible warp permission system:

| Permission | What it does |
|------------|--------------|
| `warp.list` | Can open the warp GUI and see the list of warps |
| `warp.use` | Can teleport to ALL public warps (permission level "all") |
| `warp.<name>` | Can teleport to ONLY that specific warp |

Example Setup:

You want players to see all warps but only use certain ones:
```
/lp group default permission set eliteessentials.command.warp.list true
/lp group default permission set eliteessentials.command.warp.spawn true
/lp group default permission set eliteessentials.command.warp.shop true
```

Now players can browse warps but only teleport to "spawn" and "shop".

VIP players get more warps:
```
/lp group vip permission set eliteessentials.command.warp.viparea true
/lp group vip permission set eliteessentials.command.warp.farm true
```

## Example Group Configurations

### VIP/Donor Group

```
/lp creategroup vip
/lp group vip parent add default
/lp group vip permission set eliteessentials.command.home.limit.10 true
/lp group vip permission set eliteessentials.command.home.bypass.cooldown true
/lp group vip permission set eliteessentials.command.tp.bypass.cooldown.rtp true
/lp group vip permission set eliteessentials.command.warp.bypass.cooldown true
/lp group vip permission set eliteessentials.command.kit.vip true
/lp group vip permission set eliteessentials.command.kit.bypass.cooldown true
/lp group vip permission set eliteessentials.command.warp.viparea true
/lp group vip permission set eliteessentials.bypass.cost true
/lp group vip permission set eliteessentials.chat.color true
```

VIP players get:
- 10 homes (instead of 3)
- No cooldowns on homes, RTP, and warps
- Access to VIP kit and VIP warp
- Bypass all command costs
- Can use color codes in chat

### Moderator Group

```
/lp creategroup moderator
/lp group moderator parent add default
/lp group moderator permission set eliteessentials.command.misc.fly true
/lp group moderator permission set eliteessentials.command.misc.heal true
/lp group moderator permission set eliteessentials.command.misc.god true
/lp group moderator permission set eliteessentials.command.misc.vanish true
/lp group moderator permission set eliteessentials.command.misc.broadcast true
/lp group moderator permission set eliteessentials.command.tp.top true
/lp group moderator permission set eliteessentials.command.tp.tphere true
/lp group moderator permission set eliteessentials.command.spawn.protection.bypass true
/lp group moderator permission set eliteessentials.command.tp.bypass.cooldown true
/lp group moderator permission set eliteessentials.command.tp.bypass.warmup true
/lp group moderator permission set eliteessentials.command.warp.use true
/lp group moderator permission set eliteessentials.command.economy.wallet.others true
/lp group moderator permission set eliteessentials.command.home.limit.20 true
```

Moderators get:
- Flight, heal, god mode, vanish
- Broadcast announcements
- Teleport to top, teleport players to them
- Bypass spawn protection for building
- No cooldowns or warmups
- Access to all warps
- Can check other players' wallets
- 20 homes

### Builder Group

```
/lp creategroup builder
/lp group builder parent add default
/lp group builder permission set eliteessentials.command.misc.fly true
/lp group builder permission set eliteessentials.command.tp.top true
/lp group builder permission set eliteessentials.command.spawn.protection.bypass true
/lp group builder permission set eliteessentials.command.home.limit.20 true
/lp group builder permission set eliteessentials.command.tp.bypass.warmup true
```

Builders get:
- Flight for building
- Top command to get out of holes
- Can build in spawn area
- 20 homes for build projects
- No warmup delays

## Permission-Based Limits and Cooldowns

### Home Limits

```
/lp group default permission set eliteessentials.command.home.limit.3 true
/lp group vip permission set eliteessentials.command.home.limit.10 true
/lp group premium permission set eliteessentials.command.home.limit.unlimited true
```

### Custom Cooldowns

Set different cooldowns per group (lowest value wins):

```
# Default players: 60 second heal cooldown
/lp group default permission set eliteessentials.command.misc.heal.cooldown.60 true

# VIP players: 30 second heal cooldown
/lp group vip permission set eliteessentials.command.misc.heal.cooldown.30 true

# Premium players: bypass heal cooldown entirely
/lp group premium permission set eliteessentials.command.misc.heal.bypass.cooldown true
```

Supported commands: god, fly, repair, clearinv, top, heal

### Permission-Based Command Costs

Set different costs per group (lowest value wins):

```
# Default players pay 50 for RTP
/lp group default permission set eliteessentials.cost.rtp.50 true

# VIP players pay only 10 for RTP
/lp group vip permission set eliteessentials.cost.rtp.10 true

# Premium players get free warps
/lp group premium permission set eliteessentials.cost.warp.0 true

# Set home costs 25 for everyone
/lp group default permission set eliteessentials.cost.sethome.25 true
```

Supported commands: home, sethome, spawn, warp, back, rtp, tpa, tpahere

### Permission-Based Warmups

Set different warmup times per group (lowest value wins):

```
# Default players: 5 second home warmup
/lp group default permission set eliteessentials.command.home.warmup.5 true

# VIP players: instant home teleport
/lp group vip permission set eliteessentials.command.home.warmup.0 true

# Default players: 10 second RTP warmup
/lp group default permission set eliteessentials.command.tp.warmup.rtp.10 true

# VIP players: 3 second RTP warmup
/lp group vip permission set eliteessentials.command.tp.warmup.rtp.3 true

# Premium players: bypass all warmups
/lp group premium permission set eliteessentials.command.tp.bypass.warmup true
```

Supported warmup permissions:
- `eliteessentials.command.home.warmup.<seconds>` - /home warmup
- `eliteessentials.command.spawn.warmup.<seconds>` - /spawn warmup
- `eliteessentials.command.warp.warmup.<seconds>` - /warp warmup
- `eliteessentials.command.tp.warmup.rtp.<seconds>` - /rtp warmup
- `eliteessentials.command.tp.warmup.back.<seconds>` - /back warmup
- `eliteessentials.command.tp.warmup.tpa.<seconds>` - /tpa warmup
- `eliteessentials.command.tp.warmup.tpahere.<seconds>` - /tpahere warmup

## Chat Channel Permissions

For permission-based chat channels (not group-based):

```
# Give all players access to trade chat
/lp group default permission set eliteessentials.chat.trade true

# Give VIP players access to VIP chat
/lp group vip permission set eliteessentials.chat.vip true

# Allow VIP to use colors in chat
/lp group vip permission set eliteessentials.chat.color true
```

## Complete Permission Reference

### Home Commands

```
eliteessentials.command.home.home          # /home
eliteessentials.command.home.sethome       # /sethome
eliteessentials.command.home.delhome       # /delhome
eliteessentials.command.home.homes         # /homes (GUI)
eliteessentials.command.home.limit.<n>     # Max homes (1, 3, 5, 10, 20, unlimited)
eliteessentials.command.home.warmup.<seconds>  # Custom warmup
eliteessentials.command.home.bypass.cooldown
eliteessentials.command.home.bypass.warmup
```

### Teleport Commands

```
eliteessentials.command.tp.tpa             # /tpa
eliteessentials.command.tp.tpahere         # /tpahere
eliteessentials.command.tp.tpaccept        # /tpaccept
eliteessentials.command.tp.tpdeny          # /tpdeny
eliteessentials.command.tp.rtp             # /rtp
eliteessentials.command.tp.back            # /back
eliteessentials.command.tp.back.ondeath    # /back after death
eliteessentials.command.tp.top             # /top (Admin)
eliteessentials.command.tp.tphere          # /tphere (Admin)
eliteessentials.command.tp.bypass.cooldown
eliteessentials.command.tp.bypass.warmup
eliteessentials.command.tp.bypass.cooldown.rtp
eliteessentials.command.tp.bypass.cooldown.back
eliteessentials.command.tp.bypass.cooldown.tpa
eliteessentials.command.tp.bypass.warmup.rtp
eliteessentials.command.tp.cooldown.<cmd>.<seconds>
eliteessentials.command.tp.warmup.<cmd>.<seconds>
```

### Warp Commands

```
eliteessentials.command.warp.list          # /warp (GUI), /warp list
eliteessentials.command.warp.use           # Teleport to ALL public warps
eliteessentials.command.warp.<name>        # Teleport to specific warp
eliteessentials.command.warp.set           # /warpadmin create (Admin)
eliteessentials.command.warp.delete        # /warpadmin delete (Admin)
eliteessentials.command.warp.admin         # /warpadmin (Admin)
eliteessentials.command.warp.setperm       # /warpsetperm (Admin)
eliteessentials.command.warp.setdesc       # /warpsetdesc (Admin)
eliteessentials.command.warp.limit.<n>     # Max warps player can create
eliteessentials.command.warp.limit.unlimited
eliteessentials.command.warp.warmup.<seconds>  # Custom warmup
eliteessentials.command.warp.bypass.cooldown
eliteessentials.command.warp.bypass.warmup
```

### Spawn Commands

```
eliteessentials.command.spawn.use          # /spawn
eliteessentials.command.spawn.set          # /setspawn (Admin)
eliteessentials.command.spawn.protection.bypass  # Build in spawn area
eliteessentials.command.spawn.warmup.<seconds>   # Custom warmup
eliteessentials.command.spawn.bypass.cooldown
eliteessentials.command.spawn.bypass.warmup
```

### Kit Commands

```
eliteessentials.command.kit.use            # Base permission for /kit
eliteessentials.command.kit.gui            # Open kit GUI with /kit
eliteessentials.command.kit.<name>         # Access specific kit
eliteessentials.command.kit.create         # /kit create (Admin)
eliteessentials.command.kit.delete         # /kit delete (Admin)
eliteessentials.command.kit.bypass.cooldown
```

### Utility Commands

```
eliteessentials.command.misc.msg           # /msg
eliteessentials.command.misc.reply         # /reply
eliteessentials.command.misc.groupchat     # /gc
eliteessentials.command.misc.chats         # /chats
eliteessentials.command.misc.motd          # /motd
eliteessentials.command.misc.rules         # /rules
eliteessentials.command.misc.discord       # /discord
eliteessentials.command.misc.list          # /list
eliteessentials.command.misc.eehelp        # /eehelp
eliteessentials.command.misc.seen          # /seen
eliteessentials.command.misc.god           # /god (Admin)
eliteessentials.command.misc.god.bypass.cooldown
eliteessentials.command.misc.god.cooldown.<seconds>
eliteessentials.command.misc.heal          # /heal (Admin)
eliteessentials.command.misc.heal.bypass.cooldown
eliteessentials.command.misc.heal.cooldown.<seconds>
eliteessentials.command.misc.fly           # /fly (Admin)
eliteessentials.command.misc.fly.bypass.cooldown
eliteessentials.command.misc.fly.cooldown.<seconds>
eliteessentials.command.misc.flyspeed      # /flyspeed (Admin)
eliteessentials.command.misc.vanish        # /vanish (Admin)
eliteessentials.command.misc.invsee        # /invsee (Admin, read-only)
eliteessentials.command.misc.invsee.modify # /invsee with item modification
eliteessentials.command.misc.repair        # /repair (Admin)
eliteessentials.command.misc.repair.all    # /repair all
eliteessentials.command.misc.repair.bypass.cooldown
eliteessentials.command.misc.repair.cooldown.<seconds>
eliteessentials.command.misc.broadcast     # /broadcast (Admin)
eliteessentials.command.misc.clearinv      # /clearinv (Admin)
eliteessentials.command.misc.clearinv.bypass.cooldown
eliteessentials.command.misc.clearinv.cooldown.<seconds>
eliteessentials.command.misc.sleeppercent  # /sleeppercent (Admin)
```

### Economy Commands

```
eliteessentials.command.economy.wallet        # /wallet (own balance)
eliteessentials.command.economy.wallet.others # /wallet <player>
eliteessentials.command.economy.wallet.admin  # /wallet set/add/remove
eliteessentials.command.economy.pay           # /pay
eliteessentials.command.economy.baltop        # /baltop
```

### Mail Commands

```
eliteessentials.command.mail.use           # /mail (read, list, clear)
eliteessentials.command.mail.send          # /mail send
```

### Chat Permissions

```
eliteessentials.chat.color                 # Use color codes in chat
eliteessentials.chat.format                # Use formatting codes in chat
eliteessentials.chat.<chatname>            # Access permission-based chat channel
```

### Cost Bypass

```
eliteessentials.bypass.cost                # Bypass ALL command costs
eliteessentials.bypass.cost.home           # Bypass home cost
eliteessentials.bypass.cost.sethome        # Bypass sethome cost
eliteessentials.bypass.cost.spawn          # Bypass spawn cost
eliteessentials.bypass.cost.warp           # Bypass warp cost
eliteessentials.bypass.cost.back           # Bypass back cost
eliteessentials.bypass.cost.rtp            # Bypass RTP cost
eliteessentials.bypass.cost.tpa            # Bypass TPA cost
eliteessentials.bypass.cost.tpahere        # Bypass TPAHere cost
eliteessentials.bypass.cost.heal           # Bypass heal cost
eliteessentials.bypass.cost.top            # Bypass top cost
```

### Permission-Based Costs

```
eliteessentials.cost.<command>.<amount>    # Set cost for a command
```

### Admin Permissions

```
eliteessentials.admin.*                    # All admin permissions
eliteessentials.admin                      # Also works as admin wildcard
eliteessentials.admin.reload               # /ee reload
eliteessentials.admin.alias                # /alias commands
eliteessentials.admin.sendmessage          # /sendmessage (console/admin)
eliteessentials.admin.rtp                  # /rtp <player> [world] (console/admin)
```

## Troubleshooting

### Commands not working?

1. Make sure `advancedPermissions: true` in config.json
2. Run `/ee reload` after changing config
3. Check if LuckPerms is loaded: `/lp info`
4. Verify user has the group: `/lp user <name> info`

### Check what permissions a user has

```
/lp user <username> permission info
```

### Check what permissions a group has

```
/lp group <groupname> permission info
```

### Player can see warps but can't teleport

They have `warp.list` but not `warp.use` or `warp.<name>`. Either:
- Give them `warp.use` for all warps
- Give them `warp.<warpname>` for specific warps

### Admin commands not working

Make sure the admin has either:
- `eliteessentials.admin.*` permission
- `eliteessentials.admin` permission (without wildcard also works)
- OP status

### /eehelp shows no commands

The player needs the `eliteessentials.command.misc.eehelp` permission to use the help command, plus permissions for the commands they want to see listed.

## Useful LuckPerms Commands

```
/lp creategroup <name>                           # Create a new group
/lp deletegroup <name>                           # Delete a group
/lp listgroups                                   # List all groups
/lp user <name> parent add <group>               # Add user to group
/lp user <name> parent remove <group>            # Remove user from group
/lp group <name> permission set <perm> true      # Add permission to group
/lp group <name> permission unset <perm>         # Remove permission from group
/lp group <name> parent add <parent>             # Make group inherit from another
/lp group <name> setweight <number>              # Set group priority
/lp editor                                       # Open web editor
```

## Notes

- Wildcards: Using `eliteessentials.admin.*` or `eliteessentials.admin` gives all admin permissions
- Inheritance: Groups can inherit from other groups (e.g., VIP inherits from default)
- Priority: Higher weight groups override lower ones for chat formatting
- Per-item access: Use specific permissions for warps/kits to control access
- Bypass permissions: Great for VIP/donor perks without making them full admin

For a complete list of all permissions, see the [Permissions](Permissions) page.
