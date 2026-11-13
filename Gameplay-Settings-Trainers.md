These 14 settings in `common.toml` control how Shadowed Hearts uses the Radical Cobblemon Trainers (RCT) catalog. Use a **trainer definition ID** to change one kind of trainer or a **type ID** to give a whole group the same rule. To change just one spawned trainer, select that NPC in the editor using its entity UUID. The defaults below are for Shadowed Hearts **2.0.0-alpha**. [Find your active gameplay file](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Gameplay-Settings#change-a-rule-in-your-world) · [Find a trainer or type ID in game](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Radical-Cobblemon-Trainers-Integration#set-a-rule-in-game)

## Integration and level caps

| TOML key | Default | Accepted values | What it changes |
| --- | --- | --- | --- |
| `modIntegrations.rctmod.enabled` | `true` if RCTMod is loaded when the config is created, otherwise `false` | `true`, `false` | Enables RCT catalog rules when RCTMod is installed. If you added RCTMod to an existing world, check this value in the active file. |
| `modIntegrations.rctmod.limitExpToRCTCap` | `false` | `true`, `false` | With the integration active, limits newly banked Shadow EXP to the owner’s RCT level cap and checks the current owner’s cap again at purification. A Dark Ball’s level reward also respects the capturing player’s cap. Cobblemon’s maximum level still applies. |

## How the game chooses a rule

When preparing a trainer’s team, the game chooses **one catalog rule**.

1. A trainer ID listed in a section’s `trainerBlacklist` skips that section. Other sections can still match.
2. An exact ID in `trainers` takes priority over every type match. If multiple sections match the exact ID, the order is **Replace → Append → Convert**.
3. If there is no exact trainer match, the game checks the trainer’s type in the same section order. Within a section, a `typePresets` mapping wins over a plain `trainerTypes` entry.

The selected section supplies a starting behavior and a maximum of one Shadow Pokémon. Its preset can change those values. Explicit settings on the rule can override its preset, and an individual NPC’s settings can override the catalog rule. To see where a value came from, use `/sh npc inspect <UUID>` on the loaded trainer. [Check a trainer’s effective settings](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Trainer-and-NPC-Editor#if-the-next-battle-looks-wrong)

## Replace rules

**Replace** puts a candidate Pokémon into an existing non-Shadow team slot. The bundled rules match Team Rocket, Team Galactic, and Team Shadow.

| TOML key | Default | Accepted values | What it changes |
| --- | --- | --- | --- |
| `modIntegrations.rctmod.replace.trainerTypes` | `["team_rocket", "team_galactic", "team_shadow"]` | List of RCT type IDs | Matches all trainers of a listed type to Replace. |
| `modIntegrations.rctmod.replace.typePresets` | `["team_rocket=shadowedhearts/team_rocket", "team_galactic=shadowedhearts/team_galactic", "team_shadow=shadowedhearts/team_shadow"]` | List of `type=preset` strings | Matches a type and assigns its preset, even if the type is absent from `trainerTypes`. |
| `modIntegrations.rctmod.replace.trainerBlacklist` | `[]` | List of trainer definition IDs | Excludes these trainers from Replace. |
| `modIntegrations.rctmod.replace.trainers` | `["team_rocket;shadowedhearts/team_rocket;", "team_galactic;shadowedhearts/team_galactic;", "team_shadow;shadowedhearts/team_shadow;"]` | List of trainer entries | Matches exact trainer IDs, with an optional preset and optional settings for each. |

## Append rules

**Append** adds a candidate Pokémon when the team has a free slot. The bundled `normal` rule assigns a preset that changes this behavior to Convert.

| TOML key | Default | Accepted values | What it changes |
| --- | --- | --- | --- |
| `modIntegrations.rctmod.append.trainerTypes` | `["normal"]` | List of RCT type IDs | Matches all trainers of a listed type to Append. |
| `modIntegrations.rctmod.append.typePresets` | `["normal=shadowedhearts/normal_20"]` | List of `type=preset` strings | Matches a type and assigns its preset. |
| `modIntegrations.rctmod.append.trainerBlacklist` | `[]` | List of trainer definition IDs | Excludes these trainers from Append. |
| `modIntegrations.rctmod.append.trainers` | `["normal;shadowedhearts/normal_20;"]` | List of trainer entries | Matches exact trainer IDs to Append, with an optional preset and settings. |

## Convert rules

**Convert** turns eligible members of the trainer’s existing team Shadow. Their species and levels stay the same.

| TOML key | Default | Accepted values | What it changes |
| --- | --- | --- | --- |
| `modIntegrations.rctmod.convert.trainerTypes` | `["normal"]` | List of RCT type IDs | Matches all trainers of a listed type to Convert. |
| `modIntegrations.rctmod.convert.typePresets` | `["normal=shadowedhearts/normal_20"]` | List of `type=preset` strings | Matches a type and assigns its preset. |
| `modIntegrations.rctmod.convert.trainerBlacklist` | `[]` | List of trainer definition IDs | Excludes these trainers from Convert. |
| `modIntegrations.rctmod.convert.trainers` | `["normal;shadowedhearts/normal_20;"]` | List of trainer entries | Matches exact trainer IDs to Convert, with an optional preset and settings. |

Under the shipped settings, the `normal` type matches both Append and Convert. Append wins, then its `normal_20` preset selects **Convert** and rolls **20% per eligible team member**, stopping at one Shadow Pokémon. If the team starts with no Shadows and has exactly two eligible members, it has a **36% chance** to gain one. Both rolls miss 64% of the time. [Bundled trainer examples](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Radical-Cobblemon-Trainers-Integration#two-examples-from-the-default-configuration)

## Give one trainer a different chance

Each `trainers` entry accepts a trainer definition ID by itself or the form `id;preset;tags`. Separate multiple tags with commas. To give one trainer a **100%** conversion roll while keeping the bundled preset’s maximum of one, add the second entry below to the existing list. Replace `example_trainer` with its actual catalog ID and keep any other entries you use.

```toml
[modIntegrations.rctmod.convert]
trainers = [
  "normal;shadowedhearts/normal_20;",
  "example_trainer;shadowedhearts/normal_20;sh_convert_chance_100"
]
```

The first row is the shipped exact-ID rule for `normal`. Its final semicolon leaves the tags field empty. The second row changes the chance for one trainer definition. In a new battle with that trainer, an eligible team with no existing Shadow Pokémon will have one member converted, provided no higher-priority exact-ID rule or individual NPC setting overrides it. [Trainer presets and NPC commands](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/NPC-Shadow-Pok%C3%A9mon-Injection#apply-a-reusable-trainer-preset)
