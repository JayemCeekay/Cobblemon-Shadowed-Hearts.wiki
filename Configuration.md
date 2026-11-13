## Which settings do I need?

| To change… | Open in game | File | Settings in 2.0.0-alpha |
| --- | --- | --- | ---: |
| How auras look, where the Aura Reader appears on screen, sounds, or accessibility | **Client settings** | `client.toml` | 47 |
| Wild Shadow encounters, battle rules, snagging, purification, items, or trainers | **Gameplay settings** | `common.toml` | 170 |
| Umbrafall placement, Signal Data searches, crater encounters, or Moonwounds | **World settings** | `server.toml` | 40 |

## Change a setting in game

1. On **NeoForge**, open **Mods → Shadowed Hearts → Config**. On **Fabric**, open **Mod Menu** if installed, select **Shadowed Hearts**, and open its configuration screen.
2. Choose a settings group from the table. You can change **Client settings** from the title screen. To edit individual **Gameplay settings** or **World settings** in game, open a singleplayer world before sharing it on LAN. On a dedicated server, edit the active TOML file for that group.
3. Browse by topic or search for a word in the setting’s name, such as **Hyper Mode**. Read its description, change the value, and save. The built-in editor and the optional YACL editor use the same settings.

![Screenshot placeholder for the Shadowed Hearts configuration menu in a singleplayer world.](https://raw.githubusercontent.com/wiki/JayemCeekay/Cobblemon-Shadowed-Hearts/images/screenshots/settings-browser.png)

## Edit the active file

Start in `config/shadowedhearts/` inside your game or server instance. A world can have its own `common.toml` or `server.toml` under `<world>/serverconfig/shadowedhearts/`. Each world file takes precedence over its instance copy as a whole. A missing entry in the world file takes the mod’s default. The preset or snapshot preview shows which file is active.

For example, to give each eligible new wild spawn a **1% base chance** to be Shadow, edit `chancePercent` in the existing `[shadowSpawn]` section of the active `common.toml`.

```toml
[shadowSpawn]
chancePercent = 1.0
```

The default is `0.78125`, or **1 in 128**. The setting accepts percentages from 0 to 100. Species and location rules still apply, and a nearby active Umbrafall core can raise the final chance. The changed odds apply when new Pokémon spawn. [Wild Shadow Pokémon](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Wild-Shadow-Pokemon-and-Shadowfall-Meteoroids)

## Presets, snapshots, and trainers

Open **Rules presets & snapshots** to preview a gameplay preset or save your current settings before trying one. The singleplayer world owner or a server operator with permission level 2 or higher can manage server presets and snapshots. Any player can save a snapshot of their own client settings. [Restore your settings after trying a preset](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Common-Questions#how-do-i-get-my-settings-back-after-trying-a-gameplay-preset)

Open **Trainer rules & NPC settings** to change which Pokémon an NPC brings into battle as Shadow Pokémon. The trainer editor requires permission level 2 or higher. [NPC trainer setup](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/NPC-Shadow-Pok%C3%A9mon-Injection)

## Upgrading an existing world

When Shadowed Hearts migrates an older configuration, it moves snag settings into `[snag]` in `common.toml` and world-generation settings into `server.toml`. It keeps the old `snag.toml` and saves a `.pre-layout-v2.bak` copy of each existing gameplay or world file it changes. Make future edits in the active files. To preserve Pokémon, inventories, and terrain as well as settings, back up the world itself.
