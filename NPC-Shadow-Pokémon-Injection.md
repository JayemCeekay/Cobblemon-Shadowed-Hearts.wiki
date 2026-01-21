### NPC Shadow Pokémon Injection

The **NPC Shadow Pokémon Injection** system allows server owners and map makers to manually designate any NPC to use Shadow Pokémon by applying specific Minecraft entity tags. This is handled by the **NPC Shadow Injector**, which mutates the NPC's party just before a battle begins. These changes are scoped specifically to the battle instance, meaning the NPC's actual persistent party remains untouched after the fight ends.

---

### Features of NPC Shadow Injection

The injector is highly customizable through a variety of entity tags that control how, when, and which Pokémon are turned into Shadow Pokémon.

#### 1. Enabling Shadow Injection
To enable Shadow Pokémon for an NPC, you must add the primary opt-in tag:
*   `shadowedhearts:shadow_party`: Required for any injection to occur.

#### 2. Injection Modes
Modes determine how the NPC's party is modified. Use one of the following:
*   **Convert (Default):** `shadowedhearts:shadow_mode_convert`
    *   Randomly selects existing Pokémon in the NPC's party and transforms them into Shadow Pokémon.
*   **Append:** `shadowedhearts:shadow_mode_append`
    *   Adds new Shadow Pokémon to the NPC's party, up to the maximum limit of 6.
*   **Replace:** `shadowedhearts:shadow_mode_replace`
    *   Replaces existing non-Shadow Pokémon in the party with entirely new Shadow species.

#### 3. Configuration and Advanced Features
*   **Shadow Count:** Use `shadowedhearts:shadow_n[1-6]` (e.g., `shadowedhearts:shadow_n2`) to specify the number of Shadow Pokémon to inject.
*   **Level Policies:** Control the levels of injected/appended Pokémon:
    *   `shadowedhearts:lvl_match`: Injected Pokémon match the level of the NPC's lead Pokémon.
    *   `shadowedhearts:lvl_fixed_<number>`: Sets a specific level (e.g., `shadowedhearts:lvl_fixed_50`).
    *   `shadowedhearts:lvl_plus_<number>`: Adds a level offset relative to the lead Pokémon (e.g., `shadowedhearts:lvl_plus_5`).
*   **Species Pools:** `shadowedhearts:pool/<namespace>/<path>` (e.g., `shadowedhearts:pool/shadowedhearts/team_rocket_kanto`) allows you to specify a custom datapack-defined pool from which to pull Shadow species for Append or Replace modes.
*   **Uniqueness:** `shadowedhearts:unique` ensures the injector does not add species that are already present in the NPC's party (useful for Append/Replace modes).
*   **Convert Chance:** `shadowedhearts:convert_chance_<0-100>` adds a percentage-based gate to each potential conversion slot, making the injection chance-based per-Pokémon.
*   **Evolution Enforcement:** `shadowedhearts:lvl_enforce_evo_min` ensures that randomly selected species from pools or clones meet their minimum evolution level requirements relative to their assigned level.
*   **Presets:** `shadowedhearts:preset/<preset_id>` (e.g., `shadowedhearts:preset/rocket_grunt_standard`) applies a predefined set of aspects and tags defined in datapacks.
*   **Deterministic RNG:** The injection logic uses a seed derived from the NPC's UUID and the specific Battle ID. This ensures that a specific encounter is consistent if reloaded, but varies between different NPCs and different battles.

#### 4. Catching "Snaggable" Pokémon
One of the most important features of NPC Shadow Injection is that it removes the standard "uncatchable" flag from the injected Pokémon. 
*   **Snag Machine:** Players equipped with a Snag Machine (or using Snag Balls) can "rescue" these Shadow Pokémon from the NPC during the battle.
*   **Original Trainer:** Snagged Pokémon are marked with a mysterious `?????` original trainer to reflect their corrupted past.

#### 5. Practical Usage (Commands)
You can manage these tags on NPCs in-game using the built-in shadow commands:
*   `/shadow npc tag add <targets> <tag>`: Adds an injection tag to the targeted NPC(s).
*   `/shadow npc tag remove <targets> <tag>`: Removes an injection tag.
*   Example: `/shadow npc tag add @e[type=cobblemon:npc,limit=1] shadowedhearts:shadow_party`
