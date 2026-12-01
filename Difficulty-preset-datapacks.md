# Difficulty preset datapacks

The [0.1.0-alpha.74 source build](https://github.com/GWSheridan/Frontier-Unbound/tree/4bf3f2cf1db9ad5c94e3421922b9f5455ce6b6c8) lets Minecraft Java Edition 26.3 datapacks add named Frontier difficulties. A preset gives players a reusable FXP multiplier and uses the world's existing campaign, rewards, and territory settings.

## Try Trailblazer

1. Enable the [frontier-difficulty example pack](https://github.com/GWSheridan/Frontier-Unbound/tree/4bf3f2cf1db9ad5c94e3421922b9f5455ce6b6c8/examples/datapacks/frontier-difficulty) under **More → Data Packs** before opening Frontier setup.
2. Choose **Casual Player** and cycle **Difficulty** to **Trailblazer**. The screen shows a **1.5×** multiplier and an estimate of **180 gameplay hours** on the standard campaign. Use **Classic** with a **1-block** starting width to match the example below.
3. In the world, open the **Frontier Dashboard** with **M**. The Dashboard shows the active preset. Under the standard campaign, the first expansion to **3 × 3** requires **3 earned FXP** at Trailblazer.

![Frontier world setup shows Trailblazer with a 1.5× multiplier and a 180-hour estimate](images/difficulty-datapack-selection.png)

![The Frontier Dashboard names Trailblazer and shows two of the three FXP required for the first expansion](images/difficulty-datapack-dashboard.png)

## Define a named difficulty

Create a file at `data/<namespace>/frontierunbound/difficulty_presets/<path>.json`. Trailblazer uses the ID `frontier_example:trailblazer`.

```json
{
  "name": "Trailblazer",
  "multiplier": 1.5
}
```

The display name must be 1–48 characters. The multiplier must be a JSON number from 0.001 to 10,000 with up to six decimal places. Frontier multiplies base FXP thresholds and rounds up to the next whole FXP. The multiplier also feeds the existing dimension and encounter scaling. Estimated hours use the standard campaign baseline and can differ from actual playtime.

Up to 32 named presets can be available in a world. Pack priority selects the file when several packs define the same ID. Enabled pack definitions take precedence over matching preset definitions at activation. The seven built-in difficulties and manual **Custom** remain available. Named presets follow the Custom rules for [difficulty mastery](Advancements#difficulty-mastery).

From the alpha.84 source build, **Difficulty Editor** can create named definitions in a world preset and displays definitions from enabled datapacks as read-only. [Edit difficulty presets](World-setup#edit-difficulty-presets)

## Select and validate on a server

Enable the datapack before Frontier activation. Add this field to `config/frontierunbound.json` to choose Trailblazer at activation.

```json
"difficultyPresets": { "selected": "frontier_example:trailblazer" }
```

Run `/frontier admin validate` to check the selected ID and pack definitions. After a pack edit, run `/reload` and validate again. An invalid definition or unresolved selection prevents new activation with a diagnostic.

Frontier saves the available definitions and selected preset with the world at activation. Later pack edits and removal leave that saved catalogue in place. Administrators can switch to a saved preset with `/frontier admin difficulty "frontier_example:trailblazer"`. A Soft lock requires `confirm`, and a Permanent lock prevents changing the choice. Changing difficulty preserves earned territory. [Commands and backups](Commands-and-backups)
