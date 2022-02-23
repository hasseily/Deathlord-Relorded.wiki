There are a couple of very frustrating UI issues in Deathlord in regards to managing food and gold.

# Food
Each character can only carry up to 100 food. So if you want to fill up food for the party, you have to send each character to the food merchant in turn to fill up and it is quite tedious. In Relorded, there are 2 special hooks to handle food.

## `PC_BUY_FOOD`
This program counter hook triggers right before the game prints the "how much" string after asking to (B)UY food. This hook distributes the food of the buyer to the other members of the party, so that the buyer is able to buy as much food as possible, up to the max of 100. Hence at most you'll buy 6 times food in a row for the same character.

## `PC_CHAR_INC_FOOD`
This hook triggers as any character gets their food quantity increased via purchasing. The new code replaces the old code by redistributing automatically all the food across party members. This hook makes sure that you don't have to manually reshuffle food around to make everyone happy.

# Gold
Max gold per character is 10,000. Which makes for a lot more code to check for limits, as opposed to the usual 255 or 65,535 natural 8- or 16-bit limits. Gold management goes beyond the tediousness of food, in that you constantly acquire gold from battles, and will use quite a bit of gold to buy stuff. Furthermore, while the game stops you from buying too much food, with gold there's no such thing. If your active character (the leader) is maxed out on gold at 10,000, you will **lose every single coin** that's ever given to the leader, whether from battle spoils or through transfers.
In Relorded there are 2 important PC hooks for new features:

## `PC_POOL_GOLD_BEGIN` and `PC_POOL_GOLD_END`
This hook completely replaces the gold pooling command `$`. I very rarely replace original Deathlord code but this one had to be done. The original gold pooling is a naïve implementation that literally throws away any gold you have above 10,000 _for the whole party_. The original gold pool command `$` should never have been implemented that way. I consider it a bug.
This hook does gold pooling correctly: it fills as much as possible the person's wallet, and sends any overage to the other party members in equal amounts (up to the remainder which is also handled). Then it jumps straight to the end of the routine at `PC_POOL_GOLD_END`.

## `PC_BATTLE_GIVE_GOLD_BEGIN`
This hook triggers at the end of the battle when you gain gold, before the gold is given to the leader. We check that the leader can take the gold. If not, we redistribute enough of the leader's gold to the others in order for the leader to acquire correctly the battle gold.

# Technical Data
This comes straight from @a2_qkumba who very kindly analyzed the merchant assembly routines.

```
$5FB0 looks like it determines what's available for purchase.  I think that it returns in X the index of the specific "buy" routine ("how many?" as opposed to "how much?").
$F317 takes that index and calls the routine.
$F351 takes the value in $89 (shop type, maybe?) and uses it to call the routine that deals with purchasing. 
$F3F6 is "purchase food".
$F382 is for torches, lock picks, holy symbols
$F6AA is to tanto, nunchaku, sling, etc.
$F440 is ship
$F46C is deparalyze, detoxify, etc.
$F55D is training
```

