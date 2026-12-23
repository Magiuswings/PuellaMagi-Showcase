# PuellaMagi · A RimWorld mod

**[Magiuswings](https://github.com/Magiuswings)**　 /　Game design · C# · Real-time VFX　 /　[简体中文](README.zh-CN.md)

What happens when a spell fills the screen and the player still has a colony to run? These are three decisions from my work on PuellaMagi, a fan-made mod for RimWorld.

![A pillar of light falls across a colony. The tactical view and interface remain on screen.](images/impact.png)

*RimWorld 1.7 · In-game development capture. The bright column covers several units at its peak. Watch the ground ring as the light changes.*

## 01　Where should the player look?

The outer circle gives the eye a fixed reference on the map. Inside it, feathers draw attention inward, the beam obscures the center, then the terrain comes back into view. The last frame catches another pulse. I kept the game UI in these shots so you can judge the cost of that brightness for yourself.

| Gathering | Impact | Clearing | Next pulse |
| :---: | :---: | :---: | :---: |
| [![Feathers at the center](images/signal.png)](images/signal.png) | [![Column and dome](images/impact.png)](images/impact.png) | [![Ground visible between feathers](images/feathers.png)](images/feathers.png) | [![Light returns](images/pulse.png)](images/pulse.png) |

Open a frame at full size, or download this repository and open [index.html](index.html) locally to switch frames in place. The captures are selected moments at unequal intervals.

## 02　Who decides how the world ends?

![Fate of the World, with three possible futures above the current colonists](images/fate.png)

The player sees the same planet three times. The people along the bottom are the ones who will live with the choice. No route is preselected.

| Route | Main story | Can the world end? |
| --- | --- | --- |
| An Ordinary Tomorrow · 平凡的明日 | Off | No |
| Heaven’s Trial · 天国的试炼 | On | No |
| Reject Heaven · 拒绝天国 | On | Yes |

## 03　Did the boss get smarter?

**Two more casts. 63.2% less effective damage.** In one Devil Homura replay, the candidate spent more magic and landed fewer hits. Counting actions alone would have missed the regression.

| RimWorld 1.6.4871 rev591 | Baseline | Candidate |
| --- | ---: | ---: |
| Casts | 45 | 47 |
| Magic spent | 377 | 395 |
| Effective hits / classified attempts | 11 / 100 | 6 / 116 |
| Effective damage | 169.85 | 62.50 |
| Effective damage per game second | 3.54 | 1.07 |

Both runs started from the same save with the same recorder and included one reload. I stopped when the target had been able to act for 2,400 ticks. Total elapsed ticks differed (2,882 vs. 3,507), which is why the rate matters.

The baseline landed one Silver Rift hit worth 104.83 damage. The candidate missed all eight attempts. The first six successful casts matched, so the next experiment would isolate the timing of the next decision. This single pair cannot establish the cause or predict the overall win rate.

---

**Development notes** · The December 2026 source snapshot contains 1,648 tracked C# files across 14 directories under the main mod’s source tree, excluding test, bin and obj directories. I use [RimDevTools](https://github.com/1264600905/RimDevTools) for development and testing. Credit for that toolkit belongs to its upstream contributors.

Unofficial fan project. RimWorld and Puella Magi Madoka Magica belong to their respective rights holders. This portfolio contains selected game screenshots and development notes. No permission to extract or redistribute artwork is granted. The game mod, source code, character assets and models remain private.
