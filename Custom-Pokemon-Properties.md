Use these properties in Cobblemon commands and Pokémon definitions to create a Shadow encounter, set an individual Heart Gauge, or choose a starting moveset. In a trainer pool, put the same property string in the entry’s `pokemon` field. [NPC trainer pool examples](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/NPC-Shadow-Pok%C3%A9mon-Injection#ship-a-pool-and-preset-in-a-datapack)

## Create a Shadow encounter

To spawn a Shadow Lugia with **1,234 Heart Gauge points remaining out of 31,000**, run:

```text
/spawnpokemon lugia sh_shadow sh_heartgaugemax=31000 sh_heartgauge=1234
```

Use `sh_shadow` by itself to apply Shadow status. A newly created Shadow Pokémon normally starts with a full gauge. Set `sh_heartgauge=0` to make it ready for the purification ceremony. [Purification guide](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Purification)

To give each Eevee in an encounter template a **25% chance** to be Shadow, use `eevee sh_shadow_chance=25%`. Each new Eevee gets its own roll. If the game applies the same parsed property to that Eevee again, it reuses the result. To filter for Pokémon that are already Shadow, use `sh_shadow`.

| Chance value | Meaning |
| --- | --- |
| `25%`, `25`, or `0.25` | 25% |
| `0.25%` | One quarter of one percent |
| `1` or `1%` | 1% |
| `1.0` or `100%` | 100% |

Use a percent sign in encounter definitions to make the odds explicit. The server’s separate `chancePercent` setting for natural wild spawns always uses percentage points. [Wild spawn configuration](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Configuration#edit-the-active-file)

## Choose the starting moves

```text
/spawnpokemon houndour level=30 sh_shadow sh_shadow_moves=shadowrush,bite
```

Under default rules, this level 30 Shadow Houndour starts with **Shadow Rush** in its first slot and **Bite** in its second. The other two slots start empty. Give `sh_shadow_moves` one to four distinct, registered move IDs in the order you want, separated by commas without spaces. You can mix ordinary and Shadow moves. When the Pokémon GO move rules are enabled, Frustration takes priority. [Gameplay presets](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Gameplay-Presets-and-Snapshots#choose-a-preset)

## Set protection or appearance

| Property | What it does |
| --- | --- |
| `sh_immunized=true` | Protects the Pokémon from automatic wild conversion and Pokémon conversion in the Umbra Infuser. Special ball effects and forced operator conversion can still turn it Shadow. |
| `sh_aura_style=colosseum` | Chooses how this Pokémon’s aura looks when visible. The choices are `signature`, `colosseum`, `xd_faithful`, and `default`. Use `default` to follow the server’s style. |

To turn an existing party member Shadow, an operator with permission level 2 or higher can use the command below. It targets your **first party slot** and sets the remaining gauge to **5,000 points**, capped at that Pokémon’s maximum.

```text
/sh shadowify slot @s 1 gauge 5000
```

## Progress and compatibility properties

The mod maintains these values during play. They are useful when recreating a Pokémon with specific progress.

| Property | What it records |
| --- | --- |
| `sh_xp_buf=5000` | EXP held for later release under rules that buffer growth. |
| `sh_friendship_buf=10` | Friendship held for later release. |
| `sh_ev_buf=252,252,4,0,0,0` | Buffered EVs in HP, Attack, Defense, Special Attack, Special Defense, and Speed order. Training caps apply when the EVs are granted. |
| `sh_scent_cooldown` | World game tick of the last successful scent use. Zero is a valid timestamp. Omit this on a new Pokémon if it should accept a scent immediately. |
| `sh_retained_moves` | Move IDs this individual earned through purification under a compatible learnset. |
| `sh_move_lifecycle` | History for special move rules, such as `go_shadow:frustration` or `go_purified:return`. |
| `sh_exposure` | Legacy exposure data. Current natural Shadow encounters use a roll when the Pokémon spawns. |
