# Lab Report — Chapter 6: Breadth-First Search

*Complete both sections and commit this file with your code.*

## Test Results

*Paste your output for all three searches — reachable, distance, and full path.*
```
True
True
2
['you', 'claire', 'thom', 'diego']
True
['create_repo_template', 'write_starter_code', 'write_tests', 'create_classroom_assignment', 'invite_students', 'grade_submissions']
```
## Reflection Questions

1. **Explain breadth-first search to someone who has never programmed.**
   - *Asking your friends, then their friends, is exactly it. Say what the queue corresponds to.*
   The queue is like a waiting line that keeps track of who you need to ask next. It follows first in, first out, meaning the people added first are checked first.

2. **Two people in your network each know the other. Walk through what happens without the `searched` set.**
Without the searched set, the program could keep checking the same people over and over. For example, if Peggy knows me and I know Peggy, the search could keep going back and forth between us. The searched set prevents this by remembering who has already been checked so the program doesn't get stuck in an infinite loop.

3. **Where does this show up in real software?**
   - *"People you may know," shortest routes, network hops — pick one and say how it maps.*
   Breadth first search can be used on social media for the "People You May Know" feature. It can look at your friends and then their friends to find people you might know. Breadth first search helps find people with the fewest connections between you, which makes those suggestions more relevant.
