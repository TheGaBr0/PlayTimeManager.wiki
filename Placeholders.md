# Placeholders — Overview

PlaytimeManager exposes placeholders through [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/).

---

## Categories

| Page | Description |
|------|-------------|
| [Playtime](./Playtime-related-placeholders) | Total and AFK playtime for the current player or by nickname, with optional time unit conversion |
| [Player Info](./Player-info-related-placeholders) | First join date and last seen data for the current player or by nickname |
| [Leaderboard](./Leaderboard-related-placeholders) | Playtime, username, last seen, and LuckPerms prefix for players ranked by playtime, including rankings over a rolling window; also exposes the current player's rank |
| [Join Streaks](./Join-streaks-related-placeholders) | Absolute and relative join streaks, plus streak reward state and metadata |
| [Goals](./Goals-related-placeholders) | Goal completion count and per-goal completion status for the current player or by nickname |
| [Journal](./Journal-related-placeholders) | Playtime and AFK playtime over a rolling window (last 24 hours, last 7 days...) for the current player or by nickname |

---

## Datetime format

You can format the datetime information displayed by the placeholders by modifying the field datetime-format in the main `config.yml` file.

## Available time units

You can replace `#` in placeholders with one of the following options:

- `s` -> seconds
- `m` -> minutes
- `h` -> hours
- `d` -> days
- `w` -> weeks
- `mo` -> months (by default a month is equal to 30 days, you can configure this option in `config.yml`)
- `y` -> years
- `mc` -> minecraft days (a day in minecraft is equal to 20 minutes of playtime)

## Error messages

Error messages are **disabled by default**. To enable them, set `enable-errors: true` under the `placeholders` field in `config.yml`.

```yaml
placeholders:
  enable-errors: true
```