# World challenges

Press **M** to open the Frontier Dashboard, then choose **World Challenges**. You can also reach the Dashboard from **Options** or a placed Frontier Nexus. [Frontier Dashboard and HUD](Dashboard)

![The World Challenges screen shows one completed challenge and shared progress on mining, breeding, combat, and biome exploration](images/world-challenges.png)

Every Survival or Adventure player can add to the same five counters by playing inside the unlocked Overworld territory. Progress is automatic, and each challenge pays its bonus once per world. The bonus goes into the world's earned and spendable Frontier XP. Ordinary activity FXP still applies and counts toward your personal contribution.

## First five challenges

| Challenge | Default goal | World bonus |
| --- | --- | ---: |
| Miner's Fortune | Mine 24 natural Overworld ore blocks with the correct tool. Coal, copper, iron, gold, redstone, lapis, diamond, and emerald count. | 60 FXP |
| Bountiful Harvest | Harvest 32 mature crops such as wheat, carrots, potatoes, or beetroot. | 45 FXP |
| Growing Herd | Breed animals eight times. Each successful birth counts once. | 50 FXP |
| Frontier Defender | Defeat 12 hostile mobs yourself. Melee and projectiles count. | 70 FXP |
| Overworld Scout | Visit four different named Overworld biomes. Your starting biome can be the first. | 100 FXP |

Player-placed ore and immature crops give no challenge credit. Overworld Scout counts each biome only once across the whole world. Stay in each new biome for a moment so the server can record the visit.

If you are starting out, expand the first few columns, then plant a wheat patch for **Bountiful Harvest**. Check the counter after harvesting ripe wheat. Finish the goal to fill the bar and see the completion notice. [Move, scale, or hide notifications](Notifications)

Counts and completion survive restarting the game or server. Active saves from earlier versions start with the bundled challenges and count new actions and visits as you play after updating to alpha.44.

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

Add the section to a complete preset. The IDs are `miners_fortune`, `bountiful_harvest`, `growing_herd`, `frontier_defender`, and `overworld_scout`. Rules are saved at activation. The goals have no timer and retain their preset targets when the world's Frontier difficulty changes. [Server configuration and preset validation](Difficulty-and-configuration)
