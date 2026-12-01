# World challenge datapacks

The [0.1.0-alpha.71 source build](https://github.com/GWSheridan/Frontier-Unbound/tree/f6546bae4a140a12b6aedfbb35187d74211034f6) lets Minecraft Java Edition 26.3 datapacks add shared world goals for Overworld mining and combat.

## Try the example pack

1. Enable the [frontier-challenges example pack](https://github.com/GWSheridan/Frontier-Unbound/tree/f6546bae4a140a12b6aedfbb35187d74211034f6/examples/datapacks/frontier-challenges) under **More → Data Packs** when creating a world. On a dedicated server, enable it in the world's `datapacks` folder before activating Frontier.
2. Press **M**, choose **World Challenges**, and use **Next** to reach the custom entries after the bundled challenges. Both examples appear on page 11 when all 50 bundled challenges are enabled.
3. Complete **Calcite Collection** by mining four natural calcite blocks in the Overworld for **35 shared FXP**. Complete **Night Watch** by defeating three Overworld zombies for **45 shared FXP**.

![The World Challenges screen shows Calcite Collection at two of four and Night Watch at zero of three](images/world-challenge-datapacks-progress.png)

![A Frontier overlay confirms the 35-FXP shared reward after Calcite Collection is complete](images/world-challenge-datapacks-complete.png)

## Define a challenge

Add one JSON object per file at `data/<namespace>/frontierunbound/world_challenges/<path>.json`. The example calcite file has the challenge ID `frontier_example:calcite_collection`.

```json
{
  "name": "Calcite Collection",
  "description": "Mine 4 natural Overworld calcite blocks.",
  "trigger": "MINE_BLOCK",
  "entry": "minecraft:calcite",
  "target": 4,
  "xp": 35
}
```

- Use a name of up to 48 characters and a description of up to 120 characters. Hover over a challenge to read the full description.
- `MINE_BLOCK` uses one exact block ID and follows Minecraft's tool check and Frontier's recorded player-placement protection. `KILL_ENTITY` uses one exact entity type ID and counts kills credited to the player.
- Survival and Adventure players contribute within their permitted Overworld territory. Both triggers accept registered IDs from installed mods.
- Set `target` to a whole number from 1 to 1,000,000 and `xp` to a whole number from 0 to 1,000,000. The goal completes once and credits the shared world balance. Standard activity FXP still earns personal credit.
- Up to 64 custom challenges can join the bundled entries. Use a different namespace or file path for each ID. Pack priority controls definitions with the same resource path.

Placement checks rely on the world's saved records. A block placed before Frontier tracked its type may count toward a mining challenge on its first break.

## Validate and save

From alpha.87, view enabled pack definitions in **Modpack Developer → Challenge Editor**. Entries marked **Datapack** are read-only. [Inspect challenges in world setup](World-setup#edit-world-challenges)

Use `/reload` and then `/frontier admin validate` to check pack changes before activation. Frontier reports malformed definitions, unknown registry entries, and conflicts with an imported preset. Singleplayer world setup checks the same inputs.

Frontier saves the definitions and counters with the active world. Pack edits and removal change what future activations load. Existing goals and earned rewards persist after reload and restart. Use matching Frontier Unbound builds on the client and server to view the custom challenge list. [Commands and backups](Commands-and-backups)
