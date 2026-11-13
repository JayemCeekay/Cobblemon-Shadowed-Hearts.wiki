By default, Shadow Pokémon save earned EXP and effort values (EVs) for purification, and their friendship is locked. These 18 settings in `common.toml` let you change how they earn each reward and what training actions they can take while Shadow. The defaults are for Shadowed Hearts **2.0.0-alpha**. [Find your active gameplay file](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Gameplay-Settings#change-a-rule-in-your-world)

## Experience

The game checks the **exact percentage of Heart Gauge remaining** before awarding EXP. Eligible EXP is then scaled and either granted immediately or saved for the ceremony. The summary has a separate setting for when it shows level and EXP. [Heart Gauge display milestones](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Gameplay-Settings-Heart-Gauge-and-Care#information-and-ordinary-move-milestones)

| TOML key | Default | Accepted values | What it changes |
| --- | --- | --- | --- |
| `progressionEconomy.experienceStartBelowPercent` | `101` | Integer 0–101 | Begins awarding EXP strictly below this percentage. Use `101` to allow gains even at full gauge, or `0` to block new EXP while Shadow. |
| `progressionEconomy.experienceMultiplier` | `1.0` | 0–100 | Multiplies each eligible EXP award after Cobblemon’s gain modifiers, then rounds down to a whole point. Changing it affects future awards. |
| `heartGauge.restrictions.bufferExperience` | `true` | `true`, `false` | Saves eligible EXP until purification. Turn it off to let new awards level the Pokémon immediately. EXP already saved is released at purification. |

**Example: Bank half of each reward below 60% gauge.** Edit these entries in the existing sections of the active `common.toml`:

```toml
[progressionEconomy]
experienceStartBelowPercent = 60
experienceMultiplier = 0.5

[heartGauge.restrictions]
bufferExperience = true
```

For a Pokémon with a **3,000-point** gauge, an award at **1,800 points** earns zero EXP because the gauge is exactly 60% full. At **1,799 points**, a reward worth **101 EXP** banks **50 EXP** for purification if there is room under the level cap. The Pokémon gains no levels from that award until the ceremony.

Banked EXP counts toward Cobblemon’s level limit and the owner’s Radical Cobblemon Trainers level cap when that integration and cap are enabled. At purification, the game checks the current owner’s cap again, grants the EXP that fits, and clears any excess.

## Friendship

Choose `ALLOW` or `BUFFER` to use the friendship thresholds and multiplier. Both thresholds apply only to **gains** and use the same exact, strictly-below comparison as EXP. Losses keep their original size.

| TOML key | Default | Accepted values | What it changes |
| --- | --- | --- | --- |
| `heartGauge.restrictions.blockFriendshipChanges` | `true` | `true`, `false` | Under `FOLLOW_RESTRICTIONS`, blocks friendship increases and decreases while Shadow. Turn it off to allow normal changes under that policy. |
| `progressionEconomy.friendshipPolicy` | `"FOLLOW_RESTRICTIONS"` | `FOLLOW_RESTRICTIONS`, `BLOCK`, `ALLOW`, `BUFFER` | Follows the blocking switch, rejects all changes, applies eligible changes immediately, or saves their net effect for purification, respectively. |
| `progressionEconomy.friendshipStartBelowPercent` | `101` | Integer 0–101 | Gauge threshold for positive friendship from walking and other non-item sources. |
| `progressionEconomy.itemFriendshipStartBelowPercent` | `101` | Integer 0–101 | Gauge threshold for positive friendship from Cobblemon items and integrations that identify a gain as coming from an item. |
| `progressionEconomy.friendshipMultiplier` | `1.0` | 0–100 | Scales eligible friendship gains under `ALLOW` or `BUFFER`. Fractional gains carry over, so two one-point gains at 0.5× can earn one point. |
| `progressionEconomy.purificationFriendshipBonus` | `0` | Integer 0–1,000 | Adds a one-time bonus at the ceremony along with any saved friendship changes. The result stays within Cobblemon’s friendship limits. |

## Effort values

Battle rewards and other EV sources have separate policies. For either source, `ALLOW` awards EVs immediately, `BUFFER` saves them for purification, and `DISCARD` discards the gain. Choose `FOLLOW_RESTRICTIONS` to use the shared switch below.

| TOML key | Default | Accepted values | What it changes |
| --- | --- | --- | --- |
| `heartGauge.restrictions.bufferEVs` | `true` | `true`, `false` | For a source set to `FOLLOW_RESTRICTIONS`, saves EVs until purification. Turn it off to award that source’s EVs immediately. |
| `progressionEconomy.battleEvPolicy` | `"FOLLOW_RESTRICTIONS"` | `FOLLOW_RESTRICTIONS`, `ALLOW`, `BUFFER`, `DISCARD` | Selects how to handle gains Cobblemon identifies as battle EVs. |
| `progressionEconomy.otherEvPolicy` | `"FOLLOW_RESTRICTIONS"` | `FOLLOW_RESTRICTIONS`, `ALLOW`, `BUFFER`, `DISCARD` | Selects how to handle other gains, including vitamins and sidemod rewards that use Cobblemon’s EV system. |

When banking EVs, existing and saved points share the limits of **252 per stat** and **510 total**. For example, a Pokémon with 250 Attack EVs, no saved Attack EVs, and room under the total cap can bank only **2** from a 10-EV Protein. Once there is no room, using another Protein leaves the item in your inventory.

## Evolution, trading and training

These restrictions last until the purification ceremony, including while the Heart Gauge is empty. [What changes at purification](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Purification#after-the-ceremony)

| TOML key | Default | Accepted values | What it changes |
| --- | --- | --- | --- |
| `heartGauge.restrictions.blockEvolution` | `true` | `true`, `false` | Blocks evolution while Shadow, including evolution with a stone. |
| `heartGauge.restrictions.blockNicknaming` | `true` | `true`, `false` | Blocks changing a Shadow Pokémon’s nickname. |
| `heartGauge.restrictions.blockTrading` | `true` | `true`, `false` | Blocks a player trade if either offered Pokémon is Shadow. |
| `heartGauge.restrictions.blockMoveChanges` | `true` | `true`, `false` | Blocks ordinary move reordering, swapping, and benching. With editing enabled, a species or form’s Shadow learnset can also allow manual changes to its Shadow moves. GO Frustration has its own removal rule. |
| `heartGauge.restrictions.blockMoveTeaching` | `true` | `true`, `false` | Blocks ordinary Cobblemon TMs and supported SimpleTMs teaching. Native Shadow TMs use their own teaching switch and any species or form restrictions. |
| `heartGauge.restrictions.blockHyperTraining` | `false` | `true`, `false` | Turn on to block Hyper Training and native IV candies, including candies that lower trained IVs. Blocked candies stay in your inventory. |

To change when Frustration can be removed or teach an eligible move with a Shadow TM, see [Battle and Moves](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Gameplay-Settings-Battle-and-Moves#assigning-and-retaining-moves) and [Teach a Shadow move with a TM](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Shadow-TMs-and-Move-Changes#teach-a-shadow-move-with-a-tm).
