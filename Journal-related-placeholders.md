#### Go back to [Placeholders index](./placeholders)

These placeholders measure playtime over a **rolling window**: a period that always ends now and starts a fixed amount of time back, such as the last 24 hours or the last 7 days. They are computed from the session journal, so they only cover time recorded since the journal was introduced.

## Rolling windows

A window is written as `last<N><unit>`, where `<N>` is a whole number greater than 0 and `<unit>` is one of the [available time units](./placeholders#available-time-units):

| Window | Meaning |
|--------|---------|
| `last30m` | The last 30 minutes |
| `last24h` | The last 24 hours |
| `last7d` | The last 7 days |
| `last2w` | The last 2 weeks |
| `last1mo` | The last month (a month is `month-value-in-days` days, 30 by default) |
| `last1y` | The last 365 days |

In the tables below, `<window>` stands for one of these, for example `last24h`.

## Placeholders

### Current player

| Placeholder | Description | Details |
|------------|-------------|---------|
| `%PTM_playtime_<window>%` | Displays the current player's playtime in the window | Playtime format [can be customized](./playtime-formats) |
| `%PTM_playtime_<window>_#%` | Displays the current player's playtime in the window converted to a specific time unit | Replace `#` with one of the [available time units](./placeholders#available-time-units) |
| `%PTM_afk_playtime_<window>%` | Displays the current player's AFK playtime in the window | Playtime format [can be customized](./playtime-formats) |
| `%PTM_afk_playtime_<window>_#%` | Displays the current player's AFK playtime in the window converted to a specific time unit | Replace `#` with one of the [available time units](./placeholders#available-time-units) |

### Specific player

| Placeholder | Description | Details |
|------------|-------------|---------|
| `%PTM_playtime_<window>_<nickname>%` | Displays a specific player's playtime in the window | Playtime format [can be customized](./playtime-formats) |
| `%PTM_playtime_<window>_#_<nickname>%` | Displays a specific player's playtime in the window converted to a specific time unit | Replace `#` with one of the [available time units](./placeholders#available-time-units) |
| `%PTM_afk_playtime_<window>_<nickname>%` | Displays a specific player's AFK playtime in the window | Playtime format [can be customized](./playtime-formats) |
| `%PTM_afk_playtime_<window>_#_<nickname>%` | Displays a specific player's AFK playtime in the window converted to a specific time unit | Replace `#` with one of the [available time units](./placeholders#available-time-units) |

### Leaderboard

Rolling window leaderboards, such as the most playtime in the last 7 days, are listed on the [Leaderboard](./Leaderboard-related-placeholders#rolling-window-leaderboards) page.

---

## Examples

| Placeholder | Shows |
|-------------|-------|
| `%PTM_playtime_last24h%` | How long the player has played in the last 24 hours |
| `%PTM_playtime_last7d_h%` | The number of hours played in the last 7 days |
| `%PTM_playtime_last7d_Steve%` | How long Steve has played in the last 7 days |

---

## Things to know

- **Vanished time is not counted.** Time spent vanished is removed from both playtime and AFK playtime.
- **Open sessions count.** Players who are online are counted up to the moment the value is refreshed.
- **`ignore-afk-time` does not apply.** `playtime` here is the time spent online, and `afk_playtime` is the part of it spent AFK. Subtract one from the other yourself if you need playtime without AFK.
- **Values are cached.** Placeholders are requested constantly, so the plugin never queries the database when one is displayed. Values are read from memory and refreshed in the background once they are older than the cache time. See below to change it.

---

## Cache settings

```yaml
placeholders:
  # How many seconds before a player's value is refreshed
  journal-cache-seconds: 10
  # The same, for the leaderboards
  journal-top-cache-seconds: 30
```

Lower values are more up to date but ask the database more often. Leaderboards are the most expensive to compute, so they have their own setting. A value that has not been refreshed for ten times its cache time stops being shown and reads as `Loading...` until it is.

---

## Error messages

Error messages are disabled by default. To enable them, set `enable-errors` to `true` under the `placeholders` field in `config.yml`. When they are disabled, the value of `placeholders.default-message` is shown instead.

---

### `"Loading..."`

**Cause:** The value is not in memory yet. This happens the first time a placeholder is used after a restart, or the first time a new window is requested, while the plugin reads it from the journal in the background. It also appears if the player's data has not finished loading after they join.

**Steps to check:**
- It resolves on its own, usually within a second or two. No action is required.
- If it persists, check the server logs for `Could not load journal data for a placeholder` and for database connection problems.

---

### `"Error: Player not found in db"`

**Cause:** No record matching the nickname exists in the database.

**Steps to check:**
- Double-check the spelling and casing of the nickname.
- Confirm the player has joined the server at least once.

---

For errors on the leaderboard placeholders, such as `wrong top position?`, see the [Leaderboard](./Leaderboard-related-placeholders#error-messages) page.
