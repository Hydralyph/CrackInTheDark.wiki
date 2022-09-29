# CS201 - Interactive Design Document
## Chernobyl: The Four Keys (Working Title)

![20220311001533_1](https://user-images.githubusercontent.com/13327355/157653116-7204dacc-b59b-4b66-8f03-9c0bad96042e.jpg)
_Stalker: Shadow of Chernobyl - Small Village (Credit: Hydralyph)_


### Executive Summary
The game I have chosen to create for this assignment is a relatively simple 3D exploration game. The main inspirations for this game are from a mix of games. One is Stalker: Shadow of Chernobyl (World Environment, overall feel) and Slender: The Eight Pages (Gameplay), alongside some own changes to the mix.

![Slender: The Arrival (Finding a note)](https://oyster.ignimgs.com/mediawiki/apis.ign.com/slender-the-arrival/f/f1/Slender_8Pages8.jpg)
_[Slender: The Arrival - Finding a Note (Credit: IGN Wiki)](https://www.ign.com/wikis/slender-the-arrival/Part_2:_The_Eight_Pages)_

The idea of the game is to roam the level looking for four keys that will allow you to escape the level, and win. However, there are obstacles in the way of the player which will make finding these keys difficult.

## High Concept
Chernobyl: The Four Keys (Working Title) is a 3D exploration game for PC (Windows). You start in the Chernobyl power plant after the nuclear incident, and must make your way out towards the exclusion zone, finding four keys that will allow access through the destroyed zone. Can you make it out alive, or succumb to the radiation sickness and fail?

The player will roam through levels based around condensing the various areas around the Chernobyl reactors finding keys, radiation medicine, and clothing to attempt to make it to the exclusion zone border. Various challenges present themselves along the way, includng radiation, rubble, and potentially even soldiers, ordered to shoot on sight. The player may also come across collectibles to find, including letters to families and notes left behind by other survivors.

The game is currently intended to be a **First Person** experience.

## Project Parameters/Details
**Project Duration** - To be Confirmed

**Alpha Due** - 2 Weeks before end of Project (Subject to Change)

**Engine** - Unity (ADD VERSION)

**Target Platforms** - Windows

**Programming Language** - C#

**Team Size** - 1 (Jamie Adaway)

### System Requirements (Subject to Change)
Currently, these requirements will be based on the system being used to develop the game, and may change later in the project when new systems are tested.
* **CPU** - Ryzen 7 3700X (8 Cores, 16 Threads)
* **RAM** - 16GB (DDR4, 3200Mhz)
* **GPU** - AMD Radeon RX 6600XT (8GB VRAM)
* **Storage** - TBD

### Supporting Software (Subject to change, added as necessary)
* Trello - Project Management
* Obsidian - Documentation (Will be added to the Wiki section at a later date)
* Git/Github - Version Control

## Target Audience
This game is intended generally for people who enjoy exploring an environment in search of something whilst managing player health etc, Ages 15-30.

**Primary Audience**
* No Gender Specified
* Ages 15-30
* Plays and enjoys games where exploration is a major factor

**Secondary Audience**
* No Gender Specified
* Ages 31 and up
* Small experience in exploration in video games

## Gameplay Overview
### Core Functionality
**Open Levels** - Levels are more open ended, and allow the player to explore without locking them into a linear corridor.

**The Four Keys** - The player must locate and collect four keys, which will allow them passage past the exclusion zone, and to relative safety. Without these keys, the players fate will only be death inside the hell of Chernobyl.

**Radiation System** - The Players radiation level slowly ticks up over time, with certain areas/objects making this faster or slower, meaning there is purpose to entering and searching buildings and areas for radiation medicine and thicker clothing. Creates a system where transit outside is necessary but dangerous, and has to be managed.

**Enterable Buildings** - The player can enter buildings to search for radiation medicine and clothing to improve their survival chances. They also can shelter from the worst of the radiation inside, although they should be wary of some buildings, for radiation sources can lurk anywhere.

**Enemy Troops System (Stretch Goal)** - Nondescript soldiers are stationed the border of the exclusion zone and major roads, with orders to shoot on sight. The player will have to avoid these merchants of death to get out alive.

### Secondary Features (Not Finalised)
* Radiation Detector
* Collectables (Letters/Notes)
* Achievements (Stretch Goal)
* Inventory System (Stretch Goal, For Medicine and Clothing)

## UI
I am intending for UI to be a relatively simple affair, with only some colour palette and effect choices applied. The ingame HUD will have a green hue/tint around its text and UI elements, to emulate a 1980's style terminal/computer interface. Also meshes well with the radiation aspect.

## Wireframes
Most items in these wireframes are subject to change, and are of course placeholders.

**_Main Menu_**

Notes:
1. Continue will be greyed out if there is no current save file.
2. Showing the last played level in the background is subject to change.

![Wireframe Main Menu](https://user-images.githubusercontent.com/13327355/157676165-4ff4f5b8-7097-4a62-9dea-143c36217511.png)

**_Options Menu_**

Notes:
1. More options may be added as development progresses, and may require some sort of tab system, not shown here. This is however, unlikely.

![Wireframe Options Menu](https://user-images.githubusercontent.com/13327355/157676363-9f22e015-f5b2-4adf-9524-c78cea4bd997.png)

**_Pause Menu_**

Notes:
1. "Return to Title" is how the player accesses the main menu, whereas "Exit" closes the game. May be prudent to pop a confirmation box up for "Exit".

![Wireframe Pause Menu](https://user-images.githubusercontent.com/13327355/157795804-921a2778-da17-4896-b00c-32c82546d4d0.png)

**_Ingame HUD_**

Notes:
1. This is very much a prototype wireframe, and may change during developement.

![Wireframe Ingame HUD](https://user-images.githubusercontent.com/13327355/157795829-a0799bc0-2a59-43f6-82f4-e21153ecab5e.png)

# Links
**_[Figma Board - UI Prototyping](https://www.figma.com/file/wXWn1P0XLd6jzi6skpz5od/CS201---Chernobyl%3A-The-Four-Keys-(Working-Title)?node-id=0%3A1)_**

**_[Trello Board - Project Management](https://trello.com/invite/b/NeamQENu/736aa3a54dba1bfb598245530ba8dfd4/cs201-chernobyl)_**