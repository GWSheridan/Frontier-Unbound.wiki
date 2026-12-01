# Dimension progression

Turn **Dimension progression** on during **Casual Player** setup or set `"dimensions": {"enabled": true}` in a preset before activation. Existing saves retain their activation settings. Choose **M → Dimensions** to inspect another dimension before travelling.

From alpha.86, use **Modpack Developer → Dimension Editor** to turn on dimension progression and configure each dimension before creating a world. [Dimension Editor walkthrough](World-setup#edit-dimension-rules)

From alpha.72, datapacks can supply individual dimension rules at activation. [Dimension rule datapacks](Dimension-rule-datapacks)

![The Dimensions screen shows the locked Nether and its 120 Overworld FXP requirement](images/dimensions-locked.png)

## Travel and expand

- The default Nether gate opens at **120 earned Overworld FXP**. It begins with a **64 × 64** territory around the first safe arrival.
- The default End gate opens at **8,800 earned Overworld FXP**. Its **256 × 256** starting territory covers the vanilla obsidian landing platform and the central dragon arena.
- Nether and End FXP are independent in the default preset. Mine qualifying resources, defeat mobs or earn configured rewards inside the territory to expand it. Local earnings leave the Overworld balance available for its own progression and chunk purchases.

![The Nether screen shows a visited territory with a local Frontier XP balance](images/dimensions-nether.png)

![The End screen shows its wider starting territory and the Return to Overworld button](images/dimensions-end.png)

## Nether Wayfinding

From **0.1.0-alpha.12**, open an **Enchanted Nexus** and choose **World Upgrades → Dimensions**. Nether Wayfinding costs **90 spendable Overworld FXP**. It discounts Nether expansion milestones by up to 20% after the world difficulty and dimension multiplier are applied.

With the bundled rules at Normal difficulty, 450 earned Nether FXP leaves the territory at **64 × 64** before the upgrade. The first expansion normally requires **500 Nether FXP**.

![Before Nether Wayfinding the visited Nether is 64 by 64, with 450 FXP earned and 500 needed for growth](images/dimensions-wayfinding-before.png)

With Nether Wayfinding, the first expansion requires **400 Nether FXP**. At 450 FXP, buying the upgrade expands the border to **96 × 96** immediately. The next milestone requires **1,200 Nether FXP**.

![After buying Nether Wayfinding the Nether is 96 by 96 and the next expansion requires 1200 FXP](images/dimensions-wayfinding-after.png)

The entry gate still uses the configured `entryXp` value, normally 120 earned Overworld FXP. In Linked mode the `overworldXp` requirement on each step applies separately. [Frontier Nexus recipe and upgrades](Frontier-Nexus#protection-and-dimensions)

Owning the discount and unlocking at least one managed Nether expansion completes the shared **Wayfinder’s Charter** advancement.

With the discount active, personally earn the local FXP that crosses a reduced milestone before its undiscounted requirement to earn **Wayfinder’s Breakthrough**. [Nexus advancement requirements](Advancements#nexus-and-world-upgrades)

## Safe portals and return

Nether portals use Minecraft's usual coordinate scaling and exit search. Frontier checks entry before the search and verifies that the landing has solid support, clearance, and room inside the unlocked border. It checks nearby positions when the proposed exit is unsafe. A return portal with no valid landing can route to safe ground near the Overworld starting column.

Use **Return to Overworld** from the Dimensions screen or `/frontier return` to try that same safe route from another dimension. If the search fails, you stay in your current dimension. Frontier gives travel warnings through the existing movable notification overlay. [Notification settings](Notifications)

The personal **Ember Crossing** and **The Far Shore** advancements track safe arrivals in the managed Nether and End. Use **Return to Overworld** from both destinations to complete **Safe Passage**. [Travel advancement requirements](Advancements#personal-dimension-travel)

## Nether and End milestones

- **Nether Field Notes** records a visit to a Crimson Forest, a Warped Forest, and a Soul Sand Valley inside unlocked Nether territory. Stay in each biome until Frontier records the visit.
- **End Cartographer** uses the world’s first managed End arrival as its starting point. Reach an unlocked position at least 64 blocks away horizontally in Survival or Adventure.
- **The End Unfolds** is shared by the world. With the default independent rules on Normal, the first expansion grows the End from **256 × 256** to **512 × 512** at **5,000 End FXP**. Custom world presets use their configured first expansion.
- **Embers in the Rock** tracks eligible naturally generated Nether quartz ore and ancient debris. Use a diamond or netherite pickaxe for ancient debris.
- **Lava Ferryman** records a ride on a strider in lava inside unlocked Nether territory. Saddle a strider and use a warped fungus on a stick to steer it into lava.
- **Anchor Point** records the fourth glowstone charge added to a respawn anchor in unlocked Nether territory. Use glowstone blocks to charge the anchor.
- **Soul Runner** records a sprint across soul sand or soul soil in unlocked Nether territory while you wear boots with Soul Speed.
- **Golden Offering** records an adult piglin accepting a gold ingot that you hand it in unlocked Nether territory.
- **Borrowed Fire** records a ghast defeat from a returned ghast fireball inside unlocked Nether territory.
- **Basalt Circuit** records separate visits to Basalt Deltas and Nether Wastes in unlocked Nether territory.
- **Fireproof Dive** records going eye-deep in Nether lava while Fire Resistance is active.
- **Light From Below** records using Silk Touch to harvest a glowstone block in unlocked Nether territory.
- **Nether Canopy** records growing huge crimson and warped fungi with bone meal on their matching nylium in unlocked Nether territory.
- **Shellbreaker** records a qualifying player-attributed shulker defeat inside unlocked End territory. Expand towards the outer islands to reach an End city.
- **Chorus Gardener** records planting a chorus flower directly on end stone in unlocked End territory.
- **Outer Islands** records a visit to End Highlands and End Barrens in unlocked End territory. Expand toward the outer islands and stay in each biome until Frontier records the visit.
- **A Fixed Point** records a lodestone compass bound inside unlocked territory in each managed dimension. Use a compass on a lodestone in the Nether and the End in either order.
- **Void Glide** records elytra flight over an empty column within the unlocked End border. Fly over a gap between islands until Frontier records the glide.
- **Dragon’s Draught** records using a glass bottle near a dragon’s breath cloud inside unlocked End territory.
- **End Lift** records being airborne with Levitation in unlocked End territory. A hit from a shulker projectile can lift you.
- **End Cache** records taking a crafted shulker box from a crafting table in unlocked End territory.
- **Boundless Horizons** is shared by the world. Reach the final configured expansion in both dimensions. With the bundled Normal rules, the final widths are **1,024** blocks in the Nether and **8,192** blocks in the End.

![The End Unfolds shows the shared End expansion goal completed](images/advancements-the-end-unfolds.png)

![Embers in the Rock shows one of the two eligible Nether resources recorded](images/advancements-embers-in-the-rock.png)

![Anchor Point is complete after charging a Nether respawn anchor with four glowstone blocks](images/advancements-anchor-point.png)

![Outer Islands shows one of two biome visits recorded in the Frontier tab](images/advancements-outer-islands.png)

[Frontier advancements](Advancements#territory-and-dimensions)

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
