Use these commands to give a trainer a Shadow Pokémon in its next battle. You need **operator permission level 2 or higher**. To browse loaded trainers, find an entity UUID, or inspect inherited settings in game, open the [Trainer and NPC Editor](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Trainer-and-NPC-Editor).

## Convert one existing team member

Stand beside the Cobblemon NPC you want to change. The selector below picks the nearest loaded native Cobblemon NPC each time you run a command. If trainers are standing together, replace the selector with the intended trainer’s entity UUID.

```text
/sh npc inspect @e[type=cobblemon:npc,sort=nearest,limit=1]
/sh npc set @e[type=cobblemon:npc,sort=nearest,limit=1] enabled true
/sh npc set @e[type=cobblemon:npc,sort=nearest,limit=1] mode convert
/sh npc set @e[type=cobblemon:npc,sort=nearest,limit=1] count 1
/sh npc set @e[type=cobblemon:npc,sort=nearest,limit=1] chance 100
/sh npc validate @e[type=cobblemon:npc,sort=nearest,limit=1]
```

Start a new battle with that trainer. With a valid setup and at least one eligible non-Shadow team member, one randomly chosen member enters as Shadow and keeps its species and level. The count is a maximum from **0 to 6**. In `convert` mode, the game rolls the percentage for each eligible member until it reaches that maximum or runs out of candidates. [Snagging Shadow Pokémon](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Snagging-Shadow-Pok%C3%A9mon)

## Add a Pokémon from a weighted pool

In the examples below, replace `<UUID>` with the trainer’s entity UUID. Create a pool with a level 28 Gligar and a level 29 Sneasel, then assign it to a trainer with a free team slot.

```text
/sh shadowpool define mymap:field_team gligar level=28|2, sneasel level=29
/sh npc set <UUID> enabled true
/sh npc set <UUID> mode append
/sh npc set <UUID> count 1
/sh npc set <UUID> pool mymap:field_team
/sh npc inspect <UUID>
```

The `|2` gives Gligar twice Sneasel’s selection weight when both are eligible. An entry without a weight uses **1**. An entry without a level uses the trainer’s level setting. For a full six-member team, use `mode replace` to put a candidate in an existing non-Shadow slot. The `chance` setting applies only to `convert`.

## Apply a reusable trainer preset

The bundled Team Rocket preset replaces up to one eligible team member using its own pool. To try it as written, choose a trainer whose **Behavior** and **Pool** still show **Inherited** in the editor.

```text
/sh npc preset list
/sh npc preset show shadowedhearts:team_rocket
/sh npc preset apply <UUID> shadowedhearts:team_rocket
/sh npc inspect <UUID>
```

Applying a preset adds a reference. A value set directly on the NPC takes precedence for that field. For example, the trainer from the pool example keeps its explicit `append` mode and `mymap:field_team` pool until you return those fields to **Inherited**.

## Ship a pool and preset in a datapack

Place these two files inside an enabled datapack. They give you a reusable `mymap:field_scout` preset that adds one Pokémon from `mymap:scouts`.

**Pool** · `data/mymap/shadow_pools/scouts.json`

```json
{
  "entries": [
    { "pokemon": "gligar level=28", "weight": 2 },
    { "pokemon": "sneasel level=29", "weight": 1 }
  ]
}
```

**Preset** · `data/mymap/shadow_presets/field_scout.json`

```json
{
  "aspects": [
    "sh_shadow_party",
    "sh_shadow_mode_append",
    "sh_shadow_n1",
    "sh_pool/mymap:scouts"
  ]
}
```

Run `/reload` and wait for it to finish. On a trainer with a free slot and inherited settings, apply the preset and validate it before starting a new battle.

```text
/sh shadowpool show mymap:scouts
/sh npc preset show mymap:field_scout
/sh npc preset apply <UUID> mymap:field_scout
/sh npc validate <UUID>
```

If the game shows different values from your datapack, check for a definition with the same ID under `config/shadowedhearts/shadow_pools/<namespace>/` or `config/shadowedhearts/presets/<namespace>/`. The instance definition takes precedence. For rules that target an entire trainer type, see [Radical Cobblemon Trainers integration](https://github.com/JayemCeekay/Cobblemon-Shadowed-Hearts/wiki/Radical-Cobblemon-Trainers-Integration).
