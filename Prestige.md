# Frontier Prestige

This guide covers the [0.1.0-alpha.62 source build](https://github.com/GWSheridan/Frontier-Unbound/tree/ccc8b068128f53e07ad7cb224cb0c0a84a1b6ea7). Prestige ranks are personal and optional. World Explorer starts in alpha.61, and Territory Master follows in alpha.62.

## Earn Prestige ranks

1. Reach **Unbound**, the final stage of the bundled world campaign. A custom campaign uses its configured final stage.
2. Earn **2,500 personal Frontier XP** after that stage and claim **World Explorer**. Tracking starts after the award that completes the campaign. Later player-attributed world FXP advances your Prestige total, and shared bonuses go to the world ledger.
3. Reach **7,500 cumulative personal Frontier XP** after the final stage and claim **Territory Master**. Your earlier Prestige FXP counts toward the second threshold. You can earn the rank in a world that has already unlocked all its territory.

To claim, open any **Frontier Nexus** and choose **Prestige**. The panel shows your current rank and the next claim. Use `/frontier prestige status` to check your progress or `/frontier prestige claim` to claim the next eligible rank. The command also accepts a rank ID, as in `/frontier prestige claim territory_master`. Claim in Survival or Adventure.

![The Frontier Nexus Prestige panel shows Territory Master ready to claim at 7,500 personal post-Unbound FXP with World Explorer as the current rank](images/prestige-territory-master-ready.png)

Each claim records your rank, grants its advancement, and shows a Frontier notification. Your unlocked territory, builds, inventory, completed advancements, and permanent world upgrades carry forward. Claiming uses zero FXP.

![The in-game notification confirms Territory Master after a successful claim beside the Ancient Nexus](images/prestige-territory-master-earned.png)

## Configure a world

Set `prestige.enabled`, `prestige.worldExplorerXp`, and `prestige.territoryMasterXp` in the settings preset before world activation. The defaults are `true`, `2500`, and `7500`. With a threshold of `0`, the rank is ready as soon as its prerequisites are met. Active worlds use their saved settings snapshot. An alpha.61 snapshot without the new field uses `7500` for Territory Master. [Difficulty and configuration](Difficulty-and-configuration)

Worlds begin tracking personal Prestige FXP with alpha.61. Saved World Explorer ranks and their FXP carry forward to alpha.62. The world's progression file stores each player's Prestige FXP and rank, including for offline players. A world backup preserves the ledger with the rest of Frontier progress.
