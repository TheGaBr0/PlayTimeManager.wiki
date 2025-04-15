# WORK IN PROGRESS

# 🎯 Playtime Goals Tutorial

Welcome to the PlayTimeManager **Goal System**! This guide walks you through creating, managing, and customizing playtime goals to reward your players for their dedication.

---

## 📘 What Are Playtime Goals?

Playtime goals are milestones based on a **specific amount of playtime**. When a player reaches the required playtime, the plugin **automatically executes all configured actions**.

These actions can include:

- 🎁 Granting permissions  
- 🏷️ Assigning ranks (via LuckPerms)  
- 🧠 Executing commands  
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

## ⚒️ Creating or Modifying a Goal

Use the following command:

```bash
/playtimegoal set <goalname> time:<time> [activate:true/false]
```

### Parameters:

- `goalname` – Unique identifier for the goal  
- `time` – Required playtime to complete the goal  
- `activate` – Optional (`true` or `false`), default is `false`

### ⏱️ Time Format

Time can include multiple units:  
- `d` = days  
- `h` = hours  
- `m` = minutes  
- `s` = seconds  

Separate units with commas.

#### Examples:

```bash
/playtimegoal set veteran time:40d activate:true
```
> Creates and activates a `veteran` goal that requires **40 days** of playtime.

---

## 🧪 Example: Veteran Goal

Let’s say we want to reward your most loyal players with a **Veteran rank** after 40 days of playtime.

### Step 1: Create the Goal

```bash
/playtimegoal set veteran time:40d activate:true
```

### Step 2: Open the GUI

Use `/playtimegoal`, select the `veteran` goal, and configure:

- ✅ **Permission Reward**: `group.veteran`  
- 🛠️ **Command**: `/give %player% diamond 3`  
- 💬 **Message**: `&6You are now a server Veteran!`  
- 🔊 **Sound**: Choose from a list (e.g., `ENTITY_PLAYER_LEVELUP`)

> All of these reward actions can be added and customized directly in the GUI — no manual config editing required!

---

## 🗑️ Remove a Goal

```bash
/playtimegoal remove <goalname>
```

```bash
/playtimegoal remove veteran
```

---

## ✏️ Rename a Goal

```bash
/playtimegoal rename <oldname> <newname>
```

```bash
/playtimegoal rename veteran elite
```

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
