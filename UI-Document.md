# INDEX 
 * [INTRODUCTION](https://github.com/NontendoSL/Zelda-a-Link-to-the-Past-TRIBUTE/wiki/UI-Document/#introduction)
 * [GAME MENU UI](https://github.com/NontendoSL/Zelda-a-Link-to-the-Past-TRIBUTE/wiki/UI-Document/#game-menu-ui)
 * [INGAME ZELDA UI](https://github.com/NontendoSL/Zelda-a-Link-to-the-Past-TRIBUTE/wiki/UI-Document/#ingame-zelda-ui)
 * [INGAME POKÉMON UI](https://github.com/NontendoSL/Zelda-a-Link-to-the-Past-TRIBUTE/wiki/UI-Document/#ingame-pokemon-ui)

# INTRODUCTION

This document provides a description of the Zelda a link between worlds user interface.
The purpose of it is to provide all the necessary elements and tools to use and understand the functionality of the interface. The next diagrams and concepts will be applied in the final user interface of the game, with the possibility of minor tweaks after testing it.
We will divide it in **three different parts**:
 * Game Menu UI
 * InGame Zelda UI
 * InGame Pokémon UI

## GAME MENU UI
We will keep the same menu as the original *Zelda: a Link to the Past*

![](https://raw.githubusercontent.com/NontendoSL/Zelda-a-Link-to-the-Past-TRIBUTE/master/WIKI_IMAGES/UI/11.jpg) 
![](https://raw.githubusercontent.com/NontendoSL/Zelda-a-Link-to-the-Past-TRIBUTE/master/WIKI_IMAGES/UI/12.jpg)

We have 3 slots for savegames, indicating the nickname and lives of the player, and we have aswell the option of erasing or copy a savegame.
When the player is holding a saved game in the pokemon world, it will appear the pokemons in your bag and a cloud filter, instead of the hp hearts.`

![](https://raw.githubusercontent.com/NontendoSL/Zelda-a-Link-to-the-Past-TRIBUTE/master/WIKI_IMAGES/UI/13.jpg)

Diagram flow-chart:

![](https://raw.githubusercontent.com/NontendoSL/Zelda-a-Link-to-the-Past-TRIBUTE/master/WIKI_IMAGES/UI/Untitled Diagram (1).png)


## INGAME ZELDA UI
We will keep the original Zelda ingame interface, with some tweaks to adapt it to the gameplay and narrative.

![](https://raw.githubusercontent.com/NontendoSL/Zelda-a-Link-to-the-Past-TRIBUTE/master/WIKI_IMAGES/UI/we.jpg)

- We will modificate the use of the magic bar (we have not got any items that use it) and the bar will be an indicator of “charge”. You will be able to hold your bow to shoot an arrow in a longer distance and with a higher damage, and the same with the hook.

![](https://raw.githubusercontent.com/NontendoSL/Zelda-a-Link-to-the-Past-TRIBUTE/master/WIKI_IMAGES/UI/4.jpg) ![](https://raw.githubusercontent.com/NontendoSL/Zelda-a-Link-to-the-Past-TRIBUTE/master/WIKI_IMAGES/UI/3.jpg) ![](https://raw.githubusercontent.com/NontendoSL/Zelda-a-Link-to-the-Past-TRIBUTE/master/WIKI_IMAGES/UI/2.jpg) ![](https://raw.githubusercontent.com/NontendoSL/Zelda-a-Link-to-the-Past-TRIBUTE/master/WIKI_IMAGES/UI/82158.jpg)

- Item indicator, it shows wich item you are holding.
- Gems indicator, it shows the amount of gems that you have collected so far.
- Bombs indicator, it shows the amount of bombs that you have.
- Arrows indicator, it shows how many arrows left you have.
- Life indicator, it shows your life in hearts, you start with 3 and with the possibility to expand to more.

Till here, the interface is just HUD, once the player press start, the ingame menu will pop and it will give the player the option to interact.

![](https://raw.githubusercontent.com/NontendoSL/Zelda-a-Link-to-the-Past-TRIBUTE/master/WIKI_IMAGES/UI/menu zeldanum.jpg)

- Items Box, it shows all the ítems you have, and the green circled one is the one your selecting.
- Currently equiped item
- Pendants your character has
- Description and sprite of the item you are selecting (not the one you have equiped)
- Options, once clicked the menu changes to:

![](https://raw.githubusercontent.com/NontendoSL/Zelda-a-Link-to-the-Past-TRIBUTE/master/WIKI_IMAGES/UI/14.jpg)

Diagram flow-chart:

![](https://raw.githubusercontent.com/NontendoSL/Zelda-a-Link-to-the-Past-TRIBUTE/master/WIKI_IMAGES/UI/15.jpg)

##INGAME POKEMON UI

Once we move to the pokemon world, the hud will remain the same as in zelda world, but the gems will appear grey (they don’t have any value in that world), while we remain on the Victory Road (once we go out, the UI will change).

![](https://raw.githubusercontent.com/NontendoSL/Zelda-a-Link-to-the-Past-TRIBUTE/master/WIKI_IMAGES/UI/grey.png)

We will keep the UI element of pokemon that shows up every time you change your location (entering the victory road, pokemon centre, etc).

![](https://raw.githubusercontent.com/NontendoSL/Zelda-a-Link-to-the-Past-TRIBUTE/master/WIKI_IMAGES/UI/Screenshot_2.jpg)

We will keep some elements of Pokémon Emerald, with some additions and tweaks to adapt it to player necessities.

![](https://raw.githubusercontent.com/NontendoSL/Zelda-a-Link-to-the-Past-TRIBUTE/master/WIKI_IMAGES/UI/pokemon world ui.jpg)

Dialogue text remains the same as in pokemon, and while link is exploring, the unique element we will have in the ui is the pokemons link has on the left side of the screen.

![](https://raw.githubusercontent.com/NontendoSL/Zelda-a-Link-to-the-Past-TRIBUTE/master/WIKI_IMAGES/UI/order pokemon not menu.jpg)

Pressing SELECT will give the player the option to see pokemons health bar and reorder them without opening any menu (Usefull between battles).

Pressing START will open the menu, that is the same style and functionality as the pokemon emerald one, at the right part of the screen.

![](https://raw.githubusercontent.com/NontendoSL/Zelda-a-Link-to-the-Past-TRIBUTE/master/WIKI_IMAGES/UI/poke world menu.jpg)

- **POKÉMON**: Will open the pokémon menu, also the same as in pokemon emerald:

![](https://raw.githubusercontent.com/NontendoSL/Zelda-a-Link-to-the-Past-TRIBUTE/master/WIKI_IMAGES/UI/pokemon menu.jpg)


We can only have 3 pokemons in our combat system, that will be the three first ones in your pokemon inventory (order matters) that’s why the other three pokemons that will not enter into the battlefield appear with a green bar.

We don’t have leveling system in our pokemons so instead of showing that to the player we put the type of the pokemon (types counters one to others).

We show aswell the hp bar, the name of the pokemon and its gender.

-> If we click one pokémon only two options appear, MOVE and GIVE ITEM, with the first one we change the order of the pokemons and with the second one we open the objects inventory that we will see now.

-	**BAG**: It opens our bag that contains all the items we have (only the pokemon ones) as shown here: 

![](https://raw.githubusercontent.com/NontendoSL/Zelda-a-Link-to-the-Past-TRIBUTE/master/WIKI_IMAGES/UI/bag inventory.jpg)

We show all the items on a list, with its ammount, sprite and description of the use.
'Provisional background sprite'.

-	**LINK**: (Player name) It will open your trainer card, with a few stats of your progress.

![](https://raw.githubusercontent.com/NontendoSL/Zelda-a-Link-to-the-Past-TRIBUTE/master/WIKI_IMAGES/UI/trainer card.jpg)

As we can see we have our name, trainer ID, money and playtime in minutes.

-	**SAVE**: Saves current game state.
-	**LOAD**: Moves you to Game Selector where you can choose a savegame to load.
-	**QUIT**: Quits game.

For the combat user interface we have the follwing:

![](https://raw.githubusercontent.com/NontendoSL/Zelda-a-Link-to-the-Past-TRIBUTE/master/WIKI_IMAGES/UI/ARENA UI.jpg)

First we have both player on top of the screen, with their pokemons. (colored ball = pokemon alive, grey ball = dead pokemon, empty ball = no pokemon)
On the bottom side of the screen we got the hp bar of each pokemon and their ability (circle) with it’s cooldown.

![](https://raw.githubusercontent.com/NontendoSL/Zelda-a-Link-to-the-Past-TRIBUTE/master/WIKI_IMAGES/UI/16.jpg)