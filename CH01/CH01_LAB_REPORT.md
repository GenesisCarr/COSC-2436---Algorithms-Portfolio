# Lab Report — Chapter 1: Binary Search

*Complete both sections and commit this file with your code.*

## Test Results

*Paste your printed step counts and describe what your growth chart shows.*
```
9
10
9
2
128
7
8
256
8
9
1024
10
11
2048
11
12
10
10
3
100
100
6
1000
1000
9
10000
10000
13
100000
100000
16
1000000
1000000
19
10
11
```
The growth chart shows that linear search grows much faster than binary search. As the list gets bigger, linear search has to check many more items, while binary search only adds a few more steps. For example, at 1,000,000 items, linear search took 1,000,000 steps while binary search only took 19 steps. This happens because binary search removes about half of the remaining list with each guess.

## Reflection Questions

1. **Explain binary search to someone who has never programmed.**
   - Binary search is like looking for a name in a phone book. The phone book is the sorted list, and the name you are looking for is the item being searched for. You start around the middle instead of checking every name from the beginning. If the name comes before the middle, you search the first half. If it comes after, you search the second half. You keep doing this until you find the name.

2. **Doubling the list adds only one step to binary search. Why does that happen?**
   - Each guess cuts the remaining list about in half. When the list doubles, the first guess cuts the larger list in half, leaving about the same amount that was in the smaller list. That is why it only takes one more guess.

3. **Where does binary search show up in real software?**
   Binary search can be used when software needs to quickly find something in sorted data. For example, it can be used to search through sorted names, numbers, or records. It is faster than checking every item one at a time.
