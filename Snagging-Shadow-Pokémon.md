### Snagging Pokémon from NPCs

In ShadowedHearts, the "Snagging" system allows trainers to capture Shadow Pokémon that are currently owned by NPCs. This is the primary method for obtaining Shadow Pokémon that do not appear naturally in the wild.

---

### The Snag Machine

To capture a Pokémon from another trainer, you must be equipped with a **Snag Machine**. This specialized device modifies the functionality of standard Poké Balls, allowing them to bypass the typical "uncatchable" status of NPC-owned Pokémon.

#### 1. Obtaining and Equipping
*   **Snag Machine Prototype:** The entry-level device for beginners.
*   **Advanced Snag Machine:** A more powerful version with higher energy capacity.
*   **Equipping:** Snag Machines are typically equipped in the "Hand" accessory slot (or equipped in the offhand slot) to be functional during battle.

#### 2. Energy Mechanics
The Snag Machine runs on internal energy. 
*   **Usage Cost:** Every attempt to throw a ball at an NPC's Pokémon consumes energy (default: 10 energy per attempt).
*   **Recharging:** The machine recharges automatically upon winning battles. The amount of energy gained scales with the difficulty of the defeated opponents (average level and number of NPCs).
*   **Capacity:** Different tiers of Snag Machines have different maximum energy capacities.

---

### How to Snag in Battle

Snagging only works in **Trainer Battles** (PvN) and specifically against Pokémon that have been identified as Shadow Pokémon.

#### 1. The Snag Button
When you are in a trainer battle and the opponent sends out an eligible Shadow Pokémon, a **Snag Button** (typically represented by a snag arm icon) will appear in the battle interface if you have a Snag Machine equipped.

#### 2. Arming the Machine
*   **Activation:** Click the Snag Button to "Arm" the Snag Machine for the current turn.
*   **Consumption:** Arming the machine consumes the required energy immediately.
*   **One-Turn Effect:** The machine stays armed only for the current turn. If you do not throw a Poké Ball during that turn, the armed state is lost (and energy is not refunded).

#### 3. Throwing the Ball
Once armed, select any Poké Ball from your hotbar and throw it at the target Shadow Pokémon. The ball will function as if the Pokémon were wild, using increased difficulty capture rate calculations.
*   **Success:** If successful, the Pokémon is captured and added to your party or PC. It will retain its Shadow state and moves.
*   **Failure:** If the Pokémon breaks out, you will need to re-arm the Snag Machine (consuming more energy) on a subsequent turn to try again.

---

### Restrictions and Limitations

*   **Trainer Battles Only:** You cannot use the Snag Machine in PvP battles against other players.
*   **Shadow Only:** Only Shadow Pokémon (injected via the [NPC Shadow Pokémon Injection](NPC-Shadow-Pokémon-Injection) system) can be snagged. Normal Pokémon owned by NPCs remain uncatchable.
*   **Energy Gate:** If your Snag Machine is out of energy, the Snag Button will not be available.
*   **Cooldown:** There is a short internal cooldown (default: 1 second/20 ticks) between toggling the armed state to prevent accidental double-spending of energy.

---

### After the Snag

Once a Pokémon is successfully snagged from an NPC:
*   **Original Trainer:** It is marked with a mysterious `?????` original trainer to reflect its history of corruption and "rescue."
*   **Features:** It follows all standard [Shadow Pokémon features and restrictions](Shadow-Pokémon), including the Heart Gauge and Shadow Moves.