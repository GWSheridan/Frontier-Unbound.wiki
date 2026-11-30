# Frontier Prestige

This guide covers the [0.1.0-alpha.64 source build](https://github.com/GWSheridan/Frontier-Unbound/tree/8fc484d191a8c5d7b425681b090ec4275f69b067), which adds Realm Conqueror. Prestige ranks are personal and optional.

## Earn Prestige ranks

1. Reach **Unbound**, the final stage of the bundled world campaign. A custom campaign uses its configured final stage.
2. Earn **2,500 personal Frontier XP** after that stage and claim **World Explorer**. Tracking starts after the award that completes the campaign. Later player-attributed world FXP advances your Prestige total, and shared bonuses go to the world ledger.
3. Reach **7,500 cumulative personal Frontier XP** after the final stage and claim **Territory Master**.
4. Reach **15,000 cumulative personal Frontier XP** after the final stage and claim **Frontier Champion**.
5. Reach **30,000 cumulative personal Frontier XP** after the final stage and claim **Realm Conqueror**.

Earlier Prestige FXP counts toward later thresholds. You can earn every rank in a world that has already unlocked all its territory.

To claim, open any **Frontier Nexus** and choose **Prestige**. The panel shows your current rank and the next claim. Use `/frontier prestige status` to check your progress or `/frontier prestige claim` to claim the next eligible rank. The command also accepts a rank ID, as in `/frontier prestige claim realm_conqueror`. Claim in Survival or Adventure. Use matching Frontier Unbound client and server builds for the panel.

![The Frontier Nexus Prestige panel shows Realm Conqueror ready to claim at 30,000 personal post-Unbound FXP with Frontier Champion as the current rank](images/prestige-realm-conqueror-ready.png)

Each claim records your rank, grants its advancement, and shows a Frontier notification. Your unlocked territory, builds, inventory, completed advancements, and permanent world upgrades carry forward. Claiming uses zero FXP.

![The in-game notification confirms Realm Conqueror after a successful claim beside the Ancient Nexus](images/prestige-realm-conqueror-earned.png)

## Configure a world

Set `prestige.enabled` and the rank thresholds in the settings preset before world activation. Prestige defaults to enabled. Set a threshold to `0` to make the rank ready as soon as its prerequisites are met. Active worlds use their saved settings snapshot and pick up the default for newly added thresholds. [Difficulty and configuration](Difficulty-and-configuration)

| Rank | Settings key | Default FXP |
| --- | --- | ---: |
| World Explorer | `prestige.worldExplorerXp` | 2,500 |
| Territory Master | `prestige.territoryMasterXp` | 7,500 |
| Frontier Champion | `prestige.frontierChampionXp` | 15,000 |
| Realm Conqueror | `prestige.realmConquerorXp` | 30,000 |

Worlds begin tracking personal Prestige FXP with alpha.61. Previously earned ranks and FXP carry forward to alpha.64. The world's progression file stores each player's Prestige FXP and rank, including for offline players. A world backup preserves the ledger with the rest of Frontier progress.
