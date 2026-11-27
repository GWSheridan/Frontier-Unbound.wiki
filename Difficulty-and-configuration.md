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

Start with the complete [bundled preset](https://github.com/GWSheridan/Frontier-Unbound/blob/main/common/src/main/resources/data/frontierunbound/default-settings.json). Save it as `config/frontierunbound.json` and edit the fields for your next world. Use `/frontier admin validate` to check the proposed file. At activation, the server saves a copy with that world's progression.

Set `difficultyLock` to `UNLOCKED` for administrator changes, `SOFT` to require the command's `confirm` argument, or `PERMANENT` to prevent in-game difficulty changes. Review a permanent lock before activation.

Set `expansionMode` to `CLASSIC`, `DIRECTIONAL`, or `CHUNK` before creating or activating a world. Older presets default to Classic. Classic uses `animationTicks` for automatic growth. Directional applies each confirmed extension immediately and uses `maximumWidth` to cap the total growth across both axes. Chunk Unlocks uses a one-column start and the settings below. Each active world's mode and rules are saved with its progression. [Directional expansion](Directional-expansion)

| Setting in `chunkRules` | Default | Effect |
| --- | --- | --- |
| `bootstrapCost` | `2` | Spendable FXP to open the full starting chunk. |
| `cost` | `6` | Spendable FXP per neighbouring chunk. |
| `maxChunks` | `1024` | Total chunks, including the starting chunk. Accepts values from 1 to 4096. |
| `adjacency` | `EDGE` | Require a shared edge. `EDGE_OR_CORNER` also allows a shared corner. |

Both prices are positive whole numbers. Difficulty adjusts world stage thresholds. The price in `chunkRules.cost` applies until the world purchases Survey Lines. [Chunk Unlocks](Chunk-Unlocks)

Set `dimensions.enabled` to `true` before activating a world to enable dimension progression and safe portal travel. Dimension widths, gates, XP pools and reward overrides are set under `dimensions.rules`. [Dimension preset fields and example](Dimension-progression#configure-dimensions)

Reward rules are read in order. Use an exact registry ID, a `#namespace:tag` for a tagged registry, `namespace:*` for every eligible entry in one mod, or `*` to match all eligible entries. Set `dimension` when a rule applies only in a specific dimension. The first matching rule supplies the reward, including a reward of zero.

## Survey Lines

Set `surveyUpgrade` in a preset for a new Chunk Unlocks world. Older presets inherit the bundled defaults. These rules are saved with the world at activation.

| Setting in `surveyUpgrade` | Default | Effect |
| --- | ---: | --- |
| `price` | `12` | One-time price in spendable world FXP. Must be a positive whole number. |
| `discountPercent` | `20` | Percentage reduction from the regular neighbouring chunk price. Accepts whole numbers from 1 to 90. |

The savings round down to the nearest whole FXP. If there is no saving at the configured price, the upgrade stays unavailable. [Buy Survey Lines](Frontier-Nexus#buy-survey-lines)
