# Camp & cooking

A camp runs in three steps: the camp, the pot, the night. The GM starts and ends it; each player fills the pot and rolls for their own character.

**A GM must be online** for anything to happen: every change is carried out on the GM's side.

## 1. The camp
The GM opens it with **Camp** in the launcher (or `game.rutzCooking.openCamp()`).
- Everyone who camps (see [Getting started](Getting-Started#game-systems)) is listed. Players who own one of them get the **Camp** window on their screen.
- **Region** (GM; shown while Rutz's PF2e Shop is on, whose shops stock that region's produce): where the party camps — Forest, Plains, Mountain, Coast & river, Open sea, Swamp, Desert, Underground, Market. The module remembers it for next time.
- **Cook**: the camper with the best cooking check is chosen; a player who owns a camper, or the GM, can pick another.
- *Cook tonight?* — the GM presses **Cook** (the pot opens for everyone in camp) or **Don't cook** (everyone eats their own food).
- The ban button in the title bar (**Cancel camp**) drops the camp without passing the night.

**Cooking** in the launcher skips this step: it opens the pot at once for the whole party.

## 2. The pot
The **Cooking** window. One row per bag: the **Party stash** first, then each camper's food.

<img src="https://raw.githubusercontent.com/Rutz179/rutz-camp-cooking/main/media/EN_03.png" alt="The Cooking window: the party stash and each camper's bag, the pot, the dish and its effect, the cook and the skill" width="640">

- Click an ingredient to put one in; **Shift**-click puts in as many as fit. Click it in the pot to take it out.
- The pot needs about three quarters of a unit per diner (4 diners: 3). Two more slots take **seasoning**. Hover the pot to see *Need · In · Seasoning*.
- The plate above shows what this pot would likely make, how good the ingredients are (*Ingredients: Plain*), and *If well made:* the effect. *A thin share each* means the pot is short.
- **Someone else's food**: the owner is asked first (**Allow** / **Always** / **Decline**); an hourglass marks it in the pot until they answer. If no owner is online, the GM answers. Tick **Always allow** on your own bag to skip the question. The party stash never asks. The GM can switch the asking off ([Settings](Settings)).
- **Cook**: the cook's player picks a **Skill** and presses **Cook**. Everyone with the window open sees the same pot, cook and skill. While that player is online the GM sees *Waiting · name* and can press **Do it for them**.
- **Send to chat**: a card with the pot, the cook and the skill goes to chat. The cook's player presses **Cook** on the card and rolls on their own screen; the GM can roll from it for a cook whose player is away. Only one person rolls at a time (*name is rolling*).
- The GM also has four buttons — **Crit fail**, **Failure**, **Success**, **Crit success** — to give the result without a roll.
- While the pot is empty the GM can add a camper (**+ Camper**, or drop an actor) or remove one (×).

After the roll the window shows the dish, its quality and effect, and how each diner fared. A **Camp dinner** card goes to chat. See [Dishes & effects](Dishes-and-Effects).

<img src="https://raw.githubusercontent.com/Rutz179/rutz-camp-cooking/main/media/EN_02.gif" alt="The cook rolls; the window shows the dish, its quality and each diner's flat check" width="640">

## 3. The night
The GM presses **Pass the night** (in the camp window or the cooking window):
- the campers rest, where the system has a rest ([Getting started](Getting-Started#game-systems)); meal effects that a rest would wipe are put back;
- a **Camp summary** card goes to chat: dinner, the night, *Everyone rested*;
- the camp ends.

## When nobody cooks
With **Don't cook**, or a ruined dish, each camper eats one of their own foods (prepared food first, the cheapest first; the party stash if their bag is empty). *Nothing to eat* means they went hungry.

Next: [Dishes & effects](Dishes-and-Effects)
