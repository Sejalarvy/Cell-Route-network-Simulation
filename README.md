# CellRoute — Mobile Network Call Simulation

A command-line simulation of a mobile network: phone towers, weighted links between them, and subscribers who register at a tower and can move between towers. You can route a call between two subscribers and see both the lowest-delay path (Dijkstra) and the fewest-hop path (BFS) between their towers.

## Why I built it this way

I wanted to actually implement the core data structures myself instead of just calling `std::unordered_map` or `std::priority_queue`. So everything here is hand-rolled from scratch in C++, with no STL containers in the core logic:

- **HashMap** — a phone-number-to-tower lookup, built with separate chaining (i.e. linked-list buckets) and a simple polynomial rolling hash.
- **Graph** — the network itself, an adjacency list built from hand-rolled linked lists, with towers as nodes and weighted undirected links as edges.
- **MinHeap** — an array-based binary min-heap, used as the priority queue for Dijkstra's algorithm.
- **Queue** — an array-based circular queue, used as the BFS frontier.

## What it actually does

Towers and links form a network. Subscribers register a phone number at a tower (and can move later). When you place a call, the simulator:

1. Looks up both subscribers' current towers via the HashMap.
2. Runs **Dijkstra's algorithm** (using the MinHeap as the priority queue) to find the lowest-total-delay path between the two towers.
3. Separately runs **BFS** (using the Queue) to find the fewest-hop path, ignoring link weights — useful to see how the "shortest" path can differ depending on whether you care about delay or hop count.

## Commands

```
ADD_TOWER <name>              add a tower (A, B, C... or a numeric id)
ADD_LINK <a> <b> <weight>     add a weighted link between two towers
REGISTER <number> <tower>     register a phone number at a tower
MOVE <number> <tower>         move a registered number to a different tower
CALL <caller> <receiver>      route a call: lowest-delay path (Dijkstra)
HOPS <caller> <receiver>      fewest-hop path between the same two (BFS)
QUIT
```

## Example

```
ADD_TOWER A
ADD_TOWER B
ADD_TOWER C
ADD_TOWER D
ADD_LINK A B 4
ADD_LINK B C 2
ADD_LINK A C 10
ADD_LINK C D 1
REGISTER 9876543210 A
REGISTER 9123456789 D
CALL 9876543210 9123456789
```
```
Connected. Total delay: 7
Path: A -> B -> C -> D
```

Even though A connects directly to C (delay 10), Dijkstra correctly finds that going A → B → C → D (4 + 2 + 1 = 7) is cheaper overall.

## Building it

```bash
g++ -std=c++17 -Wall -o cellroute main.cpp
./cellroute
```

Then type commands at the prompt (or pipe a file of commands into it).
