# Frontier Prestige

Available in the [0.1.0-alpha.61 source build](https://github.com/GWSheridan/Frontier-Unbound/tree/59756f9e839718491845641ba1fd6da2d2cb238a). World Explorer is the first Prestige rank. It belongs to the player who earns it.

## Earn World Explorer

1. Reach **Unbound**, the final stage of the bundled world campaign. A custom campaign uses its configured final stage.
2. Earn **2,500 personal Frontier XP** after the final world stage, or the threshold in the world's settings. The award that completes the campaign unlocks Prestige tracking. Later player-attributed world FXP advances your Prestige total. Shared bonuses advance the world ledger.
3. Open any **Frontier Nexus**, choose **Prestige**, and select **Claim World Explorer**. You can also run `/frontier prestige status` and `/frontier prestige claim`. Claim in Survival or Adventure.

![The Frontier Nexus Prestige panel shows World Explorer ready to claim at 2,500 personal post-Unbound FXP](images/prestige-world-explorer-ready.png)

The claim records your rank, grants the native **World Explorer** advancement, and shows a Frontier notification. Your unlocked territory, builds, inventory, completed advancements, and permanent world upgrades carry forward. Claiming uses zero FXP.

![The in-game notification confirms World Explorer after a successful claim beside the Ancient Nexus](images/prestige-world-explorer-earned.png)

## Configure a world

Set `prestige.enabled` and `prestige.worldExplorerXp` in the settings preset before world activation. The defaults are `true` and `2500`. A threshold of `0` makes the first rank available as soon as the world reaches its final stage. Active worlds use their saved settings snapshot. [Difficulty and configuration](Difficulty-and-configuration)

Existing worlds begin tracking new personal Prestige FXP with alpha.61. The world's saved progression file stores each player's Prestige FXP and rank, including for players who are offline. A world backup preserves the ledger with the rest of Frontier progress.
