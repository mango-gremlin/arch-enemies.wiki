Welcome to the arch-enemies wiki!

# Overview
Here we collected information on how we plan on implementing our game, as well as the final versions of our game design ideas to be implemented.

Arch Enemies is a bridge building puzzle game where a fox tries to bridge the differences of the animals in the forest to save their home from invasive species. It involves convincing other animals to join your cause, building bridges using your allies to cross a flooded forest.

# Sections

## Game Design
For each part of the game there are sections explaining the game design (and implementation?? Or is that the docs. Correct this if its wrong).

- Game Loop - general overview over the game loop elements
- Bridges - explanation of Bridge building mechanics
- Overworld Navigation - explanation of how to navigate overworld & the resource management system

- Story - the story of the game

## Current Project Structure (roughly)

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

# (no longer) <<-- IMPORTANT -->> 

As the **save-management** is still under construction and we are likely going to change and enhance it, it is necessary to **delete the local save file after fetching a new release**. 

The following paths denote a possible directory where the save files are stored: 
**Linux**: `./local/share/godot/app_userdata/Arch-Enemies/arch-enemies.json` 
**Windows**: `c:\users[user]\AppData\Roaming\Godot\app_userdata[name of the Godot project]` 
