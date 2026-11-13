These answers use the default rules unless a preset is named.

## Do I need a Snag Machine to catch a wild Shadow Pokémon?

No. Throw a regular Poké Ball at a catchable wild Shadow Pokémon. Use a [Snag Machine](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Snagging-Shadow-Pok%C3%A9mon) when an eligible NPC trainer sends out a Shadow Pokémon. The Void Shadows that defend a Moonwound during its battle waves can’t be caught.

## I snagged a trainer’s Pokémon. Where did it go?

Under the default rules, check your party first, then your PC. If your server uses the **XD preset** or has **Deliver Snags After Victory** enabled, you must **win the battle** to keep the Pokémon. Losing or fleeing forfeits the snag. If you won but both your party and PC were full, free a slot so the Pokémon can be delivered.

## My Heart Gauge says 0%. Why can’t I purify my Pokémon?

The percentage is rounded. Send out your Pokémon and keep it centered in your **Aura Reader** until the scan finishes. For your own Pokémon, the Reader shows the exact points remaining. If a few remain, walk with it, battle with it, or use a scent.

At exactly zero, interact with a **Relic Stone** beside your Pokémon, or select **Purify** with it in the center of a **Purification Chamber** set. If your world uses the Colosseum preset, use the stone. [Read the purification guide](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Purification).

## I followed Shadow Signal Data to a meteorite. Where’s the portal?

By default, Signal Data locates a matching Umbrafall or generates one nearby for you to discover. You can mine it as soon as you find it. A portal opens only when you start a **Moonwound**.

At an eligible **Strong** or **Resonant** site, interact with an original meteorite block with your main hand empty to open the lobby. The core must still be active, and all three layers must have some original material left. Once everyone marks **Ready**, the host selects **Start Moonwound** and the portal opens above the meteorite.

You only need a **P.U.R.E. Stabilizer** if your party chooses **Seal** at the core. Sealing consumes one stabilizer for the whole party.

## My Umbra Infuser has fuel. Why hasn’t it started?

Check the **energy bar** and **output slot**. The Infuser consumes a piece of fuel only if there’s room for its full energy value. An item recipe needs enough stored energy to cover its cost and enough space in the output slot for the result.

For a Pokémon infusion, select an eligible Pokémon you own and choose **Infuse**. If the cost is higher than the machine can store, connect more **Umbra Energy Tanks**. If there’s enough capacity but too little charge, the request waits while you add fuel.

## I changed a trainer’s rules. Why does the next battle look the same?

Open `/sh npc edit`, select the trainer, and check **Effective settings**. Make sure **Shadow injection** is enabled; changing the count or behavior alone won’t turn it on. If you’re using a preset, check whether a setting on that individual NPC overrides it. Apply your changes and start a fresh battle.

## How do I get my settings back after trying a gameplay preset?

As the world host or a server operator, open **Rules presets & snapshots → Snapshots** and choose **Server gameplay settings**. Select your named snapshot or the automatic **Before preset** entry for the change you want to undo. Review the differences, choose **Restore**, and confirm. This restores all settings in that snapshot. Your Pokémon, inventory, and world progress stay as they are.
