# Lab Report — Chapter 9: Dijkstra's Algorithm

## Test Results

```text
=== Part 1: Book's Start/A/B/Finish graph ===
{'start': inf, 'a': 5, 'b': 2, 'finish': 6}
{'start': None, 'a': 'b', 'b': 'start', 'finish': 'a'}
['start', 'b', 'a', 'finish']

=== Part 2: Twin Peaks -> Golden Gate Bridge ===
BFS path (fewest hops):
['twin_peaks', 'a', 'b', 'golden_gate']
BFS hop count:
3
Dijkstra path (lowest cost):
['twin_peaks', 'c', 'd', 'e', 'golden_gate']
Dijkstra total cost:
12

=== Part 3: Negative-weight edge breaks Dijkstra ===
{'start': inf, 'a': 2, 'b': -8, 'finish': 6}
{'start': None, 'a': 'start', 'b': 'a', 'finish': 'b'}
['start', 'a', 'b', 'finish']
Dijkstra reported cost:
6
True cheapest cost: -3
```

## Reflection Questions

1. **Explain Dijkstra's algorithm to someone who has never programmed.**

   Dijkstra's algorithm is like using a GPS to find the fastest route to a destination. Instead of choosing the route with the fewest roads, it looks at how much time each road takes. It keeps track of the cheapest routes and updates them whenever it finds a better option.

2. **Why does the algorithm always pick the cheapest unprocessed node next, instead of going in order?**

   It picks the cheapest unprocessed node because it wants to find the lowest total cost. Going in order could cause it to process a more expensive route before finding a cheaper one. As long as the weights are not negative, the cheapest node can be finalized without needing to revisit it.

3. **Where does the "cost" on an edge come from in real routing software, and how does changing what you measure change the answer without changing the algorithm?**

   In real routing software, the cost can represent travel time, distance, tolls, or traffic delays. If we measure time, the algorithm finds the fastest route. If we measure distance, it finds the shortest route. The algorithm stays the same because the only thing changing is what the weights represent.
