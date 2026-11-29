# Frontier Teams

Frontier Teams is available in 0.1.0-alpha.57. Install matching builds on the server and its clients. [Download 0.1.0-alpha.57](https://github.com/GWSheridan/Frontier-Unbound/releases/tag/v0.1.0-alpha.57)

## Enable Teams

Frontier progression must already be active. On a dedicated server, have an administrator run the command. In a hosted world, the owner can run it.

1. Back up the world and bring players to the Frontier origin. Keep a safe standing spot there.
2. Run `/frontier team enable` to review the change, then `/frontier team enable confirm`.
3. Open **Frontier Dashboard → Teams** to see your reach, invitations, team FXP, and standings.

Players without a team use the public starting area. A player outside their allowed reach when the mode starts or their team changes is returned to a safe spot in their reach. Creative and spectator players retain the active world's usual restrictions. Run `/frontier team disable` to resume regular cooperative progression. Team rosters, invitations, FXP, and milestones are saved for the next time you enable the mode.

Starting in alpha.58, enabling Individual Progression pauses Teams and keeps its saved rosters and FXP. [Individual Progression](Individual-Progression)

In the alpha.59 source build, team races use these same rosters and track race FXP separately. [Competitive Progression](Competitive-Progression#join-a-team-race)

## Create or join a team

| Command | What it does |
| --- | --- |
| `/frontier team create <team>` | Creates a team and makes you its owner. Names have up to 20 letters, digits, underscores, or hyphens and start with a letter or digit. |
| `/frontier team invite <player>` | Sends an online player an invitation. The team owner runs this command. |
| `/frontier team accept <team>` | Accepts your invitation. You can belong to one team at a time. |
| `/frontier team status` | Shows your roster and member contributions, or the starting reach and invitations. |
| `/frontier team leaderboard` | Lists the ten highest-scoring teams and their earned reach. |
| `/frontier team leave` | Leaves the team. Owners with teammates transfer ownership first. A solo owner can later reclaim an empty team with `accept`. |
| `/frontier team transfer <member>` | Passes ownership to a teammate. The current owner can use the saved player name or UUID. |
| `/frontier team kick <member>` | Removes a teammate. The owner can use the saved player name or UUID while the teammate is offline. |

![The Teams screen shows the Pioneers roster size, pooled FXP, personal contribution, earned reach, next unlock, and two standings](images/frontier-team-progression.png)

## Earn and use team reach

Player-attributed world FXP counts toward the world and toward the player's team at the time they earn it. Shared bonuses, such as World Challenge and event rewards, stay in the world ledger. Independent or linked dimensions' local FXP stays in the dimension ledger. Earned FXP stays with its original team when a player leaves or switches.

A team uses the active difficulty's world milestones to earn its own square reach around the shared Frontier origin. Survival and Adventure players can move, teleport, and use blocks only where that reach overlaps the world's currently unlocked territory. In Directional and Chunk Unlocks worlds, the world still has to confirm the expansion or claim. Teams can access the same blocks where their reaches overlap. World challenges, world upgrades, events, and dimension rules stay shared.

![An in-game notification announces the Pioneers' expansion to a 32-by-32-block reach](images/frontier-team-reach.png)
