# Lab Report — Chapter 8: Balanced Trees

*Complete both sections and commit this file with your code.*

## Test Results

*Paste your output — both tree heights, comparison counts, and the AVL result.*
```
True
3
=== PART 2: Same values, different insertion order ===
Tree A height: 4
Tree B height: 12
Tree A in-order: [10, 20, 25, 30, 35, 40, 45, 50, 60, 65, 70, 80]
Tree B in-order: [10, 20, 25, 30, 35, 40, 45, 50, 60, 65, 70, 80]
Tree A search comparisons for largest value: 3
Tree B search comparisons for largest value: 12
=== PART 3: AVL rotations fix the shape ===
AVL tree height after sorted insertion: 4
=== REFLECTION ===
See comments above for the reflection table.
```
## Reflection Questions

1. **Explain a binary search tree to someone who has never programmed.**
   - *A "guess higher / guess lower" game works. Say what a node corresponds to.*
   A binary search tree is kind of like playing a guessing game where someone tells you to guess higher or lower. Each node holds a number, and smaller numbers go to the left while larger numbers go to the right. This makes it easier to find what you're looking for.

2. **A tree built from sorted input performs no better than a plain list. Explain why, using your own two trees.**
When numbers are inserted in sorted order, they all end up going to the right, making the tree look like a linked list. My Tree A had a height of 4 and only needed 3 comparisons, while Tree B had a height of 12 and needed 12 comparisons. This shows that the shape of the tree affects how quickly it can find something.

3. **Chapter 8 says balanced trees are used for database indexes. Based on what you built, why is a tree a good fit for that job?**
Balanced trees are good for databases because they make searching and adding new information faster. Instead of checking everything one by one, the tree helps narrow down where to look. My AVL tree stayed at a height of 4 instead of 12, showing how balancing can make searching more efficient.
