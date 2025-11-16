# 🎯 Playtime Goals Tutorial

Welcome to the PlayTimeManager **Goal System**! This guide walks you through creating, managing, and customizing playtime goals to reward your players for their dedication.

---

## ⚠️ IMPORTANT ⚠️

> **🚨 CHAT-BASED INPUT COMPATIBILITY**  
> If the chat-based input system doesn't work properly in your server environment, please [read here](./Issues).

> **🔐 ADMINISTRATOR ACCESS ONLY**  
> The goal management GUI (`/playtimegoal`) is designed **exclusively for server administrators**. Only grant the `playtime.goal` permission to trusted staff members, as users with this permission can create, modify, or delete goals and execute powerful reward commands.

---

## 📘 What Are Playtime Goals?

Playtime goals are milestones based on **configurable requirements**. When a player meets all configured requirements, the plugin **automatically executes all configured rewards**.

Goals can be configured **as repeatable** or one-time. Repeatable goals allow players to complete the same goal multiple times, while one-time goals can only be completed once per player.

Requirements can include:

- ⏱️ Specific amount of playtime (optional)
- 🔑 Required permissions or group memberships
- 📊 Placeholder conditions using PAPI placeholders

Rewards can include:

- ✅ Granting permissions and groups (via LuckPerms)  
- 🛠️ Executing commands  
- 💬 Sending messages  
- 🔊 Playing sounds  

Everything can be configured **visually through the in-game GUI**, making it user-friendly and efficient.

⚠️ **WARNING:**  
The goal management GUI (called via `/playtimegoal`) is intended **for server administrators only**. Grant the `playtime.goal` permission **with caution**, as users with access can create, modify, or delete goals and rewards.

---

## 🚀 Getting Started

To open the **goal management interface**, use:

```bash
/playtimegoal
```

> **Permission:** `playtime.goal`  
> **Default Access:** ❌ Disabled by default

This GUI allows you to create, edit, and activate goals, assign rewards, and manage player progression with ease.

---

## ⚒️ Creating a New Goal

To create a new goal:

1. Open the goal management GUI with `/playtimegoal` 
2. Click the **"Create New Goal"** button
3. Follow the chat prompts to enter the goal name
> ⚠️ If the chat input doesn’t work due to compatibility issues, use the /playtimegoal create    command instead. <br>
> In this case, you’ll need to manually edit the goal’s settings in its corresponding YAML configuration file.
1. Configure requirements and rewards through the goal settings GUI

---

## ⚙️ Goal Settings

Each goal has different configuration sections accessible through the goal settings GUI:

### ⏱️ Completion check Section

Each goal has its own individual check rate that can be configured through the goal settings GUI. 

The completion check time rate can be configured in two formats:

**FORMAT 1 - SECONDS (Simple Number)**

This format requires entering a number representing seconds (e.g., 900 for 15 minutes), the check starts counting immediately after server reload/restart, subsequent checks occur every X seconds from the first check.

```yaml
check-time-interval: '900' #will execute each 900 seconds after server startup
```

With this format, `check-time-timezone` field will be ignored.

**FORMAT 2 - CRON EXPRESSION (Scheduled Times)**

This format requires entering a cron schedule with the format: 

```bash
<seconds> <minute> <hour> <day-of-month> <month> <day-of-week>
```

Checks will then occur at fixed times regardless of server restarts. 

I suggest using this website: https://www.freeformatter.com/cron-expression-generator-quartz.html or ChatGPT for generating such schedules (use the keyword '*quartz cron format*').

Examples:

```yaml
check-time-interval: '0 */15 * * * ?' #will execute every 15 minutes at fixed times 

check-time-interval: '0 0 0 * * ?' #will execute daily at midnight (00:00)

check-time-interval: '0 0 0 ? * MON' #will execute weekly on Monday at midnight

check-time-interval: '0 0 0 1 * ?' #will execute monthly on the 1st at midnight
```

In case of this format, the `check-time-timezone` field will be used to determine whether to use server timezone or UTC for cron scheduling:

```yaml
check-time-timezone: server #(default)
#or
check-time-timezone: utc
```

### 📋 Requirements Section

Requirements determine what conditions must be met for a player to achieve the goal. **All configured requirements must be satisfied** for the goal to be completed.

#### ⏱️ Time Requirement
- Set a specific amount of playtime required
- Time format supports: `y` (years), `d` (days), `h` (hours), `m` (minutes), `s` (seconds)
- Example: `40d` for 40 days, `5h,30m` for 5 hours and 30 minutes

