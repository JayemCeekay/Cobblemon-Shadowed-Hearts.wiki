Gameplay settings control the rules everyone uses in a world. Shadowed Hearts 2.0.0-alpha has **170 gameplay settings** in `common.toml`. To look up a rule by its English name or TOML key, open the [gameplay section of the Settings Index](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Settings-Index#gameplay).

## Find the rule you want to change

| To change… | Example TOML key | Player guide |
| --- | --- | --- |
| Which wild Pokémon turn Shadow, their starting IVs, catch difficulty, or what the Aura Reader can detect | `shadowSpawn.chancePercent` | [Wild Shadow Pokémon](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Wild-Shadow-Pokemon-and-Shadowfall-Meteoroids) · [Aura Reader](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Aura-Reader) |
| Hyper Mode, Reverse Mode, Call, Shadow move assignment, or battle damage | `hyperMode.enabled` | [Hyper and Reverse Mode](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Hyper-Mode-and-Reverse-Mode) · [Shadow TMs and Move Changes](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Shadow-TMs-and-Move-Changes) |
| How walking, scents, and purification open a Pokémon’s heart | `gameplayTuning.progression.walkingMultiplier` | [Heart Gauge](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Shadow-Pok%C3%A9mon#open-its-heart) · [Purification](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Purification) |
| When Shadow Pokémon earn EXP, EVs, or friendship, and whether they can evolve or trade | `progressionEconomy.experienceMultiplier` | [Training a Shadow Pokémon](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Shadow-Pok%C3%A9mon#train-and-battle-with-a-shadow-pok%C3%A9mon) |
| Which NPC snags are allowed, when a snagged Pokémon arrives, or how machines and specialty balls affect capture | `snagMachines.advanced.catchMultiplier` | [Snagging Shadow Pokémon](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Snagging-Shadow-Pok%C3%A9mon) |
| Which Infuser jobs, Shadow TMs, consumables, or held-item effects are available | `infuser.pokemonEnabled` | [Umbra Infuser](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Umbra-Infuser) · [Items and Blocks](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Items-and-Blocks) |
| Which Radical Cobblemon Trainers use Shadow Pokémon, or whether their level cap applies | `modIntegrations.rctmod.limitExpToRCTCap` | [Radical Cobblemon Trainers Integration](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Radical-Cobblemon-Trainers-Integration) |

## Change a rule in your world

In a singleplayer world, open **Gameplay settings** before sharing the world on LAN. On a dedicated server, edit the active `common.toml`. If `<world>/serverconfig/shadowedhearts/common.toml` exists, that world uses its own file. Otherwise it uses `config/shadowedhearts/common.toml` in the instance. Changes to the instance file affect every world that uses it. [Find your active configuration file](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Configuration#edit-the-active-file)

For example, search for **Advanced Catch Multiplier** in the settings screen. Its TOML path is `snagMachines.advanced.catchMultiplier`. The part before the final dot is the section heading. The last part is the key. In a fresh configuration, the entry reads:

```toml
[snagMachines.advanced]
catchMultiplier = 1.25
```

The Advanced Snag Machine applies this 1.25× multiplier to the catch calculation for an eligible NPC trainer snag. To remove that bonus, change the existing value to `1.0`. The ball and the target Pokémon still affect the outcome. [Compare Snag Machines](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Snagging-Shadow-Pok%C3%A9mon#choose-a-machine)

To try a set of rules together, save a **Server gameplay settings** snapshot, then preview a preset. Applying the preset writes the settings it covers to the active gameplay file. You can edit individual values afterward or restore your snapshot. [Gameplay Presets and Snapshots](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Gameplay-Presets-and-Snapshots)
