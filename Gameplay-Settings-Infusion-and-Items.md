Use these 31 settings in `common.toml` to choose what an Umbra Infuser can process, which Shadow TMs can teach moves, and which battle and care items have an effect. The defaults below are for Shadowed Hearts **2.0.0-alpha**. [Find your active gameplay file](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Gameplay-Settings#change-a-rule-in-your-world)

## What the Infuser can process

To infuse a Pokémon, finish any battle or trade, empty the machine’s item input and output slots, and deposit an eligible Pokémon from your party. Eggs, battle clones, existing Shadow Pokémon, Void Shadows, and Pokémon immunized with a Purified Gem are ineligible. Item recipes have their own switch, so a world can offer infused items while disabling Pokémon conversion. [Use the Umbra Infuser](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Umbra-Infuser#infuse-a-pok%C3%A9mon)

| TOML key | Default | Accepted values | What it changes |
| --- | --- | --- | --- |
| `infuser.pokemonEnabled` | `true` | `true`, `false` | Allows Pokémon deposits and conversion. Turning it off stops unfinished conversions without spending the job’s charge. The owner can retrieve the stored Pokémon. |
| `infuser.itemsEnabled` | `true` | `true`, `false` | Allows item deposits and processing. Turning it off stops unfinished item jobs. Players can still remove their inputs and outputs. |
| `infuser.speciesWhitelist` | `[]` | List of species IDs or `#species_tags` | Limits conversion to matching species. An empty list allows every otherwise eligible species. |
| `infuser.speciesBlacklist` | `[]` | List of species IDs or `#species_tags` | Excludes matching species, even if the same species appears on the whitelist. The owner can still retrieve a Pokémon excluded after deposit. |

## Charge, tanks and processing time

The Infuser displays the charge and time for the selected Pokémon. For example, under the default settings, a **level-20 Pokémon** with a **3,000-point maximum Heart Gauge** and no Legendary or Mythical surcharge costs **72 charge** (32 + 2 × 20). The machine holds 64 on its own. One connected tank raises capacity to **128**, and nine Shadow Shards supply exactly 72 charge.

That conversion takes **1,290 ticks**, or **64.5 seconds** at 20 ticks per second: 900 base ticks, 240 for the level, and 150 for the gauge. The machine spends the charge when the job finishes. Each item recipe defines its own charge and duration. [Fuel and tank placement](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Umbra-Infuser#fuel-and-tank-placement) · [Infuser item recipes](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Umbra-Infuser-Recipes)

| TOML key | Default | Accepted values | What it changes |
| --- | --- | --- | --- |
| `infuser.baseCost` | `32` | Integer 0–9,216 | Starting charge for a Pokémon conversion. The total cost is at least one charge. |
| `infuser.costPerLevel` | `2` | Integer 0–9,216 | Charge added per level, using a level from 1 to 100. |
| `infuser.legendaryMythicalExtraCost` | `128` | Integer 0–9,216 | Flat surcharge for a Legendary or Mythical Pokémon. The full cost must fit in the connected machine. |
| `infuser.baseDurationTicks` | `900` | Integer 0–72,000 | Starting time for a Pokémon conversion. A job already in progress keeps its saved duration. |
| `infuser.durationTicksPerLevel` | `12` | Integer 0–72,000 | Ticks added per level, using a level from 1 to 100. |
| `infuser.durationTicksPerGaugePoint` | `0.05` | 0–100 | Ticks added per point of maximum Heart Gauge. This part rounds up. Total duration is limited to 1–72,000 ticks. |
| `infuser.reservoirCapacity` | `64` | Integer 1–1,024 | Usable charge in the Infuser and in each connected tank. Lowering it preserves stored surplus. Spend enough charge to make room for a whole fuel item before adding more. |
| `infuser.maxExpansions` | `8` | Integer 0–8 | Maximum number of connected tanks. With eight tanks and the default reservoir size, total capacity is 576. Tanks excluded by a lower limit retain their stored charge. |

## Shadow TMs, scents and Null Charm

A Shadow Pokémon can use a compatible disc to replace an active Shadow move. If its species or form has a Shadow learnset, that learnset also checks its level and which moves it may learn. An ordinary Pokémon can learn a Shadow TM when its learnset explicitly allows it in that state. The move fills a free active slot or goes to the bench if all four slots are full. [Teach a Shadow move with a TM](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Shadow-TMs-and-Move-Changes#teach-a-shadow-move-with-a-tm)

| TOML key | Default | Accepted values | What it changes |
| --- | --- | --- | --- |
| `compatibilityItems.shadowTMsEnabled` | `true` | `true`, `false` | Allows teaching with a finished Shadow TM. The rule is checked again when the player confirms a replacement. Disc discovery and crafting are independent. |
| `compatibilityItems.shadowTMAllowedMoves` | All 18 IDs below | List of standard Shadow move IDs | Allows the listed discs to teach their moves. An empty list disables disc teaching. Automatic starting moves and Shadow Scale rerolls use their own rules. |
| `compatibilityItems.expandedScentItemsEnabled` | `true` | `true`, `false` | Allows all 15 scents to be used. Turn it off to limit use to Joy, Excite, and Vivid. `scent.expandedSystemEnabled` controls how scent affinities are calculated. |
| `compatibilityItems.nullCharmWardEnabled` | `true` | `true`, `false` | When Shadow super-effectiveness is enabled, the holder takes neutral damage from an incoming Shadow move that would otherwise be super effective. |
| `compatibilityItems.nullCharmCancelsGoBonus` | `true` | `true`, `false` | Cancels the attacking Shadow Pokémon’s GO damage bonus against the holder. A Shadow holder still takes its own GO incoming-damage penalty. |
| `compatibilityItems.nullCharmDamageGuardEnabled` | `true` | `true`, `false` | Reduces incoming damaging Shadow moves by 20% when both GO damage and Shadow super-effectiveness are switched off. |

A fresh configuration allows these 18 discs:

```toml
[compatibilityItems]
shadowTMAllowedMoves = [
  "shadowblast", "shadowblitz", "shadowbolt", "shadowbreak", "shadowchill", "shadowdown",
  "shadowend", "shadowfire", "shadowhalf", "shadowhold", "shadowmist", "shadowpanic",
  "shadowrave", "shadowrush", "shadowshed", "shadowsky", "shadowstorm", "shadowwave"
]
```

## Individual battle and care items

Each switch controls the special effect of one item. For example, turning off the held Shadow Gem effect still allows players to craft Shadow TMs with the gem. The in-game **EM Wave Antenna** uses the key `emWaveAmplifier`. [Care and battle equipment](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Items-and-Blocks#care-and-battle-equipment)

| TOML key | Default | Accepted values | What it changes |
| --- | --- | --- | --- |
| `compatibilityItems.effects.shadowGem` | `true` | `true`, `false` | Lets the holder consume the gem to boost a damaging Shadow move. |
| `compatibilityItems.effects.rivenOrb` | `true` | `true`, `false` | Gives a Shadow holder’s damaging Shadow moves 40% more base power. Hitting an opponent costs ⅛ of the holder’s base maximum HP. |
| `compatibilityItems.effects.shadowCollar` | `true` | `true`, `false` | Restricts the holder to Shadow moves and locks its chosen move until it switches out. A Shadow holder gets 50% more base power on damaging Shadow moves. Normal Dynamax exceptions apply. |
| `compatibilityItems.effects.emWaveAmplifier` | `true` | `true`, `false` | Lets the EM Wave Antenna boost damaging moves by 30%. The holder gives up status moves and voluntary switches. |
| `compatibilityItems.effects.dissonanceBand` | `true` | `true`, `false` | After a Shadow holder uses an ordinary move successfully, its next damaging Shadow move gets 50% more base power. Consecutive damaging Shadow attacks cost ⅛ of its base maximum HP. |
| `compatibilityItems.effects.breachLens` | `true` | `true`, `false` | After a Shadow holder succeeds with an ordinary status move, its next damaging Shadow move ignores the target’s positive defensive stages. Using that attack gives an eligible holder a 25% chance to enter Reverse Mode. |
| `compatibilityItems.effects.calmingSachet` | `true` | `true`, `false` | Lets the Shadow holder consume its Sachet to end Hyper or Reverse Mode in battle. |
| `compatibilityItems.effects.heartSootheBell` | `true` | `true`, `false` | Gives a Shadow holder 25% more Heart Gauge reduction from party walking. Cobblemon handles the bell’s friendship effect separately. |
| `compatibilityItems.effects.ruinPolicy` | `true` | `true`, `false` | Lets a Shadow holder in Reverse Mode consume its Ruin Policy to raise Attack and Special Attack by two stages each at a cost of ⅛ of its base maximum HP. |
| `compatibilityItems.effects.shadowiumZ` | `true` | `true`, `false` | Enables Shadowium-Z’s special Z-Move with compatible Mega Showdown support. The Pokémon must also be allowed to use Z-Moves in that battle. |
| `compatibilityItems.effects.purifiedGem` | `true` | `true`, `false` | Lets you give your non-Shadow Pokémon the Purity Ribbon and immunity to natural wild conversion and the Umbra Infuser. Previously awarded protection persists if you disable the item. |
| `compatibilityItems.effects.bitterReawakening` | `true` | `true`, `false` | Revives your fainted party Shadow Pokémon to 75% HP outside battle or trade. Its Heart Gauge must have room to reclose by 10% of its maximum. Both amounts round up. |
| `compatibilityItems.effects.shadowScale` | `true` | `true`, `false` | Lets you reroll a selected active Shadow move or swap an unlocked ordinary move for a random eligible ordinary move from the bench. A successful change consumes the Scale in Survival. |
