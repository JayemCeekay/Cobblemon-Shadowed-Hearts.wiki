Use the trainer editor to give one NPC a Shadow Pokémon, set a rule for a group of Radical Cobblemon Trainers (RCT), or build a pool of Pokémon for several trainers to draw from.

## Choose a trainer

Join the world with **operator permission level 2 or higher** and run `/sh npc edit`. You can also open **Trainer rules & NPC settings** from the Shadowed Hearts configuration screen. If you know a loaded NPC’s entity UUID, use `/sh npc edit <UUID>` to open that trainer directly. [Open the configuration screen](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Configuration#change-a-setting-in-game)

| Where to start | What you can change |
| --- | --- |
| **NPC Settings** | One loaded NPC. Search by name and check the entity UUID if several NPCs share that name. **Effective settings** shows which values the NPC inherits. |
| **RCT Trainer Rules** | A trainer definition or a whole trainer type. Use **Browse** to choose **RCT trainers**, **RCT types**, or **Saved rules**. You can set a catalog rule before the trainer spawns. RCT must be installed and its Shadowed Hearts integration enabled for the rule to affect battles. |
| **Library** | Reusable trainer presets and weighted Pokémon pools. Editing a shared definition affects future battles for every trainer that references it. |

![Screenshot placeholder for the trainer roster with an NPC selected and its effective settings visible.](https://raw.githubusercontent.com/wiki/JayemCeekay/Cobblemon-Shadowed-Hearts/images/screenshots/trainer-roster.png)

## Give one NPC a Shadow Pokémon

1. In **NPC Settings**, select a trainer that has at least one eligible non-Shadow Pokémon. Choose **Edit settings**.
2. Set **Shadow injection** to **Enabled**, **Behavior** to **Convert existing**, and **Maximum Pokémon** to **1**.
3. Under **Conversion chance**, choose **Set a percentage**. Enter **100** in **Chance per eligible Pokémon (%)**.
4. Select **Review** and check the target. **Details** shows the individual changes. Choose **Keep editing** to revise them or **Apply setup** to save.
5. Start a new battle with that NPC. One randomly selected eligible team member enters as Shadow and keeps its species and level.

![Screenshot placeholder for the setup review showing the selected trainer and the changes to apply.](https://raw.githubusercontent.com/wiki/JayemCeekay/Cobblemon-Shadowed-Hearts/images/screenshots/trainer-review.png)

## Choose how the team changes

| Behavior | When to use it |
| --- | --- |
| **Convert existing** | Keep the trainer’s lineup. The game rolls the conversion chance for each eligible member in random order until it reaches the maximum or runs out of candidates. |
| **Add Pokémon** | Give the trainer an extra Shadow Pokémon. The team needs an open slot. With **Avoid duplicate species** enabled, it also needs a candidate whose species is missing from the team. |
| **Replace slots** | Bring in a candidate in place of an existing non-Shadow team member. This works with a full team. |

**Maximum Pokémon** accepts **0–6**. Zero skips injection. For Add and Replace, **Candidate levels** can match the lead, use a fixed level, or apply an offset to the lead’s level. A level set on an individual pool entry takes priority.

## Build a weighted pool

For a trainer with one free slot, try a pool that adds **Gligar** twice as often as **Sneasel** when both are eligible.

1. In the trainer’s draft, enable **Shadow injection**, choose **Add Pokémon**, and set **Maximum Pokémon** to **1**.
2. Open **Pools...** and create a pool. Set the first entry’s species to `gligar` with **Selection weight** **2**. Choose **Add** and enter `sneasel` with weight **1**. Leave both entry levels blank.
3. Choose **Use in draft** and set **Candidate levels** to **Match lead level**. Select **Review → Details** to check the pool and trainer together, then **Apply setup** to save.

![Screenshot placeholder for the pool editor showing Gligar at weight 2 and Sneasel at weight 1.](https://raw.githubusercontent.com/wiki/JayemCeekay/Cobblemon-Shadowed-Hearts/images/screenshots/trainer-pool-editor.png)

A pool can contain **1–64 entries**. To change a shared pool for just one trainer, make a copy and assign the copy to that trainer. With **No pool (team-copy fallback)**, Add draws from the existing lineup, so **Avoid duplicate species** prevents it from adding a copy.

## If the next battle looks wrong

Check the trainer’s UUID and **Effective settings** first. A setting saved on that NPC can override its preset or RCT rule. Then check the conversion chance, maximum, and eligible team members. For Add, also check the free slots and duplicate species rule. If the editor reports that another edit changed the setup, choose **Refresh server** and review the current values before applying again.

NPC overrides are saved with the entity. RCT rules use the active `common.toml`. Shared preset and pool overrides live under `config/shadowedhearts/presets/<namespace>/` and `config/shadowedhearts/shadow_pools/<namespace>/`. A gameplay snapshot can restore RCT rule settings. To recover an NPC or a shared definition, use a backup of the world or the corresponding file. [RCT rule matching](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Radical-Cobblemon-Trainers-Integration) · [NPC trainer commands](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/NPC-Shadow-Pok%C3%A9mon-Injection)
