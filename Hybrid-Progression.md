# Hybrid Progression

Available in the [0.1.0-alpha.60 source build](https://github.com/GWSheridan/Frontier-Unbound/tree/f015a29fd514520c71a092be917d5caca0e95784). Use matching Frontier Unbound builds for the server and its clients to see the Hybrid Dashboard.

## Enable Hybrid Progression

Frontier progression must already be active. The singleplayer world owner or a server administrator can run `/frontier hybrid enable confirm`. Run `/frontier hybrid enable` first for a preview.

Hybrid uses one shared world ledger and the world's current Overworld expansion rules. Press **M**, then choose **Hybrid** to see shared world FXP, your lifetime contribution and its share of the world total, and your personal reward progress. Use `/frontier hybrid status` for the same totals and reward status in chat. The existing `/frontier leaderboard` ranks lifetime player contributions.

![The Hybrid Dashboard shows shared world progress, one player's contribution, and claimed, available, and locked rewards](images/hybrid-dashboard.png)

## Earn and claim personal rewards

Player-attributed world FXP earned while Hybrid is active also counts as that player's Hybrid FXP. Earlier contributions still appear in lifetime totals. Shared challenge and event bonuses contribute to the world ledger. Local FXP in independent or linked dimensions follows the dimension's rules.

Claim a perk from the dashboard or run `/frontier hybrid claim <reward>` in Survival or Adventure. Hybrid FXP is a cumulative threshold. Claiming a perk uses no FXP. Perks belong to the player who claims them and take effect inside unlocked Overworld territory while Hybrid is active.

| Reward | Hybrid FXP | Effect | Command ID |
| --- | ---: | --- | --- |
| Sure Footing | 50 | Reduces fall damage by 25%. | `sure_footing` |
| Frontier Grit | 250 | Reduces damage from hostile mobs by 10%. It stacks with Frontier Ward when both apply. | `frontier_grit` |
| Trail Endurance | 800 | Reduces hunger exhaustion from actions by 15%. | `trail_endurance` |

![The in-game notification confirms that Sure Footing was claimed](images/hybrid-reward-claimed.png)

## Switch modes and keep your progress

The world progression file saves personal Hybrid FXP and claimed perks by player UUID. They persist through disconnects and restarts. Run `/frontier hybrid disable` to return to Cooperative progression, or enable another multiplayer mode directly. Perks pause outside Hybrid and resume when you return. Saved team, individual, and race progress stays available when you switch back to those modes.
