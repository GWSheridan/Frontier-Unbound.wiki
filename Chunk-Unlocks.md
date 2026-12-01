# Chunk Unlocks

In world setup, choose **Casual Player**, then set **Expansion** to **Chunk Unlocks**. A dedicated server can set `"expansionMode": "CHUNK"` before activating a world. The mode uses a shared FXP balance. Players can inspect the map, and the singleplayer world owner or a server administrator can confirm purchases. [World setup](World-setup) · [Dedicated servers](Dedicated-servers)

## Open the starting chunk

1. Mine the block below your feet in the 1 × 1 starting column to complete the survey.
2. Press **M**, choose **Chunk Map**, and select the central cell marked with the origin dot. It shows the starting chunk and its price.
3. Choose **Confirm Unlock**. The first purchase costs **2 spendable FXP** with the bundled settings and opens the full **16 × 16** starting chunk.

![The interactive map selects the starting chunk and shows its 2 FXP price](images/chunk-bootstrap.png)

## Unlock neighbouring land

Green cells are unlocked. Gold-brown cells are neighbouring chunks that you can select. Click one to see its coordinates and price. **Confirm Unlock** becomes available when the selected chunk can be claimed and the world has enough spendable FXP. With the default rules, each additional chunk costs **6 FXP** and must share an edge with unlocked land.

![The map shows an unlocked starting chunk and previews the neighbouring chunk to its east](images/chunk-neighbour.png)

Use the buttons below the map to pan, or focus the grid and use the keyboard arrows to move the selection. **Origin** recentres the map on the starting chunk. The grid shows territory status and coordinates without loading or displaying terrain through the map.

Purchases preserve lifetime earned FXP and the world's stage. Separate limits and optional corner adjacency can be configured before activation. [Chunk rules and configuration](Difficulty-and-configuration)

From the alpha.85 source build, use **Border Editor** in Modpack Developer setup to set both prices, the claim limit, and the adjacency rule. [Edit border rules](World-setup#edit-border-rules)

Buy **Survey Lines** through either Frontier Nexus tier to reduce the default neighbouring chunk price to **5 FXP**. From 0.1.0-alpha.10, buy **Chartered Routes** through a Reinforced Nexus to reduce it further to **4 FXP**. Survey Lines is a prerequisite. The map shows the current price before confirmation. [Expansion upgrades](Frontier-Nexus#buy-survey-lines)

![The chunk map previews a neighbouring chunk at its discounted 4 FXP price after Chartered Routes](images/chunk-chartered-price.png)

![The map shows an L-shaped territory with the diagonal gap still locked](images/chunk-expanded.png)

## Territory in play

The blue vanilla border marks the starting column. After you buy the full chunk, use the Chunk Map to check the shape of your unlocked territory. The server checks movement, player teleport destinations, and direct block interactions against the unlocked chunks. Minecraft's `/tp` can print a success message even when the player remains in place.

For Nether travel, a return portal needs a valid landing inside unlocked Overworld territory. Portal generation searches for room entirely inside unlocked chunks. With dimension progression enabled, Frontier can redirect a failed return to safe ground near the Overworld starting column. [Dimension progression and portal travel](Dimension-progression)
