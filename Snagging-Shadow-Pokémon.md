A **Snag Machine** lets you rescue a catchable Shadow Pokémon from an opposing NPC trainer. Wild Shadow Pokémon can be caught with an ordinary Poké Ball. Other players’ Pokémon and an NPC trainer’s ordinary Pokémon are protected from snagging.

## Make your first snag

1. Put a Poké Ball on your hotbar and bring a **Prototype** or **Advanced Snag Machine**. Carrying the machine in your inventory is enough. If you carry both, the game uses the one in a compatible Accessories hand slot first, then your offhand, then your inventory.
2. Wait for the NPC trainer to send out a catchable Shadow Pokémon. On your turn, choose **Snag** to arm the machine for one throw.
3. Hide the battle menu with **R** (Cobblemon’s default), aim at the active Shadow Pokémon, and throw the ball. If you miss, choose **Snag** again before throwing another ball.
4. If the Pokémon breaks free, wait for your machine’s next eligible turn. On a successful snag, the Pokémon keeps its Shadow state and normally goes to your party or PC.

![Screenshot placeholder for a primed Snag Ball in an NPC trainer battle.](https://raw.githubusercontent.com/wiki/JayemCeekay/Cobblemon-Shadowed-Hearts/images/screenshots/primed-snag-ball.png)

## Choose a machine

Both machines work without fuel. The Advanced machine lets you retry sooner and gives the rescued Pokémon a head start toward purification.

| Under the default rules | ![Prototype icon](https://raw.githubusercontent.com/wiki/JayemCeekay/Cobblemon-Shadowed-Hearts/images/items/snag-machine-prototype.png) Prototype | ![Advanced icon](https://raw.githubusercontent.com/wiki/JayemCeekay/Cobblemon-Shadowed-Hearts/images/items/snag-machine-advanced.png) Advanced |
| --- | --- | --- |
| Earliest retry if a Pokémon breaks free on turn 1 | Turn 3 | Turn 2 |
| Catch-rate multiplier on a trainer snag | 1× | 1.25× |
| Heart Gauge removed on a successful snag | None | 10% of the remaining gauge |

A miss uses up the armed throw. The turn countdown starts only when the ball reaches an eligible target and makes a capture attempt. If you switch machines, the new machine’s wait is counted from your last valid attempt in that battle.

Each time a Shadow Pokémon breaks free, the selected machine gains **0.05** toward its catch-rate bonus, up to **0.25** by default. The tier multiplier applies after that bonus. The final catch chance also depends on the ball and the Pokémon. Receiving a successful Shadow capture clears the bonus on the selected machine.

## Crafting recipes

Start with the **Prototype**. To upgrade, use it as the center ingredient in the **Advanced** recipe, with a **Purified Gem** directly above it.

| Prototype Snag Machine | Advanced Snag Machine |
| --- | --- |
| ![Prototype recipe: iron ingots in the corners, Shadow Shard at top center, redstone dust on either side of a copper ingot, and a hopper at bottom center.](https://raw.githubusercontent.com/wiki/JayemCeekay/Cobblemon-Shadowed-Hearts/images/recipes/snag-machine-prototype.png) | ![Advanced recipe: diamonds in the corners, Purified Gem at top center, redstone blocks on either side of the Prototype, and obsidian at bottom center.](https://raw.githubusercontent.com/wiki/JayemCeekay/Cobblemon-Shadowed-Hearts/images/recipes/snag-machine-advanced.png) |

## If the Snag action is missing or your Pokémon hasn’t arrived

- **Snag is missing.** Check that you have a machine, that your server allows snagging, and that a catchable Shadow opponent is on the field.
- **The machine won’t arm again.** Check the retry turn for your tier. There’s also a one-second cooldown by default between presses of **Snag**.
- **The capture succeeded, but the Pokémon hasn’t arrived.** Check your PC. With **Deliver Snags After Victory** enabled, including under the XD preset, you must win the battle to keep the Pokémon. Losing or fleeing forfeits the snag. If you won with a full party and PC, free a slot for delivery.
