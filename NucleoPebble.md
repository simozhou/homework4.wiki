## How to play this game
The game has some problems running with the IDLE, the best gaming experience is on the **command line**.
- Open your terminal/command/whatever and type:

`python nucleopebble.py`
- Enjoy!

## Game explanation:
Two players play the following game with a nucleotide sequence of length n = nA + nT + nC + nG, where nA, nT, nC and nG are the number of A,T,C and G in the sequence. At every turn a player may delete either one or two nucleotides from the sequence. The player who is left with a uni-nucleotide sequence of an arbitrary length (i.e., the sequence containing only one of 4 possible nucleotides) loses.

## The problem (#bigdeal):
The #bigdeal of this challenge is, rather than a mechanical/technical programming problem, a theoretical brain teaser: *to find a winning strategy for this game*. Once this problem is solved, all is left is teaching thee machine how to always win.

The solution is working for any nA, nT, nC, nG, and it's based on the [octal games](https://en.wikipedia.org/wiki/Octal_game) theory. Rather than the actual solution, I believe what is worth mentioning in this wiki is the **process** of building up theories and see them crumble down every time, leaving space to new ones.

**Important caveat**: before diving into the process which lead us to the solution, we need to make some assumptions. When considering a game, any analisys is exerted provided that *both players play optimally*. In the actual game probably this condition won't hold (I'm sorry, but it's **you** who's not playing optimally 😅). 
 
### 1. Brute-forcing 
The first thing we did is of course *playing*! Hoping to find some patterns, we started playing, and playing... an enormous amount of games. At some point we reached to the conclusion that some games were **FATAL**. By fatal we mean that the current player has no control on the outcome of the game: whatever move he makes, the other player has a winning strategy. We inductively looked for all the possible fatal game states, but stopped at (4,4,4,4). At this point, we thought, "we have enough data to look for a pattern based on this specific property" (fools 🙈).

We tried probably any kind of summation or arithmetic operation possible with those 4 piles, but yet nothing was giving a valuable outcome. 

The only pattern we were able to find was in conditions of the kind (0,0,a,b) a fatal state is that of thee kind (a + b)%3 is 0, only when both a and b are big enough not have a trivial resolution (a,b in {1,2}). We strongly believed in this path, and we tried to pursue our research for other kind of positions. We encountered some very controversial examples that crushed our idea 💔. (0,1,2,2) was one of the mean ones.

> 北叟失马 - běi sǒu shī mǎ - To find blessing in disguise.

Sometimes, the path that seems the worst is the one that will take you home safe. But we would've found this by thee end of our journey.

### 2. Nims and nimbers



### 3. The solution
