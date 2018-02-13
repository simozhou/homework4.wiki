## How to play this game
The game has some problems running with the IDLE, the best gaming experience is on the **command line**.
- make sure python is on your PATH
- Open your terminal/command/whatever
- enter the directory where your file `nucleopebble.py` is stored
- type: `python nucleoPebble.py`
- Enjoy!

## Game explanation:
Two players play the following game with a nucleotide sequence of length n = nA + nT + nC + nG, where nA, nT, nC and nG are the number of A,T,C and G in the sequence. At every turn a player may delete either one or two nucleotides from the sequence. The player who is left with a uni-nucleotide sequence of an arbitrary length (i.e., the sequence containing only one of 4 possible nucleotides) loses.

## The problem (#bigdeal):
The #bigdeal of this challenge is, rather than a mechanical/technical programming problem, a theoretical brain teaser: *to find a winning strategy for this game*. Once this problem is solved, all is left is teaching the machine how to always win.

The solution is working for any nA, nT, nC, nG, and it's based on the [octal games](https://en.wikipedia.org/wiki/Octal_game) theory. Rather than the actual solution, I believe what is worth mentioning in this wiki is the **process** of building up theories and see them crumble down every time, leaving space to new ones.

**Important caveat**: before diving into the process which lead us to the solution, we need to make some assumptions. When considering a game, any analysis is exerted provided that *both players play optimally*. In the actual game probably this condition won't hold (I'm sorry, but it's **you** who's not playing optimally 😅). 
 
### 1. Brute-forcing 
The first thing we did is of course *playing*! Hoping to find some patterns, we started playing, and playing... an enormous amount of games. At some point we reached to the conclusion that some games were **FATAL**. By fatal we mean that the current player has no control on the outcome of the game: whatever move he makes, the other player has a winning strategy. We inductively looked for all the possible fatal game states, but stopped at (4,4,4,4). At this point, we thought, "we have enough data to look for a pattern based on this specific property" (fools 🙈).

We tried probably any kind of summation or arithmetic operation possible with those 4 piles, but yet nothing was giving a valuable outcome. 

The only pattern we were able to find was in conditions of the kind (0,0,a,b) a fatal state is that of the kind (a + b)%3 is 0, only when both a and b are big enough not have a trivial resolution (a,b in {1,2}). We strongly believed in this path, and we tried to pursue our research for other kind of positions. We encountered some very controversial examples that crushed our idea 💔. (0,1,2,2) was one of the mean ones.

> 北叟失马 - běi sǒu shī mǎ - To find blessing in disguise.

Sometimes, the path that seems the worst is the one that will take you home safe. But we would've found this by the end of our journey.

### 2. Nims and nimbers
In that specific moment, we were a little upset about how every single hypothesis was turning into a backdoor for the starting point. We tried with Google, our old know-it-all friend. And what we found was [Nim](https://en.wikipedia.org/wiki/Nim); as we somewhat felt, someone was actually studying this kind of games before us. 

Nim gave us great insigths into game theory, a branch of mathematics studying games and their properties. In particular, we were hoping to find a strategy by applying the theorems of Nim on this game in particular. So we dived into the beautiful [Ferguson's combinatorial game theory lecture notes](https://www.math.ucla.edu/~tom/Game_Theory/comb.pdf), that guided us into the Sprague-Grundy Theorem and Nimbers. We tried to build up a theory on this, but it still was a failure. There was ALWAYS this little element of *perturbation* in our calculations.

At the same time, we were learning more and more about Nims, and we found out that our game was very close to a normal play single-heap subtraction game; we could've imagine out four heaps (A,T,C,G) as a single big heap. The ony element of perturbation in this was the artificial *ending condition*; cases of the kind (0,0,0,n) were losing. We noted a peculiarity: that (0,0,0) part of the ending condition was exactly the ending condition of a normal play Nim! A new road was open for us.

The idea was to take all the combinations of the heaps (4 take 3) and for each case calculate what was the winning move to make in order to leave three empty heaps. 

We eventually found out that it was not working, because this kind of calculations doesn't include the fact that, when the other player is moving in the heaps which is left out of the three, it is a *zero move*, which break up the game basically. Later other **bugs** were found in this approach.


### 3. The solution
> Ei fu. Siccome immobile, / dato il mortal sospiro, / stette la spoglia immemore / Orba di tanto spiro, [...] - A. Manzoni, *Il cinque maggio*

We were out of ideas. So we asked someone else. Forums about mathematics are always full of brilliant people, beautiful brains which let others get a taste of their knowledge and understanding of world. They're just mathematicians, and they live their community in a surprisingly deep way. 

So we asked them.

For roughly two weeks no one actually answered, not even for a question or a clarification. Then something happened!

He found a solution. Link [here](https://math.stackexchange.com/questions/2589081/index-k-nim-variant-is-it-still-a-nim) (it's also in our [Sources](https://github.com/simozhou/homework4/wiki/Sources) page).

#### 3.1 The brief explanation (okay, the proof is totally a TLDR) 🦆
Guess what? The winning theory was our first idea; sum(heaps)%3 is 0 ---> *FATAL*. 

Crazy uh? So why we didn't get there at day 1? Because there are some **perturbations** in this analysis. Before some specific heap sizes the rules are kinda fuzzy, and the theory stabilizes only when there are at least two heaps with size 5. So what he's been doing is finding the element of perturbation in this small-sizes set and isolate them. 

By doing so, the algorithm to be written is as easy as it gets.

