# Gameplay

## Visual Investigations
_**NOTE:**_ This Visual Investigation was made at the beginning of the Development stage. Aspects of the Game's Design may have changed from this initial investigation.

![](https://trello-attachments.s3.amazonaws.com/5e6ee73fa086cf226ef47f8d/5e6f5c44c2d7b96418a6b86b/6c7d667734d0d406596b1f6107f54f87/Visual_Investigation_-_Gameplay.jpg)
A lot of ideas have been thrown around for how the game should play, and I think it would be a good idea to have some examples given from other titles to better provide an idea as to what we mean. It's better to look to other titles then to reinvent the wheel, of course not stealing the ideas outright but building and iterating on them to create something new and exciting.

Of course, a bit of inspiration for the sneaking mechanics most likely might come from a game such as Metal Gear Solid. I don't think it would be right to take everything from the game, things like the Radar system wouldn't really work in this instance, but perhaps some ideas may come into play. For example, the ability to snap to walls and walk along them may be useful not only as a visual mechanic but also for gameplay instances. You can not only look around the edge of the wall to see without being seen, but you also might be able to use it to get through tight spaces, making movement more fluid. Having multiple items with different uses might be interesting too, with distraction and attack items. Perhaps a throwable can to distract them, similar to Clickers from The Last of Us, and dishwashing liquid to slip up the Guard when your seen, allowing you to get away before your caught.

The Guard should perhaps work on a system similar to games like Metal Gear Solid or The Wind Waker. In those instances, guards are either in a Patrol or Alert stage (We can ignore the Searching stage as that might be hard to program). They follow a pre-determined path and will only leave it until you have been seen to chase you, going back to it after they lose you and go back to their Patrol stage. Possibly as a visual queue to the player, the visible area that the Guard can see you in can be determined by the distance of the flashlight's light to the Guard themselves. If the player is outside of that light, they won't be seen, and if they are inside of it, the Guard will become alerted and chase the player either until they are caught or lose the Guard.

In that sense, the game might benefit from a short, arcade-style gameplay loop, similar to games like Point Blank or Jumping Flash. Considering that the levels may be set in a shopping complex, there is most likely going to be various floors with different sections (Electronics, Groceries, Clothes, etc.). To give gameplay reasoning to the story, it would be beneficial to have the floors set out as different short-form levels. It makes sure the gameplay stays fast and punchy while not keeping the player too bogged down on one level. Perhaps there could be a timer that the player has to finish the level in, say they need to collect the five items in the allotted time before they can move on, and the remaining time can add on to a score multiplier. Similarly, the player can be informed on what items they need to collect such as in Untitled Goose Game, before each level.

Finally, when it comes to how the player will prepare for each level, as discussed, there could be a small camera pan through the level to give them a view of what's around beforehand, preparing them for the level but not giving them too much info as to spoil it. Either this could be done as a flythrough similar to the start of levels in Super Mario Sunshine, or it could be an overhead isometric shot before the camera pans down to the back of the penguin.
These are just some ideas as to what could be included with the gameplay, some might be used, some might not be, but I think it's good to get these suggestions out there.

Gameplay Visual Investigation created by _**Darcy Wilson**_

## Mechanics
### Looting (Core Mechanic)
* Steal items and return them to the den without being caught. 
* Each area will have a list of items the Penguin needs to loot. These items are typically locked behind a puzzle or placed in a spot that requires some low-level parkour to get to. These puzzles aren’t exactly puzzles but are simple rudimentary obstacles that will mostly require items and tools scattered around the map.
* Once the Penguin has completed the puzzle or has reached the item, they now have to somehow drag the item to the starting area so that it can cross that item off its list.
    * The roaming Night Guard will be a key factor in shaping the method by which the player gets the item back to the starting area.
### Night Guard
* The whole game will have one night guard that roams the map, which will add pressure for the penguin to sneak around and complete his objectives.
* Players will have to either sneak around the Night Guard, lure him away or trip him over with things to continue with their objective. 

### Inventory Management
* The Penguin will not have any inventory, instead, the Penguin will have to tackle the task of managing multiple Items with only two flippers. This will lead to players being forced to plan ahead otherwise they’ll be running all over the place to fetch items they didn’t bring with them. 
* Some areas will have puzzles that require different tools and Items to unlock/complete.
* Items in the game come in two tiers:
    * Small
        * These items can be held on one flipper, meaning the Penguin can hold two small items at the same time.
    * Large
        * Large items require two flippers to hold, which means the Penguin will have less mobility. 
### Score System
* Each Item the Penguin successfully brings back will be added to the total score. Ultimately the goal is to grab as many items as possible before the Night Guard catches you. 
* At the end, the cutscene will show the Penguins enclosure packed full of the looted items. 
### Sliding
* The Penguin can hop forward and slide on its belly, which gives it a boost in the direction it is facing. The speed of the slide is decreased the longer the penguin is on the belly, though other methods such as soap or wet floors can help prolong the speed of the slide. 

## Player Movements
### Controls
* WASD keys will be used to move.
* Mouse to look
* Space is to climb or jump
* Left click and right click is to grab (each side is for their respective flipper)
* Shift is to slide.
* Tab brings up the list of Items
* The ‘E’ key is for the Penguin calling (could be used to bait the Nightguard)

## User Interface (UI)
### List of Items
* The list will be tucked away from the screen. When the player presses Shift, the list will unfold into the frame and display the list of Items. Afterwards, the animation is reversed when the player tucks the list away.
* Items that have been delivered will have its name pop up at the top of the screen, where a line will be drawn across its name before it fades out. The player can summon the list and see the delivered Item has been crossed out. 
### Items
* There are slots at the bottom left of the screen that will show what Items the player currently has equipped. 
### Avatar
* An Avatar of the Penguin is displayed on the bottom right side of the screen. This avatar will mimic the player's movements and abilities. This will be a separate model/animation so that the player can see what they look like. This is mainly used for when the player starts putting equipment on the Penguin, like top hats or small capes. 
## Game Modes
_**NOTE:**_ These possible Game Modes are subject to change
* Single-player mode (Player Vs. Computer (Story/Survival)
* Split-screen mode (Team/Vs. (Sale Frenzy (compete to obtain more items than another player) Free-for-All, Time Attack)

Section Compiled by _**James Nguyen**_ and _**Michael Cipriano**_