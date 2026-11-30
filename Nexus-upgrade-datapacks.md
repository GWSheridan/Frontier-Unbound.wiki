# Nexus upgrade datapacks

The [0.1.0-alpha.70 source build](https://github.com/GWSheridan/Frontier-Unbound/tree/421e4ffb62314071cd61aab5b7f761cda0dbe994) lets Minecraft Java Edition 26.3 datapacks add Nexus upgrades to the catalogue saved when a world activates Frontier.

## Try Quarry Charter

1. Enable the [frontier-upgrades example pack](https://github.com/GWSheridan/Frontier-Unbound/tree/421e4ffb62314071cd61aab5b7f761cda0dbe994/examples/datapacks/frontier-upgrades) under **More → Data Packs** while creating a world. On a dedicated server, enable it in the world's `datapacks` folder before activating Frontier.
2. At an **Advanced Nexus** or higher, open **World Upgrades → Branch · Mining**. Buy **Prospector's Ledger** and **Deep Survey** first.
3. Select **Quarry Charter** and choose **Review purchase**, then **Confirm purchase**. The example costs **70 shared world FXP** and adds **4 FXP** to eligible mining rewards in the Overworld. The strongest upgrade for an effect applies.

![The Advanced Nexus shows Quarry Charter's 70 FXP confirmation and Deep Survey prerequisite](images/nexus-upgrade-datapacks-review.png)

![The Mining branch shows Quarry Charter unlocked for the world after purchase](images/nexus-upgrade-datapacks-owned.png)

## Define an upgrade

Add one JSON object per file at `data/<namespace>/frontierunbound/upgrades/<path>.json` in the pack. The example file uses the namespace `frontier_example` and path `quarry_charter`, which gives it the upgrade ID `frontier_example:quarry_charter`.

```json
{
  "name": "Quarry Charter",
  "branch": "MINING",
  "tier": "ADVANCED",
  "price": 70,
  "effect": "MINING_BONUS",
  "value": 4,
  "requires": ["deep_survey"]
}
```

- Set a display name of up to 48 characters, a valid branch and Nexus tier, and a positive whole-number FXP price.
- Choose one of Frontier's built-in effects and an integer value in its allowed range. Java abilities use the separate Developer API registration. [Effect reference](Difficulty-and-configuration#world-upgrade-tree) [Developer API](Developer-API)
- Use `requires` for up to eight prerequisite IDs. Bundled upgrades use their existing IDs such as `deep_survey`. Datapack upgrades use their full namespace and path. Every prerequisite must exist in the settings catalogue or the enabled upgrade datapacks for that activation.
- Higher-priority Minecraft packs can replace a definition by supplying the same resource path. Identical definitions from an imported export merge once. Conflicting preset definitions or IDs registered by the Java Developer API cause validation to fail.
- The combined catalogue can hold up to 128 upgrades.

## Validate and save

On a server, run `/reload` after changing the packs, then run `/frontier admin validate`. Frontier checks the definitions and prerequisite graph before activation. World setup reports the same validation errors during singleplayer creation.

Each world saves the applied definitions at activation. Pack edits, reloads, or removal affect future activations. An active world keeps its catalogue, purchase prices, and unlocked effects. Use `/frontier admin export` to export that catalogue with the rest of the saved settings. Use matching Frontier Unbound builds on server and client to browse the tree. [Commands and backups](Commands-and-backups)
