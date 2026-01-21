### Radical Cobblemon Trainers (RCT) Integration

The **Radical Cobblemon Trainers (RCT)** integration is an optional feature that allows ShadowedHearts to automatically inject Shadow Pokémon into trainers provided by the RCT mod. This eliminates the need for manual entity tagging, allowing for seamless encounters with Shadow Pokémon during battles with specific trainer types or series (such as Team Rocket).

---

### How the Integration Works

When enabled, the integration hooks into the battle creation process of RCT. Just before a battle begins, ShadowedHearts checks the trainer's type and unique identifier against its configuration. If a match is found, the mod automatically applies the necessary [NPC Shadow Injection](NPC-Shadow-Injection) tags to the NPC entity for that specific battle instance.

*   **Non-Persistent Changes:** Like standard NPC injection, these changes are scoped to the battle. The trainer's persistent party remains unchanged once the fight is over.

---

### Configuration (`common.toml`)

The integration is highly customizable through the `[modIntegrations.rctmod]` section of the `common.toml` configuration file (located in `config/shadowedhearts/common.toml`).

#### 1. General Toggle
*   `enabled`: Set to `true` to enable the automated integration (default: `false`).

#### 2. Logic Sections
The config is divided into three primary sections under `[modIntegrations.rctmod]` that determine the injection mode: `append`, `replace`, and `convert`. Each section supports the following options:

*   **`trainerTypes`**: A list of RCT trainer type IDs (e.g., `["team_rocket", "cypher_grunt"]`). Any trainer of this type will receive Shadow Pokémon.
*   **`typePresets`**: Maps a trainer type to a specific [Injection Preset](NPC-Shadow-Injection#presets) using the format `type=presetId`.
    *   *Example:* `["team_rocket=shadowedhearts/team_rocket"]`
*   **`trainers`**: Targets specific trainer identifiers for precise control. Entries follow the format: `"trainer_id;preset_id;additional_tags"`.
    *   *Example:* `["team_rocket_grunt_0160;shadowedhearts/rocket_grunt;shadowedhearts:shadow_n2"]`
*   **`trainerBlacklist`**: A list of trainer types that should *never* receive Shadow Pokémon, even if they match other criteria.

---

### Snagging from RCT Trainers

Shadow Pokémon added via this integration are automatically marked as **catchable**. Players with a **Snag Machine** can attempt to capture these Pokémon during the battle.

*   **Identification:** Use an **Aura Reader** to identify which Pokémon in the RCT trainer's party are Shadow Pokémon.
*   **Capture:** Follow the standard [Snagging Pokémon from NPCs](Snagging-Pokémon-from-NPCs) process to rescue them.

---

### Practical Example

To make all Team Rocket Grunts in your world carry one Shadow Pokémon (replacing an existing one), your `common.toml` configuration might look like this:

```toml
[modIntegrations.rctmod]
	enabled = true

	[modIntegrations.rctmod.replace]
		trainerTypes = ["team_rocket"]
		typePresets = ["team_rocket=shadowedhearts/team_rocket"]
```