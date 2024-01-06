# | Overworld | 

## | Creating Elements in World | 
The following section denotes a description on how to add new elements in our overworld. Those are primarily: 
- Bridges 
Item interaction s 
npcs 
and general decoration for the overworld itself. 

### | Bridge Elements | 

**How this works**:
You create an **instance of the bridge-connection**
- **set** the starting_id = (the island this starts from)
- **set** the destination_id = (the island this ends at) 

You have to set the according amount of **bridge elements** to connect the two island **visually**.
To block the actual path ( movement wise) you have to **adjust the size of the collision-shape that ought to roughly cover the bridge itself

**As of now its still complicated or not a simple drag and drop system, however one could potentially implement it soon.** 
**ISSUES** with that: 

- linking two bridge-parts to contain the same child parts 
	- **can be solved** by creating new node which contains those (( and links them accordingly))!
- implementing a bridge connection requires one to 
	- set two individual bridge-elements  ( and set their ids to be the same)
	- adding a child-node which contains the collision ( which also ought to be shaped!)
	- updating the amount of bridge-parts and positioning them correctly to connect the island 

#TODO ought to be improved




## | Implementation | 
We ought to define / document and explain the usage for our provided interfaces within the project. 
With that addition it is possible for the devs to understand and interact with other parts of our code accordingly while _hopefully_ reducing the time to understand or even look at the implementation itself. 


**Below** the different interfaces are defined and explain which information they provide: 

### | Interaction with POI | 

It is desired to have interactions within the world that are easy to place, modify and populate with data. 
Hence we created a structure where a general "interaction Area" is introduced of which each possible Interaction ( Bridge, NPC, Item ...) is placed on top. 

This means we have the following structure: 
```
interactionspot <--- bridge interaction =
^ ^
|-|-- item interaction
  |--- npc interaction 
```

Whenever an entity is now interacting with one of the **interactionareas** they ought to use `active_interaction.interact_with_area()`
This request is then forwarded to `interactionspot` where according to the attached type (the parent inheriting this interaction spot) this function will query the corresponding data from its parent and return an **instance of InteractionValue**: 
This object is denoted by the following structure: 

    InteractionType --> used to handle querying data from this object
    Dictionary Of Values: --> differs with every interaction type and thus depends on this information
        "key" : value, 
        ... 
        

**Important !**: 
Because the data within the dictionary differs based on the retrieved InteractionType it could be difficult to **reason about its content** in some scenarios. 
It requires the implementing side to **pattern match** against the InteractionType to reduce wrong key-queries. 

Below the different interfaces and what those will return upon interaction are listed: 

#### |  Interaction | 

#### | Item Interaction | 

    InteractionType.ITEM --> to handle interaction accordingly
    Dictionary Of Values:
        "item" maps to --> Item.ItemType --> 
            if the item was received ( condition met ) retrieves one of the possible items 
            else returning Item.ItemType.NONE --> to signal no item was obtained 
        "text" maps to --> String containing information about item ( can be shown in dialogue box )

#### | Bridge Interaction | 

Object of InteractionValue containing:

    InteractionType.BRIDGE --> to handle interaction accordingly
    Dictionary Of Values:
        "bridge_edge" maps to --> Object of BridgeEdge to represent the bridge in graph
        "text" maps to --> String containing information about level ( like s small description )
        "issolved" --> Boolean denoting whether bridge-level was solved already or not

With those information the player could then continue to interact with this area, as in entering the level or not.

#### | NPC Interaction | 


Object of InteractionValue containing:

    InteractionType.NPC --> to handle interaction accordingly
    Dictionary Of Values:
        "npc_id" maps to --> denotes the npc interacted with **required by dialogue_system** 
        "reward" maps to --> Object of either AnimalType or ItemType (depending on the set reward-type for this npc) 
            if reward was not met yet ( no quest available **or** quest not done yet ) return: 
            -> ItemType.NONE --> signaling nothing obtained 
            -> else if quest_solved: AnimalType / ItemType 

