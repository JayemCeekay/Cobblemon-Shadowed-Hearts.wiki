### Scents and the Expanded Scent System

In ShadowedHearts, **Scents** are consumable items used to open a Shadow Pokémon's heart. While traditional scents provide a steady reduction to the Heart Gauge, the **Expanded Scent System** introduces a more complex web of nature affinities and scent categories, allowing trainers to optimize the purification process.

---

### Basic Scent Mechanics

Scents are used by interacting (right-clicking) with a Shadow Pokémon in the world while holding the scent item.

*   **Heart Gauge Reduction:** Using a scent directly reduces the Pokémon's Heart Gauge meter.
*   **Cooldown:** There is a configurable cooldown (default: 5 minutes / 300 seconds) between scent applications on the same Pokémon. This prevents spamming scents to instantly purify a Pokémon.
*   **Consumption:** Each use consumes one scent item from the stack.

---

### Scent Categories and Tiers

The expanded system categorizes scents into five distinct types, each available in three tiers of potency (Multiplier 1, 2, and 3).

| Category | Tier 1 | Tier 2 | Tier 3 |
| :--- | :--- | :--- | :--- |
| **Soothing** | `Joy Scent` | `Tranquil Scent` | `Meadow Scent` |
| **Stimulating** | `Spark Scent` | `Excite Scent` | `Focus Scent` |
| **Affectionate** | `Familiar Scent` | `Comfort Scent` | `Hearth Scent` |
| **Clarifying** | `Insight Scent` | `Lucid Scent` | `Vivid Scent` |
| **Resolute** | `Grounding Scent` | `Steady Scent` | `Resolve Scent` |

---

### Nature Affinities

The Expanded Scent System relies on **Nature Affinities**. Every Pokémon nature has a preference for certain scent types, which modifies the effectiveness of the scent.

#### Affinity Multipliers
The effectiveness of a scent is calculated by: `Base Reduction * Scent Tier Multiplier * Affinity Multiplier`.

*   **Strong Like (1.5x):** The Pokémon's primary preferred scent type.
*   **Like (1.25x):** A scent type that resonates well with the nature.
*   **Neutral (1.0x):** Standard effectiveness.
*   **Dislike (0.75x):** The Pokémon is less receptive to this scent.
*   **Strong Dislike (0.5x):** The scent is highly ineffective for this nature.

#### Nature-to-Type Mapping (Primary Preference)
Each of the 25 Pokémon natures is assigned a primary preferred scent type:

*   **Soothing:** Calm, Gentle, Relaxed, Bashful, Timid
*   **Stimulating:** Hasty, Jolly, Naive, Lax, Rash
*   **Affectionate:** Lonely, Docile, Hardy, Quirky, Careful
*   **Clarifying:** Modest, Mild, Quiet, Serious, Sassy
*   **Resolute:** Brave, Adamant, Impish, Naughty, Bold

---

### Configuration (`common.toml`)

The scent system can be adjusted in the `[scent]` section of the `common.toml` file:

*   **`cooldownSeconds`**: Sets the time in seconds between scent uses (Default: `300`).
*   **`expandedSystemEnabled`**: Toggles the nature-based affinity system. If disabled, all scents fall back to a nature-based baseline similar to Pokémon XD (Default: `true`).

---

### Summary of Effects
When a scent is used, the game provides visual feedback in the action bar:
*   **Preferred Scent:** A green message confirms the Pokémon liked the scent (Strong Like or Like).
*   **Disliked Scent:** A red message indicates the Pokémon was not fond of the scent (Dislike or Strong Dislike).
*   **Cooldown Active:** A message informs the trainer of the remaining time before another scent can be used.

### Scent Crafting and Recipes

In ShadowedHearts, Scents are essential tools for opening the hearts of Shadow Pokémon. These items are crafted using the **Cooking Pot** (a Cobblemon feature), combining natural ingredients with a glass bottle to create specialized aromatic blends.

