## Basic Idea
Instead of using a loose system, where a grid is the back but not actually a node, this uses the grid as an actual node. Consequently we have the following structure. 

<img width="129" alt="Grid Structure" src="https://github.com/mango-gremlin/arch-enemies/assets/65815628/9c4a9d0b-494f-41ac-89c3-e7ee72f3b1c4">

Essentially every node grows out of the Grid, which is a Tilemap. Even the player is part of the grid. Essentially the grid serves as the gate-keeper tracking what is happening within the level. Therefore let's examine how we set up a level. On ready we call:

<img width="129" alt="Grid Structure" src="https://github.com/mango-gremlin/arch-enemies/assets/65815628/0a2568f5-5fbc-4df4-9ca6-8cf7933985d5">

The first part initalized the save states, they are not immediatley important. Afterwards we initalize the actual grid. With the nested for loop. At this point it is important to speak about the structure of the TileMap and our Grid Array. All 2-dimensional object are addressed in Godot in the following way:

<img width="297" alt="map" src="https://github.com/mango-gremlin/arch-enemies/assets/65815628/294b2e52-e265-48a5-8847-b516cdef38e6">

Essentially the top-left corner is (0, 0) and from there x and y increases as you go right and down respecitvelly. That means the bottom of what we are addressing has the high numbers. Our grid breaks down the screen in 10x10 squares since our window is (1152, 648) we have a (115, 65) grid, if we want the bottom right square we address (115, 65) not (115, 0) as it would be in the coordinate system conventionally used. This should explain what the nested for-loop does. It assign into the grid what each square represents, for that we use an ENUM:

<img width="290" alt="enum" src="https://github.com/mango-gremlin/arch-enemies/assets/65815628/89730146-9081-4d5d-813b-e93603603ced">

This enum lists all the type of square-tiles we intend to use. It is important to note, that the TileMap is not at all changed by this. This is only an internal representation of the Grid. Consequently we now have to actually fill our TileMap, which is empty, with the appropiate Tiles. For that we use the color_grid() function:

<img width="310" alt="ColorGrid" src="https://github.com/mango-gremlin/arch-enemies/assets/65815628/bd8e8420-6b5d-432b-a8c3-62e58a2711fc">

We iterrate over the grid and make sure that every square gets the appropiate tile. For that we use the set-cell function. This function is documented here: https://docs.godotengine.org/en/stable/classes/class_tilemap.html#class-tilemap-method-set-cell. In essence what we do is:

We set a layer, that is the 0
Then we deciede what square on that layer we want to change, that is the Vector2i(x, y)
Next we select which tile we want to use, for that we use that tiles ID
Finally for that tile we select which square we use.

These last two can prove difficult to handle, so let's look at a non-trivial example:

<img width="347" alt="Tile-Set" src="https://github.com/mango-gremlin/arch-enemies/assets/65815628/16bbe9fa-1a6b-407a-83c0-a18875732675">

This is tile set for the Deer. We can see that the deer exist in a 4x4 grid. It has the ID 10 in the Atlas, if we know want to select a square in the TileMap we write set_cell(0, Vector2i(x, y), 10, Vector2i(a, b)) where (a, b) is the Tile we want. The Tile set is also ordered like the Grid, meaning if you want the right antlers you will have to select (3, 0). 

Important is that we can later use Names to identify the Tiles, this is currently not implemented, but in the Atlas you can assign names and then select by them. Since the tiles will change in the futures this has not been implemented yet.

This should explain how we generate and the fill the grid.

## Dragging Animals
Dragging Animals is the hardest part. Godot has a build in drag-and-drop function that is somewhat tedious to work with, however it is what we have, so we will work with it. To get a basic intution I recommend the following video: 

https://www.youtube.com/watch?v=dZYlwmBCziM

It cannot replace trial-and-error but gives an intution. Still let's repeat the basics. We have three functions:

get_drag_data(): This, upon clicking the object, collects the all the relevant data
can_drop_data(): This check continously if the cursor is over a valid place to drop
drop_data(): This actually transfers the data into the object beneath

Finally it is important to note that drag-and-drop only works if all all the nodes are control nodes and all have the scrip attached. This leads to the following structure within the tree:

<img width="119" alt="drag" src="https://github.com/mango-gremlin/arch-enemies/assets/65815628/107dbdfd-c20b-4433-8f47-144288f5fc50">

We have a parent control node, which allows us to align the nodes beneath it. Then we have a large texture-less TRect, which allows us to drag across the entire screen. Then for each animal we have a seperate TRect, that actually displays the animals. All the TRects have the same script attached, this script allows for dragging across the screen. Within that script we implement the three functions above that allow drag-and-drop. Let's go through them one-by-one, first get_drag_data():

<img width="119" alt="drag" src="https://github.com/mango-gremlin/arch-enemies/assets/65815628/86805dc3-32f1-4faf-928f-d8788b445e80">

