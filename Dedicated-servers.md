# Dedicated servers

Install the loader's Minecraft 26.3 server with Java 25. Place the matching Frontier Unbound JAR in the server's `mods` directory. On Fabric, also add the matching Fabric API JAR. Keep server and client copies on the same Minecraft and mod versions.

For a fresh world, put any [server settings](Difficulty-and-configuration) in `config/frontierunbound.json` before the first startup. The server log records the selected starting column after successful activation.

An existing world stays inactive until an administrator confirms activation. Test activation on a copy, since a narrow starting border can block access to players' bases. Choose a suitable `startingWidth` before activation, and have online players gather within that territory. Use `/frontier admin activate` for the warning and `/frontier admin activate confirm` when ready.

Frontier XP is cooperative. Everyone contributes to the same world milestone, and `/frontier leaderboard` shows individual contributions. In both modes, Frontier controls Overworld territory. A Directional world requires a compatible Frontier Unbound client on every connection. [Directional expansion](Directional-expansion)