---

### Crafting Process

To craft a scent, you must use a **Cooking Pot**. The recipes are shapeless, meaning you simply need to provide the correct ingredients to the pot. Each successful craft yields one Scent item.

#### General Recipe Components:
*   **Base:** A `Glass Bottle` is required for all scent recipes.
*   **Aromatic Ingredient:** Usually a flower or plant that defines the scent's category.
*   **Sweetener/Stabilizer:** Many recipes use `Sugar` or `Honey`, though some advanced scents use more specialized materials.

---

### Scent Recipes

Scents are divided into categories, each with three tiers of potency. All recipes below are for the **Cooking Pot**.

| Category | Scent | Ingredients |
| :--- | :--- | :--- |
| **Soothing** | `Joy Scent` | `Pink Petals`, `Sweet Berries`, `Sugar`, `Glass Bottle` |
| | `Tranquil Scent` | `Blue Orchid`, `Wheat`, `Sugar`, `Glass Bottle` |
| | `Meadow Scent` | `Oxeye Daisy`, `Fern`, `Wheat Seeds`, `Glass Bottle` |
| **Stimulating** | `Spark Scent` | `Sunflower`, `Cocoa Beans`, `Sugar`, `Glass Bottle` |
| | `Excite Scent` | `Glow Berries`, `Amethyst Shard`, `Sugar`, `Glass Bottle` |
| | `Focus Scent` | `Torchflower`, `Paper`, `Sugar`, `Glass Bottle` |
| **Affectionate** | `Familiar Scent` | `Peony`, `String`, `Sweet Berries`, `Glass Bottle` |
| | `Comfort Scent` | `Rose Bush`, `Bread`, `Sugar`, `Glass Bottle` |
| | `Hearth Scent` | `Lily of the Valley`, `Honeycomb`, `Coal`, `Glass Bottle` |
| **Clarifying** | `Insight Scent` | `Allium`, `Paper`, `Sugar`, `Glass Bottle` |
| | `Lucid Scent` | `Cornflower`, `Lapis Lazuli`, `Sugar`, `Glass Bottle` |
| | `Vivid Scent` | `Phantom Membrane`, `Glow Ink Sac`, `Paper`, `Glass Bottle` |
| **Resolute** | `Grounding Scent` | `Fern`, `Moss Carpet`, `Clay Ball`, `Glass Bottle` |
| | `Steady Scent` | `Flint`, `Gravel`, `Cobblestone`, `Glass Bottle` |
| | `Resolve Scent` | `Mangrove Roots`, `Mud`, `Wheat`, `Glass Bottle` |

---

### Cauldron Recipes (Legacy/Standard System)

When the **Expanded Scent System** is disabled in the `common.toml` configuration, the mod simplifies the scent variety to the three original tiers (Joy, Excite, and Vivid). In this mode, scents are obtained by interacting with a **Water Cauldron** using a specific ingredient.

Each interaction consumes **one level of water** from the cauldron and produces one scent.

| Scent | Ingredient | Method |
| :--- | :--- | :--- |
| `Joy Scent` | `Pink Petals` | Right-click on Water Cauldron |
| `Excite Scent` | `Glow Berries` | Right-click on Water Cauldron |
| `Vivid Scent` | `Phantom Membrane` | Right-click on Water Cauldron |

---

### Tips for Efficient Crafting
*   **Automation:** Since many recipes share common ingredients like Sugar and Glass Bottles, keeping a stock of these near your Cooking Pot is recommended.
*   **Ingredient Gathering:** Flowers are the primary bottleneck for scent production. Consider establishing a flower forest or using bone meal on grass in specific biomes to gather the required flora for your Pokémon's preferred scents.
*   **Nature Matching:** Before crafting large quantities, check your Pokémon's [Nature Affinity](Scents-and-the-Expanded-Scent-System#nature-affinities) to ensure you are crafting the most effective scent for its personality.