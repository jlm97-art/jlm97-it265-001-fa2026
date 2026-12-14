# Game Design Document

### Game Concept

### Genre: Dice-roller, item-heavy, quota-based

### Target Audience: Casual board-game players, strategists, fast-paced players, sabotagers

### Game Flow Summary

How does the player move through the game.   Both through framing interface and the game itself.
The player moves across the board by rolling the default dice every time it is their turn. The roll value of the dice
determines how many spaces the player will be able to move, in which this roll value can be altered by consumable "items".
These items influence the roll value, and therefore how many spaces the player can move by either adding or dividing the 
potential roll value before rolling the dice.

### Look and Feel

What is the basic look and feel of the game?  What is the visual style?
The visual design of the game centers around a city theme. Colors associated with a vibrant city, most notably different shades of blue, are used heavily, with some exceptions like red or yellow to indicate important events. Freaky Taxi is supposed to make the player feel like they are put into a constantly moving city with the intended fast-paced gameplay. No turn takes more than a few seconds to a minute, making both players feel on-edge while the core mechanics of randomness, item control, and current currency quotas for each simultaneously make them feel inclined to make a quick strategy that could turn the current situation in their favor, and to take risks in hopes of gaining a huge edge over the other player.

## Gameplay and Mechanics

Freaky Taxi is centered around the traditional dice-rolling genre. For the gameplay, players take turns rolling a dice on each of their turns and move a certain number of spaces on the board depending on the dice's value. When a player lands on a tile, they may gain certain benefits or negative effects (gaining coins, opportunity to enter a shop, lose a set amount or random amount of coins, etc). 

Alongside this, a core mechanic of Freaky Taxi is that the player is also able to utilize item dice sets that they may gain through shop tiles in exchange for coins, or through one of the tile variants, the dice gain tile. These dice have unique effects on the player's default roll value before rolling the dice, and can help a player plan their next roll in order to better their chances of reaching a certain tile that they need to get to.


#### Game progression
Progression in Freaky Taxi is defined as collecting coins throughout the board in order to reach the quota before the other player does. As the game progresses, item inventory for each player may vary greatly from the beginning of the game.

#### Mission/challenge Structure 
In Freaky Taxi, the main mission is to collect the required amount of currency coins and reach the "taxi" tile before the other player does so. The challenge structure centers around setting the currency quota before the game starts, which amplifies the feeling of reaching the currency quota knowing that multiple factors can hinder the player as they get closer to it.

#### Puzzle Structure

#### Objectives

The main objective of Freaky Taxi is to collect currency coins throughout the board tiles, and to amass a given amount via the currency quota. Alongside this, the player must also reach the "exit" tile whilst having enough coins.

#### Play Flow

The flow of Freaky Taxi is turn-based, meaning that one player makes their moves before another player, creating a loop between the two. Actions in between influence how long each turn may take, such as visiting an item shop or coming across an event tile.
### Mechanics

What are the rules to the game, both implicit and explicit.  This is the model of the universe that the game works under.  Think of it as a simulation of a world, how do all the pieces interact?  This actually can be a very large section.

The core rules of Freaky Taxi are:
- Each player starts off with 8 coins.
- Players must collect a certain number of coins (defined by the Goal Adjustment screen before continuing to the main game)
  and land on the glowing "Taxi" tile before the other player in order to win.
  - You cannot win unless your final dice roll value is equivalent to the number of tiles between you and the Taxi tile, the     the Taxi tile included. This means if you have enough coins but roll a value higher than the distance to the Taxi tile,
    the game will not end.
- Each player can hold a maximum of 5 item dice, one kind of each.
- In shops, the player can purchase a maximum of two randomly selected item dice per visit.
  - Attempting to buy a dice without the sufficient amount of coins results in no penalty but no dice being added to your
    inventory either.
- Gaining another copy of an item dice set you already have converts it to a set amount of coins.
- A player may only move if it is their turn, and after the previous player has interacted with the tile they landed on. Whose turn it is will be indicated by the dice panel on the bottom left, showing the player and telling them to make their moves.


#### Physics

How does the physical universe work?

In Freaky Taxi, physics between players and interaction with different tiles is handled by colliders. Each player and tile has a collider tag (made in Unity 2D). As a result, during each move when the player moves a certain number of spaces depending on their final roll value, the game checks the collider tag of the tile that the player has landed on and collided with, which therefore gives the player the respective effects depending on said tag, and therefore the tile they landed on.

#### Movement

Movement in Freaky Taxi is defined by the default and item dice that the player must use on their turn in order to traverse the board. Given the board is a triangle, a player may use their item and default dice to traverse through a solid portion of the board, or only a few tiles.

#### Objects

Players are not able to pick up objects physically in Freaky Taxi, given that each player is simply represented by a moving sprite along the board. However, the game has an inventory system; whenever the player lands on a shop tile, they have the option of purchasing two item dice that are randomly selected to appear in the shop, provided that they have enough currency coins.

#### Actions

