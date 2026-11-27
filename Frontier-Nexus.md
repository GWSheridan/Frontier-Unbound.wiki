# Frontier Nexus and World Upgrades

The Frontier Nexus is a craftable block that opens the World Dashboard, Territory Map, and World Upgrade Tree. **0.1.0-alpha.10** adds the Reinforced tier and a tree with Expansion, Mining, and Agriculture upgrades. Both tiers use the same world progression. The Territory Map is available in Directional and Chunk Unlocks worlds.

![Reinforced and Basic Frontier Nexus blocks placed beside each other in the Overworld](images/nexus-tiers.png)

## Craft and use the Basic Nexus

Arrange **4 stone bricks**, **2 iron ingots**, **2 copper ingots**, and **1 emerald** in a crafting table.

| | Left | Middle | Right |
| --- | --- | --- | --- |
| Top | Stone bricks | Iron ingot | Stone bricks |
| Middle | Copper ingot | Emerald | Copper ingot |
| Bottom | Stone bricks | Iron ingot | Stone bricks |

The recipe appears in the recipe book when you obtain an emerald.

## Craft and use the Reinforced Nexus

Combine a **Basic Frontier Nexus**, **3 iron ingots**, **3 copper ingots**, and **2 emeralds** in a crafting table.

| | Left | Middle | Right |
| --- | --- | --- | --- |
| Top | Iron ingot | Iron ingot | Iron ingot |
| Middle | Emerald | Basic Nexus | Emerald |
| Bottom | Copper ingot | Copper ingot | Copper ingot |

The recipe appears in the recipe book when you obtain a Basic Nexus. Both blocks are under **Functional Blocks** in Creative. Place a Nexus inside unlocked territory and press your normal **Use Item/Place Block** control to open it. Use a pickaxe to recover it when moving it.

![The Reinforced Nexus menu shows the world stage, spendable FXP, and shortcuts to the dashboard, map, and upgrades](images/nexus-reinforced-menu.png)

## Buy world upgrades

1. Use either Nexus and choose **World Upgrades**.
2. Select **Branch** to switch between Expansion, Mining, and Agriculture. Choose an upgrade to see its effect, required tier, prerequisites, and price.
3. Choose **Review purchase**, then **Confirm purchase**. The singleplayer world owner or a server administrator can confirm. Other players can browse.
4. For a Reinforced upgrade, open the tree from a Reinforced Nexus and stay within use range until the purchase completes.

![The Basic Nexus can preview Chartered Routes and its 5 to 4 FXP price change, with a Reinforced tier requirement shown](images/nexus-chartered-tier-lock.png)

When a large GUI scale or a small window leaves less room, the tree shows one upgrade at a time. Use the arrow buttons beside **Branch** to browse the branch.

![The compact tree keeps the selected upgrade, prerequisites, arrows, and purchase controls visible at a large GUI scale](images/nexus-compact-scale.png)

## Buy Survey Lines

Open the full starting chunk in a **Chunk Unlocks** world and choose **Expansion → Survey Lines**. Survey Lines costs **12 spendable FXP** and lowers the default neighbouring chunk price from **6 to 5 FXP**. It carries forward from alpha.9 saves.

**Chartered Routes** needs Survey Lines and a Reinforced Nexus. It costs **35 FXP** and lowers the default price from **5 to 4 FXP**. Both discounts round down to a whole FXP saving and leave the starting chunk price unchanged.

![The Reinforced Nexus lets the player confirm buying Chartered Routes for 35 FXP](images/nexus-chartered-purchase.png)

## Mining and Agriculture

| Branch | Upgrade | Nexus tier | Cost | Effect |
| --- | --- | --- | ---: | --- |
| Mining | Prospector's Ledger | Basic | 20 FXP | +1 FXP on eligible Overworld mining rewards |
| Mining | Deep Survey | Reinforced | 45 FXP | +2 FXP on eligible Overworld mining rewards. Requires Prospector's Ledger |
| Agriculture | Harvest Records | Basic | 20 FXP | +1 FXP on eligible Overworld harvest rewards |
| Agriculture | Granary Network | Reinforced | 45 FXP | +2 FXP on eligible Overworld harvest rewards. Requires Harvest Records |

Each activity uses the strongest purchased bonus. A bonus applies when the activity already earns FXP, so tracked player-placed stone still earns zero. Purchases use the shared spendable balance and preserve lifetime earned FXP and the world stage. All purchases survive restarts and remain active when a Nexus is broken or replaced.

![The Mining branch shows Deep Survey, its bonus, and its Prospector's Ledger prerequisite](images/nexus-mining-branch.png)

![The Agriculture branch shows Harvest Records as owned and Granary Network ready to buy from a Reinforced Nexus](images/nexus-agriculture-branch.png)

[Chunk Unlocks](Chunk-Unlocks) · [Configure the upgrade tree](Difficulty-and-configuration#world-upgrade-tree)
