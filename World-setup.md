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

If the installed `config/frontierunbound.json` uses Soft or Permanent lock, the pack controls difficulty, progression, expansion mode, FXP rules, and advancement rewards. The Casual Player controls and imported presets can still set the starting width within the installed maximum and turn the starter kit on or off.

### Preview progression

In the [alpha.79 source build](https://github.com/GWSheridan/Frontier-Unbound/tree/27c076ee8b01aeec395da32eb268e8a4f6a3f5c5), choose **Progression Preview** in **Modpack Developer** setup after importing your preset. You can also preview the defaults. Any campaign or difficulty definitions loaded from enabled datapacks are included in the preview.

Enter a simulated total in **Simulated earned FXP** or step between thresholds with **Previous milestone** and **Next milestone**. The preview starts at zero and shows the stage, milestone, and next FXP threshold for the effective preset. Choose **Back** to return to the preset.

- **Classic** shows the projected Overworld border size.
- **Directional** shows the edge growth you could allocate. Choose which edges to grow after creating the world.
- **Chunk Unlocks** shows the starting chunk cost and whether the simulated balance covers it. The preview assumes you start with zero FXP and spend nothing before that purchase.

![Classic preview at 160 FXP shows Survival, a 16 × 16 border, and the next milestone at 320 FXP](images/progression-preview-classic.png)

![Chunk Unlocks preview at 2 FXP shows that the starting chunk is affordable and the next Trailblazer milestone is at 3 FXP](images/progression-preview-chunks.png)

### Browse registries

In the [alpha.81 source build](https://github.com/GWSheridan/Frontier-Unbound/tree/19e9dbce4c7733f74f4895efe2afa34d56b0be76), open **Modpack Developer → Registry Browser**. To include entries from a datapack, enable it under **More → Data Packs** before opening Frontier setup.

Choose a category and search by name or namespaced ID. Sort by **ID** or **Name**, then select a result to copy its full ID. The browser covers blocks, items, entities, bosses, biomes, structures, dimensions, advancements, recipes, and tags.

**Tags** shows the owning registry beside each readable name and copies the ID with its leading `#`. **Bosses** includes the Ender Dragon, Wither, Frontier Guardian, and entities listed by enabled packs in `#c:bosses` or `#minecraft:bosses`.

![Registry Browser finds Frontier Nexus blocks by name and copies the Advanced Nexus ID](images/registry-browser-blocks.png)

![Registry Browser shows block and item tags supplied by an enabled example datapack](images/registry-browser-tags.png)

### Edit FXP rules

In the [alpha.82 source build](https://github.com/GWSheridan/Frontier-Unbound/tree/33bb9d909125c3058d40190814a95db9241ba772), open **Modpack Developer → FXP Rule Editor**. The list shows rules in priority order. Search by activity, selector, or dimension to find a rule.

1. Select a rule to edit or choose **Add Rule**. Enter an activity, selector, and FXP amount. Leave **Dimension** blank to match any dimension. **Browse IDs** opens Registry Browser, where you can copy an ID and return to the form.
2. Set **Priority position** to place the rule in the full list. Position 1 runs first. A matching rule with 0 FXP excludes the entry from later rules.
3. Choose **Save Rule**, then **Apply to Preset**. Back in Modpack Developer setup, choose **Export Preset** to share the JSON or **Review** to use it when creating the world.

The editor changes the preset’s main `rewards` list. Dimension-specific override lists and datapack rules keep their existing priority. [Reward selectors and overrides](Difficulty-and-configuration#fxp-reward-rules)

![The FXP Rule Editor sets a priority-one stone mining rule to award 7 FXP in the Overworld](images/fxp-rule-dimension.png)

![The ordered FXP rule list shows the stone override followed by a rule for the Basic Nexus](images/fxp-rule-order.png)

### Edit progression milestones

In the [alpha.83 source build](https://github.com/GWSheridan/Frontier-Unbound/tree/46f78d924110dd1da13be829740344207e0798fb), open **Modpack Developer → Progression Editor**. Search by stage name, stage ID, or base FXP. The list shows base and difficulty-adjusted FXP alongside the configured territory width.

1. Select an existing milestone or choose **Add Milestone**. Enter its **Base FXP** and **Territory width**. Give a named stage a unique ID and display name, or leave both stage fields blank for a territory expansion.
2. Choose **Save Milestone**. The editor orders milestones by base FXP and validates the whole campaign. FXP and widths must increase. The first and last milestones must be named stages, and the first stage uses 0 FXP and width 1.
3. Choose **Apply to Preset**, then use **Progression Preview** to check the result at the selected difficulty. Choose **Export Preset** to share the JSON or **Review** to use it in the new world.

Soft and Permanent locks on the installed server preset disable this editor. When an enabled campaign datapack supplies the milestones, **Progression Preview** shows that campaign. [Campaign datapacks](Campaign-datapacks)

![The milestone form sets Quartz Trail to 12 base FXP and 6 blocks of territory width](images/progression-editor-milestone.png)

![The ordered campaign shows Quartz Trail between existing milestones with a 24 FXP requirement at Hard difficulty](images/progression-editor-ordered.png)

### Edit difficulty presets

In the [alpha.84 source build](https://github.com/GWSheridan/Frontier-Unbound/tree/9a07b9e202ae63ea66104967bffc5db5a4152ce0), open **Modpack Developer → Difficulty Editor**.

1. Choose **Add Preset** and enter a namespaced ID, a display name, and an FXP multiplier. The multiplier accepts 0.001 to 10,000 with up to six decimal places. Select an existing named preset to update its name or multiplier.
2. Use the **Difficulty** selector to choose the difficulty for the world. The editor shows the first milestone requirement for that choice. To remove the selected named preset, choose another difficulty first.
3. Choose **Apply to Preset**, then **Progression Preview** to check the rest of the campaign. Use **Export Preset** to share the named definitions and selected difficulty, or **Review** to use them in the new world.

Enabled datapacks supply read-only entries marked **Datapack**. Installed Soft and Permanent locks disable editing. [Difficulty preset datapacks](Difficulty-preset-datapacks)

![The Difficulty Editor form sets Pathfinder to a 2.5× FXP multiplier](images/difficulty-editor-preset.png)

![With Pathfinder selected, the Difficulty Editor shows a 5 FXP first milestone and marks Trailblazer as a datapack preset](images/difficulty-editor-selection.png)

### Edit border rules

In the [alpha.85 source build](https://github.com/GWSheridan/Frontier-Unbound/tree/66fc1056702740bbef65129b549b08236a46ea77), open **Modpack Developer → Border Editor** and choose the Overworld expansion mode.

- **Classic** supports a starting width, a maximum width, and an animation duration from 0 to 1,200 ticks. Use 0 ticks for instant growth.
- **Directional** supports a starting width and a maximum allocation. Allocation is the current width plus depth minus the starting width. Choose an edge in-game when a milestone makes growth available. [Directional expansion](Directional-expansion)
- **Chunk Unlocks** starts in one column. Set the cost to open the starting chunk, the base cost of a neighbouring chunk, the total claim limit, and whether a shared corner counts as adjacent. Prices are in spendable FXP, and the limit includes the starting chunk. [Chunk Unlocks](Chunk-Unlocks)

Choose **Apply to Preset** to save the selected mode and its fields, then check the result in **Progression Preview**. Use **Export Preset** to share the settings or **Review** to use them in the new world. Installed Soft and Permanent locks disable Border Editor.

![The Border Editor sets a Classic starting width of 5 blocks, a maximum width of 11, and a 40-tick animation](images/border-editor-classic.png)

![The Border Editor sets a 4 FXP starting chunk price, a 7 FXP neighbour price, a three-chunk limit, and corner adjacency](images/border-editor-chunks.png)

### Edit dimension rules

In the [alpha.86 source build](https://github.com/GWSheridan/Frontier-Unbound/tree/d1c2a63d3672299d76851666981a428d8b0421eb), open **Modpack Developer → Dimension Editor**. Turn on **Dimension progression**, then search for a dimension by name or ID. Use the main campaign and Border Editor for the Overworld.

1. Select a dimension. Set the **Entry gate** in earned Overworld FXP and the **Expansion multiplier** that applies alongside world difficulty. Select **Independent** for local FXP, **Shared** for Overworld FXP, or **Linked** for local FXP with additional Overworld gates on expansion steps.
2. Open the first step to set the starting width. Use **Add Step** or select an existing step to set its base FXP and width. In Linked mode, also set the Overworld FXP required for that step. Base FXP and widths must increase. Linked Overworld gates must stay the same or increase. The Nether needs a starting width of at least 16 blocks, and the End needs at least 256.
3. Choose **Save Rule**, then **Apply to Preset**. Choose **Review** to create the world or **Export Preset** to reuse the settings. Use **Cancel** in the catalogue to discard edits since opening the editor.

The **Fallback for modded dimensions** entry applies to registered modded dimensions without their own rule. Select one of those dimensions to create its own rule using the fallback as a starting point. Saving a change from Linked to another mode clears the Overworld gates on the expansion steps. Existing local FXP reward rules carry forward and can be authored in preset JSON or a datapack.

Enabled datapacks supply read-only entries marked **Datapack rule**. Installed Soft and Permanent locks allow inspection and disable editing. [Dimension rule datapacks](Dimension-rule-datapacks)

![Dimension Editor catalogue with dimension progression enabled and preset rules for the Nether and End](images/dimension-editor-catalogue.png)

![Linked Nether rule with a 24 Overworld FXP entry gate, a 1.5 expansion multiplier, and a 48-block step requiring 100 Overworld FXP](images/dimension-editor-linked-nether.png)

### Edit world challenges

In the [alpha.87 source build](https://github.com/GWSheridan/Frontier-Unbound/tree/cdd965dee8498f530734103cd78a6fa65f76df6c), open **Modpack Developer → Challenge Editor**. Search by name or ID to find a bundled, custom, or datapack challenge.

1. Select a bundled challenge to set its target and shared FXP reward. Set the target to zero to disable it. Workshop Circuit supports up to six distinct workstation types.
2. To create a custom challenge, choose **Add Challenge**. Enter a unique namespaced ID, display name, and description. Choose **Mine block** or **Defeat entity**, then use **Pick Registry Entry** to select a block or entity type by name or ID. Set a positive target and a reward from zero to 1,000,000 FXP.
3. Choose **Save Challenge**, then **Apply to Preset**. Choose **Review** to use the draft in a new world, or **Export Preset** to reuse it. Use **Cancel** in the catalogue to discard pending changes.

Datapack entries are read-only. Datapack and preset definitions share the limit of 64 custom challenges. Installed Soft and Permanent locks allow inspection. Custom challenges track eligible player activity in unlocked Overworld territory and pay a one-time reward into the shared FXP balance. Find active goals under **M → World Challenges**. [World Challenges](World-Challenges) · [Datapack definitions](World-challenge-datapacks)

![Creating Tuff Collection with a target of 3 natural tuff blocks and a reward of 30 shared FXP](images/challenge-editor-custom.png)

![The World Challenges screen shows the completed Tuff Collection and Zombie Patrol goals in the new world](images/challenge-editor-complete.png)

For configuration on dedicated servers, follow the server guide. [Dedicated servers](Dedicated-servers)
