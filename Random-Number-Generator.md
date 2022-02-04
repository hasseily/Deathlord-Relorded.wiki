The RNG routine is in `0x6780` during the "pre-game" (character generation, menu stuff...), and in `0x4AE0` during the game.

There is a table of 256 random numbers (for example, at `0x6500` during character generation) that the routine updates.

During character creation, the routine runs continuously while waiting for keyboard input. When coding the automatic re-roll system for attributes, I had to randomize every once in a while the table in order to "re-seed" the RNG. Otherwise we could get into an infinite loop of not getting the needed attributes because the numbers would roll over.