On **NeoForge**, open **Mods → Shadowed Hearts → Config → Client settings**. On **Fabric** with Mod Menu installed, open **Mods**, select **Shadowed Hearts**, then open **Config → Client settings**. You can change these preferences from the title screen or edit `config/shadowedhearts/client.toml`. They apply to your own game. [Find a setting by its in-game name](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Settings-Index#client)

To enlarge the Heart Gauge in the Aura Reader without making the compass wider, increase **Scanner Reticle Scale**. In the file, that setting is `reticleScale` inside `[auraReaderHud]`. For example, change the existing entry to:

```toml
[auraReaderHud]
reticleScale = 1.25
```

The tables give the **2.0.0-alpha** default and accepted values for all 47 client settings. A dot separates the TOML section from the key. The two keys without dots belong at the top of the file. Numeric ranges include both endpoints.

## Accessibility

Choose an **Effects Preset** to change several effects at once. Leave an effect on `INHERIT` to follow the preset, or set it to `FULL`, `REDUCED`, or `OFF` individually.

| TOML key | Default | Accepted values | What it changes |
| --- | --- | --- | --- |
| `accessibility.preset` | `"DEFAULT"` | `DEFAULT`, `REDUCED_MOTION`, `REDUCED_FLASHES`, `MINIMAL` | `DEFAULT` uses full effects. `REDUCED_MOTION` hides aura and ambient details and reduces the other families. `REDUCED_FLASHES` reduces all five. `MINIMAL` keeps the portal as a stationary landmark and switches the other four off. |
| `accessibility.scanPulse` | `"INHERIT"` | `INHERIT`, `FULL`, `REDUCED`, `OFF` | `FULL` draws the outgoing world wave. `REDUCED` and `OFF` leave the HUD and sound cue available. All three use the same detection radius and contacts. |
| `accessibility.darkBall` | `"INHERIT"` | `INHERIT`, `FULL`, `REDUCED`, `OFF` | `FULL` plays the custom Dark Ball capture. `REDUCED` and `OFF` use the native capture beam and model. The client selects the presentation when each capture starts. |
| `accessibility.moonwound` | `"INHERIT"` | `INHERIT`, `FULL`, `REDUCED`, `OFF` | `FULL` animates the portal and surface miasma. `REDUCED` keeps a stationary portal without miasma. `OFF` hides the portal effects. Objective updates and the party encounter continue. |
| `accessibility.aura` | `"INHERIT"` | `INHERIT`, `FULL`, `REDUCED`, `OFF` | `REDUCED` draws a less dense Shadow aura. `OFF` hides world and menu auras. Turn on **Enable Shadow Auras** to see auras in the world or in menu previews. The server can also require an Aura Reader to see auras in the world. |
| `accessibility.ambient` | `"INHERIT"` | `INHERIT`, `FULL`, `REDUCED`, `OFF` | Controls details such as ball trails, motes and core animation. `REDUCED` draws fewer particles and uses the core’s static block texture. `OFF` hides the optional details. |

For example, to keep the stationary portal but restore a moving scan wave, select `MINIMAL` and set `accessibility.scanPulse` to `FULL`. `REDUCED_MOTION`, `REDUCED_FLASHES`, and `MINIMAL` reduce Reader and snag motion, clear HUD static, and turn off snag bloom, lens flare, dissolve, and shake effects. `REDUCED_MOTION` and `REDUCED_FLASHES` use a quarter of the configured absorption sparks. `MINIMAL` turns those sparks off.

## Shadow auras

These preferences apply to both the world and menu previews. The server and any per-Pokémon appearance selection determine which of the three styles a Pokémon uses.

| TOML key | Default | Accepted values | What it changes |
| --- | --- | --- | --- |
| `enableShadowAura` | `true` | `true`, `false` | Master visibility switch for Shadow aura visuals on this client. Turn it off to hide the aura while retaining Shadow status and battle mechanics. |
| `shadowAura.renderingQuality` | `"QUALITY"` | `QUALITY`, `PERFORMANCE` | `QUALITY` draws the full aura. `PERFORMANCE` reduces rendering work for all three styles. Each style keeps its chosen pixel size. |
| `shadowAura.signaturePixelation` | `"PIXELATED"` | `SMOOTH`, `PIXELATED`, `CHUNKY` | Appearance of the Signature aura. `SMOOTH` removes its grid, `PIXELATED` uses the standard grid and `CHUNKY` uses larger texels. |
| `shadowAura.colosseumPixelation` | `"SMOOTH"` | `SMOOTH`, `PIXELATED`, `CHUNKY` | Appearance of the Colosseum aura. `SMOOTH` gives it a continuous edge. Choose `PIXELATED` or `CHUNKY` for a progressively coarser grid. |
| `shadowAura.xdPixelation` | `"SMOOTH"` | `SMOOTH`, `PIXELATED`, `CHUNKY` | Appearance of the XD aura. `SMOOTH` gives it a continuous edge. `PIXELATED` and `CHUNKY` apply progressively larger pixels. |

## Aura Reader visor and HUD

The compass rail handles navigation. The center reticle and connected information frames handle scanning. To make a target’s gauge easier to read without enlarging the compass, start with `reticleScale`. Layout measurements in GUI pixels use Minecraft’s current GUI scale.

| TOML key | Default | Accepted values | What it changes |
| --- | --- | --- | --- |
| `auraReaderYOffset` | `-0.15` | Number -10.0 to 10.0 | Moves the worn visor vertically on the character model, including its compatible accessory rendering. Adjust this for model fit. The HUD has its own position controls. |
| `auraReaderHud.hudScale` | `1.0` | Number 0.5 to 2.0 | Scales navigation HUD elements. An objective box displayed during a Moonwound also uses this preference within its own readable layout limits. |
| `auraReaderHud.compassWidth` | `0.42` | Number 0.25 to 0.85 | Requests a fraction of the scaled screen width for the compass. At `0.42` it requests 42%. Available space can limit the final width. |
| `auraReaderHud.topInset` | `16` | Integer -64 to 224 | Sets the compass group’s inset from the top in scaled GUI pixels. Increase it to move the compass down. All values at or below zero place it at the upper edge. |
| `auraReaderHud.compassVisibleArc` | `90` | Integer 45 to 180 | Horizontal angle shown across the rail, in degrees. A wider arc shows more bearings at once. A narrower arc spreads close bearings farther apart. |
| `auraReaderHud.reticleScale` | `1.0` | Number 0.5 to 1.75 | Scales the central scanner and its attached information frames together. At `1.0` the outer ring uses the native Pokédex scanner’s 116 GUI pixels before layout fitting. |
| `auraReaderHud.hudOpacity` | `0.9` | Number 0.2 to 1.0 | Opacity of Reader frames, text and markers. `1.0` is fully opaque. This also sets the opacity of the Moonwound objective box. |
| `auraReaderHud.clusterMarkers` | `true` | `true`, `false` | Groups low-priority markers that appear close together on the compass rail. Turn it off to see more individual contact markers in a crowded area. |
| `auraReaderHud.bottomSafeMargin` | `104` | Integer 48 to 180 | Reserves space at the bottom for scanner panels and connector lines. Increase the margin to clear a raised hotbar or other lower overlay. The feedback card fits independently above the reticle. |
| `auraReaderHud.partyOverlayMargin` | `12` | Integer 0 to 96 | Adds clearance around the Cobblemon party display in scaled GUI pixels. Increase it if a scanner panel overlaps the party. |
| `auraReaderHud.rightOverlayMargin` | `8` | Integer 0 to 160 | Reserves space at each end of the centered compass rail. Increase it if a wide compass overlaps a minimap or status icons. |
| `auraReaderHud.reducedMotion` | `false` | `true`, `false` | Reduces reticle movement, flashing and animated interference while keeping state cues. Selecting a reduced accessibility preset also enables this behavior. |
| `auraReaderHud.staticIntensity` | `1.0` | Number 0.0 to 1.0 | Controls the strength of interference and static. `0` clears static and `1` uses full strength. A reduced accessibility preset sets the effective intensity to zero. |

## Moonwound objectives and portal

You can follow the objectives for a nearby Moonwound you have joined even without wearing an Aura Reader. Choose where to read those updates below. The portal has its own appearance setting.

| TOML key | Default | Accepted values | What it changes |
| --- | --- | --- | --- |
| `moonwoundObjective.display` | `"HUD"` | `HUD`, `CHAT`, `OFF` | `HUD` shows the objective box. `CHAT` sends progress and phase changes to chat. `OFF` hides these objective updates. Party admission, reward and error messages remain available. |
| `moonwoundObjective.placement` | `"AUTO"` | `AUTO`, `TOP_RIGHT`, `TOP_LEFT`, `BOTTOM_RIGHT`, `BOTTOM_LEFT`, `TOP_CENTER` | Preferred anchor for the HUD box. `AUTO` prefers the right side below notifications. The layout can shift the box to avoid other HUD elements and keep it on screen. |
| `moonwoundObjective.offsetX` | `0` | Integer -2048 to 2048 | Horizontal offset in scaled GUI pixels from the selected anchor. Positive moves right and negative moves left. Applies when the display is `HUD`. |
| `moonwoundObjective.offsetY` | `0` | Integer -2048 to 2048 | Vertical offset in scaled GUI pixels from the selected anchor. Positive moves down and negative moves up. Applies when the display is `HUD`. |
| `moonwoundPortal.style` | `"PIXELATED"` | `SMOOTH`, `PIXELATED`, `CHUNKY` | `SMOOTH` shows the full smooth effect. `PIXELATED` gives the portal, falling stream and surface miasma a pixel grid. `CHUNKY` uses larger pixels. The accessibility family can still reduce or hide these effects. |

## Snag and Dark Ball effects

These settings change how captures appear on your screen. Catch odds and Snag Machine turn spacing come from the server.

| TOML key | Default | Accepted values | What it changes |
| --- | --- | --- | --- |
| `snagVfx.snagParticleMultiplier` | `1.0` | Number 0.0 to 3.0 | Controls sparks while the Pokémon is drawn into the ball. Use `0` to remove those sparks or `2` to double them before the accessibility preset applies. **Ball Shake Effects** controls sparks after the ball closes. |
| `snagVfx.snagBloomEnabled` | `true` | `true`, `false` | Enables the extra glow pass around a snag capture. Disabling it removes that pass while keeping the rest of the capture visible. |
| `snagVfx.snagBloomIntensity` | `0.8` | Number 0.0 to 2.0 | Strength of the glow when bloom is active. Set it lower for a subtler effect or use `0` for no bloom contribution. |
| `snagVfx.snagLensFlareEnabled` | `true` | `true`, `false` | Displays the lens flare where the capture beam converges, when the accessibility preset allows flashes. |
| `snagVfx.snagDissolveEnabled` | `true` | `true`, `false` | Displays the dissolve effect on the Pokémon during snag absorption, when the accessibility preset allows it. |
| `snagVfx.snagShakeVfxEnabled` | `true` | `true`, `false` | Shows the extra shake-stage effects, including seam glow, ground pulses and sparks. Turn it off for a quieter shake phase. |
| `snagVfx.snagReducedMotion` | `false` | `true`, `false` | Dampens moving glare, transient pulses and flashes during snag captures. Reduced accessibility presets turn this on automatically. |
| `darkBallVfx.quality` | `"MEDIUM"` | `LOW`, `MEDIUM`, `HIGH` | Sets the rendering budget for the custom Dark Ball capture. `LOW` reduces internal resolution, `MEDIUM` adapts part of the effect for large screen coverage and `HIGH` keeps greater detail. Applies when the Dark Ball accessibility family uses its full effect. |

## Sound volumes

Each value multiplies a specific sound. Use `0` to mute that sound or `1` for its normal level. Minecraft’s master and sound-category sliders also apply.

| TOML key | Default | Accepted values | What it changes |
| --- | --- | --- | --- |
| `sounds.shadowAuraInitialBurstVolume` | `3.0` | Number 0.0 to 10.0 | Volume of the burst heard nearby when a new wild spawn turns Shadow. The default is three times the base volume. |
| `sounds.shadowAuraLoopVolume` | `1.0` | Number 0.0 to 10.0 | Volume of the continuing Shadow aura sound near a Pokémon. Lower this independently of the initial burst. |
| `sounds.auraScannerBeepVolume` | `1.0` | Number 0.0 to 10.0 | Volume of the Aura Reader’s scan beep. Muting it leaves visual scan feedback available. |
| `sounds.relicShrineLoopVolume` | `1.0` | Number 0.0 to 10.0 | Volume of the looping ambience near a Relic Stone. Minecraft’s Blocks slider also controls it. |
| `sounds.moonwoundAmbientLoopVolume` | `1.0` | Number 0.0 to 10.0 | Volume of the continuing ambience at an active Moonwound. Minecraft’s Ambient/Environment slider also applies. |
| `sounds.moonwoundOpeningVolume` | `1.0` | Number 0.0 to 10.0 | Volume of the cue as a Moonwound opens. Adjust it separately from the continuing loop. Minecraft’s Ambient/Environment slider also applies. |
| `sounds.voidShadowTransformVolume` | `1.0` | Number 0.0 to 10.0 | Volume of the positional transformation cue when a Void Shadow takes form. Minecraft’s Friendly Creatures slider also applies. |
| `sounds.shadowSignalSearchVolume` | `1.0` | Number 0.0 to 10.0 | Volume of the search loop while you hold matching Shadow Signal Data in either hand. The loop continues while the site is being prepared after the data is consumed. Minecraft’s Players slider also applies. |
| `sounds.auraReaderEquipVolume` | `1.0` | Number 0.0 to 10.0 | Volume of the visor activation cue, including automatic activation in a battle. |
| `sounds.auraReaderUnequipVolume` | `1.0` | Number 0.0 to 10.0 | Volume of the visor deactivation cue, including when automatic battle activation ends. |