A numerous amount of buttons are used in Freaky Taxi. Almost every UI panel (The dice panel, the shop panel, the event panel, and random dice gain panel) utilizes buttons to navigate through menus, confirm decisions such as buying dice, and, most importantly, interacting with the dice in the dice panel to move the player. Buttons are also used to navigate through screens.

#### Combat

There is no combat implemented within this board game, however conflict does present itself through random event tiles,
as currency values or items may be swapped between players. This can force players into an advantage or disadvantage, and
change their approach on how to optimally use the next coming turns in order to reach the best outcome.

#### Economy

The economy of this game centralizes on currency coins, which acts as a "quota" system for each player. Such coins can be given, taken away from, or multiplied depending on what tiles or items the player uses. Another part of this game's economy is the item system, as the player is able to use said coins to purchase items in order to gain an advantage in the coming turns.

#### Screen Flow
Screen flow is handled by buttons, in which these instances are when the player clicks the "play" and "go" buttons in the title screen and goal selection screen respectively. Screen change is also present when a player lands on the taxi tile while having enough currency coins before the other, in which this transitions to the appropriate win screen.

### Game Options

One major option of Freaky Taxi is the quota value the players are able to set before the beginning of the game. Altering this option essentially defines the amount of playtime for the given session. This option affects gameplay as it demands more of a strategical approach from players as to how they shall amass a large amount of coins with minimal setback.


### Replay and Savings

No save points are present within Freaky Taxi. However, gameplay is repetitive, with there being an option to restart play after a player has won the current session.

### Cheats and Easter Eggs

No cheats are present within Freaky Taxi, nor are easter eggs to any media.

## The Story, Setting, and Character

### Story and Narrative
Freaky Taxi has a very limited storyline, with there only being the premise of the players being stuck in the city and having
to find enough money to make it to the taxi and leave.

### Game World

The game world of Freaky Taxi consists of a city-themed board. This board contains a variety of spaces that resemble common areas that one might find in a city. These may contain shops, avenues (event spaces), or roads (random dice areas). Functionally, they also serve as core mechanics of the game.

#### Areas

including the general description and physical characteristics as well as how it relates to the rest of the world (what levels use it, how it connects to other areas).
Areas are represented by the different tiles across the board. These tiles give different effects to players when they arrive and stop at them, in which said effects can be either positive (more coins), negative (less coins), random (event spaces), or neutral (shops, which players can give coins for extra item dice).

### Characters

The characters are relatively shallow in Freaky Taxi. Such characters do not even possess human traits, as they are literal inanimate objects (sunglass and a suitcase).

### Playing Levels

The map in Freaky Taxi is of a triangular board. There are 27 tiles in total, 9 for each side of the board. There are no levels in the game, only tiles that give beneficial or hindering effects to the player.

## Interface

The interface consists of five main panels, in which several of these are only visible when a player lands on a specific tile.
### Visual System

The HUD consists of three main panels. The coin panel is displayed on the top left of the screen, which displays the coin counts for both players. The dice panel is displayed on the bottom left, which displays the interactable dice object, the label for whose turn it is, and the inventory of the player who is currently rolling. The goal panel is displayed on the top right, which displays the goal quota amount for the current play session, depending on what the players chose in the goal selection screen via the slider. Three more interfaces are hidden and are only activated when a player lands on their respective tile. The shop interface is only visible when landing on the shop space, and displays two random item buttons that the player can click on to buy if they do not have them. The event panel is only visible when landing on the event space, and displays the random effect that the player or both players may receive. The random dice panel is only visible when landing on the random dice gain tile, and displays the random dice the player received.

### Control System

How does the game player control the game?   What are the specific commands?

The player controls their figure by using the default dice to roll a value, in which the figure then moves that many spaces on the board. The player also has another command to use, being item usage. Below the default dice, the player can select different item dice from their item bar and influence their final roll value as a result.

### Audio, Music, Sound Effects
N/A
### Help System
The player can navigate to the help screen from the title screen, in which this displays the different tile effects and items.
## Artificial Intelligence
N/A
### Opponent and Enemy AI

There are no opponent or enemy A.I. implementations in Freaky Taxi, as it is designed for two real players to take control of each player figure.

### Non-combat and Friendly Characters
N/A
### Support AI

Freaky Taxi utilizes a variety of Unity functions in order to determine randomness in each play session. The Random.Range() function is used in events such as deciding who moves first, and giving players a random amount of coins when landing on the random coin up/down tile. The RoundToInt() function also serves as a support A.I. feature, in which this rounds certain values to the nearest integer (such as dice roll value when interacting with the half dice roll item).

## Technical

### Target Hardware
Computer, P.C.
### Development Hardware and Software (including game engine)
Unity 2D
### Network requirements
WIFI required, as it is a browser game.
## Game Art

Freaky Taxi's art style utilizes hand-drawn sprites for the tiles in order to prevent any confusion in interpreting what the
tiles do, pixelated sprites for the coin UI, and real photography to match the city theme.

Source: [cs.unc.edu](http://wwwx.cs.unc.edu/Courses/comp585-s11/585GameDesignDocumentTemplate.docx)
