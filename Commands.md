# 🎮 Commands

LatencyWatch provides simple administrative commands to help you control latency monitoring with ease.

---

## 📜 Command List

| Command                  | Description                                                        | Permission               |
|--------------------------|--------------------------------------------------------------------|---------------------------|
| `/ping`                  | Shows your current ping                                            | `latencywatch.ping`       |
| `/pinglist`              | Displays a paginated list of all online players and their ping     | `latencywatch.pinglist`   |
| `/latencywatchreload`    | Reloads the plugin’s config without restarting the server          | `latencywatch.reload`     |

All commands are designed to be lightweight and responsive.

---

## 🔐 Permissions

To use the reload command of the plugin, a player must have the `latencywatch.reload` permission node.  
Use a permissions plugin such as **LuckPerms** to assign roles. There are also the permissions `latencywatch.ping` and `latencywatch.pinglist` that allow players to view their own ping and the ping of all online players. These permissions should be assigned based on role and trust level, especially for staff or administrators who need access to latency monitoring tools.

Example with LuckPerms:

/lp user RickPerix permission set latencywatch.reload true

/lp user RickPerix permission set latencywatch.ping true

/lp user RickPerix permission set latencywatch.pinglist true

---

## 💬 In-Game Feedback

LatencyWatch sends quiet status messages when displaying ping or enforcing latency thresholds.  
If a player exceeds a configured limit or attempts a restricted action, they’ll receive a concise warning message.

---

## 🧪 Example Usage

Want to reload after changing `config.yml`?

/latencywatchreload

Want to check your ping?

/ping

Want to see all online players and their ping?

/pinglist

---

## 🚀 Designed for Admins

LatencyWatch isn’t overloaded with commands.  
Just the essentials fast, predictable, and built for control.

---

Minimal commands. Maximum clarity.