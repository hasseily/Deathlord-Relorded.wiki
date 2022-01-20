# Preamble

Deathlord uses a random number generator routine at 0x4AE0 that outputs a random 8-bit integer. It also has a routine I call "CMPRNG100" which takes as input a number between 0 and 100, and does a check against a random number. This routine needs to transform the 0-100 % into a 0-255 to compare against the RNG. The way it does it is by adding together a left shift and a right shift of the number, basically multiplying it by 2.5. So it turns into a 0-250 range to compare against 0-255. Close and good enough for the 6502 processor.

# Lockpicking

Lockpicking is always maxed at 97 before hitting the CMPRNG100 routine. So you'll get an effective lockpick max of around 95%.

### Non-thief classes:
`4 + MAX(0, (DEX - 12) * 3)`

### Thief class:
`If level 33 or above, set to 97`

Otherwise:

`(level*3) + MAX(0, (DEX - 12) * 3)`

A thief class is thief, assassin, ninja, monk.
If a pure thief, add 8 to the score.

# Smashing Doors

Simply adds STR and SIZ and sends that to the CMPRNG100 routine.

So a troll with 21 STR and 21 SIZ will have a score of 42 and about 40% chance to smash a door.