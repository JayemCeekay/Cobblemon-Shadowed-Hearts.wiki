The world owner or server administrator can change how often meteorites appear, what trainers find at a crater, and how a Moonwound scales with the party. In singleplayer, open **Mods → Shadowed Hearts → Config → World settings** before sharing the world on LAN. On a dedicated server, edit the active `shadowedhearts/server.toml`. [Find the active file](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Configuration#edit-the-active-file) · [Look up a setting by its in-game name](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Settings-Index#world)

These are the 40 world settings for **Shadowed Hearts 2.0.0-alpha**. The tables give the default and the full accepted range. In TOML, the part before the dot is the section: for `worldAlteration.meteoroidSpacing`, edit `meteoroidSpacing` under `[worldAlteration]`.

## Natural Umbrafall sites and wild Shadow encounters

Natural Umbrafall placement happens as suitable new Overworld terrain generates. A placement attempt still needs an eligible biome and terrain footprint. Existing sites keep their terrain when these settings change.

| TOML key | Default | Accepted values | What it changes |
| --- | --- | --- | --- |
| `worldAlteration.meteoroidWorldGenEnabled` | `true` | `true`, `false` | Allows new chunks to generate natural Umbrafall sites. To control sites made through Shadow Signal Data, use the signal settings below. |
| `worldAlteration.meteoroidSpacing` | `26` | Integer 1 to 4096 | Size of the natural placement grid in chunks. At `26`, each 26 × 26 chunk region has one potential start before biome and terrain checks. Raise this value for fewer sites. |
| `worldAlteration.meteoroidSeparation` | `11` | Integer 0 to 4096 | Minimum separation in chunks between natural placement attempts. If the configured value reaches or exceeds spacing, the game uses spacing minus one. |
| `worldAlteration.meteoroidBiomeWhitelist` | `[]` | List of biome IDs or `#` tags | Optional allowlist for natural placement. Enter biome IDs such as `minecraft:plains`, or biome tags such as `#minecraft:is_forest`. An empty list leaves the normal range of eligible biomes available. |
| `worldAlteration.meteoroidBiomeBlacklist` | `[]` | List of biome IDs or `#` tags | Excludes listed biomes or biome tags from natural placement, even if the allowlist includes them. An empty list adds no exclusions. |
| `worldAlteration.meteoroidShadowSpawnChanceMultiplier` | `5.0` | Number 0.0 to 100.0 | Multiplies the effective base wild Shadow spawn chance near an active Umbrafall core. `1` preserves the normal chance and `0` suppresses that local roll. The gameplay file controls the base roll, species overrides and proximity radii. |

The base spawn chance, species exclusions and core proximity radii are in [Encounters and Aura](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Gameplay-Settings-Encounters-and-Aura#which-wild-spawns-can-be-shadow). A spent or inert core supplies no boost.

## Shadow Signal Data and placement work

Use Signal Data in the Overworld. All five tiers first look for the nearest unassigned, ready meteorite of the matching tier with safe, loaded terrain. The minimum and maximum distances below apply only to that search. [Follow an Aura Reader signal to a meteorite](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Umbrafall-and-Moonwounds#find-a-meteorite)

| TOML key | Default | Accepted values | What it changes |
| --- | --- | --- | --- |
| `worldAlteration.umbrafallSignalsEnabled` | `true` | `true`, `false` | Allows new searches with Shadow Signal Data. Natural site generation has its own switch. |
| `worldAlteration.umbrafallSignalMode` | `"LOCATE_OR_GENERATE"` | `LOCATE_OR_GENERATE`, `LOCATE_ONLY` | `LOCATE_OR_GENERATE` can generate a meteorite on suitable nearby terrain when the existing-site search finds none. `LOCATE_ONLY` searches existing sites and preserves the item if none qualifies. Switching to a stricter policy cancels uncommitted searches. Reserved placement can finish. |
| `worldAlteration.umbrafallSignalAllowedTiers` | `["faint", "weak", "moderate", "strong", "resonant"]` | List of the five tier IDs shown | List the tiers that Signal Data may locate or generate. Use the lowercase IDs in the default list. An empty list disables every signal tier. Existing site assignments and reserved placement remain valid. |
| `worldAlteration.umbrafallSignalLocateMinDistance` | `64` | Integer 0 to 32768 | Minimum distance in blocks to an existing site a signal can locate. Setting `0` permits very close sites. If the minimum exceeds the maximum, the effective minimum equals the maximum. |
| `worldAlteration.umbrafallSignalLocateMaxDistance` | `640` | Integer 1 to 32768 | Maximum distance in blocks to an existing site a signal can locate. Eligible sites still need a safe loaded footprint. Increasing this distance does not force distant chunks to load. New-site generation uses its own search distances. |
| `worldAlteration.umbrafallSignalLifetimeSeconds` | `3600` | Integer 1 to 604800 | Lifetime of newly assigned Aura Reader guidance, in seconds of world game time. The default is one hour. A reading already issued expires at its saved time. The physical site remains after the reading expires. |
| `worldAlteration.umbrafallWorkPerTick` | `4096` | Integer 128 to 32768 | Upper work budget per server tick for site search, validation and placement. Lower values distribute work over more ticks and can make a search or build take longer. The value counts work units rather than milliseconds. |

**Example: keep existing meteorites and stop adding new ones.** Set both values in the existing `[worldAlteration]` section. Trainers can still use Signal Data to find an eligible site. If none qualifies, they keep the item.

```toml
[worldAlteration]
meteoroidWorldGenEnabled = false
umbrafallSignalMode = "LOCATE_ONLY"
```

## Weak and Moderate crater events

When a trainer first approaches a ready Weak or Moderate crater, the site rolls **once** for a field event. The default chance is **35% for any event**. If that roll succeeds, weights choose which event to try. Returning to a quiet crater does not reroll it. [What to do in each crater event](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Umbrafall-and-Moonwounds#explore-a-weak-or-moderate-crater)

| TOML key | Default | Accepted values | What it changes |
| --- | --- | --- | --- |
| `worldAlteration.craterRescueChance` | `0.35` | Number 0.0 to 1.0 | Chance to try any of the three events. Set `0` for quiet craters or `1` to try an event at every eligible site. The site still needs suitable Pokémon and safe ground. |
| `worldAlteration.craterRescueWeight` | `1` | Integer 0 to 10000 | Relative chance of **Cornered at the Crater** after a successful event roll. |
| `worldAlteration.craterOutbreakWeight` | `1` | Integer 0 to 10000 | Relative chance of **The Outbreak** after a successful event roll. |
| `worldAlteration.craterHowlWeight` | `1` | Integer 0 to 10000 | Relative chance of **Answering the Howl** after a successful event roll. |
| `worldAlteration.craterCastSource` | `"DATAPACK"` | `DATAPACK`, `LOCAL_SPAWNS`, `LOCAL_OR_DATAPACK` | Choose the Pokémon for a new event. Use authored datapack casts, sample eligible local land spawns, or try local spawns first and fall back to a datapack cast. With `LOCAL_SPAWNS`, the crater stays quiet if nothing qualifies. |
| `worldAlteration.craterRescueAttackers` | `3` | Integer 1 to 6 | Number of Shadow attackers guarding the rescued Pokémon. The victim is an additional Pokémon. |
| `worldAlteration.craterRescueInterventionSeconds` | `0` | Integer 0 to 3600 | Seconds to challenge the first attacker while trainers are nearby. `0` removes the deadline. This timer does not limit battles or the rescue reward decision. |
| `worldAlteration.craterOutbreakPackSize` | `3` | Integer 2 to 6 | Total Shadow Pokémon in an outbreak, including its one fragment carrier. |
| `worldAlteration.craterOutbreakScatterDistance` | `4` | Integer 1 to 8 | Distance in blocks from a visible member of the gathered pack at which it scatters. |
| `worldAlteration.craterOutbreakDustReward` | `3` | Integer 0 to 64 | Shadow Dust awarded for containing an outbreak. `0` removes the item reward. |
| `worldAlteration.craterHowlScentReward` | `1` | Integer 0 to 64 | Joy Scents awarded for settling a howl. `0` removes the item reward. |

**Example:** Set the Rescue, Outbreak, and Howl weights to `2`, `1`, and `0`. After a successful event roll, two out of three selections will be rescues on average; the other third will be outbreaks. Howls are disabled. Setting all three weights to zero leaves new craters quiet. Changing a cast, group size, timer, or reward does not rewrite an encounter that already exists.

## Moonwound lobbies and excavation

New lobbies capture their excavation targets, wave sizes and opponent levels. To use new tuning, open a fresh lobby. When the host starts, each target is capped at the original blocks still available in that layer. Each layer needs at least one original block for the event to start. Players can open the lobby empty-handed. Only a winning **Seal** vote consumes a P.U.R.E. Stabilizer: one for the whole party. [Start a Moonwound](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Umbrafall-and-Moonwounds#start-a-moonwound) · [Compare the core vote outcomes](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Umbrafall-and-Moonwounds#vote-at-the-core)

| TOML key | Default | Accepted values | What it changes |
| --- | --- | --- | --- |
| `moonwound.newEventsEnabled` | `true` | `true`, `false` | Allows players to open new event lobbies at eligible Strong and Resonant sites. Turning it off still lets an existing lobby start and a running event pay rewards. Operators can use `/moonwound cancel` on a specific event. |
| `moonwound.shellExcavationTarget` | `8` | Integer 1 to 750 | Original outer-shell blocks the group must mine before its first wave. Shared across the party. |
| `moonwound.mantleExcavationTarget` | `6` | Integer 1 to 750 | Original lattice-mantle blocks the group must mine before its second wave. Shared across the party. |
| `moonwound.casingExcavationTarget` | `4` | Integer 1 to 750 | Original core-casing blocks the group must mine before its third wave. Shared across the party. |

## Moonwound opponents and finale levels

Wave counts scale with the number of members when the host starts. Once the party is locked, a departure leaves the original wave budget intact.

| TOML key | Default | Accepted values | What it changes |
| --- | --- | --- | --- |
| `moonwound.shellWaveOpponentsPerMember` | `2` | Integer 1 to 16 | Void Shadows in the shell wave per starting party member. At the default, three players must clear six opponents. |
| `moonwound.mantleWaveOpponentsPerMember` | `3` | Integer 1 to 16 | Void Shadows in the mantle wave per starting member. At the default, three players must clear nine opponents. |
| `moonwound.casingWaveOpponentsPerMember` | `4` | Integer 1 to 16 | Void Shadows in the casing wave per starting member. At the default, three players must clear twelve opponents. |
| `moonwound.strongWaveLevel` | `40` | Integer 1 to 100 | Level of Void Shadows in all three waves at a Strong site. |
| `moonwound.resonantWaveLevel` | `55` | Integer 1 to 100 | Level of Void Shadows in all three waves at a Resonant site. |
| `moonwound.strongAlphaLevel` | `50` | Integer 1 to 100 | Initial level of the Alpha Shadow from a Strong Overload. Native Alpha party-level matching can adjust its level later. |
| `moonwound.resonantAlphaLevel` | `65` | Integer 1 to 100 | Initial level of the fallback Alpha at a Resonant Overload when the supported Raid Dens finale is unavailable. Native Alpha level matching can still apply. |
| `moonwound.raidBossLevel` | `0` | Integer 0 to 100 | Overrides the enemy boss level in an integrated Resonant raid. `0` uses the raid datapack’s level, 65 in the bundled definition. `1` through `100` sets an explicit boss level. Capture rewards still use their raid definition. |

## Moonwound recovery and pace bonuses

Recovery timers use running server time. Pace timers advance while at least one participant is present, the required terrain is loaded and claim protection permits the event to run. Missing a pace target forfeits that stage’s bonus. The party must still mine its quota or defeat its wave to advance.

| TOML key | Default | Accepted values | What it changes |
| --- | --- | --- | --- |
| `moonwound.missingMemberGraceSeconds` | `120` | Integer 10 to 3600 | Time an offline or otherwise absent member may be away before being removed from a lobby or temporarily excluded from an active vote. After Start the member retains participation and unclaimed rewards. The member can vote again once alive, near the site and allowed to interact with the claim. |
| `moonwound.lobbyIdleTimeoutSeconds` | `300` | Integer 30 to 7200 | Time an unstarted lobby can sit without a successful party action, such as joining or readying up. Refreshing the console or standing nearby does not reset the timer. Expiry leaves the core available for a new lobby. |
| `moonwound.excavationPaceSeconds` | `90` | Integer 10 to 3600 | Soft time target for each excavation stage, captured when the event starts. A quick clear can heal each conscious party Pokémon of an eligible present member by 25% of its maximum HP before combat. |
| `moonwound.wavePaceSecondsPerOpponent` | `90` | Integer 10 to 3600 | Multiply these seconds by the layer’s saved opponents **per starting member** to get its bonus deadline. A quick shell or mantle wave grants eligible members 60 seconds of Haste I for excavation. A quick final wave prepares a 25% party heal if the group chooses Overload. |

With defaults, the bonus deadlines are **3 minutes for shell**, **4½ minutes for mantle** and **6 minutes for casing**. A solo player faces two shell opponents in three minutes. Two players face four in those same three minutes. Changes to the pace settings apply to later event starts.
