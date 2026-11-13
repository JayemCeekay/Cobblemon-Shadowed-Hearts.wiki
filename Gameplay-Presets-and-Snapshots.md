Use a **preset** to try a different set of gameplay rules. Use a **snapshot** to save the settings you have now so you can return to them later.

Open the Shadowed Hearts configuration screen and select **Rules presets & snapshots**. The singleplayer world owner can manage server presets and snapshots even with cheats off. On a multiplayer server, these controls require operator permission level 2 or higher. Anyone can manage their own client snapshots from the title screen. [Open the configuration screen](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Configuration#change-a-setting-in-game)

## Try the XD rules

1. In the world you want to change, open **Snapshots** and select **Server gameplay settings**. Enter `Before XD trial` in **Snapshot name**, then select **Save named**.
2. Open **Presets** and select **XD: Gale of Darkness-inspired**. The preview shows the active file and compares each current value with its proposed value.
3. In **Filter settings**, search for `deferDeliveryUntilVictory`. XD sets it to `true`. If the setting already matches, switch from **Changes only** to **All settings** to see it.
4. Choose **Apply** to apply the whole preset, including settings hidden by the filter. Start a new NPC trainer battle to try the rule. After a successful snag, win the battle to receive the Pokémon in your party or PC.

![Screenshot placeholder for the XD preset preview showing the snag delivery rule.](https://raw.githubusercontent.com/wiki/JayemCeekay/Cobblemon-Shadowed-Hearts/images/screenshots/gameplay-preset-preview.png)

## Choose a preset

| Preset | What changes |
| --- | --- |
| **Colosseum-inspired** (`colosseum`) | Newly corrupted Pokémon get Shadow Rush and can enter Hyper Mode. Successful NPC snags arrive immediately. Shadow Pokémon start banking EXP once their Heart Gauge falls below 60% and receive it at purification. Use a Relic Stone for the ceremony. |
| **XD: Gale of Darkness-inspired** (`xd`) | Newly corrupted Pokémon get two to four Shadow moves. Reverse Mode depends on species. NPC snags require victory, and Shadow Pokémon bank 80% of their usual EXP for purification. Use a Relic Stone or a Purification Chamber. |
| **Pokémon GO-style** (`go`) | Shadow Pokémon deal and take 20% more damage, gain EXP normally, and can evolve. New corruption grants Frustration, and purification grants Return. Both purification methods work. Hyper Mode and Reverse Mode are disabled. |
| **Shadowed Hearts defaults** (`mod_defaults`) | Restores this version’s default values for the settings covered by presets. To recover your world’s own previous values, restore its gameplay snapshot. |

All three game-inspired presets turn off random wild Shadow spawns and Pokémon conversion in the Umbra Infuser. You can still encounter Shadow Pokémon assigned to trainers and use the Infuser for item recipes. The presets also switch scent care to **Joy, Excite, and Vivid**, with no cooldown. Each preset writes its settings once. You can edit individual rules afterward.

## Restore your settings

In **Snapshots**, choose the file you want to restore.

| Selector | File | What the snapshot covers |
| --- | --- | --- |
| **My display and sound settings** | `client.toml` | Your aura, HUD, sound, and accessibility preferences |
| **Server gameplay settings** | `common.toml` | Gameplay rules, including battles, care, and snagging |
| **Server world settings** | `server.toml` | Umbrafalls, Signal Data, crater encounters, and Moonwounds |

To undo the XD trial, choose **Server gameplay settings** and select `Before XD trial`. Applying XD also creates an automatic `Before preset: xd` entry when it changes settings. Check the active file, timestamp, and current and saved values. Select **Restore**, then confirm.

The preview lists up to **80 changed settings**. Restore applies the entire selected snapshot and saves the settings it replaces in automatic history. Each active file keeps up to **100 named snapshots** and its **20 most recent automatic snapshots**. Worlds that share an active file also share its history. Restoring settings affects future gameplay. Your team, inventory, and generated terrain keep their saved state.

![Screenshot placeholder for the snapshot list and restore preview.](https://raw.githubusercontent.com/wiki/JayemCeekay/Cobblemon-Shadowed-Hearts/images/screenshots/snapshot-restore-preview.png)

## Chat and server console commands

Operators with permission level 2 or higher can use these commands in chat. In the server console, omit the leading slash.

```text
/sh rules list
/sh rules snapshots gameplay save Before XD trial
/sh rules preview xd
/sh rules apply xd
```

To restore a snapshot, list the entries and replace `<UUID>` with the ID of the one you want. The restore command acts immediately. Use the preview command first to see what it will change. For world settings, replace `gameplay` with `world`.

```text
/sh rules snapshots gameplay list
/sh rules snapshots gameplay preview <UUID>
/sh rules snapshots gameplay restore <UUID>
```
