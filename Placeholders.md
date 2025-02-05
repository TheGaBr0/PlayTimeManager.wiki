## PlaceholdersAPI Reference

### Available Placeholders

#### Player Playtime
| Placeholder | Description |
|------------|-------------|
| `%PTM_PlayTime%` | Displays the current player's total playtime |
| `%PTM_PlayTime_<nickname>%` | Displays the total playtime for a specific player |

#### Last Seen Information
| Placeholder | Description |
|------------|-------------|
| `%PTM_Lastseen_<nickname>%` | Shows when a specific player was last seen (date) |
| `%PTM_Lastseen_Elapsed_<nickname>%` | Shows how long it's been since a player was last seen (formatted duration) |

#### Leaderboard Placeholders
| Placeholder | Description | Constraints |
|------------|-------------|-------------|
| `%PTM_PlayTime_Top_#%` | Shows the playtime of the player at position `#` on the leaderboard | Maximum value for `#` is 100 |
| `%PTM_Nickname_Top_#%` | Shows the username of the player at position `#` on the leaderboard | Maximum value for `#` is 100 |
| `%PTM_Lastseen_Top_#%` | Shows when the player at position `#` was last seen (date) | Maximum value for `#` is 100 |
| `%PTM_Lastseen_Elapsed_Top_#%` | Shows how long it's been since the player at position `#` was last seen | Maximum value for `#` is 100 |

### Datetime format
You can format the datetime information displayed by the placeholders by modifying the field `datetime-format` in the main config file. 

### Error Messages
Placeholders may return the following error messages:
- `"Error: wrong nickname?"` - When the specified player doesn't exist
- `"Error: wrong top position?"` - When the specified leaderboard position is invalid
- `"Error: last seen data missing"` - When last seen data is not available for the player