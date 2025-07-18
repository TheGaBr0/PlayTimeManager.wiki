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
Goals aren't currenlty **repeatable**, this means that, once a player completes a goal, it can't complete it again. 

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
> ⚠️ If this doesn't work due to incompatibilities, use `/playtimegoal create` command. 
4. Configure requirements and rewards through the goal settings GUI

---

## ⚙️ Goal Settings

Each goal has two main configuration sections accessible through the goal settings GUI:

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

---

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

### Step 4: Activate
Make sure the goal is activated in the main goal settings (look for the red/green concrete button).

---

## 🧪 Example: Top Player Goal

Create a goal that only the #1 playtime player can achieve:

### Requirements:
- **Placeholder Condition**: `%PTM_nickname_top_1% == PLAYER_NAME`

### Rewards:
- **Command**: `/broadcast PLAYER_NAME is our playtime champion!`
- **Message**: `&6&lYou are the ultimate playtime champion!`

This goal will automatically be achieved by whoever is currently #1 on the playtime leaderboard.

---


## ⚙️ Plugin Settings

Located in the config file, these options control the performance and debug behavior of the goal system.

### ⏱️ `goal-check-rate`

```yaml
goal-check-rate: 900
```

- Sets how often (in **seconds**) the plugin checks online players for completed goals.  
- **Default is 900 seconds** (15 minutes).  
- Lowering this value increases responsiveness but **can cause lag** on large servers.

### 🔍 `goal-check-verbose`

```yaml
goal-check-verbose: true
```

- Enables or disables **debug logging** in the console.  
- Useful for monitoring goal checks and troubleshooting.  
- Recommended: `true` for testing, `false` in production.

---