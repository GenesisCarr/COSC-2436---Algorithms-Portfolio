# Lab Report — Chapter 10: Greedy Algorithms

*Complete both sections and commit this file with your code.*

## Test Results

*Paste your scheduling result, both knapsack answers side by side, your set cover, and your subset counts.*
```
Part 1: Scheduled classes
[('Art', 9.0, 10.0), ('Math', 10.0, 11.0), ('Music', 11.0, 12.0)]

Part 2: Greedy knapsack
Items: [('stereo', 3000, 4)]
Total value: 3000

Part 2: Brute-force knapsack
Items: [('laptop', 2000, 3), ('guitar', 1500, 1)]
Total value: 3500

Gap between brute force and greedy: 500

Part 3: Stations chosen, in order
['kone', 'ktwo', 'kthree', 'kfive']

Part 3: Subset counts
5 stations: 32
20 stations: 1048576
100 stations: 1267650600228229401496703205376
```
## Reflection Questions

1. **Explain the greedy strategy to someone who has never programmed.**
   - *Packing a suitcase, or filling a schedule, both work.*
   A greedy strategy is when you make the best choice available at that moment without worrying about future choices. For example, when scheduling classes, you pick the class that ends the earliest so you have more time for other classes.

2. **Greedy was perfect for scheduling and wrong for the knapsack. What changed about the problem?**
   Scheduling worked because choosing the class that ends earliest leaves more room for other classes. The knapsack problem was different because choosing the most valuable item first didn't give the best total value. Greedy picked the stereo worth $3,000, but the laptop and guitar together were worth $3,500 and still fit in the bag.

3. **You already wrote a greedy algorithm in an earlier lab — building the Huffman tree in Chapter 7 repeatedly merges the two lowest-frequency nodes. Is that one exactly optimal, or an approximation?**
The Huffman tree algorithm is exactly optimal, not an approximation. It repeatedly combines the two lowest-frequency nodes to build a tree that produces the shortest possible total encoded length.
