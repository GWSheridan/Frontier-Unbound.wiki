# The Frontier Siege

The alpha.54 source build adds an opt-in event for Survival and Adventure players. Defend an open area in unlocked Overworld territory against waves of Siege husks and earn a shared world bonus by clearing the final wave. [Alpha.54 source on GitHub](https://github.com/GWSheridan/Frontier-Unbound/tree/a160c5730b2ae729e4a66e6bfee749331de749ac)

## Host and join

1. Stand on open, solid ground in unlocked Overworld territory. Allow room for mobs to spawn 6–18 blocks from where you stand. The singleplayer world owner or a server administrator runs `/frontier siege open` here.
2. Each defender, including the host if they want to fight, runs `/frontier siege join` nearby. Signup stays open for 90 seconds. Use `/frontier siege status` to check the arena coordinates, signup count, and base damage setting.
3. The host runs `/frontier siege start` after at least one player has joined. Signup closes as the first wave spawns. Minecraft difficulty must allow hostile mobs.

![The first Siege wave approaches the defender while the red boss bar shows the remaining husks](images/frontier-siege-wave.png)

The boss bar shows the current wave and the number of enemies left. The Frontier notification overlay announces signup and victory. You can move or scale the notification in the Frontier overlay options. [Frontier notifications](Notifications)

## Waves and rewards

Sieges have three waves, or four at higher Frontier difficulty. Larger starting groups and later world milestones increase the mob count, up to 24 per wave. Later waves include tougher husks with some wearing helmets. You have four seconds between waves and five minutes to clear the event by default.

Victory grants **150 shared FXP** and starts a three-minute cooldown measured in world time. Siege husks yield no ordinary mob drops, kill FXP, or shared kill challenge credit. Vanilla advancements can still trigger.

![The Frontier overlay confirms Siege victory and a shared reward of 150 FXP](images/frontier-siege-victory.png)

## Protection and leaving

Base damage is off by default. Siege husks cannot break doors, trample farmland, break turtle eggs, or trigger pressure plates and tripwires in this mode. They can fight only joined defenders and stay within the arena in unlocked territory.

Run `/frontier siege leave` to withdraw. Death, disconnecting, changing dimension, or moving outside the arena also withdraws you. Stay within 28 blocks horizontally and 16 blocks vertically of the signup coordinates. The host can cancel immediately with `/frontier siege stop`. A timeout, restart, or loss of all defenders clears the active wave. Victory rewards and cooldowns survive a restart.

## Configure a world preset

The `siege` section of a Frontier preset controls block damage, the shared victory reward, cooldown, and time limit. These are the default values.

```json
"siege": {
  "allowBaseDamage": false,
  "victoryXp": 150,
  "cooldownSeconds": 180,
  "timeLimitSeconds": 300
}
```

With `allowBaseDamage` enabled, Siege husks can damage eligible blocks under Minecraft's normal mob griefing rules. The signup notice shows when this setting is enabled. Set the preset before creating or activating the world. Previously activated worlds without Siege settings use the defaults. [Difficulty and configuration](Difficulty-and-configuration)
