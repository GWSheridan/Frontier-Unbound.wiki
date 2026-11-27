# Dimension progression

Turn **Dimension progression** on during **Casual Player** setup or set `"dimensions": {"enabled": true}` in a preset before activation. Existing saves retain their activation settings. Choose **M → Dimensions** to inspect another dimension before travelling.

![The Dimensions screen shows the locked Nether and its 120 Overworld FXP requirement](images/dimensions-locked.png)

## Travel and expand

- The default Nether gate opens at **120 earned Overworld FXP**. It begins with a **64 × 64** territory around the first safe arrival.
- The default End gate opens at **8,800 earned Overworld FXP**. Its **256 × 256** starting territory covers the vanilla obsidian landing platform and the central dragon arena.
- Nether and End FXP are independent in the default preset. Mine qualifying resources, defeat mobs or earn configured rewards inside the territory to expand it. Local earnings leave the Overworld balance available for its own progression and chunk purchases.

![The Nether screen shows a visited territory with a local Frontier XP balance](images/dimensions-nether.png)

![The End screen shows its wider starting territory and the Return to Overworld button](images/dimensions-end.png)

## Safe portals and return

Nether portals use Minecraft's usual coordinate scaling and exit search. Frontier checks entry before the search and verifies that the landing has solid support, clearance, and room inside the unlocked border. It checks nearby positions when the proposed exit is unsafe. A return portal with no valid landing can route to safe ground near the Overworld starting column.

Use **Return to Overworld** from the Dimensions screen or `/frontier return` to try that same safe route from another dimension. If the search fails, you stay in your current dimension. Frontier gives travel warnings through the existing movable notification overlay. [Notification settings](Notifications)

## Configure dimensions

Each registered dimension appears in the view when dimension progression is enabled. Provide an entry under `dimensions.rules` for each managed dimension. Use `"*"` for other registered dimensions with no specific rule. Nether and End each use an explicit rule.

Frontier checks entry and territory for modded dimensions that use Minecraft's standard player teleport transition. The safe portal search and fallback described above apply to vanilla Nether and End portals.

| Field | Effect |
| --- | --- |
| `mode` | `INDEPENDENT` uses local earnings. `SHARED` uses the Overworld balance. `LINKED` uses local earnings and can require additional Overworld FXP per expansion. |
| `entryXp` | Earned Overworld FXP required for the first visit. |
| `multiplier` | Extra multiplier for this dimension's expansion thresholds, applied with the world difficulty. |
| `steps` | List of increasing `xp` and `width` values. The first `xp` is zero and its `width` is the starting territory. The final width sets the maximum. Linked steps may also set `overworldXp`. |
| `rewards` | Optional ordered reward overrides. The first matching local rule takes precedence over the main reward list. |

The Nether requires a starting width of at least 16 blocks for portal landings. The End requires at least 256 blocks to include the arena and platform.

Merge this `dimensions` object into a complete preset to configure a linked modded dimension. Add a rule for each other dimension you want the preset to manage.

```json
{
  "dimensions": {
    "enabled": true,
    "rules": {
      "example:moon": {
        "mode": "LINKED",
        "entryXp": 800,
        "multiplier": 1,
        "steps": [
          {"xp": 0, "width": 48, "overworldXp": 0},
          {"xp": 250, "width": 96, "overworldXp": 1200},
          {"xp": 800, "width": 192, "overworldXp": 3200}
        ]
      }
    }
  }
}
```

The world saves its activation rules, visited territories and XP together. [Commands and backups](Commands-and-backups)
