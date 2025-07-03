
## PlaceholdersAPI Reference

### Available Placeholders

#### Player Playtime
| Placeholder | Description | Details
|------------|-------------|-------------|
| `%PTM_playtime%` | Displays the current player's total playtime | Time format is automatically formatted 
| `%PTM_playtime_#%` | Displays the current player's total playtime (in specified time unit) | Available time units (`#`): s (seconds), m (minutes), h (hours), d (days), y (years)
| `%PTM_playtime_<nickname>%` | Displays the total playtime for a specific player | Time format is automatically formatted
| `%PTM_playtime_#_<nickname>%` | Displays the total playtime for a specific player  (in specified time unit) | Available time units (`#`): s (seconds), m (minutes), h (hours), d (days), y (years)

#### First Join Information 
| Placeholder | Description | Details | 
|------------|-------------|-------------| 
|  `%PTM_firstjoin%`  | Displays the current player's first join date | Date format can be customized in config.yml | 
|  `%PTM_firstjoin_<nickname>%`  | Displays the first join date for a specific player | Date format can be customized in config.yml |

#### Last Seen Information


| Placeholder | Description | Details |
|------------|-------------|-------------|
| `%PTM_lastseen_<nickname>%` | Displays the last seen date for a specific player | Date format can be customized in config.yml<br>|
| `%PTM_lastseen_elapsed_<nickname>%` | Displays the elapsed time since a specific player was last seen | Time format is automatically formatted |
| `%PTM_lastseen_elapsed_#_<nickname>%` | Displays the elapsed time in a specific time unit since a player was last seen | - Available time units (`#`): seconds (s), minutes (m), hours (h), days (d), years (y) |

#### Leaderboard Placeholders
| Placeholder | Description | Details |
|------------|-------------|-------------|
| `%PTM_playtime_top_<rank>%` | Displays the total playtime for the player ranked `<rank>` on the leaderboard | - Time format is automatically formatted <br> - Maximum value for `<rank>` is 100 |
| `%PTM_playtime_top_#_<rank>%` | Displays the total playtime (in specified time unit) for the player ranked `<rank>` on the playtime leaderboard | - Maximum value for `<rank>` is 100<br>- Available time units (`#`): s (seconds), m (minutes), h (hours), d (days), y (years) |
| `%PTM_nickname_top_<rank>%` | Displays the username for the player ranked `<rank>` on the leaderboard | Maximum value for `<rank>` is 100 |
| `%PTM_lastseen_top_<rank>%` | Displays the last seen date for the player ranked `<rank>` on the leaderboard | - Maximum value for `<rank>` is 100 <br> -  Date format can be customized in config.yml|
| `%PTM_lastseen_elapsed_top_<rank>%` | Displays the elapsed time since the player ranked `<rank>` was last seen on the server | - Time format is automatically formatted <br> - Maximum value for `<rank>` is 100 |
| `%PTM_lastseen_elapsed_top_#_<rank>%` | Displays the elapsed time (in specified time unit) since the player ranked `<rank>` was last seen on the server | - Maximum value for `<rank>` is 100<br>- Available time units (`#`): s (seconds), m (minutes), h (hours), d (days), y (years) |
| `%PTM_lp_prefix_top_<rank>%` | Displays the LuckPerms prefix for the player ranked `<rank>` on the leaderboard | - Maximum value for `<rank>` is 100<br>- Requires LuckPerms plugin to be installed and enabled |
|  `%PTM_rank%`  | Displays the current player's leaderboard position | If player is not on leaderboard, shows customizable message from `placeholder.not-in-leaderboard-message` config field | 
|  `%PTM_rank_<nickname>%`  | Displays the leaderboard position for a specific player | If player is not on leaderboard, shows customizable message from `placeholder.not-in-leaderboard-message` config field |

#### Join streak placeholders
| Placeholder | Description | Details |
|------------|-------------|-------------|
| `%PTM_joinstreak%` | Displays the current player's absolute join streak | Learn about absolute join streaks [here](./Joinstreaks)|
| `%PTM_joinstreak_<nickname>%` | Displays the absolute join streak for a specific player | Learn about absolute join streaks [here](./Joinstreaks) |



### Datetime format
You can format the datetime information displayed by the placeholders by modifying the field `datetime-format` in the main config file. 

### Error Messages
Placeholders may return the following error messages:
- `"Error: wrong nickname?"` - When the specified player doesn't exist
- `"Error: wrong top position?"` - When the specified leaderboard position is invalid
- `"Error: last seen data missing"` - When last seen data is not available for the player
- LuckPerms related errors such as `luckperms not loaded` and `luckperms retrieve unsuccessful`

These error messages are disabled by default. To activate them, set `enable-errors` to `true` under the `placeholders` field in the config.yaml file.
