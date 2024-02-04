## Basic Concept
Every relevant scene has one or two AudioStreamPlayer attached, which govern Sound Effects and in some cases (levels, overworld), walking sounds.

. These have three important attributes each:
- `volume_db`: governs the volume of the sound. This value must be given in db, which is a log metric, so the Godot native functions `linear_to_db`and `db_to_linear` are highly useful when changing this value.
- `stream`: governs which sound is played. Input must be a valid, loaded sound asset. 
- `playing`: governs if a sound is played or not. If you want to play a sound, set this to true, to pause, set it to false. If a sound is played in its entirety, Godot sets this to false.

Background music is handled differently than Sound Effects: instead of being a separate node in each scene, it is a Autoload node, and the stream is set as a loop. This is done to prevent the background music from cutting when transitioning to another scene. 

## Playing sound effects
To play a sound effect from code, you must connect a signal to `effects_sound.gd`, which should be attached to the AudioStreamPlayer. The signal should be the following: `play_sound(sound_type)` where `sound_type` is a string corresponding to one of the defined sounds in the scripts. Below are the currently available sound effects:
![image](https://github.com/mango-gremlin/arch-enemies/assets/104799849/660f7154-7bcf-4e51-93e3-c8691b74579c)


## Walking Sound
Walking is a bit harder than simply playing sound effects, since it is independant from other sound effects and needs to be looped when the player is walking, and stopped if not. The latter requires a Timer node, so each level and the overworld has a separate `Walking_Timer` node. In `walking_sounds.gd`, it checks if the timer has stopped and the player is walking, if both is true, the sound is played, and the timer reset to 0.18s, to loop the sound at the specific time. Note that this depends on the `Global.walking` attribute, which is set in various parts of the code, and might be relevant for future refactors. 

## Sound Settings
To set the volume of each sounds, we have implemented a menu, accessible from the pause menu in overworld and the levels, as well as the main menu. All access the `settings.gd` script, which is an Autoload script. Here, theres separate values for main, effects and music sounds are defined as values between 0 and 1. You can call `Settings.get_effects_volume()` and `Settings.get_music_volume()` to get current volumes anywhere. Inside the settings menu, these values are accessed and set when pressing the apply button.

Most importantly, there exist three similar, but not identical settings menu, thanks to the different implementation of the pause menu:
- overworld: entered as new scene, cloud background, includes back button and own AudioStreamPlayer for sound effects, which name is directly accesses to apply sound effects. Is entered as separate scene.
- main menu: same as the scene for overworld, but uses different signals to leave and enter the scene.
- bridges: entered by toggling visibility, forest background, no back button or own AudioStreamPlayer for sound effects. Like the pause menu, it can be left using the esc key. Uses the `apply_volume` signal to toggle volume. 

## Possible Future Improvements
- There's currently no sound effect for picking up items
- NPCs currently have a generic sound when initiating dialogue, in the future, each NPC could have their unique, or animal specific sound
- The `effects_sound.gd` script contains some redundant code, could be refactored
- `settings.gd` currently has all code required for a reset button for volume, but this is currently not used
- Sound Effects cut when changing scene, especially noticable with buttons. Implementing a more sophisticated system with AudioBuses and/or another Autoload node is a possible solution.
- The Sound menu currently has three distinct implementation, which their own scene, which is rather cumbersome to implement changes. Note that this requires significant re-coding of related scenes (pause menu for overworld and bridges, and main menu). 