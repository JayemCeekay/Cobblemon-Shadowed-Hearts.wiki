### Shadowed Hearts Custom Pokemon Properties

This page documents the custom Pokemon properties added by the Shadowed Hearts mod. These properties can be used in Cobblemon property strings (e.g., for commands like `/pokegive`) to customize Pokemon with Shadowed Hearts-specific data. **Many of these do nothing unless the `sh_shadow` property, or the `shadowedhearts:shadow` aspect is already applied.**

| Property Key | Description | Expected Value                                                       | Example(s)                                    |
| :--- | :--- |:---------------------------------------------------------------------|:----------------------------------------------|
| `sh_shadow` | Flag that marks a Pokemon as a Shadow Pokemon. | None (boolean flag)                                                  | `sh_shadow`                                   |
| `sh_shadow_chance` | Sets a percentage chance for the Pokemon to become a Shadow Pokemon upon application. | Integer (0-100), Percentage (e.g., `25%`), or Decimal (e.g., `0.25`) | `sh_shadow_chance=25`, `sh_shadow_chance=0.5` |
| `sh_heartgauge` | Sets the current heart gauge value of a Shadow Pokemon. | Integer                        | `sh_heartgauge=5000`                          |
| `sh_exposure` | Sets the exposure level of the Pokemon. | Double                                                               | `sh_exposure=10.5`                            |
| `sh_immunized` | Marks whether the Pokemon has been immunized. | Boolean (`true`/`false`)                                             | `sh_immunized=true`                           |
| `sh_scent_cooldown`| Sets the timestamp (in milliseconds) of the last scent use. | Long                                                                 | `sh_scent_cooldown=1738159140000`             |
| `sh_xp_buf` | Sets the amount of XP stored in the Pokemon's XP buffer. | Integer                                                              | `sh_xp_buf=5000`                              |
| `sh_ev_buf` | Sets the Effort Values (EVs) stored in the buffer. | 6 comma-separated Integers (HP, Atk, Def, SpA, SpD, Spe)             | `sh_ev_buf=252,252,4,0,0,0`                   |

---

#### Property Details

### `sh_shadow`
*   **Purpose:** Directly applies the shadow aspect to a Pokemon.
*   **Logic:** When applied, it uses `ShadowService` to force the Pokemon into its shadow state.

### `sh_shadow_chance`
*   **Purpose:** Allows for randomized shadow assignment.
*   **Formats:** 
    *   `sh_shadow_chance=25` (25% chance)
    *   `sh_shadow_chance=25%` (25% chance)
    *   `sh_shadow_chance=0.25` (25% chance)

### `sh_ev_buf`
*   **Purpose:** Stores EVs that are currently "buffered" (often used for Shadow Pokemon purification mechanics).
*   **Requirement:** Must contain exactly 6 integer values representing the standard EV stats in order: HP, Attack, Defense, Special Attack, Special Defense, Speed.

### `sh_heartgauge`
*   **Purpose:** Tracks the purification progress of a Shadow Pokemon. A value of 0 indicates the Pokemon is ready for purification.

### `sh_exposure`
*   **Purpose:** Sets the current exposure level of the Pokemon, which directly influences the chances of turning Shadow near Shadowfall Meteoroid blocks.
*   **Value:** A double representing the exposure level.

### `sh_immunized`
*   **Purpose:** Indicates whether the Pokemon has received immunization, potentially protecting it from certain effects or status changes.
*   **Value:** `true` or `false`.

### `sh_scent_cooldown`
*   **Purpose:** Manages the cooldown period for using scents on the Pokemon by storing the epoch timestamp of the last use.
*   **Value:** A long integer representing milliseconds.

### `sh_xp_buf`
*   **Purpose:** Stores accumulated Experience Points (XP) in a buffer, typically released upon purification for Shadow Pokemon.
*   **Value:** An integer representing the total XP stored.