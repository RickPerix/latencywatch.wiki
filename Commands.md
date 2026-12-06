# Commands

LatencyWatch provides simple administrative commands to help you control latency monitoring with ease.

---

## Command List

| Command                  | Description                                                        | Permission               |
|--------------------------|--------------------------------------------------------------------|---------------------------|
| `/ping`                  | Shows your current ping                                            | `latencywatch.ping`       |
| `/pinglist`              | Displays a paginated list of all online players and their ping     | `latencywatch.pinglist`   |
| `/latencywatchreload`    | Reloads the plugin’s config without restarting the server          | `latencywatch.reload`     |

All commands are designed to be lightweight and responsive.

---

## Permissions

Each command requires its corresponding permission node:

- `latencywatch.reload` allows players to reload the plugin configuration.
- `latencywatch.ping` allows players to check their own ping.
- `latencywatch.pinglist` allows players to view the current ping of all online players.

You can manage these permissions using a permissions plugin such as **LuckPerms**. Assign permissions according to player roles and trust levels, ensuring that administrative privileges are granted only to authorized users.

Example commands using LuckPerms:

`/lp user RickPerix permission set latencywatch.reload true`

`/lp user RickPerix permission set latencywatch.ping true`

`/lp user RickPerix permission set latencywatch.pinglist true`

---

## In-Game Feedback

LatencyWatch provides status messages when players use its commands, displaying the requested ping information or confirming configuration reloads.

Messages are designed to be concise and informative, keeping unnecessary chat output to a minimum.

---

## Example Usage

Reload the configuration after modifying `config.yml`:

`/latencywatchreload`

Check your current ping:

`/ping`

View the ping of all online players:

`/pinglist`

---

## Designed for Administrators

LatencyWatch focuses on providing the essential tools for latency monitoring without overwhelming users with unnecessary commands.

Every command has a clear purpose, making the plugin easy to use, manage, and integrate into your server.

---

Minimal commands. Maximum clarity.