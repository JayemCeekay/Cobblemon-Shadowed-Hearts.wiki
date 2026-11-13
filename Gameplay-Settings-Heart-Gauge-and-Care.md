These 30 settings in `common.toml` control a Shadow Pokémon’s Heart Gauge capacity, how many points each kind of care removes, and when moves and information become available. Capacity is measured in **points**. A milestone uses the **percentage of points remaining**. The defaults below are for Shadowed Hearts **2.0.0-alpha**. [Find your active gameplay file](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Gameplay-Settings#change-a-rule-in-your-world)

## Capacity and walking

A saved maximum on an individual Pokémon takes priority over its species settings. For other Pokémon, an explicit species override takes priority over the chosen capacity profile. The Colosseum and XD profiles supply capacities for their own Shadow rosters and use the mod’s species defaults elsewhere.

| TOML key | Default | Accepted values | What it changes |
| --- | --- | --- | --- |
| `heartGauge.maxOverrides` | `[]` | List of `species=positive_integer` strings | Sets the maximum gauge in points for named species. For example, `["cobblemon:bulbasaur=3000"]` gives Bulbasaur a 3,000-point capacity. Accepts up to 3,072 distinct species IDs of up to 256 characters each. |
| `orreProgression.gaugeCapacityProfile` | `"MOD_DEFAULTS"` | `MOD_DEFAULTS`, `COLOSSEUM`, `XD` | Selects the mod’s species capacities or the values for one of the original games’ rosters. A species absent from all applicable tables uses 20,000 points. |
| `orreProgression.walkingAccounting` | `"PLAYER_SESSION"` | `PLAYER_SESSION`, `POKEMON_PERSISTENT` | The default uses one walking counter for your party during the session. `POKEMON_PERSISTENT` gives each Shadow Pokémon its own counter while in the party and saves partial progress through storage, trades, and relogs. |
| `gameplayTuning.progression.partyStepInterval` | `256` | Integer 1–1,000,000 | Credited blocks of horizontal travel per party walking reduction. Changing the interval preserves the completed fraction of the walking cycle. The Chamber uses a separate interval. |

If your world uses an older `config/shadowedhearts/heart_gauge_max.json`, its customized values can supply species overrides when the TOML list has no valid entries. A valid TOML list takes precedence as a whole. The original unmodified legacy table yields to the bundled defaults. Reload datapacks or restart after editing the legacy JSON.

## Points removed by care

The game rounds the scaled reduction to the nearest point and stops at zero gauge. To double the points removed by party walking, edit the existing entry in `[gameplayTuning.progression]`.

```toml
[gameplayTuning.progression]
walkingMultiplier = 2.0
```

With the default XD care table, a **Hardy** Shadow Pokémon normally loses **100 points per 256 credited blocks** in your party. With this edit it loses **200 points** over the same distance, or **250** if it holds a Heart Soothe Bell and the item effect is enabled. [Ways to open a Pokémon’s heart](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Shadow-Pok%C3%A9mon#open-its-heart)

| TOML key | Default | Accepted values | What it changes |
| --- | --- | --- | --- |
| `progressionEconomy.careTable` | `"XD"` | `XD`, `COLOSSEUM` | Chooses the nature-based amounts for entering battle, Call, party walking, and classic scents. Expanded scents use their own affinities. |
| `gameplayTuning.progression.battleMultiplier` | `1.0` | 0–100 | Scales the points removed the first time each of your Shadow Pokémon takes the field in a battle. Each Pokémon earns this once per battle. |
| `gameplayTuning.progression.callMultiplier` | `1.0` | 0–100 | Scales the points removed when Call calms one of your Shadow Pokémon. Requires `callButton.reducesHeartGauge`. |
| `gameplayTuning.progression.walkingMultiplier` | `1.0` | 0–100 | Scales party walking care after any Heart Soothe Bell bonus. |
| `gameplayTuning.progression.scentMultiplier` | `1.0` | 0–100 | Scales the points removed by a scent after applying its tier and nature adjustments. |
| `gameplayTuning.progression.chamberMultiplier` | `1.0` | 0–100 | Scales Chamber progress after support matchups and perfect-set bonuses. Zero pauses Chamber step progress. |
| `scent.expandedSystemEnabled` | `true` | `true`, `false` | Enables expanded scent families and nature affinities. Turn it off to use the classic care table and water-cauldron recipes. Campfire Pot recipes work in either mode. |
| `scent.cooldownSeconds` | `300` | Integer 0–2,147,483,647 | Seconds between successful doses on the same Pokémon. All scents share this wait. Set it to zero to allow consecutive doses. |
| `progressionEconomy.scentsClearModes` | `false` | `true`, `false` | Allows a scent to calm your sent-out Shadow Pokémon in Hyper or Reverse Mode, even at zero gauge or with a zero scent multiplier. A successful calming dose starts the cooldown and uses one dose in Survival. |

To choose which scent items players can use, change `compatibilityItems.expandedScentItemsEnabled`. Turning it off limits use to Joy, Excite, and Vivid. [Scents and nature affinities](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Scents#pick-a-scent-for-your-pok%C3%A9mon)

## Final purification

Both methods require **zero remaining points** for the final ceremony. A nearly empty gauge can display as 0% while it still holds a few points. An Aura Reader scan of your own Pokémon shows the exact amount. [Purification guide](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Purification)

| TOML key | Default | Accepted values | What it changes |
| --- | --- | --- | --- |
| `gameplayTuning.features.relicStonePurificationEnabled` | `true` | `true`, `false` | Allows one Relic Stone ceremony to purify all your eligible, sent-out Pokémon nearby. The Stone’s exchange of eight Shadow Shards for a Purified Gem works with ceremonies switched off. |
| `relicStone.cooldownMinutes` | `5` | Integer 0–2,147,483,647 | Minutes you must wait after a successful Stone ceremony. The cooldown follows the player across Stones. Zero removes the wait. |
| `gameplayTuning.features.chamberPurificationEnabled` | `true` | `true`, `false` | Enables Chamber deposits, walking progress, and ceremonies. With the feature off, players can retrieve stored occupants into empty PC slots. |
| `purificationChamber.stepRequirement` | `161` | Integer 1–2,147,483,647 | Credited blocks of horizontal travel between Chamber calculations. At each interval, a center Shadow Pokémon with at least one support can gain progress in each eligible set. |

## Information and ordinary move milestones

By default, the game rounds the remaining percentage to the nearest whole number, then checks whether it is at or below the milestone. With **exact thresholds**, a positive milestone opens only once the remaining gauge falls strictly below it.

For example, take a Bulbasaur with a **3,000-point** capacity and the default **40%** nature milestone. At **1,212 points**, its gauge is **40.4%**. The default comparison rounds that to 40% and reveals its nature. With exact thresholds, nature is still hidden at **1,200 points** and appears at **1,199**. [Heart Gauge milestones](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Shadow-Pok%C3%A9mon#read-the-milestones)

| TOML key | Default | Accepted values | What it changes |
| --- | --- | --- | --- |
| `heartGauge.restrictions.exactThresholds` | `false` | `true`, `false` | Switches these move and information milestones to the exact comparison. In exact mode, a zero threshold opens when the gauge reaches zero points. |
| `heartGauge.restrictions.hideNature` | `true` | `true`, `false` | Hides nature until its milestone. Turn it off to show nature at any gauge. |
| `heartGauge.restrictions.natureRevealPercent` | `40` | Integer 0–100 | Remaining-gauge milestone for revealing nature. |
| `heartGauge.restrictions.hideLevelAndExperience` | `true` | `true`, `false` | Hides level and EXP in the summary until their milestone. EXP earning and buffering have separate settings. |
| `heartGauge.restrictions.levelExpRevealPercent` | `40` | Integer 0–100 | Remaining-gauge milestone for displaying level and EXP. |
| `heartGauge.restrictions.hideEVs` | `true` | `true`, `false` | Hides effort values until their milestone. |
| `heartGauge.restrictions.evRevealPercent` | `40` | Integer 0–100 | Remaining-gauge milestone for revealing effort values. |
| `heartGauge.restrictions.hideIVs` | `true` | `true`, `false` | Hides individual values until their milestone. |
| `heartGauge.restrictions.ivRevealPercent` | `40` | Integer 0–100 | Remaining-gauge milestone for revealing individual values. |
| `heartGauge.restrictions.restrictNonShadowMoves` | `true` | `true`, `false` | Unlocks ordinary moves for display and battle in active-slot order. Turn it off to allow all ordinary moves in the active set. |
| `heartGauge.restrictions.firstMoveUnlockPercent` | `80` | Integer 0–100 | Unlocks the first available ordinary move. |
| `heartGauge.restrictions.secondMoveUnlockPercent` | `40` | Integer 0–100 | Unlocks the second ordinary move once both the first and second milestones are met. |
| `heartGauge.restrictions.thirdMoveUnlockPercent` | `20` | Integer 0–100 | Unlocks the third ordinary move once all three milestones are met. |

If a species or form’s Shadow learnset, or an exact encounter moveset, leaves a Shadow Pokémon with only ordinary moves, its first ordinary move is available even with a full gauge. [Starting moves and move retention](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Gameplay-Settings-Battle-and-Moves#assigning-and-retaining-moves)
