# Energy, Tiredness and Sleep

## Energy
- You start with **270 energy** and **100 health**. Energy upgrades at the clinic raise the maximum (1,500g, 4,000g and 9,000g, see [Upgrades](Upgrades)).
- The green bar at the right of the screen is your energy. It turns to a warning colour at 25% or less. At zero your tools will not work.
- **Food** restores energy and a little health: select it on the item bar and use it. Eating gives back health equal to half the energy. A second bite straight after the first heals half as much, so eat between fights.
- **Sleeping in a bed** restores your energy (see below), restores all your health, and ends the day.
- A **relaxed energy** option (Options > Gameplay) halves every energy cost, never below 1, and running costs half as often.

### What things cost
| Action | Energy |
|---|---|
| Hoe, watering can, scythe | 2 (Basic tool) |
| Axe, pickaxe | 3 (Basic tool) |
| Casting a fishing rod | 5 |
| Swinging the sword | 1 |
| Running (hold the run key) | 1 energy every 3 seconds of running; walking is free |

Better tools cost less (the cost is rounded to a whole point and never below 1):

| Tool tier | Hoe, can, scythe | Axe, pickaxe |
|---|---|---|
| Basic | 2 | 3 |
| Copper | 2 | 3 |
| Iron | 1 | 2 |
| Gold | 1 | 2 |

Each tier is 85%, 70% and 55% of the Basic cost. A profession can lower tool costs further ([Skills](Skills)). Running is 1.75 times as fast as walking.

## Tiredness (the bar beside the energy bar)
You may stay up as late as you like, but after **22:00** you grow tired the longer you stay awake. The **tiredness bar**, always on screen beside the energy bar and empty while you are rested, fills in a straight line from 0% at 22:00 to 100% at 06:00 (one percent per 4.8 minutes):

| Time | Tiredness |
|---|---|
| 22:00 | 0% |
| 00:00 | 25% |
| 02:00 | 50% |
| 04:00 | 75% |
| 06:00 | 100% |

A notice appears the first time the clock reaches 22:00. Tiredness has two effects:
1. **Less energy back from sleep.** The energy you recover when you go to bed is cut by the tiredness percentage: at 50% tired you get back half of the missing energy; at 100% you get none.
2. **Weaker luck.** Your good luck is cut by half the tiredness percentage: 25% weaker at 50% tired, 50% weaker at 100%. Bad luck is not changed. Luck raises chances such as monster drops.

Point at the bar for the numbers: "Sleep now and you would recover X% less energy; your luck is Y% weaker."

### Going to bed or collapsing
- **Sleep in a bed** (use the bed; the game asks "Go to sleep and end the day?" and warns first if food will spoil overnight). Energy is restored to full minus the tiredness penalty, and tiredness is cleared.
- **If you are still up at 06:00** you collapse where you stand and are carried home: you lose **5% of your gold (at most 500)**, your energy target is only 75% of the maximum and, because you are at 100% tired, none of it comes back. The morning summary says "You collapsed at dawn and were carried home. You are still exhausted."
- **The weaker luck carries over.** A collapse does not clear tiredness: the weaker luck follows you into the next day until you next sleep in a bed. (The next night's energy recovery is not cut a second time.)
- Health is restored in full by either kind of sleep.

If you stayed up past about 5% tired the morning summary says "You stayed up late, so you did not recover all your energy."

## The day
A day is 06:00 to 06:00 and lasts about 17 real minutes at the Normal setting. Options > Gameplay has **Day length**: Long (about 24 minutes), Normal (about 17), Short (about 12) and Very long (about 45). A longer day only slows the clock: the same chores, crops, seasons and shop hours fit in each day. Fishing, milling and other tasks done by hand take less of the game clock on a long day, so they cost about the same real time; they still cost the same energy. Machines and crops take the same game time.

The game autosaves each night when you sleep. See also [Interface and HUD](Interface-and-HUD) and [Getting Started](Getting-Started).
