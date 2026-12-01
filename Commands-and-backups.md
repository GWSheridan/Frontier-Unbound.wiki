# Commands and backups

| Command | What it does |
| --- | --- |
| `/frontier stats` | Shows current stage, territory dimensions or chunk count, FXP, and the next threshold or unlock price. |
| `/frontier leaderboard` | Lists up to ten player contributions. |
| `/frontier siege status` | Shows signup, the current wave, or the cooldown in alpha.54. |
| `/frontier siege join` | Opts you into the open Siege while you are near the arena. |
| `/frontier siege leave` | Withdraws you from the Siege. |
| `/frontier siege open`, `start`, or `stop` | Lets the world owner or a server administrator host or cancel a Siege. [Siege guide](Frontier-Siege) |
| `/frontier guardian status` | Shows the Guardian arena signup or the active phase in alpha.55. |
| `/frontier guardian join` or `leave` | Signs you up for the open Guardian fight or withdraws you from it. |
| `/frontier guardian open`, `start`, or `stop` | Lets the world owner or a server administrator host or cancel the Guardian fight. [Guardian guide](Frontier-Guardian) |
| `/frontier team status` or `leaderboard` | Shows your roster and team reach or the world team standings when Teams is enabled. [Team roster commands](Frontier-Teams#create-or-join-a-team) |
| `/frontier team enable confirm` or `disable` | Lets the world owner or administrator turn Teams on or off. [Enable Teams](Frontier-Teams#enable-teams) |
| `/frontier individual status` | Shows your personal FXP, reach, and next expansion when Individual Progression is enabled. [Individual Progression](Individual-Progression) |
| `/frontier individual enable confirm` or `disable` | Lets the world owner or administrator enable Individual Progression or return to Cooperative mode. [Enable Individual Progression](Individual-Progression#enable-individual-progression) |
| `/frontier competitive status` or `leaderboard` | Shows your race progress or the top ten by unlocked territory. [Competitive Progression](Competitive-Progression) |
| `/frontier hybrid status` | Shows your contribution, Hybrid FXP, and reward status in the alpha.60 source build. [Hybrid Progression](Hybrid-Progression) |
| `/frontier hybrid claim <reward>` | Claims a personal perk once your Hybrid FXP reaches its threshold. [Reward IDs](Hybrid-Progression#earn-and-claim-personal-rewards) |
| `/frontier hybrid enable confirm` or `disable` | Lets the world owner or administrator switch between Hybrid and Cooperative progression. [Enable Hybrid Progression](Hybrid-Progression#enable-hybrid-progression) |
| `/frontier prestige status` or `claim [rank]` | Shows your Prestige progress or claims the next eligible rank. In alpha.67, use `eternal_pioneer` as the rank ID to claim the final rank directly. [Frontier Prestige](Prestige) |
| `/frontier competitive enable <players\|teams> confirm` or `disable` | Lets the world owner or administrator select a race format or return to Cooperative mode. [Start a territory race](Competitive-Progression#start-a-territory-race) |
| `/frontier admin activate` | Explains activation for an existing world. |
| `/frontier admin activate confirm` | Activates Frontier after checking the starting column and online player positions. |
| `/frontier admin validate` | Validates the settings file and enabled campaign, upgrade, challenge, dimension, advancement reward, and difficulty preset datapacks for future activations. [Campaign datapacks](Campaign-datapacks#activate-and-validate) [Nexus upgrade datapacks](Nexus-upgrade-datapacks#validate-and-save) [World challenge datapacks](World-challenge-datapacks#validate-and-save) [Dimension rule datapacks](Dimension-rule-datapacks#validate-and-save) [Advancement reward datapacks](Advancement-reward-datapacks#validate-and-save) [Difficulty preset datapacks](Difficulty-preset-datapacks#select-and-validate-on-a-server) |
| `/frontier admin debug` | Reports progression status, saved settings, and the settings this world would use for activation. [Frontier diagnostics](#frontier-diagnostics) |
| `/frontier admin rewards` | Shows the active datapack block reward count and details of a rejected reload in alpha.68. [Block reward datapacks](Block-reward-datapacks#check-a-reload) |
| `/frontier admin export` | Exports the active settings snapshot into the world directory. |
| `/frontier admin backup` | Creates a timestamped progression backup. |
| `/frontier admin difficulty <preset> [confirm]` | Changes the preset when the world's difficulty lock permits it. Quote a saved difficulty ID such as `"frontier_example:trailblazer"`. Changes before first completion remove built-in preset mastery eligibility. [Difficulty locks](Difficulty-and-configuration) |
| `/frontier admin addxp <amount> [player]` | Grants FXP and optionally credits one player's contribution. |
| `/frontier admin dimensionxp <dimension> <amount>` | Grants local FXP in a visited independent or linked dimension. |
| `/frontier return` | Searches for a safe spot in the Overworld starting territory from another dimension when dimension progression is enabled. |

Administrator commands require the server's administrative command permission.

Use **Dashboard → Plan Expansion** to preview and confirm Directional growth. Use `/frontier stats` for both dimensions of the rectangle. Minecraft's `/worldborder get` reports a single size. [Directional expansion](Directional-expansion)

Use **Dashboard → Chunk Map** to preview and confirm a neighbouring chunk. On the server console, `frontier claim <chunkX> <chunkZ> <quotedCost>` uses the same balance, adjacency, and limit checks. Supply chunk coordinates from the map and the current price from `frontier stats`. [Chunk Unlocks](Chunk-Unlocks)

Use **Frontier Nexus → World Upgrades** to review purchases. The owner or a server administrator can use `/frontier upgrade <id> <quotedCost>` with the current upgrade price. For example, `/frontier upgrade nether_wayfinding 90` uses the default price for Nether Wayfinding in a world with a managed Nether. For an in-game purchase above Basic, first open a Nexus of the required tier or higher and stay within use range. The server console can purchase at any tier and still checks the price, balance, prerequisites, and territory rules. [World Upgrades](Frontier-Nexus#buy-world-upgrades)

The main progression file is `data/frontierunbound/progression.json` inside the world directory. Difficulty history and advancement FXP claims are part of that progression file. Back up the full world to preserve player advancement screens alongside the Frontier ledger. Export writes a settings preset for future activation. Backup writes a progression snapshot with the world’s recorded history. Keep full world backups as well as Frontier snapshots. If a progression file cannot be read, preserve it and inspect the server log before repairing a copy.

## Frontier diagnostics

In the [alpha.80 source build](https://github.com/GWSheridan/Frontier-Unbound/tree/78a4c7b12b928f4196fee945a350cc647f03ddfb), run `/frontier admin debug` in game or `frontier admin debug` in the server console. This read-only report requires administrative command permission.

- **World progression** shows whether the world is active, inactive, or has an unreadable save. Active worlds show their saved difficulty, expansion mode, and difficulty lock. If the latest progression write failed, check the server log for details.
- **Activation settings** checks the settings Frontier would use to activate this world. It applies the server preset, world setup preset, and enabled Frontier settings datapacks. Invalid inputs identify the source of the error. A valid result covers the settings check. Activation still checks the spawn and online player positions.

![Frontier diagnostics shows saved Normal and Classic settings with a valid Hard and Directional activation preset](images/admin-debug-settings.png)

![Frontier diagnostics identifies an invalid world setup preset while the saved progression is active](images/admin-debug-invalid-preset.png)
