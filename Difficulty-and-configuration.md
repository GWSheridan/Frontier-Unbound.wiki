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

Reward rules are read in order. Use an exact registry ID, a `#namespace:tag` for a tagged registry, `namespace:*` for every eligible entry in one mod, or `*` to match all eligible entries. Set `dimension` when a rule applies only in a specific dimension. The first matching rule supplies the reward, including a reward of zero.
