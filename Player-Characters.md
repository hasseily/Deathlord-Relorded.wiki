# Character Creation
## MIN/MAX
Upon creation, the game rolls random attributes between MIN and MAX that are race-specific. The current FAQs have errors in the ranges. Below is the correct data

```
constexpr UINT8 ARRAY_MIN_ATTRIBUTES_BY_RACE[(int)DeathlordRaces::Count][(int)DeathlordAttributes::Count]
{     // STR CON SIZ INT DEX CHA POW
	{  3,  3,  8,  3,  3,  3,  3 },	// Human
	{  3,  3,  3,  8,  8,  7,  8 },	// Elf
	{  3,  3,  5,  6,  6,  5,  5 },	// HalfElf
	{  8,  8,  3,  3,  3,  3,  3 },	// Dwarf
	{  5,  8,  3,  3,  6,  3,  3 },	// Gnome
	{  3,  3,  3,  3,  8,  3,  3 },	// DarkElf
	{ 11, 11, 13,  3,  3,  3,  3 },	// Orc
	{  8,  8, 11,  3,  3,  3,  3 }	// HalfOrc
};

constexpr UINT8 ARRAY_MAX_ATTRIBUTES_BY_RACE[(int)DeathlordRaces::Count][(int)DeathlordAttributes::Count]
{     // STR CON SIZ INT DEX CHA POW
	{ 18, 18, 18, 18, 18, 18, 18 },	// Human
	{ 13, 13, 12, 19, 19, 18, 19 },	// Elf
	{ 15, 15, 14, 18, 18, 18, 18 },	// HalfElf
	{ 19, 19,  8, 16, 16, 16, 16 },	// Dwarf
	{ 18, 18,  6, 17, 18, 16, 17 },	// Gnome
	{ 15, 16,  7, 14, 20, 14, 18 },	// DarkElf
	{ 21, 20, 21, 11, 13,  9, 12 },	// Orc
	{ 19, 19, 19, 13, 13, 11, 14 }	// HalfOrc
};
```
When you request `C` in the main menu, it loads these tables in memory, at addresses 0x70A0 and 0x70E0 respectively.

See the [logic for random checks page](https://github.com/hasseily/Deathlord-Relorded/wiki/Logic-for-random-checks) as well.

# Attributes
## Charisma
Charisma bonus is recalculated at map change only. It is also pretty much completely useless because it only seems to affect level up prices and possibly negotiations with monsters.

I haven't yet looked at monster negotiation, but level up prices drop by 1 gp per 2 points of CHA. That's totally useless, as the difference between CHA 3 and CHA 18 amounts to 240 gp in total by the time you reach level 30.