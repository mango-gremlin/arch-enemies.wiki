Welcome to the arch-enemies wiki!

# Overview
Here we collected information on how we plan on implementing our game, as well as the final versions of our game design ideas to be implemented.

Arch Enemies is a combat-bridge building game where a fox tries to bridge the differences of the animals in the forest to save their home from invasive species. It involves convincing other animals to join your cause, building bridges using your allies to cross a flooded forest.

# <<-- IMPORTANT -->> 

As the **save-management** is still under construction and we are likely going to change and enhance it, it is necessary to **delete the local save file after fetching a new release**. 

The following paths denote a possible directory where the save files are stored: 
**Linux**: `./local/share/godot/app_userdata/Arch-Enemies/arch-enemies.json` 
**Windows**: `c:\users[user]\AppData\Roaming\Godot\app_userdata[name of the Godot project]` 

# Plans for using the Wiki
- include issues when revolved in the corresponding sections

# Sections

## Game Design
For each part of the game there are sections explaining the game design (and implementation?? Or is that the docs. Correct this if its wrong).

- Game Loop - general overview over the game loop elements
- Bridges - explanation of Bridge building mechanics
- Overworld Navigation - explanation of how to navigate overworld & the resource management system

- Story - the story of the game

## 100% Speedruns Leaderboard


| # | Player | Best Time |
| ---- | ---- | ---- |
| 1 | Gans Anonym | 02:49.99 |
| 2 | UnBEElievable | 03:57.95 |
| 3 | SoReelality | 04:46.33|
| 4 | Gans Anonym | 05:12.73 |

## Implementation

- Conventions
- Project Structure (planned)

```
.
├── Arch-enemies
│   ├── assets
│   │   └── sprites
│   │       ├── bridgepuzzle
│   │       ├── combat
│   │       ├── common sprites
│   │       └── overworld
│   ├── icon.svg
│   ├── icon.svg.import
│   ├── project.godot
│   ├── scenes
│   │   ├── _debug
│   │   ├── game_scense
│   │   ├── main.tscn
│   │   └── menu
│   └── src
├── docs
│   ├── coding_conventions.md
│   ├── meeting_notes
│   │   └── game_design_meetings
│   │       └── 1_broad_concepts.md
│   │   └── general_meetings
│   │       └── 1_meeting_notes.md
│   │   └── coding_meetings
│   │   └── ui_asset_meetings
│   └── README.md
├── Asset-Collection
│   ├── final-assets
│   ├── README.md
│   └── wip-assets
├── LICENSE
└── README.md
```