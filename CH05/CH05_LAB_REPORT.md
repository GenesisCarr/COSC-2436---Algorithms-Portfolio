# Lab Report — Chapter 5: Hash Tables

*Complete both sections and commit this file with your code.*

## Test Results

*Paste your cache hit/miss output and your collision comparison.*
```
MISS: http://site.test/home
Contents of http://site.test/home
MISS: http://site.test/about
Contents of http://site.test/about
HIT: http://site.test/home
Contents of http://site.test/home
MISS: http://site.test/contact
Contents of http://site.test/contact
HIT: http://site.test/home
Contents of http://site.test/home

Simple hash -> collisions: 6 longest chain: 3
Bad hash -> collisions: 8 longest chain: 4
```
## Reflection Questions

1. **Explain a hash table to someone who has never programmed.**
   - *Mailboxes in a lobby, or a coat check, both work. Say what the hash function corresponds to.*
   A hash table is like a group of mailboxes in a lobby. Each piece of information has a key, like a person’s name, and the hash function is like the system that decides which mailbox number the information should go into. When you need the information later, the same hash function tells you which mailbox to check instead of searching through every mailbox.

2. **Chapter 5 says lookups are fast "on average." When is that not true, and what makes it go wrong?**
Lookups are not as fast when too many keys end up in the same slot. This causes collisions, which means the program has to search through more items instead of finding the value right away. A bad hash function or a hash table with too many items can cause more collisions and make lookups slower.

3. **Your page cache avoided repeating expensive work. Where have you seen caching in software you use?**
I have seen caching in websites and apps that I use. For example, when I go back to a website I have already visited, some images and information load faster because they were already saved from the first visit. Social media and streaming apps also use caching so recently viewed content can load faster without having to load everything again.
