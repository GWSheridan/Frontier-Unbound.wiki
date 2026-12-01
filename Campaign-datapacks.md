# Campaign datapacks

The [0.1.0-alpha.69 source build](https://github.com/GWSheridan/Frontier-Unbound/tree/8d9128b6f706e48ef7cc6f7f68c723ac067f9771) lets a Minecraft Java Edition 26.3 datapack define the order, names, FXP thresholds, and territory widths of a Frontier campaign.

## Try the example campaign

1. In Minecraft's **Create New World** screen, open **More → Data Packs**. Copy the [frontier-campaign example folder](https://github.com/GWSheridan/Frontier-Unbound/tree/8d9128b6f706e48ef7cc6f7f68c723ac067f9771/examples/datapacks/frontier-campaign) into the pack folder, enable it, and choose **Done**.
2. Choose **Create New World** to open Frontier setup. For this example, choose **Normal** difficulty and **Classic** expansion. The review shows the datapack's final milestone at 96 FXP.
3. Start the world at **Trailhead**. Mine the block beneath the starting column to reach 4 FXP and unlock a 3 × 3 area. Earn 24 total FXP to reach **Waystation**, then 96 total FXP to reach **High Frontier**. Press **M** for the Frontier Dashboard.

![Frontier's world setup review shows the example datapack's final milestone of 96 FXP](images/campaign-datapacks-review.png)

![The in-game Frontier Dashboard shows Waystation at 24 FXP and High Frontier as the next stage](images/campaign-datapacks-dashboard.png)

## Define a campaign

Put an ordered JSON array at `data/frontierunbound/progression_stages.json` in the datapack. Minecraft uses the highest-priority enabled pack that supplies the file. The pack's array replaces the milestone list from the world's activation preset. The preset still supplies difficulty, territory limits, expansion mode, and other settings.

The alpha.83 source build also lets you edit the milestone list in a world preset through **Progression Editor**. An enabled campaign datapack supplies the milestones shown in Progression Preview. [Edit progression milestones](World-setup#edit-progression-milestones)

```json
[
  {"xp": 0, "width": 1, "stage": "trailhead", "name": "Trailhead"},
  {"xp": 4, "width": 3},
  {"xp": 24, "width": 11, "stage": "waystation", "name": "Waystation"},
  {"xp": 96, "width": 48, "stage": "high_frontier", "name": "High Frontier"}
]
```

- Supply 2–1,000 entries. The first entry has `xp: 0` and `width: 1`. Both fields must be integers and increase with each entry. Width is measured in blocks and is capped at the Minecraft world border of 59,999,968.
- Give the first and last entries a `stage` ID and a `name`. Use lowercase letters, digits, or underscores in IDs, keep them unique, and use a display name of up to 80 characters. Omit both fields for an expansion between named stages.
- XP values are the Normal difficulty thresholds. The selected difficulty scales them. The world's starting and maximum widths still limit territory. Chunk Unlocks continues to use the chunk map and its purchase rules.
- Prestige becomes available after the last stage. That stage can have any valid ID and display name.

## Activate and validate

On a dedicated server, install and enable the pack in the world's `datapacks` directory before its first start or before activating Frontier. Use `/frontier admin validate` to see the selected pack and check its milestone list. If an invalid pack has prevented activation, correct or disable it, run `/reload`, and use `/frontier admin activate confirm` when players are inside the proposed starting territory. [Dedicated servers](Dedicated-servers)

An active world uses the milestones saved at activation. A pack edit, reload, or removal applies to future activations. Use `/frontier admin export` to export the saved campaign with the rest of an active world's settings. [Commands and backups](Commands-and-backups)
