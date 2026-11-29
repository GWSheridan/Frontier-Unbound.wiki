# The Frontier Guardian

Alpha.55 adds the Frontier Guardian, a custom Overworld boss with a basalt-and-brass body and a turquoise compass core. The first victory grants **750 shared FXP**. [Download 0.1.0-alpha.55](https://github.com/GWSheridan/Frontier-Unbound/releases/tag/v0.1.0-alpha.55)

The screenshots use the alpha.56 source build, which refits the armor and adds articulated forearms. [Alpha.56 source on GitHub](https://github.com/GWSheridan/Frontier-Unbound/tree/690a0a0d8bc10ae75a5e8dcd5ad0b8f03f163eef)

## Awaken the Guardian

1. Stand on open, solid ground in unlocked Overworld territory. Leave a clear three-by-three floor and four blocks of headroom for the boss. The Guardian looks for a spawn point 8–12 blocks from where you open signup.
2. The singleplayer world owner or server administrator runs `/frontier guardian open`. Any nearby Survival or Adventure player who wants to fight runs `/frontier guardian join`, including the host.
3. The host runs `/frontier guardian start` within 90 seconds. Use `/frontier guardian status` to check the arena coordinates and signup count. Minecraft difficulty must allow hostile mobs. Only one Guardian or Siege encounter can be open in a world at a time.

![The Guardian faces a defender in its Awakened phase with full health shown in the blue boss bar](images/frontier-guardian-awakened.png)

## Read the pulse

The Guardian pursues joined defenders in its **Awakened** phase. When it raises both arms and a turquoise ring appears, move outside the ring before the impact. The pulse knocks back defenders it hits. At half health the boss becomes **Fractured**, its boss bar turns purple, and its pulses reach farther with a shorter warning.

![The Fractured Guardian raises its arms as a turquoise warning ring marks the wider pulse](images/frontier-guardian-fractured.png)

The boss starts with more health when more defenders join, up to eight players for scaling, or when the world is farther along. Higher Frontier difficulty also increases its health and melee damage. The health and phase bar appears only for joined defenders. The Guardian can fight only enrolled players within the arena, and its attacks leave blocks intact.

## Victory and retrying

The first kill awards 750 shared Frontier XP and displays a victory notice. The world keeps this reward after restarting. You can fight the Guardian again to practice each phase. [Frontier notifications](Notifications)

The fight has a six-minute limit. Run `/frontier guardian leave` to withdraw. Death, disconnecting, changing dimension, or moving more than 28 blocks horizontally or 16 blocks vertically from the arena center also withdraws you. The host can use `/frontier guardian stop` at any time. A restart, timeout, or loss of all defenders clears the unfinished encounter.
