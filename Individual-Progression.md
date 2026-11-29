# Individual Progression

Individual Progression is available in 0.1.0-alpha.58. Use matching Frontier Unbound builds on the server and its clients. [Download 0.1.0-alpha.58](https://github.com/GWSheridan/Frontier-Unbound/releases/tag/v0.1.0-alpha.58)

## Enable Individual Progression

Frontier progression must already be active. The singleplayer world owner or a server administrator can change the mode.

1. Back up the world and gather players at the shared Frontier origin. Keep a safe standing spot there.
2. Run `/frontier individual enable` to review the change, then run `/frontier individual enable confirm`.
3. Press **M** and choose **Personal** in the Frontier Dashboard. Use `/frontier individual status` to see the same progress in chat.

Individuals start with the configured starting reach and earn their own milestones. The Personal Dashboard shows your stage, FXP, Overworld reach, and the next unlock.

![The Personal Dashboard shows the current stage, personal FXP, 32-by-32-block Overworld reach, and the next unlock](images/individual-dashboard.png)

## How personal reach works

Player-attributed world FXP earned in Individual mode goes into the player's personal ledger and contributes to the shared world. Earlier world contributions stay in the world ledger. Shared challenge and event bonuses add to the world ledger, and local FXP in independent or linked dimensions follows that dimension's rules.

Your reach expands in a square around the shared Frontier origin. Survival and Adventure players can move, teleport, and interact with blocks where their reach overlaps the world's unlocked Overworld territory. In Directional and Chunk Unlocks worlds, the world still has to confirm an expansion or claim that land. Players with different reaches may share access to the same blocks. Existing Creative and Spectator rules still apply.

![An in-game Frontier notification announces a 32-by-32-block personal reach unlock](images/individual-reach.png)

## Switch modes or reconnect

Personal FXP and milestones are stored by player UUID in the world progression file. They persist through disconnects and restarts. After a mode switch or reconnect, the server returns players outside their current reach to a safe spot inside it.

Run `/frontier individual disable` to resume Cooperative mode. Turning on Teams switches to the team ledger, and enabling Individual again resumes the saved personal ledger. Both histories are preserved between modes. [Frontier Teams](Frontier-Teams)

In the alpha.59 source build, switching to a race pauses Individual Progression and preserves personal FXP. [Competitive Progression](Competitive-Progression)
