# Block reward datapacks

The [0.1.0-alpha.68 source build](https://github.com/GWSheridan/Frontier-Unbound/tree/265b83e2bc4367b70f374d82602c1dc46b6ecaee) lets a Java 26.3 datapack set the base Frontier XP (FXP) for mining exact vanilla or modded block IDs.

## Try the example pack

1. Copy the [frontier-block-rewards example folder](https://github.com/GWSheridan/Frontier-Unbound/tree/265b83e2bc4367b70f374d82602c1dc46b6ecaee/examples/datapacks/frontier-block-rewards) into your world's `datapacks` directory. The folder directly contains `pack.mcmeta` and `data`.
2. As an administrator, run `/reload` and then `/frontier admin rewards`. The example loads two rules. Use `/datapack list enabled` to check the pack if you see zero. When a pack was previously disabled, you can re-enable it with `/datapack enable "file/frontier-block-rewards"`.
3. Mine naturally generated calcite to earn 12 base FXP. The example sets coal ore's base mining FXP to zero. Try both in unlocked territory with a suitable pickaxe. Use `/frontier stats` to check progression.

![Minecraft shows two active Frontier block reward rules beside calcite and coal ore](images/block-reward-datapacks-active.png)

## Add a rule

Put a JSON file at `data/<namespace>/frontierunbound/block_rewards/<rule>.json` in a Minecraft 26.3 datapack. Subfolders within `block_rewards` are supported.

```json
{
  "block": "minecraft:calcite",
  "fxp": 12
}
```

- `block` is one exact, registered block ID. Include the namespace. Use the mod's registry ID for a modded block and install its provider on the server.
- `fxp` is a non-negative whole number. Set it to zero to suppress the block's base mining reward.
- Use one rule per block across the enabled packs. To replace a rule from another pack, use the same namespace and file path in a higher-priority pack. Minecraft selects that file before Frontier validates the rules.

An active datapack rule supplies the base mining FXP for its block in every dimension and takes priority over matching rules in the world's saved settings. Blocks without a datapack rule use those saved settings. Mature crop harvests and the one-time origin survey follow their existing rules. Tool requirements, unlocked territory, dimension routing, and eligible mining bonuses still apply.

Frontier tracks player placements of blocks covered by an active rule, including zero-FXP rules. Breaking those tracked placements grants zero mining FXP. Existing placements can only be checked against the world's saved placement records. A block placed before its type was tracked can still earn FXP on its first break.

## Check a reload

After editing a pack, run `/reload` and check `/frontier admin rewards` again. A missing block, duplicate block rule, invalid amount, or malformed definition causes Frontier to keep the entire previous set of rules in use. The status and server log report the first rejected rule ID and its pack. For example, `frontier_example:z_invalid` points to `data/frontier_example/frontierunbound/block_rewards/z_invalid.json`. Fix the definition and run `/reload` again.

![Minecraft reports a rejected rule for a missing block and confirms that the previous three rules are still active](images/block-reward-datapacks-rejected.png)

Disabling a pack through Minecraft removes its rules after a successful reload. Pack rules are read from the enabled datapacks each time a world opens. If the first load is invalid, Frontier uses the rewards in the world's saved settings. Saved FXP and unlocks are preserved by reloads.
