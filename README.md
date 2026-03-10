# 🎙️ PVC & Casino Bot

A high-performance Discord bot designed for **Dynamic Private Voice Channels (PVC)** and a fully customizable **Casino Economy**. Empower your members to create, manage, and monetize their own voice spaces.

---

## 🚀 Features

* **Self-Service PVCs:** Users can create, lock, and manage their own voice rooms.
* **Pay-As-You-Go (PAYG):** Optional monetization to charge users hourly for their voice channels.
* **Full Privacy Control:** Commands to invite, kick, or permit specific users to join locked rooms.
* **Casino Ecosystem:** Integrated games with adjustable win chances and betting limits.
* **Management Panel:** A clean, interactive UI for users to control their channels without typing commands.
* **Administrative Suite:** Complete control over currency names, emojis, and server-wide configurations.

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
