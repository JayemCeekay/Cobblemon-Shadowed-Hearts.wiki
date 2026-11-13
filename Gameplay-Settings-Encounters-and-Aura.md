These 21 settings in `common.toml` control where new wild Pokémon can turn Shadow, how Shadow status affects IVs and catch rates, and what an Aura Reader can detect. The defaults below are for Shadowed Hearts **2.0.0-alpha**. [Find your world’s active gameplay file](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Gameplay-Settings#change-a-rule-in-your-world)

## Which wild spawns can be Shadow

By default, each eligible new wild spawn has a **1 in 128** chance to turn Shadow. Within 48 blocks of a loaded, active Umbrafall core, the default 5× multiplier raises that chance from **0.78125% to 3.90625%**. Overlapping cores apply the multiplier once. Owned Pokémon, battle clones, immunized Pokémon, crater event participants, and Void Shadows skip this roll. [Finding wild Shadow Pokémon](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Wild-Shadow-Pokemon-and-Shadowfall-Meteoroids#where-to-look)

| TOML key | Default | Accepted values | What it changes |
| --- | --- | --- | --- |
| `shadowSpawn.chancePercent` | `0.78125` | 0–100 | Base percentage for each eligible spawn. A species rule can supply its own chance even when this is zero. |
| `shadowSpawn.blacklist` | `["#shadowedhearts:legendaries", "#shadowedhearts:mythical"]` | List of species IDs or species tags | Excludes matching Pokémon from the natural roll, even if a species chance rule names them. |
| `contextualSpawn.dimensionAllowlist` | `[]` | List of dimension IDs | Limits rolls to the listed dimensions. An empty list allows any dimension that the denylist permits. |
| `contextualSpawn.dimensionDenylist` | `[]` | List of dimension IDs | Blocks rolls in the listed dimensions. Exclusions take priority over the allowlist. |
| `contextualSpawn.biomeAllowlist` | `[]` | List of biome IDs or biome tags | Limits rolls to the listed biomes. An empty list allows any biome that the denylist permits. |
| `contextualSpawn.biomeDenylist` | `[]` | List of biome IDs or biome tags | Blocks rolls in matching biomes, including biomes that also match the allowlist. |
| `contextualSpawn.speciesChanceOverrides` | `[]` | List of `species=percent` or `#tag=percent` strings | The first matching rule supplies the base chance. Both `2.5` and `2.5%` mean 2.5%. The species blacklist and location filters still apply. |
| `contextualSpawn.umbrafallHorizontalRadius` | `48` | Integer 0–256 | Horizontal reach of the core bonus, in blocks. Set either radius to zero to disable the bonus. |
| `contextualSpawn.umbrafallVerticalRadius` | `48` | Integer 0–256 | Vertical reach of the same bonus. Equal radii give a sphere around the core. A smaller vertical radius flattens the area. |

The multiplier itself is a world setting, `worldAlteration.meteoroidShadowSpawnChanceMultiplier`, in `server.toml`. The game applies it after choosing the species or global base chance. A final chance of 100% or more guarantees conversion for an eligible spawn.

## Example: Shadow Eevee in Overworld forests

To give eligible Eevee a **2.5% base chance** and restrict natural Shadow encounters to Overworld forests, edit these entries in the existing `[contextualSpawn]` section:

```toml
[contextualSpawn]
dimensionAllowlist = ["minecraft:overworld"]
biomeAllowlist = ["#minecraft:is_forest"]
speciesChanceOverrides = ["cobblemon:eevee=2.5"]
```

In those forests, Eevee gets a **12.5%** chance near an active core with the default multiplier. Other eligible species use the global base chance and get the same local multiplier. Outside those forests, the location filters block natural conversion for every species. To change only Eevee’s odds while keeping your world’s current spawn regions, edit just `speciesChanceOverrides`.

## IVs and capture difficulty

A perfect IV is **31**. Shadow stat rules can raise IVs to meet a target count. Stats already at 31 count toward that target. Catch difficulty uses the Pokémon’s **maximum Heart Gauge**. Reducing its remaining gauge through care leaves that maximum in place.

| TOML key | Default | Accepted values | What it changes |
| --- | --- | --- | --- |
| `shadowStatChanges.ivMode` | `"SCALED"` | `OFF`, `FIXED`, `SCALED` | `OFF` skips IV adjustments. `FIXED` uses one target for every Shadow Pokémon. `SCALED` uses Heart Gauge capacity to determine the target. |
| `shadowStatChanges.fixedPerfectIVs` | `3` | Integer 0–6 | Minimum number of perfect IVs in `FIXED` mode. Pokémon that already meet or exceed the target keep their IVs. |
| `shadowStatChanges.maxPerfectIVs` | `5` | Integer 0–6 | Target at the highest capacity in `SCALED` mode. Smaller capacities use a rounded value between one and this target. Dark Ball conversion uses species capacity. At a target of zero, lower-capacity Pokémon can still round to one perfect IV. To disable all top-ups, use `ivMode = "OFF"`. |
| `shadowStatChanges.catchRateScaleEnabled` | `true` | `true`, `false` | Scales a Shadow target’s catch rate using its maximum Heart Gauge relative to the largest configured capacity. Turn it off to skip this adjustment. |
| `shadowStatChanges.catchRateMinMultiplier` | `0.25` | 0–1 | Multiplier at the highest capacity. At the default, a target at that end of the curve retains a quarter of its catch-rate value. The ball and other capture modifiers still affect the final odds. |
| `shadowStatChanges.catchRateExponent` | `1.4` | 0–10 | Higher values ease the penalty for Pokémon with intermediate capacities. Zero applies the minimum multiplier to every Shadow target while scaling is enabled. |

## Aura appearance and Reader scans

By default, a pulse can mark up to **four** Shadow Pokémon within **128 blocks**. To keep a wild Shadow from naturally despawning, aim the active Reader directly at it within **96 blocks** and request a lock. Pinning a compass contact alone only tracks its marker. [How to lock onto a wild Shadow Pokémon](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Aura-Reader#keep-a-wild-shadow-in-sight)

| TOML key | Default | Accepted values | What it changes |
| --- | --- | --- | --- |
| `shadowAuraStyle` | `"SIGNATURE"` | `SIGNATURE`, `COLOSSEUM`, `XD`, `RANDOM` | Default aura style for the server. `RANDOM` gives each Pokémon a stable choice among the three styles. A style set on an individual Pokémon takes precedence. |
| `auraScanner.auraReaderRequiredForAura` | `false` | `true`, `false` | When enabled, wear a Reader to see world auras. The visor can stay switched off. A Pokémon wearing a Shadow Shard in its cosmetic slot can show its aura to a viewer without a Reader. Local aura display settings still apply. |
| `auraScanner.auraScannerShadowRange` | `128` | Integer 1–512 | Detection radius in blocks. Pulses can pick up wild, owned, and NPC Shadow Pokémon. |
| `auraScanner.auraReaderPulseCooldownTicks` | `40` | Integer 0–1200 | Minimum time between accepted pulses. At 20 ticks per second, the default is two seconds. |
| `auraScanner.auraLock.range` | `96` | Integer 8–512 | Maximum distance in blocks for a wild lock. To start a lock, the target must also be within detection range and in clear view. |
| `auraScanner.auraLock.maxSeconds` | `60` | Integer 1–600 | Maximum duration of one wild lock. Protection can end sooner if the target unloads, leaves lock range, or you remove the Reader. |

To adjust aura detail, scanner size, or sound on your own screen, see [Client Settings](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Client-Settings).
