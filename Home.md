Welcome to the arch-enemies wiki!

# Overview
Here we collected information on how we plan on implementing our game, as well as the final versions of our game design ideas to be implemented.

Arch Enemies is a bridge building puzzle game where a fox tries to bridge the differences of the animals in the forest to save their home from invasive species. It involves convincing other animals to join your cause, building bridges using your allies to cross a flooded forest.

# Sections

## 00 Playtest
Quick summary of our playtest, how it went, what we implemented.

Can be found [here](https://github.com/mango-gremlin/arch-enemies/wiki/00-Playtest)

## 01 Game Loop
What does our game loop consist of? Explanation of Core/Primary, Secondary, Tertiary Gameplay Loop.

Can be found [here](https://github.com/mango-gremlin/arch-enemies/wiki/01-Game-Loop)

### 01.01 Planned Levels
What levels we had planned and which we implemented. What were the thoughts behind each level design.

Can be found [here](https://github.com/mango-gremlin/arch-enemies/wiki/01.01-Planned-Levels)

## 02 Bridge Building
What are the mechanics of the Bridge levels, how do the different animals/elements like hazards work and interact.

Can be found [here](https://github.com/mango-gremlin/arch-enemies/wiki/02-Bridge-Building)

## 03 Bridge Implementation
Implementation of the drag and drop using Godot built-in functions and how the Rules for the game were implemented.

Can be found [here](https://github.com/mango-gremlin/arch-enemies/wiki/03-Bridge-Implementation)

## 04 Overworld Navigation
How to create different elements in the overworld, like Bridges, NPCs and items and how to set them up so that they work with quests.

Can be found [here](https://github.com/mango-gremlin/arch-enemies/wiki/04-Overworld-Navigation)

### 04.01 Overworld Implementation
How were the different systems for the overworld implemented, like Item Interactions, the dialogue system, how different types of dialogues are set up, how the bridge tracking system works, and how to assign levels to bridges. (Documentation)

Can be found [here](https://github.com/mango-gremlin/arch-enemies/wiki/04.01-Overworld-Implementation)

## 05 Story
Story overview, with the first part explaining the part of the game that was implemented (which items go with which animal, what quest are they connected to in-game, and how does the overworld look) and then some extra ideas and npcs, as well as characterisations of the NPCs.

Can be found [here](https://github.com/mango-gremlin/arch-enemies/wiki/05-Story)

## 06 Conventions
Naming and coding conventions we agreed on.

Can be found [here](https://github.com/mango-gremlin/arch-enemies/wiki/06-Conventions)

## 07 Implementation
Guide on how to structure our documentation.

Can be found [here](https://github.com/mango-gremlin/arch-enemies/wiki/07-Implementation)

## 08 Meeting Notes
Highlights from our most important meetings can be found summarised here.

Can be found [here](https://github.com/mango-gremlin/arch-enemies/wiki/08-Meeting-Notes)

## 09 Final Presentation
The plan for the final presentation is outlined here.

Can be found [here](https://github.com/mango-gremlin/arch-enemies/wiki/09-%E2%80%90-Information-for-last-presentation)

## 10 Speedrun Leaderboard
During the playtest there were a couple of speedruns, which is why we set up a leaderboard.
Can be found [here](https://github.com/mango-gremlin/arch-enemies/wiki/10-Speedrun-Leaderboard)

## 11 Sound Implementation
How the current sound implementation works, how to add or change existing sounds, and which improvements can be made to the current system.
Can be found [here](https://github.com/mango-gremlin/arch-enemies/wiki/11-Sound-Implementation)

# Current Project Structure (roughly)

```
.
└── Arch-enemies/
    ├── assets/
    │   ├── art/
    │   │   ├── characters/
    │   │   ├── cutscenes/
    │   │   ├── dialogue/
    │   │   ├── objects/
    │   │   ├── particles/
    │   │   ├── tilesets/
    │   │   └── ui_elements/
    │   ├── sound
    │   ├── tutorial_screenshots
    │   └── main_menu_background.png
    ├── bridges/
    │   ├── assets/
    │   ├── scenes/
    │   └── script/
    ├── overworld/
    │   ├── dialogue/
    │   ├── dialogues/
    │   ├── entities/
    │   ├── scenes/
    │   ├── scripts/
    │   └── ui/
    ├── settings_scripts
    ├── singleton_scripts
    ├── sound
    ├── export_presets.cfg
    └── project.godot
```

# (old) manual Save File management

As the **save-management** is still under construction and we are likely going to change and enhance it, it is necessary to **delete the local save file after fetching a new release**. 

The following paths denote a possible directory where the save files are stored: 
**Linux**: `./local/share/godot/app_userdata/Arch-Enemies/arch-enemies.json` 
**Windows**: `c:\users[user]\AppData\Roaming\Godot\app_userdata[name of the Godot project]` 
