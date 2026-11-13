These 27 settings in `common.toml` control NPC trainer snags, Snag Machine tiers, and the effects of four specialized Poké Balls. A **catch multiplier** scales the catch-rate value used in the capture calculation. The final odds also depend on the target and the ball. Defaults are for Shadowed Hearts **2.0.0-alpha**. [Find your active gameplay file](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Gameplay-Settings#change-a-rule-in-your-world)

## Eligibility, delivery and failed attempts

To snag a Pokémon, arm your machine and hit an active, catchable Shadow Pokémon on the opposing NPC trainer’s side. Arming lasts for one throw. If you miss, arm the machine again. Turn recovery starts when the ball reaches an eligible target. The game uses the tier benefits and delivery rule in effect for that attempt. [Make your first snag](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Snagging-Shadow-Pok%C3%A9mon#make-your-first-snag)

| TOML key | Default | Accepted values | What it changes |
| --- | --- | --- | --- |
| `gameplayTuning.features.snaggingEnabled` | `true` | `true`, `false` | Allows new NPC trainer snags. Wild Shadow Pokémon can still be caught under the ordinary capture rules when this is off. |
| `snag.deferDeliveryUntilVictory` | `false` | `true`, `false` | By default, a successful snag delivers the Pokémon through the usual party or PC capture process. Enable this to require a win before delivery. Losing, fleeing, or ending the battle without a win forfeits the pending catch. |
| `snag.toggle_cooldown_ticks` | `20` | Integer 0–1200 | Minimum time between presses of **Snag** to arm or disarm the machine. The default is one second at 20 ticks per second. |
| `snag.snagging_pity.failStackingBonus` | `true` | `true`, `false` | Applies the selected machine’s bonus for failed Shadow captures. Wild Shadow breakouts count too. Turning this off stops the bonus from applying while failures continue to accumulate. |
| `snag.snagging_pity.failBonusPerAttempt` | `0.05` | 0–1 | Amount added to the Shadow catch-rate value for each recorded failure, before the eligible trainer snag’s tier multiplier. |
| `snag.snagging_pity.maxFailBonus` | `0.25` | 0–1 | Maximum total addition to the catch-rate value. At the defaults, five failures reach the 0.25 cap. |

Each machine keeps its own failure count. Receiving a successful Shadow capture clears the selected machine’s count. With victory required, this happens on delivery. If you win with a full party and PC, free a storage slot so delivery can finish.

## Machine tiers and retry turns

After a valid **Prototype** attempt on turn 1, the default settings let you retry with an **Advanced** machine on turn 2 or a **Prototype** on turn 3. The game remembers your last attempt in that battle and uses the **next machine’s** spacing. Switching machines leaves the first machine’s failure bonus behind. [Compare Snag Machines](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Snagging-Shadow-Pok%C3%A9mon#choose-a-machine)

| TOML key | Default | Accepted values | What it changes |
| --- | --- | --- | --- |
| `snagMachines.prototype.attemptTurnSpacing` | `2` | Integer 0–1000 | Turns from your last valid attempt before you can use a Prototype. A spacing of 2 leaves one intervening turn. |
| `snagMachines.prototype.catchMultiplier` | `1.0` | 0–100 | Multiplies the catch-rate value for an eligible Prototype snag after the failure bonus. The default is neutral. |
| `snagMachines.prototype.gaugeReductionPercent` | `0.0` | 0–100 | Percentage of the captured Pokémon’s remaining Heart Gauge removed on a successful Prototype snag. The default removes zero points. |
| `snagMachines.advanced.attemptTurnSpacing` | `1` | Integer 0–1000 | Turns from your last valid attempt before you can use an Advanced machine. A spacing of 1 permits another attempt on the next turn. |
| `snagMachines.advanced.catchMultiplier` | `1.25` | 0–100 | Multiplies the catch-rate value for an eligible Advanced snag after the failure bonus. |
| `snagMachines.advanced.gaugeReductionPercent` | `10.0` | 0–100 | Percentage of the captured Pokémon’s remaining gauge removed on a successful Advanced snag. The reduction rounds down. At 253 remaining points, the default removes 25 and leaves 228. |

To let the Prototype retry on the next turn, change the existing entry in `[snagMachines.prototype]`:

```toml
[snagMachines.prototype]
attemptTurnSpacing = 1
```

With this edit, a Prototype that fails on turn 1 can try again on turn 2. Setting the value to `0` removes the machine’s turn limit. Each throw still needs arming and an eligible target.

## Penumbra, Antumbra and Umbra Balls

All three infused balls have separate catch multipliers for ordinary and Shadow targets. A successful catch of an **ordinary Pokémon** rolls for conversion. A successful catch of an **existing Shadow** can raise its individual maximum Heart Gauge. That ball effect preserves the points currently remaining and rounds the new maximum up to a whole point. For example, an Antumbra Ball can take a wild Shadow from **500 of 1,000** to **500 of 1,100**. [Compare capture balls](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Items-and-Blocks#choose-a-capture-ball)

The four keys below without a ball name after `umbraBall.` belong to the **Penumbra Ball**. Conversion chances and capacity bonuses are fractions: enter `0.1` for 10%.

| TOML key | Default | Accepted values | What it changes |
| --- | --- | --- | --- |
| `umbraBall.catchMultiplier` | `1.0` | 0.1–100 | Penumbra catch multiplier for an ordinary target. |
| `umbraBall.shadowCatchMultiplier` | `1.5` | 0.1–100 | Penumbra catch multiplier used in place of the ordinary one against a Shadow target. |
| `umbraBall.shadowConversionChance` | `0.1` | 0–1 | Chance to convert a successfully captured ordinary Pokémon. Default **10%**. |
| `umbraBall.heartGaugeMaxBonus` | `0.05` | 0–10 | Capacity increase when catching an existing Shadow. Default **5%**. |
| `umbraBall.antumbraCatchMultiplier` | `1.5` | 0.1–100 | Antumbra catch multiplier for an ordinary target. |
| `umbraBall.antumbraShadowCatchMultiplier` | `2.0` | 0.1–100 | Antumbra catch multiplier for a Shadow target. |
| `umbraBall.antumbraShadowConversionChance` | `0.2` | 0–1 | Chance to convert a successfully captured ordinary Pokémon. Default **20%**. |
| `umbraBall.antumbraHeartGaugeMaxBonus` | `0.1` | 0–10 | Capacity increase when catching an existing Shadow. Default **10%**. |
| `umbraBall.umbraCatchMultiplier` | `2.0` | 0.1–100 | Umbra catch multiplier for an ordinary target. |
| `umbraBall.umbraShadowCatchMultiplier` | `2.5` | 0.1–100 | Umbra catch multiplier for a Shadow target. |
| `umbraBall.umbraShadowConversionChance` | `0.35` | 0–1 | Chance to convert a successfully captured ordinary Pokémon. Default **35%**. |
| `umbraBall.umbraHeartGaugeMaxBonus` | `0.15` | 0–10 | Capacity increase when catching an existing Shadow. Default **15%**. |

## Dark Ball

The Dark Ball has a **1× catch multiplier**. Its two rewards after capture are configured independently. With corruption enabled, it turns an ordinary Pokémon Shadow or closes an existing Shadow Pokémon’s heart again. It replaces the individual maximum with a value based on the species and fills the gauge. [Dark Ball recipe](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Signal-Data-and-Dark-Ball-Recipes#dark-ball)

| TOML key | Default | Accepted values | What it changes |
| --- | --- | --- | --- |
| `compatibilityItems.darkBallCorruptionEnabled` | `true` | `true`, `false` | Enables Dark Ball corruption and the full gauge on capture. Turn this off to keep just the configured level reward. |
| `darkBall.levelBoost` | `5` | Integer 0–100 | Grants up to this many levels once per Pokémon. Cobblemon’s maximum level and the capturing player’s enabled Radical Cobblemon Trainers cap apply. Zero disables the level reward. |
| `darkBall.heartGaugeMultiplier` | `2.0` | 1–100 | Scales the species’ normal maximum, including any species override. At the default, a species with a 5,000-point capacity gets a full 10,000-point gauge. |
