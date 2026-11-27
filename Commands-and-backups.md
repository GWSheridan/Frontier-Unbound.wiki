# Commands and backups

| Command | What it does |
| --- | --- |
| `/frontier stats` | Shows current stage, territory dimensions or chunk count, FXP, and the next threshold or unlock price. |
| `/frontier leaderboard` | Lists up to ten player contributions. |
| `/frontier admin activate` | Explains activation for an existing world. |
| `/frontier admin activate confirm` | Activates Frontier after checking the starting column and online player positions. |
| `/frontier admin validate` | Validates the settings file for future activations. |
| `/frontier admin export` | Exports the active settings snapshot into the world directory. |
| `/frontier admin backup` | Creates a timestamped progression backup. |
| `/frontier admin difficulty <preset> [confirm]` | Changes the preset when the world's difficulty lock permits it. |
| `/frontier admin addxp <amount> [player]` | Grants FXP and optionally credits one player's contribution. |
| `/frontier admin dimensionxp <dimension> <amount>` | Grants local FXP in a visited independent or linked dimension. |
| `/frontier return` | Searches for a safe spot in the Overworld starting territory from another dimension when dimension progression is enabled. |

Administrator commands require the server's administrative command permission.

Use **Dashboard → Plan Expansion** to preview and confirm Directional growth. Use `/frontier stats` for both dimensions of the rectangle. Minecraft's `/worldborder get` reports a single size. [Directional expansion](Directional-expansion)

Use **Dashboard → Chunk Map** to preview and confirm a neighbouring chunk. On the server console, `frontier claim <chunkX> <chunkZ> <quotedCost>` uses the same balance, adjacency, and limit checks. Supply chunk coordinates from the map and the current price from `frontier stats`. [Chunk Unlocks](Chunk-Unlocks)

Use **Frontier Nexus → World Upgrades** to review and purchase Survey Lines. The owner or a server administrator can use `/frontier upgrade survey_lines <quotedCost>` with the current upgrade price. The server checks the territory mode, starting chunk, shared balance, and purchase history. [World Upgrades](Frontier-Nexus#buy-survey-lines)

The main progression file is `data/frontierunbound/progression.json` inside the world directory. Export and backup commands write beside it. Keep full world backups as well as Frontier snapshots. If a progression file cannot be read, preserve it and inspect the server log before repairing a copy.
