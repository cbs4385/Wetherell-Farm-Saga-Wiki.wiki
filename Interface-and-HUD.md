# Interface and HUD

Everything on the screen while you play. Point at any bar or at the status bar with the mouse to read its tooltip.

## The status bar (top of the screen)
A strip along the top shows, left to right, with an icon each:
- **Date and season**: the day number, the weekday and the season (tooltip: Date and season).
- **Time of day**: the clock, 24-hour. A day runs 06:00 to 06:00; menus and dialogue pause it. See [Energy, Tiredness and Sleep](Energy-Tiredness-and-Sleep).
- **Weather**: today's weather, followed by **Tomorrow: <weather>**, the forecast ([Weather](Weather)).
- **Gold**: your gold in g.
- **Mine floor**: while you are in the mine the floor number is shown too ("Mine floor 12"). See [Mining](Mining).

Options > Display has **Status bar see-through** (default 0.2; from 0, solid, to 0.6, mostly clear).

## The bars
| Bar | Where | What it shows |
|---|---|---|
| **Energy** | A green bar at the right of the screen, with the number inside. | What tools, swings, casting and running spend. It turns to a warning colour at 25% or less. Food and sleep refill it. At 0, tools refuse to work. |
| **Tiredness** | Beside the energy bar, always on screen; empty while you are rested. | Fills the longer you stay up after 22:00 (to 100% at 06:00). Full details, with the numbers, on [Energy, Tiredness and Sleep](Energy-Tiredness-and-Sleep). Point at it for the exact figures. |
| **Health** | A red bar with a heart at the bottom left, above the item bar, reading "current / maximum". | Shown only while you are hurt or underground. Monsters wear it down; a night's sleep in a bed restores all of it. Eating restores some. See [Combat and Health](Combat-and-Health). |

The first time the tiredness bar fills and the first time the health bar appears, the game explains them once (a short notice for tiredness, a message for health).

## The item bar (bottom)
Your tools and carried things, twelve to a row. Pick a slot with the scroll wheel, **,** and **.**, the shoulder buttons or the number keys; then use it with the use button on whatever you face. Point at a slot to read what the item does (food shows the energy and health it restores; a cookbook shows what it teaches; fence and gates show how to place them).
- A bigger backpack adds rows of twelve (the general store sells 24 and 36 slots, see [Upgrades](Upgrades)). The bar shows one row at a time; the row keys go to the next row and round to the first, and the small up/down buttons at the end of the bar move either way. The **peek** key (Z, or LB then Y on a pad) shows the next row for a look without moving what you hold.
- **Rearranging:** drag a slot onto another with the mouse, or select an item and press the rearrange key (V), choose the new slot with the item-change keys or a number key, and put it down with the interact key. The turn key (R) cancels. The same move swaps two items or joins two stacks.
- A cell that holds a torch has a warm, brighter background that fills from the bottom of the cell as high as the torch has left (in the item bar and in the backpack); only the torch in use burns down, any other torch in the backpack is whole. Since 0.29.15 there is no use bar over the first cell.
- Food on its last fresh day carries a warning mark on its slot ([Storage and Spoilage](Storage-and-Spoilage)).

## The goal line and arrow (since 1.1.0)
- **Goal line:** once the first tips are over, a line under the status bar names the next thing to do (for example "Next: Talk to Tilda"). Options > Gameplay switches it off.
- **Goal arrow:** an arrow at the edge of the screen points toward the place the goal names, and the map page marks it. By default only in the first week; Options can set Always or Off. It is not shown for a goal at the farm while you are on the farm or inside the house or a farm building, nor when no way is known (the mine).

## Quests on screen
The quests you are working on, and what each still needs, are listed at the top right. Since 0.29.21, once you carry everything a hand-over asks for, that line stays on the list marked " - ready, talk to" and the full name of the villager who gets it (for example "- ready, talk to Felix Hartwell"), instead of vanishing and leaving only the quest's title. The **Tracking** button beside a quest in the Journal switches it on or off the list; Options can hide the list. See [Menus and Journal](Menus-and-Journal). Since 0.29.20 the tutorial's crafting row reads "Open crafting with C and craft an item" (the key you have bound), and Elara's Garden says where to look: dandelions in the village meadows or on the farm, wild garlic under the trees of the forest north of the village, both picked with the interact key.

## In the world
- **The "!" over a villager:** they are waiting on something you carry. Since 1.2.0 it also shows while they are on their daily rounds, a villager you talk to there stands still for a while, and (horror on) the Keepers wear their robes on the road on their nights.
- **Names under the mouse:** with the option on (default), a small label names whatever the mouse points at.
- **The tool square:** where your tool will land. With **Aim the tool square with the mouse** on (default) it follows the mouse around you; off, it only follows the way you face.
- **Hints:** the first days show tip cards above the item bar (till three tiles, plant three seeds, water, sleep, pick the ripe crop, ship it). **Skip tips** turns them off for good; they rest at night and return when your crops are ready. Options > Gameplay has **Tool tips and tutorial messages**.
- **Words over heads:** a villager's passing remark, or your own thought, shows above the speaker in light bold letters with a dark outline and fades. Since 0.29.20 they are about a quarter smaller; the **UI size** option still scales them.
- **Notices:** short messages (a gift, a catch, a quest step). A notice waits while a window is open.
- **The Help tab** in the menu keeps every control and everyday topic to look up, with a search box; Options has the controls ([Controls](Controls)).

See also [Options](Options) and [Getting Started](Getting-Started).
