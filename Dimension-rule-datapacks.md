# Dimension rule datapacks

The [0.1.0-alpha.72 source build](https://github.com/GWSheridan/Frontier-Unbound/tree/e46fb59205c668088da3a16c0c179aa3db420dae) lets Minecraft Java Edition 26.3 datapacks define entry gates, FXP modes, territory steps, and local reward rules for registered dimensions.

## Try the linked Nether

1. Enable the [frontier-dimensions example pack](https://github.com/GWSheridan/Frontier-Unbound/tree/e46fb59205c668088da3a16c0c179aa3db420dae/examples/datapacks/frontier-dimensions) under **More → Data Packs** while creating a world. In Frontier's **Casual Player** setup, turn **Dimension progression** on and choose **Normal** difficulty for the values below.
2. Open **M → Dimensions**. The Nether opens at **24 earned Overworld FXP**. The first safe arrival establishes a **32 × 32** Nether territory.
3. Mine eligible Nether quartz ore for **9 Nether FXP** per block. The first expansion to **48 × 48** needs **18 Nether FXP** and **100 earned Overworld FXP**. The next expansion needs **48 Nether FXP** and **180 earned Overworld FXP**.

![The in-game Dimensions screen shows the linked Nether's 24-FXP entry gate and its 32-block starting territory](images/dimension-rule-datapacks-gate.png)

![The visited Nether has 18 local FXP and still needs 100 Overworld FXP for the 48-block expansion](images/dimension-rule-datapacks-linked.png)

The example overrides the Nether. The End keeps its preset rule. Quartz supplies local FXP, and the example sets Nether arrival and biome-discovery FXP to zero so players can see the two linked thresholds clearly.

## Define a dimension rule

Create a JSON file at `data/<namespace>/frontierunbound/dimensions/<path>.json`. The example uses `data/minecraft/frontierunbound/dimensions/the_nether.json` for `minecraft:the_nether`. For a modded dimension, use its registered namespace and path and install the provider before activation. The Overworld uses the main campaign.

The file supplies the complete rule for its dimension. Unrelated preset rules, including the preset wildcard, carry forward. For matching file paths in several packs, Minecraft's pack priority selects the definition.

From alpha.86, inspect each effective rule in **Modpack Developer → Dimension Editor** after enabling the pack. Pack-controlled entries are read-only and marked **Datapack rule**. [Inspect rules in world setup](World-setup#edit-dimension-rules)

| Field | Effect |
| --- | --- |
| `mode` | `INDEPENDENT` uses local FXP. `SHARED` uses Overworld FXP. `LINKED` uses local FXP and can require earned Overworld FXP at each expansion. |
| `entryXp` | Earned Overworld FXP needed for the first visit. Difficulty leaves this gate at its configured value. |
| `multiplier` | Combined with the world difficulty when calculating the dimension's expansion thresholds. |
| `steps` | Ordered entries with increasing `xp` and `width`. The first `xp` is zero. Linked steps may set a non-decreasing `overworldXp`, starting at zero. |
| `rewards` | Optional ordered local rules using the normal preset format. Live datapack block-mining overrides take precedence for their matched blocks. |

The Nether requires a starting width of at least 16 blocks for portal landings. The End requires at least 256 blocks for the arena. [Dimension progression and portal travel](Dimension-progression)

## Validate and save

On a dedicated server, enable the pack and set `dimensions.enabled` to `true` in the activation preset. Dimension progression remains an explicit world option. Run `/reload` after pack changes, then `/frontier admin validate` to check the selected dimension rules before activating.

Invalid definitions or missing dimension IDs prevent activation with a diagnostic. Active worlds retain their saved rules, territory, and FXP after pack edits, removal, and restart. The activation snapshot is included in `/frontier admin export`. [Commands and backups](Commands-and-backups)
