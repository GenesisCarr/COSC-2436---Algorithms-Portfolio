# Lab Report — Chapter 4: Quicksort

*Complete both sections and commit this file with your code.*

## Test Results

*Paste your benchmark table — all six rows, including any `RecursionError`.*

```
Part 3: Benchmark
shape             strategy    result            
------------------------------------------------
unsorted          first       0.001458 s        
unsorted          random      0.001778 s        
sorted            first       RecursionError    
sorted            random      0.001670 s        
reverse sorted    first       RecursionError    
reverse sorted    random      0.001559 s   
```
## Reflection Questions

1. **Explain quicksort to someone who has never programmed.**
   - *Splitting a pile of papers by last name works. Say what the pivot corresponds to.*
   Quicksort is like sorting a pile of papers by last name. First, you choose one paper to be the pivot. The pivot is the name you use as the point for separating the papers. You put the names that come before the pivot on one side and the names that come after it on the other side. You keep doing this with each smaller pile until all the papers are in order.

2. **A random pivot usually avoids the worst case. Why does randomness help here?**
A random pivot helps because it makes it less likely that the smallest or largest number will keep being chosen as the pivot. This helps divide the list into more balanced groups, which allows quicksort to sort the list faster.

3. **Where does sorting show up in software you actually use?**
Sorting shows up in a lot of software I use every day. For example, shopping websites let me sort products by price, and my phone can sort contacts alphabetically. It makes information easier to organize and find.
