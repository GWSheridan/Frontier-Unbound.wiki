# Dedicated servers

Install the loader's Minecraft 26.3 server with Java 25. Place the matching Frontier Unbound JAR in the server's `mods` directory. On Fabric, also add the matching Fabric API JAR. Keep server and client copies on the same Minecraft and mod versions.

For a fresh world, put any [server settings](Difficulty-and-configuration) in `config/frontierunbound.json` before the first startup. The server log records the selected starting column after successful activation.

An existing world stays inactive until an administrator confirms activation. Test activation on a copy, since a narrow starting border can block access to players' bases. Choose a suitable `startingWidth` for Classic or Directional. Chunk Unlocks begins in a single column. Have online players gather within the starting territory before running `/frontier admin activate confirm`.

From the alpha.80 source build, run `frontier admin debug` in the server console to compare the world's saved settings with the settings used for activation. The report identifies an unreadable save and invalid settings inputs. [Frontier diagnostics](Commands-and-backups#frontier-diagnostics)

To use custom stages in alpha.69, enable a campaign datapack before activation. `/frontier admin validate` checks the selected campaign. Active worlds retain their saved stages after a reload. [Campaign datapacks](Campaign-datapacks#activate-and-validate)

Frontier XP is cooperative. Everyone contributes to the same world milestone, and `/frontier leaderboard` shows individual contributions. Frontier territory applies in the Overworld. Directional and Chunk Unlocks require a compatible Frontier Unbound client on every connection. [Directional expansion](Directional-expansion) · [Chunk Unlocks](Chunk-Unlocks)

Players can browse World Upgrades through any Nexus tier. Administrators can buy each upgrade once for the shared world. The bundled Protection and Dimensions upgrades require an Enchanted Nexus in-game. Nether Wayfinding also requires a managed Nether. Fortune and Automation require an Ancient Nexus in-game. Foundry Charter credits the shared world ledger from eligible furnace completions, and all players and furnaces share the same allowance. Configure definitions, prices, and prerequisites in the preset before activation. [Frontier Nexus](Frontier-Nexus) · [Configure the upgrade tree](Difficulty-and-configuration#world-upgrade-tree)

Alpha.57 adds opt-in Teams for active Frontier worlds. Use matching client and server builds and gather players at the Frontier origin before enabling it. Back up the main progression file with the world to preserve team rosters and FXP. [Frontier Teams](Frontier-Teams)

Alpha.58 adds opt-in Individual Progression. The server saves each player's FXP and reach in the world progression file. Switching between Teams and Individual preserves both histories. [Individual Progression](Individual-Progression)

Alpha.59 adds player and team races. Use matching client and server builds. The world progression file retains each race format's scores across mode switches and restarts. [Competitive Progression](Competitive-Progression)

The alpha.60 source build adds opt-in Hybrid Progression. Back up the world progression file to preserve personal Hybrid FXP and claimed perks along with shared world progress. [Hybrid Progression](Hybrid-Progression)

Set `dimensions.enabled` to `true` in the activation preset to manage configured dimensions. Players need matching client and server builds for those worlds. [Dimension progression](Dimension-progression)
