# Difficulty and configuration

The alpha has seven presets and a Custom multiplier. Estimated hours in the original design are balancing targets. Progress uses earned FXP thresholds.

| Preset | Threshold multiplier |
| --- | ---: |
| Peaceful | 0.25× |
| Casual | 0.5× |
| Normal | 1× |
| Hard | 2× |
| Extreme | 4× |
| Nightmare | 8× |
| Legendary | 16× |
| Custom | `customMultiplier` |

Frontier difficulty controls FXP thresholds independently of Minecraft's combat difficulty. Changing a preset preserves the highest unlocked milestone.

When creating a singleplayer world, choose Casual Player to set difficulty in the game or Modpack Developer to import and export presets. [World setup guide](World-setup)

From alpha.74, enabled datapacks can add named difficulties to the selector. Frontier saves those definitions with the world at activation. [Difficulty preset datapacks](Difficulty-preset-datapacks)

Start with the complete [bundled preset](https://github.com/GWSheridan/Frontier-Unbound/blob/main/common/src/main/resources/data/frontierunbound/default-settings.json). Save it as `config/frontierunbound.json` and edit the fields for your next world. Use `/frontier admin validate` to check the proposed file. At activation, the server saves a copy with that world's progression.

The alpha.69 source build lets a datapack supply the milestone list saved at activation. The preset's difficulty, territory limits, expansion mode, and other settings still apply. [Campaign datapacks](Campaign-datapacks)

In the alpha.67 source build, `prestige.enabled` controls access to Prestige and defaults to `true`. The new `prestige.eternalPioneerXp` setting defaults to `100000` cumulative personal FXP after the final stage. The Prestige guide lists the settings and defaults for all seven ranks. [Frontier Prestige](Prestige#configure-a-world)

Set `difficultyLock` to `UNLOCKED` for administrator changes, `SOFT` to require the command's `confirm` argument, or `PERMANENT` to prevent in-game difficulty changes. Review a permanent lock before activation. Preset-specific advancement mastery requires the same built-in Frontier difficulty from activation through first completion. Confirming a difficulty change before then removes mastery eligibility. Eligible permanent-lock saves from earlier versions can earn mastery through their saved lock. [Difficulty mastery](Advancements#difficulty-mastery)

Choose **Custom** or a datapack difficulty with a **Permanent** lock and reach the final Frontier stage to earn the shared **A World of Your Own** advancement.

Set `expansionMode` to `CLASSIC`, `DIRECTIONAL`, or `CHUNK` before creating or activating a world. Older presets default to Classic. Classic uses `animationTicks` for automatic growth. Directional applies each confirmed extension immediately and uses `maximumWidth` to cap the total growth across both axes. Chunk Unlocks uses a one-column start and the settings below. Each active world's mode and rules are saved with its progression. [Directional expansion](Directional-expansion)

| Setting in `chunkRules` | Default | Effect |
| --- | --- | --- |
| `bootstrapCost` | `2` | Spendable FXP to open the full starting chunk. |
| `cost` | `6` | Spendable FXP per neighbouring chunk. |
| `maxChunks` | `1024` | Total chunks, including the starting chunk. Accepts values from 1 to 4096. |
| `adjacency` | `EDGE` | Require a shared edge. `EDGE_OR_CORNER` also allows a shared corner. |

Both prices are positive whole numbers. Difficulty adjusts world stage thresholds. Neighbouring chunks use `chunkRules.cost` as the base price before world upgrade discounts. [Chunk Unlocks](Chunk-Unlocks)

From the alpha.85 source build, **Border Editor** in Modpack Developer setup edits these Overworld settings before world creation. [Edit border rules](World-setup#edit-border-rules)

Set `dimensions.enabled` to `true` before activating a world to enable dimension progression and safe portal travel. Dimension widths, gates, XP pools and reward overrides are set under `dimensions.rules`. [Dimension preset fields and example](Dimension-progression#configure-dimensions)

From the alpha.86 source build, **Dimension Editor** in Modpack Developer setup enables this progression and edits entry gates, FXP modes, multipliers, and territory steps. [Edit dimension rules](World-setup#edit-dimension-rules)

The alpha.72 source build also accepts individual dimension rules from datapacks. The preset still controls whether Dimension progression is enabled. [Dimension rule datapacks](Dimension-rule-datapacks)

## FXP reward rules

Reward rules are read in order. Use an exact registry ID, a `#namespace:tag` for a tagged registry, `namespace:*` for every eligible entry in one mod, or `*` to match all eligible entries. Set `dimension` when a rule applies only in a specific dimension. The first matching rule supplies the reward, including a reward of zero.

From the alpha.82 source build, use **FXP Rule Editor** in Modpack Developer setup to edit the main `rewards` list and export the resulting preset. [Edit FXP rules](World-setup#edit-fxp-rules)

From alpha.68, datapacks can override base mining FXP for specific block IDs. These rules take priority for their blocks and can be updated with Minecraft's `/reload`. [Block reward datapacks](Block-reward-datapacks)

Use `worldChallenges` to set shared challenge targets and one-time FXP rewards before activating a world. [Challenge IDs and preset example](World-Challenges#configure-a-world-preset)

From the alpha.87 source build, **Challenge Editor** manages bundled and custom rules in Modpack Developer setup. [Edit world challenges](World-setup#edit-world-challenges)

From alpha.71, datapacks can add shared goals alongside those preset rules for the bundled challenges. [World challenge datapacks](World-challenge-datapacks)

## Advancement rewards

Use **Advancement Rewards…** in Modpack Developer setup to edit this section in-game, or set `advancementRewards` in a world preset before activation. [Editor walkthrough](Advancements#edit-advancement-rewards-in-game) Use the full namespaced ID of each advancement. This example keeps the bundled Compass in Stone payout and adds a shared payout for Stone Age.

```json
"advancementRewards": {
  "frontierunbound:nexus/compass_in_stone": { "xp": 20, "scope": "PLAYER" },
  "minecraft:story/mine_stone": { "xp": 9, "scope": "WORLD" }
}
```

| Setting | Meaning |
| --- | --- |
| `xp` | Whole amount from 0 through 1,000,000 FXP. Zero suppresses a matching regular advancement reward. |
| `scope` | `PLAYER` pays once per player per world and credits their contribution. `WORLD` pays once for the shared world ledger. |

Up to 512 exact IDs are supported. An explicit map replaces the bundled exact rules. Use an empty object to remove the exact rules, or omit the field to use the bundled **20 FXP PLAYER** rule for Compass in Stone. Exact rules take priority over the legacy `ADVANCEMENT` rules in `rewards`, including each dimension’s overrides. Remaining eligible advancements follow the existing dimension-aware reward rules.

From alpha.73, advancement reward datapacks replace preset rules for their own IDs at activation. The 512-rule limit applies to the combined settings. [Advancement reward datapacks](Advancement-reward-datapacks)

Eligible advancements have a visible display. In the `frontierunbound` namespace, Personal mining, farming, combat, building, exploration, Nexus crafting, and managed dimension travel goals accept exact rules. [Frontier advancement requirements](Advancements) Frontier automatically grants the shared milestones, so keeping them outside the FXP rules prevents rewards from feeding back into world stages.

Configured payouts save the claim and the Overworld FXP together. A previous per-player claim for the same advancement also prevents a new WORLD payout. [Earning and viewing advancement FXP](Advancements#frontier-xp-rewards)

## World upgrade tree

From alpha.70, datapacks can add named upgrades to the settings catalogue at activation. [Nexus upgrade datapacks](Nexus-upgrade-datapacks)

Set `upgrades` to a list of node definitions in a world preset. The list replaces the bundled catalogue. An empty list disables world upgrades. Leave the field absent to use the twelve bundled upgrades in 0.1.0-alpha.13. Export an active default world with `/frontier admin export` for a full example.

```json
"upgrades": [
  {
    "id": "prospectors_ledger",
    "name": "Prospector's Ledger",
    "branch": "MINING",
    "tier": "BASIC",
    "price": 20,
    "effect": "MINING_BONUS",
    "value": 1,
    "requires": []
  },
  {
    "id": "deep_survey",
    "name": "Deep Survey",
    "branch": "MINING",
    "tier": "REINFORCED",
    "price": 45,
    "effect": "MINING_BONUS",
    "value": 2,
    "requires": ["prospectors_ledger"]
  }
]
```

| Field | Supported values |
| --- | --- |
| `id` | Unique lowercase letters, numbers, and underscores. Up to 40 characters |
| `name` | Display name up to 48 characters |
| `branch` | `EXPANSION`, `MINING`, `AGRICULTURE`, `COMBAT`, `EXPLORATION`, `PROTECTION`, `DIMENSIONS`, `FORTUNE`, `AUTOMATION`, or `MASTERY` |
| `tier` | `BASIC`, `REINFORCED`, `ADVANCED`, `ENCHANTED`, or `ANCIENT` |
| `price` | Positive whole amount of spendable world FXP |
| `effect` and `value` | `CHUNK_DISCOUNT`, `HOSTILE_DAMAGE_REDUCTION`, and `NETHER_MILESTONE_DISCOUNT` take 1–90 percent. `MINING_BONUS`, `HARVEST_BONUS`, `COMBAT_BONUS`, and `BIOME_BONUS` take 1–100 bonus FXP. `FORTUNE_CHANCE` takes a 1–100 percent chance of 10 extra FXP. `FURNACE_REWARD` takes 1–100 FXP per approved recipe |
| `requires` | Up to eight unique upgrade IDs present in the list. Cycles and missing IDs are rejected |

The catalogue supports up to 128 definitions. It is saved with the world at activation. Run `/frontier admin validate` on a server preset or import it through **Modpack Developer** during world setup. A legacy `surveyUpgrade` still supplies the price and discount of Survey Lines when the preset omits `upgrades`.

Each effect uses the strongest purchased value. Chunk discounts require Chunk Unlocks and round down to whole FXP savings. An upgrade stays unavailable if it would leave the chunk price unchanged. Mining, harvest, combat, and biome bonuses apply only to Overworld actions that already earn FXP. Biome discovery still pays once per biome.

Hostile damage reduction applies within unlocked Overworld territory. Nether milestone discounts apply to the earned-FXP part of managed Nether expansion and round down to whole FXP savings. The Dimensions node requires an enabled Nether rule and a remaining milestone that the effect can reduce.

When alpha.13 opens a save with the exact previous bundled catalogue, it adds the Ancient upgrades. Previous purchases and other custom catalogues carry forward. [Frontier Nexus and World Upgrades](Frontier-Nexus)

## Furnace rewards

Set `furnaceRewards` in the world preset before activation. These are the bundled values.

```json
"furnaceRewards": {
  "dailyCap": 120,
  "recipes": [
    "minecraft:iron_ingot_from_smelting_raw_iron",
    "minecraft:copper_ingot_from_smelting_raw_copper",
    "minecraft:gold_ingot_from_smelting_raw_gold"
  ]
}
```

`dailyCap` is a shared allowance of 1–1,000,000 FXP per 24,000 elapsed Overworld game ticks. Sleeping, changing daylight time with commands, and restarting the server leave the current allowance intact. `recipes` accepts up to 256 unique namespaced recipe IDs. Use an empty list to disable furnace rewards and make the bundled Foundry Charter unavailable for purchase. Eligible recipes must complete in a regular furnace inside unlocked Overworld territory. [Foundry Charter](Frontier-Nexus#fortune-and-automation)

## The Frontier Siege

In alpha.54, use the optional `siege` section to set the world reward, cooldown, time limit, and whether Siege mobs may damage blocks. Base damage defaults to off. The event starts only when a host opens it and players opt in. [Siege settings and instructions](Frontier-Siege#configure-a-world-preset)

## Survey Lines

To carry forward a legacy setting, keep `surveyUpgrade.price` and `surveyUpgrade.discountPercent` in the preset and leave `upgrades` absent. To customize the full tree, edit the `survey_lines` node in the catalogue. [Buy Survey Lines](Frontier-Nexus#buy-survey-lines)
