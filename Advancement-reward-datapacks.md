# Advancement reward datapacks

The [0.1.0-alpha.73 source build](https://github.com/GWSheridan/Frontier-Unbound/tree/32ef978529bb896b6f56db65e6e25d6cc8228393) lets Minecraft Java Edition 26.3 datapacks attach one-time Frontier XP (FXP) to native advancements.

## Try Trail Kit

1. Enable the [frontier-advancements example pack](https://github.com/GWSheridan/Frontier-Unbound/tree/32ef978529bb896b6f56db65e6e25d6cc8228393/examples/datapacks/frontier-advancements) under **More → Data Packs** before creating the world. On a dedicated server, enable the pack before activating Frontier.
2. To review the reward before creating the world, choose **Modpack Developer → Advancement Rewards…** in Frontier setup and search for **Trail Kit**. The editor shows **36 FXP** and **Once per World**. Pack-controlled entries are read-only in the editor.
3. In Survival or Adventure, collect a compass and a torch. Minecraft checks both inventory criteria. The first player to earn Trail Kit adds **36 FXP** to shared Overworld progression, and the Frontier overlay confirms the payout.

![The in-game reward editor shows the Trail Kit datapack rule at 36 FXP once per world](images/advancement-datapack-rule.png)

![The Frontier overlay confirms 36 FXP for completing Trail Kit in Minecraft](images/advancement-datapack-reward.png)

## Define a reward

Create a JSON file at `data/<namespace>/frontierunbound/advancement_rewards/<path>.json` for the advancement ID `<namespace>:<path>`. Use the target advancement's namespace even if your pack supplies only the reward. The advancement can come from Minecraft, a mod, or an enabled datapack. The example defines Trail Kit and its criteria in `data/frontier_example/advancement/trail_kit.json` using Minecraft's advancement format.

```json
{
  "xp": 36,
  "scope": "WORLD"
}
```

| Field | Effect |
| --- | --- |
| `xp` | Whole amount from 0 through 1,000,000. A zero-value rule suppresses the usual FXP payout for that advancement. |
| `scope` | `PLAYER` pays once per player in this world and credits their contribution. `WORLD` pays once across the world and leaves individual contributions alone. Both add FXP to the shared Overworld balance. |

The target must load with an advancement display. Frontier's shared progression and mastery goals stay outside the FXP rule set. [Advancement reward eligibility](Advancements#frontier-xp-rewards)

Pack rules replace preset rules for their own IDs. The other preset rules carry forward, with up to 512 exact rewards in the combined settings. When multiple enabled packs supply the same file path, Minecraft's pack priority selects the rule.

## Validate and save

After changing the pack on a dedicated server, run `/reload` and then `/frontier admin validate` to check the rules for the next activation. A malformed rule or an absent target blocks new activation and reports the problem.

When Frontier activates, it saves the reward rules. Later pack edits leave the active rules and claims in place. Keep the advancement itself available for players who still need to earn it. FXP is paid on a new eligible completion, and saved claims prevent repeat payouts after a restart or a re-grant. [Commands and backups](Commands-and-backups)
