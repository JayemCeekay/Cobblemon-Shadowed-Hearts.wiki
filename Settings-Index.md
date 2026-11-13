Use **Ctrl+F** (or **Command+F** on macOS) to find a setting by its TOML key, its English name in the settings screen, or its in-game topic.

[Client](#client) · [Gameplay](#gameplay) · [World](#world)

For example, search for **Crater Field Event Chance**. Its row tells you to open **World settings → Umbrafall Sites**. To change it in a file, find `craterRescueChance` under `[worldAlteration]` in the active `server.toml`. [Find your active configuration file](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Configuration#edit-the-active-file)

For changes that affect several settings at once, see [Gameplay Presets and Snapshots](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Gameplay-Presets-and-Snapshots). To edit an NPC’s Shadow team, see [Trainer and NPC Editor](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Trainer-and-NPC-Editor).

## Client

**47 settings** in `client.toml`.

| TOML key | In-game setting | In-game topic |
| --- | --- | --- |
| `accessibility.ambient` | Ambient Effects | Accessibility |
| `accessibility.aura` | Aura Effects | Accessibility |
| `accessibility.darkBall` | Dark Ball Effects | Accessibility |
| `accessibility.moonwound` | Moonwound Effects | Accessibility |
| `accessibility.preset` | Effects Preset | Accessibility |
| `accessibility.scanPulse` | Scan Wave Effects | Accessibility |
| `auraReaderHud.bottomSafeMargin` | Bottom Clearance (px) | Reader HUD Placement |
| `auraReaderHud.clusterMarkers` | Cluster Markers | Aura Reader |
| `auraReaderHud.compassVisibleArc` | Compass View Angle (°) | Aura Reader |
| `auraReaderHud.compassWidth` | Compass Width (fraction) | Aura Reader |
| `auraReaderHud.hudOpacity` | Reader HUD Opacity | Aura Reader |
| `auraReaderHud.hudScale` | Navigation HUD Scale | Aura Reader |
| `auraReaderHud.partyOverlayMargin` | Party Panel Clearance (px) | Reader HUD Placement |
| `auraReaderHud.reducedMotion` | Reduce Reader HUD Motion | Accessibility |
| `auraReaderHud.reticleScale` | Scanner Reticle Scale | Aura Reader |
| `auraReaderHud.rightOverlayMargin` | Right Overlay Clearance (px) | Reader HUD Placement |
| `auraReaderHud.staticIntensity` | Reader Static Intensity | Accessibility |
| `auraReaderHud.topInset` | Compass Top Offset (px) | Reader HUD Placement |
| `auraReaderYOffset` | Worn Reader Height | Aura Reader |
| `darkBallVfx.quality` | Dark Ball Effect Quality | Capture Effects |
| `enableShadowAura` | Enable Shadow Auras | Shadow Auras |
| `moonwoundObjective.display` | Objective Updates | Moonwound Display |
| `moonwoundObjective.offsetX` | HUD Horizontal Offset (px) | Moonwound Display |
| `moonwoundObjective.offsetY` | HUD Vertical Offset (px) | Moonwound Display |
| `moonwoundObjective.placement` | Objective HUD Position | Moonwound Display |
| `moonwoundPortal.style` | Portal Pixel Style | Moonwound Display |
| `shadowAura.colosseumPixelation` | Colosseum Pixel Style | Shadow Auras |
| `shadowAura.renderingQuality` | Aura Render Quality | Shadow Auras |
| `shadowAura.signaturePixelation` | Signature Pixel Style | Shadow Auras |
| `shadowAura.xdPixelation` | XD Pixel Style | Shadow Auras |
| `snagVfx.snagBloomEnabled` | Snag Beam Glow | Capture Effects |
| `snagVfx.snagBloomIntensity` | Snag Glow Intensity | Capture Effects |
| `snagVfx.snagDissolveEnabled` | Pokémon Dissolve Effect | Capture Effects |
| `snagVfx.snagLensFlareEnabled` | Snag Lens Flare | Capture Effects |
| `snagVfx.snagParticleMultiplier` | Snag Spark Count (×) | Capture Effects |
| `snagVfx.snagReducedMotion` | Reduce Snag Flashes | Accessibility |
| `snagVfx.snagShakeVfxEnabled` | Ball Shake Effects | Capture Effects |
| `sounds.auraReaderEquipVolume` | Reader Equip | Sound Volumes |
| `sounds.auraReaderUnequipVolume` | Reader Unequip | Sound Volumes |
| `sounds.auraScannerBeepVolume` | Reader Scan Beeps | Sound Volumes |
| `sounds.moonwoundAmbientLoopVolume` | Moonwound Ambience | Sound Volumes |
| `sounds.moonwoundOpeningVolume` | Moonwound Opening | Sound Volumes |
| `sounds.relicShrineLoopVolume` | Relic Stone Ambience | Sound Volumes |
| `sounds.shadowAuraInitialBurstVolume` | Aura Initial Burst | Sound Volumes |
| `sounds.shadowAuraLoopVolume` | Aura Loop | Sound Volumes |
| `sounds.shadowSignalSearchVolume` | Signal Search Loop | Sound Volumes |
| `sounds.voidShadowTransformVolume` | Void Shadow Transformation | Sound Volumes |

## Gameplay

**170 settings** in `common.toml`.

| TOML key | In-game setting | In-game topic |
| --- | --- | --- |
| `auraScanner.auraLock.maxSeconds` | Target Lock Duration (s) | Auras & the Aura Reader |
| `auraScanner.auraLock.range` | Target Lock Range (Blocks) | Auras & the Aura Reader |
| `auraScanner.auraReaderPulseCooldownTicks` | Pulse Cooldown (Ticks) | Auras & the Aura Reader |
| `auraScanner.auraReaderRequiredForAura` | Require Reader to See Auras | Auras & the Aura Reader |
| `auraScanner.auraScannerShadowRange` | Detection Range (Blocks) | Auras & the Aura Reader |
| `callButton.accuracyBoost` | Call Can Raise Accuracy | Hyper Mode, Reverse Mode & Call |
| `callButton.reducesHeartGauge` | Call Reduces the Heart Gauge | Hyper Mode, Reverse Mode & Call |
| `callButton.removeSleep` | Call Wakes Sleeping Pokémon | Hyper Mode, Reverse Mode & Call |
| `compatibilityItems.darkBallCorruptionEnabled` | Dark Ball Corruption | Shadow Poké Balls & Catch Rates |
| `compatibilityItems.effects.bitterReawakening` | Bitter Reawakening effect | Held Items & Charms |
| `compatibilityItems.effects.breachLens` | Breach Lens effect | Held Items & Charms |
| `compatibilityItems.effects.calmingSachet` | Calming Sachet effect | Held Items & Charms |
| `compatibilityItems.effects.dissonanceBand` | Dissonance Band effect | Held Items & Charms |
| `compatibilityItems.effects.emWaveAmplifier` | EM Wave Amplifier effect | Held Items & Charms |
| `compatibilityItems.effects.heartSootheBell` | Heart Soothe Bell effect | Held Items & Charms |
| `compatibilityItems.effects.purifiedGem` | Purified Gem effect | Held Items & Charms |
| `compatibilityItems.effects.rivenOrb` | Riven Orb effect | Held Items & Charms |
| `compatibilityItems.effects.ruinPolicy` | Ruin Policy effect | Held Items & Charms |
| `compatibilityItems.effects.shadowCollar` | Shadow Collar effect | Held Items & Charms |
| `compatibilityItems.effects.shadowGem` | Shadow Gem effect | Held Items & Charms |
| `compatibilityItems.effects.shadowScale` | Shadow Scale effect | Held Items & Charms |
| `compatibilityItems.effects.shadowiumZ` | Shadowium Z effect | Held Items & Charms |
| `compatibilityItems.expandedScentItemsEnabled` | Allow Additional Scent Items | Scent's, Relic Stone & Purification Chamber |
| `compatibilityItems.nullCharmCancelsGoBonus` | Null Charm: Cancel GO Bonus | Held Items & Charms |
| `compatibilityItems.nullCharmDamageGuardEnabled` | Null Charm: Damage Guard | Held Items & Charms |
| `compatibilityItems.nullCharmWardEnabled` | Null Charm: Effectiveness Ward | Held Items & Charms |
| `compatibilityItems.shadowTMAllowedMoves` | Moves Allowed on Shadow TMs | Shadow Moves & TMs |
| `compatibilityItems.shadowTMsEnabled` | Allow Shadow TMs | Shadow Moves & TMs |
| `contextualSpawn.biomeAllowlist` | Allowed Spawn Biomes | Wild Shadow Spawns |
| `contextualSpawn.biomeDenylist` | Excluded Spawn Biomes | Wild Shadow Spawns |
| `contextualSpawn.dimensionAllowlist` | Allowed Spawn Dimensions | Wild Shadow Spawns |
| `contextualSpawn.dimensionDenylist` | Excluded Spawn Dimensions | Wild Shadow Spawns |
| `contextualSpawn.speciesChanceOverrides` | Species and Tag Spawn Chances | Wild Shadow Spawns |
| `contextualSpawn.umbrafallHorizontalRadius` | Core Radius (blocks) | Wild Shadow Spawns |
| `contextualSpawn.umbrafallVerticalRadius` | Core Vertical Reach (blocks) | Wild Shadow Spawns |
| `darkBall.heartGaugeMultiplier` | Dark Ball Gauge Multiplier | Shadow Poké Balls & Catch Rates |
| `darkBall.levelBoost` | Dark Ball Level Bonus | Shadow Poké Balls & Catch Rates |
| `gameplayTuning.features.chamberPurificationEnabled` | Enable Purification Chambers | Scent's, Relic Stone & Purification Chamber |
| `gameplayTuning.features.relicStonePurificationEnabled` | Relic Stone Purification | Scent's, Relic Stone & Purification Chamber |
| `gameplayTuning.features.snaggingEnabled` | Enable Snagging | Snagging & Snag Machines |
| `gameplayTuning.progression.battleMultiplier` | Battle Progress Multiplier | Heart Gauge & Purification Progress |
| `gameplayTuning.progression.callMultiplier` | Call Progress Multiplier | Heart Gauge & Purification Progress |
| `gameplayTuning.progression.chamberMultiplier` | Chamber Progress Multiplier | Heart Gauge & Purification Progress |
| `gameplayTuning.progression.partyStepInterval` | Blocks per Gauge Reduction | Heart Gauge & Purification Progress |
| `gameplayTuning.progression.scentMultiplier` | Scent Progress Multiplier | Heart Gauge & Purification Progress |
| `gameplayTuning.progression.walkingMultiplier` | Walking Progress Multiplier | Heart Gauge & Purification Progress |
| `goDamageModifier.enabled` | GO Shadow Damage Rules | Shadow Battle Mechanics |
| `goDamageModifier.scaleWithHeartGauge` | Scale GO Damage with Gauge | Shadow Battle Mechanics |
| `heartGauge.maxOverrides` | Species Heart Gauge Overrides | Heart Gauge & Purification Progress |
| `heartGauge.restrictions.blockEvolution` | Block Evolution | Restrictions & Heart Gauge Unlocks |
| `heartGauge.restrictions.blockFriendshipChanges` | Block Friendship Changes | Training, Stats & Friendship |
| `heartGauge.restrictions.blockHyperTraining` | Block Shadow Hyper Training | Restrictions & Heart Gauge Unlocks |
| `heartGauge.restrictions.blockMoveChanges` | Block Move Changes | Restrictions & Heart Gauge Unlocks |
| `heartGauge.restrictions.blockMoveTeaching` | Block Move Teaching | Restrictions & Heart Gauge Unlocks |
| `heartGauge.restrictions.blockNicknaming` | Block Nickname Changes | Restrictions & Heart Gauge Unlocks |
| `heartGauge.restrictions.blockTrading` | Block Trading | Restrictions & Heart Gauge Unlocks |
| `heartGauge.restrictions.bufferEVs` | Store EVs Until Purified | Training, Stats & Friendship |
| `heartGauge.restrictions.bufferExperience` | Store EXP Until Purified | Training, Stats & Friendship |
| `heartGauge.restrictions.evRevealPercent` | EV Reveal Percentage | Restrictions & Heart Gauge Unlocks |
| `heartGauge.restrictions.exactThresholds` | Exact Heart Gauge Milestones | Restrictions & Heart Gauge Unlocks |
| `heartGauge.restrictions.firstMoveUnlockPercent` | First Move Unlock (%) | Restrictions & Heart Gauge Unlocks |
| `heartGauge.restrictions.hideEVs` | Hide EVs | Restrictions & Heart Gauge Unlocks |
| `heartGauge.restrictions.hideIVs` | Hide IVs | Restrictions & Heart Gauge Unlocks |
| `heartGauge.restrictions.hideLevelAndExperience` | Hide Level and Experience | Restrictions & Heart Gauge Unlocks |
| `heartGauge.restrictions.hideNature` | Hide Nature | Restrictions & Heart Gauge Unlocks |
| `heartGauge.restrictions.ivRevealPercent` | IV Reveal Percentage | Restrictions & Heart Gauge Unlocks |
| `heartGauge.restrictions.levelExpRevealPercent` | Level & EXP Reveal (%) | Restrictions & Heart Gauge Unlocks |
| `heartGauge.restrictions.natureRevealPercent` | Nature Reveal Percentage | Restrictions & Heart Gauge Unlocks |
| `heartGauge.restrictions.restrictNonShadowMoves` | Restrict Non-Shadow Moves | Restrictions & Heart Gauge Unlocks |
| `heartGauge.restrictions.secondMoveUnlockPercent` | Second Move Unlock (%) | Restrictions & Heart Gauge Unlocks |
| `heartGauge.restrictions.thirdMoveUnlockPercent` | Third Move Unlock (%) | Restrictions & Heart Gauge Unlocks |
| `hyperMode.enabled` | Enable Hyper Mode | Hyper Mode, Reverse Mode & Call |
| `infuser.baseCost` | Base Conversion Cost | Umbra Infuser |
| `infuser.baseDurationTicks` | Base Conversion Time | Umbra Infuser |
| `infuser.costPerLevel` | Cost per Level | Umbra Infuser |
| `infuser.durationTicksPerGaugePoint` | Time per Heart Gauge Point | Umbra Infuser |
| `infuser.durationTicksPerLevel` | Time per Level | Umbra Infuser |
| `infuser.itemsEnabled` | Enable Item Infusion | Umbra Infuser |
| `infuser.legendaryMythicalExtraCost` | Legendary/Mythical Extra Cost | Umbra Infuser |
| `infuser.maxExpansions` | Maximum Connected Tanks | Umbra Infuser |
| `infuser.pokemonEnabled` | Enable Pokémon Infusion | Umbra Infuser |
| `infuser.reservoirCapacity` | Capacity per Reservoir | Umbra Infuser |
| `infuser.speciesBlacklist` | Excluded Species | Umbra Infuser |
| `infuser.speciesWhitelist` | Allowed Species | Umbra Infuser |
| `modIntegrations.rctmod.append.trainerBlacklist` | Add: Excluded Trainers | Radical Cobblemon Trainers |
| `modIntegrations.rctmod.append.trainerTypes` | Add: Trainer Types | Radical Cobblemon Trainers |
| `modIntegrations.rctmod.append.trainers` | Add: Trainer Rules | Radical Cobblemon Trainers |
| `modIntegrations.rctmod.append.typePresets` | Add: Type Presets | Radical Cobblemon Trainers |
| `modIntegrations.rctmod.convert.trainerBlacklist` | Convert: Excluded Trainers | Radical Cobblemon Trainers |
| `modIntegrations.rctmod.convert.trainerTypes` | Convert: Trainer Types | Radical Cobblemon Trainers |
| `modIntegrations.rctmod.convert.trainers` | Convert: Trainer Rules | Radical Cobblemon Trainers |
| `modIntegrations.rctmod.convert.typePresets` | Convert: Type Presets | Radical Cobblemon Trainers |
| `modIntegrations.rctmod.enabled` | Enable RCT Integration | Radical Cobblemon Trainers |
| `modIntegrations.rctmod.limitExpToRCTCap` | Use Trainer Level Cap | Radical Cobblemon Trainers |
| `modIntegrations.rctmod.replace.trainerBlacklist` | Replace: Excluded Trainers | Radical Cobblemon Trainers |
| `modIntegrations.rctmod.replace.trainerTypes` | Replace: Trainer Types | Radical Cobblemon Trainers |
| `modIntegrations.rctmod.replace.trainers` | Replace: Trainer Rules | Radical Cobblemon Trainers |
| `modIntegrations.rctmod.replace.typePresets` | Replace: Type Presets | Radical Cobblemon Trainers |
| `moveLifecycle.frustrationRemovalAllowed` | Allow Frustration Removal Now | Shadow Moves & TMs |
| `moveLifecycle.goMoves` | GO Frustration & Return | Shadow Moves & TMs |
| `moveLifecycle.retainShadowMovesUntilPurification` | Keep All Shadow Moves | Shadow Moves & TMs |
| `orreProgression.gaugeCapacityProfile` | Gauge Capacity Table | Heart Gauge & Purification Progress |
| `orreProgression.walkingAccounting` | Walking Progress Tracking | Heart Gauge & Purification Progress |
| `progressionEconomy.battleEvPolicy` | Battle EV Policy | Training, Stats & Friendship |
| `progressionEconomy.careTable` | Nature Care Table | Heart Gauge & Purification Progress |
| `progressionEconomy.experienceMultiplier` | Shadow EXP Multiplier | Training, Stats & Friendship |
| `progressionEconomy.experienceStartBelowPercent` | EXP Threshold (Gauge %) | Training, Stats & Friendship |
| `progressionEconomy.friendshipMultiplier` | Shadow Friendship Multiplier | Training, Stats & Friendship |
| `progressionEconomy.friendshipPolicy` | Shadow Friendship Policy | Training, Stats & Friendship |
| `progressionEconomy.friendshipStartBelowPercent` | Friendship Threshold (Gauge %) | Training, Stats & Friendship |
| `progressionEconomy.itemFriendshipStartBelowPercent` | Item Friendship Cutoff (%) | Training, Stats & Friendship |
| `progressionEconomy.otherEvPolicy` | Item and Sidemod EV Policy | Training, Stats & Friendship |
| `progressionEconomy.purificationFriendshipBonus` | Purification Friendship Bonus | Training, Stats & Friendship |
| `progressionEconomy.scentsClearModes` | Scents Calm Both Modes | Scent's, Relic Stone & Purification Chamber |
| `purificationChamber.stepRequirement` | Steps per Chamber Update | Scent's, Relic Stone & Purification Chamber |
| `relicStone.cooldownMinutes` | Relic Stone Cooldown (min) | Scent's, Relic Stone & Purification Chamber |
| `reverseMode.enabled` | Enable Reverse Mode | Hyper Mode, Reverse Mode & Call |
| `scent.cooldownSeconds` | Scent Cooldown (Seconds) | Scent's, Relic Stone & Purification Chamber |
| `scent.expandedSystemEnabled` | Use Expanded Scent Rules | Scent's, Relic Stone & Purification Chamber |
| `shadowAuraStyle` | Default Shadow Aura Style | Auras & the Aura Reader |
| `shadowBattleRules.hyperBehavior` | Hyper Mode Behavior Rules | Hyper Mode, Reverse Mode & Call |
| `shadowBattleRules.hyperItemRefusal` | Hyper Mode Item Refusal | Hyper Mode, Reverse Mode & Call |
| `shadowBattleRules.hyperShadowRushCrit` | Hyper Mode Shadow Rush Crits | Hyper Mode, Reverse Mode & Call |
| `shadowBattleRules.reverseEntry` | Reverse Mode Entry Rules | Hyper Mode, Reverse Mode & Call |
| `shadowBattleRules.reverseFallback` | XD Fallback Chances (%) | Hyper Mode, Reverse Mode & Call |
| `shadowBattleRules.reverseGaugeBands` | XD Gauge Thresholds (%) | Hyper Mode, Reverse Mode & Call |
| `shadowBattleRules.reverseItemRefusal` | Reverse Mode Item Refusal | Hyper Mode, Reverse Mode & Call |
| `shadowBattleRules.reverseSpeciesOverrides` | XD Species Chances (%) | Hyper Mode, Reverse Mode & Call |
| `shadowBattleRules.shadowRushVariant` | Shadow Rush Rules | Shadow Moves & TMs |
| `shadowBattleRules.unlimitedShadowPP` | Unlimited Shadow Move PP | Shadow Moves & TMs |
| `shadowGimmickRestrictions.shadowCanDynamax` | Allow Dynamax | Shadow Battle Mechanics |
| `shadowGimmickRestrictions.shadowCanMegaEvolve` | Allow Mega Evolution | Shadow Battle Mechanics |
| `shadowGimmickRestrictions.shadowCanTerastallize` | Allow Terastallization | Shadow Battle Mechanics |
| `shadowGimmickRestrictions.shadowCanUltraBurst` | Allow Ultra Burst | Shadow Battle Mechanics |
| `shadowGimmickRestrictions.shadowCanUseZMoves` | Allow Z-Moves | Shadow Battle Mechanics |
| `shadowMoves.onlyShadowRush` | Assign Only Shadow Rush | Shadow Moves & TMs |
| `shadowMoves.preferLostLoreShadowMoves` | Prefer Lost Lore Shadow Moves | Shadow Moves & TMs |
| `shadowMoves.replaceCount` | Moves Replaced on Conversion | Shadow Moves & TMs |
| `shadowMoves.superEffectiveEnabled` | Super Effective Shadow Moves | Shadow Moves & TMs |
| `shadowSpawn.blacklist` | Excluded Species or Tags | Wild Shadow Spawns |
| `shadowSpawn.chancePercent` | Base Shadow Chance (%) | Wild Shadow Spawns |
| `shadowStatChanges.catchRateExponent` | Catch Rate Exponent | Shadow Poké Balls & Catch Rates |
| `shadowStatChanges.catchRateMinMultiplier` | Minimum Catch Rate Multiplier | Shadow Poké Balls & Catch Rates |
| `shadowStatChanges.catchRateScaleEnabled` | Scale Catch Rate with Gauge | Shadow Poké Balls & Catch Rates |
| `shadowStatChanges.fixedPerfectIVs` | Fixed Perfect IVs | Training, Stats & Friendship |
| `shadowStatChanges.ivMode` | Perfect IV Assignment | Training, Stats & Friendship |
| `shadowStatChanges.maxPerfectIVs` | Maximum Perfect IVs | Training, Stats & Friendship |
| `snag.deferDeliveryUntilVictory` | Deliver Snags After Victory | Snagging & Snag Machines |
| `snag.snagging_pity.failBonusPerAttempt` | Bonus per Failed Attempt | Snagging & Snag Machines |
| `snag.snagging_pity.failStackingBonus` | Enable Failed Attempt Bonuses | Snagging & Snag Machines |
| `snag.snagging_pity.maxFailBonus` | Maximum Failed Attempt Bonus | Snagging & Snag Machines |
| `snag.toggle_cooldown_ticks` | Toggle Cooldown (Ticks) | Snagging & Snag Machines |
| `snagMachines.advanced.attemptTurnSpacing` | Advanced Turn Spacing | Snagging & Snag Machines |
| `snagMachines.advanced.catchMultiplier` | Advanced Catch Multiplier | Snagging & Snag Machines |
| `snagMachines.advanced.gaugeReductionPercent` | Advanced Gauge Drop (%) | Snagging & Snag Machines |
| `snagMachines.prototype.attemptTurnSpacing` | Prototype Turn Spacing | Snagging & Snag Machines |
| `snagMachines.prototype.catchMultiplier` | Prototype Catch Multiplier | Snagging & Snag Machines |
| `snagMachines.prototype.gaugeReductionPercent` | Prototype Gauge Drop (%) | Snagging & Snag Machines |
| `umbraBall.antumbraCatchMultiplier` | Antumbra: Ordinary Catch × | Shadow Poké Balls & Catch Rates |
| `umbraBall.antumbraHeartGaugeMaxBonus` | Antumbra: Max Gauge Bonus | Shadow Poké Balls & Catch Rates |
| `umbraBall.antumbraShadowCatchMultiplier` | Antumbra: Shadow Catch × | Shadow Poké Balls & Catch Rates |
| `umbraBall.antumbraShadowConversionChance` | Antumbra: Conversion Chance | Shadow Poké Balls & Catch Rates |
| `umbraBall.catchMultiplier` | Penumbra: Ordinary Catch × | Shadow Poké Balls & Catch Rates |
| `umbraBall.heartGaugeMaxBonus` | Penumbra: Max Gauge Bonus | Shadow Poké Balls & Catch Rates |
| `umbraBall.shadowCatchMultiplier` | Penumbra: Shadow Catch × | Shadow Poké Balls & Catch Rates |
| `umbraBall.shadowConversionChance` | Penumbra: Conversion Chance | Shadow Poké Balls & Catch Rates |
| `umbraBall.umbraCatchMultiplier` | Umbra: Ordinary Catch × | Shadow Poké Balls & Catch Rates |
| `umbraBall.umbraHeartGaugeMaxBonus` | Umbra: Max Gauge Bonus | Shadow Poké Balls & Catch Rates |
| `umbraBall.umbraShadowCatchMultiplier` | Umbra: Shadow Catch × | Shadow Poké Balls & Catch Rates |
| `umbraBall.umbraShadowConversionChance` | Umbra: Conversion Chance | Shadow Poké Balls & Catch Rates |

## World

**40 settings** in `server.toml`.

| TOML key | In-game setting | In-game topic |
| --- | --- | --- |
| `moonwound.casingExcavationTarget` | Casing Blocks to Mine | Moonwound Excavation |
| `moonwound.casingWaveOpponentsPerMember` | Casing Opponents per Player | Moonwound Waves |
| `moonwound.excavationPaceSeconds` | Bonus Time per Layer (s) | Moonwound Excavation |
| `moonwound.lobbyIdleTimeoutSeconds` | Lobby Idle Timeout (s) | Moonwound Lobbies |
| `moonwound.mantleExcavationTarget` | Mantle Blocks to Mine | Moonwound Excavation |
| `moonwound.mantleWaveOpponentsPerMember` | Mantle Opponents per Player | Moonwound Waves |
| `moonwound.missingMemberGraceSeconds` | Absent Member Grace Period (s) | Moonwound Lobbies |
| `moonwound.newEventsEnabled` | Allow New Moonwound Lobbies | Moonwound Lobbies |
| `moonwound.raidBossLevel` | Resonant Raid Boss Level | Moonwound Finales |
| `moonwound.resonantAlphaLevel` | Resonant Fallback Alpha Level | Moonwound Finales |
| `moonwound.resonantWaveLevel` | Resonant Site Wave Level | Moonwound Waves |
| `moonwound.shellExcavationTarget` | Shell Blocks to Mine | Moonwound Excavation |
| `moonwound.shellWaveOpponentsPerMember` | Shell Opponents per Player | Moonwound Waves |
| `moonwound.strongAlphaLevel` | Strong Site Alpha Level | Moonwound Finales |
| `moonwound.strongWaveLevel` | Strong Site Wave Level | Moonwound Waves |
| `moonwound.wavePaceSecondsPerOpponent` | Bonus Time per Opponent (s) | Moonwound Waves |
| `worldAlteration.craterCastSource` | Crater Event Cast Source | Umbrafall Sites |
| `worldAlteration.craterHowlScentReward` | Howl Joy Scents | Umbrafall Sites |
| `worldAlteration.craterHowlWeight` | Answering the Howl Weight | Umbrafall Sites |
| `worldAlteration.craterOutbreakDustReward` | Outbreak Shadow Dust | Umbrafall Sites |
| `worldAlteration.craterOutbreakPackSize` | Outbreak Pack Size | Umbrafall Sites |
| `worldAlteration.craterOutbreakScatterDistance` | Outbreak Scatter Distance | Umbrafall Sites |
| `worldAlteration.craterOutbreakWeight` | The Outbreak Weight | Umbrafall Sites |
| `worldAlteration.craterRescueAttackers` | Rescue Attackers | Umbrafall Sites |
| `worldAlteration.craterRescueChance` | Crater Field Event Chance | Umbrafall Sites |
| `worldAlteration.craterRescueInterventionSeconds` | Time to Intervene (s) | Umbrafall Sites |
| `worldAlteration.craterRescueWeight` | Cornered at the Crater Weight | Umbrafall Sites |
| `worldAlteration.meteoroidBiomeBlacklist` | Excluded Site Biomes | Umbrafall Sites |
| `worldAlteration.meteoroidBiomeWhitelist` | Allowed Site Biomes | Umbrafall Sites |
| `worldAlteration.meteoroidSeparation` | Min. Site Separation (chunks) | Umbrafall Sites |
| `worldAlteration.meteoroidShadowSpawnChanceMultiplier` | Shadow Chance Near Cores (×) | Umbrafall Sites |
| `worldAlteration.meteoroidSpacing` | Site Spacing (chunks) | Umbrafall Sites |
| `worldAlteration.meteoroidWorldGenEnabled` | Generate Natural Sites | Umbrafall Sites |
| `worldAlteration.umbrafallSignalAllowedTiers` | Allowed Signal Tiers | Shadow Signal Data |
| `worldAlteration.umbrafallSignalLifetimeSeconds` | Guidance Duration (s) | Shadow Signal Data |
| `worldAlteration.umbrafallSignalLocateMaxDistance` | Max. Search Distance (blocks) | Shadow Signal Data |
| `worldAlteration.umbrafallSignalLocateMinDistance` | Min. Search Distance (blocks) | Shadow Signal Data |
| `worldAlteration.umbrafallSignalMode` | Site Search Mode | Shadow Signal Data |
| `worldAlteration.umbrafallSignalsEnabled` | Enable Signal Searches | Shadow Signal Data |
| `worldAlteration.umbrafallWorkPerTick` | Search and Placement Work per Tick | Shadow Signal Data |
