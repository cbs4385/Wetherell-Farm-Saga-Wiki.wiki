# Combat and Health

Monsters live in the [mine](Mining). You fight with the sword; there is no dodge button, you dodge by walking.

## How a fight works
- Face a monster and use the sword (use button). A swing needs a moment before the next, and costs 1 energy.
- Your sword **reaches further than any monster's blow**: hit from a step away and step back.
- A swing does the weapon's damage plus 1 per Combat level above 1. Upgraded blades are sold by the blacksmith (Steel Sword 1,200g, Gold Blade 5,000g, see [Shops](Shops)).
- **Read the colours.** A monster flashes **red** when it is hit. **Yellow** means it is about to strike: it takes a moment after reaching you, and if you step out of its reach in that moment, it misses. **Pale blue** means it has just struck and is slow to strike again: that is the time to hit it.
- After a hit you take, you are safe for about a second.
- **Monsters must see or hear you.** A monster of the mine comes after you only when it is within its noticing distance with nothing but open floor between you, or when you are within two cells of it (rock or not). Once it has noticed you it keeps after you for 4 seconds out of sight, then gives up. A monster you strike knows where you are. A Puffcap only starts a spit, and a Stone Beetle only digs in for a run, while it can see you (one already started finishes). The Cavern Warden notices you by distance alone.
- **Puffcaps** spit a slow spore; **Stone Beetles** dig in and then run in a straight line: step aside, then hit them.
- **Deeper floors hit harder:** each monster's blow grows 3% for every floor below the floor it first appears on (the boss is as listed). A second bite of food straight after the first heals half as much.
- Monsters drop items; luck raises the chance a little ([Energy, Tiredness and Sleep](Energy-Tiredness-and-Sleep)).

## What monster drops make
Made by hand on the Crafting tab, with no skill needed, the same at every horror setting (times and prices are on [Recipes and Crafting](Recipes-and-Crafting)).

| Makes | From | What it does |
|---|---|---|
| Healing Tonic | 1 Bat Wing, 1 Mushroom | Drink it from the item bar: 50 health and 10 energy. Like food, a second one straight after the first heals half as much. It does not spoil. |
| Hush Charm | 2 Bat Wing, 6 Fiber | While carried, the monsters of the mine see and hear you from 30% less far. Not the Cavern Warden. A monster you strike still knows where you are. |
| Miner's Lamp | 2 Copper Bar, 2 Bone Fragment, 1 Ember | While carried in the mine, your torchlight reaches half as far again (15 tiles instead of 10). With no torch burning, the lamp still gives a smaller light of its own (5 tiles). |
| 1 Quality Fertilizer | 4 Slime | The same fertilizer the general store sells. Slimes do not appear with the horror setting off. |
| Warden Keepsake | 1 Warden Core, 10 Wood | A decoration for the house or the farm. |

## Health
Health is a red bar with a heart at the bottom left, shown while you are hurt or underground. You start with 100. Only monsters take it. Since 0.29.17, when a hit takes your health from 30 percent or more to under 30 percent without knocking you out, a toast says "Your health is low. Back off, eat something, or head up: one more hit like that and you will be knocked out." It shows once each time your health crosses that line, at every horror setting. It comes back by eating (half of the food's energy value) and fully by sleeping in a bed.

## Being knocked out
If your health runs out:
- you lose **a tenth of your gold (at most 1,000)**;
- you wake at the **clinic** with **half your health**;
- the trip underground is over, and the next trip generates every floor afresh.

(Passing out at 06:00 is a different thing: see [Energy, Tiredness and Sleep](Energy-Tiredness-and-Sleep).)

The Cavern Warden waits on floor 40. Details of the floors are on [Mining](Mining).
