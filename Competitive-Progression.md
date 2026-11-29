# Competitive Progression

Competitive Progression is available in 0.1.0-alpha.59. Use matching Frontier Unbound builds on the server and its clients. [Download 0.1.0-alpha.59](https://github.com/GWSheridan/Frontier-Unbound/releases/tag/v0.1.0-alpha.59)

## Start a territory race

Frontier progression must already be active. The world owner or a server administrator can choose the race format. Back up the world, gather players at the shared Frontier origin, and keep a safe place to stand there.

| Command | What it does |
| --- | --- |
| `/frontier competitive enable players confirm` | Starts or resumes the player race. Each player earns their own FXP and Overworld reach. |
| `/frontier competitive enable teams confirm` | Starts or resumes the team race. Teammates pool race FXP and share a reach. |
| `/frontier competitive status` | Shows your rank, unlocked area, race FXP, and reach. |
| `/frontier competitive leaderboard` | Lists the top ten standings. |
| `/frontier competitive disable` | Returns to Cooperative progression and saves both race histories. |

Press **M**, then choose **Race** to see your rank, territory, next reach milestone, and the leaders.

![The player race shows two players ranked by their unlocked Overworld area](images/competitive-player-race.png)

## Join a team race

Use the regular team roster commands. Create a team with `/frontier team create <name>`, invite an online player with `/frontier team invite <player>`, or accept an invitation with `/frontier team accept <name>`. Use `/frontier team status` to see your roster or invitations. Unaffiliated players use the shared starting area. A team appears in the standings once it earns race FXP. [Frontier Teams](Frontier-Teams)

![The team race shows the Surveyors leading with 1,024 unlocked block columns and the Wayfinders in second place](images/competitive-team-race.png)

## Score territory

Player-attributed world FXP earned during a race counts for the current entrant and for the shared world. Shared challenge and event bonuses advance the world ledger. Earlier world, personal, and team FXP stay with their original ledgers. In a team race, FXP stays with the team that earned it if a player changes teams.

Standings count unlocked Overworld block columns inside each entrant's reach. Equal areas share a rank, regardless of FXP. In Directional and Chunk Unlocks worlds, the world still has to extend an edge or claim a chunk before that land can count. Competitors can access the same blocks where their reaches meet.

Player and team race scores save separately across restarts and mode switches. Enabling another progression mode pauses the race. Choose the race format again to resume its saved scores.
