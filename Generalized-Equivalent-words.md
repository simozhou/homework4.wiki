## Problem:
Find an algorithm which solves a generalization of the Equivalent Words problem when insertions, deletions, and substitutions are allowed (rather than only substitutions).
Transform one English word v into another word w by going through a series of intermediate English words, where each word in the sequence differs from the next by only one modification (1 character).
## The theory behind:
The goal in finding the right theoretical tools to support this problem is to find a mathematical structure which relates pairs of elements within a set.
### Graphs:
they're the proper structure if we need to correlate words in pairs within our dictionary! In general a graph has two main elements: *V*, a set of words and *F(v)*, a function that has an element of V as input and returns a subset of V. A graph has very interesting properties which can be exploited both by mathematics and computer science, and among the ones which best fit our need there are **graph searches**. To search on a graph means to selectively pick and move towards the nodes by the means of a given parameter. Many are the algorithmic strategies adopted to search and query a graph, and, of course, we picked the one who seemed to be the best fit our needs. 
### Graph search - A* algorithm:
A* is an informed search algorithm, or a best-first search, meaning that it solves problems by searching among all possible paths to the solution (goal) for the one that incurs the smallest cost (least distance travelled, shortest time, etc.), and among these paths it first considers the ones that appear to lead most quickly to the solution. It is formulated in terms of weighted graphs: starting from a specific node of a graph, it constructs a tree of paths starting from that node, expanding paths one step at a time, until one of its paths ends at the predetermined goal node.

At each iteration of its main loop, A* needs to determine which of its partial paths to expand into one or more longer paths. It does so based on an estimate of the cost (total weight) still to go to the goal node. Specifically, A* selects the path that minimizes

*f(n)=g(n)+h(n)*

where n is the last node on the path, g(n) is the cost of the path from the start node to n, and h(n) is a heuristic that estimates the cost of the cheapest path from n to the goal. The heuristic is problem-specific. For the algorithm to find the actual shortest path, the heuristic function must be admissible, meaning that it never overestimates the actual cost to get to the nearest goal node.

A **heuristic**, for our purposes, can be considered an approximation of the distance between the present node and the target. It doesn't really give a **fool-proof** score, but something that works in most of the cases!

Again, the core of this algorithm is not in the search itself, but in the management of the **perturbation** rising from the approximation.  

## Algo design:
Another problem remains; the graph is not given as it is, it needs to be built starting from a list of 350k words. What's the best strategy to build this graph?
#### 1. Go naive:
Okay, what about calculating the edit distance between each word in the dictionary, and select exclusively the words which have an edit distance of score 1? **Seems like a very nice idea...but what about the time complexity of this approach?**

By making some simple calculations, and by considering as *n* the number of words and *|s|* as the average words length, we conclude that our algorithm has **θ((n(n-1)/2)*|s|)** time complexity. So, just to scare you a little bit we might say that the machine should make on average 61.075.000.000 calculations! THAT'S SOME SERIOUS NUMBER THOUGH. 
#### 2. Naive with a twist - Spark(ing) up the game with distributed computing!
When you have to move to a new home 🏡 , the things you take with you are *many*. It would take an insane amount of time to do this all by your own, that's why you call a bunch of friends to help you out! This is how distributed computing works. We found a [paper](https://github.com/simozhou/homework4/blob/master/misc/edit_distance.pdf) suggesting an interesting MapReduce approach to this problem. The main idea was to divide the work by associating keys representing pairs of words (for example : all words starting with 'ma' and 'lu' were inside a single set), and each calculator would have a distinct set which would dinamically collect all edit comparisons and stores them for successive uses within this restricted collection.

We used [Databricks](https://databricks.com/) and [Apache Spark](https://spark.apache.org/) to implement this strategy.

This approach was super nice, drastically reducing the actual time spent on comparing all the words. But there's a *no-no*. The ones who wrote the paper were assuming that you had to provide the machine with a list of pairs of words. And this had an inimmaginable big computational cost. So this idea was quickly trashed too. 🗑 

A completely new approach was needed.
### Our time is...running out! - a bucket full of words! 🍃 
Swarming around the internet, we had an idea. Two words with edit distance scoring 1 have only one letter that differs. They both share a "common ancestor" or a "common generator" (whatever floats your boat, man!) which is a pseudo-word having that "specificity factor letter" substituted by a placeholder; every letter can be good in it, as long as the word generated is within the dictionary.

Those generators could be seen as labels for our **buckets**: by creating the generators of each word in the dictionary (respectively, n*(2|s|+1) n=# words in the dict, |s|= avg words length) we check if there is already a bucket with that label: if so, the word is added to the pre-existing bucket(s). Otherwise, a new labeled bucket is created, ready to accept new words inside. 

After this work of association and separation, the biggest part is done, we simply have to feed combinations of (bucket taken 2) of each bucket to the graph, so that he can generate all the edges and so on.

#### The best part of it? Keeping it ready for when you need it!
**Pickling** in python is the act of *serializing* an object into a binary file, so the next time that you `load` it into a script, it will be ready as a python object, without any data manipulation required. 

The time spent to build our graph is roughly 15 seconds - let's be honest, not really a long time for 350k words to compare and connect - but it's quite much for when you're waiting for your script to run 🤓.  By pickling the graph, the time spent is a matter of *fractions of seconds*. **Much better, uh?**