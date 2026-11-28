# Frontier advancements

In Minecraft, open **Pause Menu → Advancements** and select the **Frontier Unbound** compass tab. The parchment map contains the ten world stages from Humble Beginnings to Frontier Unbound. Drag the map to follow branches beyond the visible area. Hover over an icon for its requirement.

![The Frontier Unbound advancements tab with territory and Nexus goals branching from the compass](images/advancements-frontier-tab.png)

## Territory and dimensions

| Goal | How to complete it |
| --- | --- |
| A Wider Horizon | Let the Classic border grow, confirm an edge expansion in Directional mode, or unlock your starting chunk in Chunk Unlocks. |
| Take a Bearing | Confirm an expansion from **Plan Expansion** in a Directional world. |
| Plot by Plot | Purchase a neighbouring chunk after unlocking the starting chunk. |
| Charted Depths | Unlock the first territory expansion in a Nether managed by **Dimension Progression**. |

![The Charted Depths tooltip shows the first managed Nether expansion requirement](images/advancements-charted-depths.png)

[Directional expansion](Directional-expansion) · [Chunk Unlocks](Chunk-Unlocks) · [Dimension progression](Dimension-progression)

## Nexus and world upgrades

| Goal | How to complete it |
| --- | --- |
| Compass in Stone | Take a Basic Frontier Nexus from the result slot after crafting it. Each player crafts their own to earn this advancement. |
| Foundations of Power | Buy the world's first shared upgrade. |
| A Place for Every Tool | Own a shared upgrade in each of three different branches. For example, buy Prospector’s Ledger in Mining, Harvest Records in Agriculture, and Vanguard Discipline in Combat. |

One player can make purchases for everyone. Each player earns the shared goals when the world meets the requirement or when they join a world that already has. [Frontier Nexus recipes and World Upgrades](Frontier-Nexus)

## Difficulty mastery

Reach the final configured Frontier stage using the same named Frontier difficulty from world activation through completion. The seven preset goals sit beyond **Frontier Unbound** in the advancement tree. A qualifying world earns its own preset goal, and players who join later receive that shared goal.

| Frontier difficulty | Advancement |
| --- | --- |
| Peaceful | A Gentle Beginning |
| Casual | Taking It Easy |
| Normal | The True Pioneer |
| Hard | Against the Odds |
| Extreme | Beyond Extreme |
| Nightmare | Surviving the Nightmare |
| Legendary | Living Legend |

![Living Legend is awarded on the native Frontier tab after finishing on Legendary](images/advancements-living-legend.png)

Every preset used before first completion is recorded in the world save. Changing Frontier difficulty before completion, including an administrator change or a later return to the starting preset, removes preset mastery eligibility. Difficulty changes after first completion preserve the earned result. Minecraft’s separate combat difficulty can be changed independently. Custom Frontier difficulty can earn the normal stage goals.

**No Turning Back** requires a permanent lock as well as final stage completion. **Uncompromising** requires a permanently locked Legendary world. **Living Legend** can also be earned in an unlocked or soft-locked world that stayed on Legendary from activation through completion.

![World Setup review shows Frontier difficulty Legendary and a permanent lock before creation](images/advancements-legendary-world-setup.png)

![Uncompromising is awarded after completing a permanently locked Legendary world](images/advancements-uncompromising.png)

A permanent lock in a pre-alpha.15 save verifies its preset from activation. Older unlocked and soft-locked worlds keep their earned stage goals and continue progressing. Their earlier preset history is unknown. Restoring a backup restores the history recorded in that backup.

[Difficulty presets and locks](Difficulty-and-configuration)

## Frontier XP rewards

In **0.1.0-alpha.16**, **Compass in Stone** awards **20 Frontier XP once per player** when they earn it. Use a crafting table and take the Basic Frontier Nexus from the result slot. The reward goes to the shared Overworld balance and credits the crafter’s contribution.

![A crafting table shows the completed Basic Frontier Nexus recipe in Minecraft](images/advancement-reward-nexus-crafting.png)

The payout appears in the Frontier overlay. Move, scale, or hide it under **Options → Frontier Notifications**. [Notification settings](Notifications)

![The top-left Frontier overlay confirms a 20 FXP reward for Compass in Stone](images/advancement-reward-compass-overlay.png)

A preset can configure exact rewards for eligible vanilla or modded advancements. Use **PLAYER** for a separate claim per player or **WORLD** for one claim across the whole world. Both add to the shared Overworld balance. A WORLD reward leaves individual contribution totals unchanged. [Configure advancement FXP](Difficulty-and-configuration#advancement-rewards)

Configured rewards apply to new completions by survival or adventure players. Existing completion records stay visible in the tab. Saved claims prevent a repeat payout after revocation, re-granting, or restarting the server. Frontier stage, territory, upgrade, and mastery goals award recognition in the tab and stay outside the FXP rule set. Eligible vanilla completions without an exact rule still use the world’s regular advancement reward rules.

## Edit advancement rewards in-game

1. Start creating a new world and choose **Modpack Developer** in Frontier setup. Import an existing preset if you want to edit it.
2. Choose **Advancement Rewards…** and search by advancement name or namespaced ID. Search includes eligible entries from the data packs selected for this world. An imported rule for an absent pack remains editable.
3. Choose an advancement. Enter a whole FXP amount from 0 to 1,000,000 and choose **Player** or **World** under **Once per**. Choose **Save Rule**. A zero-value rule suppresses the legacy payout for that ID. **Remove Rule** deletes the exact rule. Other eligible advancements then use the regular reward settings.
4. Choose **Validate** to check your preset. The result lists how many saved rules reference advancements absent from the loaded packs.
5. Choose **Export Preset** to write the JSON to `config/frontierunbound-presets`, or **Done** to use the edited settings in the new world.

![The editor shows Stone Age set to 48 Frontier XP once per world](images/advancement-editor-rule.png)

![The filtered catalogue shows two saved reward rules and a successful preset validation](images/advancement-editor-validated.png)

For a dedicated server, install the exported preset before activating Frontier. [Preset fields and rules](Difficulty-and-configuration#advancement-rewards)

## Existing worlds

Joining an existing world fills in shared goals that its saved progress already meets. Craft and take a Basic Nexus to earn Compass in Stone if that personal advancement is still incomplete.
