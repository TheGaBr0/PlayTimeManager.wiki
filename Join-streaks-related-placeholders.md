#### Go back to [Placeholders index](./placeholders)

## Placeholders

### Join streak

| Placeholder                            | Description                                             | Details                                                 |
| -------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------- |
| `%PTM_joinstreak%`                     | Displays the current player's absolute join streak      | Learn about absolute join streaks [here](./Joinstreaks) |
| `%PTM_joinstreak_<nickname>%`          | Displays the absolute join streak for a specific player | Learn about absolute join streaks [here](./Joinstreaks) |
| `%PTM_relative_joinstreak%`            | Displays the current player's relative join streak      | Learn about relative join streaks [here](./Joinstreaks) |
| `%PTM_relative_joinstreak_<nickname>%` | Displays the relative join streak for a specific player | Learn about relative join streaks [here](./Joinstreaks) |

### Streak rewards

Streak reward placeholders let you query the state and metadata of configured join streak rewards.

#### **Single-join rewards** (reward triggers at one specific join count):

| Placeholder                                      | Description                                                                |
| ------------------------------------------------ | -------------------------------------------------------------------------- |
| `%PTM_streak_reward_<id>_<property>%`            | Displays the given property of a single-join reward for the current player |
| `%PTM_streak_reward_<id>_<property>_<nickname>%` | Displays the given property of a single-join reward for a specific player  |

#### **Range rewards** (reward covers a range of join counts — use dot notation to select a sub-instance):

| Placeholder                                                      | Description                                                                                      |
| ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| `%PTM_streak_reward_<id>.<requiredJoins>_<property>%`            | Displays the given property for a specific sub-instance of a range reward for the current player |
| `%PTM_streak_reward_<id>.<requiredJoins>_<property>_<nickname>%` | Displays the given property for a specific sub-instance of a range reward for a specific player  |

* `<id>` — the reward's integer ID
* `<requiredJoins>` — the specific join count within the reward's range to query
* `<property>` — one of the available properties

---

## Available properties

### Nickname-supported properties

The `<nickname>` parameter is only supported for the following properties:

| Property        | Description                                                                    | Return value      |
| --------------- | ------------------------------------------------------------------------------ | ----------------- |
| `received`      | Whether the player has already received this reward                            | `true` or `false` |
| `to_be_claimed` | Whether this reward is pending collection and has not yet expired              | `true` or `false` |
| `expired`       | Whether this reward was queued for the player but expired before being claimed | `true` or `false` |

These properties may be queried for a specific player using:
`%PTM_streak_reward_<id>_<property>_<nickname>%`

---

### Non-nickname properties

The following properties do **not** support the `<nickname>` parameter and always resolve for the current player only:

| Property             | Description                                                       | Return value                |
| -------------------- | ----------------------------------------------------------------- | --------------------------- |
| `required_joins`     | The join count requirement for this reward, formatted for display | String (e.g. `7` or `5–10`) |
| `description`        | The reward's description text                                     | String                      |
| `reward_description` | The reward's reward description text                              | String                      |
| `repeatable`         | Whether this reward can be received more than once                | `true` or `false`           |

---

## Error messages

Error messages are disabled by default. To enable them, set `enable-errors` to `true` under the `placeholders` field in `config.yaml`.

---

### "Error: invalid reward id"

**Cause:** The `<id>` segment could not be parsed as a non-negative integer.

**Steps to check:**

* Ensure `<id>` contains only digits with no extra characters (e.g. `3`, not `3a` or `-1`).

---

### "Error: invalid required joins"

**Cause:** The `<requiredJoins>` segment after the dot could not be parsed as a non-negative integer.

**Steps to check:**

* Ensure the value between the dot and the next underscore is a plain integer (e.g. `streak_reward_2.5_received`).

---

### "Error: reward not found"

**Cause:** No reward with the given `<id>` exists in the reward registry.

**Steps to check:**

* Verify the reward ID against your configured rewards. IDs are assigned at startup from the reward files.

---

### "Error: reward has join range, specify join count"

**Cause:** The referenced reward covers a range of join counts, but no `<requiredJoins>` qualifier was provided.

**Steps to check:**

* Use dot notation, e.g. `%PTM_streak_reward_2.7_received%`.

---

### "Error: reward has no join range"

**Cause:** A single-join reward was queried with a range qualifier.

**Steps to check:**

* Remove the dot qualifier and use `%PTM_streak_reward_2_received%` style format.

---

### "Error: join count out of reward range"

**Cause:** The `<requiredJoins>` value is outside the configured reward range.

**Steps to check:**

* Ensure the value is within `minRequiredJoins` and `maxRequiredJoins`.

---

### "Error: unknown streak reward placeholder"

**Cause:** Invalid property or malformed placeholder.

**Steps to check:**

* Ensure property is one of the available properties listed above.
* Verify correct format: `streak_reward_<id>_<property>` or `streak_reward_<id>.<requiredJoins>_<property>`.

---

### "Error: user not found"

**Cause:** The current online player's session could not be resolved.

**Steps to check:**

* Ensure the player is properly registered in `OnlineUsersManager`.
* If persistent, check server logs.
