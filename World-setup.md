# World setup

In singleplayer, choose **Create New World** and set the Minecraft options you want, such as the name and seed. Choose **Create New World** again to open Frontier Unbound setup. You can go back to change the Minecraft options before creating the world.

From alpha.69, enable a campaign under **More → Data Packs** before opening Frontier setup. The review shows the enabled datapack's final FXP milestone. [Campaign datapacks](Campaign-datapacks)

From alpha.74, you can enable a difficulty pack in the same menu. Its named difficulties appear in the Casual Player selector. [Difficulty preset datapacks](Difficulty-preset-datapacks)

![The Frontier Unbound setup screen offers Casual Player and Modpack Developer](images/setup-chooser.png)

## Casual Player

1. Choose one of the seven Frontier difficulties, or choose **Custom** and enter a Frontier XP multiplier. Turn **Dimension progression** on here if you want Frontier territory and travel rules in the Nether and the End. The final review shows the selected settings.
2. Choose **Classic** for automatic square expansion, **Directional** to select an edge for each expansion, or **Chunk Unlocks** to purchase neighbouring chunks on a map. Classic and Directional accept a starting width in blocks. Chunk Unlocks always starts with one column. Select a starter kit preference and difficulty lock.
3. Choose **Review** and check the settings. A new Permanent lock requires **Lock and Create**. **Back** lets you revise the choices before creating the world.

![The Casual Player setup shows Directional expansion selected for a 1-block starting territory](images/setup-territory.png)

![The review confirms Normal difficulty, a 1 by 1 starting territory, and dimension progression enabled](images/setup-review.png)

When the world opens, use `/frontier stats` to check your difficulty and territory. [Getting started](Getting-started)

![The territory screen shows Chunk Unlocks selected and a single starting column](images/chunk-setup.png)

Follow the map walkthrough to unlock your first full chunk. [Chunk Unlocks](Chunk-Unlocks)

![The difficulty screen has Dimension progression turned on for this new world](images/dimensions-setup.png)

The review screen shows whether dimension progression is enabled. [Dimension progression and portal travel](Dimension-progression)

## Modpack Developer

Choose **Modpack Developer** to work with presets in the same JSON format as the server configuration. Drop a preset onto the page or enter its path and select **Import**. Invalid files leave the current selection in place.

Choose **Advancement Rewards…** to search loaded advancement names or IDs and set one-time FXP rewards. The editor can validate and export the preset. Choose **Done** to return to setup with the edited preset. [Advancement reward editor walkthrough](Advancements#edit-advancement-rewards-in-game)

Choose **Export Preset** to save the displayed world configuration under `config/frontierunbound-presets`. Choose **Review** to use it in the new world. The game stores the chosen settings with that world.

![Modpack Developer setup shows the Advancement Rewards button and the location of the exported preset](images/setup-presets.png)

If the installed `config/frontierunbound.json` uses Soft or Permanent lock, the pack controls difficulty, progression, expansion mode, and advancement rewards. The Casual Player controls and imported presets can still set the starting width within the installed maximum and turn the starter kit on or off.

For configuration on dedicated servers, follow the server guide. [Dedicated servers](Dedicated-servers)
