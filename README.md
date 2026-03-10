# 🎙️ PVC & Casino Bot

A high-performance Discord bot designed to give your community full control over **Dynamic Private Voice Channels (PVC)** and a custom-tailored **Casino Economy**. Whether you want to provide private hangouts or a high-stakes gambling experience, this bot has everything you need.

---

## <:utils:1481038784693801060> General

**!developer [dev, about]** Information about the developer.

**!help [h, menu]** Displays the help menu with all available commands.

**!setprefix [prefix]** Change the bot's command prefix for your server.

---

## <:elfcoin:1419336798265540628> Economy

**!addmoney [coinadd, givemoney]** Add coins to a specific user or an entire role.

**!balance [bal, money, wallet]** Check your own balance or see how much another user has.

**!leaderboard [lb, top, rich]** View the leaderboard to see who the wealthiest users are.

**!removemoney [coinremove, takemoney]** Deduct coins from a user's balance.

---

## <:pvc:1481039140404334713> PVC Voice

**!pvcadduser [vcadd, pvcadd]** Allow a specific user to join your locked PVC.

**!delete [delvc, pvcremove]** Manually delete your PVC.

**!extend [vcextend, addtime]** Extend the duration of your active PVC session.

**!kick [vckick]** Instantly boot a user from your private voice channel.

**!lock [l]** Lock your PVC so no one else can join.

**!payg [paygmode, pvcpayg]** Toggle Pay-As-You-Go mode for your channel.

**!pvccreate [create, pvcnew]** Create a new private voice channel.

**!pvcinfo [vcinfo, info]** View detailed information about your current PVC.

**!removeuser [ru, vcremove]** Remove a user's permission to join your channel.

**!rename [vcrename, r]** <:premium:1481036940974489711>  
Rename your PVC (Premium Feature).

**!transfer [transfervc, pt]** Transfer ownership of your PVC to another user.

**!unlock [vcunlock, ul]** Unlock your PVC to let everyone join.

---

## <:admin:1481038500278173948> Casino

**!blackjack [bj, 21]** Play a cute, interactive game of Blackjack!

**!highorlow [hol, highlow]** Guess if the next card is higher, lower, or the same!

**!roulette [roulete, rt, r]** Bet on colors, odds/evens, dozens, columns, or exact numbers.

**!rps [rpc, rockpaperscissors]** Challenge the bot to a game of Rock, Paper, Scissors!

**!slots [sm, slot]** Try your luck at the slot machine!

---

## <:setting:1481044001351139460> Setup

**!betlimit [setbet, betlimit]** Set the global maximum or minimum bet for all casino games.

**!casino [togglecasino]** Enable or disable specific casino games in the server.

**!casinochannel [setcasino]** Set the specific channel where casino commands are allowed.

**!config [serverconfig, casinoconfig, pvcconfig, setupinfo]** View the current PVC and Casino configuration for the server.

**!paygchannel [setpayg, j2cchannel, jtc]** Set the Join-to-Create voice channel for PAYG PVCs.

**!pvccategory [setcategory]** Set the category where all new PVCs will be created.

**!pvcchannel [setchannel]** Set the designated channel for PVC management commands.

**!pvccost [setcost]** Set the hourly cost for maintaining a private voice channel.

**!pvccurrencyname [setcoinname]** Customize the name of your server's currency.

**!pvcemoji [setcoinemoji]** Set the custom emoji for your currency.

**!pvcmanager [setrole]** Assign a role that can manage all PVCs on the server.

**!pvcpanel [setuppvcpanel]** Setup the interactive PVC management dashboard.

**!reset [resetconfig, resetserver]** Hard reset all bot configurations from the server.

**!winchance [setwinchance, casinowinchance]** Set the win percentage (1-100) for specific casino games.

---

Developed with ❤️ for Discord Communities.

---

## 🛠️ Commands

### 👤 General & Economy
| Command | Aliases | Description |
| :--- | :--- | :--- |
| `!balance` | `bal`, `money` | Check your or another user's coin balance. |
| `!leaderboard` | `lb`, `top` | View the top 10 richest users in the server. |
| `!developer` | `dev`, `about` | Information about the bot's development. |
| `!help` | `h`, `menu` | Displays the help menu. |

### 🔊 Private Voice Channel (PVC)
| Command | Aliases | Description |
| :--- | :--- | :--- |
| `!pvccreate` | `create` | Create a new private voice channel. |
| `!lock` | `l` | Lock your PVC to prevent others from joining. |
| `!unlock` | `ul` | Unlock your PVC for the public. |
| `!pvcadduser` | `vcadd` | Allow a specific user into your locked room. |
| `!removeuser` | `ru` | Revoke a user's join permissions. |
| `!kick` | `vckick` | Instantly remove a user from your voice channel. |
| `!rename` | `r` | Change your PVC name (Premium 💎). |
| `!extend` | `addtime` | Add more time to your active PVC session. |
| `!transfer` | `pt` | Transfer ownership of the PVC to another user. |
| `!pvcinfo` | `info` | View expiration time and current settings. |
| `!delete` | `delvc` | Manually close your PVC. |

### ⚙️ Server Administration
| Command | Aliases | Description |
| :--- | :--- | :--- |
| `!config` | `setupinfo` | View current PVC and Casino settings. |
| `!setprefix` | `prefix` | Change the bot's command prefix. |
| `!addmoney` | `givemoney` | Add coins to a specific user or role. |
| `!removemoney` | `takemoney` | Deduct coins from a user's balance. |
| `!pvccategory` | `setcategory` | Set the category where PVCs are created. |
| `!pvcpanel` | `setuppvc` | Create an interactive button-based PVC panel. |
| `!pvccost` | `setcost` | Set the hourly rate for voice channels. |
| `!pvcemoji` | `setcoinemoji`| Set the custom emoji for your currency. |
| `!reset` | `resetserver`| **Wipe** all server-specific bot data. |

### 🎰 Casino Management
| Command | Aliases | Description |
| :--- | :--- | :--- |
| `!casino` | `togglecasino`| Enable or disable specific games. |
| `!winchance` | `setwin` | Adjust the win percentage (1-100). |
| `!betlimit` | `setbet` | Set global Min/Max betting amounts. |
| `!casinochannel`| `setcasino` | Set the dedicated channel for gambling. |

---

## 🛡️ Permissions Required
The bot requires the following permissions to function correctly:
* `Manage Channels` (To create/delete PVCs)
* `Move Members` (To kick users from voice)
* `Manage Permissions` (To lock/unlock channels)
* `Embed Links` & `Use External Emojis` (For menus and currency)

---

## 📝 Note
This bot uses a dynamic permission overwriting system. Ensure the bot's role is positioned **above** the roles it needs to manage in the Discord hierarchy.

Developed with ❤️ for the community.
