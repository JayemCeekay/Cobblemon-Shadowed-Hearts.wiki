Use the Radical Cobblemon Trainers (RCT) integration to give a particular trainer or an entire trainer type a Shadow Pokémon. Install RCTMod and its dependencies on the server. Shadowed Hearts enables the integration by default when it detects RCTMod. If catalog rules appear to have no effect, check `enabled` under `[modIntegrations.rctmod]` in the active `common.toml`. [Find the active configuration file](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Configuration#edit-the-active-file)

## Set a rule in game

1. With **operator permission level 2 or higher**, run `/sh npc edit` and open **RCT Trainer Rules → Browse**.
2. Choose **RCT trainers** for one trainer definition or **RCT types** for a whole type. Check the catalog ID before choosing **Set behavior**. You can set a rule before the trainer spawns. To change an existing entry, open **Saved rules**.
3. Choose the behavior and maximum, review the target, and select **Apply setup**. Start a new battle with a matching trainer to try the rule. [Trainer and NPC Editor](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Trainer-and-NPC-Editor)

## Which rule wins?

Shadowed Hearts selects one catalog rule when it prepares the trainer’s team.

1. **Exact trainer ID comes first.** An entry in `trainers` beats a type match, even if the type match is in a higher-priority section.
2. **Ties use Replace → Append → Convert.** If two sections match the exact ID, the first in that order wins. If only the type matches, the same order applies. Within a section, a `typePresets` mapping takes priority over a plain `trainerTypes` entry.
3. **Exclusions apply to one section.** Adding the trainer’s catalog ID to Replace’s `trainerBlacklist` skips Replace for that trainer. Append or Convert can still match.

A matching section supplies a starting behavior and a maximum of one Shadow Pokémon. Its preset can change those values, and explicit fields in the catalog rule override its preset. A preset or direct setting on the individual NPC can override the catalog rule for that field. To see which value won, run `/sh npc inspect <UUID>` on the loaded trainer, using its entity UUID.

## Two examples from the default configuration

| Trainer type | Matching rule | What happens in battle |
| --- | --- | --- |
| **Team Rocket** (`team_rocket`) | Replace selects `shadowedhearts:team_rocket`. | Up to one eligible non-Shadow team member is replaced by a Shadow Pokémon from the Team Rocket pool. The preset checks for duplicate species and minimum evolution levels. An entry without its own level uses the lead Pokémon’s level. |
| **Normal** (`normal`) | Append and Convert both map this type to `shadowedhearts:normal_20`. Append wins the tie, and the preset sets the behavior to **Convert existing**. | Each eligible team member gets a **20%** roll until one becomes Shadow or the game runs out of candidates. A trainer can finish with no Shadow Pokémon. |

If you edit the file by hand, the bundled Replace section uses this list. Edit the existing `typePresets` entry to keep the other mappings you want.

```toml
[modIntegrations.rctmod.replace]
typePresets = [
  "team_rocket=shadowedhearts/team_rocket",
  "team_galactic=shadowedhearts/team_galactic",
  "team_shadow=shadowedhearts/team_shadow"
]
```

To build a pool or trainer preset for your own map, see [NPC Shadow Pokémon Injection](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/NPC-Shadow-Pok%C3%A9mon-Injection). To catch a trainer’s eligible Shadow Pokémon in battle, bring a Snag Machine and select **Snag** before throwing the ball. [Snagging Shadow Pokémon](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Snagging-Shadow-Pok%C3%A9mon)
