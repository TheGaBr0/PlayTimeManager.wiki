# Playtime Commands Reference

List of available commands:

- [/playtime](#playtime) 
- [/playtime \<playername\>](#playtime-playername)
- [/playtimegoal](#playtimegoal)
- [/playtimeaverage](#playtimeaverage)
- [/playtimepercentage](#playtimepercentage-time)
- [/playtimetop](#playtimetop-page)
- [/playtimejoinstreak](#playtimejoinstreak)
- [/claimrewards](#claimrewards)
- [/playtimereload](#playtimereload)
- [/playtimebackup](#playtimebackup)

## `/playtime`
Shows your own playtime statistics.


**Permission:** `playtime`  
**Default Access:** Enabled for all players

## `/playtime <playername>`
Shows another player's playtime.

**Permission:** `playtime.others`  
**Default Access:** Disabled

### Playtime subcommands

### `/playtime <playername> add <time>`
Adds playtime to a specified player. 

>⚠️️️ This will modify the artificial playtime record. It will not affect the server's `play_one_minute` statistic or the actual playtime stored by the plugin. Instead, it will only update an additional record that is combined with the actual playtime.

**Permission:** `playtime.others.modify`  
**Default Access:** Disabled

**Time Format:**
- Multiple time units can be specified, separated by commas
- Player's total playtime cannot exceed `Long.MAX_VALUE` (approximately 14.6 million years)

**Examples:**
```bash
/playtime TheGabro add 1d,4h,3m 
/playtime Steve add 20s,1y,3d 
```

### `/playtime <playername> remove <time>`
Removes playtime from a specified player.

>⚠️️️ This will modify the artificial playtime record. It will not affect the server's `play_one_minute` statistic or the actual playtime stored by the plugin. Instead, it will only update an additional record that is combined with the actual playtime.

**Permission:** `playtime.others.modify`  
**Default Access:** Disabled 

**Time Format:**
- Multiple time units can be specified, separated by commas
- Player's total playtime cannot go below `0`

**Examples:**
```bash
/playtime TheGabro remove 1d,4h,3m 
/playtime Steve remove 20s,1y,3d 
```

### `/playtime <playername> reset [all|db|stats|joinstreak]`
Resets playtime data of players.

**Permission:** `playtime.others.modify`  
**Default Access:** Disabled

**Usage:**  
- Use player name to reset specific player
- Use `*` instead of `<playername>` to apply the reset action to all users. This requires the permission `playtime.others.modify.all` 
- If no parameter is specified, it defaults to `all`. 

**Parameters:**
- `all`: Resets both database records and the server's playtime statistics.
- `db`: Resets database records only. This inlcudes:
    - Total playtime (both artificial and actual)
    - Achieved goals
    - First join and last seen data
- `stats`: Resets only the server's `play_one_minute` statistic, which is stored in the world's stats folder.
- `joinstreak`: Resets both absolute and relative join streak records to 0.
    - Learn about different types of join streaks [here](./Join-streaks). 

**Important:** This action cannot be undone. 

### `/playtime <playername> stats`
Shows playtime stats of the specified player.

**Permission:** `playtime.others.stats`  
**Default Access:** Disabled

This includes:
- Playtime
- Artificial playtime (modified with add/remove subcommands)
- Join date
- Last seen date
- Time elapsed since last seen date
- Goals achieved

## `/playtimegoal`
> For a tutorial on goals you can take a look [here](./Goals).

Opens the goal management interface.

**Permission:** `playtime.goal`  
**Default Access:** Disabled <br>
**Alias:** `/ptgoal`

### Playtimegoal subcommands

**Permission:** `playtime.goal`  
**Default Access:** Disabled

### `/playtimegoal set <goalname> time:<time> [activate:true/false]`
Creates or modifies playtime goals.

**Parameters:**
- `time`: Required playtime
- `activate`: Optional, defaults to `false` . If a goal is set to `false`, the goal completion check schedule will not take it into consideration. 

**Time Format:**
- Multiple time units can be specified, separated by commas

**Examples:**
```bash
/playtimegoal set goal1 time:30d,20h activate:true
# Creates a new goal named "goal1" that requires 30 days and 20 hours to complete
# The goal will be active (can be achieved by players)

/playtimegoal set goal1 time:35d,20h
# Updates the existing "goal1" to require 35 days and 20 hours instead
# Since activate parameter is not specified, it keeps its previous activation state

/playtimegoal set goal2 time:30d,20h 
# Creates a new goal named "goal2" that requires 30 days and 20 hours to complete
# Since activate parameter is not specified, it is set to false by default
```

### `/playtimegoal remove <goalname>`
Deletes an existing playtime goal.

**Example:**
```bash
/playtimegoal remove goal1
```

### `/playtimegoal rename <goalname> <newgoalname>`
Renames an existing goal 

**Example:**
```bash
/playtimegoal rename goal2 goal1
```

## `/playtimeaverage`
Displays average playtime across all stored players.

**Permission:** `playtime.average`  
**Default Access:** Disabled<br>
**Alias:** `/ptavg`

## `/playtimepercentage <time>`
Shows statistics for players meeting or exceeding specified playtime.

**Permission:** `playtime.percentage`  
**Default Access:** Disabled<br>
**Alias:** `/ptpercent`

**Time Format:**
- Multiple time units can be specified, separated by commas

**Example:**
```bash
/playtimepercentage 30d
#Shows the percentage and number of players who have played for 30 days or more
```

## `/playtimetop [page]`
Displays a leaderboard of the 100 players with highest playtime.

**Permission:** `playtime.top`  
**Default Access:** Disabled <br>
**Alias:** `/pttop`

>✅ The chat output of this command can be completely customized in `Translation/Commands/commands-config.yml`.

**Usage:**  
- Maximum amount is 100 and can't currently be changed
- Pages are represented as p1, p2, p3... (up to p10). These are not mandatory and you can use the clickable arrows in chat to switch page. 
- Each page displays 10 players maximum
- If page is not specified, defaults to first page (p1)

**Example:**
```bash
/playtimetop 30 p1
#Shows the first page of top 30 players sorted by playtime
/playtimetop 30 p2
#Shows the second page of top 30 players sorted by playtime
```

## `/playtimejoinstreak`
> 🔎 For a tutorial on join streak based rewards you can take a look [here](./Join-streaks).

Opens the join streak rewards management GUI

**Permission:** `playtime.joinstreak`  
**Default Access:** Disabled <br>
**Alias:** `/ptjsk`

### Playtimejoinstreak subcommands

### `/playtimejoinstreak seeplayer <playername>`
Opens the **same visual GUI** as `/claimrewards`, but viewed from the perspective of the **target player**.

> ⚠️ **Important:** This GUI is **read-only** when viewing another player’s rewards. Admins **cannot claim or modify** rewards through this interface.

**Permission:** `playtime.joinstreak.seeplayer`  
**Default Access:** Disabled

## `/claimrewards`
Opens the GUI to claim available rewards

**Permission:** `playtime.joinstreak.claim` 
**Default Access:** Enabled

`playtime.joinstreak.claim` grants the permission to use `/claimrewards`. As explained [here](./Join-streaks) this allows players to manually claim their rewards based on their current join streak.<br>

Alternatively, players with the `playtime.joinstreak.claim.automatic` permission will automatically receive their rewards without needing to use the command.

## `/playtimereload`
Refreshes system configuration and goals.

**Effects:**
- Reloads config.yaml
- Reloads goals
- Restarts goal completion check schedule

**Permission:** `playtime.reload`  
**Default Access:** Disabled <br>
**Alias:** `/ptreload`

## `/playtimebackup` 
Triggers a  manual database backup.

**Permission:** `playtime.backup`  
**Default Access:** Disabled <br>
**Alias:** `/ptbkp`

## Global Permission
Using `playtime.*` grants access to all playtime commands.

**Permission:** `playtime.*`  
**Default Access:** OP only