Use these 29 settings in `common.toml` to change what happens when a Shadow Pokémon enters Hyper or Reverse Mode, which moves it learns, and how those moves work in battle. Defaults are for Shadowed Hearts **2.0.0-alpha**. [Find your active gameplay file](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Gameplay-Settings#change-a-rule-in-your-world)

## Battle modes, Call and damage

You can enable both modes in the same world. A Shadow Pokémon can be in one mode at a time. **Call** uses its action for the turn. The same Call can calm the Pokémon and wake it from sleep. [Hyper and Reverse Mode](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Hyper-Mode-and-Reverse-Mode#what-each-mode-does)

| TOML key | Default | Accepted values | What it changes |
| --- | --- | --- | --- |
| `hyperMode.enabled` | `true` | `true`, `false` | Allows Hyper Mode. Under default rules, entry can interrupt a Shadow move. During the episode, an ordinary move order has a 90% chance of disobedience. |
| `reverseMode.enabled` | `true` | `true`, `false` | Allows Reverse Mode. Entry is checked after an attempted move, including a miss. The Pokémon loses 1/16 of its base maximum HP at turn end while affected. Fainting clears the episode. |
| `callButton.reducesHeartGauge` | `true` | `true`, `false` | Calling your Shadow Pokémon out of either mode also lowers its Heart Gauge. Its nature and the Call progression multiplier determine how much. |
| `callButton.removeSleep` | `true` | `true`, `false` | Allows Call to wake a sleeping Pokémon, including one it calms on the same turn. |
| `callButton.accuracyBoost` | `true` | `true`, `false` | Allows Call to raise accuracy by one stage when the Call neither calms nor wakes the Pokémon. |
| `goDamageModifier.enabled` | `false` | `true`, `false` | Shadow Pokémon deal 20% more damage and take 20% more damage at full strength. When both adjustments apply to the same hit, they multiply to 1.44× before other modifiers. |
| `goDamageModifier.scaleWithHeartGauge` | `false` | `true`, `false` | Scales each GO adjustment by that Pokémon’s remaining gauge. Full, half, and empty gauges give 20%, 10%, and 0% respectively. Requires the GO damage modifier. |

## Assigning and retaining moves

When a Pokémon first turns Shadow, the game uses the first starting moveset that applies, in this order:

1. GO Frustration if `moveLifecycle.goMoves` is enabled.
2. The encounter’s exact `sh_shadow_moves` list.
3. Starting moves from the species or form’s Shadow learnset for its level.
4. An eligible Lost Lore moveset if that setting is enabled.
5. The general assignment rules in the table below.

For example, an encounter that specifies Shadow Rush and Bite uses those two moves even if the general replacement count is `"2-4"`. Enabling GO moves gives Frustration priority over that list. [Set an encounter’s starting moves](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Custom-Pokemon-Properties#choose-the-starting-moves)

| TOML key | Default | Accepted values | What it changes |
| --- | --- | --- | --- |
| `shadowMoves.superEffectiveEnabled` | `true` | `true`, `false` | Damaging Shadow moves ordinarily hit a non-Shadow target for 2× damage and a Shadow target for ½×. This rule applies once, including against dual-type targets. |
| `shadowMoves.replaceCount` | `"1"` | Quoted integer or inclusive range | Target number of active Shadow moves under general assignment. Use `"1"` for one or `"2-4"` to roll from two to four. There are four active slots. |
| `shadowMoves.onlyShadowRush` | `false` | `true`, `false` | Sets the general assignment target to one and makes Shadow Rush the only choice when the game needs to generate a new move. |
| `shadowMoves.preferLostLoreShadowMoves` | `false` | `true`, `false` | With Lost Lore installed, eligible Shadow Lugia and Shadow Mewtwo forms can use their Lost Lore movesets ahead of general assignment. |
| `moveLifecycle.retainShadowMovesUntilPurification` | `false` | `true`, `false` | Enable to keep assigned Shadow moves through care. With the default, the third ordinary-move milestone can replace surplus Shadow moves with eligible ordinary level-up moves, then benched moves. At least one active Shadow move stays until purification. |
| `moveLifecycle.goMoves` | `false` | `true`, `false` | Assigns Frustration on new corruption. Purification grants Return if this rule is enabled at the ceremony or the Pokémon has a record of GO corruption. |
| `moveLifecycle.frustrationRemovalAllowed` | `false` | `true`, `false` | Lets a player manually replace GO-assigned Frustration when other move-editing rules allow it. The removal persists after this setting is switched off, and the Pokémon can still earn Return. |

At purification, a compatible learnset can let an individual Pokémon keep a qualifying Shadow move it already knows, including a benched move. [Heart Gauge milestones](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Shadow-Pok%C3%A9mon#read-the-milestones) · [Shadow TMs and move changes](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Shadow-TMs-and-Move-Changes#heart-gauge-and-server-rules)

## Shadow Rush, PP and item refusal

| TOML key | Default | Accepted values | What it changes |
| --- | --- | --- | --- |
| `shadowBattleRules.shadowRushVariant` | `"MODERN"` | `MODERN`, `COLOSSEUM` | Modern Shadow Rush has 55 power and no recoil. Colosseum Shadow Rush has 90 power. A damaging hit costs the user 1/16 of its base maximum HP, rounded down to a minimum of 1 HP, even with Rock Head. |
| `shadowBattleRules.unlimitedShadowPP` | `false` | `true`, `false` | Lets Shadow Pokémon use their Shadow moves even at zero PP. Stored PP stays at its existing value while the rule is active. Other move restrictions still apply. |
| `shadowBattleRules.hyperShadowRushCrit` | `false` | `true`, `false` | Gives Shadow Rush an extra 90% critical-hit roll during enabled Hyper Mode. If it fails, the game uses the Generation III critical-stage roll. At the normal stage the combined chance is 90.625%. Critical-hit prevention still applies. |
| `shadowBattleRules.hyperBehavior` | `"MODERN"` | `MODERN`, `COLOSSEUM` | Modern rules check for entry before a Shadow move. Colosseum rules check when a player-controlled Shadow is ordered to use Shadow Rush. Its nature influences what happens when it disobeys. |
| `shadowBattleRules.hyperItemRefusal` | `false` | `true`, `false` | A Pokémon in enabled Hyper Mode refuses ordinary items used directly on it, in or out of battle. Scents and healing facilities are still available. |
| `shadowBattleRules.reverseItemRefusal` | `false` | `true`, `false` | Applies the same direct-item refusal during enabled Reverse Mode. |

## Choosing Reverse Mode entry chances

To use XD species chances and give Pikachu its own six rates, edit the existing `[shadowBattleRules]` section. Keep any other species entries you want in the list.

```toml
[shadowBattleRules]
reverseEntry = "XD_SPECIES"
reverseSpeciesOverrides = ["pikachu=0,10,15,20,30,30"]
```

The rates run from a full Heart Gauge to an empty one. With the default boundaries, **70% remaining** falls in the third band, so this Pikachu has a **15% chance** on an eligible Reverse Mode entry check. At exactly **80%** it uses the second rate, **10%**.

| TOML key | Default | Accepted values | What it changes |
| --- | --- | --- | --- |
| `shadowBattleRules.reverseEntry` | `"NATURE"` | `NATURE`, `XD_SPECIES` | Uses nature-based chances or switches to XD species rates, custom overrides, and a fallback for other species. |
| `shadowBattleRules.reverseGaugeBands` | `"99.9,80,60,40,20"` | Quoted list of five descending percentages above 0 and up to 100 | Lower boundary of each of the first five bands. A value exactly on the boundary belongs to that band. Values below the last boundary use the sixth rate. |
| `shadowBattleRules.reverseFallback` | `"0,10,15,20,30,30"` | Quoted list of six integers from 0 to 100 | Entry percentages for species with no matching override or built-in XD rate. |
| `shadowBattleRules.reverseSpeciesOverrides` | `[]` | List of `species=rate,rate,rate,rate,rate,rate` strings | Sets six whole-number percentages for a species or form. Use a normalized ID made of lowercase letters and digits, such as `pikachu`. An exact form override takes priority over its species override. |

## Optional battle gimmicks

Enable a switch to let an eligible Shadow Pokémon use that mechanic in a battle that supports it. The usual item, form, and battle requirements still apply.

| TOML key | Default | Accepted values | What it changes |
| --- | --- | --- | --- |
| `shadowGimmickRestrictions.shadowCanMegaEvolve` | `false` | `true`, `false` | Allows Mega Evolution. |
| `shadowGimmickRestrictions.shadowCanDynamax` | `false` | `true`, `false` | Allows Dynamax or Gigantamax. |
| `shadowGimmickRestrictions.shadowCanTerastallize` | `false` | `true`, `false` | Allows Terastallization. |
| `shadowGimmickRestrictions.shadowCanUseZMoves` | `false` | `true`, `false` | Allows Z-Moves. Shadowium-Z also requires its item effect, `compatibilityItems.effects.shadowiumZ`, to be enabled. |
| `shadowGimmickRestrictions.shadowCanUltraBurst` | `false` | `true`, `false` | Allows Ultra Burst. |

To change several battle rules together, preview one of the gameplay presets. [Gameplay Presets and Snapshots](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Gameplay-Presets-and-Snapshots#choose-a-preset)
