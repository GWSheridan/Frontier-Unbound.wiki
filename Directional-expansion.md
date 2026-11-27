# Directional expansion

Directional lets you decide which Overworld edge grows at each territory milestone. Each confirmation adds a strip to the chosen edge and keeps the other three in place.

## Set up the world

In **Create New World → Casual Player**, go to the territory step and cycle **Expansion** to **Directional**. Confirm the mode on the review screen. On a dedicated server, set `"expansionMode": "DIRECTIONAL"` in the preset before the world's first activation. Existing active Classic worlds keep their original mode. [World setup](World-setup) · [Dedicated servers](Dedicated-servers)

## Preview and confirm a first expansion

1. With the default 1 × 1 start, mine the block beneath your starting position to complete the starting survey. Normal difficulty unlocks the first extension at **2 earned FXP**.
2. Press **M** and choose **Plan Expansion**. Pick **North**, **East**, **South**, or **West**. Green shows the current territory, gold shows the strip you would add, and the light marker shows the original starting column. The map shows boundary geometry without sampling terrain.
3. Select **Confirm Expansion**. The server applies the previewed change and sends an on-screen notification. On the default preset, choosing East first gives you **3 × 1** blocks. Choosing North at the next milestone (**6 FXP**) would make it **3 × 3**.

![The East preview marks the golden strip and shows a 1 by 1 territory growing to 3 by 1](images/directional-preview.png)

![After two eastward extensions, the blue border and on-screen notice show a 5 by 1 territory](images/directional-border.png)

Everyone in multiplayer can inspect the territory. The singleplayer world owner and dedicated server administrators can confirm expansions. Unclaimed extensions stay available in milestone order. If one edge reaches the world limit midway through an extension, you can apply the remainder to another edge. Expansions leave your spendable FXP balance unchanged.

## Boundaries in play

The shown rectangle is the Overworld boundary. The server checks movement, player teleport destinations, and direct player block interactions against it. Minecraft's `/tp` can print a success message even when the server leaves the player in place. Entering the Overworld through a portal still requires a valid destination within the rectangle. At small sizes, vanilla portal searches can fail to find a usable exit.

Directional worlds require a compatible Frontier Unbound client. Keep those worlds on a build with Directional support and back them up before upgrading. Chunk-based expansion and separate dimension progression are later work.
