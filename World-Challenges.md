# World challenges

Press **M** to open the Frontier Dashboard, then choose **World Challenges**. Use **Next** and **Previous** to switch pages when more than five challenges are active. You can also reach the Dashboard from **Options** or a placed Frontier Nexus. [Frontier Dashboard and HUD](Dashboard)

Every Survival or Adventure player adds to the same counters. Play inside unlocked Overworld territory for the Overworld goals and inside any applicable Nether boundary for **Nether Delver**. Progress is automatic, and each goal adds its bonus to the world's earned and spendable Frontier XP once. Ordinary activity FXP still counts toward the player's personal contribution.

## First batch

![Page 1 shows a completed Bountiful Harvest and partial progress on the other four challenges](images/world-challenges.png)

| Challenge | Default goal | World bonus |
| --- | --- | ---: |
| Miner's Fortune | Mine 24 natural Overworld ore blocks with the correct tool. Coal, copper, iron, gold, redstone, lapis, diamond, and emerald count. | 60 FXP |
| Bountiful Harvest | Harvest 32 mature crops such as wheat, carrots, potatoes, or beetroot. | 45 FXP |
| Growing Herd | Breed animals eight times. Each successful birth counts once. | 50 FXP |
| Frontier Defender | Defeat 12 hostile mobs yourself. Melee and projectiles count. | 70 FXP |
| Overworld Scout | Visit four different named Overworld biomes. Your starting biome can be the first. | 100 FXP |

Player-placed ore and immature crops give no challenge credit. Overworld Scout counts each biome only once across the whole world. Stay in each new biome for a moment so the server can record the visit.

If you are starting out, expand the first few columns, then plant a wheat patch for **Bountiful Harvest**. Check the counter after harvesting ripe wheat. Finish the goal to fill the bar and see the completion notice. [Move, scale, or hide notifications](Notifications)

## Second batch

![Page 2 shows a completed Workshop Circuit and partial fishing, shearing, archaeology, and Nether mining progress](images/world-challenges-second-page.png)

| Challenge | Default goal | World bonus |
| --- | --- | ---: |
| River's Bounty | Reel in a fish 16 times with a fishing rod in the Overworld. | 70 FXP |
| Workshop Circuit | Place a crafting table, furnace, chest, stonecutter, smithing table, and grindstone. Each type counts once across the world. | 80 FXP |
| Wool Stockpile | Successfully shear a sheep 16 times in the Overworld. A sheep can contribute again after its wool grows back. | 50 FXP |
| Trailside Relics | Finish brushing eight suspicious sand or suspicious gravel blocks in the Overworld. | 90 FXP |
| Nether Delver | Mine 24 natural Nether quartz ore, Nether gold ore, or ancient debris blocks in the Nether with the correct tool. | 120 FXP |

Fishing counts one step per reel with a fish. Junk, treasure, and empty reels give no credit. Hover over **Workshop Circuit** to see the six qualifying blocks. **Nether Delver** excludes player-placed ore and works with either vanilla Nether travel or Frontier's optional Dimension Progression. Its bonus goes to the world's Overworld FXP balance. [Dimension progression](Dimension-progression)

Counts and completion survive restarting the game or server. Updating an alpha.44 save preserves its first five challenges and adds the next five with bundled targets.

On older saves, Nether Delver uses the ore placement history recorded by the old build. Alpha.45 records new placements of all three qualifying Nether ores.

## Configure a world preset

Use `worldChallenges` in a modpack preset or in `config/frontierunbound.json` before creating or activating the world. Each overridden challenge takes a whole-number `target` and `xp`. Set `target` to `0` to disable the challenge, or set `xp` to `0` to keep the goal without a bonus. Omitted IDs keep their bundled values.

```json
{
  "worldChallenges": {
    "miners_fortune": {"target": 40, "xp": 80},
    "frontier_defender": {"target": 0, "xp": 0}
  }
}
```

Add the section to a complete preset. The first batch uses `miners_fortune`, `bountiful_harvest`, `growing_herd`, `frontier_defender`, and `overworld_scout`. The second batch uses `rivers_bounty`, `workshop_circuit`, `wool_stockpile`, `trailside_relics`, and `nether_delver`.

Workshop Circuit accepts a target of at most six. A lower target can be met with any combination of that many distinct qualifying workstations. Rules are saved at activation. The goals have no timer and retain their preset targets when the world's Frontier difficulty changes. [Server configuration and preset validation](Difficulty-and-configuration)
