## Basic Idea
Instead of using a loose system, where a grid is the back but not actually a node, this uses the grid as an actual node. Consequently, we have the following structure. 

![grafik](https://github.com/mango-gremlin/arch-enemies/assets/57258671/daffe1be-1fc7-4a52-ab63-30ad08e13f45)


Essentially every node grows out of the Grid, which is a TileMap. Even the player is part of the grid. Essentially the grid serves as the gatekeeper tracking what is happening within the level. Therefore, let's examine how we set up a level. On ready we call:

![grafik](https://github.com/mango-gremlin/arch-enemies/assets/57258671/544a1a78-4e7b-402b-b81e-535a5f9a9ab8)

The first part initialized the save states, they are not immediately important. Afterwards, we initialize the actual grid. With the nested for loop. At this point, it is important to speak about the structure of the TileMap and our Grid Array. All 2-dimensional objects are addressed in Godot in the following way:

<img width="297" alt="map" src="https://github.com/mango-gremlin/arch-enemies/assets/65815628/294b2e52-e265-48a5-8847-b516cdef38e6">

Essentially the top-left corner is `(0, 0)` and from there x and y increase as you go right and down respectively. That means the bottom of what we are addressing has high numbers. Our grid breaks down the screen into 10x10 squares since our window is `(1152, 648)` we have a `(115, 65)` grid, if we want the bottom right square we address `(115, 65)` not `(115, 0)` as it would be in the coordinate system conventionally used. This should explain what the nested for-loop does. It assigns into the grid what each square represents, for that we use an ENUM:

![grafik](https://github.com/mango-gremlin/arch-enemies/assets/57258671/6debebd4-95d4-4f67-bb8a-b1f7976c2c9b)

This enum lists all the types of square tiles we intend to use. It is important to note, that the TileMap is not at all changed by this. This is only an internal representation of the Grid. Besides the general layout like the ground and water, which is drawn in the editor, all other zones are filled in automatically with the appropriate tiles, like this for the spider:

![grafik](https://github.com/mango-gremlin/arch-enemies/assets/57258671/2810d79d-b22c-461e-858f-6cdeb6124e88)

For the internal representation, we need to:
- We have to modify the entity types of some squares around the animal, as the spider acts like a "glue", everything around is getting the entity type ALLOWED
- The tile(s) with the animal needs to get the entity type ANIMAL

And visually:
- Choose a layer, position and sprite and fill the tilemap

The last one can prove difficult to handle, so let's look at a non-trivial example:

![grafik](https://github.com/mango-gremlin/arch-enemies/assets/57258671/4740f0e6-7209-43fc-808b-cb3d29813239)

This is tile set for the Deer. We can see that the deer exist in a 4x4 grid. It has the ID 10 in the Atlas, if we know want to select a square in the TileMap we write `set_cell(0, Vector2i(x, y), 10, Vector2i(a, b))` where `(a, b)` is the Tile we want. The Tile set is also ordered like the Grid, meaning if you want the right antlers you will have to select `(3, 0)`. 

This should explain how we generate and then fill the grid.

## Dragging Animals
Dragging Animals is the hardest part. Godot has a built-in drag-and-drop function that is somewhat tedious to work with, however, it is what we have, so we will work with it. To get a basic intuition I recommend the following video: 

https://www.youtube.com/watch?v=dZYlwmBCziM

It cannot replace trial-and-error but gives an intuition. Still, let's repeat the basics. We have three functions:

get_drag_data(): This, upon clicking the object, collects all the relevant data

can_drop_data(): This check continuously if the cursor is over a valid place to drop

drop_data(): This actually transfers the data into the object beneath

Finally, it is important to note that drag-and-drop only works if all the nodes are control nodes and all have the script attached. This leads to the following structure within the tree:

![grafik](https://github.com/mango-gremlin/arch-enemies/assets/57258671/2c81a33c-f200-4560-8e74-a774d74d1580)

We have a parent control node, which allows us to align the nodes beneath it. Then we have a large texture-less TRect, which allows us to drag across the entire screen. Then for each animal, we have a separate TRect, that actually displays the animals. All the TRects have the same script attached, this script allows for dragging across the screen. Within that script, we implement the three functions above that allow drag-and-drop. Let's go through them one-by-one, first get_drag_data():

![grafik](https://github.com/mango-gremlin/arch-enemies/assets/57258671/d9a33394-669d-4460-8e23-5c725fca0e57)

After checking for the right conditions and if the inventory still contains the requested animal, we need to do a couple of things.
First, we need to send a signal to get the current grid. This is sent to the parent "Grid" which just transfers the current grid, which is then saved. Secondly, we have to signal that we are currently dragging, this shows the forbidden and allowed zones, more on that later. Then we have to collect the data we have to store. 

![grafik](https://github.com/mango-gremlin/arch-enemies/assets/57258671/b6351657-c35f-4e97-84f6-9856cfa3c190)

![grafik](https://github.com/mango-gremlin/arch-enemies/assets/57258671/a978fa36-4a76-4bc7-9449-42ab8a7c8342)

We store two things, the texture of our TRect and its Tooltip. We use the Tooltop to identify which animal we have. Because this identifier is a String, we have to be careful in defining it precisely. With the texture and the animal information, we can create the Preview. The Preview is the image displayed while dragging. That's about it for the get_drag_data. There is currently not much we need to know, but we can expand this in the future if the need arises.

Now we need to define the `can_drop_data()` function:

![grafik](https://github.com/mango-gremlin/arch-enemies/assets/57258671/d88fe58b-8894-4e00-a2a5-cde7c95dfe49)

Here we use the data to identify what animal we have. Then, using the current mouse position, we have to translate into the grid cell it is, we call the appropriate function that checks whether that cell is a legal target for the dragging. This is done with another function, let's examine the most complex one:

![grafik](https://github.com/mango-gremlin/arch-enemies/assets/57258671/b7b1a16c-a81f-48d5-95e6-3c7259034cd7)

It is a bit difficult to understand what is happening here if one is not used to the grid. In essence, we start from the bottom corner of the tile-map of the Deer and check each square to see if it is empty (i.e. AIR). Additionally, every bottom tile of the animal needs to be in ALLOWED or SHALLOW, any other tile can't be in a forbidden entity type. Because the Deer is not a full 4x4 grid we also have to define squares which are allowed to be filled within the grid, for that we use the is_allowed array. If any grid cell we are about is not empty or if the grid cell we are on is not ALLOWED, we return false. The functions for the spider and snake are similar, but a bit simpler, because they do not have vacant cells in their sprite.

Once we hover the cursor over a legal cell we can drop the animal, this is the `drop_data()` function:

![grafik](https://github.com/mango-gremlin/arch-enemies/assets/57258671/ec0be3fd-7663-4e64-9f1a-197cda28941a)

As you can see this function doesn't actually do much. Which is the point. Most of the work happens on the grid, so we only signal it to do that work with the given mouse position converted to a grid cell. Even the is_allowed could happen on the grid, but to save on signals we are doing that locally. 

And with that, we can drag animals into cells. Currently, there is no limit to how often we can drag. This is however fairly easy to implement with an additional condition at the beginning.

## Hide and Unhide placement-relevant Zones (`FORBIDDEN`, `ALLOWED`, `SIDE`, `BOTTOM`, `SHALLOW`)
We only want to display placement-relevant zones during the dragging. This is actually fairly simple. As you might have noticed we send a signal whenever we are dragging and also when we stop dragging. This signal is then received by a function in the Grid. This looks as follows for the hiding:

![grafik](https://github.com/mango-gremlin/arch-enemies/assets/57258671/7dfcc07a-bd50-4843-858e-0b4ecfcdf0a3)

Which at this point is just making every found cell of these types invisible. The same is true for the unhiding, which just colours a cell:

![grafik](https://github.com/mango-gremlin/arch-enemies/assets/57258671/ffdf7a7e-2d2b-4616-a08c-66b28ed12609)

## Assign initial zones
When the grid is first initialized, it checks every square if its placement relevant. This includes:
- `HAZARD`: Checks if tile is in the tileset for hazards, then adds it to `FORBIDDEN`.
- `ALLOWED`: Checks if tile is in the tileset for ground tiles, and the tile above it not in any tileset, or decoration, then assigns the above grid square to `ALLOWED`.
- `SIDE`: Checks if the tile is in the tileset for ground tiles, and the tile to the left/right is not in any tileset, or decoration, then assigns the left/right grid square to `SIDE`.
- `BOTTOM`: Checks if the tile is in the tileset for ground tiles, and the tile under it is not in any tileset, or decoration, then assigns the bottom grid square to `BOTTOM`.
- `SHALLOW`: Checks if the tile is in the tileset for water tiles, and the tile above is is not in any tileset, or decoration, and the tileset below is in the ground tileset. Then assigns the current square to `SHALLOW`. 

As we also want to prevent the player starting inside an animal, we must assign the tiles surrounding the player to FORBIDDEN, which is also done during the `_ready()` function. As this requires converting pixels to grid squares, this is sometimes slightly inaccurate to the expected result. The only solution to this problem and dragging the fox in the editor to a better spot. 

Additionally, for every tile marked as water or hazard, a 11x11 collision shape is spawned on them, connecting to the player, causing the player to reset their position when touching a collision zone. The size must be 11x11, or else the player can walk on water. It's also possible to split the shape spawned by water and hazards, but this requires some adjustment.

## Hierarchy of Tiles
It should also be noted that tiles follow a hierarchy, as every grid square can only belong to one type. Thus, types follow a hierarchy, where lower ranked types are overwritten: `FORBIDDEN` > `ALLOWED` > `SHALLOW` > `SIDE` > `BOTTOM`.


## Reset and Go Back
Finally, we would like to reset all animals or return to a previous layout. This is essentially done with save states. In essence, we save the starting grid, and then whenever we change the grid, we save the previous version in a list of safe states and track in which state we are. Because having an infinite amount of save states would be a problem, both in implementation and because of memory, we are limited to 10 save states. Here is the reset:

![grafik](https://github.com/mango-gremlin/arch-enemies/assets/57258671/3b248858-a5dd-4d11-aabd-0a884d75d4c5)

When we want to reset, we simply empty the list of safe states and then return to the saved start grid. Going back one step is much harder and done as follows:

![grafik](https://github.com/mango-gremlin/arch-enemies/assets/57258671/da40d8e6-2ae2-4d6d-9f7a-a5f1af891f30)

When we want to get the previous state, we simply call it from the list of saved states, importantly we have some fail-safes here to avoid wrong calls. These both work fine, but currently if one has returned to the maximum amount of previous states, it can go no further. This might not be optimal. It might be worth trying to see if more save states slow down the game too much.

## Swap between Grid and Jump
To prevent the player from cheating and starting to walk around while continuing building, there are two modes separated from one another. One is the "drag-mode" for building, where walking is not allowed, and "fox-mode", where the jump-and-run part begins, and building is not allowed. The mode we are in is saved via variables in a global script, and gets toggles fairly easily:

![grafik](https://github.com/mango-gremlin/arch-enemies/assets/57258671/8ae19594-ba7a-4609-94c5-8ea91541dd6b)

Note that in "fox mode", the reset and last_stage buttons are hidden, to signal to the player that building is not allowed and prevent them from even trying.

## Player
The player follows the general jump-and-run script with the spacebar for jumping, "a" for walking left and "d" for walking right. Colliding with a grid cell of the type water or hazard will reset the player to its starting position, same for changing to "drag-mode".

![grafik](https://github.com/mango-gremlin/arch-enemies/assets/57258671/26a273ae-a031-4c48-ae16-b32dedfe5605)

Besides the expected functions like walking, jumping, falling and detecting collisions, the player gets a grace period before falling, called "coyote time", where jumping is still allowed.

In detail, when leaving a floor tile and basically starting to fall, the coyote timer starts for a set period of frames:

![grafik](https://github.com/mango-gremlin/arch-enemies/assets/57258671/09dfb897-d240-4322-bee1-a8d18774bc52)

While the coyote timer is still running, jumping is still allowed:

![grafik](https://github.com/mango-gremlin/arch-enemies/assets/57258671/1a976e9b-f6b2-4aeb-9135-9acf1d176c51)

But when the coyote timer runs out, it sends a signal to the script to end the coyote time:

![grafik](https://github.com/mango-gremlin/arch-enemies/assets/57258671/d2e3661c-ecc7-4605-9c61-e3541540824a)

## Goal menu
The final goal is and was always, to get to the other side and trigger the goal menu hitbox. It looks like follows:

![grafik](https://github.com/mango-gremlin/arch-enemies/assets/57258671/a0d2256a-3baf-4892-9761-2e70ed04aedf)

There are three buttons for the player to choose from. It's possible to either
- continue to the main world, which will signal to the SINGLETON that the level was solved

![grafik](https://github.com/mango-gremlin/arch-enemies/assets/57258671/030a3980-8fac-4a38-aa2f-b43b00d4a2db)

- retry a level, which will reset the player and all animal positions

![grafik](https://github.com/mango-gremlin/arch-enemies/assets/57258671/18e40c85-00f9-47d0-a7df-7e4326d69d94)

- or just look at the player's solution, if the wish to adjust it comes up. As you can see it's basically the same code as for the retry button, but doesn't reset the grid and animal positions:

![grafik](https://github.com/mango-gremlin/arch-enemies/assets/57258671/cf3db042-8e02-4ceb-ac7c-bc77daeefa14)


## Rotation and Mirror
While we really wanted to implement these functions, it is not feasible with our current approach. 

