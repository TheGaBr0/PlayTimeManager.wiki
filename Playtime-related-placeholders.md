#### Go back to [Placeholders index](./placeholders)

## Placeholders

### Current player

| Placeholder | Description | Details |
|------------|-------------|---------|
| `%PTM_playtime%` | Displays the current player's total playtime | Playtime format [can be customized](./configuration#playtime-format) |
| `%PTM_afk_playtime%` | Displays the current player's AFK playtime | Playtime format [can be customized](./configuration#playtime-format) |
| `%PTM_playtime_#%` | Displays the current player's total playtime converted to a specific time unit | Replace `#` with one of the [available time units](#available-time-units) |
| `%PTM_afk_playtime_#%` | Displays the current player's AFK playtime converted to a specific time unit | Replace `#` with one of the [available time units](#available-time-units) |
 
### Specific player
 
| Placeholder | Description | Details |
|------------|-------------|---------|
| `%PTM_playtime_<nickname>%` | Displays the total playtime for a specific player | Playtime format [can be customized](./configuration#playtime-format) |
| `%PTM_afk_playtime_<nickname>%` | Displays the AFK playtime for a specific player | Playtime format [can be customized](./configuration#playtime-format) |
| `%PTM_playtime_#_<nickname>%` | Displays the total playtime for a specific player converted to a specific time unit | Replace `#` with one of the [available time units](#available-time-units) |
| `%PTM_afk_playtime_#_<nickname>%` | Displays the AFK playtime for a specific player converted to a specific time unit | Replace `#` with one of the [available time units](#available-time-units) |

---

## AFK time calculations

If the `ignore-afk-time` configuration option is set to `true`, AFK time will be excluded from total playtime calculations. This affects the following placeholders:

- `%PTM_playtime%`
- `%PTM_playtime_#%`
- `%PTM_playtime_<nickname>%`
- `%PTM_playtime_#_<nickname>%`
- `%PTM_playtime_top_<rank>%`
- `%PTM_playtime_top_#_<rank>%`

---

## Available time units

Replace `#` in any placeholder with one of the following:

| Unit | Description |
|------|-------------|
| `s` | Seconds |
| `m` | Minutes |
| `h` | Hours |
| `d` | Days |
| `w` | Weeks |
| `mo` | Months (default: 30 days — configurable in `config.yml`) |
| `y` | Years |
| `mc` | Minecraft days (1 Minecraft day = 20 minutes of playtime) |

---

## Error messages

Error messages are disabled by default. To enable them, set `enable-errors` to `true` under the `placeholders` field in `config.yaml`.

---

### `"Error: couldn't get playtime"`
 
**Cause:** An exception was thrown while retrieving the current online player's playtime. This typically means the player's session is `null` at evaluation time.
 
**Steps to check:**
- This should not occur for a player who is actively online. If it persists, check for session management errors in the server logs and contact me on discord.
 
---
 
### `"Error: couldn't get AFK playtime"`
 
**Cause:** An exception was thrown while retrieving the current online player's AFK playtime. This typically means the player's session is `null` at evaluation time.
 
**Steps to check:**
- This should not occur for a player who is actively online. If it persists, check for session management errors in the server logs and contact me on discord.
 
---
 
### `"Error: Player not found in db"`
 
**Cause:** No record matching the provided nickname exists in the database.
 
**Steps to check:**
- Double-check the spelling and casing of the nickname — it must match exactly as stored.
- Confirm the player has joined the server at least once. Players who have never connected have no database record.
 
---
 
### `"Loading..."`
 
**Cause:** The plugin found the player's UUID but their data has not yet been fully loaded from the database. This is a transient state that occurs briefly after a player joins.
 
**Steps to check:**
- This resolves automatically within a second or two. No action required under normal conditions.
- If the message persists, check for database connection issues or thread pool exhaustion in the server logs.
 
