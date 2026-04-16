# Placeholders — Overview

PlaytimeManager exposes placeholders through [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/).

---

## Categories

| Page | Description |
|------|-------------|
| [Playtime](./placeholders-playtime) | Total and AFK playtime for the current player or by nickname, with optional time unit conversion |
| [Player Info](./placeholders-player-info) | First join date and last seen data for the current player or by nickname |
| [Leaderboard](./placeholders-leaderboard) | Playtime, username, last seen, and LuckPerms prefix for players ranked by playtime; also exposes the current player's rank |
| [Join Streaks](./placeholders-join-streaks) | Absolute and relative join streaks, plus streak reward state and metadata |
| [Goals](./Goals-related-placeholders) | Goal completion count and per-goal completion status for the current player or by nickname |

---

## Error messages

Error messages are **disabled by default**. To enable them, set `enable-errors: true` under the `placeholders` field in `config.yml`.

```yaml
placeholders:
  enable-errors: true
```