---

## Tutorial Level (OLD)
**This is old, see Story**

**Goal: Introduce the Player to the mechanics and story**

We start of right after the flood caused by a heavy storm. The protagonist is a fox. He is hanging onto the antlers of a stag along with some other animals. The flood drags them onto a boulder, not yet dislodged by the flood, with a small island nearby. The animals discuss and move aside their differences to build a bridge to nearby Island. At this point character motivation should be briefly established, at minimum the fox requires a motivation driving him (and hopefully the player) forward. We are in the first bridge level:

![First Level](https://github.com/mango-gremlin/arch-enemies/assets/65815628/c5c7ef8d-4a59-4833-84b8-5ed7009ba0da)

The level is the first introduction to bridge building. There is only a simple static hazards that, in this case, forces the player to stay low in the beginning before building high. Given the stag as the initial animal this makes the player not take the most obvious path of going high first. Because of the sudden verticality at the end the player should ideally need to rotate one of the animals. After the this the player should be familiar with **Basic Hazards**, **Rotation** and **Trial and Error** as a mechanic. We should eschew tutorial messages, our game is not complicated and it is additional overhead.

With the bridge the small group arrives on a small Island. There are other animals here that have fled. The Island has the following layout:

![First Island](https://github.com/mango-gremlin/arch-enemies/assets/65815628/eb98b902-91f0-4fd5-9b34-c4338e2a2171)

Upon arrival on the Island Animals are spotted at B. They are first and foremost hungry and need food, with the current group Fox & Friends need more animals to advance to further islands. Thus they turn to A, a large and old Tree, at the top some polypore mushrooms grow from the tree, they need to retrieve them. This introduces the second level:

![Second Level](https://github.com/mango-gremlin/arch-enemies/assets/65815628/863ccd2d-14e9-49d4-8b10-8b4514502753)

In this level there is no hazard the challenge is vertical bridge building. At this point rotation will become a necessity. There is also a bonus item which requires precise bridge building and jumping. The bonus item here should not be food but something else. With the end of the level the fox has gathered the mushrooms. With this level the player has learned about **Bonus Items**, **Vertical Levels** and **Precise Jumps/Building**. 

With the food acquired the animals can be calmed and some join. But not all animals can be satisfied with the given food. This introduces a core mechanic: Animals prefer specific food but not all animals can eat everything. Fungi are pretty generic so they can feed many animals, but not all equally. The player will have to choose which of the options for recruitment best suit them. The player has now learned that **Food recruits animals**, **Different Animals want different food**, **The Core Loop**. Even with the animals recruited the bridge 4 or 3 cannot be made. The Fox must therefore choose Bridge 2 to the next small Island in hopes for more item or animals.

At this point the core gameplay loop is established Levels 2-4 allow, with 4 being the most major one, allow the introduction of additional game player element like **Dynamic Hazards**, **Multilayer Levels**, **Restrictions on the Animals used**, **Use of Items in Bridge building**, **Animals with Dynamic abilities** etc. Depending on what has been implemented.

Further additional social mechanics can be implemented in the next recruitment. Some Animal might require **Persuasion** which might be bridge game of its own were the food/items are used to build a verbal bridge, which are consumed after the level is done. Some Animals cannot be in the "Party" at the same time **Limiting Animal Selection**, for example cat and mice, because they might eat on another. This are far from implementation and are thus purely speculation.

Lastly after all the animal are united, i.e. after Level 3, the animals should go North. But they have the option of going South for an optional island. This introduces the concept of **Optional Content** into the game. Bridge 5 should be very challenging for the given selection, but not impossible so that the player fully grasps this concepts, consequently the rewards should be something highly useful.

## Gameplay Loop
* Navigate the island, and resolve encounters: bridge puzzles, NPCs with dialogue, item exchange
* Resolving encounters nets you resources, which you can use to unlock more animals
* Final stage of each island is larger puzzle, at which you build a bridge to the next island