## Problem:
Find a path between two words having the same length modifying just a letter for each step. Every step to be legal must be an intermediate word having same length of the starting one and being inside a given dictionary. 
> **Example**: `head -> tead -> teal -> taal -> tail`

Main goal: write an algorithm taking two words (v,z) as an input and returning a legal path from v to z.
***
 ## The theory behind:
The theory behind this algorithm is exactly equal to the [Equivalent Words](https://github.com/simozhou/homework4/wiki/Generalized-Equivalent-words) engine. In both cases we exploit  properties of graphs which let us store and query our data very efficiently. The time expensive part of this algorithm is the actual storage of all the words in their respective buckets (if you don't undestand what I'm saying check out [this](https://github.com/simozhou/homework4/wiki/Generalized-Equivalent-words#our-time-isrunning-out---a-bucket-full-of-words-)) which has a worst case of **O((2s+1)n)** where **n** is the number of words in the dictionary and s is the average length of the words in the dictionary. 

This is actually the best solution we were able to find to optimize the buiding of dictionary *graph*.

Going back to our specific problem, the Simple game has a specific constraint: **all** our legal moves have a specific set length. To dodge the problem this constraint might create, we make use of the brilliant properties of graphs; *SUBGRAPHS* 🎉 . A subgraph of a graph G is another graph formed from a subset of the vertices and edges of G. The vertex subset must include all endpoints of the edge subset, but may also include additional vertices. A spanning subgraph is one that includes all vertices of the graph; an induced subgraph is one that includes all the edges whose endpoints belong to the vertex subset. [Source: Wikipedia].

## Algorithm structure:
Having found such similarities between the two algorithms (simple and general Eq. Words), we can't help but writing a single comprehensive algorithm; the main difference is that, when playing simple, the graph to query is reduced to a subgraph of words of the same length. 