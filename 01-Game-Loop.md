The Game Loop can be divided into 3 interlocking parts (1-3 from left to right).

1. Primary/core gameplay loop: Solving an individual Bridge Level
2. Secondary gameplay loop: doing the quests on one of the main islands
3. Tertiary/Overarching gameplay loop: exploring the different islands, gathering allies and advancing the story

![Gameloop1 drawio](https://github.com/mango-gremlin/arch-enemies/assets/104830903/757f8679-6918-410e-8462-253faca1fe2f)


# 1. Primary/Core Gameplay Loop
Completing a Bridge Level. You need to place animals in your party in a way that the fox can jump-and-run across and get to the other side.

1. Place animal
2. Test if you can platform across with the fox
3. If not, reset animal placement or place another animal
4. Eventually finish level by getting to the other side

In a later iteration you could also maybe pick up items here.

# 2. Secondary Gameplay Loop
When arriving on an island, your goal is to help the animals there so that they join you. The frogs will try to keep you from doing so by sowing discord among the other animals. 

1. Speak to NPC (Animal) and receive a quest, some problem to be solved
2. solve this problem by finding an item, talking to someone, or fulfilling another quest
3. Speak to the NPC again to complete the quest
4. The NPC will reward you either by joining you (animal reward) or giving you something you can use for another quest (item reward)

# 3. Tertiary/Overarching Gameplay Loop
This encompasses the goals of the entire game. The fox wants to gather allies to get to the beavers to help them, but also to reconcile the differences between the animals in the forest, as the frogs have tried to divide everyone. So the fox needs to literally and figuratively build bridges. The fox builds literal bridges to get across the forest and figurative bridges to reconcile the animals' differences.

1. Get to a new island and explore
2. gather items and solve the quests on the island by helping the animals there
3. gain new allies amongst the animals, reconcile their differences -> advance the story
4. with the new found allies, build a bridge to the next island