Check out the monster data in MonsterList.xlsx in the Assets folder. It's an updated version of Andrew Schultz's excellent work on GameFAQs. Here are all the monsters in the game (original Apple 2 art), located at 0xC000:

![Monster Tileset](https://github.com/hasseily/Deathlord-Relorded/raw/main/Deathlord-Relorded/Assets/Tileset_Monsters.png)

The main monster attribute list starts at 0xD000. Each entry is variable length, because the names are variable length. It ends with the name, and the last char has as usual for Deathlord strings its high bit set. When in battle, you can find a pointer to the start of the attribute list of the monster you're fighting in 0xA4 (low byte) and 0xA5 (high byte).

## HP
Initial monster HP is random. It uses the 3rd byte in the array. The game calculates initial HP for every monster by summing up a random number between 1 and 7, the number of times of the HP byte. In a way, roll "HP Byte" times a 7-sided die.

## THAC0
Monsters have a THAC0 field as the 2nd byte in the array, which is used for calculating the hit chance of a monster against the party.
The THAC0 calculation is `MAX(10, 30 - (AC -THAC0 +1)*5)`, multiplied by 2.5 compared with random (0-255). See the [Random Checks page](https://github.com/hasseily/Deathlord-Relorded/wiki/Logic-for-random-checks) for more info on how the game does this random check.

From the calculation above, the hit rate is minimum 10%, and increases as the monster THAC0 increases, and decreases as the AC of the player char increases. As most enemies in the first continent have THAC0 6 max, there's no point early on in getting AC less than 1. You've reached the minimum of 10% hit chance.

Note that internally, the AC starts at 0 and goes up. The game displays it as starting at 10 and going down, like in D&D.

## Battle Structure
Take a look inside [CPU.h](https://github.com/hasseily/Deathlord-Relorded/blob/main/Deathlord-Relorded/Emulator/CPU.h) for a number of monster-related memory areas for the game.

Of interest are `MEM_ENEMY_COUNT` which tells you how many enemies remain to fight, and `MEM_ENEMY_HP_START` which is the static array of 32 bytes of health, one byte per potential enemy. The way it works is that when you kill an enemy, the array shifts down. The array is always full up to `MEM_ENEMY_COUNT`, and you never have more than 32 enemies. The game tracks the HP of all of them via this array.

The game does not seem to track magic points for enemies.

### Monster state
`MEM_ENEMY_DISABLED_START` is the starting point of an array that tracks the disabled state of all the monsters in the current battle. The array contains either `0` for active, or a number that shows how many more turns the monster should be disabled for. There is no option to stack disabling spells on a monster: when a monster is in a disabled state it will not be affected by any new disabling spell (sleep, paralyze...). And neither will the disabled turn count increase. You have to wait for the monster to be active again for it to be the target of a new disabling spell.

## Monster IDs and map generation
Another complicated thing is to know which monster we're fighting. There's a main monster list at physical memory 0xC000 (remapped to 0xD000 later). This list is 128 sprites long, each sprite being 16 rows of 2 bytes, for a total of 32 bytes per sprites and 4,096 bytes (0x1000) for the whole list.

Sprite 1 is at 0xC000, sprite 2 is at 0xC020, and so on until 0xCFFF. There are hence 128 unique monster tiles and Ids. This includes the party sprites and NPCs, but it's really big for such a game. The sprite PNGs are in the Assets folder as well. Note that every single sprite is unique. There's no repurposing of sprites or recoloring. Even the snakes are all different. Love this about the game.

So now we have a full sprite list at 0xC000. But when the game loads a map, it loads with it the tileset for the map at 0x4000. The way the tileset is generated is in 2 steps:
* first, it decides to use either the dungeon or overland tileset, by swapping between 0x4000 and 0xDD00. Those are 64 tiles.
* second, it appends a unique set of 16 possible monsters for this map at 0x4800, loading them from the master sprite list. It tracks those monster IDs in 0x8EF.

Then once the game has a full tileset for the loaded map, and the related list of monster IDs, it will over time instance monsters in the map. The monster instancing happens in the 0x800 range, as seen in `AutoMap.h`. Here's the relevant info:
```
// Everything the game uses to track monsters on the map
// The map at _START_MEM has monster IDs as tiles
// Below is the info needed to swap back the original tile IDs as the monsters move
// Overland and towns use a system with 32 max monsters.
// Dungeons and towers use a totally different system, with 16 max monsters per level,
// and 4 levels per map. So that's an array of 64 monsters.
constexpr UINT8  OVERLAND_ARRAY_MONSTER_SIZE = 32;		// Max # of tracked monsters in the level
constexpr UINT16 OVERLAND_ARRAY_MONSTER_POSITION_X = 0x800;	// Empty slot when FF
constexpr UINT16 OVERLAND_ARRAY_MONSTER_POSITION_Y = 0x820;	// Empty slot when FF
constexpr UINT16 OVERLAND_ARRAY_MONSTER_ID = 0x840;
constexpr UINT16 OVERLAND_ARRAY_MONSTER_TILE_ID = 0x860;
constexpr UINT8  DUNGEON_ARRAY_MONSTER_SIZE = 64;		// Max 16 monsters per dungeon level, 4 levels per map
constexpr UINT16 DUNGEON_ARRAY_MONSTER_POSITION_X = 0x800;	// Empty slot when FF
constexpr UINT16 DUNGEON_ARRAY_MONSTER_POSITION_Y = 0x840;	// Empty slot when FF
constexpr UINT16 DUNGEON_ARRAY_MONSTER_ID = 0x8A0;
constexpr UINT16 DUNGEON_ARRAY_MONSTER_TILE_ID = 0xAC0;
```
We now have a master sprite list that acts as global monster IDs, a list of potential monsters in the map, and instanced monsters in the map.

Finally, when entering battle, the game puts the index of the instance monster that you're fighting in 0xFC23.

To recap, if you want to know exactly which monster is being battled, you have to do 3 steps:
* Load up the monster index from 0xFC23
* get the value at this index from the instanced monsters list
* get the value at that new index from the array of possible monsters in the map (tile list)

Now you have the global monster ID, that you can use to index into the global monster list.