#### 🔑 Permission Requirements
- Require players to have specific permissions or group memberships
- Example: `group.newbie` to require players to be in the "newbie" group

#### 📊 Placeholder Conditions
- Create powerful boolean conditions using PAPI placeholders
- Supports placeholders from PlayTimeManager and other plugins
- Uses two-operand expressions with these operators:
  - `==` (equals)
  - `!=` (not equals)
  - `>` (greater than)
  - `<` (less than)
  - `>=` (greater than or equal)
  - `<=` (less than or equal)

**Special Placeholder:** `PLAYER_NAME` can be used to compare against the current player's name.

##### Placeholder Condition Examples:

```
%PTM_nickname_top_1% == PLAYER_NAME
```
> Only gives the goal to the #1 player on the playtime leaderboard

```
%player_exp% >= 50
```
> Requires the player to be level 50 or higher (using PlaceholderAPI's official placeholders)

```
%vault_eco_balance% > 10000
```
> Requires the player to have more than $10,000 (using Vault economy placeholder)

### 🎁 Rewards Section

Configure what happens when a player completes the goal:

- ✅ **Permission Rewards**: Grant permissions and groups automatically thanks to a LuckPerms integration
- 🛠️ **Commands**: Execute server commands (using the `PLAYER_NAME` special placeholder for player name)
- 💬 **Messages**: Send custom messages to the player
- 🔊 **Sounds**: Play sounds for the player


### 📦 Offline Rewards

Control how rewards are handled for offline players:
```yaml
offline-rewards: true
```
If `true`,Players who are offline when completing the goal will receive rewards when they next log in.

> ⚠️ Important Limitation:
> 
> Currently, for performance reasons, only players who were online during the last completion check interval are eligible for offline rewards.
For example, if the goal is checked daily and a player does not join within that day, they will not receive the reward even if offline-rewards is enabled.

### 🔄 Activation & Repeatability

Each goal can be toggled on or off, and configured to be repeatable or one-time.

```yaml
active: true #Determines whether this goal is enabled and tracked by the plugin.
```

```yaml
repeatable: false #Determines if a goal can be completed multiple times by the same player.
```

### 🎨 Customizations
You can customize sounds and messages shown when a player completes a goal.

```yaml
goal-sound: ENTITY_PLAYER_LEVELUP
```

```yaml
goal-message: "&6Congratulations %PLAYER_NAME%! You completed %GOAL_NAME%!"
```

Available placeholders for message:

- `%PLAYER_NAME%` → Player’s name

- `%GOAL_NAME%` → Goal name

- `%TIME_REQUIRED%` → Time required to complete the goal


## 🧪 Example: Veteran Goal

Let's create a goal that rewards loyal players who have been in the "member" group and played for 40 days:

### Step 1: Create the Goal
1. Use `/playtimegoal` and click "Create New Goal"
2. Enter "veteran" as the goal name when prompted

### Step 2: Configure Requirements
In the goal settings GUI, go to the **Requirements** section:
- **Time**: Set to `40d`
- **Permission**: Set to `group.member`

### Step 3: Configure Rewards
In the **Rewards** section:
- **Permission**: Add `group.veteran`
- **Command**: Add `/give PLAYER_NAME diamond 64`
- **Message**: Add `&6Congratulations! You are now a server Veteran!`
- **Sound**: Select `ENTITY_PLAYER_LEVELUP` (that's actually the default sound)

### Step 4: Set a completion check schedule
Click on the compass and input `900`: this will make the goal check for its completion each 15 minutes. 

### Step 4: Activate
Make sure the goal is activated in the main goal settings (look for the red/green concrete button).

---

## 🧪 Example: Top Player Goal

Awarded exclusively to the player with the highest total playtime at the start of each week.

### Completion check: `0 0 0 ? * MON`

### Repeatable: `true`

### Offline rewards: `true`

### Requirements:
- **Placeholder Condition**: `%PTM_nickname_top_1% == PLAYER_NAME`

### Rewards:
- **Command**: `/broadcast PLAYER_NAME is our playtime champion!`
- **Message**: `&6&lYou are the ultimate playtime champion!`

Every Monday at midnight, the system checks who holds the #1 position on the playtime leaderboard. The top player will receive the reward even if they're offline at the time, as long as they joined the server at least once during the week.

---
