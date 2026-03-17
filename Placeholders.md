## PlaceholdersAPI Reference

### Available Placeholders

#### Player Playtime
| Placeholder | Description | Details
|------------|-------------|-------------|
| `%PTM_playtime%` | Displays the current player's total playtime | Playtime format [can be customized](#playtime-format)
| `%PTM_afk_playtime%` | Displays the current player's afk playtime | Playtime format [can be customized](#playtime-format)
| `%PTM_playtime_#%` | Displays the current player's total playtime converted to the specified time unit | Replace `#` with one of the [available time units](#available-time-units)
| `%PTM_afk_playtime_#%` | Displays the current player's afk playtime converted to the specified time unit | Replace `#` with one of the [available time units](#available-time-units)
| `%PTM_playtime_<nickname>%` | Displays the total playtime for a specific player | Playtime format [can be customized](#playtime-format)
| `%PTM_afk_playtime_<nickname>%` | Displays the afk playtime for a specific player | Playtime format [can be customized](#playtime-format)
| `%PTM_playtime_#_<nickname>%` | Displays total playtime for a specific player converted to the specified time unit | Replace `#` with one of the [available time units](#available-time-units)
| `%PTM_afk_playtime_#_<nickname>%` | Displays the afk playtime for a specific player converted to the specified time unit | Replace `#` with one of the [available time units](#available-time-units)

#### First Join Information 
| Placeholder | Description | Details | 
|------------|-------------|-------------| 
|  `%PTM_firstjoin%`  | Displays the current player's first join date | Datetime format [can be customized](#datetime-format) | 
|  `%PTM_firstjoin_<nickname>%`  | Displays the first join date for a specific player | Datetime format [can be customized](#datetime-format) |

#### Last Seen Information
| Placeholder | Description | Details |
|------------|-------------|-------------|
| `%PTM_lastseen_<nickname>%` | Displays the last seen date for a specific player | Datetime format [can be customized](#datetime-format)<br>|
| `%PTM_lastseen_elapsed_<nickname>%` | Displays the elapsed time since a specific player was last seen | Playtime format [can be customized](#playtime-format) |
| `%PTM_lastseen_elapsed_#_<nickname>%` | Displays the elapsed time since last seen date of a specific player converted to the specified time unit | Replace `#` with one of the [available time units](#available-time-units)

#### Leaderboard Placeholders
| Placeholder | Description | Details |
|------------|-------------|-------------|
| `%PTM_playtime_top_<rank>%` | Displays the total playtime for the player ranked `<rank>` on the leaderboard | - Playtime format [can be customized](#playtime-format) <br> - Maximum value for `<rank>` is 100 |
| `%PTM_playtime_top_#_<rank>%` | Displays the total playtime (in specified time unit) for the player ranked `<rank>` on the playtime leaderboard | - Maximum value for `<rank>` is 100<br>- Replace `#` with one of the [available time units](#available-time-units) |
| `%PTM_nickname_top_<rank>%` | Displays the username for the player ranked `<rank>` on the leaderboard | Maximum value for `<rank>` is 100 |
| `%PTM_lastseen_top_<rank>%` | Displays the last seen date for the player ranked `<rank>` on the leaderboard | - Maximum value for `<rank>` is 100 <br> -  Datetime format [can be customized](#datetime-format)|
| `%PTM_lastseen_elapsed_top_<rank>%` | Displays the elapsed time since the player ranked `<rank>` was last seen on the server | - Playtime format [can be customized](#playtime-format) <br> - Maximum value for `<rank>` is 100 |
| `%PTM_lastseen_elapsed_top_#_<rank>%` | Displays the elapsed time (in specified time unit) since the player ranked `<rank>` was last seen on the server | - Maximum value for `<rank>` is 100<br>- Replace `#` with one of the [available time units](#available-time-units) |
| `%PTM_lp_prefix_top_<rank>%` | Displays the LuckPerms prefix for the player ranked `<rank>` on the leaderboard | - Maximum value for `<rank>` is 100<br>- Requires LuckPerms plugin to be installed and enabled |
|  `%PTM_rank%`  | Displays the current player's leaderboard position | If player is not on leaderboard, shows customizable message from `placeholder.not-in-leaderboard-message` config field | 
|  `%PTM_rank_<nickname>%`  | Displays the leaderboard position for a specific player | If player is not on leaderboard, shows customizable message from `placeholder.not-in-leaderboard-message` config field |

#### Join streak placeholders
| Placeholder | Description | Details |
|------------|-------------|-------------|
| `%PTM_joinstreak%` | Displays the current player's absolute join streak | Learn about absolute join streaks [here](./Joinstreaks)|
| `%PTM_joinstreak_<nickname>%` | Displays the absolute join streak for a specific player | Learn about absolute join streaks [here](./Joinstreaks) |

# Configuration options and additional details

### Playtime Format

To apply a custom playtime format to any placeholder that displays formatted playtime, append "`:format-name`" to the end of the placeholder, where `format-name` matches your custom format file (without the `.yml` extension).

For more information on creating and using custom playtime formats, see the [Playtime Formats](./playtime-formats) page.

### Datetime format
You can format the datetime information displayed by the placeholders by modifying the field `datetime-format` in the main config file. 

### AFK time calculations
If the `ignore-afk-time` configuration option is set to true then AFK time will be excluded from total playtime calculations used throughout the plugin. This includes the 
following placeholders:
- `%PTM_playtime%`
- `%PTM_playtime_#%`
- `%PTM_playtime_<nickname>%`
- `%PTM_playtime_#_<nickname>%`
- `%PTM_playtime_top_<rank>%`
- `%PTM_playtime_top_#_<rank>%`
- `%PTM_playtime_top_#_<rank>%`
- `%PTM_playtime_top_<rank>%`

### Available time units
You can replace `#` in placeholders with one of the following options:
- `s` -> seconds
- `m` -> minutes
- `h` -> hours
- `d` -> days
- `w` -> weeks
- `mo` -> months (by default a month is equal to 30 days, you can configure this option in `config.yml`)
- `y` -> years
- `mc` -> minecraft days (a day in minecraft is equal to 20 minutes of playtime)

## Error Messages
Placeholders may return the following error messages:
- `"Error: wrong nickname?"` - When the specified player doesn't exist
- `"Error: wrong top position?"` - When the specified leaderboard position is invalid
  - A typical case occurs when the database has 10 players (or less than 100), but you attempt to access the 11th entry.
- `"Error: last seen data missing"` - When last seen data is not available for the player
- LuckPerms related errors such as `luckperms not loaded` and `luckperms retrieve unsuccessful`

These error messages are disabled by default. To activate them, set `enable-errors` to `true` under the `placeholders` field in the config.yaml file.

