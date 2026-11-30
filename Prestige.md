# Frontier Prestige

This guide covers the [0.1.0-alpha.63 source build](https://github.com/GWSheridan/Frontier-Unbound/tree/ce9d0352a9638aeea5ffab198f0624865b81df71). Prestige ranks are personal and optional. World Explorer starts in alpha.61, Territory Master follows in alpha.62, and Frontier Champion arrives in alpha.63.

## Earn Prestige ranks

1. Reach **Unbound**, the final stage of the bundled world campaign. A custom campaign uses its configured final stage.
2. Earn **2,500 personal Frontier XP** after that stage and claim **World Explorer**. Tracking starts after the award that completes the campaign. Later player-attributed world FXP advances your Prestige total, and shared bonuses go to the world ledger.
3. Reach **7,500 cumulative personal Frontier XP** after the final stage and claim **Territory Master**.
4. Reach **15,000 cumulative personal Frontier XP** after the final stage and claim **Frontier Champion**.

Earlier Prestige FXP counts toward later thresholds. You can earn every rank in a world that has already unlocked all its territory.

To claim, open any **Frontier Nexus** and choose **Prestige**. The panel shows your current rank and the next claim. Use `/frontier prestige status` to check your progress or `/frontier prestige claim` to claim the next eligible rank. The command also accepts a rank ID, as in `/frontier prestige claim frontier_champion`. Claim in Survival or Adventure. Use matching Frontier Unbound client and server builds for the panel.

![The Frontier Nexus Prestige panel shows Frontier Champion ready to claim at 15,000 personal post-Unbound FXP with Territory Master as the current rank](images/prestige-frontier-champion-ready.png)

Each claim records your rank, grants its advancement, and shows a Frontier notification. Your unlocked territory, builds, inventory, completed advancements, and permanent world upgrades carry forward. Claiming uses zero FXP.

![The in-game notification confirms Frontier Champion after a successful claim beside the Ancient Nexus](images/prestige-frontier-champion-earned.png)

## Configure a world

Set `prestige.enabled`, `prestige.worldExplorerXp`, `prestige.territoryMasterXp`, and `prestige.frontierChampionXp` in the settings preset before world activation. The defaults are `true`, `2500`, `7500`, and `15000`. With a threshold of `0`, the rank is ready as soon as its prerequisites are met. Active worlds use their saved settings snapshot and pick up the default for any newly added threshold. [Difficulty and configuration](Difficulty-and-configuration)

Worlds begin tracking personal Prestige FXP with alpha.61. Saved World Explorer and Territory Master ranks and their FXP carry forward to alpha.63. The world's progression file stores each player's Prestige FXP and rank, including for offline players. A world backup preserves the ledger with the rest of Frontier progress.
