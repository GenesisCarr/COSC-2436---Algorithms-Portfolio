# Lab Report — Chapter 2: Selection Sort

*Complete both sections and commit this file with your code.*

## Test Results

*Paste your sorted lists and your ranked artist output.*
```
3
0
0
[2, 3, 5, 6, 10]
[]
[1, 4, 4]
[9, 1, 5]
['Radiohead', 'Kishore Kumar', 'Wilco', 'Neutral Milk Hotel', 'Beck', 'The Strokes', 'The Black Keys']
```
## Reflection Questions

1. **Explain selection sort to someone who has never programmed.**
   - *Sorting a hand of cards, or picking players for a team, both work.*
   Selection sort is like sorting a hand of cards. You look through all the cards, find the smallest one, and move it to the front. Then you look through the cards that are left, find the next smallest one, and put it next. You keep repeating this until all the cards are in order. My code does the same thing by finding the smallest value, removing it from the copied list, and adding it to the sorted list.

2. **Your list gets twice as long. Does selection sort do twice the work, or more?**
   - *Answer from what your code does — how many passes, and how much each pass looks at.*
   It does more than twice the work. Selection sort makes one pass for every item in the list. During each pass, it also looks through the remaining items to find the smallest one. If the list gets twice as long, there are twice as many passes and each pass may have about twice as many items to check. This makes the amount of work grow much faster than just doubling.

3. **Chapter 2 says arrays are used more often than linked lists in practice. Based on what you built, why would that be?**
Arrays make it easy to access an item using its index. In my code, I used indexes to find and keep track of the smallest value, and I could directly access values like arr[i]. This makes arrays convenient for searching through and working with data. Linked lists would require moving through the nodes one at a time to reach a certain position.