First we need to send a signal to get the current grid. This is send to the parent "Grid" which just transfers the current grid, which is then saved. Secondly we have to signal that we are currently dragging, this shows the forbidden and allowed zones, more on that later. Then we have to collect the data we have to store. We store two things, the texture of our TRect and it's Tooltip. We use the Tooltop to identify which animal we have. Because this identifier is a String we have to be careful in defining it precisly. With the texture and the animal information we can create the Preview. The Preview is the image displayed while dragging. That's about it for the get_drag_data. There is currently not much we need to know, but we can expand this in the future if the need arises.

Now we need to define the drop_data() function:

<img width="227" alt="can drag" src="https://github.com/mango-gremlin/arch-enemies/assets/65815628/72422a13-042b-4b38-840a-1a465d29f679">

Here we use the data to identify what animal we have. Then, using the current mouse position, we have to translate into the grid cell it is, we call the appropiate function that checks whether that cell is a legal target for the draging. This is done with another function, let's examine the complexest one:

<img width="363" alt="is allowed" src="https://github.com/mango-gremlin/arch-enemies/assets/65815628/b5f0af74-1a84-4680-b796-f02e98403055">

It is a bit difficult to understand what is happening here if one is not used to the grid. In essence we start from the bottom corner of the tile-map of the Deer and check each square to see if it empty (i.e. AIR). Additionally the square the mouse is one, which is the bottom left corner, must be ALLOWED. Because the Deer is not a full 4x4 grid we also have to define squares which are allowed to be filled within the grid, for that we use the is_allowed array. If any grid cell we are about it not empty or the if the grid cell we are on is not ALLOWED, we return false. The functions for spider and snake are similar, but a bit simpler, because they do not have vacant cells in their sprite.

Once we hower the cursor over a legal cell we can drop the animal, this is the drop data function:

<img width="295" alt="drop data" src="https://github.com/mango-gremlin/arch-enemies/assets/65815628/e985d0e1-c4b1-4223-92dd-072add09c323">

As you can see this function doesn't actually do much. Which is the point. Most of the work happens on the grid, so we only signal it to do that work with the given mouse position converted to grid cell. Even the is_allowed could happen on the grid, but to save on signals we are doing that locally. 
The actual work happens on the grid as follows, this time we will look at the Snake:

<img width="454" alt="Update Snake" src="https://github.com/mango-gremlin/arch-enemies/assets/65815628/5d6e6a26-ee7a-4308-8b52-454f6d5901fd">

Because each animal creates new ALLOWED zones (and in the case of the snake new FORBIDDEN zones) we have to first define how they are positioned in relation to the sprite. Then we simply update the grid. First the zones with the Snake, here we also need to set cells, because later we cannot tell animals appart, then we define the ALLOWED and FORBIDDEN zones, which do not get a cell change. 

And with that we can drag animals into cells. Currently there is no limit to how often we can drag. This is however fairly easy to implement with an additional condition at the beginning.

## Hide and Un-Hide ALLOWED and FORBIDDEN Zones
We only want to display FORBIDDEN and HIDDEN zones during the dragging. This is actually fairly simple. As you might have noticed we send a signal whenever we are dragging and also when we stop dragging. This signal is then recieved by function in the Grid. This looks as follows for the hidding:

<img width="391" alt="Hide" src="https://github.com/mango-gremlin/arch-enemies/assets/65815628/2c71be28-8b1a-451c-ad83-69271d3c8e4f">

Which at this point is just a repeat of the coloring. It works identically. The same is true for the unhidding:

<img width="284" alt="unhide" src="https://github.com/mango-gremlin/arch-enemies/assets/65815628/7ab961e2-f259-4c44-b1da-d7a523fd25e3">

There is one minor bug with this implementation, that being that drags that are stopped without a legal drop-zone, cause the display to not return. This can be fixed, but is somewhat tedious because the drag-and-drop functions are not easy to use. With that we have the dragging and droping fully defined.

## Reset and Go Back
Finally we would like to reset all animals or return to a previous layout. This is essentially done with save states. I honestly believe that this will be subject to change so I will not explain it in great detail. In essence we safe the starting grid, then whenever we change the grid we safe the previous version in a list of safe state and track in which state we are. Because having an infinite amount of save states would be a problem, both
in impementation and because of memory, we are limited to 10 save states. Here is the reset:

<img width="170" alt="Reset" src="https://github.com/mango-gremlin/arch-enemies/assets/65815628/28e65f0f-839b-4178-b43d-c89c6e22d875">

When we want to reset we simply empty the list of safe states and then return to the saved start grid. Going back one step is much harder and done as following:

<img width="288" alt="last state" src="https://github.com/mango-gremlin/arch-enemies/assets/65815628/01f75c56-80d9-4531-a360-0fa60590d41c">

When we want to get the previous state we simply call it from the list of saved states, importantly we have some fail safes here to avoid wrong calls. These both work fine, but currently if one has returned to the maximum amount of previous states it can go no further. This might not be optimal. It might be worth trying to see if more save states slow down the game to much.

## Player
Currently the player is not implemented, but this is not hard and should work the same as on a soft grid.

## Rotation and Mirror
This is also easy to implement. In essence you would just have to add to data in what rotation mode you are and then apply the appopiate check in is_allowed and update_grid.

## Swap between Grid and Jump
Essentially this would work the same as in a soft grid.